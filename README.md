# 一图一站 · One Image Site

一个只放一张图片的极简静态网站，纯 HTML + CSS，零依赖、零构建，直接可托管到 **Cloudflare Pages**。

## 文件结构

```
one-image-site/
├── index.html          # 页面本体（所有样式都内联在这里）
├── images/
│   └── hero.jpg        # 唯一的一张图片（换成你自己的同名文件即可）
└── README.md
```

## 本地预览

双击 `index.html` 用浏览器打开即可；也可以用任意静态服务器：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 换成自己的图片

把你要展示的图片命名为 `hero.jpg`，覆盖 `images/hero.jpg` 即可（路径写死在 `index.html` 里，文件名保持不变最省事）。
如果换别的扩展名（比如 `my.png`），记得同时改 `index.html` 中这行的 `src`：

```html
<img src="images/hero.jpg" ... />
```

## 部署步骤（GitHub + Cloudflare Pages）

### 1. 上传到 GitHub

**不熟悉命令行的做法**：打开 <https://github.com/new> → 仓库名填 `one-image-site` → 选 Public 或 Private → Create repository →
在仓库页点 **uploading an existing file**，把 `index.html`、`README.md` 和 `images` 文件夹一起拖进去（拖文件夹会自动保留目录结构）→ Commit changes。

**用命令行的做法**：

```bash
cd one-image-site
git init
git add .
git commit -m "init: one image site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/one-image-site.git
git push -u origin main
```

> 如果没有装 Git，直接在 GitHub 网页上传同样可以，Cloudflare 只关心仓库里的文件。

### 2. 用 Cloudflare Pages 部署

1. 登录 <https://dash.cloudflare.com/> → 左侧 **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
2. 授权 GitHub，选择刚建的 `one-image-site` 仓库 → **Begin setup**。
3. 构建设置（关键，本项目不需要构建）：
   - Framework preset：`None`
   - Build command：**留空**
   - Build output directory：`/`（或留空 / 填 `.`）
4. **Save and Deploy**。几十秒后即可通过 `https://<项目名>.pages.dev` 访问。

### 3. 后续更新

改完文件 `git push`（或在网页上重新上传覆盖），Cloudflare Pages 会自动重新部署，无需手动操作。

### 4. 常见坑

| 现象 | 原因 / 解决 |
| --- | --- |
| 打开是 404 | Build output directory 填错了，本项目应留空或填 `/` |
| 图片不显示 | 大小写敏感：GitHub 与 Cloudflare 上 `images/hero.jpg` 与 `Images/Hero.JPG` 是两个路径，确保与 HTML 里的写法完全一致 |
| 图片不显示（本地正常） | 图片没一起上传，或超过 25MB 单文件上限 |
| 中文乱码 | 文件保存为 UTF-8 编码（页面已声明 `<meta charset="UTF-8">`） |

## 可选：绑定自己的域名

Cloudflare Pages 项目 → **Custom domains** → **Set up a custom domain**，按提示在域名 DNS 里加一条 CNAME 指向 `<项目名>.pages.dev` 即可，HTTPS 证书自动签发。
