---
name: html-to-image
version: 1.0.0
description: Convert local HTML files or web URLs into high-quality images (PNG/JPEG) using Playwright. Use this skill whenever the user asks to "export HTML as image", "save this page as PNG", "take a screenshot of the HTML", or "convert webpage to picture".
---

# html-to-image

## 作用
将本地 HTML 文件或在线网页 URL 渲染并导出为高质量的图片（如 PNG、JPEG）。

## 适用场景
- 用户生成了 HTML 页面并希望导出为长图或海报（如生成了设计海报、数据图表、长文档等）。
- 用户提供了一个网页链接或本地 HTML，要求对其进行全屏截图或指定视口截图。
- 用户明确提到“把 html 导出为图片”、“网页转 png”、“截图保存”等需求。

## 工作流

1. **确认输入与输出**
   - 确定要截图的 HTML 文件的**绝对路径**或目标 URL。如果遇到本地相对资源加载问题，可优先通过 `python3 -m http.server` 提供本地服务后，对 `http://localhost...` 进行截图。
   - 确定输出图片的**绝对路径**（如果用户未指定，默认输出在输入文件同级目录下，后缀改为 `.png`）。

2. **执行截图命令**
   使用 `npx` 快捷调用 Playwright CLI 工具进行截图。这是一种稳定且跨平台的无头浏览器截图方案。

   **标准全屏截图命令（默认推荐）：**
   ```bash
   npx --yes playwright screenshot --full-page "<input_path_or_url>" "<output_image_path>"
   ```

   **指定视口大小截图：**
   如果用户不需要完整长图，而是指定了宽和高，可添加 `--viewport-size` 参数：
   ```bash
   npx --yes playwright screenshot --viewport-size <width>,<height> "<input_path_or_url>" "<output_image_path>"
   ```

3. **验证与交付**
   - 检查终端命令是否执行成功（`exit code 0`），并确认输出图片文件是否已生成。
   - 验证无误后，向用户提供导出图片的本地路径，并务必使用 Markdown 链接格式 `[图片名称](file:///absolute/path/to/image.png)`，以便用户在 IDE 中直接点击查看。

## 异常处理
- **依赖问题**：首次运行 `npx playwright` 可能会下载浏览器内核（如 Chromium），这属于正常现象。如果提示需要显式安装浏览器（如 `npx playwright install`），请优先执行该命令。
- **排版错乱 / 资源未加载**：如果直接截图本地 HTML（`file://`）出现字体丢失、图片未加载或跨域报错，请先使用 `python3 -m http.server` 在 HTML 所在目录启动一个本地 Web 服务，然后将 `<input_path_or_url>` 替换为对应的 `http://localhost:端口/文件名.html` 进行截图。
