---
title: "AI Testing Daily Brief - 2026-12-21"
date: "2026-12-21"
type: daily
category: ai-testing
tags: [AI-Testing, Agent-Testing, Security-Evaluation, Agent-Safety, SDLC, Formal-Verification, Release-Gate]
source:
  - https://www.perplexity.ai/en-GB/hub/blog/perplexity-guardian-1-decider-for-cybersecurity
  - https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8
  - https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
  - https://github.com/anthropics/rattle
  - https://github.com/anthropics/rattle/commits
  - https://github.com/perplexityai/numbat
status: published
summary: "Guardian 1 Decider公开面向Agent会话的概率检测及规则优化闭环；Hermes Agent新版公开调度改进及失败测试豁免；Anthropic补充AI原生SDLC落地指南；Rattle展示形式化验证研究方向。"
---
# AI Testing Daily Brief - 2026-12-21

## 1. 今日摘要
本期重点为Agent安全检测闭环、发布门禁和全生命周期质量工程。Perplexity Guardian 1 Decider提供概率式检测及批量离线筛查，内部实践将人工复核反馈用于规则更新。Hermes Agent v1.0.8改进事件调度，其发布说明同时公开五个Linux桌面E2E失败分片的自动豁免。Anthropic发布AI原生SDLC实施指南并公开Rattle形式化验证研究预览。建议优先研究未告警日志抽样审计及规则回归机制，而不是只降低已发现告警的误报。

