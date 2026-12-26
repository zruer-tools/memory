# 项目长期记忆 · zruer.com 工具集

> 更新：2026-12-26。本文件是长期稳定的事实与约定；具体某天做了什么、提交哈希、测试细节见 `logs/YYYY-MM-DD.md`。
> 敏感信息（GitHub token 等）一律不写入本文件或日志；token 由用户按需提供、用后提醒撤销。

## 1. 项目是什么

个人独立工具站 `zruer.com`，面向中文用户，主打「打开浏览器就能用、无需注册、数据留在本机」：

| 工具 | 站点 | 仓库（GitHub 组织 `zruer-tools`） | 原电脑本地目录 | 说明 |
|---|---|---|---|---|
| 轻导图（思维导图） | https://mindmap.zruer.com | `zruer-tools/mind-map` | `E:/zruer/mindmap` | 基于 simple-mind-map 内核的本地思维导图，含 PRD.md（最全） |
| 流程图 | https://flowchart.zruer.com | `zruer-tools/flow` | `E:/zruer/flow` | 自研纯 SVG 画布引擎的通用流程图（泳道/分组、行内格式、键盘续接） |
| 文档转换 | https://textclean.zruer.com | `zruer-tools/textclean` | `E:/zruer/textclean` | `.docx` / `.txt` → Markdown 或轻导图 JSON（本地 mammoth） |
| 图片转矢量 | https://vector.zruer.com | `zruer-tools/vector` | `E:/zruer/vector` | PNG/JPG/WebP 描摹为 SVG（VTracer WASM，本地运行） |
| 门户站 | https://zruer.com | `zruer-tools/zruer-home` | `E:/zruer/home` | 首页、教程 guide、关于 about、补丁更新 changelog、支持、隐私 |

- 域名 `zruer.com` 在 Cloudflare 管理（NS：`art.ns.cloudflare.com` / `martha.ns.cloudflare.com`），不在中国大陆备案，面向海外/全球访问。
- 联系邮箱：`contactus@zruer.com`。GitHub 账号 `ZZrj01`，组织 `zruer-tools`（免费计划）。
- 各工具仓库均有 `PRD.md` 与 `README.md`；门户没有独立 PRD，约定与版本记录见 `changelog.html`（版本号 V1.x.y）与 `about.html`（最新版本提示）。

## 2. 线上当前状态（2026-12-26）

