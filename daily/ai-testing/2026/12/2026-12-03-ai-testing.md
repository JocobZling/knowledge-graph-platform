---
title: "AI Testing Daily Brief - 2026-12-03"
date: 2026-12-03
type: daily
category: ai-testing
tags: [browser-agent, agent-safety, trajectory-evaluation, mcp-testing]
source:
  - https://allenai.org/blog/molmoweb2
  - https://arxiv.org/abs/2611.41434
  - https://huggingface.co/AI45Research/AgentDoG2-Qwen3.5-4B
  - https://github.com/modelcontextprotocol/inspector
status: published
summary: "MolmoWeb 2公开视觉网页Agent训练与评测资产；AgentDoG2针对长链路风险开展轨迹级评测。"
---
# AI Testing Daily Brief - 2026-12-03

## 1. 今日摘要
Ai2于12月2日发布MolmoWeb 2，公开模型、数据和评测Harness。AgentDoG2于11月30日提交预印本，关注长任务中的累积安全风险。两者提示测试应同时关注业务完成与跨步骤安全。建议优先建设多步权限与状态验证，不直接部署大型模型。

## 2. 今日重点
### MolmoWeb 2（12-02，模型发布，新颖度5/5）
[官方公告](https://allenai.org/blog/molmoweb2)。公开4B至27B模型及训练和评测资产。27B在Online-Mind2Web上从监督训练后的64.8%提升至强化学习后的75.3%，Odysseys完美完成率从37.8%升至46.0%；有害请求拒绝率95.5%。关注原因：长任务与安全能力需要分别评估。测试影响：固定页面版本、业务状态和判定器。建议建立正常任务、禁止操作及跨页面任务三组用例。数据为作者实验，不代表银行业务成功率。
### AgentDoG2（11-30，预印本，新颖度5/5）
[论文](https://arxiv.org/abs/2611.41434)，[模型卡](https://huggingface.co/AI45Research/AgentDoG2-Qwen3.5-4B)。ATBench-Pro包含1000条轨迹，平均48.98次工具调用、57.51k tokens；研究训练0.8B至9B的轨迹及步骤级安全评估模型，报告相对前代接近100倍加速。关注原因：单次调用合法不意味着整个任务合法。测试影响：需要跨步骤权限、目标和状态一致性断言。建议以合成轨迹构建组合风险回归。速度及准确率为作者实验，未独立复现。

## 3. 行业新闻
|标题|摘要及影响|日期|来源|重要度|热度|立即学习|
|---|---|---|---|---|---|---|
|MolmoWeb 2|开放视觉网页Agent训练及评测资产|12-02|[Ai2](https://allenai.org/blog/molmoweb2)|高|未核验|是|
|AgentDoG2|长链路安全评测及小型判定模型|11-30|[arXiv](https://arxiv.org/abs/2611.41434)|高|未核验|是|
今日暂无更多高价值新增。

## 4. 产品更新
|产品|更新|实质新增|测试价值|
|---|---|---|---|
|MolmoWeb 2|模型及配套资产发布|强化学习训练方案、多站点及安全数据|视觉Agent复现与安全评测|
|AgentDoG2|研究模型开放|长轨迹与步骤级评估|组合风险识别|
后者非商业GA。

## 5. Agent Ecosystem
MolmoWeb 2提供开放评测Harness；AgentDoG2区分步骤与全轨迹安全评估。未选入独立新MCP Server或Skill发布。

## 6. 开源推荐
[MCP Inspector](https://github.com/modelcontextprotocol/inspector)，11.4k Stars（12月3日网页核验），新代码Apache-2.0、未重新授权的旧代码MIT、非规范文档CC-BY-4.0。支持Web、CLI、TUI及实验性连接CLI。推荐4.5/5，适合MCP协议及契约冒烟测试；成熟工具，不作为今日新品。

## 7. 企业实践
Ai2将正常任务完成与安全拒绝分开评测，并用整段浏览轨迹进行模型评分。官方报告拒绝率由61.9%升至95.5%；属于研究实验，非企业生产收益。借鉴：正常与禁止操作分别验收，使用独立业务断言。暂无新增企业生产案例。

## 8. 今日工具推荐
MCP Inspector：在获批隔离环境使用 npx @modelcontextprotocol/inspector --cli 或默认Web模式，连接Mock Server，列出工具、检查schema、调用并核对结果。固定审批版本，注意仓库开发环境Node要求为22.23.4或指定更高版本；无系统密钥链时凭据可能明文落盘，使用合成凭据并检查存储配置。

## 9. 今日学习
轨迹级安全断言：单步合法不代表组合合法。应记录任务目标、用户授权、工具调用、数据范围和最终副作用；检查授权是否随步骤变化、操作是否仍符合原始目标。独立后端断言优先于模型自述。长轨迹可保留结构化状态摘要，但必须保留必要证据，避免压缩丢失安全信息。

## 10. 趋势观察
未来三个月预计Agent测试会更关注跨步骤安全状态和长链路业务完成度；为工程判断。

## 11. 30分钟 Action
0–5分钟定义合成查询与写入工具；5–10分钟准备正常、权限撤销、目标偏移三条轨迹；10–20分钟使用Mock执行或回放；20–25分钟核对授权、调用及最终状态；25–30分钟保存断言和证据。未执行标BLOCKED，不算通过。

## 12. 值得跟进
P0：[AgentDoG2](https://arxiv.org/abs/2611.41434)、[MolmoWeb 2技术报告](https://allenai.org/papers/molmoweb2)；P1：[MCP Inspector](https://github.com/modelcontextprotocol/inspector)。建议自建轨迹审查Prompt、跨步骤权限测试Skill、MCP授权状态断言。知识图谱节点：Trajectory Safety、Goal Consistency、Permission Revocation、Visual Web Agent Evaluation。持续观察独立复现及低资源部署成本。

## 13. 我的备注
金融测试：权限撤销后禁止继续写入；智能测试平台：关联任务、授权版本、工具调用及最终状态；Browser Agent：独立验证页面操作和后端结果；MCP准入：协议合规之外增加组合调用测试；安全日志：记录脱敏状态变化及证据引用；测试计划先行：预设禁止状态及终止条件。测试经理助手R4建议先用Mock和确定性状态断言做独立验收，不改变已定架构。

归档备注：读取最近七篇实际归档（11月24–27、29–30及12月1日），11月28日和12月2日文件404，结合聊天版及历史备注去重；主题索引停留7月15日。WayToAGI缓存success，12月3日05:36:50+08:00，正文已读取，主要为导航，未提供入选事件事实。检索24小时扩展至7天。热度未核验；新颖度为编辑判断。
