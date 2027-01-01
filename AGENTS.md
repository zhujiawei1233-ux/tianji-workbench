# 天玑 · 投资与育儿工作台同步说明

- 本仓库托管「天玑 · 投资与育儿工作台」在线版：https://zhujiawei1233-ux.github.io/tianji-workbench/
- 架构为**零构建双文件**：`index.html`（视图、计数与渲染逻辑）+ `data.js`（九大板块全量数据，通过 GitHub Pages 从 `main` 分支自动发布）。
- 动态状态快照见仓库根目录 `STATE.md`。
- 页面结构主要包含八大板块：
  - `01` 投资仓位一览（`inv-pos`）
  - `02` 投资心得（`inv-mind` / `MIND_DATA`）
  - `03` 育儿理念（`kid` / `KID_THEMES` 含 `07 分龄培养`、`KID_SOURCES`、`KID_ARCHIVES`）
  - `04` 社会观察（`soc` / `SOC_DATA`）
  - `05` 历史总结（`hist` / `HIST_DATA`）
  - `06` 未来预测（`fut` / `FUT_DATA`）
  - `07` 金句（`quote` / `QUOTES_DATA`）
  - `08` 原文库（`src` / `ARTICLES_ARCHIVE`，支持 `金渐成` 与关联号 `天机奇谈`）
- 当用户在对话中提供新的文章链接、投资记录、育儿观察、历史/未来观点、金句或界面修改需求时：
  1. 日常数据条目更新修改本仓库中的 `data.js`（勿改动 `hushui-research-desk` 仓库）；
  2. 同步更新 `index.html` 中展示的更新时间、侧边栏/板块统计数字与页脚归档列表，并更新 `STATE.md`；
  3. 提交并 `git push origin main`，等待约 30–60 秒后校验在线页面渲染无误。
