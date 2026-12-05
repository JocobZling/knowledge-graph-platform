---
title: "AI Testing Daily Brief - 2026-12-05"
date: 2026-12-05
type: daily
category: ai-testing
tags: [agent-testing, exception-contract, CI, MCP, mutation-testing]
source:
  - https://arxiv.org/abs/2612.02421
  - https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models
  - https://github.com/stryker-mutator/stryker-js
status: published
summary: "异常传播契约研究揭示绿色CI的盲区；Vercel MCP新增模型推理工具，带来嵌套调用准入需求。"
---
# AI Testing Daily Brief - 2026-12-05

## 1. 今日摘要
新研究发现编码Agent可能消除静态告警却保留异常处理缺陷。Vercel MCP新增四类模型调用工具，测试需覆盖嵌套推理的权限、数据流和成本。建议将异常传播契约转成独立可执行断言，而非仅依赖CI通过。24小时内未确认足够新增，扩展至7天。

## 2. 今日重点
**Green CI, Swallowed Errors（12-01 UTC，预印本，新颖度4/5）**：[论文](https://arxiv.org/abs/2612.02421)。合成陷阱中22.5%—75.0%的修复清除告警但保留缺陷，普通CI接受其中85.8%，加入ruff或pylint异常规则后仍接受50%。真实函数实验中7个Agent的异常吞没率为9.7%—51.5%。关注原因：异常路径可能未被测试覆盖。影响：应独立验证异常传播、事务回滚和错误状态。建议：从文档提取异常契约并编写断言。数据为作者特定实验，非生产缺陷率。
**Vercel MCP（12-02，功能更新，新颖度4/5）**：[公告](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)。新增文本、图像、决策、结构化提取四类推理工具，沿用MCP登录并消耗团队AI Gateway额度。关注原因：工具调用可能包含另一次模型推理。影响：准入需验证数据边界、模型输出契约及预算。建议以Mock测试结构化结果错误、超时及额度耗尽。

## 3. 行业新闻
|新闻|摘要及影响|日期|来源|重要度|热度|立即学习|
|---|---|---|---|---|---|---|
|Green CI|异常契约缺失导致错误修复通过CI|12-01 UTC|[arXiv](https://arxiv.org/abs/2612.02421)|高|未核验|是|
|Vercel MCP|模型推理成为可组合工具，增加准入边界|12-02|[官方](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)|中高|未核验|选读|

今日暂无更多高价值新增。TestJack虽有近期媒体报道，但原始论文10月7日提交，未确认实质新增，排除。

## 4. 产品更新
|产品|更新|实质新增|测试价值|
|---|---|---|---|
|Vercel MCP|AI Gateway推理|四类推理工具|嵌套调用契约与成本验证|

## 5. Agent Ecosystem
Vercel MCP代表模型能力工具化：外层Agent可组合生成、评分、提取。测试需区分工具执行成功与模型语义正确，并独立验证授权及预算。暂无符合门槛的独立Browser Agent或Skill新品。

## 6. 开源推荐
[StrykerJS](https://github.com/stryker-mutator/stryker-js)，约3.5k Stars（12-05仓库页面核验，显示舍入值），Apache-2.0，推荐4.5/5。JavaScript/TypeScript变异测试，适合检验AI生成测试的缺陷识别能力。成熟工具，非今日新品。

## 7. 企业实践
Vercel将模型推理封装为可组合MCP工具，复用登录及团队额度。可借鉴统一推理入口与用量归属；暂无公开生产质量收益数据，不将功能发布当作量化实践成果。

## 8. 今日工具推荐
StrykerJS：在获准的JS/TS测试工程中安装 npm install --save-dev @stryker-mutator/core，运行 npx stryker init 配置测试运行器，再运行 npx stryker run。先限制变异范围至一个模块，检查存活变异。参见[仓库](https://github.com/stryker-mutator/stryker-js)。

## 9. 今日学习
异常契约测试：验证异常是否按需求传播、转换或终止流程，而不只是检查是否有异常。对金融写入操作，应同时断言返回错误、数据库无意外提交、重试不重复写入、日志不泄漏敏感字段。CI通过不代表异常契约被覆盖。

## 10. 趋势观察
未来3个月预计测试将更多关注可执行业务契约与嵌套工具调用治理；此为工程判断，非官方路线图。

## 11. 30分钟 Action
0—5分钟：选一个Mock写入接口，定义超时及异常契约。
5—10分钟：编写正常、异常传播、无副作用断言。
10—20分钟：分别执行正确实现与吞没异常的故障版本。
20—25分钟：确认测试能识别故障版本。
25—30分钟：保存用例、证据及未覆盖项。未执行不得标记通过。

## 12. 值得跟进
P0：[Green CI论文](https://arxiv.org/abs/2612.02421)；P1：[Vercel MCP公告](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)、[StrykerJS](https://github.com/stryker-mutator/stryker-js)。建议自建异常契约提取Prompt、异常路径审查Skill、MCP嵌套调用断言。知识图谱节点：Exception Contract、Silent Failure、Nested Inference、Mutation Testing。持续观察独立复现及模型工具调用治理。

## 13. 我的备注
金融测试：优先验证异常传播、事务回滚和幂等性。智能测试平台：将异常契约关联需求、代码及测试证据。Browser Agent：页面报错与后端状态独立判定。MCP准入：检查嵌套模型的数据流、预算和结构化响应。安全日志：保留脱敏错误码、调用ID及状态，不记录原始敏感数据。测试计划先行：明确异常路径与禁止副作用。对测试经理助手R6，建议重点验证工具超时、业务拒绝、模型错误及重复提交，避免仅凭对话成功判定业务成功。

归档备注：读取最近7篇实际归档（11-26、27、29、30、12-01、03、04），11-28及12-02文件缺失，结合已有日报内容补充去重；主题索引仍停留7月15日。WayToAGI缓存success，12-04 09:08:02 +08:00，已读取。新颖度为编辑判断，热度未核验；研究及工具未实际运行。按用户要求不以旧内容补足新闻数量。
