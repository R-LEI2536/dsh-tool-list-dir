# 开发经验

> 记录 dsh-tool-list-dir 开发过程中踩过的坑与形成的约定。
> 架构/性能对比结论见 [TODO.md](./TODO.md) 第 3 节，版本变更见 [CHANGELOG.md](./CHANGELOG.md)。

## 1. 验证必须打到编译产物上

**观测**：重新 `tsc` 编译 `lib/` 之后，会话里的 `list_directory` 仍然输出旧文案。

有两种可能，未最终确认：插件只在会话启动时加载一次；或者会话加载的是另一份已安装的副本而非本仓库的 `lib/`。无论哪种，结论相同——**改完 `src/` 之后，不能靠在会话里调用工具来验证**。

后果是双向的误判：可能误以为"改动没生效"，也可能反过来误以为"生效了"。

四条可用的验证路径（前两条跑在编译产物上）：

1. **直接执行编译产物**（本次采用，不落任何文件）：

   ```bash
   node --input-type=module -e "
   import * as plugin from './lib/index.js';
   const reg = [];
   const ctx = { systemPrompt: { section() {} }, tools: { register: t => reg.push(t) },
     fs: { resolve: async p => ({ displayPath: p, targetKey: p }),
           listDir: async () => [ /* 假条目 */ ] } };
   plugin.apply(ctx, { order: 1350, guidance: '', maxEntries: 100 });
   const tool = reg[0];
   const args = { path: '/p', ignore: ['*.tmp'] };
   const v = await tool.execute(args, { signal: undefined, agent: undefined });
   console.log(tool.output.render(args, v).map(p => p.text).join('\n'));
   "
   ```

   这一层只覆盖 `execute` + `render`，`ctx.fs` 是假的，测不到真实的文件系统行为。

2. **仓库自带冒烟测试**（0.4.0 起）：`pnpm test`。`pretest` 先 `tsc`，再在 **`lib/` 产物**上用假 ctx 断言工具契约、相对路径解析、排序/截断、`ignore` 计数与空/被滤空两种文案。和路径 1 一样是假 `fs`，区别是它常驻仓库、可重复、失败即信号。

3. **用 list 工具本身测**：真实链路——真 fs、真入参校验、真输出 schema 校验。但只反映会话启动时那一份代码。

4. **重启会话**，再用工具测。

**验证要写断言，不要"看着对"。** 单复数那个 bug（`Total: 3 entrys`）是断言抓到的，肉眼读代码没看出来。

## 2. 输出文案的约定

- **一个名词。** 渲染输出里所有"被列出的东西"一律叫 item/items。`entries` 只保留为 JSON 字段名和内部标识符——改字段名是破坏输出契约，不值得为文案清理去做。
- **计数一律走 `plural(count, singular, pluralForm)`，两个形式都必填。** 曾给它默认值 `${singular}s`，于是输出 `Total: 3 entrys`。英语复数不总是加 s，默认值在这里是陷阱。
- **`total === 0` 有两种含义，不能合并**：目录真的是空的，vs 调用方的 `ignore` 把内容全滤掉了。后者若说成 "is empty"，模型会断定目录里什么都没有。
- **排序必须发生在截断之前。** 先切片再排序，展示的是任意切片，"目录优先"的承诺形同虚设。
- **`stats` 描述过滤后的集合**，`stats.total` 等于实际返回的条目数。
- 面向模型的文案（工具 `description`、参数 `description`、渲染输出）用同一套词汇，不要一处 `entry` 一处 `item`。

## 3. DSH 插件的硬事实

- 工具返回值由注册表按 `output.schema` **运行时校验**，不合规直接抛 `ToolOutputError`；入参在 `defineTool` 包装过的 `execute` 之前校验，抛 `ToolArgsError`。这是 qwen-code 没有的一层（qwen 只校验入参，返回值是无类型的 `llmContent`）。
- `ToolCallKind`（`'read'` / `'edit'`）只是 UI 呈现语义，**不是权限**。DSH 工具无法自己声明权限。
- 审批是独立的 `dsh-user-approval` 服务：一次性、必须在回合内、fail-closed、只有 ask/never、无规则记忆、无路径匹配。
- **相对路径必须走 `ctx.workingDirectory.ensure(exec.agent, exec.signal)`。** DSH 0.2.1 起 `Session.header.cwd` 只是会话**原始**项目身份/权限根，`working_directory` 执行 `cd` 后它不变；官方 `@deepseek-ai/dsh-tool-fs` 就是这么解析的（`session-cwd.ts`）。非 agent 调用（`exec.agent === undefined`）不传 `cwd`，由 fs 后端决定。代价：插件 `inject` 多一个 `workingDirectory`，profile 里没有这个服务就会一直 PENDING。
- **peer 范围就是启动门。** `^0.2.1-rc.1` 这类范围同时接受 `rc.1`/`rc.2`，但**不含**更低宿主；写精确版本（`0.2.1-rc.1`）会在下一个 rc 立刻被拒，`^0.2.1`（不带 prerelease）当下就被拒。

