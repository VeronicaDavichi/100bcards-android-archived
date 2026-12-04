# 100b-app · 1000亿分之一 WebView 助手

> ⚠️ **2026-12-04：站点已关闭。** 作者在小红书公告「应相关部门要求，网站无限期关闭」（2026-12-03 21:20）。
> 因此「抓取线上首页」这条主链路**不再可用**：任何联网加载都会失败。
>
> 我们在此之前已完整落盘最后版本，可据此做**纯离线版**：
>
> | 资产 | 位置 | 大小 |
> |---|---|---|
> | 首页完整快照（可离线运行） | `../archive/2026-12-03-1426/site.html` | 7,356,239 B |
> | App 私有数据（存档 20 份 + 人物库） | `../archive/2026-12-03-1426/appdata.tar` | 8,128,512 B |
> | 数据包原型（人物/配置 + 指纹） | `../analysis/pack-poc.json` | 823,434 B |
> | 五档光效烘焙贴图 | `../analysis/baked/*-h-q75.webp` | 839 KB |
>
> 若要继续使用，唯一路径是**把 `site.html` 打进 APK assets**，让 App 完全离线运行。

把 <https://100bcards.com/> 装进一个安卓 WebView，并在上面叠一个可拖动的浮动圆钮：
点它进设置页，圆钮变成返回；设置页里有 **存档导入/导出** 和 **定向抽卡注入**。

- 交付物：`100b-app-debug.apk`（debug 签名，可直接装）
- 使用说明：[使用说明.md](使用说明.md)

## 结构

```
100b-app/
├─ app/src/main/java/com/b100b/app/
│  ├─ MainActivity.kt      单 Activity：FrameLayout = WebView + 加载提示 + ComposeView(设置) + 圆钮
│  ├─ AppUi.kt             设置页（Compose）：导入 / 导出 / 注入 / 自检
│  ├─ GameWeb.kt           GameWebHost：抓首页 → 改写 → 本地端口喂给 WebView；SaveIo 读写存档与桥接
│  ├─ PagePatcher.kt       两处文本手术：注入点 + window.__b100 桥
│  ├─ LocalGameServer.kt   127.0.0.1:18888 的极简 HTTP 服务（固定端口保 origin 稳定）
│  ├─ People.kt            人物库(people.tsv) + 注入代码生成器（移植 cardSnippet）
│  └─ AppPrefs.kt          注入配置 / 圆钮位置 / 状态
├─ app/src/main/assets/people.tsv   2001 位人物（fstyou/100bcards-browser 2026-12-01 快照）
└─ 使用说明.md
```

## 关键设计（踩过的坑都写在这）

**① WebView 不能用 Compose 的 AndroidView 包。**
实测红魔 NX809J / Android 16：WebView 放进 `AndroidView` 后只画 Chromium 的 checkerboard
（页面 JS 正常跑、`document.readyState=complete`，就是不栅格化）。改成把 WebView 直接
`addView` 到 `FrameLayout`，Compose 只负责设置页，问题消失。对照实验证明纯 WebView 页正常。

**② 不能靠 `shouldInterceptRequest` 改写主文档。**
返回自定义响应后 WebView 会停在 `about:blank`，文档变成不透明源，`localStorage` 直接
`SecurityError`，游戏脚本一开跑就挂。

**③ 不能用 `loadDataWithBaseURL` 塞 5.5MB。**
data: URL 在主线程做 base64+整篇解析，把主线程卡死（黑屏、圆钮点不动）。

**④ 正确的做法：本地回环 HTTP 服务。**
`GameWebHost` 在后台线程抓 `https://100bcards.com/`（5.5MB）→ `PagePatcher` 改写 →
丢给 `LocalGameServer`（`ServerSocket` 绑 127.0.0.1:18888）→ `webView.loadUrl("http://127.0.0.1:18888/")`。
端口必须固定：localStorage 按 origin（含端口）隔离，端口一变存档就"丢"。
`network_security_config.xml` 只对 `127.0.0.1 / localhost` 放行明文。

