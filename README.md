# 冬日雪窗 · Winter Window

在一扇起霜的窗前，把冬天捧在手心。擦开窗霜，让雪从指尖落下，或吹一口气，看雪在窗前散开。

[打开体验 ↗](https://fanronghuan.github.io/Winter_window/)

## 体验方式

- **手势优先：**开窗动画结束或点击「进入雪窗」后，浏览器会请求摄像头权限。允许后直接进入手势模式，无需再切换；切回触控会关闭摄像头。
- **不授权也能玩：**拒绝授权、没有摄像头或点击「不用摄像头」后，仍可用鼠标和触屏擦雪、落雪、吹雪和扔雪球。选中「吹雪」后按住雪面，桌面也可按住 B 或空格。
- **接雪与吹雪：**双手在摄像头前靠拢，等雪花聚在手间。开启麦克风并轻吹一口，让它化成细小的雪雾。不开摄像头也能吹动画面里的雪；不吹气，掌中的雪只会在松手时落回去。可在右上角单独开启麦克风。仅在曾主动开启且浏览器已授权时恢复，不会为本功能自动弹出麦克风权限。离开或隐藏页面时释放两种设备。
- 摄像头和麦克风数据仅在浏览器处理，不发送到服务器。无需登录或提供 Gemini API Key。

- **重铺冰霜：**一阵细雪从窗顶洒下，在玻璃上重新铺成一层可擦开的霜。桌面端先还原窗口（退出最大化），按住浏览器顶部的空白处，让整个窗口左右来回晃两下。只移动网页里的鼠标不会触发。如果浏览器没有连续报告窗口位置，或正在全屏、使用手机，可点「重铺冰霜」；桌面也可按 R。

## 在本地运行

使用 Node.js 24：

```bash
npm ci
npm run dev
```

`npm run lint` 检查类型，`npm run build` 生成静态站点。GitHub Pages 发布时自动构建并设置仓库子路径。

## 技术与第三方组件

React、TypeScript、Vite、HTML Canvas、Web Audio 与
[MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker)。
MediaPipe Tasks Vision 的声明见 [LICENSE](public/mediapipe/LICENSE) 和
[NOTICE](public/mediapipe/NOTICE)；模型与运行文件由本站提供。
