# 部署

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Deployment](Deployment) 为准。

GitWarden 以单个容器分发，在一个进程中运行 WebUI 和调度器。受支持的部署形态是使用持久命名卷的 Docker Compose。容器监听端口 `8080`，以 UID/GID `10001` 运行，并使用 UTC。

## Compose 部署

在项目目录中运行以下命令：

```bash
cp .env.example .env
chmod 600 .env
```

至少在 `.env` 中设置 `GW_ADMIN_PASSWORD`，然后校验渲染后的 Compose 文件并启动本地构建：

```bash
docker compose config --quiet
docker compose up -d --build
curl --fail http://127.0.0.1:8080/health
```

Compose 读取项目 `.env` 用于变量插值和容器环境。应用本身不会查找或加载 `.env`；在 Docker 之外运行时，请导出环境变量或通过进程管理器提供。默认的 Compose 配置使用：

- 镜像 `gitwarden:local`，从项目目录构建；
- 命名卷 `gitwarden-data`，挂载到 `/data`；
- 主机绑定 `127.0.0.1:8080:8080`；
- 自动选择 amd64 或 arm64 主机架构。

默认绑定仅限本机。若要允许从受控网络接口访问，请在 `.env` 中将 `GW_BIND` 设置为你打算暴露的确切主机地址，并应用相应的防火墙策略。`GW_PORT` 默认为 8080，会同时改变应用端口和 Compose 端口映射。使用普通 Docker 时，修改此值后需相应更新 `--publish`。

打开 <http://127.0.0.1:8080>，登录，并完成[入门](Getting-started-zh)。

## 运行已发布的镜像

当与 `VERSION` 一致的 `vYYYYMMDD.N` 标签通过 CI 后，即会提供发布镜像。发布构建会将 Linux amd64 和 arm64 镜像发布到 `ghcr.io/xjoker/gitwarden`；不需要手动创建 PAT。

无需本地构建即可拉取并启动最新发布版本：

```bash
GW_IMAGE=ghcr.io/xjoker/gitwarden:latest docker compose pull
GW_IMAGE=ghcr.io/xjoker/gitwarden:latest docker compose up -d --no-build
curl --fail http://127.0.0.1:8080/health
```

