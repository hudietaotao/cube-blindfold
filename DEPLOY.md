# 部署到 Cloudflare

这个项目是**纯静态单文件网页**（`deploy/index.html`），不需要构建、不需要后端、不需要数据库。
三种部署方式任选其一，下面按「从简单到自动化」排列。

---

## 方式一：控制台拖拽上传（最简单，零工具链）

1. 打开 <https://dash.cloudflare.com> → 左侧 **Workers & Pages** → **Create application**
2. 选 **Get started** → **Drag and drop your files**
3. 输入项目名（例如 `cube-blindfold`），把整个 **`deploy` 文件夹**拖进去
4. 点 **Deploy site**

完成后地址是 `https://<项目名>.pages.dev`。

> 上传的目录里必须有 `index.html`（本仓库的 `deploy/index.html` 就是），否则根路径会是 404。

---

## 方式二：命令行（Wrangler）

```bash
npx wrangler login                      # 首次登录，浏览器授权
npx wrangler pages deploy deploy --project-name=cube-blindfold
```

- 首次运行会提示创建项目，之后同一命令即可发版。
- 每次发版都会生成一个带哈希的预览地址，生产地址不变。

---

## 方式三：Workers 静态资源（Cloudflare 现在推荐的新项目路径）

项目根目录已带 `wrangler.jsonc`：

```jsonc
{
  "name": "cube-blindfold-demo",
  "compatibility_date": "2026-12-01",
  "assets": { "directory": "./deploy" }
}
```

```bash
npx wrangler login
npx wrangler deploy
```

完成后地址是 `https://cube-blindfold-demo.<你的子域>.workers.dev`。

---

## 方式四：接 Git，推送即部署

1. 把仓库推到 GitHub / GitLab
2. Cloudflare 控制台 → Workers & Pages → 连接 Git
3. **Build command 留空**，**Build output directory 填 `deploy`**
4. 之后每次 `git push` 自动构建部署

---

## 绑定自己的域名

Pages/Workers 项目 → **Custom domains** → 添加域名 → 按提示加一条 CNAME 记录。HTTPS 证书自动签发。

---

## 关于本页面的两个注意点

1. **three.js 走的是 CDN**：页面里的 importmap 指向
   `https://unpkg.com/three@0.128.0/build/three.module.js`，
   访客浏览器必须能访问 unpkg。若担心国内访问速度，可以自托管：
   下载 `three.module.js` 放进 `deploy/`，再把 importmap 改成 `"./three.module.js"`。
2. **没有构建产物**：源文件 `deepseek_html_20261124_177e65.html` 改完后，
   记得同步到 `deploy/index.html`（两者目前内容一致）。

---

## 免费额度参考

| 项目 | 限制 |
| --- | --- |
| 拖拽上传 | 单次 ≤ 1000 个文件，单文件 ≤ 25 MiB |
| Wrangler 上传 | 单次 ≤ 20000 个文件，单文件 ≤ 25 MiB |
| 请求量 | Pages 免费版请求与带宽不限；Workers 的静态资源请求不计入 Worker 调用配额 |

本页只有一个 54 KB 的 HTML，远低于限额。