**⑤ 不要用 INVISIBLE/VISIBLE 切换 WebView**（同样会只剩网格）。设置页用不透明界面盖住即可。

**⑤' 只支持竖屏**：`MainActivity` 锁 `android:screenOrientation="portrait"`（游戏是竖屏设计，
横过来排版会散）。manifest 里 `configChanges` 仍保留 orientation 等，避免无谓重建。

**⑥ 注入 = 在 HTTP 层改脚本。**
游戏的逻辑全在 `(()=>{...})()` 里，`finishPack/save/pending` 都是闭包私有，外部改不了。
所以在 `let person=pending;` 之后插入注入块（等价于你截图里在 `const packKey` 行下断点后粘代码），
闸门 `localStorage['__b100_left']` 每开一包自减 1；IIFE 结尾再挂 `window.__b100`
（暴露 save / loadPerson / personKey / identityOf / snapshot / historicalById 等 16 项）。

**⑧ 存档自动快照（血的教训）**。
2026-12-03 出过一次事故：为测特效用 `force-stop` 反复重启 App，某次页面加载到游戏**新版**，
触发存储迁移，把 lv480 / 1554 张卡的主档覆盖成 764 字符空号（`storeSave()` 直接覆盖、无版本保护）。
靠电脑上的 `100b-save.json` 才恢复。

现在：
- `GameWebHost.snapshotSave(reason)` 在**页面加载前 / 页面就绪后 / 每 5 分钟**各存一份快照到 `files/saves/`，
  文件名 `MMdd-HHmmss_reason.json`，保留最近 20 份，内容相同自动跳过；
- 设置页「存档 · 自动快照」可列表 + 一键恢复 + 手动快照；
- `backup-and-update.ps1` 是**打补丁前必跑的脚本**：先经 CDP 读出存档落到 `save-backups/`，校验 JSON 后再安装。

**⑨ 人物库运行时灌注**。`assets/people.tsv` 只是离线兜底（2026-12-01 快照）。真正使用的人物库在进设置页时
从**当前线上游戏页面**抓：`window.__b100.historicalById` → 紧凑数组 → `files/people-runtime.json`
（实测 1982 位，与游戏同版本）。抓不到才回退内置快照。

**⑦ 注入代码**（移植 `fstyou/100bcards-browser` 的 `cardSnippet()`）：```js
(() => {
  const id = <编号>;
  const targetMonth = <目标月序>;   // birth(月) + 年龄*12
  if (!historicalById.has(id)) throw new Error("这版游戏没有该历史人物编号");
  const identity = identityOf(id);
  const age = targetMonth - identity.birthMonth;
  if (age < 0 || age > identity.maxAge) throw new Error("年月超出生卒范围");
  person = snapshot(identity, age);
  return { 姓名: person.name, 年龄月数: person.age };
})()
```

## 疑似 ROM 兼容问题与自诊手段（2026-12-04）

**现象**：鸿蒙 4 手机全新安装后「首次进页面失败，点设置就闪退」。

已做的三层处理：

| 层 | 做法 |
|---|---|
| ① 已知必崩点已修 | `assets/people.tsv` 打包时被移除，`PeopleRepo.loadAsset()` 却直接 `assets.open` → 新机必抛 `FileNotFoundException`。现已全面 `runCatching` 兜底为空表 |
| ② 崩溃不再无声 | `setContent` 里对 `SettingsScreen` 加了 `runCatching`：组合阶段抛异常时**不闪退**，改为在屏幕上显示「设置页出错（已拦下，未闪退）」+ 完整堆栈，可截图发回 |
| ③ 崩溃日志可见 | 启动时若存在 `crash.txt`，弹**原生** `AlertDialog` 显示（带机型/系统/API/fxMode/settingsOpen 头信息），可「复制」/「清空」。日志同时写 `filesDir/crash.txt` 与 `Android/data/com.b100b.app/files/crash.txt` |
| ④ 不依赖 Compose 的逃生口 | **长按浮动圆钮（≥600ms）** 打开原生应急菜单：强制刷新 / 重新载入 / 切单层 / 切原版 / 停用·启用内置字体 / 查看崩溃日志 / 打开完整设置页 |
| ⑤ 字体自愈 | 如果设置页在组合阶段崩过，会自动把 `prefs.noFont = true`，下次进设置**退回系统字体**（Android/鸿蒙默认就是 Noto 系，观感接近），避免一直崩 |

