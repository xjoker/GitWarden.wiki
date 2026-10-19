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

无需本地构建即可拉取并启动已发布版本：

```bash
GW_IMAGE=ghcr.io/xjoker/gitwarden:20261016.1 docker compose pull
GW_IMAGE=ghcr.io/xjoker/gitwarden:20261016.1 docker compose up -d --no-build
curl --fail http://127.0.0.1:8080/health
```

请从 [Releases](https://github.com/xjoker/GitWarden/releases) 中选择一个已存在的版本。不要在同一个验证步骤中混用本地构建和发布镜像；容器重建后检查 `/health`。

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
