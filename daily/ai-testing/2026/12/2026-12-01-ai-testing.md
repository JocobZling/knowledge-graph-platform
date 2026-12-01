---
title: "AI Testing Daily Brief - 2026-12-01"
date: 2026-12-01
type: daily
category: ai-testing
tags: [agent-testing, failure-analysis, harness, evaluation, benchmark]
source:
  - https://github.com/NVIDIA/AutoFA
  - https://pypi.org/project/autofa/
  - https://arxiv.org/abs/2611.34646
status: published
summary: "NVIDIA AutoFA将失败归因与可复用检测器结合；REE研究以独立评分衡量Agent迭代改进能力。"
---
# AI Testing Daily Brief - 2026-12-01

## 1. 今日摘要
NVIDIA AutoFA研究预览提供Agent失败分类与自动发现机制，值得关注。REE预印本以开放式任务和独立评分衡量持续改进能力。测试平台应从通过率统计进一步走向可验证的失败归因。建议优先试点轻量级失败分类与检测器资产，不直接引入外部模型服务。

## 2. 今日重点
### NVIDIA AutoFA（11月下旬，研究预览，新颖度5/5）
[官方仓库](https://github.com/NVIDIA/AutoFA)，[PyPI](https://pypi.org/project/autofa/)显示近7天发布记录，首次公开精确日期未确认。工具对既有评测轨迹执行自上而下的分类与自下而上的模式发现，后者可生成Python检测器并保存证据。关注原因：失败可能来自模型、Harness或测试环境，单一通过率不能归因。测试影响：将失败归因转成可复用检测规则。建议先用合成轨迹验证错误工具、重复调用、超时及错误判定。研究预览不适合直接生产使用；模型分析会向配置的服务发送轨迹，检测器执行并非操作系统沙箱。
### REE（11-25，预印本，新颖度4/5）
[原始论文](https://arxiv.org/abs/2611.34646)。100个开放式研究任务，覆盖5个科学领域、23个方向，每题最多12小时，要求改进初始方案并与专家方案比较。作者报告Claude Opus 5.5和GPT-6.1 Sol分别在86%和81%的任务上超过专家方案。关注原因：评估持续改进而非一次回答。测试影响：固定初始版本、预算及独立验收器。建议以小规模代码修复任务验证改进前后质量；结果不代表金融业务能力。

## 3. 行业新闻
|标题|摘要及影响|发布时间|来源|重要程度|热度|立即学习|
|---|---|---|---|---|---|---|
|AutoFA|失败归因、检测器复用与证据管理|11月下旬|[NVIDIA](https://github.com/NVIDIA/AutoFA)|高|未核验|是|
|REE|独立评分衡量长任务迭代改进|11-25|[arXiv](https://arxiv.org/abs/2611.34646)|中高|未核验|选读|
今日暂无更多高价值新增。

## 4. 产品更新
|产品|更新内容|实质新增点|测试价值|
|---|---|---|---|
|AutoFA|研究预览|分类、模式发现、检测器库|失败归因自动化|
暂无其他符合门槛的产品更新；REE不是产品GA。

## 5. Agent Ecosystem
AutoFA附带autofa-driver Skill，可辅助配置、启动、监控和分析任务，属于评测分析辅助技能，不是独立测试执行引擎。无其他符合门槛的新MCP或Browser Agent发布。

## 6. 开源推荐
[AutoFA](https://github.com/NVIDIA/AutoFA)，12 Stars（12月1日网页核验）；代码Apache-2.0，文档、Prompt、Skill及资产按仓库CC-BY-4.0与Apache-2.0条款。推荐4.5/5（研究价值），成熟度低。适合分析已有Agent评测结果，提取可复用检测器。

## 7. 企业实践
NVIDIA提供LiveCodeBench示例评测轨迹及分析报告，展示如何复用失败分析流程；未披露企业生产缺陷下降率。可借鉴：保留原始脱敏证据、分类标签、检测器版本及人工复核结果。

## 8. 今日工具推荐
AutoFA：在获准隔离环境克隆仓库，先阅读自带示例报告，无需模型调用；如获准运行，使用 uv sync --python 3.12 --inexact 和 uv run --no-sync autofa。模型评判需配置获准端点；禁止将银行真实轨迹上传外部服务，检测器须在独立隔离环境审核运行。

## 9. 今日学习
Failure Taxonomy与Failure Discovery：前者用固定分类比较版本间失败分布；后者从轨迹中发现未知重复模式并形成检测规则。两者互补。检测器命中不是根因证明，应通过独立证据和人工抽检确认；证据不足标记UNKNOWN，避免强行归因。

## 10. 趋势观察
未来三个月预计Agent测试平台会更多关注失败归因、检测规则复用与独立验收；此为工程判断。

## 11. 30分钟 Action
0–5分钟准备10条合成轨迹；5–10分钟定义模型、编排、工具、环境、判定器、未知六类失败；10–20分钟写重复调用和超时后错误成功两条确定性检测规则；20–25分钟用正反例验证；25–30分钟保存规则版本、命中证据及人工复核结论。未执行不算通过。

## 12. 值得跟进
P0：[AutoFA](https://github.com/NVIDIA/AutoFA)；P1：[REE](https://arxiv.org/abs/2611.34646)。建议自建失败归因Prompt与检测器审查Skill；MCP记录调用结果与权限拒绝证据。知识图谱节点：Failure Taxonomy、Failure Discovery、Detector Validation、Independent Oracle。持续观察AutoFA稳定版及REE独立复现。

## 13. 我的备注
测试经理智能助手R4开发期间，建议独立维护失败归因测试集，不改变已定稿架构。先区分模型意图错误、LangGraph状态流转错误、业务工具错误、环境异常及验收器错误。资源有限时优先确定性规则，模型仅处理难以分类的样本。金融测试和MCP准入保留权限拒绝与业务副作用证据；Browser Agent检查页面状态与后端结果；安全日志审查先脱敏；测试计划先行定义失败类别、验收器及证据要求。

归档备注：已读取最近7篇实际归档（11月23–27、29–30日），28日文件404，结合历史归档中记录的28日主题排除；主题索引已读取，停留7月15日。WayToAGI缓存success，11月30日16:26:54+08:00，正文已读取。24小时检索扩展至7天；UltraTerminals原始数据卡未能核验，未入选。热度未独立核验。
