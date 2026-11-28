# 璀璨圣诞树 · Merry Christmas

纯静态 3D 粒子圣诞树页面：Three.js 渲染 + MediaPipe 手势识别 + 节日音乐，无需任何构建步骤，直接打开 `index.html` 即可运行。

## 在线访问

https://Coraluck888.github.io/christmas-tree-v17.6/

## 本地预览

```
python -m http.server 8080
```

然后打开 http://localhost:8080

## 功能

- 粒子圣诞树：拖拽旋转、滚轮缩放、按住鼠标让星光绽放
- 手势互动：开启摄像头后可用手势控制树体
- 回忆相册：本地照片轮播
- 节日音乐与倒计时

## 说明

- 所有资源（Three.js、MediaPipe 模型、音频）均已本地化，不依赖外部 CDN
- 摄像头功能需要 HTTPS 或 localhost 环境
