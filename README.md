# 1000亿分之一 · 安卓 WebView 版（封存纪念）

> 原网站 **https://100bcards.com/** 已于 **2026-12-03 21:20** 由作者公告「应相关部门要求，网站无限期关闭」。
> 本仓库是站点关闭前（2026-12-03 14:26）完整抓取的页面，以及在其上做的安卓壳工程的封存。
>
> ⚠️ **我没有版权。** 游戏内容、美术、数据全部归原作者。本仓库仅作技术存档与个人纪念，不用于商业用途。
> 如原作者要求，会立即删除。

---

## 这是什么

把一个**纯前端单文件网页游戏**装进 Android WebView，并在上面做了一些改造：

| 能力 | 说明 |
|---|---|
| **纯离线运行** | 页面来自 `apk` 内置的 `assets/site.html`，App 完全不联网 |
| 页面内嵌设置入口 | 底部栏 `ⓘ` 与「简体中文」之间插入一个齿轮按钮，点击回到原生设置页 |
| 存档管理 | 导出 / 导入 / 自动快照（保留最近 20 份），防官网新版迁移覆盖主档 |
| 特效档位 | 「单层」= 抽卡光效烘焙成一张贴图（13 个动画压成 1 个 `transform`）；「原版」= 官网多层动效 |
| 开发模式 | 人物搜索（显示稀有度 + 总分）、按「岁 + 月」定向生成抽卡代码 |

**内容版本永久停留在 2026-12-03**，不可能再更新。

---

## 目录

```text
.
├─ FROZEN.md                  封存说明（最终版本、修掉的 bug、用法、未验证项）
├─ SHA256SUMS.txt             全部文件校验
├─ source-100b-app.zip        完整安卓工程源码（Kotlin + Compose）
├─ apk/
│  └─ 1000亿分之一-offline-v1.9.apk   可直接安装（21.5 MB）
├─ page/
│  └─ site.html               原站首页完整快照（7,356,239 B）
├─ data/
│  ├─ pack-poc.json           数据包原型：2001 人物 + 卡池配置 + 双指纹
│  ├─ people-runtime.json     运行时人物库 1982 人
│  └─ saves/                  20 份存档快照（⚠️ 其中 2 份为空号，见下）
├─ fx-textures/               五档抽卡光效烘焙贴图（羽化版 + 方形版）
├─ docs/                      技术文档
│  ├─ 项目README.md            踩坑全记录
│  ├─ 02-数据与渲染分离分析.md  数据/渲染分离可行性 + 光效烘焙 + 版本比对
│  ├─ 01-WebView渲染问题-请教.md
│  ├─ 使用说明.md
│  └─ 站内数据清单-2026-12-03.md
└─ analysis/                  文档引用的截图
```

> 归档里还有一份与 `page/site.html` **逐字节相同**的副本（sha256 `8a432ece…618d1`），为避免仓库翻倍未入库。

---

## 下载（推荐）

不想 clone 整个仓库的话，直接下 Release 附件：

**<https://github.com/VeronicaDavichi/100bcards-android-archived/releases/tag/v1.9-offline>**

| 附件 | 大小 | 说明 |
|---|---:|---|
| `100bcards-offline-v1.9.apk` | 21,492,780 B | 安卓离线版，装进手机即可 |
| `site.html` | 7,356,239 B | 原站首页快照，浏览器里跑 |

校验：

```
sha256  100bcards-offline-v1.9.apk
        da0f1c1bb271112f22724b2ac784392ab9028c0a11a317674f3a720a983336a3
sha256  site.html
        8a432ece636ed0525762ca1ce278c4b182561c1e4b5cd0c509a5e9d619a618d1
```

---

## 直接玩

### 方式一：装 APK

```
apk/1000亿分之一-offline-v1.9.apk
```

- `debug` 签名；若手机已装同包名不同签名的版本，需先卸载
- 国产 ROM / 鸿蒙若拦「外部来源安装」，去 设置 → 安全 → 更多安全设置 放行
- minSdk 24（Android 7.0+），targetSdk 35

