# 待办

## 1. 复制仓库 ✅
- [x] 复制本仓库（dsh-tool-list-dir）作为新插件的起点
- [x] 新仓库改名：package name、cordis.patch.yml、README、repository

## 2. 做成工具集 ✅
- [x] 保留 list_directory
- [ ] 后续可继续加工具

## 3. 与 qwen-code 的架构与性能对比 ✅
对比对象：`ref_codes/qwen-code-main/packages/core/src/tools/ls.ts` 及其周边（tools.ts / tool-registry.ts / permission-manager.ts / fileDiscoveryService.ts）。
背景：0.3.0 已补齐两项功能差距（先排序再截断、`ignore` 参数 + `ignored` 计数），本次只看**架构**和**性能**。

- [x] 架构差异
  - [x] 工具注册模型：qwen 是 `BaseDeclarativeTool`（每个工具类持有 schema）+ `BaseToolInvocation`（每次调用一个实例），`build()` = 校验 → `createInvocation()`；
        DSH 是 `defineTool()` 声明式定义 + cordis 插件 `apply(ctx)` 注册，参数与输出都编译成 JSON Schema
  - [x] 权限模型：qwen 由工具自带 `getDefaultPermission()` 声明默认值，中央 PermissionManager 只在**有规则命中**时才覆盖；规则可持久化、支持 `Read` 元类别和路径前缀匹配。
        DSH 的工具**无法声明权限**（`ToolCallKind` 只是 UI 图标语义），审批是独立的 `dsh-user-approval` 服务：一次性、必须在回合内、fail-closed、只有 ask/never、没有规则记忆
  - [x] 过滤体系：qwen 有 `FileDiscoveryService`（进程内 `ignore` 库解析 .gitignore/.qwenignore，带缓存但**无失效机制**）；我们完全没有，只有 0.3.0 新增的调用级 `ignore`
  - [x] 错误词汇：DSH `FsError` 结构化 code；qwen `ToolErrorType` 枚举（`ls.ts` 的 `FILE_NOT_FOUND` 分支是死代码）
  - [x] 输出契约：**最大结构差异** —— DSH 在注册表里用 `output.schema` 校验 execute 返回值（不合法直接 `ToolOutputError`）；
        qwen 只校验输入参数，返回值是 `llmContent` + `returnDisplay` 两个无类型字符串，不做任何校验
- [x] 性能差异（实测：10000 条目、热缓存）
  - [x] qwen 逐条目**串行** `await fs.stat`：78.7 ms；同样的事并行做 52.8 ms
  - [x] 纯 `readdir` 2.0 ms；`readdir({withFileTypes:true})` 2.4 ms —— 但 Dirent **不带 size**
  - [x] 结论：`size` 必须靠 stat 拿，所以"带大小的列表"这件事本身就要 ~45–53 ms/万条，两边都躲不掉；
        qwen 真正的额外代价是**串行**，约 1.5×
  - [x] 两边都在**截断前**对全部条目做 stat 和匹配（qwen 上限 100 行，却处理 1 万条）；DSH 的 `listDir` 是全有全无的，我们也无法只 stat 要展示的那 100 条
- [x] 产出结论：**不补 gitignore**
      qwen 的过滤是 harness 级服务（Config 持有的单例、跨工具共享、带缓存），不是工具级功能。
      要在 DSH 里以工具级实现，得自己造：root→leaf 的 .gitignore 发现与嵌套模式重写、`.git/info/exclude`、`!` 否定语义、缓存与失效 —— 而 `listDir` 不提供任何钩子。
      0.3.0 的 `ignore` 参数已经覆盖 80% 场景（node_modules、*.log）且几乎零成本。真要做，应该做进 DSH 的 fs 服务，而不是这个插件。

## 4. 发布 0.3.3 ✅
- [x] `package.json` 版本号 `0.3.2` → `0.3.3`
- [x] 修正两个 README 第 3 行的版本行（一直停在 `0.3.0`）
- [x] `CHANGELOG.md` 补 `[0.3.3]` 一节
- [x] 打 annotated tag `v0.3.3`，指向 `fb506ea`

