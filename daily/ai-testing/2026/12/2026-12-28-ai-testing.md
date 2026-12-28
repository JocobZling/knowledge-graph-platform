---
title: "AI Testing Daily Brief - 2026-12-28"
date: "2026-12-28"
type: daily-brief
category: ai-testing
tags: [ai-testing, agent-testing, harness, evaluator-parity, mcp, security, knowledge-graph]
source: [arXiv, RSIBench, AWS, SAP, NVD, GitHub, WayToAGI-discovery]
status: published
summary: "RSIBench验证Harness自进化的泛化收益；AWS公布评测器迁移Skill；SAP使用真实系统开展领域代码执行评测；Agent Mesh CVE登记及hf-gist报告发布带来新的准入检查。"
---

# AI Testing Daily Brief - 2026-12-28

主题：Harness自进化的独立验收、评测器迁移一致性、企业领域知识评价、MCP数据与授权边界。

## 1. 今日摘要
- RSIBench于12月24日UTC提交论文，固定模型权重评价Harness自我修改在未知任务上的真实收益，整体收益有限且领域间不均衡。
- AWS于12月22日公开评测器迁移Skill，重点保证迁移前后评分一致，避免AI简化复杂判定逻辑。
- SAP与AWS公开领域代码评测实践，利用真实SAP系统的编译、激活和单元测试区分各阶段失败。
- Google Agent Mesh已有漏洞获CVE登记，Hugging Face新建hf-gist仓库；关注实际授权对象和报告历史版本的数据暴露。
- 建议优先建设独立留出集、评测器等价回归及来源可追溯的知识质量评价。

## 2. 今日重点

