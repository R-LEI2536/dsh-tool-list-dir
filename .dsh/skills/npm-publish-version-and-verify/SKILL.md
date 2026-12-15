---
name: npm-publish-version-and-verify
description: Publish an already-committed and already-tagged npm package version and verify the registry afterwards — check package.json version and that the release tag points at HEAD, build and test, publish with pnpm publish --no-git-checks --access public using an npm_config_cache inside the workspace, then re-check version and dist-tags.latest with a fresh cache directory and --prefer-online. Use when the user says 发布 npm 新版本 / 发版到 npm / publish the current version, or asks to confirm npm latest already shows the new version.
whenToUse: 用户要把仓库当前版本发布到 npm，或发布后要确认注册表 latest 已是新版本时使用。只推分支或 tag 到 GitHub 用 github-branch-tag-push-merge-ssh443；DSH 插件 rc 升级收尾用 dsh-plugin-rc-upgrade。
---

# Publish a new npm version and verify the registry

Fixed sequence for releasing the version that is already committed and tagged: verify, build, test, publish with a writable cache inside the workspace, then verify past the packument cache.

Placeholders: `@scope/name` = the `name` field of package.json, `X.Y.Z` = its `version` field. Run every command from the package root so `$PWD` and package.json agree.

## Steps

1. Read the version to release. Open `package.json` (read tool) and record `name` and `version`. The version you publish must be exactly this value; if it is not the version the user asked for, stop and ask before changing anything.

2. Verify the tag and HEAD state (read-only commands).

   ```bash
   git status --short --branch
   git log --oneline -8
   git branch -vv
   git rev-parse HEAD origin/main
   git tag --points-at HEAD
   git rev-parse "vX.Y.Z^{commit}"
   git cat-file -t vX.Y.Z
   ```

   Expected: `git tag --points-at HEAD` lists `vX.Y.Z`; `git rev-parse "vX.Y.Z^{commit}"` equals `git rev-parse HEAD`; `git cat-file -t vX.Y.Z` prints `tag` for an annotated tag. If the tag is missing or points elsewhere, fix the tag first with github-branch-tag-push-merge-ssh443. A remote tag comparison (`git ls-remote --tags origin`) only works when SSH is healthy, and npm publishing does not depend on it.

3. Record the registry baseline before publishing.

   ```bash
   pnpm view @scope/name versions 2>&1 | tail -20
   pnpm view @scope/name dist-tags 2>&1 | tail -10
   ```

   Write down the current `latest`. In the recorded run it was `0.4.0` while `0.4.1` was about to be published, which makes a later stale reading easy to recognise as cache lag.

4. Build and test. Both must exit 0; never publish on a failure.

   ```bash
   pnpm run build 2>&1 | tail -15
   pnpm test 2>&1 | tail -20
   ```

5. Make sure the cache directory stays out of git.

   ```bash
   grep -n 'pnpm-cache' .gitignore
   ```

   If nothing matches, add `.pnpm-cache/` to `.gitignore` before continuing. The cache must live inside the repository and stay untracked; `~/.npm` may be read-only and `/tmp` is not acceptable (see Pitfalls).

6. Optional dry run with the workspace cache (skip only when the user has already confirmed publishing).

   ```bash
   npm_config_cache="$PWD/.pnpm-cache/npm" pnpm publish --no-git-checks --access public --dry-run 2>&1 | tail -40
   ```

   Check the packed file list and the version in the tarball metadata.

7. Publish.

   ```bash
   npm_config_cache="$PWD/.pnpm-cache/npm" pnpm publish --no-git-checks --access public 2>&1 | tail -30
   ```

   Expected output includes `📦 @scope/name@X.Y.Z → https://registry.npmjs.org/` and `✅ Published package @scope/name@X.Y.Z`. `--no-git-checks` is required when the tree is dirty or the branch is not the publish branch, and it publishes the working tree as it is — re-read the `git status` output from step 2 first. `--access public` keeps a scoped package publicly readable.

8. Verify the registry with a fresh cache directory and `--prefer-online`.

   ```bash
   npm_config_cache="$PWD/.pnpm-cache/npm-check" npm view @scope/name version dist-tags --json --prefer-online 2>&1 | tail -12
   ```

   A brand-new cache directory plus `--prefer-online` is what bypasses the cached packument. Expected: `"version": "X.Y.Z"` and `"dist-tags": { "latest": "X.Y.Z" }`. The `npm warn Unknown env config "manage-package-manager-versions"` line is harmless noise.

9. Report: old → new version, the publish success line, the verification JSON, and the note that a `pnpm view`/`npm view` run with the old cache can still show the previous version.

## Pitfalls

- A `/tmp` cache is not acceptable: in the recorded session a dry run with `npm_config_cache=/tmp/npm-cache-dsh` was rejected and the user replied only `/tmp？`. Use `.pnpm-cache/npm` inside the workspace instead.
- `~/.npm` may be read-only, so always redirect `npm_config_cache` for both the publish and the later view; do not assume the default cache is usable.
- A stale version right after a successful publish is cache lag, not a failed publish: `pnpm view` and `npm view` both returned `0.4.0` after `0.4.1` was published. Do not republish to work around it; re-check with a fresh cache directory and `--prefer-online`.
- `--no-git-checks` publishes whatever is in the working tree, including untracked files that the package files glob. Confirm `git status` shows nothing you do not want shipped inside the tarball.
- `git ls-remote --tags origin` can fail with `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf` and `无法读取远程仓库`. That is an SSH config problem covered by github-branch-tag-push-merge-ssh443, and it does not block npm publishing.
- Do not treat the dry run as the build/test gate: build and tests are separate and must pass on their own.

## Verification

- `pnpm publish` printed the `✅ Published package @scope/name@X.Y.Z` line for the intended version.
- `npm view --prefer-online` with a fresh cache directory prints `version` and `dist-tags.latest` both equal to the package.json version.
- The first `pnpm view`/`npm view` after publishing may still show the previous version; that observation alone is not evidence of failure.