## 4b. 升级 0.4.0（DSH 0.2.1-rc.2）✅
- [x] peer/dev 抬到 `^0.2.1-rc.1` 队列；新增 `@deepseek-ai/dsh-working-directory`；cordis `~4.0.5`、schemastery `~3.18.5`
- [x] `src/index.ts`：相对路径改走 `ctx.workingDirectory.ensure()`（`session.header.cwd` 在 0.2.1 只是原始项目身份）
- [x] 新增零依赖冒烟测试 `test/smoke.test.mjs` + `pnpm test`
- [x] 删除陈旧的 npm `package-lock.json`（仓库用 pnpm）
- [x] 文档同步：`CHANGELOG` / 两个 `README` / `LESSONS`
- [ ] 发布 0.4.0 前置：宿主升到 0.2.1-rc.1/rc.2（`^0.2.1-rc.1` 在 0.2.0-rc.2 宿主上会被兼容门禁用）

## 4c. 升级 0.4.1（DSH 0.2.1-rc.5）✅
依据：`../deepseek-harness/DSH-0.2.1-rc.5-插件升级指南.md`（rc.2 → rc.5 走廊）。
- [x] §3 必修清单逐条核对：本插件是纯 host 工具插件，无 client/analytics/Tooltip/草稿/推理渲染面，命中 0 条
- [x] peer 保持 `^0.2.1-rc.1`（覆盖 rc.1→rc.5；精确钉只匹配它写的那一版，rc.2 精确钉在 rc.5 上会被拒）
- [x] devDeps 精确抬到 `0.2.1-rc.5`（4 个 dsh 包），`pnpm install --store-dir=.pnpm-cache/v11` 更新 lockfile
- [x] 用 rc.5 声明重新 `tsc`：`lib/` 产物与 0.4.0 逐字节相同（消费的 .d.ts 未变），源码无需改动
- [x] 兼容门实测：用宿主自带 `@deepseek-ai/dsh-app-boot` 的 `evaluatePluginCompatibility(manifest, {}, '0.2.1-rc.5')` 判定 **compatible**；反例（peer 精确钉 `0.2.1-rc.2`、`^0.2.1`）按指南被拒
- [x] `pnpm test` 9/9 通过（pretest 先 tsc）
- [x] 版本与文档：`0.4.0` → `0.4.1`，CHANGELOG / 两个 README / LESSONS 同步
- [ ] 发布 0.4.1 前置：宿主升到 `0.2.1-rc.5`（升级主机必须在 dsh 进程外做，本会话内不做）
- [ ] push 分支 `chore/dsh-0.2.1-rc.5` 与 tag `v0.4.1`（本沙箱未 push）

