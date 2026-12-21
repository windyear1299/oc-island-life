# OC岛物语 · OC Island Life

一个可在浏览器运行的 3D 海岛生活原型，使用 Three.js。

## Windows 启动方式
1. 安装 Node.js 18 或更高版本（推荐 LTS）。
2. 解压项目文件夹。
3. 在项目文件夹地址栏输入 `cmd` 并回车。
4. 执行：
   ```bash
   npx --yes http-server . -p 8080 -c-1
   ```
5. 浏览器打开 http://localhost:8080

也可以使用 Python：`py -m http.server 8080`，再访问同一地址。

> 需要联网加载 Three.js 和 Google Fonts。建议使用本地 HTTP 服务启动，不要双击 HTML 文件。

## 操作
- WASD / 方向键：移动
- Shift：奔跑
- E：与居民交谈或拾取物品
- 鼠标拖动：旋转观察方向
- 左侧按钮：OC资料、背包、任务、家具DIY

## 当前原型包含
3D岛屿、河流、桥梁、房屋、树木、花朵、第三人称角色、3位居民、基础对话、物品拾取、背包、OC名称/发色/上衣颜色/简介编辑、简单家具放置、昼夜循环。
