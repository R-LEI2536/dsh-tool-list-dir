# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.6] - 2026-12-20

### Changed
- [Executed] Pin the four DSH dev dependencies to `0.3.0-rc.4`; move `@deepseek-ai/cordis` from `4.2.0` to `4.2.1` and `@deepseek-ai/schemastery` from `3.20.0` to `3.20.1`. Regenerate the tracked `pnpm-lock.yaml` with `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`; the whole `@deepseek-ai/dsh-*` closure resolves to `0.3.0-rc.4` and no `0.3.0-rc.2` resolution remains.
- [Source] Keep all four DSH peers at `^0.2.2-rc.1 || ^0.3.0-rc.2`. The range still admits `0.3.0-rc.4`, and the cordis `^4.0.5` / schemastery `^3.18.5` peer ranges still cover `4.2.1` / `3.20.1`; no peer range changes.
- [Executed] `src/` is unchanged, and the rebuilt `lib/` is byte-identical to 0.4.5 (`git diff -- lib` is empty). [Source] The rc.2 -> rc.4 corridor adds `working-directory-context` `required` and `tool-registry-native` `allow` (used by the official chat preset) and moves CUA defaults, but this plugin consumes only `defineTool`, `ctx.tools.register`, `ctx.fs.resolve` / `listDir`, `ctx.systemPrompt.section` and `ctx.workingDirectory.ensure`; the upgrade guide §1.3 and §4.3 record those surfaces as intact. [Executed] `tsc --noEmit` and `tsc` succeed against the rc.4 declarations, which closes the source-change question for this tree.

### Compatibility
- [Executed] On Node `v26.15.0` with pnpm `11.28.5`, `pnpm test` (which rebuilds via `tsc`) passes 9/9 smoke tests; `pnpm peers check` reports no issues; the four generated files are byte-identical to 0.4.5.
- [Executed] The real `evaluatePluginCompatibility` from an isolated `.pnpm-cache/gate` install of `@deepseek-ai/dsh-app-boot@0.3.0-rc.4` accepts this manifest at target runtime `0.3.0-rc.4` and at previous runtime `0.3.0-rc.2`. All three controls are rejected at their intended runtime: an exact old peer, an exact old `engines.dsh`, and an exact target `engines.dsh` on the previous runtime. The app-boot package was imported only for this gate; no rc.4 host was started.
- [Source] This host tool uses none of the guide's changed chat/CUA configuration surfaces. [Unverified] A live mount and `list_directory` call on a `0.3.0-rc.4` host, including relative paths after a Host directory change, still remain to be tested.

## [0.4.5] - 2026-12-15

### Changed
- [Executed] Pin the four DSH dev dependencies to `0.3.0-rc.2`; cordis stays at `4.2.0` and schemastery at `3.20.0`. Regenerate the tracked `pnpm-lock.yaml` with `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`; the whole `@deepseek-ai/dsh-*` closure resolves to `0.3.0-rc.2` and no `0.3.0-rc.1` resolution remains.
- [Source] Change all four DSH peers to `^0.2.2-rc.1 || ^0.3.0-rc.2`. The previous `^0.3.0-rc.1` range already admitted `0.3.0-rc.2`, but `^0.3.0-rc.2` records the target rc as the 0.3.0 support floor; `0.3.0-rc.1` is no longer in the declared range. Cordis and schemastery peer ranges stay wide and unchanged.
- [Executed] The 0.4.4 version was already released for DSH `0.3.0-rc.1`, so this alignment takes `0.4.5` instead of reusing `0.4.4`.
- [Executed] `src/` is **unchanged**, and the rebuilt `lib/` is byte-identical to 0.4.4 (`git diff -- lib` is empty). [Source] The rc.1 -> rc.2 corridor changes are docs, CUA package moves and version bumps (upgrade guide §1.1-§1.2); the consumed API surface stayed the same. [Executed] The guide's removed/renamed symbol list (`tool-executor-native` / `tool-executor-ptc` / `setExecutor` / `createRunCodeTool` / `subagentModelSelectionPolicy` / `ROUTE_POLICY_KEY`, legacy React APIs and `client-ui-primitives` / `client-ui-slots`) was grepped across `src/`, `test/` and `cordis.patch.yml`: **zero matches**. [Source] This plugin only consumes `defineTool`, `ctx.tools.register`, `ctx.fs.resolve` / `listDir`, `ctx.systemPrompt.section` and `ctx.workingDirectory.ensure`, which the guide §3.5 records as intact.
- [Source] Deployment note: a hand-built composition needs a root tool registry row such as `tool-registry-native` (formerly `tool-executor-native`); the target host requires Node `^24.22.3 || >=26.13.1` (upgrade guide §4.5, §1.4).

