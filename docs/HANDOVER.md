# 交接文档 · dsh-session-stats-panel

> 这份文档写给「接下来接手这个插件的人」——包括三个月后的你自己。
> 目标：不用读 400 行 diff，也能知道现在是什么状态、数字为什么这么算、怎么验证、哪些坑已经踩过。
>
> 最后更新：2026-12-08 · 对应版本 **3.2.3**

---

## 0. 三十秒现状

| 项 | 状态 |
| --- | --- |
| 仓库版本 | `3.2.3`（`git log` 顶部 `chore(release): 3.2.3`） |
| npm | `latest = 3.2.3`，已回查 packument + tarball HEAD 200 + 从 registry **真装一次**跑过客户端自检 |
| 本机安装 | `home/plugins/dsh-session-stats-panel` 已同步到 3.2.3，7 个文件哈希与仓库逐个一致 |
| 自检 | `npm run selfcheck` = 73 + 53 + 74 = **200 项全过** |
| 真实语料 | 261 个会话（257 可读），与独立 oracle 对拍**逐位相等**（0 差异）；4 个会话被 DSH 读取器永久拒读，面板如实披露 |
| 未决缺陷 | 0 条影响数字的；3 条写进 §6 的已知限制 |

最近这一轮（3.2.1 → 3.2.3）修的都是**「全部」档的口径错误**：数字标签写着「全部」，实际读的是 7 天 / 31 天，或者同屏两张卡用的不是同一个分母。用户最初的报障是「全部的量还没我 30 天的量多」，根因就是 `window=all` 被宿主静默回落成默认窗口。

---

## 1. 环境与路径

