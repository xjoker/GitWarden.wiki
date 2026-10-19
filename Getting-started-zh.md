# 入门

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Getting-started](Getting-started) 为准。界面按钮名称保留英文原文。

本指南带你从全新部署的首次登录开始，直到得到一个经过验证的备份任务。请先按照[部署](Deployment-zh)部署服务，并保持应用数据卷和两个目标仓库为私有。

## 开始之前

你需要：

- 一个可访问的来源 Git URL；若为私有仓库，还需要具有读权限的凭据；
- 每个手动目标需要两个空的目标仓库：一个主镜像仓库（main mirror）和一个历史仓库（history repository）；
- GitWarden 对两个目标都具有写权限，且没有其他写入者、CI 任务或 webhook 消费备份推送；
- 容器环境中的管理员密码。

核心工作流接受匿名、HTTPS、SSH、SCP 风格 SSH 以及本地绝对路径的 Git 端点。HTTP(S) URL 不得包含用户名或密码；SSH URL 可以包含 SSH 账户名。使用 **Credentials** 保存密码、令牌和私钥，不要把它们写进 URL、命令参数或日志。

## 保存凭据

在侧边栏打开 **Credentials**。

- 用户名/密码或令牌请选择 **HTTPS**。用户名会发送给远端的 Git 认证流程；已保存的密码/令牌不再显示。
- 私钥请选择 **SSH**，并粘贴 `known_hosts` 所需的确切主机密钥行。主机密钥校验是严格的，因此未知或已变更的主机密钥会使运行停止。
- 只有在端点有意为匿名访问时，才不选择凭据。

使用 **Edit credential** 原地轮换令牌或 SSH 密钥。将密码/令牌或私钥留空即保留当前值；类型保持不变。所有引用该凭据的任务、目标和平台接入会在下一次运行时使用新值，目标绑定会被保留。

当有任务、目标或平台接入引用某个凭据时，该凭据不能被删除。界面从不会把私钥或令牌值放入其显示上下文中。

![已保存的凭据](https://raw.githubusercontent.com/xjoker/GitWarden/main/docs/images/credentials.jpg)

![任务列表](https://raw.githubusercontent.com/xjoker/GitWarden/main/docs/images/tasks.jpg)

## 创建手动任务

1. 在概览或任务列表中选择 **Back up a repository**。
2. 在 **Source** 中输入任务名称、Git URL、所需的来源凭据，以及以分钟为单位的同步间隔。手动创建的任务默认 60 分钟；配置的最小值默认为 5 分钟。
3. 在 **Targets** 中选择 **Enter two URLs** 并输入两个不同的 URL。例如：

   ```text
   source   https://example.org/invalid/source.git
   main     https://example.org/invalid/main.git
   history  https://example.org/invalid/history.git
   ```

   主镜像仓和历史仓必须已经存在且为空。选择能够写入两个仓库的凭据；若为匿名写入则留空。
4. 在 **Review** 中确认 GitWarden 是唯一写入者、两个目标仓库均为私有，并且它们的推送不会触发 CI 或 webhook。创建任务。
5. 创建操作会绑定目标并自动排队第一次运行。在任务详情页查看；之后需要手动运行时使用 **Run now**。第一次运行会被标记为初始备份，对于大型仓库可能耗时很长；当 Git 报告进度时会显示进度。

![任务详情](https://raw.githubusercontent.com/xjoker/GitWarden/main/docs/images/task-detail.jpg)

任务详情页为每个目标显示一张卡片。健康的卡片会显示主镜像仓已同步、已在历史仓中确认的保全记录数，以及最近一次审计时间。使用 **Retry** 仅重试该目标，使用 **Audit** 将历史仓与本地确认记录进行比对，使用 **Logs** 查看每个运行步骤和 ref 变更。

## 添加更多目标

任务创建后，在其详情页使用 **Add target** 附加另一对主镜像仓/历史仓。每个目标都有自己的凭据、绑定状态、推送记录、冲突和审计结果。一个目标离线时其他目标可以继续；当至少一个目标成功而另一个失败时，该运行显示为部分成功（partial）。

## 使用平台接入

对于 Gitea 或 Forgejo，请先配置实例和接入，然后在目标步骤中选择 **Create on a platform**。平台建库（provisioning）会创建一个私有的 `<name>` 仓库和一个私有的 `<name>-history` 仓库，禁用 Actions 等仓库功能，在历史仓上保护 `gw/*`，并绑定这一对新仓库。授予令牌之前请先阅读[平台接入](Platforms-zh)。

GitHub 没有平台适配器。请通过上面的手动路径配置其来源和两个目标。

## 第一次运行后要检查什么

- `/health` 返回预期的版本；若构建时提供了构建 Git commit，也会返回该 commit。
- 任务有一次成功的运行，且每个目标均已绑定并处于健康状态。
- 对于没有被改写或删除的 ref 的初始运行，历史计数为 `0`；只有当一个已采集的对象被替换或移除时，它才会增加。
- **Logs** 页面显示 `capture`、目标历史、门禁（gate）、镜像和审计步骤，且不暴露凭据。
- 如果 `.gitattributes` 声明了 LFS，或仓库包含 `.gitmodules`，任务会显示不完整备份警告。Git 对象是存在的，但外部 LFS 内容和子模块仓库不会被复制。

---

源文件：docs/wiki/Getting-started.md
