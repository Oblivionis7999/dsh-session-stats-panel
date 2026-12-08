# AGENTS.md

> 给在这个仓库里干活的 AI agent 的操作手册。
>
> 人类维护者读 [MAINTAINING.md](MAINTAINING.md)；对外契约读 [docs/API.md](docs/API.md)。
> 这份文件只回答三件事：**动手前必须知道什么、改完怎么证明没改坏、哪些地方别碰。**

当前版本 `3.2.3` · 面板 id `session-stats-panel` · 显示名「肥鱼用量分析」 · MIT

---

## 0. 你的第一条命令

```bash
npm run selfcheck
```

期望看到三行，总耗时约 20 秒，不需要 DSH、不联网、不写用户数据：

```
selfcheck: all 73 checks passed
selfcheck-host: all 53 checks passed
selfcheck-client: all 74 checks passed
```

- 绿了 → 从 §4 找到你要改的东西在哪，读完 §3 再动手。
- 红了 → 先判断是不是你正在改的部分；**不要先怀疑环境**。
- 这里的数字和本文件不一致 → 以实际输出为准，并把本文件改掉（它会被 drift）。

---

## 1. 环境事实（不知道就会踩）

| 事实 | 后果 |
| --- | --- |
| `client.js` 改完**刷新页面**即生效；`lib/*.js` 改完**必须重启宿主** | 只改了宿主却用刷新页面去验证，看到的是旧行为，容易误判「没生效」 |
| 插件存在「仓库」与「安装副本」两份 | 改仓库不复制到安装目录 → 面板毫无变化 |
| 复制文件可能**静默失败**（实测过一次 `Copy-Item` 没覆盖成功） | 复制后必须逐个比对哈希，不要看命令没报错就以为成功 |
| 插件零构建，`client.js` 就是产物 | 不要引入 bundler、不要给 `client.js` 加 `import`、不要写 TS |
| 本机 npm 默认 registry 可能是镜像 | 所有 npm 命令显式带 `--registry https://registry.npmjs.org` |
| npm 发布需要人工 2FA | agent 跑到「等人类在浏览器授权」是正常流程；不要尝试伪造 token 或换发布方式 |
| `_notes/` 被 `.gitignore` 忽略 | 那是本地草稿区：写进去的东西不进 PR、不进 npm 包，也不会有 CI 看见 |
| `tools/verify/*` 的 fixtures 在 `_notes/verify/` 下 | 新克隆里没有这些 fixture，开发工具跑不起来是预期的，不是 bug |

安装副本的同步方式（**逐个复制 + 逐个校验**，路径按本机实际调整）：

```bash
# 例：仓库 → DSH 的 home/plugins/<id>/
for f in lib/index.js lib/aggregate.js client.js package.json README.md README_en.md docs/API.md; do
  cp "$REPO/$f" "$PLUGIN/$f" || exit 1
  [ "$(sha256sum "$REPO/$f" | cut -d' ' -f1)" = "$(sha256sum "$PLUGIN/$f" | cut -d' ' -f1)" ] || echo "MISMATCH: $f"
done
```

---

## 2. 不许破坏的六条不变量

破坏其中任何一条，用户看到的就是**一个安静的错误数字**，而不是崩溃。这就是为什么它们有断言守着（见 §5）。

| # | 不变量 | 破了意味着 |
| --- | --- | --- |
| 1 | `lifetime.costCNY == Σ models[].costCNY`（**含** `costsOnly` 的官方搜索行） | 搜索费被算两次或漏一次 |
| 2 | `lifetime.tokens == Σ models[].tokens`（**不含** `costsOnly` 行） | 构环比 KPI 多/少一块 |
| 3 | `Σ models[].costCNY == Σ costComposition[].costCNY` | 成本环留下看不见的缺口 |
| 4 | 「全部」档的 KPI 卡、历史卡、成本环读**同一套** `totals.lifetime` | 同屏两个「总成本」互相打架 |
| 5 | `cacheHitRate` 算不出来必须是 `null`，不能是 `0` | 「全部未命中」冒充「无法计算」 |
| 6 | payload 里不出现 `Infinity` / `NaN` | JSON 会把它们变 `null`，客户端再归 0 → 整页真数字被静默抹成 0 |

另外三条口径约定（改代码时必须分清）：