- 门户 `zruer.com`：**V1.3.22**（V1.3.22 记录轻导图 v2.40~v2.43：长文本节点圆角收住、标签页原地重命名、改名同步改本地主文件名且备份不动、编辑框不显示扩展名与点击不退出）。首页 4 张工具卡片（2×2：思维导图、流程图、文档转换、图片转矢量）；`/changelog` 共 **30 条**更新、按工具分 6 个筛选标签（全部 30 / 思维导图 23 / 流程图 2 / 文档转换 1 / 图片转矢量 1 / 门户站点 11），**每页 10 条**（v2.38/V1.3.20 起），单条时间轴（已修复重复嵌套 ol 导致多条竖线），支持 `?tool=flow&page=2` 分享链接与 `#v1-3-10` 版本锚点。
- 轻导图：已上线至 **v2.43**（v2.43 标签页改名编辑框只显示基础名（不含 .json / .md）、点击输入框不退出编辑；v2.42 已绑定本地文件的标签页改名时同步重命名磁盘主文件（沿用原扩展名、首次需确认并选文件夹、同名不覆盖、失败回滚），备份副本（原名-副本.ext）保持原样不动；v2.41 标签页铅笔按钮 / 双击当前标签 / F2 原地重命名，不改导图内容、不触发未保存；v2.40 长文本节点手绘形状圆角与内凹按节点内边距封顶，文字与标签不再超出节点；v2.39 节点文本里的 `<` 与 `\` 在导出 Markdown 时转义为 `\<`、`\\`，避免 `<iframe …>` 被 mdast 当 HTML 节点丢弃导致另一台电脑导入成空胶囊；导入时 `escapeRawMarkdownHtml` 给旧版未转义文件补转义，旧 md 也能还原原文，画布不渲染真实 iframe；v2.38 分支括注胶囊去边框、最多 6 行，超 6 行省略且悬停 / 点击看全文；v2.37 Ctrl+左键框选改为节点完整落在选区内才选中、括注前缀改「括注：」橙色系、备注与括注解除 40 字上限不限字数；v2.36 恢复弹窗标注备份时间「（备份于 今天 18:11）」；无本地文件句柄（拖入/导入 md、无痕、新浏览器）时明确说明「这是浏览器里的自动备份，不一定是磁盘文件的最新内容」，并把「打开其他文件」做成主按钮；有本地文件句柄时恢复自动读磁盘文件与备份比对，磁盘更新且备份无未保存修改就直接载入磁盘最新版（主按钮「载入磁盘最新版」），有未保存修改则保留备份并提示；新开标签页/重开浏览器/无痕沿用上次备份时可按来源窗口（sourceWindowId）找回句柄。超重要约定：**改名只影响之后新打的标记，已打上的胶囊保留原名，不改其他标签页 / 旧文件、不触发未保存（V1.3.13 / v2.32）**；v2.35 起按 ✓ / ✗ / ? 判定只把**选中节点**的旧名称标签改为本机当前名称（如 `✓ 已上传` → `✓ 已验证`），其他节点旧标签保持原样、不再整张导图统一；选中无标签节点只新增当前名称；v2.34 导入 Markdown 按行尾标签原文保留（`[✓ 已上传]` 仍显示 `✓ 已上传`，疑问去 `?` 前缀保留原名并记入别名）；Markdown 疑问标签导出带 `?` 前缀；复制节点为纯文本、编辑节点行内格式浮动条、定时自动保存开关、多文件标签页、PNG/PDF/XMind 导出）。
- 流程图：**v1.0.0 首版已上线**（第 4 款工具，入口在门户首页第 2 张卡片）。
- 支持页（`/support.html`）：打赏方式之外新增 **QQ 交流群 629057707**（群号 + 一键复制 + 加群说明与群规），反馈邮箱仍为 `contactus@zruer.com`。
- 教程页：`/guide.html` 为轻导图教程，`/flow-guide.html` 为流程图教程（顶部「教程」为二级菜单可切换；首页各工具卡片与工具内帮助弹窗均有入口）。
- 文档转换 / 图片转矢量：均已上线（门户 V1.2.0 / V1.3.0 时新增，详见各自仓库 README）。
- Cloudflare：5 个 Worker（名称 `mindmap` / `flow` / `textclean` / `vector` / `home`），均为**纯静态资源**（`wrangler.jsonc` 只有 `assets`，无 Worker 脚本），不消耗 Workers Free 的每日 10 万次 Worker 请求配额；静态资源请求免费且不限量。

## 3. 技术约定

- **零构建单页**：各工具与门户均为手写 HTML/CSS/JS，无打包步骤、无运行时 CDN（第三方库仅以 `vendor/` 本地文件形式存在，如轻导图的 simple-mind-map、图片转矢量的 VTracer WASM）。
- **视觉**：统一「轻导图」风格——奶油底 `#f6f1ea` / `#faf7f4`、马卡龙淡雅配色、手绘感圆润节点、点阵网格。每个工具有自己的主色：轻导图薰衣草紫 `#8b72d9`（节点紫 `#9080ba`）、流程图海盐蓝 `#3f7fb5`、文档转换薄荷绿茶青 `#2f8f7a`、图片转矢量蜜桃橙 `#d9772f`、门户默认紫 `#8b72d9`。门户工具卡片配色按 `.tool-card.live:nth-child(n)` 排布。
- **数据留在本机**：工具不设登录、不上传文件；使用 localStorage / IndexedDB / File System Access API（句柄存 IndexedDB），首屏示例仅用于展示，新建为空白。
- **轻导图**：内核 simple-mind-map 以 `vendor/` 本地引入；业务逻辑在 `app.js`（备注/结论标记/自定义名称/行内格式浮动条/多标签/自动保存/导出等），样式在 `style.css`；示例导图 17 节点。
- **流程图**：自研纯 SVG 引擎，`js/{model,shapes,geometry,render,export,editor,io}.js`；数据模型 `{app:'flowchart',version:1,nodes,edges,view}`；导出 SVG 为纯矢量 `<text>`（不用 foreignObject，避免 PNG/PDF 的 canvas 污染），PNG 2x 白底、PDF 手写单页内嵌 JPEG；句柄存 IndexedDB，多标签工作区存 localStorage，自动保存 30s；≤768px 或 coarse pointer 为只读模式。
- **门户**：`style.css` 全站样式；`nav.js` 二级菜单；`changelog.js` 负责补丁更新的按工具筛选 + 分页（条目 `data-tools` 可多值，如 `flow site`；`TOOLS` 数组配色对应工具卡片；URL 同步 `?tool=&page=`）。`wrangler.jsonc`（name `home`）+ `.assetsignore`（不发布 `.git`、`wrangler.jsonc`、`*.md` 等）。

## 4. 发布链路