### Compatibility
- [Executed] On Node `v26.15.0`, `pnpm test` rebuilds the plugin with the `0.3.0-rc.2` declarations and passes 9/9 smoke tests; the rebuilt `lib/` is byte-identical to 0.4.4. `pnpm peers check` is clean.
- [Executed] The real `evaluatePluginCompatibility` from an isolated `.pnpm-cache/gate` install of `@deepseek-ai/dsh-app-boot@0.3.0-rc.2` accepts this manifest at runtimes `0.3.0-rc.2`, `0.2.2-rc.1` and `0.2.2-rc.3`, and rejects `0.2.1-rc.5` and `0.2.0-rc.2`. All three controls are rejected: an exact old peer, an exact old `engines.dsh`, and an exact target `engines.dsh` at the old runtime.
- [Source] This host tool uses none of the guide's removed registry, client or subagent APIs. [Unverified] A live mount and `list_directory` call on a `0.3.0-rc.2` host, including relative paths after a Host directory change, still remains to be tested.

## [0.4.4] - 2026-12-14

### Changed
- Pin the four DSH dev dependencies to `0.3.0-rc.1`, cordis to `4.2.0` and schemastery to `3.20.0`; regenerate the tracked `pnpm-lock.yaml` with the release-age override and a writable local store.
- Change all four DSH peers to `^0.2.2-rc.1 || ^0.3.0-rc.1`. The former `^0.2.1-rc.1` range does not admit `0.3.0-rc.1`; support now starts at `0.2.2-rc.1`. Cordis and schemastery peer ranges remain wide and unchanged.
- Update the custom-composition note to `tool-registry-native` and describe directory changes through Host actions on DSH `0.3.0-rc.1`.

### Compatibility
- [Executed] On Node `v26.15.0`, `pnpm test` rebuilds the plugin with the target declarations and passes 9/9 smoke tests; `pnpm peers check` reports no issues. Source code is unchanged and all four rebuilt `lib/` files are byte-identical to 0.4.3. The lockfile contains no old `0.2.x` DSH resolutions.
- [Executed] The real `evaluatePluginCompatibility` from an isolated local install of `@deepseek-ai/dsh-app-boot@0.3.0-rc.1` accepts runtimes `0.3.0-rc.1`, `0.2.2-rc.1` and `0.2.2-rc.3`; rejects `0.2.1-rc.5` and `0.2.0-rc.2`; and rejects all three controls (exact old peer, exact old engine, exact target engine at the old runtime).
- [Source] This Host tool uses none of the guide's removed registry, client or subagent APIs. The target Host requires Node `^24.22.3 || >=26.13.1`.
- [Unverified] Smoke tests use a fake cordis context. Live mounting and `list_directory` after a Host directory change on `0.3.0-rc.1` remain to be tested.

## [0.4.3] - 2026-11-14

