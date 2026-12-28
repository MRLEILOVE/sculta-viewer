# Sculta Viewer

[打开 3D 预览器](https://mrleilove.github.io/sculta-viewer/)

用浏览器查看 GLB 模型。页面内置一个用 [Sculta v0.5.1](https://github.com/wrong-nebula/sculta/releases/tag/v0.5.1) 生成的五孔安装板，尺寸为 80 × 50 × 8 mm。

## 使用方法

- 把一个或多个 GLB 文件、文件夹拖到页面任意位置，也可以混合拖入。预览器会查找所有子文件夹，忽略其他格式，自动显示第一个可打开的模型。
- 找到多个模型时，列表会显示文件名和相对路径。点击列表、使用前后按钮或按键盘左右方向键切换。每次成功导入都会替换上一批列表。
- 也可以点击「打开文件」多选文件，或点击「选文件夹」导入整个目录。建议使用桌面版 Chrome 或 Edge。
- 文件只在本机浏览器中读取。切换时按需加载模型，无需上传。
- 拖动旋转，滚轮缩放，按住鼠标右键拖动平移。
- 切换立体、俯视、正视、侧视或线框。点击「复位」恢复默认视角。

支持资源内嵌、未经压缩的 GLB 文件。浏览器需要支持 WebGL 2。预览器不直接执行 Sculta 建模脚本。

## 离线使用与部署

下载 [index.html](https://raw.githubusercontent.com/MRLEILOVE/sculta-viewer/main/index.html) 并保存到本地，用 Edge 或 Chrome 打开即可。页面已经包含示例模型和所需脚本。

GitHub Pages 直接发布 main 分支的根目录，无需构建。页面使用 [Three.js](https://threejs.org/)，MIT 许可证随脚本保留在 index.html 中。本项目为独立预览工具。
