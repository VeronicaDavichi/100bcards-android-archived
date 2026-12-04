# 100b-app · WebView 渲染问题复现包

> 给前端同学看的版本。**先看 [docs/01-WebView渲染问题-请教.md](docs/01-WebView渲染问题-请教.md)**，
> 里面有两个现象的现象描述、实测数据、已经排除的可能，以及三个具体想请教的问题。

## 这是什么

用 Android WebView 包了一个纯前端网页游戏（<https://100bcards.com/>）。技术上没什么特别的，
就是在 WebView 外套了个原生壳：可拖动浮动圆钮 + 一个设置页（Compose）。

## 目录

```
100b-app-review/
├─ docs/
│  ├─ 01-WebView渲染问题-请教.md      ← 主要想问的问题（含实测数据）
│  └─ img/
│     ├─ hue-shift-full.jpg           原版：同一张卡 0.3 秒内整卡色相漂移
│     ├─ hue-shift-lite.jpg           处理后：同样间隔几乎无变化
│     ├─ hue-shift-calm.jpg           全静止
│     ├─ ui-game.jpg                  游戏界面
│     └─ ui-settings.jpg              设置页（Compose 画的，显示正常）
├─ app/src/main/                      Kotlin 源码（约 2000 行）
├─ app/build.gradle.kts / *.gradle.kts
├─ 100b-app-debug.apk                 可直接安装的调试包（Android 8.0+）
├─ README.md                          项目技术说明（含所有踩坑记录）
└─ 使用说明.md                         面向使用者的说明
```

## 想重点看的文件

| 文件 | 关注点 |
|---|---|
| `MainActivity.kt` | 为什么 WebView 用**原生 `FrameLayout.addView`** 挂载，而不是 Compose `AndroidView` |
| `PagePatcher.kt` | 特效档位的 CSS（`CALM_STYLE` / `SOFT_STYLE` / `LITE_STYLE`），以及为什么砍 `hue-rotate` |
| `GameWeb.kt` | 首页抓取 → 改写 → 本地 `ServerSocket` 喂回 WebView 的整条链路 |

## 换成原生壳的两处规避（对应现象 A）

1. WebView 不能放进 Compose 的 `AndroidView`（在这台机器上只画 checkerboard）→ 改为原生挂载
2. 不能用 `INVISIBLE → VISIBLE` 隐藏再显示 WebView（切回来不再栅格化）→ 设置页用不透明界面盖住

## 自己验证

```bash
# 需要 JDK 17 + Android SDK 35
gradle :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

打开后首次会显示加载进度条（要抓 5.5MB 首页），之后走本地缓存秒开。
右上角蓝色圆钮 = 设置；设置页里的「UR 特效档位」可以现场切换
护眼 / 柔和 / 轻量 / 原版，**用肉眼直接对比闪不闪**。

> 注：本项目里还有一个"定向抽卡"的实验性功能，与本次要讨论的渲染问题无关，请忽略。
> 另外打包时已移除 `assets/people.tsv`（第三方数据、无 LICENSE），不影响渲染问题复现 ——
> 代码里会退回"从运行中的页面抓人物库"，抓不到时人物搜索为空，属预期。
