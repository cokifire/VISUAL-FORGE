# 映造视觉 VISUAL FORGE — GitHub Pages 网站

这是一个无需构建工具、可直接部署到 GitHub Pages 的静态单页网站。

## 文件
- `index.html`：完整网站（HTML、CSS、JavaScript 已内嵌）
- `assets/logo-dark.png`：站点 Logo 深色版（透明背景，导航栏使用，藏青色元素已改为米白以适配深色底）
- `assets/logo.png`：站点 Logo 原始透明版（备用）
- `assets/wechat-qr.png`：微信二维码（联系区块展示）
- `assets/about-portrait.jpg`：主理人照片（关于我们区块，已压缩至 640×854）

## 发布到 GitHub Pages
1. 登录 GitHub，新建一个公开仓库。
2. 将 `index.html` 上传到仓库根目录。
3. 打开仓库 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 `Save`。
6. 等待发布完成，访问页面显示的 `https://cokifire.github.io/VISUAL-FORGE/` 地址。

若希望使用 `https://用户名.github.io/` 作为网址，仓库名称需为 `用户名.github.io`。

## 联系方式与品牌
- 邮箱、微信号已填好（`cokyfire@gmail.com` / `cokifire`），如需更换直接搜索对应文本替换即可。
- 导航栏 Logo 使用 `assets/logo-dark.png`（透明背景、深色底专用版），微信二维码使用 `assets/wechat-qr.png`，可随时替换同名文件更新。

## 建议完善作品集
目前作品集区域使用 CSS 制作的电影感抽象视觉作为占位示意，不代表真实客户项目。建议替换成真实作品的封面图，并将卡片链接到视频播放页或作品详情页。请勿把概念示意标注为商业案例。

## 修改报价
报价区域为初期参考价，可直接在 `index.html` 中搜索 `报价参考` 并编辑金额与服务说明。报价不含未明确约定的额外制作成本。

## 注意
GitHub Pages 只负责静态网站托管，不提供后台管理、订单系统或在线支付。更新内容时，修改文件并重新提交到仓库即可。
