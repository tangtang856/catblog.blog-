# 猫客 机场节点知识库（catblog.blog）— 纯 HTML + 原生 CSS 静态版

本项目采用**纯 HTML + 原生 CSS** 构建，零 JavaScript、零外部重型框架或组件库、零构建器脚本。所有 CSS、图片及站内页面跳转链接均严格使用标准相对路径（如 `css/style.css`、`../css/style.css`、`recommend/index.html`），严禁以 `/` 开头的根绝对路径，**本地直接双击 `index.html`（`file://` 协议）与上传至 `https://catblog.blog` 上线后均可完美加载与跳转**。

## 目录结构

```text
catblog.blog/
├── index.html                                          # 首页（双击即可浏览全站）
├── about.html                                          # 关于页面
├── contact.html                                        # 联系页面
├── privacy.html                                        # 隐私说明页面
├── 404.html                                            # 404 引导页
├── sitemap.xml                                         # 静态 XML 站点地图
├── robots.txt                                          # 搜索引擎抓取规则
├── css/style.css                                       # 原生 CSS（含纯 CSS 响应式移动导航）
├── img/*.svg                                           # 9 张轻量本地 SVG 配图与图标
├── recommend/index.html                                # 机场推荐栏目
├── knowledge/index.html                                # 知识库栏目（按主题分组）
├── tutorials/index.html                                # 使用教程栏目
├── rankings/index.html                                 # 机场排行栏目（含横向对比表）
├── reviews/index.html                                  # 机场测评栏目
├── blog/index.html                                     # 博客文章栏目
└── archives/*.html                                     # 9 篇完整结构化示例文章
```

## 本地预览与上线部署

- **本地预览**：直接在文件管理器双击 `index.html` 即可通过 `file://` 协议离线完整浏览与跳转全部栏目和文章。
- **线上部署**：将整个目录直接上传至静态托管服务（Cloudflare Pages、Nginx、GitHub Pages、Vercel 或任意虚拟主机），绑定 `https://catblog.blog` 并启用 HTTPS 即可；将 404 错误页指向 `404.html`。
- **日常维护**：新增文章时复制 `archives/` 下任意一篇 HTML 修改标题、摘要、顶部参数卡片与正文，并在对应栏目页与 `sitemap.xml` 中追加一条相对路径链接即可。
