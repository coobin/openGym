# AGENTS.md — openGym

自托管健身与体重记录应用（`api` + `web` 两个容器 + 用户自有的 `./data`），Passkey 登录、PWA，以及 Android/iPhone（含 Apple Watch、小组件）Capacitor 应用。AGPL-3.0-or-later，动作媒体单独授权（见 `NOTICE.md`）。

> **详细的架构、同步机制与约定以 [`CLAUDE.md`](CLAUDE.md) 为准**（面向人的版本见 `docs/ARCHITECTURE.md`）。本文件只摘录关键规则，两者冲突时以 `CLAUDE.md` 为准。

## 结构

`frontend/`（React 19 + Vite，Zustand 单一 store；`android/`、`ios/` 为 Capacitor 壳）· `api/`（纯 `node:http`，`openapi.yaml` 记录全部路由；`coach/` 为可选 AI 教练）· `web/`（nginx 多阶段镜像）· `catalogue/`（动作库）· `mcp/`（可选 stdio MCP）· `scripts/` · `website/` · `helm/`、`kubernetes/`、`contrib/nix/` · `docs/`

## 常用命令（Node 22）

```bash
cp .env.example .env && docker compose up -d --build
cd frontend && npm install && npm run dev
cd frontend && npm test
cd api && npm test
cd mcp && npm test
cd frontend && node scripts/check-locales.mjs && node scripts/check-source-strings.mjs --strict
node scripts/catalogue/build.mjs --check
node scripts/build-coach-assets.mjs --check
node scripts/build-api-docs.mjs --check
cd frontend && npm run build
```

## 关键约定

- 无 linter/formatter、无 TypeScript：手动匹配现有代码风格。
- 决定“下次举多重”或回读训练记录的逻辑，必须是 `frontend/src/lib/` 中的纯函数，并在同目录放 `*.test.js`。
- `exercises-data.js`、`instr/`、`exercise-names/`、`exercise-desc/` 由 `scripts/catalogue/build.mjs` 从 `catalogue/` 生成，**禁止手改**。
- 前端只通过 `lib/api.js` 访问后端；新增/修改 API 路由同步更新 `api/openapi.yaml`。
- 新增界面文案需走 i18n，并通过 locale 检查脚本。

## 仓库与发布

- 上游主页 `github.com/DuarteSantos8/openGym`；本地 `origin` 为 fork `coobin/openGym`。GitLab 仅为镜像（只快进），**不要向 GitLab 推送或合并**。
- PR 由 `.github/workflows/test.yml` 把关；APK / App Store 包只在发布机器上签名构建，不在 CI 中。
- 不提交 `data/`、`.env`、签名密钥与证书。