> 排查顺序建议：装新包 → 若仍闪退，屏幕上会出现堆栈 → 截图即可定位；若 Compose 整体不可用，长按圆钮用原生菜单先恢复可用状态。

## 已知问题

| # | 现象 | 定位 | 计划 |
| --- | --- | --- | --- |
| 1 | **全新安装后一进设置页就闪退**（2026-12-04 修复） | `assets/people.tsv` 打包时已移除（第三方数据无 LICENSE），但 `PeopleRepo.loadAsset()` 仍直接 `ctx.assets.open("people.tsv")` 且**没有 try/catch**。老机器有 `files/people-runtime.json` 走运行时分支不会触发；**新机器首次进设置必崩** | 已修：`load()` 用 `runCatching { loadAsset(ctx) }.getOrDefault(emptyList())`；`loadAsset()` 读不到文件直接 `return emptyList()`；人物库为空时界面显示红字提示「点『重新灌注人物库』」 |
| 2 | **UR 卡"爆闪"**（2026-12-02 反馈，2026-12-03 实测结案） | 真机实测：rAF 60fps / 翻牌瞬间 114fps → **不是 JS 掉帧**；screencast 数真实合成帧 54–56fps，且「will-change 提层 / 缩小 5914px 光线层 / 停色相」三种改法**无显著差异** → **也不是栅格慢**。连抓 10 帧对比发现真凶：`.card-stage.UR .pool{animation:hue 6s infinite}` 用 `hue-rotate` 给**整张卡面**做色相循环，0.3 秒内卡面从绿粉整片转成紫蓝 → 大面积高饱和变色，观感即"爆闪" | 已用 CSS 档位解决，量化：帧间差异 **原版 2.64 → 轻量 0.25（↓10×）→ 护眼 0.08（↓33×）**。默认护眼，可切柔和/轻量/原版/**单层** |
| 3 | **退出重进卡在「正在载入」，且存档变 597 字符**（2026-12-02 已修，待真机验证） | 抓首页报 `Software caused connection abort`，旧兜底 `loadUrl(https://100bcards.com/)` 换了 origin → localStorage 变另一套（看着像存档没了）、桥接未就绪；且出错时遮罩没收掉 | 已修：①失败时优先用**磁盘缓存**（`cacheDir/last-page.html`）继续在本地 origin 加载；②无缓存则发本地错误页（同 origin，存档不动），引导用户「强制刷新线上页面」；③`fetchHtmlWithRetry` 重试 3 次；④`onReceivedError` 也调用 `onPageReady()` 收掉遮罩。**任何情况下都不再切到官网 origin** |

## 设置入口（底栏齿轮）

设置按钮不再用浮动圆钮，而是**嵌进页面底部栏**：`ⓘ` 与 `简体中文` 之间。

| 项 | 说明 |
|---|---|
| 注入位置 | `PagePatcher.SETTINGS_UI` → `</body>` 之前（`<style id="b100-ui">` + `<script id="b100-ui-js">`） |
| 挂载锚点 | `.home-foot > .foot-left > #aboutButton`，`insertAdjacentElement('afterend')` |
| 样式语言 | 沿用 `.lang-button`：26px 高、`border-radius:99px`、`box-shadow:inset 0 0 0 1px #221b2524`、`color:var(--muted)`、15px 齿轮 SVG；仅用 `#b100Settings`（ID 选择器）覆盖 `padding:0 8px` 做成对称胶囊 |
| 点击链路 | `#b100Settings.click` → `B100Host.openSettings()`（`addJavascriptInterface`）→ 原生 `toggleSettings()` |
| 圆钮兜底 | 挂载成功后页面调 `B100Host.setInPageSettings(true)` → 原生 `bubble.visibility = GONE`；**挂载失败就保留圆钮** |
| 可见性 | 按钮带 `lang-button` class，自动继承 `body.fresh .lang-button{visibility:visible}`，首屏不会闪没 |

> 桥只暴露两个方法：`openSettings()` / `setInPageSettings(active)`，不提供文件、网络或脚本能力。

真机验证（NX809J）：

```json
{"exists":true,"order":"about<btn,btn<lang","parent":"foot-left",
 "style":{"h":"26px","padding":"0px 8px","radius":"99px",
          "shadow":"rgba(34, 27, 37, 0.14) 0px 0px 0px 1px inset"},
 "bridge":true,"bridgeFns":["openSettings","setInPageSettings"]}
```

截图：`../analysis/ui-footer.png`（底栏）、`../analysis/ui-settings.png`（点开的设置页）。

## 注入韧性（页面更新不掉）

**原则**：所有改动都是"下载原文 → 运行时改写 → 喂给 WebView"，App 从不保存改写后的页面。所以只要锚点还能命中，官网发版后下一次加载会自动重新注入，不需要手动适配。

为防"锚点被改名/挪位"导致静默丢失，每个注入点都做了多级兜底，并在落盘前自检：

| 注入物 | 首选锚点 | 兜底 |
|---|---|---|
| 注入块（定向抽卡） | `let person=pending;` | 正则 `let\s+person\s*=\s*pending\s*;`（容忍空格） |
| 特效样式（含单层贴图） | `</head>` | `<body` 之前 → 文首前置 |
| 底栏设置入口 | `</body>` | 追加到文末 |
| 桥接 `window.__b100` | 首个 IIFE 内最后一个 `})();` | 全文最后一个 `})();` |
| 底栏齿轮（运行时 JS） | `#aboutButton` | `.foot-left .about-button` → `.foot-left` → `.home-foot`（改为 append） |

**运行期自愈**：底部齿轮挂了 `MutationObserver`，页面若重渲染底栏（切语言、回首页等）会自动补挂回去。

**落盘前自检**：`patch()` 会检查 `/*b100-bridge*/`、`/*b100-inject*/`、`id="b100-fx"`、`id="b100-ui"` 是否真的写进结果；任一缺失就把对应标志位纠正为失败，并在状态里显示原因。设置页「脚本改写」一行现在长这样：

```text
改写: 桥接✓ 注入✓ 底栏✓ 单层✓ (+1153036 字符) · 原始 5548626 字符 · 端口 18888
```

任一项变 ✗ 或后面跟原因（如「注入锚点缺失」「head 锚点缺失，样式已前置」），就说明官网那一处改了，需要看一眼。

模拟改版验证（`analysis/resilience-check.js`）：

| 场景 | 注入点 | 样式 | 脚本 | 桥接 |
|---|---|---|---|---|
| 原始页面 | ✓ 精确 | ✓ `</head>` | ✓ `</body>` | ✓ IIFE 尾 |
| 锚点空格变化 | ✓ 正则兜底 | ✓ | ✓ | ✓ |
| 没有 `</head>` | ✓ | ✓ `<body>` 前置 | ✓ | ✓ |
| 没有 `</body>` | ✓ | ✓ | ✓ 文末追加 | ✓ |
| IIFE 结构改写 | ✓ | ✓ | ✓ | ✓ |
| 锚点彻底删除 | ✗ 缺失（会报出来） | ✓ | ✓ | ✓ |

## 设置页配色（跟随游戏本体）

设置页（Compose）已改成和官网**同一套色板**，颜色直接取自页面 `:root` 的浅色主题：

| 用途 | 取值 | 来源 |
|---|---|---|
| 页面底 | `#EFEEE9` + 竖向渐变 `#F7F2E8 → #EDEAE1 → #E9E5DA` | `--bg:#efeee9` |
| 卡片纸色 | `#F5EEE1` | `--paper` |
| 主文字 | `#221B25`（墨） | `--ink` |
| 次要文字 | `#7D7282` | `--muted` |
| 强调（标题/聚焦） | `#A7772F`（金棕） | `--gold:#a7772f` |
| 状态文字 | `#96672C`（铜棕） | `--bronze` |
| **按钮 / 选中档位 / 开关** | 深紫渐变 `#3F3859 → #3B3354 → #211B33` + 金色内描边 `#D9B97A66` | 复刻官网「领取」按钮 `.claim` |
| 分隔线/描边 | `#221B2524`（14% 墨） | 与 `.lang-button` 的 `inset 0 0 0 1px` 同值 |