1. 各仓库推送 `main` → Cloudflare Workers Builds 自动部署（GitHub App 已授权组织 `zruer-tools`）。
2. 构建配置：**Build command 留空**，**Deploy command `npx wrangler deploy`**；仓库根目录有 `wrangler.jsonc`（`name` 必须与控制台 Worker 名一致，`assets.directory: "."`）。
3. 自定义域名在各 Worker 的 Settings → Domains & Routes → Custom Domain 绑定；`www.zruer.com` 用 AAAA `100::` + Redirect Rule 301 到 `zruer.com`（历史方式）。
4. 线上核对必须带 `?cb=时间戳` 绕过缓存；Cloudflare 部署有几十秒延迟，**轮询到新内容后再验证**。
5. 工具/站点更新要同步更新门户：`changelog.html` 增加条目（同时更新对应 `data-tools`、`about.html` 最新版本号、必要时 `sitemap.xml` lastmod、`guide.html` 的工具栏/FAQ 文案）。

## 5. 推送 GitHub 的注意事项

- 本机直接 `git push` 常因 schannel TLS / 502 失败，且 `git` 可能拿不到凭据；**可行方式**：用 GitHub REST Git Data API 逐提交创建 blob → tree → commit → PATCH `refs/heads/main`，使远端 SHA 与本地完全一致，再 `git update-ref refs/remotes/origin/main <sha>` 对齐本地。
  - 普通追加：传 `remote_sha`，读取远端 commit 的 tree 作 `base_tree`，用 `git diff-tree --no-commit-id --name-status -z` 取变更。
  - **空仓库首推**：GitHub 对空仓库 `POST /git/blobs` 返回 `409 Git Repository is empty`，先用 `PUT /repos/{owner}/{repo}/contents/.bootstrap` 建占位文件，再推首提交（不带 `parents`）并 `PATCH refs/heads/main` force。推后立即查 `branches/main` 复核，偶发需要再次 PATCH。
- **token 规范**：用户每轮把新 token 发在对话里（经典 PAT 需 `repo`；fine-grained 需目标仓库 Contents 读写 + 建仓库时的 Administration 读写）。token 不写入任何文件/仓库/日志；用完提醒用户到 GitHub 撤销轮换。记忆日志中不得保留完整或片段 token。
- 创建仓库：`POST /orgs/zruer-tools/repos`（`name`、`description`、`homepage`、`private`）；`flow` 为 public，其余历史仓库曾为 private，以 GitHub 实际为准。

## 6. 测试与验收约定

- 无头 Chrome：`puppeteer-core` + 本机 Chrome（`C:/Program Files/Google/Chrome/Application/chrome.exe`），测试脚本放临时目录（原电脑 `C:/Users/xx/AppData/Local/Temp/pptr/`）。
- 本地预览：`python -m http.server <port>` 或各工具自带 `preview.mjs`（vector 8788）；file:// 下 pushState / Worker / 选择器行为不同，涉及地址栏或 Web Worker 的测试要用 http。
- 每个改动在本地做自动化探针：功能主流程 + 回归 + `1280–1920` 布局无横向溢出 + `390` 移动端只读无溢出 + 无控制台报错；截图目检视觉。上线后再跑一次关键路径的线上验证。
- **工作流**：先澄清需求（一次确认一个缺口）→ 实现并本地验证 → 更新 PRD/README（工具仓库）→ 本地 git 提交 → **等用户本地试用确认** → 推送并核对线上 → 更新门户补丁记录与记忆日志（**并同步记忆库**：把 `MEMORY.md`、`README.md` 的线上快照、`logs/YYYY-MM-DD.md` 复制到 `E:/zruer/memory/`，`git -c core.autocrlf=false` 提交并 push 到 `zruer-tools/memory`，其他账号即可从 GitHub 直接读到最新内容）。用户默认中文，喜欢结构清晰（表格/分块），注重细节与不打扰。
- 测试小坑：Puppeteer `page.mouse.click(x,y,{clickCount:2})` 不触发 dblclick（需两次 down/up，clickCount 1 再 2）；后台页用 `page.evaluate(el.click())`；`python -m http.server` 单线程，串行跑测试；file:// 下 `pushState` 会抛错（代码里已 try/catch）；轻导图 localStorage 键前缀多为 `mindmap.`，流程图为 `flowchart.`。

## 7. 原电脑常用路径（换电脑后按新环境调整）

- 工作区根：`E:/zruer/`，5 个独立仓库平级：`mindmap`（主仓库，含最完整 PRD）、`home`、`textclean`、`vector`、`flow`。
- 工作记录：`E:/zruer/.workbuddy/memory/`（`MEMORY.md` + 每日 `YYYY-MM-DD.md`）；`E:/zruer/.workbuddy/export-preview/` 有示例导出件；`E:/Project Team` 已清空（历史日志中该路径仅作历史）。
- 迁移前备份：`E:/zruer-ProjectTeam-backup-2026-12-21.zip`。
