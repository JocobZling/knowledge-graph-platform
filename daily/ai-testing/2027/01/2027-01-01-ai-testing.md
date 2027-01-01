---
title: "AI Testing Daily Brief - 2027-01-01"
date: "2027-01-01"
type: daily
category: ai-testing
tags: [agent-testing, computer-use, SkyCUA, RealCodeBench, MCP, supply-chain, checkpoint, lifecycle-testing]
source:
  - https://arxiv.org/abs/2612.48821
  - https://github.com/Accio-org/SkyCUA
  - https://arxiv.org/html/2612.46964v1
  - https://pluto.security/blog/cvss-10-in-bytedance/
  - https://github.com/advisories/GHSA-p68p-fq8j-3639
  - https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1
  - https://github.com/langchain-ai/langgraph/pull/10351
status: published
summary: "SkyCUA公开双速GUI模型与评测代码；RealCodeBench用多轮动态需求和生命周期评分评价Coding Agent；UI-TARS既有漏洞新增真实利用证据，提示源码修复与发布制品需分别验收；LangGraph PostgreSQL检查点新增DeltaChannel历史裁剪支持。"
---

# AI Testing Daily Brief - 2027-01-01

北京时间2027年1月1日。主题：双速GUI执行、多轮需求保持、制品交付安全、检查点恢复。

## 1. 今日摘要
SkyCUA于12月30日提交论文、31日公开代码与模型，通过快慢路径减少GUI推理时间，但部分复杂视觉任务仍明显落后。小红书Dots Studio提出RealCodeBench，将真实多轮交互和动态需求引入Coding Agent评测。UI-TARS既有MCP漏洞在12月26日被VulnCheck列入其KEV，28日研究报告揭示源码与npm制品不一致；当前npm修复状态未能直接核验。LangGraph PostgreSQL检查点3.3.1支持含DeltaChannel的线程裁剪。今日建议先研究Browser Agent快慢执行分工及需求生命周期回归，不必立即更换模型。

## 2. 今日重点