### 按钮 = 官网「领取」按钮（`.claim`）同款

页面里 `领取` 走的是 `.claim`，是一枚**深紫到近黑**的竖向渐变胶囊（不是亮紫）：

```css
.claim {
  height:34px; border-radius:17px; border:0;
  font-size:12px; font-weight:750; letter-spacing:.24em; text-indent:.24em;
  color:#f8f1e1;
  background:linear-gradient(180deg,#3b3354,#211b33);
  box-shadow:inset 0 0 0 1px #d9b97a66, inset 0 1px 0 #ffffff26, 0 6px 12px -8px #1d1830;
  transition:transform .2s;
}
.claim:active { transform:scale(.96) }
```

Compose 侧 `ClaimButton` 逐条对应：

| 官网 | Compose |
|---|---|
| `linear-gradient(180deg,#3b3354,#211b33)` | `Brush.verticalGradient(#3F3859, #3B3354, #211B33)`（首段稍亮，等价顶部高光） |
| `inset 0 0 0 1px #d9b97a66` | `border(1.dp, Color(0x66D9B97A), shape)` |
| `inset 0 1px 0 #ffffff26` | `Box` 顶部 6% 高的白色渐变细线 |
| `0 6px 12px -8px #1d1830` | `shadow(8.dp, shape, ambient/spot = #661D1830)` |
| `border-radius:17px`（= 高度一半） | `RoundedCornerShape(height / 2)`，高度 40dp（紧凑档 30dp） |
| `letter-spacing:.24em` + `text-indent:.24em` | `letterSpacing 2.6.sp` + 起始 `padding(start = 2.6.dp)` |
| `color:#f8f1e1` | `Color(0xFFF8F1E1)` |
| `:active { scale(.96) }` | `collectIsPressedAsState` + `animateFloatAsState(0.96f)` |

