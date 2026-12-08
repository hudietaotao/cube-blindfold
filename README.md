# 3D 魔方 · 盲拧 Setup 演示

一个单文件的 3D 魔方网页：贴纸按「夏天盲拧坐标展开图」标注字母，演示盲拧 Setup 公式，
转动时会高亮所在层并用屏幕平面圆弧标出转向。

- **纯静态**：一个 `index.html`（约 54 KB），无构建步骤、无后端
- **响应式**：桌面与手机通用（触屏单指转层、双指缩放）
- **依赖**：three.js 由页面内 importmap 从 unpkg 加载

## 目录

```
deploy/index.html   ← 站点本体，Cloudflare 的 Build output directory 指向这里
DEPLOY.md           ← 部署步骤（拖拽 / CLI / Git / Workers）
wrangler.jsonc      ← 仅当用 Workers 静态资源方式部署时使用
```

## 本地预览

直接双击 `deploy/index.html` 即可；或起个静态服务器：

```bash
python -m http.server 8000 --directory deploy
# 打开 http://localhost:8000
```

## 部署

见 [DEPLOY.md](DEPLOY.md)。