- **两套分母并存**：`days[]` / `totals.*` 是保留期（400 天）内的日序列；`totals.lifetime` 是永不裁剪的逐会话累计。柱子读前者，KPI 读后者。
- **成本两个基准**：`costCNY` = 模型行之和；`costCNYTotal` = 上者 + 官方搜索费。与四个窗口档同构，别混。
- **`window=all` 是非法值**：`/overview`、`/heavy` 只认 24h/7d/14d/30d，传 `all` 会**静默**回落到配置默认档。判断真实档位只能读响应里的 `window.key`。

---

## 3. 数据从哪来（改之前先定位）

| 用户看到的东西 | 字段 | 生产者 |
| --- | --- | --- |
| 四张 KPI 卡（全部档） | `totals.lifetime.{tokens, costCNY, sessions, cacheHitRate}` | `buildHistory` → `historyToOverview` |
| 成本卡副标题「含官方搜索 N 次」 | `totals.searches` / `totals.searchCostCNY` | 同上 |
| 每日消耗柱 + 副标题 | `daily[]`、`totals.costCNY` | `buildHistory`（全部）/ `buildOverview`（窗口） |
| Token 构成环 | `composition[]` | 同上 |
| 成本构成环 | `costComposition[]` | `historyToOverview`（全部）/ `buildOverview`（窗口） |
| 分模型明细 | `models[]`（含 `costsOnly` 搜索行） | `buildHistory` / `buildOverview` |
| 历史卡（条形 + 四个汇总格） | `days[]`（条形）、`totals.lifetime`（格子） | `buildHistory`，组件 `HistoryCard` |
| 热力日历 | `heatmap[]` | `buildHeatmap`（`/heavy`） |
| 三张排行榜 | `toolLeaderboard` / `commandLeaderboard` / `skillLeaderboard` | 全部档 `buildHistory`；窗口档 `buildHeavy` |
| 会话列表 | `sessions[]` | `buildSessionList`（`/heavy`，lifetime 计数） |
| DSH 运行状态 | CPU / 内存 / 事件循环 | `lib/index.js` 的 live 采样器 |

客户端侧的适配点只有一处：**`historyToOverview()`**（`client.js`）。所有「全部档字段缺失」类 bug 都出在这里。

---

## 4. 改完怎么自证

按改动类型选，越靠上越便宜：

| 你改了什么 | 至少跑这个 | 肉眼确认 |
| --- | --- | --- |
| 聚合 / 口径（`lib/aggregate.js`） | `node tools/selfcheck.mjs` | 全部档三件事：KPI 与接口一致、成本环中心 == 成本 KPI、排行榜有行 |
| 宿主路由 / 缓存（`lib/index.js`） | `node tools/selfcheck-host.mjs` + `curl` 一条真实请求 | 响应里 `window.key`、`totals.lifetime` 字段齐全 |
| 渲染 / 适配（`client.js`） | `node tools/selfcheck-client.mjs` | 全部档 + USD 各看一眼（USD 不允许出现 `$0.00`） |
| 价目（`lib/pricing.js`） | `node tools/selfcheck.mjs` | 同步 `docs/PRICING.md`，抬 `PRICE_TABLE_VERSION` |

**改口径的固定顺序：先写断言，再改代码。** 顺序反了就无法证明「修好了」——这个仓库历史上三套自检全绿却同时存在六个错误数字，正是因为当时没有任何一条断言覆盖那条路径。

断言优先级：① 恒等式（比具体数字稳）② 把两条路径的量级拉开（读错来源必红）③ 断言用户可见文本（防止「值对但没渲染」）。

真实语料对拍（本机有 DSH 语料时）：`_notes/audit/verify-history-invariants.mjs`、`verify-cost-identity.mjs`。**先把语料目录冻结成快照再对拍**，否则审计自身的日志会追加造成假差异。

---

## 5. 症状 → 根因（按报障找，别从头读代码）

| 症状 | 先看哪里 |
| --- | --- |
| 标签是「全部」，数字却像一周 | 客户端是否给 `/overview` 发了 `window=all`；读响应的 `window.key` |
| 全部档某张卡是 0 / 空 / 占位符 | `historyToOverview` 是否产出了对应字段（`avgTokensPerSession`、`costUSD`、`sessions`…） |
| 切 USD 后一片 `$0.00` | 该字段是否是 CNY 却配了 `$`；`formatMoney(undefined)` 返回 `"0.00"`（不报错，只是安静地错） |
| 成本环有缺口 / 图例合计 < 100% | `models` 里有没有 `route: "official/server-tool-search"` 的 `costsOnly` 行 |
| 同屏两个「总成本」不一致 | 两处是否都读 lifetime；`costCNY` 与 `costCNYTotal` 是否被混用 |
| 三张排行榜为空 / 只有最近一个月 | `rankSource` 是否切到 `history`；宿主排行榜保留期是否被改回 31 天 |
| 整页白 / React 报错 | `days[]` 里是否有缺 `date` 的条目（曾因 `day.date.slice(5)` 崩过） |
| 接口 500 | `listSessions()` 返回非数组会被当**后端故障**处理（设计要求，不是 bug） |
| 面板数字比 oracle 少 | 读 `scan.failed` / `scan.failures`：少数日志被 DSH 自己的格式读取器拒读，面板会披露，不猜 |