## 4. 工具使用与协作

- **专用工具优先于 shell。** 浏览目录用 `list_directory`，读文件用 read，搜索用 grep / glob；不要用 `ls` / `cat` 去探测。
- **测试优先用被测工具本身。** 只有在需要验证编译产物（第 1 节）时才写临时脚本，且跑完即删。

## 5. 版本与发布

- 提交信息用 Conventional Commits（`feat:` / `fix:` / `docs:` / `refactor:` / `chore:`），正文说清"为什么"而不只是"做了什么"。
- tag 是 annotated，命名 `vX.Y.Z`，message 形如 `0.3.2 — count/number agreement`。
- `lib/` **提交进仓库**（git 跟踪）。所以改完 `src/` 必须重新 `tsc`，并把产物和源码一起提交。
- **npm 默认缓存 `~/.npm` 在沙箱内只读**，直接 `npm whoami` / `npm publish` 会 EROFS；把 `npm_config_cache` 指到工作区内目录（如 `.pnpm-cache/npm`）就能正常发布（0.4.2 的发版命令按此执行）。查版本用 `pnpm view`。
- **远端是 GitHub**（`git@github.com:R-LEI2536/dsh-tool-list-dir.git`）。22 端口可能被阻断，`git push` / `fetch` / `ls-remote` 报 `Connection reset` 时改用 `ssh://git@ssh.github.com:443/<owner>/<repo>.git` 的 URL 形式，配 `GIT_SSH_COMMAND` 的 `-F /dev/null -o IdentitiesOnly=yes -i <绝对私钥> -o ConnectTimeout=10`。
- 安装依赖用 `pnpm install --store-dir=.pnpm-cache/v11`（本仓库的 store 不在默认位置，否则 pnpm 会因为 store 不一致要求清空 `node_modules`）。
- pnpm 11 的供应链 release-age 策略会把**刚发布**的预发布版挡在门外：0.4.0 时 `^0.2.1-rc.1` 解析成 `0.2.1-rc.1` 而不是 `rc.2`。所以**要对着目标 rc 做类型验证，就把 devDeps 精确钉到那个版本**（devDeps 不进兼容门）；0.4.1 钉 `0.2.1-rc.5` 后就真的装到了 rc.5。peer 仍保持宽范围 `^0.2.1-rc.1`。**锁文件里"仍满足新范围"的旧版本不会自己升级**：0.4.2 把 cordis 从 `~4.0.5` 放宽成 `^4.0.5` 后重装，锁文件仍停在 `4.0.5`，必须精确钉 `4.1.0`（或 `pnpm update`）才会换到新基底。
- **`~` 的上界很窄，`~3.18.5` 到不了 `3.19.0`。** DSH `0.2.2-rc.1` 全族把 `@deepseek-ai/cordis ~4.1.0` 声明成 peer；schemastery 则在 dsh-tools / dsh-system-prompt / dsh-working-directory 等包里是 dependency `~3.19.0`（不是 peer）。peer 要放宽到 `^4.0.5` / `^3.18.5`，dev 要精确钉 `4.1.0` / `3.19.0`。`pnpm peers check` 是发现这种错配最快的信号（install 末尾会提示 "Issues with peer dependencies"），别忽略它。
- **兼容门表要按运行时版本读，不能按结论抄。** 指南 §1.1 把 `^0.2.1` / `~0.2.1` / `>=0.2.1` 在 `0.2.2-rc.1` 运行时下也标成 ❌；用真实函数实算，三门**全部通过**——`0.2.2-rc.1` 数值上高于 `0.2.1`，`includePrerelease: true` 只负责不再排除预发布。这三门在任何低于 `0.2.1` 的运行时上被拒（实测 `0.2.1-rc.5`、`0.2.0-rc.2` 都拒）。**门禁结论一律以 `evaluatePluginCompatibility` 的实跑为准**，指南表格只在它跑不了的时候作参考。
- **DSH 0.2.2 起 `engines.node` 是 `>=24.9.0`**（0.2.1 是 `^22.19.0 || >=24.0.0`）。构建/CI 不能再指望 Node 22。
- **宿主还没升级时也能验门禁**：用宿主自带 `@deepseek-ai/dsh-app-boot` 的 `evaluatePluginCompatibility(manifest, {}, '<目标版本>')` 显式传目标 runtime。0.4.2 在 rc.5 宿主上验了 `0.2.2-rc.1`；rc.1 树里同一文件的谓词只有一行 `semver.satisfies(runtimeVersion, range, { includePrerelease: true })`，与 rc.5 逐字相同。
- **复算门禁要用对树、对版本的 semver。** npm 自带的 semver 7.8.1 对 `satisfies('0.2.1-rc.5', '^0.2.1', { includePrerelease: true })` 返回 `true`，宿主自带的 7.8.6 返回 `false`；0.2.2-rc.3 源码树内置的是 7.8.5（与宿主不同树，实测同样返回 `false`）。拿错版本会得出"`^0.2.1` 能过门"的错误结论。宿主自带的 semver 可以用 `createRequire(<dsh>/lib/bin.js)` 解析到。
- **host 工具插件的 rc 升级通常只是依赖对齐。** 0.4.1、0.4.2 和 0.4.3 三次升级（rc.5 / 0.2.2-rc.1 / 0.2.2-rc.3）用目标 rc 声明重新 `tsc` 后 `lib/` 都逐字节未变，说明消费的 API 签名没变（依赖自身的 `.d.ts` 有重构，如 dsh-tools 把 types 拆成多个子模块，但不影响本插件产物与类型面）。没有 diff 就不要硬编一个"升级"改动；把力气花在版本声明、lockfile 和验证证据上。
- **pnpm 11 的 release-age 用一次性参数解决，不新增配置文件。** 刚发布的预发布版可能落在默认 1440 分钟窗口内（0.4.3 安装时 rc.3 才发布约 1433 分钟），显式 `pnpm install --config.minimumReleaseAge=0 --store-dir=.pnpm-cache/v11` 最稳；指南给的另一条路是在 `pnpm-workspace.yaml` 写 `minimumReleaseAgeExclude`，本仓为少维护一个文件没采用。**别断言"不关窗口就装不上"**——默认处理可能自动加 exclude 后继续，也可能在 strict 模式下中止，本机没有实跑无参数对照。**装完必须 grep `pnpm-lock.yaml` 确认解析到目标 rc**（0.4.3 连整条 dsh 闭包都对齐了），不要靠 install 日志的 `+` 行猜测。
- **门禁实算优先用目标 rc 源码树自带的 `app-boot/lib/index.js`。** 该树（发布源）里 `evaluatePluginCompatibility` 与其内置 semver 7.8.5 就是目标版本的实现，显式传目标运行时版本即可，不需要等宿主升级；但它是**源码树的 lib**，0.4.3 没有安装或运行 rc.3 宿主，别把"导入树里的 lib 实算"说成"在 rc.3 宿主上验证过"。对照组至少要有一个**精确旧 peer**（`0.2.2-rc.1` 在 rc.3 上必须被拒），只放"低于下限的运行时"不足以证明门不恒真。
- **远端操作一律走 ssh443 URL + `GIT_SSH_COMMAND`。** 本机 22 端口现在报的是系统 ssh 配置权限错误（`Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`）而不是 `Connection reset`，两种症状都要降级到 `ssh://git@ssh.github.com:443/<owner>/<repo>.git` 的 `ls-remote` / `push`；不带 `GIT_SSH_COMMAND` 的 `fetch` / `ls-remote` 一律失败。
- **npm 发布后复核要换新缓存目录并加 `--prefer-online`。** packument 有缓存，`pnpm view` 不带该参数看到的可能是旧版本，不能据此判定发布失败或成功。