最新版本：[![Latest release](https://img.shields.io/github/v/release/xjoker/GitWarden)](https://github.com/xjoker/GitWarden/releases/latest)

生产环境请锁定具体版本，不要用 `latest`。重新拉取 `latest` 前，先阅读 [CHANGELOG.md](https://github.com/xjoker/GitWarden/blob/main/CHANGELOG.md) 并备份 `/data`（见[备份与恢复](Backup-and-recovery-zh)）。

如需锁定版本，把 `latest` 换成徽章或 [Releases](https://github.com/xjoker/GitWarden/releases) 页上显示的版本号，去掉开头的 `v`：发布 `vYYYYMMDD.N` 对应镜像标签 `YYYYMMDD.N`。请选择一个已存在的版本。不要在同一个验证步骤中混用本地构建和发布镜像；容器重建后检查 `/health`。

## 普通 Docker

不使用 Compose 时，使用命名卷和同一个环境文件：

```bash
docker build --build-arg GIT_COMMIT="$(git rev-parse HEAD)" -t gitwarden:local .
docker volume create gitwarden-data
docker run -d \
  --name gitwarden \
  --restart unless-stopped \
  --env-file .env \
  --publish 127.0.0.1:8080:8080 \
  --volume gitwarden-data:/data \
  gitwarden:local
curl --fail http://127.0.0.1:8080/health
```

`docker volume create` 只需执行一次。容器必须保有对 `/data` 的写权限；镜像中的应用用户为 UID/GID `10001`。如果使用 bind mount 代替命名卷，请先创建目录并将其属主设为 `10001:10001`。

## 本地来源仓库

以 `/` 开头的来源 URL 在容器内读取，而不是在宿主机上读取。请把宿主机上的仓库挂载进容器，并在向导中填写容器内路径。如果没有挂载，同步会失败并报 `fatal: '/srv/git/src.git' does not appear to be a git repository`。

如果仓库顶层目录的属主不是运行 Git 的用户，Git 会拒绝该仓库。使用默认镜像用户时，属主为其他 UID 的宿主机仓库会失败并报 `fatal: detected dubious ownership in repository at '/repos/src.git'`。没有受支持的方式能从应用外部添加 `safe.directory` 例外：GitWarden 以 `GIT_CONFIG_NOSYSTEM=1`、`GIT_CONFIG_GLOBAL=/dev/null` 和它自己的 `HOME` 运行 Git，因此既不会读取 `/etc/gitconfig`（包括打包进自定义镜像的该文件），也不会读取 `~/.gitconfig`；而且 Git 在为本地路径启动 `upload-pack` 时，会自行丢弃 `-c` 和 `GIT_CONFIG_COUNT` 设置。请改为让仓库的属主为容器用户（默认 UID `10001`）。

Git 只检查顶层目录的属主，因此只要仓库内容对其他用户可读（umask `022` 下的默认情况），修改该目录就足以让 GitWarden 读取仓库。在 umask `077` 下创建的仓库，仅修改顶层目录后仍会失败，报错与未挂载时相同，也是 `does not appear to be a git repository`；对这种仓库请使用 `chown -R`。无论是 `chown -R` 还是只修改顶层目录，都会限制向该仓库推送的宿主机用户（见下文）：

```bash
sudo chown 10001 /srv/git/src.git        # top-level directory only; contents must be readable by others
docker run -d \
  --name gitwarden \
  --restart unless-stopped \
  --env-file .env \
  --publish 127.0.0.1:8080:8080 \
  --volume gitwarden-data:/data \
  --volume /srv/git/src.git:/repos/src.git:ro \
  gitwarden:local
```

使用 Compose 时，把挂载添加到服务现有的 `volumes` 列表中：

```yaml
    volumes:
      - gitwarden-data:/data
      - /srv/git/src.git:/repos/src.git:ro
```

然后使用 `/repos/src.git` 作为来源 URL。只读挂载就足够了，因为来源只会被拉取（fetch）。

### 宿主机上仍有人推送的仓库

修改属主后，通过本地路径向该仓库推送的宿主机用户首先会遇到 `detected dubious ownership`。执行 `git config --global --add safe.directory /srv/git/src.git` 之后，用 `chown -R 10001:10001` 修改过的仓库会以 `unable to create temporary object directory` 拒绝推送。只做顶层 `chown 10001`、且没有组写权限时，可以接受对大多数分支的更新，但会以 `Unable to create '/srv/git/src.git/./HEAD.lock': Permission denied` 拒绝推送到 `HEAD` 所指向的分支，并以 `Unable to create '/srv/git/src.git/./packed-refs.lock': Permission denied` 拒绝删除已打包（packed）的分支。

以下每种做法都已用 Git 2.47.3 测试：宿主机用户通过本地路径推送，之后由 GitWarden 同步只读挂载。`<group>` 是推送用户所属的组；测试中它是两个主组不同的用户共同的附加组。

- **共享组（一个或多个推送用户）。** 让仓库可由组写入并为目录设置 setgid，并为每个推送用户添加 `safe.directory` 条目：

  ```bash
  git --git-dir=/srv/git/src.git config core.sharedRepository group
  sudo chown -R 10001:<group> /srv/git/src.git
  sudo chmod -R g+rwX /srv/git/src.git
  sudo find /srv/git/src.git -type d -exec chmod g+s {} +
  git config --global --add safe.directory /srv/git/src.git   # as each pushing user
  ```

  两个用户轮流推送时，推送到 `HEAD` 分支、新建分支、删除已打包的分支、强制推送以及 `git gc` 全部成功，GitWarden 也同步了每一次变更。对于新仓库，在 `git init --bare --shared=group` 之后执行同样的命令也可行。该命令还会设置 `receive.denyNonFastforwards=true`，从而拒绝强制推送；上面的命令不会设置它，如需该行为，请添加 `git config receive.denyNonFastforwards true`。容器用户不在 `<group>` 中，靠“其他用户”（others）的权限位读取。如果某个推送用户的 umask 为 `077`，新对象对其他用户不可读，下一次同步就会失败（测试中报 `upload-pack: not our ref`）；这种情况下请使用 `core.sharedRepository 0664` 和 `chmod -R g+rwX,o+rX`。

- **顶层目录加组写权限（单个推送用户）。** 只修改顶层目录并使其可由组写入；内容保持当前属主。只有当每次推送都来自拥有仓库内容的那个用户时，这种做法才可行。`<group>` 的其他成员会遇到 `unable to create temporary object directory`；有多个推送用户时请使用共享组方案：

  ```bash
  sudo chown 10001:<group> /srv/git/src.git
  sudo chmod g+ws /srv/git/src.git
  git config --global --add safe.directory /srv/git/src.git   # as each pushing user
  ```

- **由容器用户拥有的镜像克隆（mirror）。** 保持原仓库不变，改为挂载一个镜像克隆。刷新以 UID `10001` 运行，读取原仓库时同样会触发属主检查。`git -c safe.directory=...` 在那里不起作用；该条目必须写在该用户的全局配置中：

  ```bash
  # as UID 10001, with HOME pointing to a directory owned by 10001
  git config --global --add safe.directory /srv/git/src.git
  git clone --mirror /srv/git/src.git /srv/git/mirrors/src.git
  git --git-dir=/srv/git/mirrors/src.git fetch --prune origin   # run periodically
  ```

  改为挂载 `/srv/git/mirrors/src.git`。GitWarden 只有在下一次刷新之后才能看到新提交。

通过 SSH 或 HTTPS 提供该仓库，并用该 URL 作为来源，可以完全避开属主检查。此处未测试这种配置。

### 以仓库属主身份运行容器

或者，保持仓库不变，用仓库属主的 `--user <uid>:<gid>` 运行容器。此时 `/data` 必须可由该 UID 写入。使用属主为 `10001` 的默认命名卷时，容器会在启动时退出并报 `PermissionError: [Errno 13] Permission denied: '/data/gitwarden.db'`。要么从属主为同一 UID 的宿主机目录挂载 `/data`（`--volume /srv/gitwarden-data:/data`），要么先停止容器并修改现有数据的属主：

```bash
docker run --rm --user 0 --volume gitwarden-data:/data --entrypoint chown gitwarden:local -R <uid>:<gid> /data
```

这个 `chown` 在新的空命名卷上不会保留：空卷下次被挂载时，Docker 会把镜像中 `/data` 的属主复制进去。新部署请使用 bind mount，或者在 `chown` 命令和容器首次运行中都给卷加上 `:nocopy`（`gitwarden-data:/data:nocopy`）。应用写入数据之后，卷就不再为空，之后的运行无需 `:nocopy` 也会保留该属主。

## 持久化与生命周期

命名卷包含 SQLite 数据库、本地裸档案、已存储的凭据以及临时工作数据。请单独保管 `.env`，因为它包含管理员密码。`docker compose down` 会保留命名卷。`docker compose down -v` 会删除卷，因此可能销毁已采集历史的唯一本地副本；仅在这些数据已备份且确实有意删除时使用。

在保留数据的前提下停止服务以进行维护：

```bash
docker compose stop
docker compose start
```

更新本地构建的部署时，重新构建并重建容器：

```bash
docker compose up -d --build
curl --fail http://127.0.0.1:8080/health
```

更新使用发布镜像的部署时，修改 `GW_IMAGE` 标签，拉取，使用 `--no-build` 重建，并检查 `/health`。保留之前的标签以便有意回滚。`docker compose pull` 成功只能证明镜像已下载；健康响应才是部署检查。

## 发布镜像约定

发布标签使用 `vYYYYMMDD.N`，其中日期和序号与根目录的 `VERSION` 文件一致。CI 只有在该标签的测试通过后，才会构建并推送 amd64/arm64 镜像。镜像构建会以 `GW_GIT_COMMIT` 接收源码 commit，并通过 `/health` 暴露，用于部署后验证。

---

源文件：docs/wiki/Deployment.md
