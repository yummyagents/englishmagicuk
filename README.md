# 仙女的英语魔法棒 · GitHub Pages 部署包

手机端 28 天出访英语强化工具（厦门大学国际学院负责人赴英访问专用）：场景听说、合作办学洽谈、会议礼宾、跟读评分、间隔复习与学习进度；另附「英国生活口语」6 个场景 24 句（咖啡点单、餐厅点餐、超市药店、出行问路、购物退换、洗衣求助），随时点开听，不计入 28 天进度。纯静态单页应用，不需要服务器和数据库，学习记录只保存在使用者自己的手机浏览器里。

## 包内文件

| 文件 | 作用 |
| --- | --- |
| `index.html` | 应用本体，样式、课程和逻辑都已内嵌 |
| `manifest.webmanifest` | PWA 清单：桌面名称、图标、全屏启动 |
| `sw.js` | 离线缓存（首次打开后可断网使用） |
| `assets/` | 应用图标（svg / 180 / 192 / 512 / maskable） |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 处理。网页上传时拖不进去也没关系，不影响使用 |

## 部署（网页上传，推荐，不用装任何工具）

1. 登录 [github.com](https://github.com)，右上角 **+ → New repository**。
2. **Repository name** 填 `english-wand`（也可用别的英文名，后面链接会跟着变）；可见性选 **Public**；**不要**勾选 Add a README；点 **Create repository**。
3. 在打开的空仓库页面，点中间蓝色的 **uploading an existing file**。
4. 把本文件夹里的 `index.html`、`manifest.webmanifest`、`sw.js`、`assets` 文件夹一起选中，拖进上传区（拖这些文件本身，不要拖外层文件夹）。
5. 等文件列表出现后，最下方 Commit changes 填写 `deploy`，点 **Commit changes**。
6. 进入仓库顶部 **Settings → 左侧 Pages → Build and deployment**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`，右侧目录选 `/ (root)`，点 **Save**。
7. 等 1～2 分钟刷新该页面，顶部会出现：
   `Your site is live at https://<你的 GitHub 用户名>.github.io/english-wand/`
8. 这个地址就是可分享的链接。手机浏览器打开即可使用。

## 部署（命令行，可选）

```bash
cd github-pages        # 进入本文件夹
git init
git add -A
git commit -m "deploy english-wand"
git branch -M main
git remote add origin https://github.com/<你的用户名>/english-wand.git
git push -u origin main
```

推送后在仓库 **Settings → Pages** 里按上面第 6 步选 `main` / `/ (root)` 保存即可。

## 手机上安装成桌面 App

1. 用 **Safari**（iPhone）或 **Chrome**（安卓）打开上面的链接。
2. iPhone：底部 **分享 → 添加到主屏幕 → 添加**；安卓 Chrome：右上角 **⋮ → 添加到主屏幕**。
3. 桌面出现「仙女的英语魔法棒」图标，之后从图标进入即为全屏无地址栏，断网也能打开课程和听示范。

> 微信内置浏览器不支持录音评分，如果在微信里收到链接，请点右上角「···」→ 在系统浏览器中打开。

## 说明

- **录音与自动评分**：浏览器要求 HTTPS，GitHub Pages 默认就是 HTTPS，无需任何配置。
- **进度保存**：存在手机浏览器本地的 `uk-brief-english-v1` 里，不上传；不同手机、不同浏览器互不相通。
- **以后更新内容**：仓库里 **Add file → Upload files** 上传新的同名文件覆盖并提交，1～2 分钟后线上自动更新。如果改动了 `sw.js`，请同时修改其中的 `CACHE` 名字（例如 `-v2`），手机端才会立即启用新缓存。
- **改仓库名或自定义域名**：页面内所有路径都是相对路径，改仓库名或绑定自定义域名都不需要改代码。
- **想下线**：仓库 Settings → Pages 里可取消发布，或把仓库设为 Private / 删除。