## 5a. 跨到 DSH 0.3.0 的升级经验

- **跨 minor 必须重新算 peer。** `^0.2.1-rc.1` / `^0.2.2-rc.1` 的上界不到 `0.3.0-rc.1`。0.4.4 改用 `^0.2.2-rc.1 || ^0.3.0-rc.1`；[实跑] 目标 app-boot 接受 0.2.2-rc.1、0.2.2-rc.3 和 0.3.0-rc.1，低于新下限的旧运行时被拒。
- **宽 peer 与开发底座分开检查。** [实跑] 目标 `dsh-tools@0.3.0-rc.1` 的 cordis peer 为 `~4.2.0`，所以本插件开发用 cordis 从 `4.1.0` 改为 `4.2.0`，schemastery 对齐 `3.20.0`；原有宽 peer 无需变化。以 `pnpm peers check` 和实际构建确认，不只改 DSH 包版本。
- **先确认本次命令实际用哪个 Node。** 本轮默认 shell 是 `24.18.0`，已有 `26.15.0` 并不代表 shell 已切换。[实跑] 安装与测试显式使用 `26.15.0`；[源码] 目标宿主要求 `^24.22.3 || >=26.13.1`。
- **目标源码树无产物时，隔离安装目标 app-boot。** [实跑] 本轮在忽略目录 `.pnpm-cache/gate` 安装 `@deepseek-ai/dsh-app-boot@0.3.0-rc.1`，没有改宿主/profile 或给插件新增运行依赖。真实门禁与三个拒绝对照组通过，仍不代表在新宿主上跑过插件。
- **目录服务保留，模型工具可以被删除。** [源码] 目标卡片删除的是 `working_directory` 模型工具，`workingDirectory.ensure()` 仍可用于路径解析；自建组合的行名也从 `tool-executor-native` 改为 `tool-registry-native`。更新说明时应区分服务、工具和组合行。
- **rc.1 → rc.2 仍是零源码改动。** [实跑] 目标 `app-boot@0.3.0-rc.2` 下四个 DSH devDeps 只抬常依赖版本，`tsc` 产物与 0.4.4 逐字节相同；指南 §1.1/§1.2 说明走廊主要是文档、CUA 搬家与版本号。不要为了“看起来在升级”改 `src/`。
- **版本号以本仓既有 tag 为准。** 0.3.0-rc.2 指南给本插件写的目标版本是 0.4.4，但 0.4.4 已用于 rc.1 并打了 `v0.4.4`；本轮顺延为 0.4.5，避免复用已发布版本号。动手前先 `git tag --list "v*"` 对一遍。
- **`^0.3.0-rc.2` 不再包含 `0.3.0-rc.1`。** 本轮按指南 §4.5 把 peer 设为 `^0.2.2-rc.1 || ^0.3.0-rc.2` 后，0.3.0-rc.1 宿主会被门禁拒绝；这是明确的支持下限调整，不是回归。
- **rc.2 → rc.4 仍是零源码改动。** [实跑] 四个 DSH devDeps 精确抬到 `0.3.0-rc.4`，cordis / schemastery devDeps 对齐 `4.2.1` / `3.20.1`；`pnpm test` 9/9 通过，重建后的 `lib/` 与 0.4.5 逐字节相同。指南 §1.3/§4.3 的 `working-directory-context.required`、`tool-registry-native.allow` 和 CUA 默认值只影响 chat preset 与宿主默认行为，本插件不消费。不要为了“看起来在升级”改 `src/`。
- **未装目标宿主也能用目标 `app-boot` 实算门禁。** [实跑] 在 `.pnpm-cache/gate` 安装 `@deepseek-ai/dsh-app-boot@0.3.0-rc.4`，给 skill 的 `compat-gate.mjs` 传一个仅作 `require` 锚点的 `--dsh-bin` 文件即可；这样不会误用 PATH 上或宿主旧版的 app-boot。`--dsh-bin` 的 `--version` 探测失败会被脚本忽略，不影响门禁。

## 6. 诚实边界

DSH 的 `fs` 后端编译在宿主里，不在 `node_modules`，读不到实现。因此"我们的 `listDir` 比 qwen 快"**未经证实**；能证实的只有"本工具层不做串行 IO，且 `isConcurrencySafe: true`"。

## 7. 遗留

- `CHANGELOG.md` 引用了从不存在的 tag `v0.1.0`、`v0.2.0`，对应的 compare 链接会 404。修法未定：要么回溯补 tag，要么改掉链接指向。
- 未做：把 `.gitignore` / `.qwenignore` 解析做进本插件（决定见 [TODO.md](./TODO.md) 第 3 节）。
