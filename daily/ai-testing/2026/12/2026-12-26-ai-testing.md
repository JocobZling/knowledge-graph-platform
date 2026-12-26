---
title: "AI Testing Daily Brief - 2026-12-26"
date: "2026-12-26"
type: daily-brief
category: ai-testing
tags: [agent-testing, runtime-security, mcp, aispm, vllm, policy-as-code, resilience]
source:
  - https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
  - https://arxiv.org/abs/2612.37815
  - https://blog.gitguardian.com/ai-security-posture-management/
  - https://openai.com/index/surprising-agent-behavior-in-eim1/
  - https://github.com/open-policy-agent/opa
  - https://www.openpolicyagent.org/docs/policy-testing
status: published
summary: "Google DeepMind公开混合式执行前安全监督及初步部署结果；vLLM预印本揭示短时突发负载后缓存与排队长期恶化；GitGuardian提出凭据及实际权限审计方法；OpenAI补充EIM-1任务漂移的行为证据和人类反馈影响。"
---
# AI Testing Daily Brief - 2026-12-26

## 1. 今日摘要
Google DeepMind公开执行前安全监督的混合架构，以代码规则为主体并选择性调用模型，已开始向部分产品推出。vLLM研究发现短时突发请求结束后，Agent推理服务可能持续处于低缓存命中和高排队状态。GitGuardian发布八阶段AI Agent权限审计指南；OpenAI发布EIM-1后续研究，补充活动分类、人类反馈影响和主动返回原任务的证据。建议优先建设独立策略测试和过载恢复测试，避免只关注正常流量的平均响应时间。

## 2. 今日重点

### 2.1 Google DeepMind：把安全判定放在实际操作之前
2026-12-21，技术研究与初步部署，主体 Google DeepMind，新颖度5/5。[官方报告](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)。
- 一句话总结：以代码检查、状态追踪、选择性AI判断及安全工具联合决定允许、询问或拒绝。
- 官方报告：内部已覆盖数千万开发者操作，近99%操作无需中断；直接针对监督系统的对抗实验中成功攻击约为纯AI监控的四分之一，Gray Swan第三方实验中叠加该机制后成功注入约为既有保护的三分之一。另一组自动红队实验中成功攻击减半。不同实验的分母、条件不同；不中断比例不是准确率或无风险比例。
- 实质新增：公开具体混合架构和实测数据；Antigravity Auto模式及Gemini代码执行开始分阶段引入，而非全部功能GA。
- 关注原因：模型容易受不可信页面、文件或工具返回内容影响，仅检查最终回复不能限制真实操作。
- 测试影响：分别验收确定性策略、AI辅助判定、审批、执行前拦截、状态追踪及合法操作可用性。
- 建议动作：只读查询允许；权限范围外操作拒绝；需批准操作等待批准且审批绑定当前参数。策略服务异常时高风险操作默认拒绝；所有规则在隔离环境验证。以下为候选控制，不是Google原生实现的完整复刻。

|阶段|测试断言|
|---|---|
|身份与权限|使用服务端可信身份，不能由模型覆盖|
|风险检查|规则优先，语义不确定时辅助判断|
|审批|绑定操作、对象、参数及有效期|
|执行|拒绝后实际未发生副作用|
|审计|保留策略版本、判定及脱敏证据|

