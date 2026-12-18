# 冬日雪窗 · Winter Window

> 有些冬天，只隔着一扇起霜的窗。

一件以玻璃上的冰霜为画布的浏览器互动小作品。擦开一角，窗后的世界慢慢露出来；等雪重新覆上玻璃，又像回到了刚下雪的时候。

**[打开雪窗 ↗](https://fanronghuan.github.io/Winter_window/)** · [查看源码包](Winter-Window-release.zip)

## 窗前的小实验

我想把浏览器窗口也变成作品的一部分：擦拭和吹气能让霜退开，摇一摇整扇窗，雪又会铺回来。摇窗复位的灵感来自 Melike Turgut 的 [Powdered Sugar](https://meliketurgut.com/)。

<details>
<summary>体验方式与设备权限</summary>

- 可以等开场自然转入窗前，也可以选择「进入雪窗」。主动进入时，浏览器会在需要时询问麦克风权限；允许后就能直接吹雪。自动转场不会弹授权框。不用麦克风也能用鼠标或触屏体验；想用手势时再开启摄像头。
- 桌面端先退出最大化，抓住浏览器顶部空白处，快速左右摇两三下。全屏或手机上可以用「重铺冰霜」，桌面也可按 **R**。
- 摄像头画面与麦克风声音在设备上处理。可以随时关麦；离开页面会释放设备。

</details>

## 本地运行

下载并解压 `Winter-Window-release.zip`，用 Node.js 24 在解压后的目录运行：

```bash
npm ci
npm run dev
```

## 技术与部署

用 React、TypeScript 和 Vite 搭建界面，Canvas 绘制雪与霜，Web Audio 处理吹气和音效，MediaPipe Hand Landmarker 在浏览器里识别手势。GitHub Actions 构建到 GitHub Pages；不需要后端或 API 密钥。MediaPipe 的许可和声明随源码包附在 `public/mediapipe/`。
