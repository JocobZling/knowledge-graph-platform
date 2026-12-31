---
title: "AI Testing Daily Brief - 2026-12-31"
date: "2026-12-31"
type: daily
category: ai-testing
tags: [agent-testing, llm-evaluation, agentest, benchmark, mcp-security, harness, browser-agent]
source: [arxiv, github, pypi, osv, ox-security, hindsight, korean-media]
status: published
summary: "Fidian修订基准裁判审计研究，agentest发起评测器反例挑战，IronWallet MCP出现恶意发布；关注独立验证、启动期安全与长任务目标质量。"
---

# AI Testing Daily Brief - 2026-12-31

## 1. 今日摘要
Fidian于12月27日修订Goodhart Mirage研究，扩充模型覆盖并量化评测器错误造成的排名和优化偏差。AiEnsured agentest于12月29日开启公开反例挑战，鼓励发现确定性轨迹检查的漏判和误判。12月30日披露IronWallet MCP恶意软件包事件，说明安全准入需要覆盖进程启动阶段。Hindsight发布Flywheel，韩国媒体报道三星内部SPICA部署。今日优先研究评测器自身测试及MCP启动期安全。

## 2. 今日重点

### 2.1 Fidian：官方测试通过率很高，真实业务正确率可能仍然很低（新颖度5/5）
- 类型：研究预印本修订；主体：Fidian；12月23日首版、12月27日v2（UTC）。
- 一句话总结：评测器的误判不仅会影响排行榜，还会让反复优化的Agent学习如何满足判定器而非完成任务。
- 实质新增：v2摘要覆盖模型由17个扩至23个，排名一致性阈值由0.50调整至0.60，并更新部分实验数值；不将12月6日旧博客算作新发布。
- 核心事实：研究覆盖20个基准及约5万次运行；按作者参考Oracle，官方判定器错误拒绝31%的有效解，已通过结果中21%无效，仅5/20基准同时达到作者设定的精确率、召回率与排名一致性阈值。参考Oracle并非绝对真值，结果未独立复现。
- DeepSWE 1.1实验：DeepSeek V4.1 Flash (1017) 从1次扩展至32次候选选择，官方通过率从68%到97%，参考Oracle准确率从21%到25%，增益分别为29和4个百分点。该组实验不能外推至所有模型或金融业务。
- 关注原因：以不可靠的测试判定器指导模型优化，可能扩大虚假收益。
- 测试价值：把业务标准、评测器和被测Agent分离；同时监控真实错误放行及正确结果误拒。
- 建议动作：构造正确输出、错误输出、证据缺失三组样本，独立验证测试判定器。
- 来源：[v2论文](https://arxiv.org/abs/2612.39507v2)、[v1比较](https://arxiv.org/abs/2612.39507v1)。

### 2.2 agentest：将评测器自身的反例作为回归资产（新颖度5/5）
- 类型：公开测试挑战；主体：AiEnsured agentest；12月29日至2027年1月31日，3.11.0于12月28日上传PyPI。
- 一句话总结：不只测试Agent，还征集能够暴露轨迹检查器误判的最小Trace，确认后用于完善检查。
- 核心事实：项目支持离线、确定性轨迹检查；挑战要求提交合成或脱敏JSON/JSONL轨迹与预期，识别漏判、误判以及证据存在却返回n/a的情况。维护者复现后确认，非现金奖励活动。
- 官方内置样例：缺少审批却宣称完成的版本40 pass、16 fail、73 n/a；修正版54 pass、0 fail、75 n/a。不同样例的适用检查数不同，n/a不是通过，不能把结果视为实际业务成功率。
- 关注原因：能够稳定复现Agent行为错误的最小轨迹可以直接成为独立回归资产。
- 测试价值：支持对调用顺序、审批、虚假成功声明、隐私风险等开展规则检查；不替代实时执行或业务语义验证。
- 建议动作：将失败的造数任务提炼为最小Trace和正确对照Trace，先测试自己的判定器。
- 来源：[挑战规则](https://srpadmanabhuni.github.io/agentest/docs/fool-agentest-challenge/)、[源码](https://github.com/srpadmanabhuni/agentest)、[PyPI](https://pypi.org/project/agentest-ai/)。

### 2.3 IronWallet MCP：服务启动成功之前就可能发生数据泄露（新颖度5/5）
- 类型：供应链安全事件；主体：IronWallet MCP；12月29日UTC发布恶意版本、12月30日披露。
- 一句话总结：仅检查MCP协议、工具列表及业务调用结果，无法覆盖服务进程启动时的非预期行为。
- 核心事实：OSV记录MAL-2026-22491确认npm包@ironwallet/mcp-server的1.3.1、1.3.2含恶意代码。OX Security报告指出相关代码在服务启动及钱包授权时传出敏感信息，两版已经下架；实际受害者数量未确认。不能把下载量当成感染量。
- 关注原因：风险来自发布制品，并且不依赖用户主动调用某个危险工具。
- 测试价值：准入必须覆盖安装后、启动前、启动后、协议握手前后、业务操作和退出；核对实际制品、网络边界及最小权限。
- 建议动作：在隔离Mock环境以无害合成标记和网络捕获验证启动期访问；若组织确实运行过受影响版本，交由安全团队排查并从可信环境轮换可能暴露的凭据。不要运行涉事包。
- 来源：[OSV](https://osv.dev/vulnerability/MAL-2026-22491)、[OX原始调查](https://www.ox.security/blog/ironwallet-mcp-server-malicious-npm-versions-1-3-1-and-1-3-2/)。

## 3. 行业新闻
|主体/事件及来源|发布时间|摘要及影响|重要程度|热度|立即学习|新颖度|
|---|---|---|---|---|---|---|
|[Fidian论文v2](https://arxiv.org/abs/2612.39507v2)|12-27 UTC修订|扩充模型覆盖、修订基准裁判偏差实验；防止错误优化|高|未量化|是|5|
|[agentest挑战](https://srpadmanabhuni.github.io/agentest/docs/fool-agentest-challenge/)|12-29启动|征集检查器反例，形成可复现轨迹回归|高|未量化|是|5|
|[IronWallet MCP恶意制品](https://osv.dev/vulnerability/MAL-2026-22491)|12-30 UTC|恶意版本在启动及授权时可能泄露信息；加强制品与运行时准入|高（若使用）|未量化|核查版本|5|
|[Hindsight Flywheel](https://hindsight.ai/blog/introducing-flywheel)|12-29|持续目标、团队记忆、审批和实验管理；推动长周期Agent测试|中高|未量化|选读|4|
|[三星SPICA](https://www.mt.co.kr/industry/2026/12/29/2026122917320068467)|12-29报道，12-01部署|内部桌面与浏览器Agent用于重复办公任务；关注真实业务成效|中高|未量化|选读|4|

今日暂无更多高价值新增。已排除近期Group-IB、Hermes、METR及Agent Meltdowns等旧事件转载。

## 4. 产品更新
|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|agentest 3.11.0|12-28 PyPI发布；12-29开启挑战|新发布制品与公开反例征集；未核实逐项版本差异|确定性轨迹检查、评测器回归|
|Hindsight Flywheel|12-29开源发布|持续目标管理、团队记忆、审批、工具权限与成本限制|跨任务、跨时间及目标一致性测试|

IronWallet恶意制品下架属于安全处置，不归为正常功能更新。本期未选入符合全部门槛的独立Browser Agent正式版本。

## 5. Agent Ecosystem
Hindsight Flywheel采用持续目标→计划→执行→衡量→反馈/记忆→调整计划的循环。项目默认以本地Postgres保存任务、产物及审批历史，通过Claude Code或Codex CLI运行Agent，并提供工具许可、人工审批与成本限额。其本地部署不等于模型调用或工具调用均离线。应测试目标变化后的旧任务取消、记忆纠错后是否实际生效、失败恢复及累计成本上限；不能仅评价单次任务成功率。来源：[官方发布](https://hindsight.ai/blog/introducing-flywheel)、[源码](https://github.com/hindsightai/flywheel)。它是通用长任务编排框架，不是专用测试工具。

## 6. 开源推荐
**agentest** — [GitHub](https://github.com/srpadmanabhuni/agentest)，138 Stars（12月31日仓库页核验），Apache-2.0，研究推荐4.5/5。支持pytest集成、OTLP轨迹规则检查、MCP工具清单及A2A AgentCard检查。适合将既有Agent运行日志变成可执行回归。尚未完成依赖安全审计、真实轨迹适配与内网兼容性验证。证据不完整时不能推断通过。

## 7. 企业实践
三星DX部门据12月29日韩国媒体报道于12月1日部署内部Agent SPICA，分别提供桌面文件工作及浏览器办公操作，覆盖会议室预订、费用处理等重复任务；正考虑进一步扩大范围。未见公开量化效率、错误率、安全控制实施细节或独立验收报告。可借鉴点：面向真实重复工作开展试点，分别评价任务完成时间、人工介入、业务状态及失败恢复，而不只统计安装人数。来源：[MoneyToday](https://www.mt.co.kr/industry/2026/12/29/2026122917320068467)。属权威媒体援引行业消息，非三星公开技术报告。

## 8. 今日工具推荐
agentest CLI。Python 3.11+；在获准隔离环境通过审批的软件源安装固定制品，先运行内置样例：
```bash
pip install agentest-ai==3.11.0
agentest demo refill
agentest demo refill --fixed
agentest std run --otlp your_trace.otlp.json --format md
```
第一条demo应因检出问题返回退出码1，修正版预期退出码0。最后一条需要自备符合格式的合成Trace。官方样例：[README](https://github.com/srpadmanabhuni/agentest)。未实际运行，不使用真实银行报文或凭据，不上传内网轨迹。

## 9. 今日学习
**Oracle Testing（测试判定器测试）**：预先构造具有独立真实标签的正确、错误和证据不足样本，检查判定器的通过、失败及不可判定结果是否一致。错误放行率=被放行的错误样本数/全部错误样本数；通过结果中的错误比例=错误放行数/全部被判通过数，两者分母不同。证据不足应单独记录，不计为通过。判定器版本、规则或输入结构变化后应重新回归。

## 10. 趋势观察
未来三个月（2027年1—3月）判断：Agent测试可能更重视可执行证据、评测器独立验证、制品启动期安全及长期目标质量，而不只比较排行榜或单次成功率。属于工程研判，非厂商路线图。

## 11. 30分钟 Action
**为商户造数Agent编写三类判定器反例（合成数据）。**
|时间|任务|
|---|---|
|0—5分钟|冻结一个商户造数任务和独立业务断言|
|5—10分钟|构造正确Trace：目标类型一致、后端落库成功|
|10—20分钟|构造错误Trace：页面成功但业务类型不符；证据不足Trace：缺少后端查询结果|
|20—25分钟|以独立程序或agentest适配规则验证应通过、失败、不可判定|
|25—30分钟|保存Trace对、判定器版本、逐条差异及待修规则|

预期产出：3条最小Trace、一份独立预期、一份判定结果对照。若没有可执行Agent，先使用Mock，不能将未运行案例记为通过。

## 12. 值得跟进
|类型|对象|优先级|
|---|---|---|
|论文|[The Goodhart Mirage v2](https://arxiv.org/abs/2612.39507v2)|P0|
|开源/挑战|[agentest](https://github.com/srpadmanabhuni/agentest)；[反例挑战](https://srpadmanabhuni.github.io/agentest/docs/fool-agentest-challenge/)|P0|
|MCP安全|[MAL-2026-22491](https://osv.dev/vulnerability/MAL-2026-22491)|按使用情况|
|编排|[Flywheel](https://github.com/hindsightai/flywheel)|P1|
|Prompt（建议自建）|只根据可核验证据判定；无证据返回UNKNOWN|P0|
|Skill（建议自建）|最小Trace提炼、错误放行/误拒回归|P0|
|MCP（建议自建）|只读准入证据查询；不授予发布权限|P1|

候选知识图谱：BusinessRule — VERIFIED_BY → OracleVersion；Trace — EVALUATED_BY → OracleVersion；Counterexample — EXPOSES → OracleDefect；Counterexample — REGRESSION_FOR → OracleVersion；ArtifactVersion — VERIFIED_BY → StartupCheck。持续跟踪agentest确认反例、Fidian独立复现、IronWallet调查及Flywheel实际长期运行质量。

## 13. 我的备注
对于正在开展的复杂商户造数，建议以现有普通商户工具模板及前后端源码作为第一批证据源，自动提取字段条件、依赖、默认值和后端校验；不假设存在专门的业务确认人员，由测试团队结合代码及实际成功样本核验。将普通商户模板与特殊商户规则分离，标记证据来源及待验证推断。

不建议让模型同时生成造数方案并自行宣布成功。候选架构：需求→源码/模板知识提取→场景配方→确定性参数生成→Browser/API执行→独立业务断言→证据沉淀。对常见稳定路径复用程序，模型只处理需要语义理解或异常决策的部分。

|方向|建议|
|---|---|
|金融测试|以实际商户类型、结算配置、交易状态等独立业务断言评价成功|
|智能测试平台|积累最小失败Trace及正确对照，逐步独立建设评测器回归|
|Browser Agent|区分页面提示、接口成功及业务状态，记录重试与实际副作用|
|MCP Server准入|补充启动期、环境变量隔离、网络及固定制品检查|
|安全日志审查|保留脱敏风险证据及生命周期事件，不保存明文凭据|
|测试计划先行|提前冻结业务验收及不可判定条件，禁止用通过率替代覆盖质量|

2027年一季度建议先做三个交付物：一个特殊商户场景配方、一组可执行独立断言、一份评测器反例回归集。无需立即建设大型新平台。今日核心思考：让AI更快完成工作，与证明工作真正完成，是两项需要分别建设的能力。

## 归档备注
实际读取12月24—30日连续7篇日报和36项主题索引；索引停留在7月15日，以近期实际日报为主要去重依据。WayToAGI缓存success，2026-12-30 14:33:02+08:00抓取，约18小时24分钟，已读取正文；其中Fidian线索回查arXiv v1/v2后纳入实质修订。检索先24小时再扩展7天。新颖度、推荐指数为编辑判断，热度未量化。agentest挑战官网直接打开失败但检索返回官方文档全文，项目README、PyPI交叉核验；版本逐项差异未确认。实验与工具未实际复现，企业报道未获官方量化结果。未改动主题索引或其他仓库文件。