## 4d. 升级 0.4.2（DSH 0.2.2-rc.1）✅
依据：`../deepseek-harness/DSH-0.2.2-rc.1-插件升级指南.md`（rc.5 → 0.2.2-rc.1 走廊；本插件条目在 §4.5）。
- [x] §3 必修清单逐条核对：纯 host 工具插件，`grep` 词表（`list-agents` / `modelSelectionSettings` / `list_subagent_models` / `maxParallelSubCalls` / `CodeRunFailedError` / `jsonSchemaToTs` / `renderToolsSdk` / `defineContentToolFixture` / `MenuTarget` / `useMenuTarget` / `ctx.menus` / `assembly.tools` / `dsh-invariants` / `dsh-deepseek-model-label-1017` / bundle 清单名 / `EntryTree`）在 `src/` 与 `*.yml` 命中 0 条。不可能是命中面的理由：本插件没有 client/analytics/slot/菜单渲染面，不挂 `tools` 行（`cordis.patch.yml` 只 `insert` 自己一行），不 import 执行器/PTC/测试夹具，不读 `system-prompt/assemble` 的 `tools`，不子类化 `EntryTree`，也不导出 bundle 清单。
- [x] devDeps 精确抬到 `0.2.2-rc.1`（`dsh-tools` / `dsh-fs` / `dsh-system-prompt` / `dsh-working-directory`），`pnpm install --store-dir=.pnpm-cache/v11` 重生成 lockfile
- [x] 底座对齐：`@deepseek-ai/cordis` peer `~4.0.5` → `^4.0.5`、dev 钉 `4.1.0`；`@deepseek-ai/schemastery` peer `~3.18.5` → `^3.18.5`、dev 钉 `3.19.0`。0.2.2-rc.1 全族对 cordis 的 peer 是 `~4.1.0`；schemastery 在 dsh-tools / dsh-system-prompt / dsh-working-directory 等包里是 dependency `~3.19.0`（不是 peer），旧 `~3.18.5` 连它都够不到；放宽范围重装仍会留在 lockfile 里的旧版本，所以 dev 必须精确钉。`pnpm peers check` 已无告警
- [x] 用 0.2.2-rc.1 声明重新 `tsc`：`lib/` 产物与 0.4.1 逐字节相同（消费的 API 签名未变；依赖自身的 `.d.ts` 有重构，如 dsh-tools 把 types 拆成多个子模块，但不影响本插件产物与类型面），源码无需改动
- [x] 兼容门实测：`evaluatePluginCompatibility(manifest, {}, '0.2.2-rc.1')` 判定 **compatible**；对照组：peer 精确钉 `0.2.1-rc.5` 被拒、`0.2.0-rc.2` 运行时被拒
- [x] 记录指南与实测的出入：指南 §1.1 把 `^0.2.1` / `~0.2.1` / `>=0.2.1` 在 `0.2.2-rc.1` 上标为 ❌，实算三门**均通过**（`0.2.2-rc.1` 数值高于 `0.2.1`，`includePrerelease` 只放宽预发布门槛）；这三门在 `0.2.1-rc.5` 与 `0.2.0-rc.2` 这些低于 `0.2.1` 的运行时上都被拒。详见 LESSONS
- [x] `pnpm test` 9/9 通过（pretest 先 tsc）；构建环境 Node v24.18.0，满足 0.2.2 的 `>=24.9.0`
- [x] 版本与文档：`0.4.1` → `0.4.2`，CHANGELOG / 两个 README / LESSONS 同步
- 收尾动作（本提交后执行）：`npm publish` 0.4.2；push `main` 与 annotated tag `v0.4.2`

## 4e. 升级 0.4.3（DSH 0.2.2-rc.3）✅
依据：`../deepseek-harness/DSH-0.2.2-rc.3-插件升级指南.md`（rc.1 → rc.3 走廊；本插件条目在 §4.5）。
- [x] §3 必修清单逐条核对：纯 host 工具插件，指南 §2 Step 4 的废弃/改名符号词表（`useAnchoredPosition`/`AnchoredPositionOptions`/`getAnchorRect`、`spawn_teammate`、`agent_id`、`listBundles`/`updatable`/`updateBundle`、`SessionProjectionStateMap`/`cachedSnapshot`、三个已删 composition skill 名、`ParentAgent`/`isOwnedBy`/`interruptByParent`、`SandboxUnsupportedPolicyError`/`LlmErrorCode`/`officeToPdf`、`dsh-invariants`、`dsh-deepseek-model-label-1017`）在 `src/`、`test/`、`cordis.patch.yml` 命中 0 条。不可能是命中面：本插件没有 client/analytics/slot/菜单/窗口拖动面，不替换 `tools` 行，不在提示词里写 Team/子代理工具名，不 import 沙箱/LLM/Office/plugin-manager，不子类化 loader 内部。
- [x] devDeps 精确抬到 `0.2.2-rc.3`（`dsh-tools`/`dsh-fs`/`dsh-system-prompt`/`dsh-working-directory`），用 `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11` 重生成 lockfile（rc.3 发布于 2026-11-13T07:45Z，本次安装距其不足 24 小时，落在 pnpm 11 默认 1440 分钟 release-age 窗口内，故显式关窗口、不依赖默认处理；本仓用一次性命令行参数，不新增 `pnpm-workspace.yaml`）。lockfile 里整条 `@deepseek-ai/dsh-*` 闭包都解析到 rc.3（`0.2.2-rc.1` 命中 0 次）。
- [x] peer 保持 `^0.2.1-rc.1` 不动（admit `0.2.1-rc.1` 起到整个 0.2.2 线的预发布，`0.2.2-alpha.*`/`0.2.2-rc.*` 均通过；更早的 `0.2.1-alpha.*` 在范围下限之下被拒）；cordis `^4.0.5` / schemastery `^3.18.5` 与 dev 精确钉 `4.1.0` / `3.19.0` 也不需改 —— 指南 §1.3 记录 rc.3 底座与 rc.1 相同（cordis 4.1.0 / schemastery 3.19.0 / loader 1.1.0）。
- [x] 用 rc.3 声明重新 `tsc`：`lib/` 与 0.4.2 逐字节相同（`git diff -- lib` 为空），源码无需改动。指南 §8.3 的待确认项“`dsh-tool-list-dir` 的零源码改动需在 rc.3 上真实 `tsc` 定死”由此关闭。
- [x] 兼容门实算：用目标树自带 `packages/boot/app-boot/lib/index.js` 的 `evaluatePluginCompatibility(manifest, {}, '0.2.2-rc.3')` 判定 **compatible**（内置 semver 7.8.5）。对照组：peer 精确钉 `0.2.2-rc.1` 在 rc.3 上被拒、`0.2.0-rc.2` 运行时被拒、裸 `^0.2.1` 在 `0.2.1-rc.5` 上被拒；`0.2.1-rc.5` 与 `0.2.2-rc.1` 运行时均通过（宽 peer 范围的意义）。
- [x] `pnpm test` 9/9 通过（pretest 先 tsc）；`pnpm peers check` 无告警；Node v24.18.0，满足 `engines.node >=24.9.0`。
- [x] 版本与文档：`0.4.2` → `0.4.3`，CHANGELOG / 两个 README / TODO / LESSONS 同步
- [x] 部署提醒记入文档：自建 composition（非默认 `dsh-base`）要确认执行器行 `tool-executor-native` 存在，否则工具无执行器（指南 §4.5）。
- 收尾动作（本提交后执行）：push `main` 与 annotated tag `v0.4.3`；`npm publish` 0.4.3。

