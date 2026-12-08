# MAINTAINING.md · 维护者手册

> 写给要接手这个项目的人：下一个 maintainer、提 PR 的贡献者、以及三个月后忘了细节的自己。
>
> This is the maintainer handbook for `dsh-session-stats-panel`, a DSH (DeepSeek Harness) web plugin.
> The project's primary docs are Chinese; English readers can start with [README_en.md](README_en.md),
> then use the API contract in [docs/API.md](docs/API.md). This file covers maintenance: what the numbers
> mean, how to verify them, how to release.

当前版本：**3.2.3** · 协议 MIT · 维护者：织风裁月（[@Oblivionis7999](https://github.com/Oblivionis7999)）

---

## 1. 这个项目在维护什么

一个纯前端产物 + 一个宿主端的统计服务：

- **宿主半边**（`lib/`）扫描本机 DSH 的会话日志，算出 token / 成本 / 排行 / 运行状态，暴露四个只读 HTTP 端点。
- **浏览器半边**（`client.js`）在 DSH Web 的左侧栏注册一个面板，把上面这些画成卡片和图表。

零第三方运行时依赖，图表全部内联 SVG，插件零构建（`client.js` 就是产物，不需要打包）。

维护这件事的核心不是加卡片，而是**守住数字**：这个面板的价值在于「你看到的数和接口的真值一致」。所以本手册一半篇幅在讲数据口径和验证。

---

## 2. 五分钟上手

```bash
git clone https://github.com/Oblivionis7999/dsh-session-stats-panel.git
cd dsh-session-stats-panel
npm run selfcheck          # 三套自检，200 项，不需要 DSH、不联网、不写用户数据
```

装到自己的 DSH 里（两种都行）：

```bash
dsh plugin add dsh-session-stats-panel            # 从 npm 装
dsh plugin add link:$(pwd)                        # 或从本地 clone 装（开发时推荐）
```

装完**重启 DSH**（bundle 层不热更），刷新页面，左侧栏出现「肥鱼用量分析」——那就是本面板（面板 id `session-stats-panel`，显示名沿用作者最初起的玩笑）。

改代码怎么生效，见 §3.3。

---

## 3. 架构

### 3.1 两个半边

```
DSH 会话日志 (.jsonl.zstd)
        │
        ▼  sessionPersistence.list() / readSession()
┌──────────────────────────────────────────┐
│ lib/index.js   扫描 + 缓存 + 四个路由      │
│   runScan() ──► scanSessions()           │
│        │                                 │
│        ▼                                 │
│ lib/aggregate.js  纯函数：事件 → 聚合      │
│   summarizeSessionEvents()               │
│   buildOverview() / buildHistory() /     │
│   buildHeavy() / buildHeatmap()          │
└──────────────────────────────────────────┘
        │ JSON
        ▼
┌──────────────────────────────────────────┐
│ client.js  四个 fetch → 卡片              │
│   StatsView → historyToOverview()        │
└──────────────────────────────────────────┘
```

### 3.2 四个端点

| 路径 | 内容 | 缓存键 |
| --- | --- | --- |
| `GET /session-stats/api/overview?window=…` | 指标、日柱、构成环、模型明细 | `${windowKey}@${timeZone}` |
| `GET /session-stats/api/heavy?window=…` | 热力日历、三张排行榜、会话列表 | `${windowKey}@${timeZone}` |
| `GET /session-stats/api/history` | 全周期日序列 + lifetime 汇总 + 全周期排行榜 | `${timeZone}` |
| `GET /session-stats/api/live` | 进程 CPU / 内存 / 事件循环，同步返回 | 无 |

三条缓存互相独立、TTL 默认 60 秒；`ttlMs: 0` 关闭响应级缓存（会话级增量仍生效）。所有路由只接受 loopback Host 与 GET（防 DNS rebinding），规则在 `lib/index.js` 的 `isLoopbackRequest` / `guard`。

### 3.3 改完怎么生效

| 改了什么 | 怎么生效 |
| --- | --- |
| `lib/*.js`（宿主） | **重启 DSH**，再强刷浏览器 |
| `client.js`、`locale/*.json`（浏览器） | 刷新页面即可（客户端插件热更） |
| `cordis.patch.yml`（挂载 / 配置） | 重启 DSH |

如果你的 DSH 是 `link:` 安装，改的是 clone 里的文件；如果是 npm 安装，改完要重新 `npm pack` + 重装，或者临时切到 `link:` 开发。

---

## 4. 数据契约

**这一节是维护的重点。** 历史上所有「数字不对」的报障都出在这里，而不是出在图怎么画。

### 4.1 「全部」不是窗口：两套分母并存

四个窗口（24h / 7d / 14d / 30d）是从 31 天小时桶里切出来的。而「全部」是另一件事：整份语料。

因此 `/history` 同时给出两套数字，**它们回答不同的问题，不能互相替代**：

| 来源 | 字段 | 覆盖范围 | 谁在用 |
| --- | --- | --- | --- |
| 保留期日序列 | `days[]`、`totals.{tokens,turns,costCNY,maxDailySessions}` | 只含**保留期内**有活动的天（默认 400 天）；`days[].costCNY` 只含模型费 | 柱状图、历史卡的条形 |
| 永不裁剪累计 | `totals.lifetime.*` | 逐会话累加，不随日活层裁剪 | KPI 四张卡、历史卡汇总格、成本环、模型表 |

约定：KPI 卡与历史卡**同源**（都读 `totals.lifetime`），否则同屏会出现两个「总成本」差一个搜索费——这个 bug 犯过一次。

### 4.2 成本有两个基准

与窗口档完全同构，别混用：

- `costCNY` = **模型行之和**（不含官方搜索费）→ 每日卡副标题、Token 环中心
- `costCNYTotal` = 上者 **+ 官方搜索费** → 成本 KPI、成本构成环、历史卡

`historyToOverview()` 里要把宿主 `lifetime.costCNY`（已含搜索费）拆成这两个字段，**减一次、加一次都不能省**。

### 4.3 官方搜索费只算一次

DSH 按次计费的官方搜索（单价 `SEARCH_REQUEST_PRICE_CNY`）在会话聚合里**已经计入** `aggregate.costCNY`——会话列表要用这个口径。所以历史汇总必须拆：

```js
lifetime.costCNY       += aggregate.costCNY - aggregate.searchCostCNY;  // 模型费
lifetime.searchCostCNY += aggregate.searchCostCNY;                      // 单独记
lifetime.searches      += aggregate.searches;
// 输出时再合一次：lifetime.costCNY = 模型 + 搜索
// models 末尾补一条 route: "official/server-tool-search"、tokens: 0、costsOnly: true 的合成行
```

合成行是必需的：成本构成环按「分片之和 == 总额」画，缺这一片会留下一个看不见的缺口。客户端还会对旧宿主兜底补这一片。

恒等式（加断言时直接抄）：

```
lifetime.costCNY  == Σ models[].costCNY          // 含 costsOnly 行
lifetime.tokens    == Σ models[].tokens          // 不含 costsOnly 行
Σ models[].costCNY == Σ costComposition[].costCNY
```

### 4.4 `null` 表示「算不出来」，不是 0

- `cacheHitRate`：分母（input + cacheRead + cacheWrite）为 0 时返回 `null`，客户端显示「—」；分量齐全时客户端自己推导。**返回 `0` 会被读成「全部未命中」**，那是另一个错误的陈述。
- 客户端判空必须在 `Number()` **之前**：`Number.isFinite(Number(null)) === true`，`Number(null) === 0`。
- 同理：`JSON.stringify(NaN)` / `JSON.stringify(Infinity)` 都会变 `null`。所以宿主在累加处就把非有限值钳制掉（见 §4.5），而不是指望后续环节。

### 4.5 非有限数在宿主累加处拦掉

`buildHistory` 里所有累加都过 `count()`：非有限值 → 0，超出安全整数 → 夹到 `MAX_SAFE_INTEGER`。原因：一条溢出的 usage 日志会让 `Infinity` 进 payload，序列化成 `null`，客户端再归 0——**不崩，只是把整页真数字静默抹成 0**。这是最难查的一类 bug，别把它放回代码里。

### 4.6 `window=all` 是非法值

`/overview` 与 `/heavy` 只认 `WINDOWS` 里的四个键。传 `all` **不会报错**，会静默回落到配置里的默认档，响应里只有 `window.key` 能看出真相。

客户端在「全部」档请求这两个端点时**不带** `window` 参数；排行榜与指标卡一律改读 `/history`。任何「宿主是不是偷偷换了窗口」的怀疑，都去响应里读 `window.key`。

### 4.7 保留期

- 小时桶：31 天（最大窗口所需）。
- 日活层 + 排行榜日明细：400 天（`MAX_DAILY_AGE_MS`）。
- 排行榜明细和日序列**同口径**，否则「全部」档的排行榜会静默只有最近 31 天——这个 bug 犯过一次。

调小 400 只需要改 `lib/aggregate.js` 一处（`MAX_DAILY_AGE_MS`）；调大之前先量内存：每个会话每个活跃日每个名字一条记录（实测 257 会话：31 天口径 2318 条 → 400 天口径 3202 条，×1.38）。

---

## 5. 代码地图

行号会漂，按函数名 grep。

| 文件 | 找什么 |
| --- | --- |
| `lib/aggregate.js` | `summarizeSessionEvents` 单会话事件 → 聚合（lifetime 标量、`lifetimeModels`、`dailyActivity`、三张 day 排行榜、小时桶）<br>`pruneSessionAggregate` 裁剪（小时桶 31d；日活+排行榜 400d）<br>`buildOverview` 窗口档 payload（含 `costUSD`、搜索合成行）<br>`buildHistory` 全周期（`days` / `totals` / `lifetime` / `models` / 三张排行榜）<br>`buildHeavy` 热力 + 会话列表<br>`leaderboardOf` / `buildToolLeaderboard`（`dayRange` 传 `undefined` = 全周期） |
| `lib/pricing.js` | 价目表、峰谷判定、`costOfUsage`、`normalizeUsage`。改价 = 改 `PRICE_TABLE_VERSION` 与表，别忘 `docs/PRICING.md` |
| `lib/index.js` | `apply` 注册路由与 live 采样<br>`buildOverviewPayload` / `buildHeavyPayload` / `buildHistoryPayload` 三个缓存入口<br>`runScan` 增量扫描（revision 命中即复用）<br>`classifyReadFailure` 失败三分类 |
| `client.js` | `StatsView` 布局与全部档切换<br>`historyToOverview` 把 `/history` 适配成 overview 形状（口径都在这里）<br>`HistoryCard` 历史卡<br>`DailyCard` / `DonutCard` / `CostDonutCard` / `ModelDetailCard` 图表<br>`LeaderboardCard` 三张排行榜<br>`buildModelSeries` 模型 → 图表序列（含「其他」桶与 `costsOnly` 排除） |
| `docs/API.md` | 对外契约。**改 payload 先改这里** |
| `tools/selfcheck*.mjs` | 三套自检 |

---

## 6. 测试

### 6.1 三套自检各测什么

```bash
npm run selfcheck     # = 73 核心 + 53 宿主 + 74 客户端 = 200 项
```

| 套件 | 不依赖 | 测什么 |
| --- | --- | --- |
| `tools/selfcheck.mjs` | 假事件 | 事件 → 聚合、成本/峰谷、日活与裁剪、热力、三张排行榜、会话列表、`buildHistory` 口径恒等式 |
| `tools/selfcheck-host.mjs` | 假 cordis ctx | `apply()` 注册的路由：状态码、payload 结构、Host/方法限制、缓存、预热、部分扫描披露 |
| `tools/selfcheck-client.mjs` | 假 window/document/React | 直接渲染一遍：文案、数字、热力格数、排行榜宽度、排序/搜索、空状态、降级 |

三者都不联网、不起 DSH、不写用户数据。它们也是**唯一**能进 CI 的东西——仓库没有配置 CI，发布前手动跑。

### 6.2 「全绿」不等于「对」

3.2.1 之前三套自检也是全绿，但那一批 bug 全都能过：客户端套件当时**完全没有** `historyToOverview` 的用例，核心套件**完全没有**调用 `buildHistory`。

所以规则是：**改数据口径，先想清楚哪条断言会因此变红**。红了先怀疑代码，再看是不是断言本身写错了。加断言时按这个优先级：

1. 恒等式（`lifetime.costCNY == Σ models` 这类）比具体数字稳。
2. 用极端的 fixture 把两条路径拉开（比如 7d 总量故意比 lifetime 小两个数量级），任何「本该读 A 却读了 B」都会失败。
3. 断言用户的可见文本（`平均每会话 18M`），而不只是内部字段——防止「值对但没渲染」。

### 6.3 对拍真实语料

自检用合成数据，只能保证逻辑自洽；**数字是否真的对，要和独立 oracle 对拍**：直接从 `.jsonl.zstd` 解压、自己累加 usage，再和面板的 `lifetime.*`、四个窗口、日序列、逐 route 汇总逐个比。

推荐做法（也是本项目审计时用的）：

```bash
cp -r <DSH>/home/sessions /tmp/sessions-snapshot   # 先冻结快照，否则审计自身的日志会追加造成假差异
```

再写脚本读快照、调插件导出的纯函数（`summarizeSessionEvents` / `buildHistory`），比对。注意冻结快照这一步：不做的话会看到「面板比 oracle 多 79 万 token」这种幻象。

> 现状：审计用的脚本没有进仓库（它们是临时产物）。如果你要长期保留一条对拍链路，建议精简后放进 `tools/audit/`，并同步 `package.json` 的 `files`——这件事还没做，列在 §9 的 TODO 里。

### 6.4 浏览器验收

`tools/verify/` 下有几个走 CDP 的脚本（`qa-ui.mjs`、`qa-host-probe.mjs`、`host-live.mjs`、`perf-browser.mjs`），需要先开一个带 `--remote-debugging-port=9222` 和独立 `--user-data-dir` 的浏览器。它们不进 npm 包，属于开发工具。

日常最快的手工验收：切「全部」看三件事——KPI 与接口 `lifetime` 一致、**成本环中心 == 成本 KPI**、三张排行榜有行且没有「窗口」字样；再切一次 USD，确认没有 `$0.00`。

---

## 7. 发布

### 7.1 三处版本号

1. `package.json` 的 `version`
2. `README.md` / `README_en.md` 的徽章 `badge/version-X.Y.Z-12b886`
3. `README.md` 更新日志顶部加一行（写「现象 → 根因」，不是「优化了 XX」）

### 7.2 发布前

```bash
npm run selfcheck
npm pack --dry-run        # 确认 files 白名单没漏（tools/fixtures、locale、docs 都要在）
```

### 7.3 发布后：三项证据缺一不可

```bash
npm publish --registry https://registry.npmjs.org
```

**`npm publish` 打印 `+ pkg@ver` 不代表发布成功。** registry 是元数据先落库、tarball 后落盘，中间有一段「有版本号、没包」的窗口。验收标准：

1. packument 里有这个版本，`dist-tags.latest` 指过去；
2. `HEAD <dist.tarball>` 返回 200；
3. **从 registry 真装一次**，跑 `npm run selfcheck` 全绿。

```bash
npm install dsh-session-stats-panel@X.Y.Z --registry https://registry.npmjs.org --ignore-scripts
cd node_modules/dsh-session-stats-panel && npm run selfcheck
```

### 7.4 关于 2FA

npm 账号开了 2FA 时，`npm publish` 会以 `EOTP` 失败，并在响应里给出 `authUrl` / `doneUrl`：在浏览器完成授权，再把拿到的一次性口令作为 `npm-otp` 请求头发起重试（注意：`npm publish --otp` 会忽略这种非 TOTP 格式的值）。嫌麻烦就用 npm 的 automation token（受限，见 npm 官方对 2FA bypass token 的政策）。

发完建议在 GitHub 打 tag 并写 release notes（本仓库历史上有几个版本没打 tag，是遗留问题，新版本请补上）。

---

## 8. 兼容性与演进规则

这个插件装在别人的 DSH 里，宿主与前端**可能不同步**（前端刷新就生效、宿主得重启）。所以：

- **`/history` 的 payload 只增不减、不改变已有字段的语义。** 新增字段必须让旧客户端能忽略。
- **客户端必须能在旧宿主上跑。** 现状就有降级路径：没有 `totals.lifetime` 时回退到日序列；没有 `toolLeaderboard` 时三张排行榜显示「暂无数据」而不是错数字；没有 `costUSD` 时按 `usdRate` 自己算；没有搜索合成行时自己补一片。新增依赖前先想「旧宿主没有这个字段会怎样」。
- **不要为了一个端点的新字段去改另一个端点。** `/overview` 与 `/heavy` 的契约是四个窗口的基础，`/history` 是后加的。
- `totals.sessions` 曾经是个恒零字段（日会话数不可相加），3.2.2 删掉换成了 `peakDay.sessions` + `maxDailySessions`。**删字段是破坏性的**，那次是趁「客户端是唯一消费者」才敢动——以后别轻易这么做。
- dsh 版本要求见 `package.json` 的 `peerDependencies`（`@deepseek-ai/dsh >= 0.2.1-rc.5`）。用了新的 DSH 能力要同时抬这个下限。

---

## 9. 已知限制与 TODO

**限制（不是 bug，别去「修」成更差的形式）**

- 少数会话日志会被 DSH 自己的格式读取器拒读（`SessionFormatError` 一类），这部分 token / 成本不计入，总量因此偏低。面板的做法是**如实披露**（顶部提示可展开，列会话、标题、`unreadable` / `timeout` / `unknown` 三分类），而不是猜一个数补上。
- 「刷新」按钮在 `ttlMs`（默认 60 秒）内会拿到同一份响应。四个窗口档一直如此，属既有设计。
- 某天计数是非有限值时按 0 画（空柱 + `0 tokens`），与「真的 0」无法区分。宿主已不再产出非有限值，属显示层取舍。
- 「全部」档的排行榜日明细有理论上界（每会话每活跃日每名字一条）。语料爆炸增长时可把 `leaderboardCutoffDay` 收回 31 天（`lib/aggregate.js` 一处），代价是「全部」的排行榜又变成近一个月。
- `qa-ui.mjs` 的 UI-52 用例出现过一次偶发失败，单独重跑 3/3、全量 45/45 通过，未追根因，视为 flaky。

**TODO（欢迎 PR）**

- [ ] 把审计期的真实语料对拍脚本精简后放进 `tools/audit/`（见 §6.3）。
- [ ] 给 `npm run selfcheck` 之外加一条「真实语料对拍」的可选命令，README 里写清它需要本机 DSH 语料。
- [ ] 客户端「刷新」按钮能真正破缓存（宿主加一个 `refresh=1` 参数跳过响应级缓存即可）。
- [ ] 补 GitHub Actions：至少跑 `npm run selfcheck`（当前无 CI）。
- [ ] 历史版本补 tag / release notes。

---

## 10. 设计决策记录（为什么是这样）

**为什么「全部」要独立端点，而不是第 5 个窗口？**
四个窗口是 31 天小时桶的切片，装不下整份语料；把日活层硬塞进窗口解析会让两个数据结构互相污染。独立端点 = 独立的保留期、独立缓存、独立口径，代价是多一个请求（只在选中「全部」时才发）。

**为什么保留两套 totals 而不是合成一个？**
合成会逼我们二选一：要么 KPI 用会被裁剪的日序列（老会话凭空消失），要么柱状图用不裁剪的累计（柱子和总额对不上）。两套并存，各自标注覆盖范围，是唯一诚实的做法。

**为什么成本有两个基准？**
官方搜索按次计费、没有 token，因而没有「每天多少」的概念。把它放进总成本（KPI）是对的，塞进「模型行之和」就会让构成环多一片、且和模型表对不上。窗口档本来就这么分，历史档必须同构。

**为什么客户端做 `historyToOverview` 的适配，而不是让宿主直接返回 overview 形状？**
`/history` 是「另一件事」的 payload，硬转成 overview 形状会把「日序列 vs lifetime」这个区别藏在宿主里。现在转换点只有一处（`historyToOverview`），审计一眼能看全，测试也只测这一个函数。

**为什么排行榜明细和日活层同保留期？**
「全部」档如果排行榜只有 31 天，用户看到的是「KPI 是全部、排行榜是上个月」，且卡片上没有任何窗口标注——这是 3.2.2 修掉的真 bug。放宽到 400 天前先量过内存（×1.38），不是拍脑袋。

**为什么 `cacheHitRate` 用 `null` 而不是 0？**
「算不出来」和「全部未命中」是两个事实，工程上最省事的做法（默认 0）恰恰是最容易误导用户的。

---

## 11. 给下一个维护者

这个插件的难点从来不是图表，而是**「这个数是不是真的」**。用户打开面板是为了看自己花了多少——一个安静的错数字比一个崩溃更伤人。

所以：动口径前先读 §4，改代码后跑 §6.1，发版前做 §7.3 的三项验收。如果哪天你发现某个数与接口真值对不上，**先在 payload 里找证据，再怀疑渲染**——至今为止所有「显示不对」都源于 payload 本身，不是画错了。

欢迎提 issue，也欢迎直接 PR。
