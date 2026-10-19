# 故障排查

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Troubleshooting](Troubleshooting) 为准。界面按钮名称与状态值保留英文原文。

从任务详情页和 **Logs** 开始。目标失败不会清除本地档案；它通常意味着 GitWarden 在能够证明远端状态安全之前停了下来。

![运行与活动日志](https://raw.githubusercontent.com/xjoker/GitWarden/main/docs/images/logs.jpg)

## 服务无法启动

检查容器输出和健康端点：

```bash
docker compose logs --tail=200 gitwarden
curl --fail http://127.0.0.1:8080/health
```

最常见的启动错误是 `GW_ADMIN_PASSWORD` 缺失、为空或仅含空白字符。无效的数值设置也会使启动停止。请检查 `GW_WORKERS`（1–4）、正数的 `GW_TICK_SECONDS` 和 `GW_STALL_MINUTES`、至少为 1 的最小间隔值，以及至少为 1 的 `GW_LOG_RETENTION_DAYS`。如果修改了 `GW_PORT`，健康检查和浏览器访问请使用该端口。

如果容器已启动但页面无法访问，请检查主机端口是否空闲，以及 `GW_BIND` 是否为你正在打开的地址。应用在容器内监听 `0.0.0.0`；使用端口映射时，主机暴露由 Compose 控制。使用 host 网络（`--network host` / `network_mode: host`）时没有端口映射，应用监听的地址就是它在主机上的暴露范围，见[配置](Configuration-zh)。

## 来源拉取失败

检查任务上选择的来源 URL 和凭据。URL 不能包含内嵌凭据，且只接受 HTTP(S)、SSH、SCP 风格 SSH 和本地绝对路径的 Git URL。对于 HTTPS，确认用户名/令牌组合。对于 SSH，确认私钥以及 `known_hosts` 中的确切主机密钥；严格的主机密钥检查会有意拒绝未知或已变更的主机。

在 **Logs** 中打开失败的运行，查看已脱敏的 `capture` 步骤。不要把包含端点名称或机密的原始输出复制到公开 issue 中。被标记为 not visible 或 source gone 的来源会在本地保留；修复访问权限或来源端点后再次运行任务。

## 目标无法绑定

当 `ls-remote` 报告任一目标仓库有任何 ref 时，绑定会拒绝该仓库。请使用两个真正为空的仓库。不要绑定现有的工作仓库，也不要绑定可能包含其他备份标签的现有历史仓库（history repository）。如果平台建库在后续出错后遗留了远端仓库，请检查它，然后按你的保留策略要么完成该设置，要么创建一对新的仓库。

历史仓还带有 `gw/binding`。如果其绑定标签与本地记录不一致，GitWarden 会报告绑定不匹配，而不是接管该远端。请确认目标 URL 和仓库身份；绝不要通过向一个未知的历史仓强制推送来解决此问题。

## 目标运行被阻塞或冲突

| 状态 | 含义 | 安全的下一步 |
| --- | --- | --- |
| `history_conflict` | 远端存在一个指向不同对象的 `gw/<ULID>` 标签。 | 停止其他写入者，保留证据，审计该目标，必要时从本地数据卷或外部备份恢复。GitWarden 不会覆盖该标签。 |
| `gate_blocked` | 主镜像仓库（main mirror）的旧远端值不是快进祖先，且尚未在历史中确认。 | 让历史仓可达并重试。如果是其他写入者修改了主镜像仓，请在重试前解决所有权问题。 |
| `conflict` | 主镜像仓已偏离 GitWarden 上次记录的值。 | 移除意外的写入者，检查远端 refs，只有在理解远端状态后才重试。 |
| `audit_alert` | 先前已确认的历史标签缺失或指向不同对象。 | 将该目标视为不完整，停止写入，并从本地档案或独立的数据卷备份恢复。 |
| `error` 或 `failed` | Git、认证或平台操作返回了错误。 | 阅读运行日志中的目标步骤，纠正所报告的原因，然后使用 **Retry**。 |

当历史门禁或远端值检查失败时，主镜像仓不会更新。[^1]因此目标可能一直落后，而本地档案继续采集新的来源状态；一旦目标恢复健康，待推送的保全标签会先被推送，然后主镜像仓才会追上。

## 平台发现或平台建库失败

确认实例基础 URL 是干净的 HTTP(S) URL，并且接入使用的 HTTPS 凭据具有预期的用户名和令牌 scope。完整的发现/平台建库请使用[平台接入](Platforms-zh)中的权限。分页不完整、缺少总数或 API 错误都会中止发现事务；修复平台响应或令牌后重新运行。

如果某个仓库意外被跳过，请检查接入范围、fork/已归档/可见性过滤以及包含/排除模式。拉取镜像总是被跳过。被另一个接入拥有的仓库会被报告为 Other access，而不会被重复创建。

如果平台建库创建了一个远端仓库后失败，错误信息会列出已创建的名称。适配器有意保留它们供管理员审阅，重试时不会删除或接管它们。

## 不完整备份警告

外部内容扫描会检查每个已采集分支的最新 commit，查看 `.gitattributes` 中是否有 LFS 过滤器以及是否有 `.gitmodules`。GitWarden 会保留 Git 对象并报告受影响的分支，但不会拉取 LFS 内容或子模块仓库。在将任务视为完整之前，请用单独的流程备份这些外部存储。

## 任务缓慢、逾期或繁忙

调度器使用一个小型共享 worker 池。一个任务或平台接入最多排队一次，档案锁可防止对同一任务的并发写入。当 Git 持续输出进度时，大型初始拉取可能运行数小时。`GW_STALL_MINUTES` 只会停止无进度的操作。当概览显示持续的队列压力时，请增大所配置的任务间隔，或在 1–4 个 worker 的限制内增加 worker 数量。

重复失败会应用退避，因此下一次运行可能晚于所配置的间隔。一次成功运行会清除失败退避。需要有意立即运行任务时使用 **Run now**；平台接入请使用 **Discover**。

## 更新后版本或镜像不一致

检查正在运行的容器的健康响应，而不要仅凭 `docker compose pull` 的结果：

```bash
curl --fail http://127.0.0.1:8080/health
docker compose ps
```

将 `version` 与目标 `VERSION`/`vYYYYMMDD.N` 发布进行比对；当发布构建提供了 `git_commit` 时，也比对它。如果不一致，请使用目标 `GW_IMAGE` 或本地构建重建服务，然后再次检查健康状态。

[^1]: **Wiki 注（来自源代码，不出自 docs/）。** 只要某个目标有任一 ref 处于 `gate_blocked` 或 `conflict`，该目标本轮就不会推送任何主镜像仓 ref 更新——整批暂停，而不只是出问题的那个 ref。来源：commit 4a5acbc 的 [`gitwarden/target.py:238`](https://github.com/xjoker/GitWarden/blob/4a5acbc032a00cfb5762f8f9e18e959ede7cab37/gitwarden/target.py#L238)（`if result.gate_blocked or result.main_conflicts: return`）。

---

源文件：docs/wiki/Troubleshooting.md
