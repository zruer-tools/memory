# zruer 项目记忆库

> 这是 zruer.com 工具集项目的「工作记忆」快照，供新的 AI 会话 / 其他账号快速了解项目并接手继续做。最后整理：2026-12-26。

## 一句话了解项目

`zruer.com` 是个人独立工具站：**轻导图（思维导图）、流程图、文档转换、图片转矢量** 四款本地工具 + 门户站，全部纯静态、零构建、无登录、数据留在用户本机；源码放在 GitHub 组织 `zruer-tools`，推送 `main` 后由 Cloudflare Workers Builds 自动部署到各自子域名。

## 阅读顺序

1. **README.md**（本文件）：入口 + 当前快照 + 怎么接手
2. **MEMORY.md**：项目长期记忆 — 仓库与域名对照、线上状态、视觉/技术约定、发布链路、推送与 token 规范、测试验收约定、原电脑路径
3. **logs/**：每日工作日志，从新到旧阅读（`2026-12-26.md` 最新）。记录了每个版本的实现要点、PRD 变更、提交哈希、验证结论与踩坑
4. 准备改代码前，再读对应仓库里的 `PRD.md` 与 `README.md`（内容最权威）

## 当前线上快照（2026-12-26）

| 站点 | 仓库（`zruer-tools/`） | 当前版本 / 状态 |
|---|---|---|
| https://mindmap.zruer.com | `mind-map` | 轻导图 **v2.43**（v2.43 标签页改名编辑框只显示不带 .json / .md 的基础名、编辑中点击输入框不退出；v2.42 已绑定本地文件的标签页改名时同步重命名磁盘主文件（自动沿用原扩展名、首次需确认并选择文件夹、同名不覆盖、失败回滚），备份副本保持原样不动；v2.41 标签页铅笔按钮 / 双击当前标签 / F2 原地重命名；v2.40 长文本节点手绘形状圆角与内凹按内边距封顶、文字不再超出节点；v2.39 Markdown 导出把节点文字里的 `<`、`\` 转义为 `\<`、`\\`，修复 `<iframe …>` 等尖括号文本导出到另一台电脑导入变空胶囊；导入时给旧版未转义 md 自动补转义，旧文件也能还原原文；v2.38 分支括注胶囊橙色无边框、最多 6 行；备注与括注不限制字数；v2.37 框选改为完整框住节点才选中、括注前缀「括注：」；v2.36 恢复弹窗标注备份时间，无句柄时说明是浏览器自动备份、不保证磁盘最新并以「打开其他文件」为主入口；有本地文件句柄时自动读磁盘比对，磁盘更新且备份无未保存修改即载入最新版；改名只影响之后新打的标记、旧标签保留原名不改其他标签页/旧文件/不触发未保存（V1.3.13）；按 ✓ / ✗ / ? 只把选中节点的旧名称标签改为当前名称（v2.35）；导入 Markdown 按标签原文保留（v2.34）；Markdown 疑问带 `?` 前缀；复制节点纯文本、行内格式浮动条、自动保存开关、多文件标签页、PNG/PDF/XMind 导出） |
| https://flowchart.zruer.com | `flow` | 流程图 **v1.0.0**（泳道/分组、行内文字格式、`Tab`/`Enter` 键盘续接、多标签、PNG/PDF/SVG/JSON 导出） |
| https://textclean.zruer.com | `textclean` | 文档转换（`.docx`/`.txt` → Markdown 或轻导图 JSON） |
| https://vector.zruer.com | `vector` | 图片转矢量（PNG/JPG/WebP → SVG，VTracer WASM 本地描摹） |
| https://zruer.com | `zruer-home` | 门户 **V1.3.22**；`/changelog` 30 条更新、每页 10 条、单条时间轴，按 6 个标签分类（全部 30 / 思维导图 23 / 流程图 2 / 文档转换 1 / 图片转矢量 1 / 门户站点 11）；支持页有 **QQ 交流群 629057707**；教程两篇：`/guide.html` 轻导图、`/flow-guide.html` 流程图 |

部署：Cloudflare Workers，5 个 Worker（`mindmap` / `flow` / `textclean` / `vector` / `home`），纯静态资源（`wrangler.jsonc` 只有 `assets`），Build command 留空、Deploy command `npx wrangler deploy`；静态资源不消耗每日 10 万次 Worker 请求配额。

## 快速链接

- 记忆库仓库：https://github.com/zruer-tools/memory
- README 原文：https://raw.githubusercontent.com/zruer-tools/memory/main/README.md
- 长期记忆原文：https://raw.githubusercontent.com/zruer-tools/memory/main/MEMORY.md
- 最新日志：https://raw.githubusercontent.com/zruer-tools/memory/main/logs/2026-12-26.md
- 工具源码仓库：`https://github.com/zruer-tools/mind-map`、`.../flow`、`.../textclean`、`.../vector`、`.../zruer-home`

## 给新方（AI 会话）的开场提示

可直接复制给新的助手：

> 请先阅读 https://raw.githubusercontent.com/zruer-tools/memory/main/README.md 和 https://raw.githubusercontent.com/zruer-tools/memory/main/MEMORY.md ，了解 zruer.com 工具集项目（仓库、域名、部署链路、工作约定）。然后我接下来要做什么，你先读对应仓库的 PRD.md；需要细节再查 logs/ 里的每日记录。改动流程遵循：本地实现 → 无头 Chrome 验证 → 本地提交 → 我确认后再推送上线 → 核对线上 → 更新门户补丁记录。

## 维护说明

- 本库内容源自原电脑的工作记忆（`E:/zruer/.workbuddy/memory/`）：`MEMORY.md` 为长期记忆，`logs/` 为每日日志副本。
- **已脱敏**：日志里出现过的 GitHub token 片段已替换为 `[token 已脱敏]`；本库不含任何密钥、密码或私人资料。
- 日志中的本地路径（`E:/zruer/...`、`C:/Users/xx/AppData/Local/Temp/pptr/...`）、测试脚本文件名仅适用于原电脑，换电脑/换账号后按新环境调整即可；PRD/README 在各工具仓库内也有一份。
- 更新方式：修改后提交到 `main`（直接 push，或按 MEMORY.md §5 用 GitHub API 推送）。
- **同步约定**：每次改动上线后，除日志与 `MEMORY.md` 外，`README.md` 的「当前线上快照」、最新日志链接也一并更新并推送；如希望自动执行，可在原电脑用 WorkBuddy 定时任务按 `MEMORY.md` §6 的同步规则检查并推送。