---

## 6. 禁区

- 不要为了「让两个数相等」去改分母。先确定哪个口径是对的。
- 不要把 `all` 加进 `WINDOWS`，也不要让 `/overview` 接受 `all`。
- 不要在宿主把 `aggregate.costCNY` 改成不含搜索费（会话列表依赖它含）。
- 不要给 `cacheHitRate` 兜底成 `0`。
- 不要删 payload 字段。`totals.sessions` 那次是特例（恒零死字段 + 客户端是唯一消费者），别当惯例。
- 不要改 `locale/*.json` 的 key 名（README 有 key→文案对照）。
- 不要在 `client.js` 引入构建期或运行时第三方依赖（这条是这个插件的卖点之一）。
- 不要为了让测试变绿去改断言——先确认断言本身没写错。
- 不要把真实会话内容（prompt、路径、金额、token）写进仓库、issue 或 PR；贴数据前先打码。
- 临时脚本要么删掉，要么放进 `gitignore` 的 `_notes/`；不要把调试脚本提交进 `tools/`。

---

## 7. 提交与发布

**agent 可以做**：改版本号三处（`package.json` / 两处 README 徽章 / README 更新日志）、跑自检、commit、push、`npm pack --dry-run`、写 release notes 草稿。

**必须由人类做**：npm 2FA 授权（`npm publish` 会以 `EOTP` 失败，给出 `authUrl`/`doneUrl`）；如果 git 凭据受限，打 tag 也可能需要人类。

发布验收**三条缺一不算成功**（`+ pkg@ver` 的打印不算证据）：

1. packument 里出现该版本且 `dist-tags.latest` 指过去；
2. `HEAD <dist.tarball>` 返回 200；
3. 从 registry **真装一次**，`npm run selfcheck` 全绿。

历史事实：`3.2.1` 从未发布成功（npm 版本列表里没有），`3.2.2` 是它的修复版。别以为它存在过。

---

## 8. 本地草稿区 `_notes/`（gitignored）

```
_notes/LEAD-DECISIONS.md         早期决策记录（仍有效）
_notes/DATA-CONTRACT-*.md        数据契约长文（比 §2 详细，改口径前值得读）
_notes/publish.mjs               npm 发布助手（2FA：401 → 授权页 → npm-otp 重发）
_notes/handovers/                历史交接文档
_notes/audit/                    四路审计（报告 + 可复跑脚本 + 截图）
_notes/verify/                   早期验收报告与 fixtures（tools/verify 依赖）
_notes/design/                   图标与设计备选
```

`_notes/audit/` 里的脚本能复跑，但都硬编码了本机 DSH 语料路径；换机器要改路径。

---

## 9. 开放项

- [ ] 真实语料对拍脚本仍未入库（计划精简后进 `tools/audit/`）。
- [ ] 仓库没有 CI（至少该跑 `npm run selfcheck`）。
- [ ] 刷新按钮不破 60 秒缓存（宿主加 `refresh=1` 跳过响应级缓存即可）。
- [ ] 历史版本缺 git tag / release notes。
- [ ] `tools/verify/*` 的 fixtures 在 gitignore 里，新克隆无法直接跑（要么入库、要么写生成脚本）。

---

## 10. 给你的工作方式建议

- **先读 payload，再怀疑渲染。** 至今为止所有「显示不对」都源于 payload，没有一次是画错的。
- **一次只动一条不变量**，改完立刻跑自检；多处口径一起改，出问题时无法二分。
- **动内存 / 性能相关常数前先数一遍真实数据**：排行榜保留期从 31 天放宽到 400 天之前，先数了条目数（257 会话：2318 → 3202 条，×1.38），才敢改。
- **报告结论时附证据**：具体数字、命令输出、或断言名。不要写「已修复」而不给验证。
- 你要在总结里声称「全部档现在是对的」，就至少给出：KPI 值、`lifetime` 真值、以及成本环中心与 KPI 相等这三项。
