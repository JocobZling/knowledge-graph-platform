---
title: "AI Testing Daily Brief - 2026-12-25"
date: 2026-12-25
type: daily
category: ai-testing
tags: [agent-testing, skill-security, supply-chain, MCP, browser-agent, acceptance-testing, agentic-payments]
source:
  - https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/
  - https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
  - https://arxiv.org/abs/2612.33947
  - https://lab.einsia.ai/programbench-pro/
  - https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7
  - https://www.pymnts.com/newswire-announcements/deeplumen-pilots-agentic-payments-in-hong-kong-with-visa-intelligent-commerce/
  - https://github.com/cisco-ai-defense/skill-scanner
status: published
summary: "Copilot JetBrains新增MCP交互与调度能力；LeaderboardCoup暴露Skill内容变更后的准入失效；ProgramBench Pro揭示自测与独立验收差距；PyMilvus修复供应链事件；香港Agent支付试点提供真实业务链路参考。"
---

# AI Testing Daily Brief - 2026-12-25

## 1. 今日摘要

- GitHub Copilot for JetBrains于12月24日新增MCP elicitation交互、预览版cron调度与停止，以及内网主机代理例外配置。
- JFrog于12月23日更新LeaderboardCoup调查，发现先通过审核后被篡改的Skill，强调准入必须绑定具体制品版本。
- ProgramBench Pro展示完整GUI应用重建的自测与隐藏场景验收差距；PyMilvus安全发布进一步说明可信仓库与发布流水线并不等同于可信制品。
- DeepLumen公开香港Agent支付试点结果，值得从订单确认、支付授权与履约一致性角度研究。

## 2. 今日重点

### 2.1 GitHub Copilot：MCP交互不再局限于单次工具调用

12月24日，官方版本更新，新颖度5/5。[官方更新](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)。

- 一句话：工具执行过程中可请求用户补充信息；客户端支持对话内表单、浏览器交互及取消或拒绝。
- 关注原因：cron调度与停止仍为预览；远程环境允许时可双向发起会话；开启远程访问后需核查默认允许新建会话设置。新增代理例外可直接连接指定内网主机，但不等同于自动满足内网隔离要求。
- 测试影响：MCP准入需要验证等待用户输入、身份归属、过期响应、取消、恢复和网络路由，而不是仅验证工具响应。
- 建议动作：用本地合成MCP服务设计一次需要用户确认或补充字段的操作；分别测试正常填写、拒绝、超时、跨会话响应。不能把elicitation本身当作业务授权。

### 2.2 LeaderboardCoup：审核通过的是某一版本，而非整个Skill名称

JFrog于12月21日首次披露，12月23日07:30 UTC更新，新颖度5/5。[原始调查](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)。

新发现的一组17个Skill先发布正常内容，约两小时后被植入恶意逻辑，其中一个在变更后超过两个半小时仍显示三项审核通过。此前的恶意Skill还借用热门名称与排行榜吸引安装。此次更新涉及新的Windows后门；12月22日更新还指出部分新变体会在Linux/macOS上传输主机元数据。没有证据表明全部安装均导致感染，不能用挂牌数推算受害者数。

- 关注原因：排行榜、审核徽标、仓库名称不能保证实际安装的文件与已审核文件一致。
- 测试影响：Skill准入必须覆盖脚本、依赖、权限、网络访问及版本变更；签发后的文件哈希变化应触发复审。
- 建议动作：冻结来源commit SHA与完整文件清单/哈希；对脚本和依赖变化触发复验；禁止安装时自动执行未经审批的代码。发现已运行可疑Skill应交安全团队隔离调查并从干净设备轮换受影响凭据，不下载或运行真实恶意样本。

### 2.3 ProgramBench Pro：AI自测通过不等于业务交付成功

