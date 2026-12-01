# 金刀美股 · 站点与内容管理

一个纯静态站点：**投资美股 / 资金安全 / 投资讲堂** 三个分区，文章可在网页上直接编辑、可直接插图，保存即提交回 GitHub 仓库，Pages 自动更新。不需要服务器、不需要数据库、不需要付费。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 站点首页（含分区页、文章页、搜索，靠 hash 路由切换） |
| `articles.js` | 全部内容数据：站点名、三个分区、所有文章正文 |
| `admin.html` | 内容管理后台：新增 / 编辑 / 删除文章、上传图片、一键发布 |
| `assets/logo.png` | 站点 Logo（导航栏、社交预览） |
| `assets/icon.png` | 浏览器标签页小图标 |
| `README.md` | 本说明 |

`index.html` 和 `admin.html` 都只读 `articles.js`，所以改内容只需要动这一个数据文件，后台会自动帮你写。文章里插入的图片会存进仓库的 `assets/`。

## 一、部署到 GitHub（一次性，约 5 分钟）

1. 登录 GitHub → 右上角 **+** → **New repository**，名字如 `meigu-notes`，可见性选 **Public**（免费版 Pages 只支持公开仓库），Create。
2. 在新仓库页点 **uploading an existing file**，把本目录的 `index.html`、`articles.js`、`admin.html`、`README.md` 以及整个 `assets` 文件夹一起拖进去，**Commit changes**。
3. 进 **Settings** → 左侧 **Pages** → Source 选 **Deploy from a branch**，Branch 选 **main** + **/(root)**，Save。
4. 等 1–2 分钟刷新该页，顶部出现地址：`https://你的用户名.github.io/meigu-notes/`，站点就上线了。
5. 同一仓库访问 `https://你的用户名.github.io/meigu-notes/admin.html` 即内容管理后台。

> 若之前已上传过旧版单文件 `index.html`，直接覆盖上传即可；新增 `articles.js`、`admin.html`。

## 二、后台第一次配置

1. 打开 `admin.html`，左下「仓库连接」填：GitHub 用户名、仓库名、分支 `main`、文件路径 `articles.js`。
2. 生成 Token：GitHub → 头像 → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → Generate new token。
   - Repository access：**Only select repositories**，只勾这个仓库
   - Permissions → Repository permissions → **Contents = Read and write**
   - 有效期建议 90 天
3. 把 Token 粘进输入框，点 **保存并测试连接**。提示“连接成功”即可。

Token 只存在你这台电脑的浏览器里（localStorage），不会写进仓库、不会公开。

## 三、日常用法

1. 打开 `admin.html`（建议收藏这个地址）。
2. 左侧点文章开始改，或点 **+ 新建**。
3. 正文写法：
   - `## 一、小标题` 起一个分节
   - 段落直接写，空行分段
   - `- 列表项` 做无序列表
   - 点 **插入图片** 选本地图片：会自动传到仓库 `assets/` 并插入 `![图注](assets/xxx.png)`，把「图注」改成说明文字即可
   - 微博、雪球等外链图，可用 **图片链接** 直接填地址
4. 点 **预览** 看排版，点 **保存并发布** 提交到仓库。
5. 等 30 秒到 2 分钟，刷新线上站点即生效。链接不变。

未提交的修改会暂存在浏览器，误关页面后重开会提示是否恢复。

## 四、注意事项

- 后台页面本身是公开地址，但**没有 Token 就无法提交**，别人打开只能看到只读数据。
- 多人/多设备同时改会冲突，后台检测到会自动同步最新版本重试一次；仍失败时点「拉取线上」再改。
- 后台每次最多传 5MB 的图片，超了先压缩；一次可选多张，会依次上传。
- 图片是直接提交到仓库的，删文章不会自动删图片；长期积累后可手动清理 `assets/` 里不再引用的文件。
- 删除文章后需要再点一次「保存并发布」才会同步到线上。
- 内容合规：站点文案已内置免责声明；投资类内容发布前请人工核对数据与措辞。
