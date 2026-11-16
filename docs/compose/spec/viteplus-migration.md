---
feature: viteplus-migration
status: in-progress
updated: 2026-11-17
source: feat/viteplus
---

# Vite+ Migration

## Report

[Not finalized yet]

## [S1] Problem

工具链分散：bun 管依赖、Vite 7 构建、ESLint（typescript-eslint + react-hooks + react-refresh）lint、Prettier（+ tailwind 插件）格式化、`tsc --noEmit` 类型检查。希望统一迁移到 Vite+ 1.6（`vp`），包管理改为 pnpm 12。

参考同类项目 doggy-less 刚完成的同款迁移（commit `2f62b24`/`920fb3a`/`68f60ed` 及其 spec）；本项目纯前端、无 `functions/`，更简单：`vp dev` 直接可跑。`vp migrate` 的逐条翻译产物（上千行 lint override + prettier 选项照搬）不采用。

## [S2] Design

### S2.1 包管理

- 删除 `bun.lock`，改用 pnpm 12；不写 `packageManager`：本地由 vp 根据 `pnpm-lock.yaml` 识别 pnpm 并解析最新版本（当前 12.21.0）；只在 CF 构建侧锁定版本（S2.4）。
- `pnpm-workspace.yaml` 采用 vp 标准内容：`catalog`（`vite` → `npm:@voidzero-dev/vite-plus-core@1.6.0`、`vite-plus` → `1.6.0`）、`overrides: vite@*: catalog:`、`peerDependencyRules` 放行 vite；`allowBuilds` 放行 `esbuild`、`workerd`（wrangler 依赖）的 postinstall。
- `devDependencies`：加 `vite-plus: catalog:`、`vite: catalog:`；删除 eslint/prettier 系依赖（`@eslint/js`、`eslint`、`eslint-plugin-react-hooks`、`eslint-plugin-react-refresh`、`typescript-eslint`、`globals`、`prettier`、`prettier-plugin-tailwindcss`）。`@vitejs/plugin-react` 升到与 Vite 8 core 配套的 `^6`（与 `vp create` React 模板一致）。其余依赖版本不因迁移而变动。

### S2.2 vite.config.ts

以 `vp create vite --template react-ts` 生成的配置为基准：

- `import { defineConfig, lazyPlugins } from "vite-plus"`；`plugins: lazyPlugins(() => [react(), tailwindcss()])`；保留 `@` 别名。
- `fmt`：完全使用 Oxfmt 默认风格（分号、尾逗号 all、printWidth 100）；无 `ignorePatterns`（本项目无生成文件）；不保留 tailwind class 排序。
- `lint`：`plugins: ["react", "typescript", "oxc"]`，规则仅模板默认（`react/rules-of-hooks`、`react/only-export-components` warn + `allowConstantExport`、`vite-plus/prefer-vite-plus-imports`），`options.typeAware/typeCheck: true`，`jsPlugins` 引入 `vite-plus/oxlint-plugin`。唯一项目特有 override：`src/components/ui/**` 关闭 `react/only-export-components`（shadcn 生成组件，沿用原 ESLint 配置意图）。`src/components/theme-provider.tsx` 的 `eslint-disable` 注释改为 `oxlint-disable` 对应写法。
- `staged: { "*": "vp check --fix" }`。

### S2.3 脚本与 hooks

- scripts：`dev: vp dev`、`build: tsc -b && vp build`、`preview: vp preview`、`prepare: vp config`。删除 `lint`/`format`/`typecheck`（直接用内置 `vp check` / `vp fmt` / `vp lint`）。
- `.vite-hooks/pre-commit` 执行 `vp staged`。
- 删除 `eslint.config.js`、`.prettierrc`、`.prettierignore`；`.gitignore` 增加 `.wrangler`（Oxlint/Oxfmt 遵循 gitignore）。

### S2.4 Cloudflare Pages

- 职责划分：本地由全局 vp 提供 pnpm；CF 构建镜像自带 pnpm，由 pnpm 安装项目依赖 `vite-plus`，再由项目内 `vp` 构建。不使用 corepack，不安装全局 vp。
- `wrangler.toml` 删除 `BUN_VERSION`、`SKIP_DEPENDENCY_INSTALL`，设 `PNPM_VERSION = "12.21.0"`：CF 直接安装锁定版本的 pnpm，无需版本自切换（CF 默认 pnpm 10.11.1 无法自切换到 pnpm 12，ENOEXEC）。
- CF 自动用 pnpm 安装依赖（CI 下 frozen lockfile）；Dashboard 构建命令改为 `pnpm run build`（需用户手动修改）。

### S2.5 文档

`AGENTS.md`、`README.md` 的命令、代码风格、shadcn 添加命令（`vp dlx shadcn@latest add`）、CF 构建说明同步为 vp/pnpm。

## [S3] Out of Scope

- TypeScript 升级到 7（`vp create` 模板使用 `~7`），保持 `^6`。
- 依赖大版本顺带升级（react/lucide/tailwind 等保持现状）。
- 测试（项目无测试框架）、`vp pack`、编辑器配置（`.vscode` 等）与 agent 指令自动写入。

## Tasks

- [ ] T1: 依赖与包管理切换到 pnpm + vite-plus — acceptance: `vp install` 生成 `pnpm-lock.yaml`，无 `bun.lock`，无 `packageManager` 时 vp 选中 pnpm (covers: S2.1)
- [ ] T2: 最佳实践 vite.config.ts 与删除旧配置 — acceptance: `vp check` 0 error，配置无逐条翻译的 rules/globals (covers: S2.2, S2.3) (depends: T1)
- [ ] T3: 全仓库按 Oxfmt 默认重新格式化 — acceptance: `vp fmt --check` 通过 (depends: T2)
- [ ] T4: scripts、hooks、wrangler 调整 — acceptance: `vp run build` 产出 `dist/`，`.vite-hooks/pre-commit` 存在 (covers: S2.3, S2.4) (depends: T1)
- [ ] T5: 文档同步 — acceptance: AGENTS.md/README.md 不再引用 bun/eslint/prettier (covers: S2.5)

## Journey log

- 工作区：用户指定 `without worktree`，直接在主 checkout 建 `feat/viteplus` 分支，不使用 `.worktrees/`。
- 迁移形态参考 doggy-less（同款工具链刚验证过）：本项目无 `functions/`，故 `fmt` 无 `ignorePatterns`、typeCheck 只覆盖 `src/`；脚本也更简单（无 `dev:cf`/`dev:react`）。