## 4f. 升级 0.4.4（DSH 0.3.0-rc.1）

依据：`/home/hive/projects/dsh-plugin_dev/deepseek-harness/DSH-0.3.0-rc.1-插件升级指南.md`，重点为 §3.1、§3.5、§4.5。

| 必修项 | 涉及文件 | 证据 |
|---|---|---|
| §3.1 版本声明、§4.5 依赖对齐 | `package.json`、`pnpm-lock.yaml` | [实跑] 安装、锁文件核对、真实兼容门 |
| §3.2 Client、§3.3–3.4 preset/bundle 语义 | `src/index.ts`、`cordis.patch.yml` | [源码] 无 Client 或 preset；patch 仅插入本插件行，无 DSH 包依赖 |
| §3.5 工具注册和工作目录服务 | `src/index.ts`、`lib/`、`test/smoke.test.mjs` | [实跑] 目标类型构建及假上下文测试；[未验证] 真实宿主调用 |
| §4.5 自建组合行名与 Node 下限 | 两个 README | [源码] 目标卡片和目标根清单 |

- [x] [实跑] 在独立 worktree 分支升级，主工作区已有改动不混入本轮。
- [x] [实跑] 四个 DSH devDeps 精确钉 `0.3.0-rc.1`；peer 改为 `^0.2.2-rc.1 || ^0.3.0-rc.1`。
- [x] [实跑] 开发底座对齐 cordis `4.2.0` / schemastery `3.20.0`；原 peer `^4.0.5` / `^3.18.5` 保留。目标 `dsh-tools` 的 cordis peer 为 `~4.2.0`，旧 dev 钉 `4.1.0` 不满足；`pnpm peers check` 无问题。
- [x] [实跑] Node `v26.15.0`、pnpm `11.28.5` 下执行 `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`；已跟踪锁文件全部 DSH 解析到 `0.3.0-rc.1`，无 `0.2.x` 版本。
- [x] [实跑] `pnpm test`（pretest 先 `tsc`）9/9 通过；`src/` 无改动，四个重建产物 `git diff -- lib` 为空。
- [x] [实跑] 隔离安装 `.pnpm-cache/gate` 内的 `app-boot@0.3.0-rc.1`，调用真实 `evaluatePluginCompatibility`：目标及 `0.2.2-rc.1` / `0.2.2-rc.3` 通过；`0.2.1-rc.5` / `0.2.0-rc.2` 被拒；精确旧 peer、精确旧 engine、精确目标 engine 配旧运行时三个对照组被拒。此结果不代表启动过新宿主。
- [x] [实跑] 指南废弃符号在 `src/`、`test/`、`cordis.patch.yml` 扫描为 0：`tool-executor-native` / `tool-executor-ptc` / `setExecutor` / `createRunCodeTool` / `subagentModelSelectionPolicy` / `ROUTE_POLICY_KEY` / React 旧 API、类型和导入，以及旧工具注册表读取方法。[源码] 本插件只注册一个 Host 工具，无 Client、子代理、preset 或自建根注册表，因此不消费这些面；`ctx.fs.resolve` 保留，不属于被删除的 `ctx.tools.resolve`。
- [x] [源码] 根据目标 `tool-registry-roots` 与 `working-directory-tool-removed` 卡片，README 写清 `tool-registry-native` 新行名、Host 改变目录及 Node `^24.22.3 || >=26.13.1`；服务 `workingDirectory.ensure` 仍由本插件调用。
- [x] [实跑] 版本、CHANGELOG、双 README 和 LESSONS 同步到 0.4.4，并区分实跑与源码结论。
- [ ] [未验证] 在真实 `0.3.0-rc.1` 宿主挂载，确认 `list_directory` 正常，并验证 Host 改变目录后的相对路径解析。
- [ ] 提交、annotated tag、push 与 npm 发布；本轮成果先保留在 worktree，尚未发布。