### 2.1 RSIBench：Harness能够自我优化，但训练收益并不等于泛化收益
主体：RSIBench研究团队；事件：新预印本；2026-12-24 18:59 UTC；新颖度5/5。
[原始论文](https://arxiv.org/abs/2612.41450)；[项目实验页](https://rsigym.org/)。
一句话总结：固定模型权重，让Agent根据训练任务轨迹修改运行框架，再用封存任务评价最终版本。
项目覆盖Terminal、Environment Learning、Software Engineering、Science四领域，共100任务，50训练、50留出；七个模型，默认五轮修改，留出任务每项三次执行。项目页报告平均留出增益3.75个百分点，28个模型-领域组合中16个改善，140轮候选修改中32个通过门禁。
论文摘要报告Claude Opus 5留出增益8.33个百分点，GPT-5.5整体仅0.55个百分点；后者在Science训练任务改善，却在该领域留出任务下降8.33个百分点。以上为作者实验，并非金融场景效果。
关注原因：Agent自我修订Prompt、工具和工作流可能针对已知任务过拟合。
测试影响：将被测Harness与独立验收数据、判定器、预算及版本发布机制分离。训练集改善只能决定候选资格，不能替代最终验收。
建议动作：在同一模型上比较现有和候选测试分析Skill，保留未参与优化的退款异常、权限及跨模块影响场景；未通过独立门槛则不发布。

### 2.2 AWS评测器迁移Skill：迁移成功不等于测试语义保留
主体：AWS；事件：新Skill技术教程；2026-12-22；新颖度5/5。
[官方教程](https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/)。
一句话总结：将现有评测器映射、生成适配器、部署，再对照原评分执行回归。
AWS指出多步裁判可能被简化为单Prompt、Trace字段映射错误也可能不报错而改变评分。其内部47个迁移任务、89项指标实验报告Skill使单会话迁移成功率提升45—53个百分点，每次成功迁移成本约为原来的三分之一。成功定义为一小时以内且评分无显著差异；不是生产准确率或通用Skill收益。
关注原因：企业评测资产迁移至统一平台时，逻辑、字段与阈值可能悄然改变。
测试影响：对相同输入比较逐样本得分、失败原因、最终判定、严重风险错误放行，不能仅比较平均分。
建议动作：先给现有日志AI精筛做统一输入输出适配层，使用冻结样本同时跑旧版和新版；独立人工标签评价真实正确性，旧版一致仅说明迁移保真。

### 2.3 Google Agent Mesh：鉴权必须针对实际执行对象
主体：Google Agent Mesh；事件：既有修复获CVE登记；2026-12-23；新颖度4/5。
[NVD CVE-2026-158226](https://nvd.nist.gov/vuln/detail/cve-2026-158226)；[维护者v0.3.0发布说明](https://github.com/google/agentmesh/releases/tag/v0.3.0)。
一句话总结：部分旧版工具授权检查依赖不可信请求信息，可能导致实际执行对象超出授权范围。
该CVE影响v0.1.0-rc.9至v0.2.0，v0.3.0已修复；GitHub API显示修复版本实际发布于11月27日。本期新增是12月23日CVE登记，而不是今日新补丁；未核验实际攻击发生情况。
关注原因：API网关的授权结果不必然等于后端执行对象正确授权。
测试影响：检查授权层与执行层使用一致的规范化工具标识、拒绝歧义输入及缺失必要字段，并对实际副作用独立断言。
建议动作：核查已使用组件版本；在自建隔离Mock环境使用无害工具测试授权对象一致性、错误处理及拒绝后的状态不变。不在第三方系统验证漏洞。

## 3. 行业新闻
|主体/事件|发布时间|摘要及影响|来源|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|---|
|Hugging Face/hf-gist新仓库|12-27 UTC（北京时间28日）|报告、附件及历史版本通过链接共享；不公开列出不等于私有，需测试数据发布边界|[仓库](https://github.com/huggingface/hf-gist)|中高|0 Stars，非传播热度|选读|5|
|RSIBench/研究|12-24 UTC|固定模型权重，评估Harness自进化在未知任务上的收益|[论文](https://arxiv.org/abs/2612.41450)|高|未量化|是|5|
|AWS/评测器迁移Skill|12-22|保留原评分逻辑，验证适配与部署；支撑评测资产迁移|[官方](https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/)|高|未量化|是|5|
|Google Agent Mesh/CVE登记|12-23|旧版授权检查问题；需核验实际执行对象及版本|[NVD](https://nvd.nist.gov/vuln/detail/cve-2026-158226)|高（若使用）|未量化|核查版本|4|
|SAP与AWS/领域评测实践|12-22|领域代码评测结合真实编译、激活和单元测试，避免把符号记忆等同业务理解|[官方](https://aws.amazon.com/blogs/machine-learning/how-sap-post-trained-amazon-nova-for-abap-and-proprietary-enterprise-code-with-amazon-nova-forge/)|高|未量化|是|5|

hf-gist通过GitHub API核验创建时间2026-12-27 19:38:31 UTC，近期提交在同日；属于新仓库，不是正式GA。其README明确持链接者可读报告、附件及旧版本；公开读取与受保护写入分离。当前未核验许可证，故不作开源推荐。
今日暂无更多高价值新增纳入正文。

## 4. 产品更新
|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|AWS Agent Toolkit|评测迁移Skill教程|映射、适配、部署、评分对照|迁移等价性|
|hf-gist|新仓库|浏览器/MCP发布带版本的报告|历史版本及附件访问控制|

Agent Mesh是旧修复的新CVE记录；RSIBench为预印本。未选入符合全部门槛的独立Browser Agent新版本。

## 5. Agent Ecosystem
- Harness自进化：优化器只接触开发/训练数据，独立留出集封存，发布流程另行审批。
- 评测迁移Skill：属于测试工程能力而非通用Research Skill。检查原逻辑、依赖版本、Trace字段及逐样本判定是否保留。
- hf-gist：MCP报告发布组件，不是测试框架；重点验证匿名读取、所有权、历史修订、附件范围及撤销授权。金融环境不应把可分享链接当成私密存储。

## 6. 开源推荐
DeepEval：[GitHub](https://github.com/confident-ai/deepeval)；12月28日GitHub API核验20,512 Stars，Apache-2.0。支持LLM输出评价、RAG指标、自定义指标、轨迹评价及回归。研究推荐4.5/5（编辑判断），适合作为可迁移评测器及统一质量报告的参考。成熟项目，不计为今日新品。模型、遥测、依赖及内网兼容性需另行验证。

## 7. 企业实践
SAP与AWS：[联合技术文章](https://aws.amazon.com/blogs/machine-learning/how-sap-post-trained-amazon-nova-for-abap-and-proprietary-enterprise-code-with-amazon-nova-forge/)。
做法：一般能力回归、参考相似度、结构化LLM裁判、真实执行四级评价。Ariba侧20项留出任务采用前三级；ABAP侧164项算法任务接入真实SAP执行环境，按创建、语法、激活、单测记录失败阶段。
效果：ABAP基础模型单次0.6%、训练后6.0%；提供编译器反馈（最多五轮修复）时分别为4.9%和16.5%。仍然很低，且仅衡量语言算法能力，不代表SAP实际业务能力。
可借鉴：准确符号检索与领域理解分开验证，最终业务结论以独立运行证据为准；不必在银行内网立即开展模型训练。以上为联合团队实验，未独立复现。

## 8. 今日工具推荐
DeepEval CLI。适合使用合成样本建立可复用指标与回归套件。安装获准固定版本（Python>=3.10），按照[官方README](https://github.com/confident-ai/deepeval)准备test_ai_agent.py，在配置批准的内网裁判端点、禁用非必要遥测且验证网络隔离后，执行 `deepeval test run test_ai_agent.py`。不登录外部平台、不上传真实业务数据；命令未实际运行。也可先采用纯程序断言验证迁移一致性。

## 9. 今日学习
评测器等价回归（Evaluator Parity Testing）：迁移或重构评分器时，冻结输入、标准标签、规则和版本，逐样本比较旧新评分、通过状态与错误分类。平均分不变不等于逐样本一致。确定性指标要求精确等价或明确数值容差；随机裁判需重复执行并设定统计容差。等价回归只证明迁移保真，不能证明原评测器正确，仍需独立标签及留出集。

## 10. 趋势观察
未来三个月（至2027年3月底）预计Agent测试将更加关注Harness版本独立验收、测试器迁移保真、领域执行证据与数据发布治理；这是工程判断，非厂商路线图。

## 11. 30分钟 Action
实践：构建评测器迁移的逐样本差异门禁。
- 0—5分钟：冻结现有分类器接口、规则版本及10条合成样本（风险与正常各5条）。
- 5—10分钟：保存独立人工标签和旧评测器判定；明确风险错误放行不得被平均分抵消。
- 10—20分钟：将同一批输入交给候选适配器，记录每个样本的输出及失败原因。
- 20—25分钟：对比逐条判定、总体准确率及关键风险漏放；增加缺字段和非法值。
- 25—30分钟：保存差异清单与发布结论；如果没有候选适配器，可使用合成输出验证差异检测逻辑。
预期：样本ID、标准标签、旧判定、新判定、差异类型、风险等级、判定依据及版本。此为实验设计，未执行。

## 12. 值得跟进
|类型|对象|优先级|
|---|---|---|
|论文|[RSIBench](https://arxiv.org/abs/2612.41450)|P0|
|项目实验|[RSIBench结果](https://rsigym.org/)|P0|
|Skill|[AWS评测器迁移](https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/)|P0|
|企业文章|[SAP领域评测](https://aws.amazon.com/blogs/machine-learning/how-sap-post-trained-amazon-nova-for-abap-and-proprietary-enterprise-code-with-amazon-nova-forge/)|P0|
|项目|[DeepEval](https://github.com/confident-ai/deepeval)|P1|
|MCP|[hf-gist](https://github.com/huggingface/hf-gist)|P1|
|Prompt|迁移评测器时禁止删减评分维度，输出字段映射及差异证据（建议自建）|P0|
|持续观察|Harness跨域泛化、Agent Mesh安全公告、hf-gist访问及许可机制|P1|

候选图谱：HarnessVersion -[PROPOSES]-> ChangeSet；ChangeSet -[EVALUATED_BY]-> EvaluationRun；EvaluationRun -[USES]-> EvaluatorVersion、HoldoutSet；EvaluationRun -[PRODUCES]-> VerdictEvidence；AdmissionDecision -[REFERENCES]-> VerdictEvidence。模型、工具、知识版本独立记录，留出任务只允许验证服务访问。

## 13. 我的备注
针对金融内网，建议先做轻量公共评测资产格式而非引入新平台或训练模型。

|工作方向|落地启发|
|---|---|
|金融测试|领域知识准确、具体API符号准确、业务执行正确分开验收|
|智能测试平台|原评测器、适配器、评分规则、独立样本和结果分别版本化|
|Browser Agent|自修复脚本须回归未参与修复的页面及业务状态；禁止为通过而修改独立断言|
|MCP Server准入|授权对象与实际执行对象一致；发布报告时检查历史修订与附件|
|安全日志审查|迁移AI精筛不得丢失风险类别或证据字段；对真实风险漏放单独设门槛|
|测试计划先行|先冻结业务验收标准、开发集、留出集，再允许AI提出优化候选|

以商户退款知识库为例，建议建立三层测评：事实检索（方法、字段、版本是否准确），业务理解（规则、状态、影响范围是否正确），实际验证（合成交易与独立账务断言是否一致）。三层各有独立结果，不能以高语义相似度抵消关键资金断言失败。

测试经理智能助手或测试分析Skill的自改进可采用：收集失败证据→提出候选改动→开发集回归→人工审查候选→封存集独立验收→发布或回退。留出集一旦用于调优，应更换独立样本。内网可采用一个模型分次工作、Java/Python程序判定，无需同时运行多个Agent。未经审批不得自动修改权限策略、生产配置或质量门槛。

核心思考：让AI能够改进自身是一种能力；证明改进在未见任务上依然可靠，才是测试的价值。

## 归档备注
实际读取12月21—27日7篇连续日报及36项主题索引，索引最新报告日期仍为7月15日，以近期实际归档为主。WayToAGI状态success，缓存时间12月27日13:49:10+08:00，已读取作为线索；RSI线索回查论文与项目页。检索近24小时并扩展至7天，排除既有BenchSage、MiniSkydive等主题。新颖度与推荐指数为编辑判断，传播热度未量化，工具未实跑，厂商及论文实验未独立复现。仅提交本日报，不改主题索引或其他文件。