## 2. 今日重点
### Guardian 1 Decider：从AI精筛走向规则自我改进
12月16日，模型及企业技术报告，新颖度5/5。[官方报告](https://www.perplexity.ai/en-GB/hub/blog/perplexity-guardian-1-decider-for-cybersecurity)。
在自有SecDetect评测上，新版AUPRC为0.9229，旧Decider v1.3为0.8736；限制FPR不超过1%时召回率34.4%对18.5%，限制FPR不超过5%时为75.1%对53.0%。结果是厂商自报，不代表金融敏感信息检测效果。
关注原因：即使整体PR曲线表现良好，严格控制误报时仍可能漏检大量真实风险。对测试开发的影响：应独立标注命中及未命中样本，按风险设置阈值，评价端到端召回。建议动作：从现有日志精筛测试集补充规则未命中样本，并建立独立留出集。

### Hermes Agent v1.0.8：发布成功不等于所有测试通过
版本说明标注12月19日，GitHub发布于12月20日，版本更新，新颖度5/5。[官方Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)。
新增定时任务错峰、Webhook事件排队等调度能力。发布页列出五个失败的Linux Desktop core E2E测试分片被自动豁免后发布；不据此推定实际用户缺陷、失败根因或安全影响。
关注原因：大量自动化修改及测试豁免需要可审计的质量决策。影响：测试计划要覆盖调度峰值、事件丢失/重复、恢复和发布豁免。建议：引入明确的禁止豁免场景、失败证据、批准人、有效期及后续复验；不照搬上游豁免策略。

### Anthropic：用端到端等待时间选择AI试点
12月17日，官方实施指南，新颖度4/5。[原文](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)。
指南建议统一目标、定位瓶颈、以一个团队开展改进。示例中一项20天变更有15天处于等待，评审等待7天；该数字是指南示例，不是企业平均值。
关注原因：编码提速不必然转化为发布提速。影响：智能测试平台应先识别测试设计、数据准备、环境等待、执行、复验和审批的真实瓶颈。建议选取最近10项变更，记录各阶段时间和质量结果，再确定AI试点。

## 3. 行业新闻
|主题|主体/事件类型|发布时间|摘要及影响|来源|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|---|---|
|Guardian 1 Decider|Perplexity/模型发布|12-16|概率风险筛查及规则反馈；适合研究检测误报漏报联合优化|[官方](https://www.perplexity.ai/en-GB/hub/blog/perplexity-guardian-1-decider-for-cybersecurity)|高|未核验|是|5|
|Hermes v1.0.8|Nous Research/版本发布|12-19说明，12-20发布页|错峰与事件排队；五个失败测试分片获豁免，需关注发布门禁|[Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)|高|未核验|是|5|
|AI-native SDLC指南|Anthropic/技术指南|12-17|按瓶颈选择单团队试点，评价全流程交付收益|[官方](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)|高|未核验|是|4|
|Rattle|Anthropic/研究代码首次公开|12-17初始提交|Rust风格语言将契约转为证明义务，探索机器可验证软件|[仓库](https://github.com/anthropics/rattle)、[提交记录](https://github.com/anthropics/rattle/commits)|中高|未核验|选读|5|

Rattle为研究预览，不维护、不接受贡献，未经安全审计；源码到中间表示的前端翻译仍属于可信假设，不能视为整个开发流程无条件正确。今日暂无更多高价值新增；未将旧模型发布或昨天已报道事件作为新资讯。

## 4. 产品更新
|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|Guardian 1 Decider|模型和Batch API支持|概率分数、离线高吞吐筛查|阈值、校准、误报漏报及批任务回归|
|Hermes Agent v1.0.8|任务调度|错峰启动、Webhook事件排队|峰值、队列、重复触发及恢复|
Rattle是研究代码，不是生产产品GA。暂无符合本期门槛的新Browser Agent或独立MCP Server发布。

## 5. Agent Ecosystem
Hermes类事件驱动Agent建议测试：不同任务同时触发、同一事件重复投递、队列满、任务失败重试、进程重启、权限失效和旧事件过期。Rattle的requires/ensures契约思想可用于业务断言设计，但形式化证明只覆盖已定义性质与假设，不代替环境、需求、集成及用户验收。没有足够核验依据的新测试Skill不纳入正文。

## 6. 开源推荐
[Numbat](https://github.com/perplexityai/numbat)：约1.2k Stars（12月21日网页舍入值），Apache-2.0，推荐4.5/5（研究参考）。支持统一Agent事件、CEL规则、本地检测、历史记录重建和部分宿主上的可选阻断。默认仅监控，覆盖随宿主及采集方式而异；脱敏后仍可能残留敏感数据。推荐研究事件模型、规则测试和证据结构，非今日新品。
[Rattle](https://github.com/anthropics/rattle)：约25.5k Stars（同日网页舍入值），Apache-2.0（子目录许可及NOTICE例外），研究推荐3.5/5。支持函数前后置契约和证明，适合技术储备而非内网生产部署。

## 7. 企业实践
Perplexity公开以Numbat规则实时检测、Gleaner及Guardian离线筛查、Agent复核与人工批准规则变更形成闭环；对命中和未命中会话均抽样。11月10日至12月3日扫描约11 billion输入tokens、超过25万会话；225个规则PR获批准并合并；最嘈杂规则合并后次周告警量下降90%，新增规则发现的违规案例数增加5%（厂商自报，非全局误报下降90%，亦非独立估计的总体召回率）。可借鉴：规则检测、模型筛查、复核判定、规则变更和回归验收分离；不能让筛查模型自动修改生产规则。来源同Guardian官方报告。

## 8. 今日工具推荐
Numbat CLI：从[官方仓库](https://github.com/perplexityai/numbat)取得经审批的固定版本制品并校验哈希，在仅含合成会话的隔离测试账户执行：
    numbat --help
    numbat agents
    numbat rules list
    numbat rules test --help
    numbat scan --agent codex
最后一条仅在专用测试账户存在获准的合成Codex记录时执行；不默认安装Hook，不开启阻断或外部传输，不扫描真实员工会话。记录中仍可能含敏感字段。未实际运行。

## 9. 今日学习
AUPRC（精确率-召回率曲线下面积）：通过改变风险阈值，评价检测器在精确率和召回率之间的总体权衡。低风险发生率场景中，单看准确率容易掩盖漏报。AUPRC应结合数据集正例比例、固定FPR下的召回率及实际告警复核成本比较；分数较高不代表任一阈值都满足准入要求。不同业务类别应单独验证关键风险召回和阈值稳定性。

## 10. 趋势观察
未来三个月判断：企业Agent治理可能从单次模型精筛转向持续的规则、模型、人工审查和回归反馈闭环，发布质量将更加关注真实测试证据及豁免管理；属于工程判断而非厂商路线图。

## 11. 30分钟 Action
在隔离环境建立日志双向抽样审计试点。
- 0–5分钟：冻结规则版本、标签定义和关键风险不可漏检要求。
- 5–10分钟：取10条命中和10条未命中的合成日志，独立标注真实风险。
- 10–20分钟：执行现有规则及模型筛查，保存得分/二元判定与证据。
- 20–25分钟：统计TP、FP、FN、TN，识别误报和漏检；分层抽样结果不能直接估算生产流行率。
- 25–30分钟：整理规则修改候选并建立留出回归清单；未经复验不发布。
验收：合成样本包含明确的漏检及误报；各案例有独立标签、版本、审查记录，未实际运行不得标记通过。

## 12. 值得跟进
P0：[Guardian技术报告](https://www.perplexity.ai/en-GB/hub/blog/perplexity-guardian-1-decider-for-cybersecurity)、[Numbat源码](https://github.com/perplexityai/numbat)、[Hermes Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)；P1：[AI-native SDLC](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)、[Rattle](https://github.com/anthropics/rattle)。本期无符合全部门槛的新论文。建议自建Prompt：给出规则未命中风险的证据和不确定性，不直接修改规则；Skill：规则变化双向回归审计；MCP：只读规则版本与审查结果查询，禁止未审批写入。知识图谱节点：DetectionRule、RuleVersion、DetectionEvidence、ReviewVerdict、ThresholdPolicy、ReleaseWaiver、VerificationContract。持续观察Guardian独立复现、Hermes后续复验及Rattle可信边界。

## 13. 我的备注
### 日志脱敏检测平台：从减少误报到同时发现漏检
现有规则扫描→AI精筛主要处理已命中候选。若模型仅看到候选，则无法发现规则扫描本身漏掉的风险。建议增加受控的未命中日志抽样支路，按数据类型、服务、规则覆盖及风险等级抽取合成或获准脱敏记录；模型提出疑似缺口，人工核验后才形成规则变更；以独立留出集评价新旧版本。对于资源有限的内网，先使用现有二元分类能力，不依赖外部概率模型，也不要将模型自述置信度当作校准概率。

|建设方向|建议|
|---|---|
|金融测试|将关键业务风险漏检和普通误报分别设门槛|
|智能测试平台|统一风险样本、证据、规则版本、复验和豁免记录|
|Browser Agent|对事件触发、重复操作及恢复设置独立断言|
|MCP Server准入|记录组件变更、失败项及不可豁免安全门禁|
|安全日志审查|增加未命中抽样、风险分级及规则反馈|
|测试计划先行|执行前冻结业务断言、数据集、发布门槛及证据要求|

对于项目知识库，建议将规则证据、缺陷反例、测试用例与版本化的业务契约关联；Rattle仅提供契约思想参考，不建议迁移现有Java体系。对于测试经理助手，先测量任务执行各阶段的耗时与失败，再选择优化点，不追加无必要的模型调用。

## 归档备注
已读取12月14—20日连续7篇归档和36项主题索引（最后报告日仍为7月15日）；以实际日报为去重主依据。WayToAGI状态success、fetched_at为2026-12-20 13:04:39 +08:00，未满48小时，已读取缓存；SDLC线索已回到官方原文。先检索近24小时后扩至7天，入选4项，均为近期新增或公开技术内容；SDLC此前只作为未入选线索记录，本期首次进入正文。新闻热度未独立核验，新颖度及推荐指数为编辑判断。厂商评测未独立复现，推荐工具未运行，实践为建议方案。未修改主题索引或其他文件。