| 东西 | 路径 |
| --- | --- |
| 源码仓库 | `E:\FILES FOR DSH\dsh-session-stats-panel` |
| 已安装副本 | `E:\Program Files\deepseekharness-webui\home\plugins\dsh-session-stats-panel` |
| 真实会话语料 | `E:\Program Files\deepseekharness-webui\home\sessions`（`.jsonl.zstd`） |
| DSH 依赖根 | `E:\Program Files\deepseekharness-webui\node_modules\@deepseek-ai\` |
| Web GUI | `http://127.0.0.1:2820`（带 token 的地址在 `logs\ready-url.txt`） |
| 审计产物 | `_notes\audit\`（**被 `.gitignore` 忽略，只在本机**） |

- DSH 运行时：`0.2.2-rc.5`（`dsh --version`）
- 插件节点要求：`node >= 22.19.0`
- 零构建：`client.js` 就是产物，没有打包步骤

### 安装目录是副本，必须手动同步

源码改了不等于生效。**先自检、再同步、再验哈希**：

```powershell
$src="E:\FILES FOR DSH\dsh-session-stats-panel"
$dst="E:\Program Files\deepseekharness-webui\home\plugins\dsh-session-stats-panel"
foreach ($f in @("lib\index.js","lib\aggregate.js","client.js","package.json","README.md","README_en.md","docs\API.md")) {
  Copy-Item "$src\$f" "$dst\$f" -Force -ErrorAction Stop
  $a=(Get-FileHash "$src\$f").Hash; $b=(Get-FileHash "$dst\$f").Hash
  "{0,-16} {1}" -f $f, $(if ($a -eq $b) {"一致 $($a.Substring(0,8))"} else {"不一致!"})
}
```

> 踩过：一次性把多个源文件 `Copy-Item` 到一个目标目录时，`lib\*.js` 静默没被覆盖（目标还是旧字节）。
> 改成**逐个文件复制 + 逐个比对哈希**之后才可靠。

---

## 2. 运行时事实（最容易踩的几条）

1. **`client.js` 存盘后刷新页面就生效**；**`lib/*.js` 必须重启宿主进程**。前端热更救不了宿主。
2. 改了宿主代码但没重启时，浏览器会呈现「新前端 + 旧宿主」的降级态：例如 `history` 里没有 `toolLeaderboard`，三张排行榜显示「暂无数据」——这是兼容路径，不是 bug。
3. **本机 npm 默认 registry 是镜像**（`registry.npmmirror.com`）。所有 `npm` 命令都要显式 `--registry https://registry.npmjs.org`。
4. **发布要 2FA**：`npm publish` 会 `EOTP` 失败。用 `_notes/publish.mjs`：PUT 拿到 401 的 `authUrl`/`doneUrl` → 人工在浏览器授权 → 轮询 `doneUrl` 取一次性口令 → 以 `npm-otp` 头发起重发。
5. **发布成功的唯一证据**是三件事同时成立：packument 该版本存在、tarball `HEAD` 200、从 registry **真装一次**能跑。`npm publish` 打印 `+ pkg@ver` 不算（registry 是元数据先落库、tarball 后落盘，中间有一段「只有版本号没有包」的窗口）。
6. `3.2.1` 从未真正发布成功过（版本列表里没有它）——历史包袱，别再疑惑「为什么 3.2.1 和 3.2.2 差这么多」。

---

## 3. 数据口径（这一轮所有 bug 都出在这里）

「全部」档不是窗口。它有两套并存的数字，**任何改动都必须先分清自己在动哪一套**：

| 来源 | 字段 | 含义 | 谁在用 |
| --- | --- | --- | --- |
| 保留期日序列 | `days[]`、`totals.{tokens,turns,costCNY,maxDailySessions}` | 只含保留期（400 天）内有活动的天，`days[].costCNY` **只含模型费** | 柱状图、历史卡的条形图 |
| 永不裁剪累计 | `totals.lifetime.*` | 逐会话累加，跨会话 `dailyActivity` 被裁剪它也还在 | KPI 四张卡、历史卡四个汇总格、成本环/模型表 |

### 成本有两个基准（与窗口档完全同构）

- `totals.costCNY` = **模型行之和**（不含官方搜索费）→ 每日卡副标题、Token 环中心
- `totals.costCNYTotal` = 上者 **+ 官方搜索费** → 成本 KPI、成本构成环、历史卡

历史卡读数时用 `lifetime.costCNY`（含搜索费，与 KPI 同源）；`historyToOverview` 里再把搜索费减回去当 `costCNY`，加回去当 `costCNYTotal`。**两处都不能省**，否则同屏两个「总成本」会差一个搜索费。

### 搜索费只算一次

`aggregate.costCNY` **已经包含**搜索费（会话列表要用这个口径），所以：

```js
lifetime.costCNY += aggregate.costCNY - aggregate.searchCostCNY;  // 减出来
lifetime.searchCostCNY += aggregate.searchCostCNY;                 // 单独记
// 输出：lifetime.costCNY = 模型 + 搜索，且 models 末尾补一条官方搜索合成行
```

恒等式（`_notes/audit/verify-history-invariants.mjs` 守着）：

```
lifetime.costCNY == Σ models.costCNY            // 含那条 costsOnly 行
lifetime.tokens   == Σ models.tokens            // 不含 costsOnly 行
Σ models.costCNY  == costComposition 之和       // 环图不缺片
```

### 其它三条硬约定

- **`cacheHitRate` 不能拿 `0` 表示「算不出来」**：分母为 0 时宿主返回 `null`，客户端显示「—」；有 `input`/`cacheRead` 分量时客户端自己推导。`JSON.stringify(NaN)` 会变 `null`，所以客户端判空要在 `Number()` 之前。
- **非有限数在宿主累加处就钳制**（`count()`：非有限 → 0，超出安全整数 → 夹到 `MAX_SAFE_INTEGER`）。否则一条畸形日志能让整页 JSON 变 `null`，客户端再归 0，静默把真数字抹成 0。
- **`window=all` 是非法值**：`/overview` 与 `/heavy` 只认 `WINDOWS`（24h/7d/14d/30d），传 `all` 会被**静默**回落成配置的默认档。客户端在「全部」档请求这两个端点时**不带** `window` 参数，排行榜与指标卡一律改读 `/history`。

---

## 4. 版本历史与证据

| 版本 | 修了什么 | 根因 | 守卫 |
| --- | --- | --- | --- |
| 3.1.3 | 读取失败的会话只报数字 → 可展开明细（`scan.failures`，`reason` 分 `timeout`/`unreadable`/`unknown`） | 用户不知道少了哪个会话 | `selfcheck-host` 部分扫描、`selfcheck-client` 部分提示 |
| 3.2.0 | 新增「全部」视图 + `/history` 端点；日活保留期 60 → 400 天 | 31 天小时桶装不下全语料 | `selfcheck-host` 的 history 段 |
| 3.2.1 | 全部档切换到 `/history` 供数 | 全部档仍在请求 `/overview?window=all`，宿主回落 7d（实测 711.7M vs 真值 4.31B） | `selfcheck-client`「all tab uses lifetime KPIs」 |
| 3.2.2 | 六处口径 + 一处契约收敛（见下） | 见下表 | 新增 4 条客户端用例 + 3 条宿主/核心用例 |
| 3.2.3 | USD 下搜索费副标题 ¥2.73 显示成 `$2.73`（虚高 7 倍） | 符号跟币种、金额没换算 | `selfcheck-client` USD 断言 |

3.2.2 的六处，逐条记一下（都是「同屏数字互相矛盾」类）：

1. 会话卡「平均每会话 0 tokens」——`historyToOverview` 没产出 `avgTokensPerSession`，`formatTokens(undefined)` 返回 `"0"`。
2. USD 下环图/模型表/日柱/每日卡合计全 `$0.00`——`history` 不产出 `costUSD`，`formatMoney(undefined)` 返回 `"0.00"`，不报错只是安静地错。现在在 `historyToOverview` 按 `usdRate` 派生。
3. 成本构成缺「官方搜索」片——窗口路径有合成行、历史路径没有，环尾留缺口。
4. 历史卡与 KPI 成本不同源——历史卡读日序列、KPI 读 lifetime，恒差一个搜索费。
5. 三张排行榜仍是 7 天——`/heavy?window=all` 静默回落，且卡片没写窗口；`buildHistory` 现在自带全周期排行榜。
6. 全部档仍在发 `window=all`——客户端改发不带 `window`。

附带：`totals.sessions` 是恒零字段（日会话数不可相加）→ 换 `peakDay.sessions` + `maxDailySessions`；排行榜日明细保留期 31 → 400 天（**先量后改**：257 会话实测条目 2318 → 3202，×1.38，约 0.5 MB）；`listSessions()` 返回非数组改为 `500 history_failed`，不再伪装成「没有活动」。

---

## 5. 验证方式（按成本从低到高）

```powershell
# 1) 三套自检，200 项，约 20 秒
cd "E:\FILES FOR DSH\dsh-session-stats-panel"
npm run selfcheck          # 73 核心 / 53 宿主 / 74 客户端

# 2) 真实语料口径（读本机 261 个会话，约 30 秒）
node _notes\audit\verify-history-invariants.mjs
node _notes\audit\verify-cost-identity.mjs

# 3) 畸形输入边界（37 个场景，构造坏数据打宿主与渲染层）
node _notes\audit\edge-audit.mjs
```

- `_notes/audit/` 里有四路子智能体的完整报告：`data-audit.md`（与 oracle 对拍）、`ui-audit.md`（真浏览器五档验收 + 截图）、`edge-audit.md`（37 场景边界）、`code-audit.md`（静态审查 15+5 条）。
- 浏览器验收脚本在 `tools/verify/`：`qa-ui.mjs`、`qa-host-probe.mjs`、`host-live.mjs`、`perf-browser.mjs`。它们依赖 CDP（默认 `--remote-debugging-port=9222` + 独立 profile），拿不到浏览器会直接报错。
- 只改前端时，最快的确认路径是：同步 `client.js` → 刷新页面 → 切「全部」和 USD 各看一眼。

**别只信「测试全绿」**：3.2.2 之前三套自检也是全绿，但上面六个 bug 全都能过 CI。这一轮补的断言就是专门守它们的——所以以后改口径，**先想清楚哪条断言会因此变红**，红了先怀疑代码、再看是不是断言写错了。

---

## 6. 已知限制与未做项

| 项 | 影响 | 备注 |
| --- | --- | --- |
| 4 个会话被 DSH 读取器拒读（全部 `SessionFormatError`，永久不可读） | 「全部」总量偏低（审计当时实测约 372 万 tokens / 0.084% / 约 ¥37） | 面板如实披露 `scan.failures` 并按 `reason` 分类（`unreadable` / `timeout` / `unknown`）。修它要动 DSH 的会话日志格式处理，不在插件范围 |
| 「刷新」按钮在 60 秒 TTL 内拿到同一份 payload | 点刷新看不出变化 | 四个窗口档一直如此，属既有设计；要改需给宿主加 cache-bust 参数 |
| 某天计数非有限时按 `0` 显示 | 空柱 + `0 tokens`，与「真的 0」无法区分 | 宿主已不再产出非有限值（累加处钳制），属显示层语义取舍 |
| 排行榜明细内存有理论上界 | 每会话每活跃日每名字一条 | 400 天保留期下最坏情况仍是百 MB 级，但实测 ×1.38；若语料爆炸式增长，把 `leaderboardCutoffDay` 收回 31 天即可（`lib/aggregate.js` 一处） |
| `qa-ui` 的 UI-52 曾偶发失败一次 | 单独重跑 3/3、全量 45/45 通过 | 未追根因，判为 flaky |

---

## 7. 接手先做什么

1. `npm run selfcheck` —— 确认起点是绿的（200 项）。
2. 打开面板，切「全部」，核对三件事：KPI 与接口 `lifetime` 一致、**成本环中心 == 成本 KPI**、三张排行榜有行且标题下没有窗口字样。
3. 动 `/history` 相关代码前，先读 `docs/API.md` 的「两个口径」段落；动客户端 reshuffle 前，先读 §3。
4. 改 `StatsView` 里 hook 的数量或顺序时，**必须同步** `tools/selfcheck-client.mjs` 的 `stateQueue`（`[windowKey, currency, 0, overviewSlot, heavySlot, historySlot, live, heatmapMode, query, sort, withSubagents]`），否则所有客户端用例会串位。

---

## 8. 关键位置速查

| 文件 | 位置 | 职责 |
| --- | --- | --- |
| `lib/aggregate.js` | `summarizeSessionEvents` (@497) | 单个会话事件 → 聚合（lifetime 标量、`lifetimeModels`、日活、三个 day 排行榜、小时桶） |
| | `pruneSessionAggregate` (@682) | 裁剪：小时桶 31 天；日活 + 排行榜明细 400 天 |
| | `buildOverview` (@882) | 窗口档 payload（含 `costUSD`、官方搜索合成行） |
| | `buildHistory` (@1334) | 全周期：`days`/`totals`/`lifetime`/`models`/三张排行榜 |
| | `buildToolLeaderboard` (@1642) | 传 `undefined` 的 `dayRange` = 全周期排行榜 |
| `lib/index.js` | `apply` (@484) | 注册 4 条路由 + live 采样 + 三个缓存 |
| | `buildHistoryPayload` (@738) | `/history` payload 组装（含排行榜、coverage） |
| `client.js` | `useHistory` (@828) | 只在「全部」档发请求 |
| | `HistoryCard` (@1963) | 历史卡：汇合格读 `totals.lifetime`，条形读 `days` |
| | `historyToOverview` (@2434) | 把 `/history` 适配成 overview 形状：`avgTokensPerSession`、`costUSD`、`costCNY` vs `costCNYTotal`、搜索片兜底 |
| | `StatsView` (@2601) | 全部档的 `windowParam=null`、`rankSource` 切到 history、成本双基准 |

> 行号会漂，**以函数名为准**，需要时 `grep "^function\|^export function"`。

---

## 9. 踩过的坑（下次别再踩）

- **`+ pkg@version` 不等于发布成功**。唯一可信证据是 tarball 200 + 真装能跑。
- **`window=all` 不会报错，只会安静地给你 7 天**。任何「宿主认不认这个参数」的怀疑，都要去响应里读 `window.key`。
- **`Infinity` / `NaN` 过 JSON 会变 `null`**，客户端再 `Number(null)=0`。危险的不是崩溃，是「静默变 0」。所以钳制要放在宿主累加处。
- **`Number(null) === 0`**，`Number.isFinite(Number(null)) === true`。判断「null 表示不可计算」必须在转换之前。
- **`tools/*.mjs` 是 CRLF**。用脚本批量改写容易产生巨量空白 diff，核实用 `git diff -w`。
- **子智能体的可用路由受会话白名单限制**：这台机器上 `opencode-go` 不在白名单（报错原文会列出允许的路由），这轮用的是 `deepseek-account/deepseek-flash`。
- **一次性复制多个文件到安装目录可能静默失败**，逐个复制 + 逐个哈希比对。
- **审计脚本在 `_notes/`，被 gitignore**：它们才是口径的可复现证据。要长期保留就复制进 `tools/`（记得同时改 `package.json` 的 `files`）。

---

## 10. 发布流程（照抄即可）

```powershell
cd "E:\FILES FOR DSH\dsh-session-stats-panel"

# 1) 版本号 + 徽章 + README 更新日志（三处一起改）
#    package.json version / README.md+README_en.md badge/version-X.Y.Z-12b886 / 更新日志顶部加一行

# 2) 全绿再发
npm run selfcheck

# 3) 提交、推送、打包
git add -A; git commit -m "chore(release): X.Y.Z"; git push origin main
npm pack --registry https://registry.npmjs.org

# 4) 走 2FA 发布（脚本会打印 authUrl，浏览器授权后自动继续）
node _notes\publish.mjs

# 5) 回查 + 真装
$m = Invoke-RestMethod "https://registry.npmjs.org/dsh-session-stats-panel" -Headers @{ "cache-control" = "no-cache" }
$m.'dist-tags'.latest
# 再从 registry 装到临时目录跑 npm run selfcheck
```

发布脚本的判定逻辑（别改坏）：`PUT` 401 → 取 `authUrl`/`doneUrl` → 轮询 `doneUrl` 拿一次性口令 → 以 `npm-otp` 头重发 `PUT` → 回查 packument **且** tarball `HEAD` 200 才算成功。
