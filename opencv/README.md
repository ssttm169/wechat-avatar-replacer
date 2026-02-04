# OpenCV.js 放置说明

本项目的“自动检测聊天头像框”使用 **OpenCV.js**（前端纯本地运行，不依赖后端）。

## 需要的文件

请把 OpenCV.js 文件放到这里：
- `public/opencv/opencv.js`

这样浏览器就能通过以下路径访问到：
- `/opencv/opencv.js`

## 获取方式

你可以从 OpenCV 官方站点下载构建好的 `opencv.js`（建议 4.x），或自己编译。

> 注意：文件较大，首次加载会稍慢；之后浏览器会缓存。

## 上线体积优化建议（强烈推荐）

### 1) 优先使用 wasm 版而不是 asm.js 版

OpenCV.js 常见有 wasm/asm.js 两种构建。**wasm 版通常体积更小、执行更快**。
如果你的发行包里同时包含 `.wasm`，请一起放到 `public/opencv/`，并确保它能被同路径访问到。

### 2) 开启 Brotli / Gzip

无论 `opencv.js` 多大，只要开启压缩，传输体积会显著下降：
- 推荐：**Brotli（br）**
- 其次：gzip

（这取决于你的静态资源托管平台 / Nginx / CDN 配置。）

### 3) 需要更极致：裁剪 OpenCV 编译模块

本项目检测主要用到 `core` + `imgproc`（以及少量 JS glue）。你可以自定义编译只带这些模块，进一步减小体积。

