# 发布验证 — 20261010.1

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Validation](Validation) 为准。

> **注：** 本页是版本 **20261010.1** 的验证记录。v20261016.1 发布说明报告的测试数为 **261**，CI 运行记录见脚注。[^1]

验证使用了本地一次性 Git 仓库、SQLite 数据库、Gitea 和 Forgejo 容器以及合成凭据。[images](https://github.com/xjoker/GitWarden/tree/main/docs/images) 中的公开截图使用演示名称和示例域名。

## 自动化检查

| 检查 | 结果 |
| --- | --- |
| `uv run ruff check .` | 通过 |
| `uv run ruff format --check .` | 67 个文件通过 |
| `uv run pytest -q` 以及具备端口绑定权限时的四个本地网络用例 | 合计 175 个通过；28 个需显式启用的集成用例跳过[^1] |
| `GW_IT=1 uv run pytest -q tests/integration` | 针对真实本地 Gitea 和 Forgejo，28 个通过 |
| 浏览器修复后受影响的界面、凭据脱敏和目标轮换测试 | 48 个通过 |
| 初始状态修复后的平台建库与强制推送回归测试 | 2 个通过，每个平台一个 |
| 对全部 27 个锁定 Python 包的 OSV 查询 | 验证时未返回已知漏洞 |

凭据脱敏回归测试起初对所测试的全部三个带引号/反斜杠的测试机密都失败，随后通过。目标凭据轮换回归测试起初因目标失去绑定而失败，随后在真实 Git 仓库和 SQLite 上通过。浏览器在修复前也复现了轮换失败。

## 实际浏览器验收

在真实浏览器中操作了运行中的应用；以下结果独立于请求级测试。

| 范围 | 观察到的行为 |
| --- | --- |
| 认证与语言 | 错误密码反馈、成功登录、已认证与匿名状态下的语言切换、登出，以及受保护页面重定向 |
| 备份向导 | 手动 URL 与平台创建、返回之前的步骤、输入保留、必需的确认、创建、绑定以及首次成功运行 |
| 凭据 | HTTPS 令牌与 SSH 密钥创建；已保存的密码/令牌不再显示；使用中的凭据禁止删除；未使用凭据删除；目标凭据轮换后同步成功 |
| 任务 | 编辑、启用/禁用、全部五种批量操作、名称搜索、状态/管理方式/完整性过滤，以及使用 58 个测试用任务的上一页/下一页分页 |
| 目标 | 添加与绑定、Gitea/Forgejo 平台建库、独立重试、审计、编辑、移除（远端仓库保持完好） |
| 发现 | 实例/接入创建、所有者范围、包含/排除模式切换、预览、放弃、保存/应用、立即发现、被排除任务、source-not-visible/source-gone，以及移除接入时保留任务 |
| 历史与恢复 | 强制推送、标签改写和分支删除；两个远端目标均确认 3/3 条保全记录；浏览器下载的 bundle 使用文档所述的恢复方法恢复了确切的旧 commit，并通过 `git fsck` |
| 日志 | 运行与活动标签页、任务/结果/时段/类别过滤、ref 搜索、分页、嵌套的步骤/ref/原始输出展开 |
| 视觉检查 | 七个主要视图的桌面截图；中文下 390 像素视口检查；修复凭据表格后无页面级横向溢出 |

已处理的浏览器发现问题包括：凭据轮换破坏绑定、平台建库后过早显示健康状态、陈旧的规则标签、导航链接后面关闭的编辑/添加目标区块、误导性的需关注备份文案、已完成运行的进度显示了无关的 Git 探测错误，以及凭据页面溢出。宽数据表格在窄屏上保留各自的横向滚动区域。

## 容器与发布边界

在本地构建了 Linux amd64 和 arm64 镜像。两者均通过了健康/登录检查、非 root UID 验证，以及容器删除并重建后数据库内容持久化的验证。仓库的 Compose 配置在使用 `.env`、命名卷和非默认端口时也能正常启动。临时测试容器和卷已被删除。

GitHub Actions 工作流已准备好在发布版本化 GHCR 镜像之前运行 lint、测试、两种架构的构建和启动检查。GitHub 托管执行、镜像仓库发布以及单独发布的 GitHub Wiki 均尚未执行。公开仓库身份仍需维护者决定。GitWarden 使用 [Apache License 2.0](https://github.com/xjoker/GitWarden/blob/main/LICENSE)。未推送任何 Git 或容器镜像。[^2]

[^1]: **Wiki 更正（测试数）。** 175 是版本 20261010.1 的记录结果，按源文件保留。[v20261016.1 发布说明](https://github.com/xjoker/GitWarden/releases/tag/v20261016.1) 报告的测试数为 261。CI 能证明的是：[GitHub Actions 运行 38846917227](https://github.com/xjoker/GitWarden/actions/runs/38846917227)（标签 `v20261016.1`，commit 4a5acbc，2026-10-16 11:43–11:48 UTC+8）中，作业 “Lint, unit, and platform integration tests” 的日志显示 `uv run pytest -q` 为 `233 passed, 28 skipped`，`GW_IT=1 uv run pytest -q tests/integration` 为 `28 passed`（233 + 28 = 261）。除此之外的测试范围，Wiki 不作进一步表述。`docs/Validation.md` 尚未针对 20261016.1 更新。
[^2]: **Wiki 更正（发布边界）。** 本段为 20261010.1 时的状态，现已不准确。v20261016.1 的 [GitHub Actions 运行 38846917227](https://github.com/xjoker/GitWarden/actions/runs/38846917227) 已于 2026-10-16 11:43–11:48（UTC+8）成功，其 “Publish release image” 作业已向 GHCR 推送 `ghcr.io/xjoker/gitwarden:20261016.1` 与 `ghcr.io/xjoker/gitwarden:latest`（linux/amd64、linux/arm64），GHCR 上两个标签均存在（2026-10-19 UTC+8 核对）。公开仓库为 [xjoker/GitWarden](https://github.com/xjoker/GitWarden)。GitHub Wiki 尚未发布（截至 2026-10-19 页面准备中）。

---

源文件：docs/Validation.md
