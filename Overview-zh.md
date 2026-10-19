# GitWarden Wiki

> ⚠️ 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Overview](Overview) 为准。界面按钮名称保留英文原文。

> Mirror the present. Preserve the past.

此目录包含 GitHub Wiki 的 Markdown 源文件。项目 README 是简短的入口；这些页面提供部署、配置、运维以及恢复 GitWarden 实例所需的操作细节。

## 按任务选择

| 如果你需要…… | 阅读 |
| --- | --- |
| 开始第一个本地备份 | [快速开始](Getting-started-zh) |
| 运行 Compose 或普通 Docker | [部署](Deployment-zh) |
| 设置环境变量和 TOML | [配置](Configuration-zh) |
| 备份 GitWarden 数据卷或恢复已保全的版本 | [备份与恢复](Backup-and-recovery-zh) |
| 配置 Gitea 或 Forgejo 的发现与开通 | [平台](Platforms-zh) |
| 解读失败的运行或目标状态 | [故障排查](Troubleshooting-zh) |

## 数据路径

```mermaid
flowchart LR
    S[Source Git repository] -->|fetch and classify refs| A[Local archive]
    A -->|current heads and tags| M[Main mirror repository]
    A -->|preserved gw/* tags| H[History repository]
    A --> D[(SQLite metadata and event log)]
```

本地归档（archive）是已收集 Git 对象的持久权威来源。SQLite 为任务、目标、运行和保全事件建立索引。主镜像跟随当前已收集的 refs。历史仓库只接收为使旧对象在应用主机之外仍可达所需的保全标签。

## 安全边界

GitWarden 只有在某次轮询运行已经收集到某个分支或标签之后，才会保全它。两次运行之间发生的变更不在保证范围内。当一个已收集的分支被强制推送或删除，或一个已收集的标签被改写时，旧对象会先在本地保全，然后推送到历史仓库，此后主镜像才可能被修改。历史仓库必须以 GitWarden 为唯一写入者；第三方的改写或删除会被审计报告，且无法被静默修复。

Git 对象在覆盖范围内。LFS 内容和子模块仓库会被检测到并报告为不完整备份；其外部内容不会被拉取。历史仓库并不包含所有当前分支和标签，因此要完整恢复当前状态，请保留主镜像和应用数据卷。

## 截图

这些页面引用的截图位于仓库的 `docs/images/` 下。它们是示意性的界面截图；正文中的命令和状态含义以文字为准。

- [快速开始](Getting-started-zh) — 任务列表与任务详情
- [平台](Platforms-zh) — 实例与访问设置
- [备份与恢复](Backup-and-recovery-zh) — 备份向导
- [故障排查](Troubleshooting-zh) — 运行与活动日志

返回[项目 README](https://github.com/xjoker/GitWarden/blob/main/README.md) 或[中文 README](https://github.com/xjoker/GitWarden/blob/main/README.zh-CN.md)。

---

源文件：docs/wiki/Home.md
