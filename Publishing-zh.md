# 发布

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Publishing](Publishing) 为准。标语、About 文案与 topics 保留英文原文。

## 仓库描述

**Slogan:** Mirror the present. Preserve the past.

**About:** Self-hosted Git backups that preserve captured history before force pushes, rewritten tags, and deletions—with a bilingual WebUI.

建议的 GitHub topics：

```text
git backup git-backup git-mirror self-hosted disaster-recovery
version-control gitea forgejo python fastapi docker webui
```

## 首次发布之前

> **当前状态 / Current status**（Wiki 状态说明，2026-10-19 13:10 UTC+8 核对；下方编号步骤为源文件内容）
>
> - 仓库：[xjoker/GitWarden](https://github.com/xjoker/GitWarden)。[^1]
> - 步骤 3，首次 GitHub 托管工作流运行：**已完成**。[^3]
> - 步骤 4，私密漏洞报告：**已启用**。[^4]
> - 步骤 4，About 描述与 topics：**尚未设置**。[^5]
> - Wiki：**保留**，仅协作者可编辑，页面准备中。[^6]

1. 公开仓库为 [xjoker/GitWarden](https://github.com/xjoker/GitWarden)。[^1] GitWarden 使用 [Apache License 2.0](https://github.com/xjoker/GitWarden/blob/main/LICENSE)；请在源码和容器分发中包含该许可证，并保留第三方许可证声明。
2. 确认公开分支只包含源码、测试、示例配置和公开文档。除文件内容外，还要审查截图以及 commit 的 author/committer 元数据。
3. 运行 [Contributing](https://github.com/xjoker/GitWarden/blob/main/CONTRIBUTING.md) 中的检查，然后构建并冒烟测试容器。仓库创建后，工作流的首次 GitHub 托管执行仍需成功。[^3]
4. 启用 GitHub Actions，并按需启用私密漏洞报告（private vulnerability reporting）。[^4]设置上面的 About 描述和 topics。[^5]
5. 只发布经过审查的公开分支。不要从包含私有历史的开发仓库使用 `git push --all` 或 `--mirror`。

## 版本化的容器发布

`VERSION` 是运行时发布版本，格式为 `YYYYMMDD.N`。选择版本前先确认当前日期，并更新 [CHANGELOG.md](https://github.com/xjoker/GitWarden/blob/main/CHANGELOG.md)。

代码发布且 CI 通过后，创建一个名为 `v` 加上 `VERSION` 确切内容的标签。推送该标签会启动容器发布工作流。它会先检查版本和测试，然后将 Linux amd64 和 arm64 镜像发布到：[^2]

```text
ghcr.io/xjoker/gitwarden:<VERSION>
ghcr.io/xjoker/gitwarden:latest
```

工作流从 GitHub 获取仓库身份，并使用其限定范围的 `GITHUB_TOKEN`；仓库中不应存放任何个人访问令牌。如需允许匿名拉取，请将 GHCR 包设为公开。镜像必须实际发布后，用户才能拉取。

确认镜像仓库的 manifest 包含两种架构，并将运行中的 `/health` 响应与发布版本和 commit 进行比对。部署时优先使用版本标签。替换容器时保留数据卷；参见[部署](Deployment-zh)。

构建工作流遵循 Docker 文档中的 [multi-platform GitHub Actions flow](https://docs.docker.com/build/ci/github-actions/multi-platform/)。

## Wiki

[docs/wiki/Home.md](https://github.com/xjoker/GitWarden/blob/main/docs/wiki/Home.md) 是维护中的用户指南入口。无需启用 GitHub Wiki 即可直接在仓库中阅读。

要填充 GitHub Wiki，请先启用它并在 GitHub 中创建第一个页面。将 Wiki 仓库克隆到本地，把 `docs/wiki/` 中的 Markdown 文件复制到该检出目录。提交之前，将相对于仓库的图片链接调整为指向公开仓库的 raw 图片 URL，并将 README/CONTRIBUTING 链接调整为其公开仓库 URL。审阅渲染后的页面，然后单独发布 Wiki。发布源码分支不会发布独立的 Wiki 仓库。[^6]

[^1]: **Wiki 更正（1/2）。** 源文件 `docs/Publishing.md` 此处仍写作 "Choose the public repository owner/name."（选择公开仓库的 owner/name），属于过时的占位说明。实际仓库为 `xjoker/GitWarden`（主仓库 `git remote`：`https://github.com/xjoker/GitWarden.git`）。`.github/workflows/ci.yml` 未硬编码仓库名，而是通过 `ghcr.io/${GITHUB_REPOSITORY,,}` 推导镜像名，对本仓库即 `ghcr.io/xjoker/gitwarden`。该步骤其余内容（许可证）与源文件一致。
[^2]: **Wiki 更正（2/2）。** 源文件此处为占位符 `ghcr.io/<owner>/<repository>:<VERSION>` 与 `ghcr.io/<owner>/<repository>:latest`，已替换为实际镜像 `ghcr.io/xjoker/gitwarden`。已对照 `.github/workflows/ci.yml` 的 `release` 任务核实（`image=ghcr.io/${GITHUB_REPOSITORY,,}`，标签为 `:<version>` 与 `:latest`），并与 `docs/wiki/Deployment.md` 一致。
[^3]: **Wiki 状态更新（步骤 3）。** 已完成：标签 `v20261016.1`（commit 4a5acbc）的 [GitHub Actions 运行 38846917227](https://github.com/xjoker/GitWarden/actions/runs/38846917227) 已于 2026-10-16 11:43–11:48（UTC+8）成功，测试、amd64/arm64 容器构建与发布镜像四个作业全部成功。
[^4]: **Wiki 状态更新（步骤 4，私密漏洞报告）。** 已启用。来源：K，2026-10-19；GitHub API（`repos/xjoker/GitWarden/private-vulnerability-reporting`）于 2026-10-19 13:10（UTC+8）亦返回 `{"enabled":true}`。
[^5]: **Wiki 状态更新（步骤 4，About 与 topics）。** **尚未完成**：2026-10-19 13:10 SGT（UTC+8）只读查询 `gh api repos/xjoker/GitWarden`，返回 `"description": null`、`"topics": []`。本页顶部的 About 文案与 topics 仍为建议值。
[^6]: **Wiki 状态更新（Wiki 一节）。** Wiki 保留，编辑权限限为协作者——来源：K，2026-10-19（API 无法确认编辑权限，只显示 `has_wiki: true`）。页面准备中；截至 2026-10-19 13:11（UTC+8），Wiki 仓库尚无页面（克隆返回 “Repository not found”），首页将由维护者在网页上创建。本节流程文字为源文件原文。

---

源文件：docs/Publishing.md
