# session-stats

ZCode 会话统计插件。当前版本：[v0.2.7](https://github.com/huantest2024/zcode-session-stats/releases/tag/v0.2.7) · [全部版本下载](https://github.com/huantest2024/zcode-session-stats/releases)

特性：轮次/步数、模型/工具耗时、TTFT（首 token 平均延迟）、TPS（会话平均 +
最近请求）、token 用量、缓存命中率与模型分布。

- **零第三方依赖**：MCP 服务器为 Python 标准库实现（3.10+），无 pip 依赖
- **只读**：仅读取本机 ZCode 会话数据库，无网络访问、无凭证、无遥测

## 功能

| 组件 | 说明 |
|---|---|
| MCP 工具 `get_stats` | 当前会话（含子代理聚合）/ 今日汇总的完整统计 |
| MCP App 侧栏面板 | 统计卡片 + 明细弹窗，5 秒轮询，跟随会话切换与主题 |
| `/stats` 命令 | 文字版统计卡片 |
| SessionStart hook | 会话 id 交接，用于解析「当前会话」 |
| 输入框统计条（可选） | 输入框下方居中的常驻统计条，需宿主补丁（见下） |

## 安装

插件本体：ZCode Desktop → **Plugin Marketplace → Add** → 粘贴本仓库地址
（或从 [Releases](https://github.com/huantest2024/zcode-session-stats/releases) 下载最新版 Source code (zip)，解压后粘贴解压目录）→ **Install session-stats** → 重启 → `/stats`。

输入框统计条（v0.4.0 起随插件自动安装）：安装插件并重启后，插件会在后台自动完成
（给桌面/开始菜单的 ZCode 快捷方式加 `--remote-debugging-port=9223` 启动参数、注册每分钟
计划任务、拉起常驻注入器）。**再从桌面/开始菜单快捷方式重启一次 ZCode**，统计条即常驻，
后续启动约 2 秒内出现，ZCode 更新与否无关。已知边界：

- ZCode 自动更新后，更新器自动拉起的那一次没有统计条，从快捷方式重启一次即恢复；
- 需要 Python（插件本体就依赖）与 Python 所在目录可写；不需要 Node.js；
- 本机将常开一个仅绑定 127.0.0.1:9223 的调试端口；
- 公共开始菜单（ProgramData）的快捷方式需要管理员权限，无法自动修改——从那里启动无统计条。

可选增强：`patches\apply-patch.cmd`（需要 Node.js，完全退出 ZCode 后运行）直接给 ZCode 本体
打补丁，任何入口启动都有统计条，且更新后由守望自动重打；`restore-patch.cmd` 一键还原。

## 指标口径

对 ZCode 3.17.1 本地数据库实测定案（`~/.zcode/cli/db/db.sqlite`，只读打开）：

| 指标 | 定义 |
|---|---|
| 轮次 | 主会话 `model_usage.turn_id` 去重数 |
| 步数 | `logical_request_id` 去重数（重试不计步；失败/取消计步） |
| 模型/工具用时 | Σ `duration_ms` |
| TTFT 均值 | AVG(`time_to_first_token_ms`) |
| TPS | Σ output ÷ Σ(completed_at − first_token_at)；「实时」= 最近一次完成请求 |
| token | Σ input + Σ output（实测 `input_tokens` 已含缓存读） |
| 缓存命中率 | cache_read ÷ input |

子代理会话经 `session.parent_id` 聚合进当前会话口径。宿主数据库 schema 属实现细节
（非稳定 API），查询对缺列做了优雅降级。

## 副作用

- 只读打开本地会话数据库（SQLite `mode=ro` + `busy_timeout`）
- 本地回环 HTTP 服务 `127.0.0.1:31710`：向 ZCode 渲染层提供统计 JSON 与面板脚本，
  仅响应无跨域 Origin 的请求（应用自身页面），其余 403
- SessionStart hook 在插件数据目录写一个小文件（`current_session`）

## 开发

- 插件：`plugins/session-stats/`（manifest、MCP 服务器、面板资源、命令、hook）
- 面板源码：`ui-src/`（`node build.mjs` 构建，产物内联进 `plugins/session-stats/ui/panel.html`）
- 宿主补丁：`patches/`（解包 → 注入 loader → 重打包，幂等 + 按版本备份 + restore）
- 本地测试市场清单在 `plugins/marketplace.json`（不随仓库分发，发布用根目录清单）

## License

MIT
