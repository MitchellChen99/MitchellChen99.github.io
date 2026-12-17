# 部署到 GitHub Pages（免费）

这个文件夹里的 `index.html` 就是完整的个人主页（单文件，126KB）。图片（231 张）和字体都走外部 CDN，且已验证允许跨域，不需要一起上传。

## 方法 A：手动上传（约 3 分钟）

1. 打开 https://github.com/new
   - Repository name：`mitchell-site`（想用根域名的话，把仓库名改成 `<你的用户名>.github.io`）
   - 可见性选 **Public** → Create repository
2. 在新仓库页面点 **uploading an existing file** → 把本文件夹的 `index.html` 拖进去 → **Commit changes**
3. 仓库 → **Settings** → **Pages** → Source 选 **Deploy from a branch** → Branch 选 `main` + `/ (root)` → **Save**
4. 等 1–2 分钟刷新页面，顶部会出现访问地址：
   - 普通仓库：`https://<你的用户名>.github.io/mitchell-site/`
   - `<用户名>.github.io` 仓库：`https://<你的用户名>.github.io/`

以后更新：把新的 `index.html` 上传覆盖（Add file → Upload files → Commit），约 1 分钟后生效。

## 方法 B：命令行（装了 git / gh 的话）

```bash
cd deploy-github
git init -b main && git add index.html && git commit -m "deploy"
gh repo create mitchell-site --public --source=. --push
gh api -X POST repos/{owner}/mitchell-site/pages -f "source[branch]=main" -f "source[path]=/"
```

## 绑定自己的域名（可选）

Settings → Pages → **Custom domain** 填入域名（如 `mitchell.pl`）→ 在你的域名 DNS 里加一条 CNAME 指向 `<用户名>.github.io` → 保存后勾选 **Enforce HTTPS**。

## 说明

- GitHub Pages 免费版要求仓库是 Public；单页静态站完全够用（仓库 6MB 内都没问题）。
- 中国大陆访问 `github.io` 偶尔不稳定；主要面向国内访客时，可继续用豆包链接，或换 Cloudflare Pages / 自有域名。
- 不想碰 GitHub：打开 https://app.netlify.com/drop ，把本文件夹整个拖进去，几秒就有公网链接。