### 方式二：浏览器里跑

`page/site.html` 是自包含单文件（字体内嵌、零外部业务请求），起本地服务即可：

```bash
cd page
python -m http.server 18888 --bind 127.0.0.1
# 打开 http://127.0.0.1:18888/site.html
```

⚠️ **必须用 http 本地服务**，别用 `file://` —— 游戏依赖 `localStorage`，`file://` 的 origin 不透明，存档读不到。
⚠️ **端口要固定** —— `localStorage` 按 origin（含端口）隔离，换端口等于换存档。

---

## 存档说明

`data/saves/` 共 20 份，**其中两份是空号，不要用**：

| 文件 | 字符数 | |
|---|---:|---|
| `1203-105559_page-ready.json` | 597 | ❌ 空号 |
| `1203-110534_page-ready.json` | 604 | ❌ 空号 |
| 其余 18 份 | 31,8xx–32,3xx | ✅ 正常 |

这是开发期间一次事故留下的残骸：用 `force-stop` 反复重启 App 测特效，某次页面加载到游戏新版触发存储迁移，`storeSave()` 直接覆盖、无版本保护，把 lv480 / 1554 张卡的主档写成了空号。后来靠快照恢复，并加了自动快照机制。

存档键：`localStorage['human-archive-pixel-2']`

---

## 三个值得记下的技术坑

### 1. WebView 不能放进 Compose 的 `AndroidView`
实测（红魔 NX809J / Android 16）：放进去只画 Chromium 的 checkerboard，但页面 JS 正常跑（`readyState=complete`、rAF 60fps）。改成原生 `FrameLayout.addView()` 挂载就好了。同理，`INVISIBLE → VISIBLE` 切换过 WebView 一次，切回来也不再栅格化。

### 2. 改写 HTML 不能用 `shouldInterceptRequest`
返回自定义响应后 WebView 会停在 `about:blank`，文档变成不透明源，`localStorage` 直接 `SecurityError`。
也**不能**用 `loadDataWithBaseURL` 塞 5.5MB —— data: URL 要在主线程做 base64 + 整篇解析，直接卡死。
正确做法：抓原文 → 文本改写 → 塞给本机 `ServerSocket`（`127.0.0.1:18888`）→ `loadUrl`。端口必须固定。

### 3. `hue-rotate` 作用在整张卡面上才是"爆闪"的元凶
不是 JS 掉帧（rAF 114fps），也不是栅格慢（三种优化无差异）。真凶是一行 CSS：

```css
.card-stage.UR .pool{ animation: hue 6s linear infinite }
@keyframes hue{ to{ filter: hue-rotate(360deg) } }
```

连抓 10 帧比对，0.3 秒内整张卡面从绿粉转成紫蓝。帧间差异量化：**原版 2.64 → 轻量 0.25（↓10×）→ 护眼 0.08（↓33×）**。

---

## 关于「数据与渲染分离」

`docs/02-数据与渲染分离分析.md` 里有一份完整分析，核心结论：

- 页面 **零业务网络请求**，人物库 / 卡池 / 文案全在一个 5.5MB 的文档里，字体 base64 内联
- 数据是声明式字面量，渲染只通过访问器（`identityOf` / `snapshot` / `historicalById`）读取 → **可以分离**
- 页内 id 是 `__u()` 变换后的值（`r[0]=__u(r[0])`），外置数据包必须声明 id 空间
- **人物改动可以藏在代码里**（实例：某版给康德 `Q9312` 硬编码了出生地），只盯数据块会漏
- 站点无 `ETag` / `Last-Modified`，`Range` 被 Cloudflare 忽略 → 判"变没变"只能全量下载 + 哈希**解码后**文本

---

## 致谢

原游戏作者（B 站「神户小德」/ 小红书「双双最乖」）。这个作品本身非常有意思，本仓库只是给它做了一副外壳并留个纪念。

---

_封存于 2026-12-04_
