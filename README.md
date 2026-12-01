# 个人简历网站

单页中文简历，包含个人介绍、项目展示、工作与教育经历、技术栈和联系信息。直接打开 `index.html` 即可浏览。页面没有安装或构建步骤，也支持以静态文件方式托管。

## 替换简历内容

- 在 `index.html` 中修改网页标题、描述、姓名、求职方向、项目、经历和联系邮箱。当前资料为示例。
- 将封面换成自己的图片时，同时更新 `<img>` 的路径、宽高和替代文字。
- 在 `styles.css` 开头修改颜色变量。打印样式位于该文件末尾。
- 页面右上角的“打印简历”可打开浏览器打印窗口，选择“另存为 PDF”即可导出。

## 封面素材

`assets/folded-paper.webp` 由内置 ImageGen 生成。原始提示词如下。

> Create one high-end photograph for the hero of a Chinese front-end developer's resume website. Landscape 4:3 composition. One large single sculptural loop of thick ivory architectural folded paper, with precise accordion pleats and an asymmetrical rising wave shape, sweeps up from the lower left across the center toward the upper right. Set on a matte dark pine-green studio stage with a perfectly seamless matching pine-green backdrop, in a rich monochrome forest environment. Low-angle architectural close-up, meticulously physical paper fiber, directional light from upper left giving strong beautiful gradients and shadows, one soft patch of green light on the background. Gallery-grade editorial design photography, understated Japanese minimalist art direction. Let the ivory object occupy roughly 70% of width with ample green breathing room around it. Entire sculpture comfortably within frame, object clearly legible at small scale. No text, no typography, no letters, no human, no plants, no framing, no watermark.