应用范围：导出并复制 / 写入并重载 / 应用并重载 / 生成代码 / 手动快照 / 选中的特效档位。

### 字体 = 官网内嵌字体

页面 `@font-face` 里那两个 base64（`family: Archive`，625KB / 627KB）**实际是 Noto Sans CJK SC 400/700** 的子集。鱼鱼用纯 Python 把 WOFF1 解成 TTF（`analysis/woff2ttf.py`），放进 `res/font/`：

| 文件 | 字重 | 大小 |
|---|---|---|
| `noto_archive_regular.ttf` | 400 | 748 KB |
| `noto_archive_bold.ttf` | 700 | 745 KB |

Compose 里 `ArchiveFont = FontFamily(Font(R.font.noto_archive_regular, Normal), Font(R.font.noto_archive_bold, Bold))`，用 `CompositionLocalProvider(LocalTextStyle provides ...)` 让整页继承。

> 注意：这是**中文子集**（实测 `has 'A': False, has '1': False`），所以拉丁字母/数字会逐字回退到系统字体——和浏览器里官网的表现完全一致。代码/JSON 区域仍用 `Monospace`。

配套改动：
- 卡片：`Paper` 底 + 1dp 墨线 + 16dp 圆角
- 按钮：主按钮金底米白字；次按钮 99dp 胶囊 + 1dp 墨线描边（呼应游戏里的 `.lang-button`）
- 选中档位：墨色胶囊 + 米白字（呼应底部深色 dock）
- 5 个档位改为**横向滚动**，不会再挤掉「原版」
- 输入框：`#FFFDF8` 纸白填充 + 金色聚焦边框
- 顶/底加 `statusBarsPadding()` / `navigationBarsPadding()`
- 启动加载遮罩也从 `#07070D` 改成 `#EFEEE9`，避免启动闪黑

