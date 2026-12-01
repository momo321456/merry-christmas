# Merry Christmas 🎄

一棵会旋转、会下雪、藏着照片墙的交互式圣诞树。单文件实现，无外部依赖，打开即用。

**在线体验：<https://momo321456.github.io/merry-christmas/>**

![圣诞树](preview-tree.png)

![照片墙](preview-gallery.png)

## 交互

- **点击圣诞树**：金色光晕扩散，镜头推进，展开照片墙
- **点击照片**：放大查看，`Esc` 或右上角关闭
- **换成我的照片**：导入本地图片，替换内置示例图（仅当前页面会话有效）
- **移动鼠标 / 触屏**：视角轻微跟随，雪花、彩灯和挂饰持续动效
- 桌面与手机自适应；没有照片时点击树外区域仍会散落星光

## 实现

- 纯 HTML + CSS + Canvas 2D
- 所有插画与装饰素材均由内联 SVG / Canvas 绘制，无 CDN、无外部请求
- 支持 `prefers-reduced-motion` 减少动效偏好

## 本地运行

直接双击 `index.html` 即可，或启动任意静态服务器：

```bash
python -m http.server 8000
```

## 部署

当前通过 GitHub Pages 发布。若要绑定自己的域名，可在仓库 Settings → Pages 中添加 Custom domain，并按托管区域完成相应备案与 HTTPS 配置。
