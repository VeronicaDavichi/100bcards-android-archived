# Android WebView 里两个前端现象，想请教一下

> 这是个练手项目：用 Android WebView 包了一个网页游戏（https://100bcards.com/，纯前端、无后端）。
> 期间撞到两个"看起来像前端 bug、但只在 WebView 复现"的现象，自己查到了一些数据但没定论，
> 想请有经验的同学看看有没有见过。

环境：红魔 11S PRO+（NX809J）/ Android 16 / WebView 版本跟 Edge 158 同源 Chromium（`EdgA/158`），
屏幕 1216×2688 @ dpr 3.25，144Hz。

---

## 现象 A：WebView 放进 Compose 的 `AndroidView` 里，页面只画 checkerboard

### 复现

```kotlin
setContent {
    Box(Modifier.fillMaxSize()) {
        AndroidView(factory = { ctx ->
            WebView(ctx).apply {
                settings.javaScriptEnabled = true
                settings.domStorageEnabled = true
                loadUrl("https://100bcards.com/")
            }
        }, modifier = Modifier.fillMaxSize())
    }
}
```

### 表现

- 屏幕上是 Chromium 的**棋盘格（checkerboard）**，即"瓦片还没栅格化"的占位图
- 但页面**明明是活的**：`document.readyState === 'complete'`、`document.body.innerHTML.length === 3749227`、
  `requestAnimationFrame` 实测 **37 帧 / 0.6s ≈ 60fps**、`document.getAnimations().length === 57`
- 点圆钮等原生控件有响应，说明主线程没卡

### 对照实验

| 实验 | 结果 |
|---|---|
| A. 纯原生 `Activity` + `setContentView(webView)`，同一个 URL | ✅ **正常出图** |
| B. 同一个 WebView 放进 Compose `AndroidView` | ❌ 只有棋盘格 |
| C. Compose 容器里的其他内容（设置页 UI） | ✅ 正常显示 |

也就是说：**Compose 自己画得出来，WebView 单独用也画得出来，两者一叠加就不出图。**

### 还试过（都无效）

- `WebView.setLayerType(View.LAYER_TYPE_SOFTWARE, null)` → 还是棋盘格
- 改分辨率 `wm size` 强制整窗 relayout → 还是棋盘格
- 用 `INVISIBLE → VISIBLE` 切换过 WebView 一次，切回来就再也不出图

### 想请教

1. 有没有人遇到过 **Compose + `AndroidView` + WebView** 在特定 ROM 上不栅格化？
2. 这更像 **Compose 的 `AndroidView` 子 View 合成层挂错**，还是 **WebView 的 GPU 栅格被 ROM 降级**
   （有些国产 ROM 会给 WebView 传 `--disable-gpu-rasterization` 之类的开关）？
3. 如果是后者，用 `/data/local/tmp/webview-command-line` 传 `--enable-gpu-rasterization --ignore-gpu-blocklist`
   有可能救回来吗？（我们还没试，因为要先有 debuggable 包）

> 目前的规避方法：把 WebView 用原生 `FrameLayout.addView()` 挂载，Compose 只负责设置页 —— 这样就正常了。

---

## 现象 B：一张 UR 卡"爆闪"，肉眼看像屏幕在频闪

### 表现

抽到 UR 卡时，画面**大面积彩色闪烁**，眼睛很不舒服；同样的页面在手机 Edge 里看起来"快但顺滑"。

### 我们测到的数据（真机，CDP 远程调试）

| 指标 | 数值 |
|---|---|
| `requestAnimationFrame` 帧率（卡片展示态） | **60.3 fps**，最大帧间隔 22ms，>33ms 的帧 **0/181** |
| `requestAnimationFrame` 帧率（翻牌瞬间） | **114.6 fps**，459 帧里只有 3 帧 >33ms |
| 合成器真实出帧（`Page.startScreencast` 计数） | **54~56 fps** |
| Tracing 里 `DirectRenderer::DrawFrame` | 134 帧 / 3s ≈ **44.7 fps** |
| Tracing 里 `RasterTask` | **1926 次 / 3s ≈ 642 次/秒** |
| 图层数 / 其中最大图层 | 59 层，最大 **5914×5914** |
| `#flash` / `#beat` / `#rays` 的 class 变化（5s MutationObserver） | **0 / 0 / 0**（没有反复重触发） |
| `prefers-reduced-motion` | `false` |

