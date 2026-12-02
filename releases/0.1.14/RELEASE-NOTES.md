# Infinite Canvas MCP 0.1.14 / 无限画布 MCP 0.1.14

候选分发版；公开稳定默认安装入口保持 0.1.10。本 PR 合并后由现有 Actions 创建 0.1.14 预发布，不直接转正，不部署服务。

## 相对公开 0.1.10 的变化

- 包含 0.1.11 的生成权威回执对账与恢复修复，以及非 group 服务能力保留；不明状态不允许重新付费提交。
- 包含 0.1.12 的空 speech 音频节点、音频模型选择与视频可选声音参数。
- 包含 0.1.13 的现有音色查询、完整音频设置读取与保存：模型、正文、音色、格式、语速、音量、音调、情绪；共 52 个实际 MCP 工具。
- 本次不新增业务行为。0.1.14 用于重新构建、对齐 MCP 握手版本、补齐公开双语安装说明和 schema，不覆盖此前私有 0.1.13 或公开旧版本的制品。

## 来源与验证

运行源码来自 `qoriginai/tano-canvas` 的已提交 `canvas-agent` 目录；精确来源提交见本目录 `PROVENANCE.json`。原工作区及其他未提交内容不参与打包。

底层 0.1.13 的已有 DEV 记录包含真实 stdio→Bridge→浏览器→服务保存完整音频设置、权威读回和刷新后原连接恢复；并发部分仅有一条 NODE_BUSY 和一条 committed 的有限证据，测试 runner 的历史失败和 resolve 路径未验证不能写成全量通过。历史结果不代替本制品或生产验收。

本次对隔离构建的安装包核验 SHA256、可安装性、实际 stdio 工具发现与版本、52 工具 schema 一致性和发布清单。最终实际检查结果记录于 PR。未执行新的线上业务／外观验证、付费模型请求、故障注入、长期后台／休眠或全量 E2E。

## 升级与限制

升级前停止旧 Bridge；安装后重启 MCP 客户端和 Bridge，保留原私有目录、授权上传目录及用户实际画布 URL 的准确 Origin。需要 Node.js 22+，通过压缩包分发，未发布到 npm。

新增能力需要配套 Canvas Web／Service；完整音频配置要求双方 `audio_configuration_v2`。分组写入依赖现有能力交集与开关；协作 B 支持以部署能力为准，不因本包升级自动开启。不新增音频生成、音色设计或克隆，不更改付费确认和权限边界。安装包发布不是生产服务部署或客户验收。

---

Prerelease distribution refresh of the committed local 0.1.13 implementation. Includes authoritative generation receipts/recovery, empty speech nodes, video sound settings, existing voice lookup and complete pre-generation speech settings (52 tools). Version 0.1.14 provides a new immutable archive, aligned MCP handshake metadata, schema and bilingual public guidance; existing archives are untouched. The stable default remains 0.1.10.

Matching Web/Service capabilities are required. Audio settings require `audio_configuration_v2` on both sides; group writes and collaboration-B availability depend on deployed capabilities/flags. No audio generation, voice design/cloning, server deployment, database migration or paid request is included. Historical limited DEV evidence is not a fresh production or full-regression acceptance. Preserve private state and exact Origin; restart the Bridge and MCP client after upgrading. See the PR for actual package-validation results.
