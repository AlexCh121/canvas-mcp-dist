# 无限画布 MCP 0.1.14 候选版安装说明

本版把本地 0.1.13 实现同步到公开分发仓库，包含公开 0.1.10 之后的生成回执／恢复修复、空语音节点、视频声音配置和完整的生成前语音设置。0.1.14 是新的不可变分发制品，不覆盖任何已有私有 0.1.13 安装包。公开稳定默认版本仍以仓库 `latest.json` 为准，本候选版不切换该入口。

## 安装与升级

需要 Node.js 22+、本地 Codex CLI，以及同一台电脑上已登录且有权限的画布浏览器。下载本候选版 Release 或仓库中的 `qorigin-canvas-mcp-0.1.14.tgz` 和 `SHA256SUMS-0.1.14`；本包没有发布到 npm。

升级前停止旧 Bridge，保留原私有状态目录、已授权上传目录及实际画布网址的准确 Origin。安装后重启或重载 MCP 客户端，并重启 Bridge；仅重连旧进程不会加载新工具。

```bash
CANVAS_URL='PASTE_YOUR_CANVAS_URL_HERE'
CANVAS_ORIGIN="$(node -p 'new URL(process.argv[1]).origin' "$CANVAS_URL")"
shasum -a 256 -c SHA256SUMS-0.1.14
npm install -g ./qorigin-canvas-mcp-0.1.14.tgz
codex mcp add huihui-canvas -- qorigin-canvas-mcp mcp
QORIGIN_CANVAS_ORIGINS="$CANVAS_ORIGIN" qorigin-canvas-mcp serve
```

已有同名注册时更新原注册，不重复添加。保持 Bridge 运行，沿用仍有效的配对；确需重新配对时，在画布“助手 → Codex”输入一次性配对码。先调用 `canvas_list_connections`，再用 `canvas_select_connection` 明确选中目标连接。原来配置过 `QORIGIN_CANVAS_MCP_HOME` 时继续沿用；Origin 不使用通配符。上传素材需单独确认目录，再通过 `serve --upload-root /absolute/path/to/materials` 开放。

## 能力与配套要求

- 本包提供 52 个工具。重载后确认发现 `canvas_create_audio_node`、`canvas_get_audio_configuration`、`canvas_list_audio_voices`、`canvas_configure_audio_node`。
- 先查询当前团队可用的生成选项，再选择实际模型标识。创建音频节点只创建空语音节点，不生成、不消费积分，需要当前有可用且获授权的默认 speech 模型。
- 完整音频配置需要 Web 和 Canvas Service 同时提供 `audio_configuration_v2`，不支持时明确拒绝。可查询已有可选音色、按 revision 与 Unicode 码点分页读正文，并保存模型、正文、音色、格式、语速、音量、音调、情绪。省略字段按既有模型依赖规则保留或校验重置。本版不新增音频生成、声音设计或音色克隆。
- 视频 `generateAudio` 服从当前模型的声音与输入限制；省略时保留，不代表每个视频模型都有声音开关。
- 结果不明时查询原 operationId，不新建付费提交。提交受理、生成完成与媒体持久化是不同状态，分别核验。
- 图计划与分组先查询 `canvas_get_mcp_capabilities`；分组仍按 Bridge／Web／Service 能力交集和服务开关开放。协作 B 的 MCP 可用性依赖已部署的配套 Web／Service，安装本包不能单独启用。

## 验证边界

底层 0.1.13 已有真实 DEV 完整音频配置保存、权威读回和刷新恢复的历史记录；不把该记录冒称本候选压缩包、全部账号／模型、生产部署、收费生成、长期断连或全部权限／并发场景的新验收。本次分发检查详见 [发布说明](RELEASE-NOTES.md)。

本次更新不部署前后端、不迁移数据库、不发起付费模型请求，不提供无人值守运行。浏览器需保持在线；断连先用原 connectionId 诊断，只有确认授权过期才重新配对。原有上传限制、操作 ID、报价和画布付费确认规则不变。