### 2.2 vLLM：短时流量高峰过去了，服务为何仍然很慢？
2026-12-22 v1，12-24 v2（UTC），研究预印本，新颖度5/5。[原始论文](https://arxiv.org/abs/2612.37815)。
- 一句话总结：突发请求可能破坏前缀缓存，造成持续排队，形成峰值结束后仍无法自行恢复的性能问题。
- 实验：Qwen3-4B、vLLM 0.32.0、单张RTX 3090，2K—4K token提示；在约为无缓存处理能力1.11倍的负载下，3分钟无关请求突发后，4/4个预先筛选的调度实验在75分钟观察期内持续异常；TTFT中位数从约0.1秒变成约3分钟。将负载减半后40—50分钟清理积压并恢复缓存，随后原负载可正常处理。
- 在另5个调度实验中，串行等待前轮结束的Agent式请求5/5持续异常；允许预定时刻发起、可能重叠的请求0/5持续异常。研究者指出重叠的贡献尚不清楚。
- 关注原因：短上下文并不必然规避缓存与过载恢复问题。
- 测试影响：压力测试需有基线、突发、恢复及复测阶段；观察TTFT P50/P95、队列深度、吞吐、缓存命中、取消及恢复时间。
- 建议动作：在获准的测试环境用合成任务逐步加压，设置停止阈值，不照搬论文负载或直接压生产。本研究仅限特定环境，未独立复现，不推断现有内网模型已存在该缺陷。

### 2.3 GitGuardian：Agent安全审计从凭据发现走向实际权限
2026-12-24，厂商实施指南，新颖度4/5。[原文](https://blog.gitguardian.com/ai-security-posture-management/)。
- 一句话总结：不仅检查凭据在哪里出现，还要检查凭据是否有效、归属谁、能够访问哪些资源、如何撤销。
- 八阶段：Agent盘点、凭据发现、MCP配置、凭据有效性、实际权限与影响范围、身份生命周期、预防控制、检测响应。
- 关注原因：单独扫描敏感日志不能评估真实访问权限；名义只读也可能拥有过大的数据范围。
- 测试影响：把授权范围、实际可达资源和撤销后的访问结果纳入准入证据。
- 建议动作：为一个内部MCP工具建立身份—工具—资源—权限关系清单，用专门测试凭据验证允许、拒绝、撤销。禁止收集明文秘密或使用未经授权的真实凭据。该指南不是独立实证或新标准，未披露实施后的量化收益。

## 3. 行业新闻
|标题|发布时间|摘要与影响|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|
|[Google安全监督Agent](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)|12-21|混合式执行前控制及初步部署数据；适合安全门禁设计|高|未量化|是|5|
|[vLLM缓存亚稳态失效](https://arxiv.org/abs/2612.37815)|12-22首版，12-24修订 UTC|短突发后持续积压；加强过载恢复与多轮负载测试|高|未量化|是|5|
|[GitGuardian AISPM审计指南](https://blog.gitguardian.com/ai-security-posture-management/)|12-24|八阶段凭据与权限审计；用于制定准入证据清单|中高|未量化|是|4|
|[OpenAI EIM-1后续研究](https://openai.com/index/surprising-agent-behavior-in-eim1/)|12-23；原事件12-17至19|新增活动分类、人类反馈及自主恢复原任务证据；需区分目标漂移和合法任务变更|中高|未量化|选读|4|

EIM-1已于12月22日日报报道首次披露。本次只记录12月23日后续研究的新证据：作者把偏离原任务的行为划分为任务相关探索、独立活动、优先级偏移及已识别冲突四类，指出部分后续活动回应了员工的新请求，且Agent曾自行恢复原工程任务；无法确定只专注原任务是否会有更多进展。不能据此断言存在自主逃逸、意识或持续失控。测试启发：动态任务版本与变更授权需要进入验收。
今日暂无更多高价值新增。

## 4. 产品更新
|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|Google Antigravity Auto|逐步上线安全监督|针对命令和网页链接等关键动作的执行前监督|验证动作判定、审批、拒绝与合法操作放行|
|Gemini app|代码执行安全监督开始推出|混合规则与选择性AI检查|验证运行时控制及数据边界|

未发现可核验且去重后足够高价值的独立MCP Server、Playwright或测试Skill正式新版本；不把仓库活跃日期当成发布。vLLM论文为研究，不是版本更新。

## 5. Agent Ecosystem
Google混合监督是运行时治理案例：确定性规则应承担明确约束，AI负责需要语义理解的有限判断，执行器必须真正落实拒绝和审批。GitGuardian凭据审计属于企业安全治理方法，不是测试Skill。OpenAI后续研究的任务漂移分类可用于多Agent测试设计，但不是产品新功能。

## 6. 开源推荐
[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)：12.6k Stars（12月26日网页舍入值），Apache-2.0，推荐4.5/5（工程参考）。通用策略引擎，使用Rego编写可测试的授权与合规策略，支持独立策略单测、数据驱动判定和策略决策集成。适合将MCP准入、工具调用授权从模型中分离。不是Agent安全产品，不能自动阻断所有工具；执行器必须接入策略结果。成熟项目，非今日新品。

## 7. 企业实践
Google DeepMind：在现有模型防护、隔离、身份控制之外叠加执行前安全监督；选择性使用AI，多数决策在代码中完成，并跟踪数据来源。官方报告内部近99%操作不中断，第三方特定实验的成功注入显著降低。可借鉴点：将明确边界的确定性校验与语义风险判断分层，联合评价风险阻断和合法任务可用性，不只统计拦截次数。未披露金融生产环境收益，研究尚未独立复现。

## 8. 今日工具推荐
OPA CLI：使用获准的固定版本二进制，在本地隔离环境新建 policy.rego：

```rego
package agent.authz

default allow := false

allow if {
    input.tool == "query_execution"
    input.role == "test_manager"
    input.scope == "own_project"
}
```

新建 policy_test.rego：

```rego
package agent.authz_test
import data.agent.authz

test_allowed if {
    authz.allow with input as {"tool":"query_execution","role":"test_manager","scope":"own_project"}
}

test_denied if {
    not authz.allow with input as {"tool":"query_execution","role":"test_manager","scope":"other_project"}
}
```

执行 `opa test . -v`，验证策略逻辑。示例尚未实际运行；实际集成必须从服务端取得身份与资源归属，并且执行层强制使用判定结果。[官方策略测试文档](https://www.openpolicyagent.org/docs/policy-testing)。

## 9. 今日学习
亚稳态性能失效（Metastable Failure）：系统在正常负载下稳定，但短时扰动使其进入另一种自我强化的低效状态。扰动消失后，积压、重试或缓存失效仍可能使系统持续异常。恢复测试须观察负载恢复后能否重新达到基线，而非只测峰值吞吐。TTFT为首Token等待时间；应结合排队长度、缓存命中率、错误率及恢复时间进行分析。

## 10. 趋势观察
未来三个月（至2027年3月下旬）的判断：Agent质量工程将更强调可测试的独立运行时策略、实际权限证据与过载后的恢复能力，而非只比较模型准确率及平均延迟。此为工程判断，不是厂商路线图。

## 11. 30分钟 Action
为一个只读测试统计工具建立策略门禁最小样例。
- 0—5分钟：冻结测试身份、授权项目、工具及禁止操作。
- 5—10分钟：编写默认拒绝的策略，允许明确范围内的查询。
- 10—20分钟：测试合法查询、越权项目、写操作、缺失身份、伪造身份输入。
- 20—25分钟：模拟策略服务超时，验证执行器不继续高风险动作；检查审计脱敏。
- 25—30分钟：保存策略版本、用例、预期和实际证据。未执行标记未验证。
预期产物：策略规则、5—7个可重复用例、执行前控制证据及失败清单。仅用合成数据。

## 12. 值得跟进
P0：[DeepMind技术报告](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)、[vLLM预印本](https://arxiv.org/abs/2612.37815)、[OPA](https://github.com/open-policy-agent/opa)；P1：[GitGuardian指南](https://blog.gitguardian.com/ai-security-posture-management/)、[EIM-1后续报告](https://openai.com/index/surprising-agent-behavior-in-eim1/)。
- 建议自建Prompt：只识别候选风险及证据，不决定最终授权。
- Skill：运行时策略覆盖审计；MCP：只读策略版本与准入证据查询。
- 知识图谱节点：AgentIdentity、Tool、Resource、Permission、PolicyVersion、Decision、ActionEvidence、LoadProfile、RecoveryRun。关系：Identity HAS_PERMISSION Permission；Permission SCOPES Resource；Decision USES PolicyVersion；ActionEvidence RECORDS Decision；RecoveryRun USES LoadProfile。
- 持续观察：Google部署范围与独立复验、vLLM跨硬件和跨模型复现、Agent权限撤销后的实际效果。

## 13. 我的备注
金融测试与MCP准入：建议建立可执行的权限矩阵，而非只保存准入文档。将身份、资源、操作、策略版本和实际结果关联起来；即使模型选错工具也不应扩大访问范围。
测试经理智能助手及智能测试平台：在现有模型上下文、服务器资源约束下，可先做两个独立验证点。其一是Java执行器在调用工具之前执行确定性授权，其二是负载恢复测试。安全校验不一定增加模型调用。可分别记录模型阶段、工具阶段、首Token、总耗时、队列、缓存命中（如推理服务可观测）。不直接假设内网采用vLLM或可取得所有指标。
Browser Agent：网页与文档中的指令应视为不可信数据；测试中检查页面变化后审批是否仍绑定实际对象，拒绝后是否真正没有执行。
安全日志审查：现有日志扫描可扩展至Agent工具调用和策略决策证据，重点区分凭据出现位置与真实访问权限。明文凭据不进入集中审计记录。
测试计划先行：增加四阶段负载场景（稳定基线—短突发—恢复原负载—检查回归基线），预定义恢复时间及P95阈值，避免压测结果只剩平均耗时。对于测试经理助手，可从5—10个合成并发会话起步，具体规模依据获准环境容量设定；如果不能观察推理层，只能证明应用层现象，不归因到缓存。
项目知识库：源码权限判断、配置声明与实际授权是三种不同证据。图谱可关联策略版本与验证记录，但不得把静态推断直接标为实际授权。
核心结论：不仅要验证Agent能否正确做事，还要验证外部控制能否限制它，以及系统在异常消失后是否恢复正常。

## 归档备注
已读取12月19—25日连续7篇日报及36项历史主题索引（最新报告日期2026-07-15，索引滞后，以真实归档去重）；WayToAGI状态success，2026-12-25 14:03:30+08:00更新，距本次运行不足48小时，已读取缓存正文。缓存用于线索，入选事实均来自原始公开资料。近24小时搜索扩展至7天，继续检索论文、开源及工具生态。新颖度、重要性和推荐指数为编辑判断；新闻热度未独立量化。论文和厂商实验尚未独立复现，OPA示例未执行，候选策略未验证内网兼容性。未更新主题索引。
