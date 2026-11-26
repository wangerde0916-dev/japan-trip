# AGENTS.md — 日本冬季 14 天旅行 App

给在这个仓库里工作的 AI 助手（Codex、Antigravity / Gemini 等）的项目说明。开始任何修改前先读完这份文件。

## 项目是什么

一个手机优先的纯静态网页 App，用于 2027-01-26 ~ 2027-02-08 的日本冬季 14 天旅行（2 人：1 人从美国出发、1 人从中国出发，东京会合）。

- 线上地址：https://wangerde0916-dev.github.io/japan-trip/（GitHub Pages，`main` 分支根目录）
- 路线（路线一，已定）：东京 4 晚 → 河口湖 1 晚 → 京都 3 晚 → 奈良一日游 → 大阪 1 晚 → 飞札幌 4 晚（含小樽、定山溪）
- 三个版本：穷游 / 舒适 / 豪华，App 顶部切换
- 界面语言：简体中文；日文名作副标题

## 分工

- **行程内容**由规划方（人 + Claude）决定，写在 JSON 数据文件里。
- **AI 编程助手只负责代码**。不要改写行程、店铺、价格、评分等内容；发现数据问题写进 `NOTES.md`，等人决定。

## 文件地图

| 路径 | 作用 |
|---|---|
| `index.html` / `styles.css` / `app.js` | 页面、样式、交互 |
| `trip-data.json` | 穷游版数据（**数据源，手工维护**） |
| `trip-data-plus.json` | 舒适版数据 |
| `trip-data-lux.json` | 豪华版数据 |
| `data.js` | 由 `node scripts/build-data.mjs` 生成，**不要手改** |
| `route-map.svg` | 路线示意图，原样保留 |
| `manifest.json` / `sw.js` / `icons/` | PWA 离线 |
| `scripts/build-data.mjs` | JSON → data.js |
| `scripts/check.mjs` | 逻辑回归测试 |
| `NOTES.md` | 数据疑问、已知限制 |
| `CODEX_TASK.md` → `CODEX_UPDATE_PLUS.md` → `CODEX_UPDATE_V3.md` | 历次给编程助手的需求文档（按时间顺序） |
| `docs/planning/TRIP_NOTES.md` | 规划决策记录、待办、备选方案 |

## 数据结构要点（三个 JSON 结构相同）

- `meta`：标题、日期、路线、`currencyRates`（`jpyPerUsd`、`jpyPerCny`）、免责说明
- `days[]`：14 天，每天 `cityKey`、`weekday`、`stay`、`items[]`（`time` `type` `title` `titleJa` `note` `mapQuery` `costJPY:[min,max]` `verify`）、`tips[]`
- `cities[]`：每城 `mustSee[]`、`food[]`（可带 `tier: plus|lux`、`closed[]`）、`cafes[]`（`category`: breakfast/coffee/tea/cake/afternoon，可带 `opens`）
- `budget.perPersonJPY`：分类区间；**合计必须用代码算，不要写死**
- `checklist[]`、`phrases[]`、`emergency[]`

## 必须遵守的规则

1. 改了任何 JSON → 运行 `node scripts/build-data.mjs` 重新生成 `data.js`。
2. 任何会上线的改动 → `sw.js` 的 `CACHE_NAME` 版本号 +1，否则手机上一直是旧缓存。
3. localStorage：勾选/打卡/想去吃过/清单按版本加前缀（`budget:` / `plus:` / `lux:`）；**记账和汇率三个版本共用**。改存储结构时必须写迁移，**用户手机上的已有数据不能丢**。
4. 不引入框架、CDN、在线字体；所有路径用相对路径；双击 `index.html`（file://）也要能打开。
5. 手机 375px 宽不能出现横向滚动；点击区域 ≥ 44px。
6. 提交前跑 `node scripts/check.mjs`，全部通过再 push 到 `main`。
7. 不要提交任何密钥、token、个人证件信息、酒店订单号。仓库是公开的。

## 当前状态 / 待办

- 截至 2026-11-25：`CODEX_UPDATE_V3.md`（三版本切换 + 咖啡甜品店 + 人民币 + 谁付的）已完成并上线，`sw.js` 缓存为 v5。
- 规划层面的待办见 `docs/planning/TRIP_NOTES.md`。

## 多个 AI 协作

本文件夹 `C:\Users\Administrator\Documents\japan-trip` 由 Claude（规划、写需求、检查）、Codex 和 Antigravity（写代码）共用。

- 同一时间只有一个助手改代码。开始前先 `git status` / `git pull`，确认没有别人未提交的改动；做完立刻 commit + push。
- 新需求以 `CODEX_UPDATE_*.md` 文件形式放在根目录，完成后在 `NOTES.md` 记一笔。