### Changed
- Dev dependencies now pin the DSH `0.2.2-rc.3` cohort: `@deepseek-ai/dsh-tools`, `@deepseek-ai/dsh-fs`, `@deepseek-ai/dsh-system-prompt` and `@deepseek-ai/dsh-working-directory` moved from exact `0.2.2-rc.1` to exact `0.2.2-rc.3`, and `pnpm-lock.yaml` was regenerated with `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`. The release-age override is deliberate: rc.3 was published less than 24 hours before this install (`2026-11-13T07:45Z`), inside pnpm 11's default 1440-minute window, so the install passed `--config.minimumReleaseAge=0` (upgrade guide §2 Step 1) instead of relying on the default release-age handling. The regenerated lockfile was then verified to resolve the **whole** `@deepseek-ai/dsh-*` closure at `0.2.2-rc.3`, not only the four direct dev pins.
- `src/` is **unchanged**, and the rebuilt `lib/` is byte-identical to 0.4.2 (`git diff -- lib` is empty). The rc.1 → rc.3 corridor's changed surfaces (most breaking; the `hoc` slot kind and structured approval `error.info` are additive) — CSS anchored menus (`useAnchoredPosition` / `AnchoredPositionOptions` / `Menu.getAnchorRect`), `ProcessActivity.context`, macOS window-drag regions, session-header menus, the Team/subagent tool rewrite (`spawn_teammate` removal, `agent_id` → `agent`, the new `list_agents` row format, `team_task_*` owner names), `subagent/catalog` v3, the skill directory collapsing to `dsh-doc`, agent runtime ownership, the subagent service API, sandbox / web-search / LLM-error / PTC / plugin-manager `updatable` → `update` / `Session.append` overloads, and the Office, CUA, Forge, terminal and account rewrites — are all surfaces this single host tool plugin never touches. It consumes only `defineTool`, `ctx.tools.register`, `ctx.fs.resolve` / `listDir`, `ctx.systemPrompt.section` and `ctx.workingDirectory.ensure`; the upgrade guide's §4.5 records all five as unchanged and its §5 independently lists `defineTool` / `ctx.tools.register` and `systemPrompt.section` as unchanged, and the guide's §8.3 open question ("is zero source change really true against rc.3?") is now closed by an executed `tsc` against the rc.3 declarations.
- The guide's removed/renamed symbol list (its §2 Step 4: `useAnchoredPosition` / `AnchoredPositionOptions` / `getAnchorRect`, `spawn_teammate`, `agent_id`, `listBundles` / `updatable` / `updateBundle`, `SessionProjectionStateMap` / `cachedSnapshot`, the three retired composition skill names, `ParentAgent` / `isOwnedBy` / `interruptByParent`, `SandboxUnsupportedPolicyError` / `LlmErrorCode` / `officeToPdf`, `dsh-invariants`, `dsh-deepseek-model-label-1017`) was grepped across `src/`, `test/` and `cordis.patch.yml`: **zero matches**. This plugin has no client, analytics, slot, menu or window-drag surface, does not replace a `tools` row, names no Team/subagent tools in its prompt text, imports no sandbox / LLM / Office / plugin-manager surface, and subclasses no loader internals — so none of those names can be a hit here.
- Deployment note: if this plugin is mounted in a hand-built composition instead of the default `dsh-base` (which mounts `tool-executor-native`), confirm the executor row is present — without it the registered tool has nothing to execute it (upgrade guide §4.5).

