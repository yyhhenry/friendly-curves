# AGENTS.md

Browser-based asymmetric encryption tool ("非对称加密小工具"). Encrypts/decrypts short text using Curve25519 + AES-256-GCM entirely in-browser — no backend, no accounts, no installation.

## Commands

工具链为 [Vite+](https://viteplus.dev/guide/)（全局 `vp` CLI），包管理器 pnpm（不声明 `packageManager`，由 `vp` 按 lockfile 识别并提供最新 pnpm；CF 构建用 `wrangler.toml` 的 `PNPM_VERSION` 锁定版本）。

```bash
vp install       # 安装依赖
vp dev           # 启动开发服务器（HMR）
vp run build     # tsc -b && vp build，产出 dist/
vp preview       # 本地预览生产构建
vp check         # 格式 + lint + 类型检查
vp check --fix   # 自动格式化并修复
```

`vp dev` / `vp build` / `vp check` 等是内置命令；`package.json` 中的脚本用 `vp run <script>` 运行。pre-commit hook（`.vite-hooks/pre-commit`）会对暂存文件执行 `vp check --fix`。

No test framework is configured.

## Architecture

Single-page React 19 app built with Vite+ 1.6 (Vite 8 core) + Tailwind CSS 4. No routing — the UI is two tabs in one component.

Key files:

- **`src/App.tsx`** — monolithic UI containing `SendTab` (encrypt for recipient), `ReceiveTab` (generate keypair, decrypt), and `CopyButton`. All application state lives here.
- **`src/lib/crypto.ts`** — all cryptographic operations: x25519 keypair generation via `@noble/curves`, ECDH + HKDF key derivation, AES-256-GCM encrypt/decrypt via Web Crypto API. Ciphertext format is base64 of `ephemeralPub(32) + iv(12) + ciphertext`.
- **`src/lib/utils.ts`** — single `cn()` helper (clsx + tailwind-merge).
- **`src/components/ui/`** — standard shadcn/ui components (generated, not hand-written). Use `components.json` for shadcn configuration (base-nova style, lucide icons).
- **`src/components/theme-provider.tsx`** — dark/light/system theme context.

Private key persisted to `localStorage` under `"friendly-curves-private-key"`.

## Code Style

- Oxfmt / Oxlint 默认配置（`vite.config.ts` 中的 `fmt` / `lint`），不要为模仿旧风格添加覆盖项
- TypeScript 严格模式：`noUnusedLocals`、`noUnusedParameters`、`verbatimModuleSyntax`
- `@/` path alias maps to `src/` (configured in both `vite.config.ts` and `tsconfig.json`).
- shadcn/ui components added via `vp dlx shadcn@latest add <component>`.
