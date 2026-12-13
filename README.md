# dsh-bookmarks · 全平台收藏夹

把 **X / YouTube / Reddit / Bilibili / 知乎 / 小红书** 的「已收藏 / 稍后再看 / Saved」汇总到 DeepSeek Harness 的一个面板里：按平台角色看、按「躺了多久」清、筛选归纳、导出 Markdown，并交给 Agent 直接处理。

这是一个单包（plugin root = repo root）的 DSH 插件：Host 半边 `index.js`，Web UI 半边 `client.js`，通过同源路由 `/dsh-bookmarks/v2/api` 通信。

## 来源与致谢

本仓库 fork 自 [@shawnclink/dsh-bookmarks](https://github.com/shawnclink/dsh-bookmarks)（MIT）。上游版权声明完整保留在 [LICENSE](./LICENSE) 中，本仓库在此基础之上做了适配与清理，没有改动上游的数据模型与同步设计。

本 fork 相对上游的改动（外科式、尽量小）：

- **Windows / opencli 兼容**：`BINS.opencli()` 优先定位 npm 安装的 `@jackwener/opencli` 入口并用 `node` 执行，兼容 opencli 2.x 的参数（`-f json`、`--limit`、`--offset`）；Windows 下另有 `OPENCLI_APP_EXE` / 通用安装路径兜底。
- **去掉机器与个人痕迹**：删除硬编码的本机绝对路径、某账号的 Bilibili 默认收藏夹 id、某人的 Obsidian 库路径与「收藏复利」品牌默认值。
- **补齐默认值**：`zhihuMaxCollections` 显式写进 `DEFAULT_SETTINGS`（此前靠 `|| 30` 兜底）。
- **可发布化**：包名改为 `@yizhe-bill/dsh-bookmarks`，同步 `client.js` 的 ModuleLoader id 与 `cordis.patch.yml` 的 `name`；补 `LICENSE`、`README.md`、`.gitignore`，声明 `engines.dsh`。
- **保持兼容**：`DATA_DIR`（`~/.dsh-bookmarks/`）、`STATE_FILE`、API 路由、state.json 结构一律未改，已有收藏数据可直接沿用。

> 设计取舍：本次是「整理成可发布的自有仓库」，不是功能重构。上游的同步行为、字段语义一律保留，只改必要的兼容、脱敏与打包项。

## 运行环境

| 依赖 | 说明 |
| --- | --- |
| DeepSeek Harness | `0.3.0-rc.1` 或更高的 `0.3.x`（`engines.dsh: ^0.3.0-rc.1`） |
| Node.js | Host 侧执行 CLI 需要 |
| [opencli](https://www.npmjs.com/package/@jackwener/opencli) | 六个平台各自需先登录；未登录的平台会返回明确的 `auth` 错误 |
| 浏览器登录态 | Bilibili 收藏夹列表通过已登录的 Chrome 会话枚举 |
| Obsidian / 提醒事项 / 日历 | 可选，不配置就不启用 |

## 安装

推荐用 DSH 的 Plugin Manager（不要手写 profile 的 `package.json` / `cordis.patch.yml`）：

```
plugin_manager install_bundle  target: github:yizhe-bill/dsh-bookmarks
```

本地开发也可以直接指向本目录的绝对路径：

```
plugin_manager install_bundle  target: <本仓库绝对路径>
```

仓库是扁平布局（包在仓库根目录），所以 GitHub spec **不需要** `#path:/...` 后缀。装好后若修改了磁盘文件，可用 `plugin_manager set_plugin` 对 `include:dsh-bookmarks` 先 `enabled:false` 再 `enabled:true` 触发热重载。

## 数据存储

所有数据只落本地 `~/.dsh-bookmarks/`：

- `state.json` —— 归一化后的收藏条目、状态、标签、笔记、来源状态与设置
- `exports/` —— 导出的 Markdown
- `inbox/` / `digest.md` —— 每日收件箱与归纳稿
- `credentials.json` —— 若存在，均为本机凭据

**这些文件不会上传，也不应提交进仓库**（见 [.gitignore](./.gitignore)）。插件本身不联网同步任何内容到第三方，只调用本机 CLI 拉取。

## Agent 工具

| 工具 | 用途 |
| --- | --- |
| `bookmarks_list` | 按平台/收藏夹/角色/状态/关键词列出条目 |
| `bookmarks_review` | 未读总数、躺了 30 天以上、无标题、各平台积压 |
| `bookmarks_sync` | 从各平台 CLI 重新拉取（后台执行，立即返回） |
| `bookmarks_update` | 批量改状态/标签/笔记/摘要 |
| `bookmarks_import` | 手动加一条链接（小红书等尤其有用） |
| `bookmarks_export` | 导出 Markdown，返回落盘路径 |

## 配置

在插件的「角色 / 设置」页，或通过 `POST /dsh-bookmarks/v2/api/settings` 修改 `settings`：

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `obsidianVault` | `''` | Obsidian 库路径；为空则不写 Obsidian。支持 `~` 前缀 |
| `obsidianFolder` | `'Bookmarks'` | 库内子目录 |
| `autoSyncHours` | `0` | 自动巡检间隔小时数；`0` = 关闭（默认不会自己开浏览器标签页） |
| `limits` | 每平台上限 | 单次拉取的条目上限 |
| `roles` | 六平台角色 | 归纳/路由规则的开关 |
| `enabled` | 六平台开关 | 见下方「已知限制」 |
| `bilibiliMaxFolders` | `20` | 最多遍历多少个 B 站收藏夹 |
| `bilibiliFallbackFolderId` | `''` | 枚举不到收藏夹时可选的手工兜底 id；默认不兜底 |
| `zhihuMaxCollections` | `30` | 知乎最多遍历多少个收藏夹 |
| `timeoutMs` | `180000` | CLI 超时 |

`settings` 会与已保存配置合并：升级本插件不会覆盖你已有的库路径、角色、自动同步设置。

## 已知限制

- **`settings.enabled` 目前是预留位**：`bookmarks_sync` 依据显式传入的 `platforms` 参数决定同步哪些平台，隐式全量同步也不读 `enabled`；前端同样没有对应开关。这是上游行为，本 fork 为保持兼容刻意未改。需要跳过某平台请显式传 `platforms`。
- **六个平台都要各自登录**：登录态不在本插件里，未登录会报 `auth`/`浏览器` 类错误，不是代码缺陷。
- **B 站收藏夹枚举依赖已登录的浏览器会话**：拿不到列表且未配置 `bilibiliFallbackFolderId` 时，会给出「0 个收藏夹都没拉到条目」的明确错误，而不会去查任何内置账号。
- 知乎 `collections` 命令一次最多列 20 个夹，无 `--offset`。

## License

MIT —— 见 [LICENSE](./LICENSE)。