**结论：不是 JS 掉帧，也不是特效被反复触发。**

### 真正的元凶（找到的）

把屏幕上连续 10 帧抓下来逐帧比对，发现**同一张卡、间隔 0.3 秒，整张卡面从绿粉渐变变成紫蓝渐变**：

```css
.card-stage.UR .pool{ animation: hue 6s linear infinite }
@keyframes hue{ to{ filter: hue-rotate(360deg) } }
```

也就是游戏给**整个卡面图层**套了一个 `hue-rotate` 色相循环 —— 大面积高饱和颜色持续滚动，
人眼对"大面积色相变化"极敏感，观感就是"爆闪"。

一帧帧算下来（RGB 平均绝对差 / 255）：

| 处理 | 相邻帧亮度差均值 |
|---|---|
| 原版（`hue` 循环开着） | **7.06** |
| 砍掉 `hue-rotate` + 收窄光线层（"轻量"档） | **0.67** |
| 全静止（"护眼"档） | **0.30** |

对照图见 `docs/img/hue-shift-full.jpg` / `hue-shift-lite.jpg`。

### 想请教

1. `filter: hue-rotate()` 作用在**大面积、且是合成层**的元素上，除了"降本"，有没有更优雅的做法？
   （比如 `background-blend-mode`、`mix-blend-mode`、或者用 4 个静态渐变 + `opacity` 交叉淡入替代色相旋转？）
2. `filter` 会不会让元素**无法被提升为独立合成层**、从而强制整页重绘？加了 `will-change: filter`
   反而更慢（我们测到 24.7 fps < 基线 30.3，但那次 tracing 自身开销也大，数据不完全可信）。
3. 同源 Chromium，**Edge App 和 WebView 在合成/栅格路径上到底差在哪**？
   有没有可能 WebView 命中了不同的 GPU 黑名单？

---

## 代码结构（供参考）

```
app/src/main/java/com/b100b/app/
├─ MainActivity.kt        FrameLayout = WebView + 加载遮罩 + ComposeView(设置页) + 浮动圆钮
├─ GameWeb.kt             抓首页 → 改写 → 本地 HTTP 服务喂给 WebView；存档读写；自动快照
├─ PagePatcher.kt         对 HTML 做文本手术：注入点 + window.__b100 桥 + 特效档位 CSS
├─ LocalGameServer.kt     127.0.0.1:18888 的极简 ServerSocket（固定端口保 localStorage origin）
├─ People.kt              人物库（运行时从游戏页抓 historicalById）
├─ AppUi.kt               设置页（Compose）
└─ AppPrefs.kt            配置
```

顺手踩到的另外两个坑，也许对别人有用：

1. **用 `shouldInterceptRequest` 改写主文档会翻车**：返回自定义响应后 WebView 停在 `about:blank`，
   文档变成不透明源，`localStorage` 直接 `SecurityError`。改成"本地回环 HTTP 服务"才正常。
2. **`loadDataWithBaseURL` 塞 5.5MB HTML 会卡死主线程**（黑屏 + 控件无响应），因为 data: URL
   要走 base64 + 整篇解析。用 `ServerSocket` 流式喂就没问题。
3. 端口必须**固定**：localStorage 按 origin（含端口）隔离，端口一变"存档就丢了"。

---

## 最想知道的三个问题

1. Compose + `AndroidView` + WebView 不出图，是 Compose 的锅还是 ROM 的锅？有没有干净的解法？
   （我们现在只能"降级"到原生 View 挂载）
2. `hue-rotate` 全卡面循环，是设计上的合理做法吗？前端一般怎么做出"彩虹流动"又不刺眼的效果？
3. 有没有工具能直接看出**"这一帧到底有没有真的画出来"**？（我用的 screencast 计数 + Tracing，
   前者受编码帧率限制、后者有采样开销，都不够干净）