截图：`../analysis/ui-theme-final.png`（上半）、`../analysis/ui-theme-3.png`（档位区）。

## 开发模式（原「注入」两块合并）

设置页里原来的「注入 · 目标人物」和「注入 · 代码」已经合并成一张卡：**开发模式**。

| 行为 | 说明 |
|---|---|
| 总开关在第一行 | 「启用开发模式」开关紧跟卡片标题；**关着时后面全部不渲染** |
| 人物库 | 显示 `人数 · 来源`，可一键「重新灌注人物库」 |
| 搜索 | 中文名 / 英文名 / 编号；结果行显示 **稀有度 · 总分**（来自游戏 `snapshot()` 的 `tier`/`score`）+ 寿命 |
| 年龄 | **「岁」+「月」两个输入框**，都按 `lifespan`（源码里是**月数**）钳制：岁 `0–lifespan/12`，月 `0–maxMonthPart`（最大年份时）或 `0–11`，**不可能出现 13 月** |
| 生成代码 | 按钮已去掉，合并进「应用并重载」：选中人物就按当前岁/月现生成，否则用上次保存的代码 |
| 停用 | 按钮已去掉，关掉总开关即可 |
| 特效档位 | 只保留 **单层 / 原版** 两档 |
| 包数 | 固定 1 包（不再给输入框） |

年龄钳制实测（`analysis/verify_age_clamp.py`）：

| 场景 | 寿命(月) | 输入 岁/月 | 结果 | 上限 |
|---|---:|---|---|---|
| 孔子 72 岁 | 864 | 99 / 99 | **71 岁 11 个月** | 71 岁 11 月 |
| 巴菲特 83 岁 | 996 | 999 / 13 | **82 岁 11 个月** | 82 岁 11 月 |
| 寿命 13 个月 | 13 | 1 / 13 | 1 岁 0 个月 | 1 岁 0 月 |
| 寿命 1 个月 | 1 | 1 / 13 | 0 岁 0 个月 | 0 岁 0 月 |

全部场景月份都落在 0–11。

## 按钮 = 官网底部导航栏同款

按钮不再是「领取」样式，改成官网底部导航栏（`.home-entries` / `.entry.selected`）的深紫药丸，只是**压扁**了：

```css
.home-entries { border-radius:20px; background:linear-gradient(180deg,#352c4e,#1c1630);
                box-shadow:inset 0 1px 0 #ffffff2e, inset 0 0 0 1px #d9b46a52,
                           0 16px 26px -18px #1c1630 }
.entry.selected { color:#fff2c9; background:linear-gradient(180deg,#201a30,#514065) }
```

Compose 侧 `ClaimButton`（实心）与 `OutlinedButton2`（描边）**尺寸完全一致**：高 36dp、圆角 = 高度一半、左右 20dp、字号 14sp、字距 2.8sp；只有填充/描边不同。

## 特效档位（`fxMode`）