## 4g. 升级 0.4.5（DSH 0.3.0-rc.2）

依据：`/home/hive/projects/dsh-plugin_dev/deepseek-harness/DSH-0.3.0-rc.2-插件升级指南.md`，重点为 §3.1、§3.5、§4.5。

| 必修项 | 涉及文件 | 证据 |
|---|---|---|
| §3.1 版本声明、§4.5 依赖对齐 | `package.json`、`pnpm-lock.yaml` | [实跑] 安装、锁文件核对、真实兼容门 |
| §3.2 Client、§3.3–3.4 preset/bundle 语义 | `src/index.ts`、`cordis.patch.yml` | [源码] 无 Client 或 preset；patch 仅插入本插件行，无 DSH 包依赖 |
| §3.5 工具注册和工作目录服务 | `src/index.ts`、`lib/`、`test/smoke.test.mjs` | [实跑] 目标类型构建及假上下文测试；[未验证] 真实宿主调用 |
| §4.5 自建组合行名与 Node 下限 | 两个 README | [源码] 目标卡片和目标根清单 |

- [x] [实跑] 分支改名为 `chore/dsh-0.3.0-rc.2`；0.4.4 已用于 rc.1 发布，因此本轮版本顺延为 0.4.5。
- [x] [实跑] 四个 DSH devDeps 精确钉 `0.3.0-rc.2`；peer 改为 `^0.2.2-rc.1 || ^0.3.0-rc.2`。cordis `4.2.0` / schemastery `3.20.0` 保持不变，原 peer `^4.0.5` / `^3.18.5` 保留。
- [x] [实跑] Node `v26.15.0`、pnpm `11.28.5` 下执行 `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`；已跟踪锁文件整条 DSH 闭包解析到 `0.3.0-rc.2`，`0.3.0-rc.1` 命中 0 次。
- [x] [实跑] `pnpm test`（pretest 先 `tsc`）9/9 通过；`src/` 无改动，四个重建产物与 0.4.4 逐字节相同（`git diff -- lib` 为空）。
- [x] [实跑] 隔离安装 `.pnpm-cache/gate` 内的 `app-boot@0.3.0-rc.2`，调用真实 `evaluatePluginCompatibility`：目标 `0.3.0-rc.2` 及 `0.2.2-rc.1` / `0.2.2-rc.3` 通过；`0.2.1-rc.5` / `0.2.0-rc.2` 被拒；精确旧 peer、精确旧 engine、精确目标 engine 配旧运行时三个对照组被拒。此结果不代表启动过新宿主。
- [x] [实跑] 指南废弃符号在 `src/`、`test/`、`cordis.patch.yml` 扫描为 0：`tool-executor-native` / `tool-executor-ptc` / `setExecutor` / `createRunCodeTool` / `subagentModelSelectionPolicy` / `ROUTE_POLICY_KEY`、React 旧 API 与 `client-ui-primitives` / `client-ui-slots`。[源码] 本插件只注册一个 Host 工具，无 Client、子代理、preset 或自建根注册表，因此不消费这些面。
- [x] [源码] 自建组合需提供 `tool-registry-native` 根工具注册表行；目标宿主要求 Node `^24.22.3 || >=26.13.1`。
- [x] [实跑] 版本、CHANGELOG、双 README、TODO 和 LESSONS 同步到 0.4.5，并区分实跑与源码结论。
- [ ] [未验证] 在真实 `0.3.0-rc.2` 宿主挂载，确认 `list_directory` 正常，并验证 Host 改变目录后的相对路径解析。
- [ ] 提交、annotated tag、push 与 npm 发布；本轮成果先保留在 worktree，尚未发布。