### Compatibility
- Peer ranges are deliberately **unchanged** at `^0.2.1-rc.1` for the four dsh peers. That range admits every prerelease from `0.2.1-rc.1` onward through the whole `0.2.2` line (`0.2.2-alpha.*` and `0.2.2-rc.*` both pass; the earlier `0.2.1-alpha.*` sit below the range's lower bound and are rejected), so one released artifact keeps working on both a `0.2.2-rc.1` and a `0.2.2-rc.3` host; an exact peer pin would only ever satisfy the one runtime it names.
- Verified against the gate implementation shipped by the **target tree itself**: `evaluatePluginCompatibility(manifest, {}, '0.2.2-rc.3')` from `deepseek-harness-dsh-v0.2.2-rc.3/packages/boot/app-boot/lib/index.js` (bundled `semver` 7.8.5) returns `undefined`, i.e. compatible.
- Controls prove the gate is not tautological: a peer pinned to exact `0.2.2-rc.1` is **rejected** at runtime `0.2.2-rc.3`; a `0.2.0-rc.2` runtime is **rejected**; and a bare `^0.2.1` peer is **rejected** at `0.2.1-rc.5`. Runtimes `0.2.1-rc.5` and `0.2.2-rc.1` both **pass**, which is exactly what the wide peer range buys.
- `pnpm test` (whose `pretest` runs `tsc` first) passes 9/9 on the rebuilt `lib/`; the suite drives a fake cordis context, so it exercises the artifact rather than an rc.3 host, and `pnpm peers check` reports no peer issues. Built and tested on Node v24.18.0; DSH `0.2.2` keeps `engines.node` at `>=24.9.0`.
- **Host first, plugin second.** A `0.2.2-rc.3` host admits this row; any runtime older than `0.2.1-rc.1` (for example `0.2.1-alpha.5` or `0.2.0-rc.2`) is rejected by the gate, so its profile row would be disabled. No session or SQLite migration is involved (Session format stays 4, SQLite schema stays 1).

## [0.4.2] - 2026-11-05

### Changed
- Dev dependencies now pin the DSH `0.2.2-rc.1` cohort: `@deepseek-ai/dsh-tools`, `@deepseek-ai/dsh-fs`, `@deepseek-ai/dsh-system-prompt` and `@deepseek-ai/dsh-working-directory` moved from exact `0.2.1-rc.5` to exact `0.2.2-rc.1`, and `pnpm-lock.yaml` was regenerated (`pnpm install --store-dir=.pnpm-cache/v11`).
- `@deepseek-ai/cordis` moved from `~4.0.5` to `^4.0.5` (peer) with an exact `4.1.0` dev pin, and `@deepseek-ai/schemastery` from `~3.18.5` to `^3.18.5` (peer) with an exact `3.19.0` dev pin. DSH `0.2.2-rc.1` ships cordis `4.1.0` / schemastery `3.19.0`; every dsh package this plugin depends on peers on cordis `~4.1.0`, and the packages that use schemastery carry it as a dependency `~3.19.0` (none declares it as a peer). The old tilde ranges cannot admit those versions at all (`~3.18.5` stops below `3.19.0`), and a plain reinstall of `^4.0.5` / `^3.18.5` keeps the already-locked `4.0.5` / `3.18.5` because both still satisfy the range — hence the exact dev pins. `pnpm peers check` is clean, so `lib/` is typechecked against the same cordis/schemastery declarations the target runtime ships. Neither name participates in the compatibility gate.
- `src/` is **unchanged**, and the rebuilt `lib/` is byte-identical to 0.4.1 (`git diff -- lib` is empty). The rc.5 → 0.2.2-rc.1 corridor's breaking changes — the tool-executor split and the `dsh-tools` `mode` removal, `system-prompt/assemble` no longer carrying `tools`, `MenuTarget` → `ContextMenuTarget`, the `dsh-tool-subagent-control/list-agents` subpath removal, bundle lists moving to `@deepseek-ai/dsh-official-bundles`, the loader `EntryTree`/Include rework, the model-badge package removal, and the Schedule/projection rewrites — are all surfaces this single host tool plugin never touches. It only consumes `defineTool`, `ctx.tools.register`, `ctx.fs.resolve` / `listDir`, `ctx.systemPrompt.section` and `ctx.workingDirectory.ensure`, whose signatures did not change.

### Compatibility
- Peer ranges stay wide at `^0.2.1-rc.1`, which admits every `0.2.1` prerelease and, under the gate's `includePrerelease: true`, `0.2.2-rc.1` as well. Measured with the real function — `evaluatePluginCompatibility(manifest, {}, '0.2.2-rc.1')` from `@deepseek-ai/dsh-app-boot`, with the installed host's bundled `semver` 7.8.6 — this manifest is **compatible**. Controls: a peer pinned to exact `0.2.1-rc.5` is rejected, and a `0.2.0-rc.2` runtime is rejected. The function came from the still-installed `0.2.1-rc.5` host (`0.2.2-rc.1` is not installed on this machine); the rc.1 tree's `plugin-compatibility.ts` was read and its predicate is a one-line `semver.satisfies(runtimeVersion, range, { includePrerelease: true })` helper.
- The upgrade guide's §1.1 table marks bare `^0.2.1` / `~0.2.1` / `>=0.2.1` as rejected at `0.2.2-rc.1`. The **executed** gate says otherwise: all three pass, because `0.2.2-rc.1` sorts above `0.2.1` numerically and `includePrerelease` lifts the prerelease exclusion. They are rejected on any runtime that sorts below `0.2.1` — measured rejected at both `0.2.1-rc.5` and `0.2.0-rc.2` — so the guide's ❌ holds there, not at `0.2.2-rc.1`. The wide range is still the right declaration because it survives a host rollback; the correction is that the guide's row is runtime-specific, not a general law.
- `pnpm test` (whose `pretest` runs `tsc` first) passes 9/9 against the `0.2.2-rc.1` declarations.
- **Host first, plugin second.** A `0.2.2-rc.1` host satisfies `^0.2.1-rc.1`; a `0.2.0-rc.2` host still has this row disabled by the gate. DSH `0.2.2` also raises `engines.node` to `>=24.9.0` (from `^22.19.0 || >=24.0.0`); this release was built and tested on Node v24.18.0. No session/SQLite migration is involved — Session format stays 4 and the SQLite schema stays 1.

## [0.4.1] - 2026-11-01

### Changed
- Dev dependencies now pin the DSH `0.2.1-rc.5` cohort: `@deepseek-ai/dsh-tools`, `@deepseek-ai/dsh-fs`, `@deepseek-ai/dsh-system-prompt` and `@deepseek-ai/dsh-working-directory` moved from `^0.2.1-rc.1` to `0.2.1-rc.5`, and `pnpm-lock.yaml` was regenerated (`pnpm install --store-dir=.pnpm-cache/v11`). Previously `tsc` typechecked against the `0.2.1-rc.1` declarations, so a local build proved nothing about the newer runtime. Dev pins are not read by the compatibility gate — only `engines.dsh` and DSH peers are.
- Peer ranges are deliberately **unchanged** at `^0.2.1-rc.1`. That single range admits every `0.2.1` prerelease from `rc.1` through `rc.5` and later; pinning a peer to `0.2.1-rc.5` (or any exact version) would fail the gate on the next rc.
- `src/` is **unchanged**. The rc.2 → rc.5 corridor's breaking changes (`send_button_click.is_new_session`, the widened `TooltipSide` / `sidebar_menu_click.menu_name` unions, reasoning `rawText`, New Session blank-session reuse, the `ui-entry-customization` actions slots) are all web-client / analytics surfaces this host tool plugin never touches. Rebuilding `lib/` against the rc.5 declarations is byte-identical to the 0.4.0 build: the consumed tool APIs (`defineTool`, `ctx.tools.register`, `ctx.fs.resolve`/`listDir`, `ctx.systemPrompt.section`, `ctx.workingDirectory.ensure`, `presentCall`) did not change.

### Compatibility
- Runtime requirement is unchanged and still satisfied by `0.2.1-rc.5`. Verified against the gate implementation itself: `evaluatePluginCompatibility(manifest, {}, '0.2.1-rc.5')` from the runtime's `@deepseek-ai/dsh-app-boot` returns *compatible*, and the controls behave as the upgrade guide predicts — `^0.2.1-rc.1` and `>=0.2.0-rc.1 <0.3.0-0` pass, while a peer pinned to `0.2.1-rc.2` or ranged `^0.2.1` is rejected. An exact peer pin only ever satisfies the exact runtime it names (an `0.2.1-rc.5` pin would pass on rc.5 but fail every later rc), which is why the peers stay ranged.
- `pnpm test` (whose `pretest` runs `tsc` first) passes 9/9 against the rc.5 declarations.
- **Host first, plugin second.** A `0.2.1-rc.5` host satisfies `^0.2.1-rc.1`; a `0.2.0-rc.2` host still disables this row. Nothing in this release needs a host-side migration, and no session/SQLite data migration is involved (the corridor keeps `SESSION_FORMAT_VERSION` at 4).

## [0.4.0] - 2026-10-18

### Changed
- Moved the peer and dev ranges to the DSH `0.2.1` cohort: `@deepseek-ai/dsh-tools` / `@deepseek-ai/dsh-fs` / `@deepseek-ai/dsh-system-prompt` from `^0.2.0-rc.1` to `^0.2.1-rc.1`, `@deepseek-ai/cordis` from `~4.0.4` to `~4.0.5`, `@deepseek-ai/schemastery` from `~3.18.4` to `~3.18.5`. The single range `^0.2.1-rc.1` admits both the `0.2.1-rc.1` and `0.2.1-rc.2` runtimes; verified with the repository's own semver 7.8.5 under the gate's rule (`semver.satisfies(runtime, range, { includePrerelease: true })` over `@deepseek-ai/dsh*` peer entries only): `0.2.1-rc.1`/`rc.2` pass, `0.2.0-rc.2` is rejected.
- Relative `path` now resolves against the Session's **current** working directory through `ctx.workingDirectory.ensure(exec.agent, exec.signal)` instead of `exec.agent?.session.header.cwd`. As of DSH 0.2.1 `Session.header.cwd` is only the original project identity / permission root, so the old source went stale after `working_directory({ cd })`; the new source is the one `@deepseek-ai/dsh-tool-fs` uses (`packages/fs/tool-fs/src/session-cwd.ts`). Non-agent calls still omit `cwd` and leave the directory to the filesystem backend.
- `inject` now includes `workingDirectory`. The prompt-section comment no longer cites DSH 0.1.5; the tool band itself is unchanged (`TOOL_EDIT` 1300 / `TOOL_GLOB` 1400 in `SECTION_ORDERS`, band 1000–2900), so the default `order: 1350` still sits between them.
- Dev dependencies resolved to the `0.2.1-rc.1` cohort rather than `rc.2`: pnpm's registry release-age policy holds back the newer prerelease. The shipped **range** admits `rc.2`, and `dsh-tools` / `dsh-fs` / `dsh-system-prompt` / `dsh-working-directory` carry no breaking type change between the two prereleases (their declarations consumed here were compared one by one).

### Added
- `@deepseek-ai/dsh-working-directory` as a peer and dev dependency. It is new in 0.2.1; `@deepseek-ai/dsh-base` mounts its row, so any profile built on the base bundle provides the service.
- `test/smoke.test.mjs` plus `test` / `pretest` scripts: a zero-dependency `node:test` suite that runs against the built `lib/` and asserts the tool contract (name, parameters, prompt section, `presentCall`), working-directory resolution for agent and non-agent calls, sort-before-truncation, `ignore`/`ignored`, and the empty-versus-filtered wording.

### Removed
- The stale npm `package-lock.json` (version `0.2.3`, still pinned to the `0.1.0-rc.7` cohort). The repository is pnpm-managed; `package-lock.json` is now git-ignored so a stray `npm install` cannot land a second lockfile.

### Compatibility
- **The plugin is disabled on a 0.2.0-rc.2 host.** `^0.2.1-rc.1` does not satisfy that runtime, so app-boot rewrites the profile row to `disabled` (a bundle row would skip the whole package). Upgrade the host to `0.2.1-rc.1`/`rc.2` before installing 0.4.0 — host first, plugin second.
- No other contract changed within the corpus covered by the 0.2.1-rc.2 upgrade guide: `defineTool`, `ctx.tools.register`, `ctx.fs.resolve`/`listDir`, `ctx.systemPrompt.section`, the `presentCall` shape, and `SECTION_ORDERS` are all unchanged. This plugin has no `./invariant` import, no `mode: both` / `backgroundMode` / `{{cwd}}` / `dshHome` / `webRuntime` configuration, and no web-client surface.

## [0.3.3] - 2026-10-03

### Changed
- Every model- and user-facing string now calls a listed thing an **item**. The rendered block previously used two nouns for one thing: the truncation line said `items` while the `Total:` line said `entries`. The three remaining render sites (`Total:`, `[N items hidden by ignore patterns]`, and the filtered-empty sentence), the tool `description`, and the `ignore` parameter description were all aligned on `item`/`items`.
- The `plural()` doc example moved from `entry`/`entries` to `directory`/`directories`, a plural still exercised in the output.
- The `entries` JSON field name and the internal identifiers are **unchanged**. Renaming the field would break the tool's output contract for a wording cleanup.

## [0.3.2] - 2026-10-03

### Fixed
- Rendered counts used the plural noun for a count of one: `Total: 3 entries (1 directories, 2 files)`. Every counted noun now agrees with its number. The fix covers all seven sites, not only the `Total:` line: `Listed <N> items`, `[<N> items truncated]`, `[<N> entries hidden]`, and the `entries` / `directories` / `files` / `others` clauses.
- The `plural(count, singular, plural)` helper requires both forms explicitly. A default of `singular + "s"` silently produced `entrys`, which the verification caught.

### Changed
- The filtered-empty sentence is now `Directory <path> is not empty. The ignore patterns hid <N> entries.` (was `All <N> entries were hidden by ignore patterns.`). The past-tense `hid` does not change form with the count, so one helper covers every number; the previous wording needed `was`/`were` agreement and produced the awkward `All 1 entry was hidden`.

## [0.3.1] - 2026-10-03

### Fixed
- An empty listing rendered as two adjacent separator rules with no body between them, plus a `Total: 0 entries (0 directories, 0 files)` line. It now renders one plain sentence: `Directory <path> is empty.`

### Changed
- An empty result caused by `ignore` no longer reads as an empty directory. When `ignore` hid every entry, the output is `Directory <path> is not empty. All <N> entries were hidden by ignore patterns.` instead of the empty-directory sentence. Reporting "empty" there would contradict the `ignored` field added in 0.3.0 and lead the model to conclude the directory holds nothing. `All <N>` is exact in this branch: `total === 0` with `ignored === N` implies the pre-filter listing held exactly N entries.
- Non-empty listings are byte-identical to 0.3.0 (verified against the committed build).

## [0.3.0] - 2026-10-03

### Added
- `ignore` parameter on `list_directory`: an array of glob patterns matched against **entry basenames** (`*` and `?` are the only wildcards, every other character is literal), mirroring qwen-code's `list_directory` semantics so a pattern means the same thing in both harnesses. Matching entries are omitted from the listing. Patterns are compiled once per call, not once per entry.
- `ignored` field in the tool output (optional, present only when `> 0`): the number of entries hidden by `ignore`. Without it the model cannot tell "entry does not exist" from "entry was filtered out". The rendered output gains a matching `[N entries hidden by ignore patterns]` line.

### Fixed
- Sort now happens **before** truncation. Previously `execute` sliced `ctx.fs.listDir`'s raw order to `maxEntries` and only sorted inside `render`, so any directory with more than `maxEntries` entries showed an arbitrary slice with directories and files interleaved — defeating the advertised directories-first ordering. The comparator moved into `execute` (single source of truth) and `render` no longer re-sorts.
- `stats` now counts the **listed** (post-filter) set, so `stats.total` always equals the number of entries actually returned.

## [0.2.7] - 2026-10-02

### Changed
- Bumped the three `@deepseek-ai/dsh-*` peer+dev ranges from `^0.1.7-rc.1` to `^0.2.0-rc.1` so the plugin passes the DSH 0.2.0-rc.2 plugin compatibility gate (`packages/boot/app-boot/src/plugin-compatibility.ts`: it evaluates `peerDependencies` only, with `includePrerelease`, so `^0.1.7-rc.1` = `>=0.1.7-rc.1 <0.2.0-0` is rejected by a `0.2.0-rc.2` runtime and the row would be disabled). The new range admits `0.2.0-rc.1`/`rc.2`/`rc.3` and `0.2.x` stable, and still rejects `0.3.0`.
- `@deepseek-ai/cordis` (`~4.0.4`) and `@deepseek-ai/schemastery` (`~3.18.4`) are unchanged: the gate skips non-`dsh-*` names, and both are byte-identical between 0.1.7-rc.2 and 0.2.0-rc.2.
- `src/` is unchanged; typecheck against the `0.2.0-rc.2` type surface passes and `lib/` output stays byte-identical. All consumed APIs (`ctx.systemPrompt.section`, `ctx.tools.register`/`defineTool`, `ctx.fs.resolve`/`listDir`, `exec.agent?.session.header.cwd`) are unchanged in 0.2.0-rc.2, and `SECTION_ORDERS` still places `TOOL_EDIT` / `TOOL_GLOB` at 1300 / 1400, so the default `order: 1350` slot is unchanged.
- Refreshed `pnpm-lock.yaml` from the `0.1.7-rc.2` to the `0.2.0-rc.2` cohort.

## [0.2.6] - 2026-09-29

### Changed
- Bumped peer/dev dependencies to support DSH `0.1.7-rc.1+`: `@deepseek-ai/dsh-tools`, `@deepseek-ai/dsh-fs`, `@deepseek-ai/dsh-system-prompt` from `^0.1.5-rc.1` to `^0.1.7-rc.1` (admits `0.1.7-rc.2` and future stable; `^0.1.7`/`~0.1.7`/`>=0.1.7` would reject prereleases under semver 7.8.5 + `includePrerelease`).
- Corrected `@deepseek-ai/cordis` to `~4.0.4` and `@deepseek-ai/schemastery` to `~3.18.4` — the previous `^0.1.5-rc.1` was never satisfiable (those packages publish only `4.0.x` / `3.18.x`; the DSH 0.1.7-rc.2 host and all first-party packages use `~4.0.4` / `~3.18.4`).
- `src/` is unchanged: typecheck against the `0.1.7-rc.2` type surface passes and `lib/` output is byte-identical, confirming all consumed APIs (`ctx.systemPrompt.section`, `ctx.tools.register`/`defineTool`, `ctx.fs.resolve`/`listDir`, `exec.agent?.session.header.cwd`) are compatible with DSH 0.1.7-rc.2.

## [0.2.5] - 2026-09-11

### Changed
- Bumped all `@deepseek-ai/*` peer and dev dependencies from `*` to `^0.1.5-rc.1` so the plugin actually resolves against DSH 0.1.5 (the prior `*` could not resolve to a prerelease tag like `0.1.5-rc.1` under default node-semver semantics).
- Updated wording that referenced "DSH 0.1.2's tool description band" to 0.1.5 in `src/index.ts`, `README.md`, and `README.zh.md`. The 1000-2900 tool band and the default `order: 1350` slot are unchanged in 0.1.5.

## [0.2.4] - 2026-09-04

### Fixed
- Bumped `tool:list_directory` prompt section order default from `100` to `1350` so the section renders inside DSH 0.1.2's tool description band (1000-2900), between `TOOL_EDIT` (1300) and `TOOL_GLOB` (1400), alongside other filesystem tools. The previous `100` placed the section in the SDK/cross-tool guidance band (100-199), where it collided with `tools:sdk` and friends. The same band convention is documented in `dsh-more-agentpresets` 1.3.0/1.3.1, which bumped preset section orders out of the 1000-2900 tool band for the same DSH 0.1.2 release.

## [0.2.0] - 2026-08-20

### Changed
- Changed package name to scoped package `@rh854lkjd/dsh-tool-list-dir` for npm publishing
- Updated README with npm installation instructions
- Simplified configuration examples in documentation
- Added package.json metadata (keywords, repository, bugs, homepage, author)

### Fixed
- Fixed `cordis.patch.yml` inclusion in npm package

## [0.1.0] - 2026-08-15

### Added
- Initial release
- `list_directory` tool with smart sorting (directories first, then files)
- Statistics display (total count, files, directories)
- Configurable truncation limit (default: 100 entries)
- Type and size information for entries
- System prompt guidance for the model
- Plugin configuration support (`order`, `guidance`, `maxEntries`)
- MIT License
- README in English and Chinese

[0.4.6]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.2.7...v0.3.0
[0.2.7]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.2.0...v0.2.4
[0.2.0]: https://github.com/R-LEI2536/dsh-tool-list-dir/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/R-LEI2536/dsh-tool-list-dir/releases/tag/v0.1.0
