# 文档索引

<!-- 由 scripts/docs/index.mjs 从各模块 README.md 的 frontmatter 生成，不要手改；改了模块头部后运行 pnpm docs:index。 -->

文档按功能模块组织。先在下表找到模块，再打开它的 `README.md`：里面有概要、关键决定，以及本模块每个文件讲什么。写文档的规则见 [`.claude/skills/feature-docs`](../../.claude/skills/feature-docs/SKILL.md)。

| 模块 | 管什么 | 施工日期 | 状态 |
| --- | --- | --- | --- |
| [提交流程](commit-workflow/README.md) `commit-workflow` | 提交信息用 Conventional Commits，由 commitlint（commitlint.config.js，@commitlint/config-conventional）和 husky 的 commit-msg 钩子（.husky/commit-msg）在每次提交时校验，pnpm install 后自动生效；pre-commit 钩子只格式化暂存文件（细节在 lint-format 模块）；/commit 和 /split-commits 两个 slash command（.claude/commands/）让 Claude 按规范提交和拆分提交；为什么不用 changesets、不管版本号和 changelog，以后要发版时怎么接。改提交规范、钩子不生效、CI 里 husky 报错、想加发版流程时来读。 | 2026-07-19 2026-10-22 | 已上线 |
| [开发环境自动登录](dev-auto-login/README.md) `dev-auto-login` | 开发时跳过注册登录，直接以 test@test.com 进入应用：两个开关（根 .env 的 DEV_AUTO_LOGIN=true 加 apps/server/.env 的 NODE_ENV=dev）、server-only 的 better-auth 插件（apps/server/src/dev-login.ts）和 Hono 单独注册的 POST /api/auth/dev/sign-in、只接受本机请求的检查和 CSRF 检查、client 插件 devSignIn() 和 _app.tsx 守卫、vite.config.ts 按 command（vite / vite build）注入 VITE_DEV_AUTO_LOGIN 并决定 VITE_API_URL、构建产物不含这段代码、为什么不要配合 vite --host。想开或排查自动登录、改登录守卫、改 vite.config.ts 的 define 或 dev 代理、动 better-auth 插件或升级 better-auth 时来读。 | 2026-11-01 | 已上线 |
| [文档体系](doc-system/README.md) `doc-system` | apps/docs/ 里按功能模块组织的文档怎么写、怎么查：feature-docs skill（.claude/skills/feature-docs/）的写法规则、由各模块 frontmatter 生成的总索引（scripts/docs/index.mjs → apps/docs/README.md）、代码引用和文档链接检查（scripts/docs/check-refs.mjs）、代码注释只写一行文档引用的约定，以及这些检查怎么并进 pnpm lint。新建文档模块、改模块头部、改文档标题或章节编号、pnpm lint 报文档错误、想知道代码里为什么不写说明性注释时来读。 | 2026-10-21 2026-10-22 | 已上线 |
| [代码规范与格式化](lint-format/README.md) `lint-format` | 全仓库一套 Oxlint + Oxfmt（根目录 .oxlintrc.json / .oxfmtrc.json，没有 ESLint、Prettier）：规则组成（correctness 分类 + 其余 recommended + curly / one-var）、只在 client 开的 react 规则、import 和 Tailwind class 排序、Markdown 表格用 proseWrap never 不再空格对齐、pnpm lint / format / lint:fix 各做什么、scripts/format.sh 为什么跑两遍 oxlint --fix 且第一遍关掉 prefer-const / no-var、VS Code 的 oxc 扩展、Claude 改文件后自动修复的 PostToolUse hook、提交时用 lint-staged 格式化暂存文件的 pre-commit 钩子（.husky/pre-commit，为什么加 --no-stash）、只对 JS 文件开的 no-undef、Kubb 生成代码的格式化、类型感知规则为什么没开、oxlint prefer-const 自动修复的已知 bug。改 lint 规则或格式化选项、看不懂 pnpm lint 的报错、编辑器保存或提交时的自动格式化不对、想开类型感知规则时来读。 | 2026-10-21 2026-10-22 2026-11-04 2026-12-06 | 已上线 |
| [构建与依赖](toolchain/README.md) `toolchain` | client 用真正的 vite@8（自带 Rolldown 打包和 Oxc 转换，不再用 rolldown-vite 和 overrides 钉版本）；pnpm 11 的配置全部放在 pnpm-workspace.yaml（allowBuilds 构建脚本白名单、minimumReleaseAgeExclude 发布时间豁免、package.json 里 pnpm 字段已失效的教训）；packageManager 版本；TypeScript 版本（现在是 6，能不能升 7：Compiler API 被移除后哪些依赖受影响、构建和 lint 是否都能配合）；Kubb 5（kubb 总包 + @kubb/plugin-fetch 取代 plugin-client / plugin-oas，kubb.config.ts 的写法，src/gen/.kubb/ 运行时，returnType: 'data'，生成函数按 path / query / body 分组传参，client.setConfig）和 SSE（text/event-stream）接口在 server 用 createRoute + streamSSE、在 client 用 for await 读事件流，断线的三种表现、连接超时和空闲超时、续传、事件 data 要用生成的 zod schema 校验；非 2xx 抛 ResponseError，lib/api.ts 的 errorMessage 把错误（包括 SSE 接口出错时没读的流）转成一句话；示例接口 GET /api/ticks（apps/server/src/routes/ticks.ts）和 dashboard 的 Live stream 卡片（TickStream）；client 接入 pnpm typecheck（tsc -b）。升级 Vite / pnpm / TypeScript / Kubb、装依赖时报构建脚本被拦或版本太新、排查打包问题、写 SSE 接口、生成的 client 调用方式不对或处理接口报错时来读。 | 2026-07-19 2026-07-25 2026-10-21 2026-11-04 2026-11-07 | 已上线 |

## 按时间

| 日期 | 涉及模块 |
| --- | --- |
| 2026-12-06 | [代码规范与格式化](lint-format/README.md) |
| 2026-11-07 | [构建与依赖](toolchain/README.md) |
| 2026-11-04 | [代码规范与格式化](lint-format/README.md) · [构建与依赖](toolchain/README.md) |
| 2026-11-01 | [开发环境自动登录](dev-auto-login/README.md) |
| 2026-10-22 | [提交流程](commit-workflow/README.md) · [文档体系](doc-system/README.md) · [代码规范与格式化](lint-format/README.md) |
| 2026-10-21 | [文档体系](doc-system/README.md) · [代码规范与格式化](lint-format/README.md) · [构建与依赖](toolchain/README.md) |
| 2026-07-25 | [构建与依赖](toolchain/README.md) |
| 2026-07-19 | [提交流程](commit-workflow/README.md) · [构建与依赖](toolchain/README.md) |
