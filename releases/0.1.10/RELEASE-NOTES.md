# huihui Canvas MCP 0.1.10

正式版，默认安装入口已更新至 0.1.10。相对 0.1.9 新增 6 个普通组／分镜组工具，共 48 个工具；保留原有连接、上传、生成及恢复能力。

- 新增 `canvas_get_group`、`canvas_create_group`、`canvas_configure_group`、`canvas_update_group_members`、`canvas_move_group`、`canvas_ungroup`，组名修改复用 `canvas_rename_node`。
- 读取有序成员及分镜槽位，保留 `null` 空位；支持普通组布局、样式、成员编辑、组类型转换、整体移动与解组。转换分镜为普通组仍需网页确认。移动及解组保留素材、版本和连线，解组后保持 schema v3。
- 分页及写入绑定 revision，选区分页绑定 selectionFingerprint。先准备 operationId；未知结果查询原 ID，同 ID 重放不会重复执行。普通组工具不生成、不消耗积分。

## 安装与配套要求

下载本 Release 的 `qorigin-canvas-mcp-0.1.10.tgz` 和 `SHA256SUMS-0.1.10`，校验后安装。需要 Node.js 22+；通过 GitHub 压缩包分发，未发布至 npm。默认安装清单为仓库 `main` 的 `latest.json`。

升级前停止旧 Bridge，安装后重启 MCP 客户端与 Bridge，保留原私有目录和从用户画布 URL 提取的准确 Origin。浏览器、本机 Agent 和 Bridge 须在同一台电脑运行。

新增能力需要配套 Canvas Web 与 Canvas Service，服务由同事另行部署；发布本包不会部署前后端或数据库。先查询 `canvas_get_mcp_capabilities`，分组按 Bridge/Web/Service 能力交集开放：`group_read_v1`、`group_write_v1`、`storyboard_edit_v1`。Service 分组写入开关默认关闭，须由部署方启用；旧服务或关闭开关时明确拒绝不可用能力。

**MCP 仍仅支持原有协议画布。协作 B 画布保持既有 MCP 禁用规则，包括默认使用该协议的新建画布；本次升级不会解除此限制。** 本期不含嵌套组、删除组内容、整组生成或组导出。组不能作为生成或连线目标，组内单节点移动需走对应组操作。

## 验证范围

DEV 已通过真实 MCP stdio → 本机 Bridge → 浏览器 → Gateway → Canvas Service 验收：普通组创建／分页／移动／样式／排列／改名／成员／解组，分镜顺序与空槽、宫格调整及类型转换确认；同 ID 重放、原子回执、未知结果恢复、陈旧 revision 拒绝、刷新后原配对恢复和继续写入均已验证，原图片版本保留。配套自动化包含后端 118 项、独立 PostgreSQL 74 项、Web 集成 94 项及刷新修复相关 77 项、MCP 15 项。测试集有重叠，不相加为总数。

公开包仅更新候选包的两份安装文档，运行文件与 DEV 已验证候选包逐文件一致。本轮无收费模型调用。空槽上传竞态、确认期间外部版本变化、权限／租约变化、与原生 Agent 并用及真实长时断连仍保留扩展人工验收，不以常规链路结果代替；生产服务部署与客户验收另行完成。

---

Stable release with 48 tools: six new group/storyboard tools, plus group renaming through `canvas_rename_node`. Ordered members and nullable storyboard slots, revision-bound edits, same-ID replay and unknown-outcome recovery preserve existing media and connections. Group operations do not generate or spend credits.

Requires Node.js 22+, a local Bridge and the authorized signed-in browser on the same computer. Verify the versioned archive with its checksum before installing. Stop the old Bridge first, restart the MCP client/Bridge afterward, and retain the original private state directory and exact Origin derived from your canvas URL. GitHub tarball distribution; not an npm publication.

Matching Canvas Web/Service and enabled group flags are required; deployment is coordinated separately. Capability negotiation refuses unsupported operations. MCP remains disabled on collaboration B canvases, including new canvases using that protocol by default. No nested groups, content deletion, whole-group generation or group export is exposed.

Real DEV MCP/browser/service tests cover ordinary groups, storyboard ordering/null slots, conversion confirmation, receipt replay/recovery, stale revisions, and continued writes after refresh with the original pairing. Runtime files match the tested candidate; only installation documentation changed. No paid model calls were made. Extended concurrency, permission/lease changes, native Agent coexistence and real long-duration disconnect scenarios remain separate acceptance work; package publication does not establish production rollout or customer acceptance.
