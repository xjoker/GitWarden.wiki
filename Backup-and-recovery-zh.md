# 备份与恢复

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Backup-and-recovery](Backup-and-recovery) 为准。界面按钮名称保留英文原文。

GitWarden 将已采集的 Git 对象保存在本地裸档案中。每个目标在其主镜像仓库（main mirror）中保存当前 refs，在独立的历史仓库（history repository）中保存被覆盖或删除的版本。SQLite 记录任务、事件和远端确认。请备份完整的应用数据卷，并保护两个目标仓库。

## 一次运行中发生了什么

对每个任务，GitWarden 会：

1. 将分支和标签 refs 拉取到一个传入（incoming）命名空间；
2. 对创建、快进、强制推送、标签改写和删除进行分类；
3. 为每一个将被覆盖或删除的旧对象创建本地保全标签；
4. 在本地档案中提交当前镜像 refs；
5. 将新的保全标签推送到历史仓，并用 `ls-remote` 确认；
6. 检查主镜像仓的远端值，只有当旧值是快进祖先，或存在已确认且匹配的保全对象时才更新主镜像仓；
7. 将历史仓与本地确认记录进行审计比对。

保全标签命名为 `gw/<ULID>`。其附注消息记录了来源任务、原始 ref、新旧对象 ID、事件类型和时间。名为 `gw/binding` 的目标绑定标签标识了本地记录所期望的历史仓。GitWarden 不会覆盖已存在的 `gw/<ULID>` 标签；远端标签被改变或缺失属于目标冲突或审计告警。

![备份向导](https://raw.githubusercontent.com/xjoker/GitWarden/main/docs/images/backup-wizard.jpg)

## 从目标恢复已保全的版本

历史仓只包含已保全的版本。它并不包含所有当前分支和标签，因此需要当前已采集状态时请克隆主镜像仓，需要旧版本时使用历史仓。

克隆历史仓并列出其保全标签：

```bash
git clone https://example.org/invalid/history.git sample-history
git -C sample-history tag --list 'gw/*'
read -r -p "Preservation tag (gw/...): " preserved_tag
git -C sample-history show "$preserved_tag"
```

对于已保全的 commit 或分支末端，从剥离（peeled）后的对象创建工作分支：

```bash
git -C sample-history checkout -b restore-gw "${preserved_tag}^{}"
```

对于被改写的附注标签，请先查看 `git show gw/<ULID>`。保全标签包裹了原始标签对象；`gw/<ULID>^{}` 会将其剥离到底层 commit，用于恢复工作区。当原始标签的签名或附注属于恢复要求的一部分时，请另行保存原始标签对象。

任务详情页会为每个带有保全记录的事件打印确切的历史 URL 和 `gw/<ULID>`。请使用该命令块，而不要根据事件时间戳去猜测标签。

## 下载事件 bundle

在任务详情页打开该事件并选择 **Download bundle**。bundle 由该事件对应的确切本地保全 ref 生成。校验它并将其拉取到一个空的恢复仓库：

```bash
mkdir recovered
git -C recovered init
git -C recovered bundle verify ../event.bundle
preserved_ref=$(git bundle list-heads event.bundle | awk '{print $2}')
git -C recovered fetch ../event.bundle "$preserved_ref:$preserved_ref"
git -C recovered show "$preserved_ref"
git -C recovered checkout -b restore-gw "${preserved_ref}^{}"
```

将 `event.bundle` 替换为下载得到的文件名。每个事件 bundle 包含一个保全 ref；上述命令直接从 bundle 中读取该 ref。bundle 端点需要已登录的 WebUI 会话，且仅对具有已保全 ref 的事件可用。

## 备份 GitWarden 数据卷

停止服务，使 SQLite 和裸档案处于静止状态，将档案所在的命名卷打包，然后重新启动服务：

```bash
docker compose stop
docker run --rm \
  --volume gitwarden-data:/data:ro \
  --volume "$PWD":/out \
  alpine:3.20 \
  sh -c 'umask 077; tar czf /out/gitwarden-data-backup.tgz -C /data .'
docker compose start
```

通过运维方的机密管理流程单独备份 `.env`。它包含管理员密码，且不存储在 `gitwarden-data` 中。在依赖该备份包之前先检查它：

```bash
tar tzf gitwarden-data-backup.tgz | head
```

使用普通 Docker 时同样适用，只需将 `docker compose stop/start` 替换为 `docker stop/start gitwarden`。

## 恢复数据卷备份

恢复到一个**新卷**中，以便当前数据仍然可用。停止服务并解包备份：

```bash
docker compose stop
docker volume create gitwarden-restored
docker run --rm \
  --volume gitwarden-restored:/data \
  --volume "$PWD":/in:ro \
  alpine:3.20 \
  tar xzf /in/gitwarden-data-backup.tgz -C /data
```

在项目目录中创建 `compose.restore.yml`：

```yaml
volumes:
  gitwarden-data:
    name: gitwarden-restored
```

基于恢复的卷启动，并检查健康响应、任务状态和目标审计：

```bash
docker compose -f compose.yml -f compose.restore.yml up -d --no-build
curl --fail http://127.0.0.1:8080/health
```

运维恢复后的部署时，请继续同时使用这两个 Compose 文件。原来的 `gitwarden-data` 卷保持不变。服务启动时，已有的启用中的调度会恢复运行；如果你不打算联系已配置的仓库，请在隔离环境中进行恢复演练。

## 恢复选择

| 可用数据 | 能恢复什么 |
| --- | --- |
| 仅主镜像仓 | 最后一次镜像到那里的当前 refs。更早被改写或删除的 refs 需要独立的历史仓或本地档案。 |
| 仅历史仓 | 其 `gw/*` 标签所代表的版本及底层 Git 对象。它不是完整的当前镜像。 |
| GitWarden 数据卷 | 本地档案、所有已采集的保全记录、任务元数据，以及重新连接私有端点所需的已存储凭据。 |
| 事件 bundle | 下载 bundle 时所选的那一个保全 ref。 |

当某个来源消失时，不要删除任务或本地档案。该任务可能被发现过程标记为 source-gone 或 not-visible，而其已采集的本地档案、事件和目标历史仍可用于恢复。

---

源文件：docs/wiki/Backup-and-recovery.md