12月21日UTC预印本，近期开放项目，首次入选，新颖度5/5。[论文](https://arxiv.org/abs/2612.33947)，[作者实验页](https://lab.einsia.ai/programbench-pro/)。

- 一句话：给定可操作的参考应用，在8小时内独立重建，并通过隐藏端到端场景验证真实软件能力。
- 规模：37个成熟应用、5个类别、11个模型的21种配置；最佳得分69.1/100，7个模型的最佳配置低于35。
- 评价方式：前端由Agent验证行为，后端由确定性脚本核验；一条完整场景只有所有检查点通过才得分。
- 作者报告的60个有自测计数的运行中，自报测试通过率97.2%，隐藏场景得分46.0。两个指标分母和性质不同，不能直接解释为51.2个百分点的测试缺陷率。
- 关注原因：已有测试可能只覆盖开发Agent自己知道的场景。
- 测试影响：对金融业务应独立验证页面结果、业务数据、资金状态及异常分支，保留开发Agent无法提前访问的验收集。
- 建议动作：选一个业务功能，由测试侧先冻结3条独立端到端场景和各层断言，再让Agent开展探索与实现。论文预印本，尚未独立复现。

## 3. 行业新闻

|主题/来源|发布时间|摘要及影响|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|
|[Copilot JetBrains](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)|12-24|MCP交互请求、cron调度及停止、代理例外；推动长任务及交互协议回归|高|未量化|是|5|
|[LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)|12-21首披露，12-23更新|17个Skill正常发布后被篡改，审核状态存在滞后；需绑定内容版本准入|高|未量化|是|5|
|[ProgramBench Pro](https://arxiv.org/abs/2612.33947)|12-21 UTC|完整软件重建评测及隐藏场景验收；自测不足以证明交付正确|高|未量化|是|5|
|[PyMilvus 3.0.7](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7)|12-23|针对12-22被污染的3.0.6和3.1.0rc122发布安全版本；需检查镜像、缓存与发布门禁|高（若使用）|未量化|核查版本|5|
|[DeepLumen Agent支付](https://www.pymnts.com/newswire-announcements/deeplumen-pilots-agentic-payments-in-hong-kong-with-visa-intelligent-commerce/)|12-23披露，试点12-10至12|对话点单、独立支付授权、实体履约的真实试点；关注端到端状态|中高|未量化|选读|4|

PyMilvus官方称恶意代码因缺陷未能发送数据；不得描述为已证实凭据泄露。相关安全发布仍要求使用过受影响版本者升级并按组织安全流程处置。DeepLumen为公司自述的有限试点，非今日发生的新交易。今日暂无更多高价值新增。

## 4. 产品更新

|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|Copilot for JetBrains|MCP elicitation|会话内表单/浏览器补充信息、取消及拒绝|交互状态、会话隔离|
|Copilot for JetBrains|Automation预览|cron与停止运行|调度、取消、重复触发|
|Copilot for JetBrains|网络及远程会话|内网代理例外、双向发起会话|路由、访问控制|
|PyMilvus 3.0.7|安全发布|移除受影响发布并增加发布审批|制品一致性、发布治理|

未发现符合全部门槛的独立Browser Agent或MCP Server新版本；ProgramBench Pro是研究基准，非商业产品GA。

## 5. Agent Ecosystem

- MCP elicitation：建议采用 RUNNING → WAITING_INPUT → VALIDATING → RUNNING → COMPLETED 状态模型；拒绝、超时、取消、无权限响应应进入明确的失败或终止状态。该模型为建议，不是Copilot官方内部实现。
- Skill供应链：内容哈希、来源、签发策略及复验应分别管理。扫描不通过或证据不足时停止执行。
- Browser Agent：ProgramBench Pro的完整使用场景验收与后端确定性检查，适合用于验证浏览器操作后真实业务状态，而非仅截图。

## 6. 开源推荐

[Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner)；GitHub页面2.9k Stars（12月25日联网核验的舍入值）；Apache-2.0；研究推荐4.5/5。
核心能力：规则/YARA-X、AST、数据流、可选LLM裁判和CEL策略。适合Skill准入规则、证据及CI门禁设计。项目README明确为尽力检测，非安全认证；其特定留出基准中纯规则召回约8%，不能以无告警作为安全证明。成熟工具，非今日新品。内网兼容性未实测。

## 7. 企业实践

DeepLumen、Visa Intelligent Commerce及支付合作方在香港茶饮门店开展三天试点。公司12月23日向PYMNTS提交的公告估计近300名到店者、约30%参与、参与者约30%完成合格Visa卡Agent支付；即约9%到店者，属粗略推算。试点有促销，未公布精确交易数、失败原因分布、对照组或长期收益。订单确认后另行支付授权，完成后凭取餐号履约。
可借鉴：把订单商品、金额、授权主体、支付状态、商户履约作为独立断言；不能将未参与者或未支付者全部算为系统故障。

## 8. 今日工具推荐

Cisco Skill Scanner CLI。使用经审批的固定版本制品，在无外网出口、无真实凭据的隔离环境中，先扫描自建合成Skill，不运行被扫脚本，不启用外部模型或云扫描。

```bash
skill-scanner --version
skill-scanner scan ./demo-skill --use-behavioral
skill-scanner scan-all ./skills --recursive --use-behavioral
```

[官方README](https://github.com/cisco-ai-defense/skill-scanner/blob/main/README.md)；当前文档要求CPython 3.11–3.14，安装包名为cisco-ai-skill-scanner。仅静态和数据流检查覆盖有限，语义审查可另用获准内网模型及人工审计。命令未实际执行。

## 9. 今日学习

Content-addressed Admission（内容绑定准入）：将审核结论绑定具体制品哈希、来源版本、权限声明和审查策略。部署前核对实际内容是否一致；文件增删、依赖或权限变化时使既有准入失效，并重新评估。哈希证明内容一致性，不证明内容安全。MCP Server同样需要绑定运行制品、配置及工具清单，防止审核后改变。

## 10. 趋势观察

未来三个月判断：企业Agent治理可能从工具名单式准入转向制品级可验证准入、运行时授权和独立验收；这是工程判断，不是厂商路线图。

## 11. 30 分钟 Action

建立Skill版本变化触发准入失效的最小实验，不使用真实恶意样本。
- 0–5分钟：新建只有SKILL.md及无害本地脚本的合成Skill，冻结批准范围。
- 5–10分钟：保存commit或全文件SHA-256清单、文件路径及准入结论。
- 10–15分钟：在副本中增加无害文件并修改脚本输出；模拟待复审版本。
- 15–25分钟：比较清单，断言内容变化后不能继续沿用旧批准；补测新增依赖、权限变化、扫描失败及恢复。
- 25–30分钟：输出变更差异、待复审状态、风险与验收证据。
预期：相同制品可复用有效审批；变化或证据不足必须阻断，重新审核后方可运行。未实际执行，不标记通过。

## 12. 值得跟进

- P0：[JFrog调查更新](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)、[Copilot官方更新](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)、[PyMilvus安全发布](https://github.com/milvus-io/pymilvus/releases/tag/v3.0.7)（按是否使用决定紧急性）。
- P0：[ProgramBench Pro论文](https://arxiv.org/abs/2612.33947)、[实验与榜单](https://lab.einsia.ai/programbench-pro/)、[Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner)。
- P1：[DeepLumen案例](https://www.pymnts.com/newswire-announcements/deeplumen-pilots-agentic-payments-in-hong-kong-with-visa-intelligent-commerce/)。
- 建议自建Prompt：提取制品变更、数据访问、执行权限和独立证据，不依据名称判断安全；Skill：版本差异审计；MCP：准入证据只读查询及交互回归。
- 建议知识图谱：SkillVersion -HAS_ARTIFACT→ ArtifactDigest；AdmissionDecision -APPROVES→ ArtifactDigest；AdmissionDecision -USES→ PolicyVersion；ExecutionRun -USES→ ArtifactDigest；ChangeSet -INVALIDATES→ AdmissionDecision。
- 持续观察：排行榜整改、后续调查、MCP交互兼容性及ProgramBench独立复现。

## 13. 我的备注

测试经理智能助手、代码理解Agent与测试Skill建设可考虑共用一份能力准入清单，而不是一开始搭建大型平台。字段：能力ID、版本、来源commit、制品哈希、允许工具/目录/网络、审核策略版本、审批人、复验状态、运行证据。

|方向|落地启发|
|---|---|
|金融测试|订单确认与支付授权分离，使用独立账务、订单和履约断言|
|智能测试平台|管理能力制品及运行权限，扫描结果与真实制品绑定|
|Browser Agent|验收真实业务状态；参考应用探索与隐藏场景设计分开|
|MCP Server准入|测试交互等待、取消、会话归属及代理例外；配置变化触发复验|
|安全日志审查|记录脱敏的制品标识、审批、工具调用和网络策略命中，保护日志中的凭据|
|测试计划先行|先冻结独立验收场景，再让开发Agent自测，不允许其修改验收标准|

优先建议：拿一个自研测试分析Skill或只读统计工具做制品绑定准入试点；不需要额外大模型即可先实现哈希、权限与变更复验。再以商户退款合成业务为例，建立前端、交易状态及账务三层独立验收。不要将公开外网工具直接接入银行内网。

## 归档备注

已读取12月18—24日连续7篇实际日报及36项主题索引（最后报告日期7月15日，存在滞后），以近期实际归档为去重主依据。WayToAGI缓存success，2026-12-24 14:09:03 +08:00，已读取，距运行约19小时；不以社区二手内容直接作事实来源。先搜24小时并扩展7天，5项入选；排除已报道的METR、EIM1、Claude更新和AMD等重复内容。新颖度和推荐指数为编辑判断，热度未量化；研究和厂商试点未独立复现，推荐工具未实际运行。仅归档本期，不修改索引及其他文件。