设置页「UR 特效档位」共 5 档，改的是注入到 `</head>` 里的 CSS，**不改游戏 JS**：

| 档位 | 值 | 做法 | 动画/叠层 |
|---|---|---|---|
| **单层** | `sheet` | 每档一张预烘焙贴图（`assets/b100-fx.css`，base64 内嵌），只有 1 个 `transform` 旋转 | **N=0 / 其余各 1 个；叠层 0** || 护眼 | `calm` | 所有动画最多播一次，特效层压暗 | 极少 |
| 柔和 | `soft` | 保留原版动效，放慢 3–4 倍 + 压亮度 | 中等 |
| 轻量 | `lite` | 砍 `hue-rotate`、缩小光线层、去全屏闪光 | 较多 |
| 原版 | `full` | 不注入任何 CSS | 12–14 个（会爆闪） |

**为什么"单层"对高刷屏友好**：`transform` 动画由合成器按屏幕刷新率插值，成本恒定；而原版多层每帧都要重绘大面积 `filter`，144Hz 下帧预算只有 6.9ms，几乎必然 miss vsync。实测（NX809J / 60Hz 环境）：原版 59.2fps 且有 1 次 66.6ms 卡顿，单层 60.1fps 零掉帧。

> ⚠️ 该设备屏幕支持 144Hz，但 App 未向系统申请高刷，实测 WebView 恒为 60Hz（连空转都只有 60.1fps）。若以后要让演出跑到 144fps，需在 `MainActivity` 加 `window.setFrameRate(144f)`（API 30+）；**若只想"高刷设备上不出事"，则不用加**——单层方案在 60/90/120/144 下成本相同。

烘焙与验证产物见 `../analysis/`：`b100-fx.css`（生成器 `build_fx_css.js`）、`baked/*-geo-q75.webp`、`ab-ur.html`、`ab-ur.png`。

> ⚠️ **几何必须按真机尺寸烘焙**：卡面实测 `325.538×618.519` CSS px，`.rays` = 190% 卡宽正圆、`.pool` = 150%、`.aura`(UR) = `inset:-4% -18%`。这些层全部按"卡宽百分比"算，没有 vw/vmax。烘焙画布取 **618.519×618.519 CSS**（= 卡面高度，上下零溢出；`#frame`/`main` 有 overflow 裁剪，画布更高会被切边），2× → 1237×1237，贴图加圆形羽化，CSS 盒宽 `190%`。用错尺寸会把圆压成椭圆或出现切边。

## 构建

```bash
# 本机工具链：C:\android-tools\jdk17 + C:\android-tools\sdk（platform 35 / build-tools 35.0.0）
export JAVA_HOME=/c/android-tools/jdk17
export ANDROID_HOME=/c/android-tools/sdk
cd 100b-app && gradle :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 验收记录（真机：红魔 11S PRO+ / NX809J）

| 项目 | 结果 |
| --- | --- |
| 在线首页加载 | ✅ 标题「1000亿分之一」，origin `http://127.0.0.1:18888` |
| 竖屏锁定 | ✅ 设备横置时仍为竖屏（窗口 `1216x2688 / port`），游戏整屏铺满 |
| 脚本改写 | ✅ `桥接已挂 / 注入已写入 (+1925 字符) · 原始 5527617 字符` |
| 桥接 `window.__b100` | ✅ 16 项 API，`save` 可读 |
| 浮动圆钮 | ✅ 默认右上角、可拖动、位置持久化、点击进设置并变粉色返回箭头 |
| 存档导出 | ✅ 读 `human-archive-pixel-2` 并复制/落文件 |
| 存档导入 | ✅ 写回 localStorage 并重载 |
| 人物库灌注 | ✅ 2001 位，每次进设置页重新加载 |
| 注入 | ✅ 闸门 1→0，抽到 `伊姆霍特普`(NO.17252811549) SSR，抽到时 30 岁 —— 与生成参数完全一致 |