## 4h. 升级 0.4.6（DSH 0.3.0-rc.4）

依据：`/home/hive/projects/dsh-plugin_dev/deepseek-harness-dsh-v0.3.0-rc.2/DSH-0.3.0-rc.4-插件升级指南.md`，重点为 §3.2、§4.3、§6.1–§6.2。

| 必修项 | 涉及文件 | 证据 |
|---|---|---|
| §3.2 版本声明与依赖对齐 | `package.json`、`pnpm-lock.yaml` | [实跑] 安装、锁文件核对 |
| §4.3 无源码改动 | `src/index.ts`、`lib/` | [实跑] 目标声明下 typecheck/build；[源码] 指南 §4.3 API 未变 |
| 文档同步 | `CHANGELOG.md`、`README.md`、`README.zh.md`、`TODO.md`、`LESSONS.md` | [实跑] 本轮更新 |
| 兼容门 | manifest | [实跑] 隔离安装 `app-boot@0.3.0-rc.4` 实算 |

- [x] [实跑] 在独立 worktree 分支 `dsh-0.3.0-rc4` 中升级；主工作区未改动。
- [x] [实跑] 四个 DSH devDeps 精确钉 `0.3.0-rc.4`；cordis `4.2.0` → `4.2.1`，schemastery `3.20.0` → `3.20.1`；版本 `0.4.5` → `0.4.6`。
- [x] [实跑] peer 保持 `^0.2.2-rc.1 || ^0.3.0-rc.2`，cordis/schemastery peer 范围不变；`pnpm peers check` 无问题。
- [x] [实跑] Node `v26.15.0`、pnpm `11.28.5` 下执行 `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11`；已跟踪锁文件整条 DSH 闭包解析到 `0.3.0-rc.4`，`0.3.0-rc.2` 命中 0 次。
- [x] [实跑] `pnpm exec tsc --noEmit`、`pnpm run build`、`pnpm test` 全部成功；9/9 冒烟测试通过；`src/` 无改动，重建后的 `lib/` 与 0.4.5 逐字节相同。
- [x] [实跑] 隔离安装 `.pnpm-cache/gate` 内的 `app-boot@0.3.0-rc.4`，调用真实 `evaluatePluginCompatibility`：目标 `0.3.0-rc.4` 与上一版 `0.3.0-rc.2` 通过；精确旧 peer、精确旧 engine、精确目标 engine 配旧运行时三个对照组均被拒。未启动 rc.4 宿主。
- [x] [源码] 指南 §1.3/§4.3 记录的变更点为 `working-directory-context` 的 `required`、`tool-registry-native` 的 `allow` 和 CUA 默认值；本插件只消费 `defineTool`、`ctx.tools.register`、`ctx.fs.resolve`/`listDir`、`ctx.systemPrompt.section`、`ctx.workingDirectory.ensure`，不处理这些配置面。
- [ ] [未验证] 在真实 `0.3.0-rc.4` 宿主挂载，确认 `list_directory` 正常，并验证 Host 改变目录后的相对路径解析。
- [ ] 提交、annotated tag、push 与 npm 发布；本轮成果保留在 worktree，未提交、未发布。

## 5. 遗留
- [ ] 修正 `CHANGELOG.md` 中引用的 `v0.1.0`、`v0.2.0`：这两个 tag 从不存在，对应的 compare 链接会 404。修法未定 —— 要么回溯补 tag，要么改掉链接指向。

## 备注
- 开发经验（验证方式、输出文案约定、DSH 插件硬事实、发布规范）见 [LESSONS.md](./LESSONS.md)
- 原计划新增的 read 工具（按行范围读取）取消：DSH 官方 read 已支持该功能。
