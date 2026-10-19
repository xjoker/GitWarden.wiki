# Publishing

## Repository description

**Slogan:** Mirror the present. Preserve the past.

**About:** Self-hosted Git backups that preserve captured history before force pushes, rewritten tags, and deletions—with a bilingual WebUI.

Suggested GitHub topics:

```text
git backup git-backup git-mirror self-hosted disaster-recovery
version-control gitea forgejo python fastapi docker webui
```

## Before the first publication

> **Current status / 当前状态** (Wiki status note, checked 2026-10-19 13:10 UTC+8; the numbered steps below are the source text)
>
> - Repository: [xjoker/GitWarden](https://github.com/xjoker/GitWarden).[^1]
> - Step 3, first GitHub-hosted workflow run: **done**.[^3]
> - Step 4, private vulnerability reporting: **enabled**.[^4]
> - Step 4, About description and topics: **not set yet**.[^5]
> - Wiki: **kept**, editing restricted to collaborators, pages being prepared.[^6]

1. The public repository is [xjoker/GitWarden](https://github.com/xjoker/GitWarden).[^1] GitWarden uses [Apache License 2.0](https://github.com/xjoker/GitWarden/blob/main/LICENSE); include the license in source and container distributions, and retain third-party license notices.
2. Verify the public branch includes only source, tests, example configuration, and public documentation. Review screenshots and commit author/committer metadata as well as file contents.
3. Run the checks in [Contributing](https://github.com/xjoker/GitWarden/blob/main/CONTRIBUTING.md), then build and smoke-test the container. The workflow's first GitHub-hosted execution still needs to succeed after the repository is created.[^3]
4. Enable GitHub Actions and, if desired, private vulnerability reporting.[^4] Set the About description and topics above.[^5]
5. Publish only the reviewed public branch. Do not use `git push --all` or `--mirror` from a development repository containing private history.

## Versioned container releases

`VERSION` is the runtime release version, using `YYYYMMDD.N`. Check the current date before choosing a version and update [CHANGELOG.md](https://github.com/xjoker/GitWarden/blob/main/CHANGELOG.md).

After the code has been published and CI passes, create a tag named `v` followed by the exact contents of `VERSION`. Publishing the tag starts the container release workflow. It checks the version and tests before publishing Linux amd64 and arm64 images to:[^2]

```text
ghcr.io/xjoker/gitwarden:<VERSION>
ghcr.io/xjoker/gitwarden:latest
```

The workflow obtains the repository identity from GitHub and uses its scoped `GITHUB_TOKEN`; no personal access token belongs in the repository. Make the GHCR package public if anonymous pulls are intended. The image must actually be published before users can pull it.

Verify the registry manifest includes both architectures and compare the running `/health` response with the release version and commit. Prefer a version tag for deployments. Keep the data volume when replacing a container; see [Deployment](Deployment).

The build workflow follows Docker's documented [multi-platform GitHub Actions flow](https://docs.docker.com/build/ci/github-actions/multi-platform/).

## Wiki

[docs/wiki/Home.md](https://github.com/xjoker/GitWarden/blob/main/docs/wiki/Home.md) is the maintained user-guide entry point. It is readable directly in the repository without enabling GitHub Wiki.

To populate GitHub Wiki, enable it and create its first page in GitHub. Clone the Wiki repository locally, copy the Markdown files from `docs/wiki/` into that checkout. Before committing, adjust repository-relative image links to point to the public repository's raw image URLs and adjust README/CONTRIBUTING links to their public repository URLs. Review the rendered pages, then publish the Wiki separately. Publishing a source-code branch does not publish the separate Wiki repository.[^6]

[^1]: **Wiki correction (1/2).** The source `docs/Publishing.md` still reads "Choose the public repository owner/name." — an outdated placeholder. The repository is `xjoker/GitWarden` (`git remote` of the main repository: `https://github.com/xjoker/GitWarden.git`). `.github/workflows/ci.yml` does not hard-code the name; it derives the image from `ghcr.io/${GITHUB_REPOSITORY,,}`, which for this repository is `ghcr.io/xjoker/gitwarden`. The rest of that step (license) is unchanged from the source.
[^2]: **Wiki correction (2/2).** The source shows the placeholders `ghcr.io/<owner>/<repository>:<VERSION>` and `ghcr.io/<owner>/<repository>:latest`. Replaced with the actual image `ghcr.io/xjoker/gitwarden`, verified against the `release` job in `.github/workflows/ci.yml` (`image=ghcr.io/${GITHUB_REPOSITORY,,}`, tags `:<version>` and `:latest`), and consistent with `docs/wiki/Deployment.md`.
[^3]: **Wiki status update (step 3).** Done: [GitHub Actions run 38846917227](https://github.com/xjoker/GitWarden/actions/runs/38846917227) for tag `v20261016.1` (commit 4a5acbc) succeeded on 2026-10-16, 11:43–11:48 UTC+8. All four jobs succeeded: tests, the amd64 and arm64 container builds, and the release-image publish.
[^4]: **Wiki status update (step 4, private vulnerability reporting).** Enabled. Source: K, 2026-10-19. The GitHub API (`repos/xjoker/GitWarden/private-vulnerability-reporting`) also returned `{"enabled":true}` at 2026-10-19 13:10 UTC+8.
[^5]: **Wiki status update (step 4, About and topics).** **Not done yet.** A read-only `gh api repos/xjoker/GitWarden` at 2026-10-19 13:10 SGT (UTC+8) returned `"description": null` and `"topics": []`. The About text and topics at the top of this page are still proposals.
[^6]: **Wiki status update (Wiki section).** The Wiki is kept, and editing is restricted to collaborators. Source: K, 2026-10-19. The API cannot confirm the edit restriction; it shows only `has_wiki: true`. Pages are being prepared. As of 2026-10-19 13:11 UTC+8 the Wiki repository has no pages (cloning it returns "Repository not found"), and a maintainer will create the first page in the web UI. The procedure text in this section is the unchanged source.

---

Source: docs/Publishing.md
