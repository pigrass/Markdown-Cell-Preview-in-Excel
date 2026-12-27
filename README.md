# Markdown-Cell-Preview-in-Excel
在Excel单元格中书写markdown文字并预览

---
## 项目初衷
平时会在excel制作的模板中引用书本中的数学公式作为参考资料，直接截图粘贴不够优雅，直接复制粘贴markdown可读性差。
这个工具可以做到在单元书写markdown，并在一个独立窗格按markdown语法渲染显示

## 使用方法（windows）
0. 依赖：node.js 18+ (本次使用v26.15.1）
1. 下载 md-cell-preview.zip 并解压到 C:\Addins 文件夹
2. 在 C:\Addins 中新建 MDPreview 文件夹，并放入manifest.xml
3. 进入 C:\Addins\md-cell-preview 目录，打开命令提示符
4. 执行命令 npx office-addin-dev-certs ，按提示下载插件，执行 npx office-addin-dev-certs install 命令安装证书，执行 npx office-addin-dev-certs verify 命令确认证书状态
5. 右键 C:\Addins\MDPreview 文件夹 → 属性 → 共享 → 共享给本机用户/Everyone，得到 UNC 路径，例如 \\localhost\MDPreview （localhost换成你的计算机名）
6. Excel → 文件 → 选项 → 信任中心 → 信任中心设置 → 受信任的加载项目录 → 填入该 UNC 路径 → 添加 → 勾选"在菜单中显示" → 确定，重启 Excel
7. 插入 → 我的加载项 → 共享文件夹 → 选「MD 单元格预览」→ 添加
8. 在 C:\Addins\md-cell-preview 目录打开命令行，执行命令 node server.js 启动服务，正常应返回 MD Cell Preview: https://localhost:3000/taskpane.html (静态目录C:\Addins\md-cell-preview)
9. 「开始」选项卡出现 MD 预览 按钮，点开任务窗格
10. 选择markdown文字所在单元格或区域，并刷新，即可在任务窗格查看效果
11. 未尽事宜请查看项目中的 使用说明.md

**（本工具使用AI辅助制作）**

效果图
![效果](https://github.com/pigrass/Markdown-Cell-Preview-in-Excel/blob/main/preview.png?raw=true)