### 2.1 SkyCUA：把每一次点击都交给完整推理，可能并不划算
事件：12-30 16:41 UTC论文，12-31代码与模型公开（作者仓库公告），新颖度5/5。主体：阿里巴巴Accio团队及合作高校。与12月27日MiniSkydive报道不同，这是新的训练型双速模型与评测实现，并非旧项目重复报道。
[论文](https://arxiv.org/html/2612.48821v1)；[代码及发布说明](https://github.com/Accio-org/SkyCUA)。

共享冻结骨干上，快路径使用训练后的动作预测机制直接产生动作，复杂步骤由慢路径推理并向快路径提供短计划。作者报告27B模型如下：

|基准|原生推理平均得分|SkyCUA平均得分|原生/新方案模型耗时|
|---|---:|---:|---|
|OSWorld-50|57.62%|65.62%|307.1/75.9秒|
|WebArena-282|54.26%|62.77%|134.0/32.8秒|
|ScaleWoB-162|77.78%|84.57%|35.74/8.23秒|
|WebGames-22|63.64%|54.55%|687.4/151.8秒|

两种模型规模在八组多步实验中六组得分提高；27B在WebGames得分降低9.09个百分点。Skydive-Arena Visual-3得分：Skydive 807.3、SkyCUA-9B 76.7、27B 45.0。不能据局部速度宣称全面超越Skydive。模型耗时不是端到端业务耗时；选定基准子集、硬件和模型限制外推，实验未独立复现。

关注原因：内网Browser Agent常有逐动作模型调用开销。影响：评价快路径覆盖率、慢路径触发准确性、错误动作率、端到端耗时与取消响应。建议动作：先在本地Mock表单比较逐字段调用与批量确定性执行，复杂联动交给模型；无需先训练新模型。

### 2.2 RealCodeBench：最终交付正确，不代表每一轮都可靠
事件：12-29 17:06 UTC预印本，主体小红书Dots Studio，新颖度5/5。[原始论文](https://arxiv.org/html/2612.46964v1)。
100个由记录的用户-Agent会话重建的多轮场景，9个Coding Agent配置均在Claude Code中评价。按每轮已披露且仍有效的要求打分；用户撤销的要求不继续判作失败。最佳配置GPT-6.2 Sol最终加权得分88.81/100，但全部要求都满足的场景仅22/100；各配置生命周期得分比最终得分低4.8–6.9分。两个指标分母及统计方式不同，不可把差值视为缺陷率。
生命周期评分示例：某一要求最终得100分，之前失败m次，则默认生命周期得分100/(1+m)。一次中间失败即为50分。该评分是返工代理指标，并非实测人工工时。模拟用户和验证Agent亦可能误判；论文尚在研究阶段，未独立复现，代码链接未核验可访问性。
关注原因：敏捷变更及多轮造数会话经常出现旧约束丢失。影响：需区分新增、修改、撤销、未改变的需求以及跨轮回归。建议：为商户造数Agent建立版本化需求清单，每轮独立验证当前有效规则，记录首次成功率、跨轮退化和人工纠正次数。

### 2.3 UI-TARS：源码修复并不证明安装制品安全
事件：2026-08-27首次CVE披露，12-26 VulnCheck KEV收录，12-28研究报告，12-30媒体跟进；本次实质新增是利用证据和发布差异调查，新颖度5/5。[原始研究](https://pluto.security/blog/cvss-10-in-bytedance/)；[CVE记录](https://github.com/advisories/GHSA-p68p-fq8j-3639)。
CVE-2026-81735涉及HTTP模式监听及认证不足，CVSS 10.0（报告口径）。研究人员指出7月1日源码修改了默认监听配置，但截至12月28日npm包仍分发旧实现，版本号未改变；另报告本地访问边界问题。VulnCheck KEV并非CISA KEV。未核验实际受害规模；下载量不等于感染数。
12月31日有二手信息称npm出现新版本，但本期无法直接读取npm元数据和制品，也没有确认补丁有效的官方证据，因此不将旧版仍是latest或新版已修复当作当前事实。
关注原因：部署的是制品而不是PR。影响：MCP准入需记录实际安装包哈希、依赖、运行配置、网络访问和身份控制。建议：若使用相关组件，暂停高风险HTTP能力并由安全团队核查实际安装制品与暴露历史，优先替换或隔离；仅在获准Mock环境进行无害回归，不下载运行涉事版本验证。

## 3. 行业新闻
|主题/主体/事件|日期|摘要及影响|来源|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|---:|
|SkyCUA/Accio/论文与开源|12-30/31|双速GUI操作与评测实现，速度和准确性需联合评价|[仓库](https://github.com/Accio-org/SkyCUA)|高|未量化|是|5|
|RealCodeBench/小红书/研究|12-29 UTC|多轮需求变更及中间回归评测|[论文](https://arxiv.org/html/2612.46964v1)|高|未量化|是|5|
|UI-TARS/VulnCheck、Pluto/安全事件更新|12-26/28|既有漏洞新增利用证据，安装制品需核验|[研究](https://pluto.security/blog/cvss-10-in-bytedance/)|高（若使用）|未量化|核查组件|5|
|LangGraph/检查点版本发布|12-29|Postgres裁剪支持DeltaChannel，需验证恢复和保留语义|[发布](https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1)|中高|未量化|选读|4|

今日暂无更多高价值新增。未重复纳入前七天已报道的Fidian、agentest、IronWallet、Hermes、PAWL及MiniSkydive。

## 4. 产品更新
|产品|更新|实质新增|测试价值|
|---|---|---|---|
|SkyCUA|12-31代码及模型公开|双速推理、训练及评测实现|可开展分路径性能与质量对照|
|langgraph-checkpoint-postgres 3.3.1|12-29|支持对含DeltaChannel的线程执行keep_latest裁剪|验证历史清理后最新状态、断点恢复和多线程隔离|

[LangGraph PR #10351](https://github.com/langchain-ai/langgraph/pull/10351)说明之前批次中含DeltaChannel线程会导致裁剪失败。此次为版本功能更新，不代表所有恢复场景均已验证。SkyCUA为研究发布而非商业GA；UI-TARS不列为确认修复版本。

## 5. Agent Ecosystem
- 双速GUI：低风险、明确操作走快速确定性路径；复杂业务语义、状态异常、目标变化走慢路径；关键提交统一走独立校验。SkyCUA训练实现与企业不训练模型的工程替代方案不同。
- Checkpoint生命周期：针对PostgreSQL历史裁剪，测试最新状态可重建、异常事务不产生半清理、线程隔离、裁剪后旧状态引用按约定处理。适用现有Agent持久化设计，并非建议直接迁移LangGraph。
- MCP制品治理：把来源Commit、依赖锁定、包哈希、部署配置及实际安全测试证据绑定到同一次发布。

## 6. 开源推荐
[SkyCUA](https://github.com/Accio-org/SkyCUA)：144 Stars（1月1日GitHub页面核验，动态值），代码Apache-2.0，研究推荐4.5/5。提供快速动作预测、复杂步骤推理、统一/分离推理服务及GUI评测代码。建议重点复用评测方法与快慢分工思想。模型和数据许可证应另查；需要GPU及依赖审批，未验证内网可部署性。

## 7. 企业实践
小红书Dots Studio：RealCodeBench将实际贡献者交互记录转化为100个多轮工程任务，评价需求变更、环境事件及中间交付。研究显示最高成功率22%，且所有配置生命周期评分低于最终评分。可借鉴真实失败会话转回归场景的方法，独立维护有效需求和证据。未披露生产部署或量化业务提效，不作生产收益推断。[论文](https://arxiv.org/html/2612.46964v1)。

## 8. 今日工具推荐
SkyCUA官方评测脚本（研究用途）。在已审批隔离Linux环境、完成GPU、模型、代码及依赖审查并启动本地服务后，按[README](https://github.com/Accio-org/SkyCUA)执行：
```bash
python tools/evaluate.py osworld_g /path/to/OSWorld-G --limit 3
python tools/evaluate_dynamic.py webarena "$ARENA" --output browser.jsonl
```
需要自备基准及环境；命令未运行。不向外部端点上传银行截图或报文。没有模型资源时先复用自建Mock表单和计时日志，无需部署SkyCUA。

## 9. 今日学习
Requirement Retention（需求保持）：多轮Agent测试只评价当前已披露且仍生效的约束。需求改变时更新版本，已撤销条件不计为回归；已满足且仍生效的条件后来失败才属于跨轮退化。除最终结果外，应评价中间交付、恢复、用户纠正及关键条件持续满足情况。金融硬约束不可通过普通对话随意撤销。

## 10. 趋势观察
2027年1—3月判断：智能测试将更重视多轮生命周期质量与快慢路径的质量—性能联合门禁，而非仅看最终成功率和单步响应速度。此为工程判断，不是厂商路线图。

## 11. 30分钟 Action
为复杂商户造数建立一个多轮需求保持实验（仅合成数据）。
1. 0–5分钟：从现有造数模板和业务源码选一个字段依赖场景，定义固定安全约束、目标类型及可变字段。
2. 5–10分钟：准备四轮请求：初始目标、增加结算条件、变更非关键参数、撤销一项非强制要求。
3. 10–20分钟：执行或Mock每轮，保存有效要求清单、参数快照及工具调用次数。
4. 20–25分钟：用程序断言检查当前有效规则、旧约束保持、无重复写入；缺证据标UNKNOWN。
5. 25–30分钟：保存首次通过率、跨轮退化数、人工纠正次数和模型/端到端耗时。
产出：一份版本化任务、四轮预期及快慢路径评测记录。无需找专门业务老师，规则由源码证据及测试团队独立复核。未执行不标通过。

## 12. 值得跟进
|类型|对象|优先级|
|---|---|---|
|论文|[SkyCUA](https://arxiv.org/abs/2612.48821)|P0|
|论文/企业研究|[RealCodeBench](https://arxiv.org/html/2612.46964v1)|P0|
|项目|[SkyCUA源码](https://github.com/Accio-org/SkyCUA)|P0|
|MCP安全|[UI-TARS调查](https://pluto.security/blog/cvss-10-in-bytedance/)|按实际使用|
|编排|[LangGraph检查点](https://github.com/langchain-ai/langgraph/pull/10351)|P1|
|Prompt|显式输出当前有效、变更、撤销要求及依据（自建）|P0|
|Skill|多轮业务约束回归及快慢路径性能分析（自建）|P0|
|持续观察|SkyCUA跨硬件复现、RealCodeBench正式版本、UI-TARS制品修复验证|P1|

知识图谱建议：RequirementVersion --ACTIVE_AT--> Turn；RequirementVersion --SUPERSEDES--> RequirementVersion；Turn --CHECKED_BY--> BusinessOracle；ExecutionStep --USES--> ToolArtifact；ToolArtifact --APPROVED_BY--> AdmissionDecision；Checkpoint --RESTORES--> TaskState。业务安全不变量独立于普通需求版本。

## 13. 我的备注
对于内网Browser Agent慢、复杂商户300多个字段的问题，不建议先照搬需训练的双速模型。建议先做应用级快慢路径：Agent阅读已有普通商户造数工具和系统前后端源码→提取字段约束、场景配方和证据→固定参数由程序批量生成、预填→仅在未知联动和异常情况下调用模型→提交前独立校验，执行后核验真实状态。把多轮修改后的有效要求、历史条件和失败恢复纳入测试。字段规则以源码证据和测试团队验证为准，不要求额外业务老师。

|方向|近期落地|
|---|---|
|金融测试|检查跨轮业务规则保持、资金及身份硬约束|
|智能测试平台|按轮记录需求版本、回归、耗时与人工纠正|
|Browser Agent|将稳定动作与复杂规划解耦，优先改善批量填表|
|MCP准入|实际制品与审核版本绑定，检查部署后认证及网络边界|
|安全日志审查|审计制品ID、任务ID及授权结果，不保存无必要敏感原文|
|测试计划先行|预定义每轮有效要求、独立断言、恢复及停止条件|

第一季度优先交付一个特殊商户的完整可验收造数Skill，附独立业务验证、历史失败样本与耗时对照；不必立即建设大型新平台。

## 归档备注
读取2026-12-25至31七篇归档正文及36项主题索引；索引最后日期2026-07-15，使用七篇实际归档为主要去重依据。WayToAGI缓存success，2026-12-31 14:25:42+08:00，未超过48小时，已读latest.md，仅用于线索；缓存中Fidian/RSI等旧主题未重复报道。检索24小时后扩展7天，核验原始论文、仓库及安全研究。4项入选，新颖度与推荐指数为编辑判断，热度未量化。npm当前元数据与修复制品无法直接核验；RealCodeBench代码仓库未核验可访问性。研究及工具未独立复现。仅新增当日日报，不修改主题索引。所有工程示例为候选设计。
