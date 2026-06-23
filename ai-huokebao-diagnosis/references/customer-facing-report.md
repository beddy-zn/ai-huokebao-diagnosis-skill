# AI获客宝客户沟通版诊断报告

Use this reference when creating a professional report for sales or customer success to show a customer before/during a diagnosis meeting.

## Positioning

This report is not an internal boss report and not a data audit memo. It should help the customer understand:

1. whether AI获客宝 is producing usable leads;
2. where the customer is currently blocked;
3. what should be adjusted next;
4. what metric should be checked after optimization.

Avoid internal wording:

- Do not write `P0/P1`.
- Do not call the customer “low quality” or “not using the product”.
- Do not compare the customer harshly against all customers unless the user explicitly asks.
- Do not promise inquiries from a fixed volume of delivery/opening.

Use neutral wording:

- `当前主要提升空间`
- `建议优先排查`
- `建议下一步优化`
- `已具备基础，需要继续提升转化`

## Recommended Layout

### Page 1: Executive Summary

Purpose: let the customer understand the diagnosis within 30 seconds.

Include:

- Customer name and diagnosis period.
- One-sentence conclusion.
- Three status cards: `获客供给`, `邮件触达`, `打开与回复`.
- Overall diagnosis: `健康`, `可提升`, or `需重点优化`.
- Next meeting objective.

Template:

```markdown
# AI获客宝使用健康诊断

客户：{客户名称}
诊断周期：{开始日期} - {结束日期}

## 一句话结论
{用一句话说明当前产品是否跑起来、主要卡点在哪里、下一步先改什么。}

| 模块 | 当前表现 | 判断 | 下一步 |
|---|---:|---|---|
| 获客供给 | 日均开发 {x} 家 | {达标/偏低/偏高需复核} | {关键词/国家/画像建议} |
| 可打招呼 | 可打招呼率 {x}% | {较好/正常/偏低} | {质量优化建议} |
| 发送触达 | 发送率 {x}%，触达率 {x}% | {已启动/需排查} | {发送配置/退信原因建议} |
| 打开回复 | 打开率 {x}%，回复 {x} | {有兴趣/未转化} | {标题/正文/跟进建议} |
```

### Page 2: Funnel Snapshot

Purpose: show the customer the full path from lead discovery to reply.

Use a simple funnel table.

```markdown
## 当前获客链路表现

| 环节 | 当前数据 | 说明 |
|---|---:|---|
| 开发潜客 | {开发数} 家 | 系统累计找到的潜在客户 |
| 可打招呼 | {可打招呼数} 家，{可打招呼率}% | 能进入邮件触达池的客户 |
| 已发送 | {发送数} 家，发送率 {发送率}% | 已真正使用的客户资源 |
| 已触达 | {触达数} 家，触达率 {触达率}% | 邮件成功送达的客户 |
| 已打开 | {打开数} 家，打开率 {打开率}% | 对邮件有初步兴趣的客户 |
| 已回复 | {回复数} 家 | 需要进一步判断是否为有效询盘 |
```

Rules:

- Explain each metric in one sentence.
- If no reply, avoid saying “没有效果”; say “目前尚未形成回复，需要复盘打开后的内容承接”.
- If reply data lacks content classification, add: `回复不等于有效询盘，后续需结合回复内容判断。`

### Page 3: What Is Working

Purpose: build objective trust before discussing problems.

Write 2-4 strengths only. Use evidence.

Example:

```markdown
## 做得好的地方

1. 开发数量已达标  
   当前日均开发 {x} 家，处在 {80-120/合理/偏高但可接受} 区间，说明系统具备持续挖掘潜客的能力。

2. 可打招呼池基础较好  
   可打招呼率 {x}%，说明开发出来的潜客中，有相当一部分可以进入触达流程。

3. 启动发送后的执行较稳定  
   在实际发送期，发送率达到 {x}%，说明配置完成后，客户具备持续使用基础。
```

### Page 4: Main Improvement Areas

Purpose: make problems specific and actionable.

Use this table.

```markdown
## 主要提升空间

| 问题 | 数据证据 | 可能原因 | 建议动作 |
|---|---|---|---|
| {问题1} | {指标和数值} | {原因假设} | {可执行动作} |
| {问题2} | {指标和数值} | {原因假设} | {可执行动作} |
| {问题3} | {指标和数值} | {原因假设} | {可执行动作} |
```

Common issue mapping:

| Data pattern | Customer-facing wording | Action |
|---|---|---|
| 日均开发 <80 | 潜客供给偏少 | 扩关键词、产品别名、目标国家、买家类型 |
| 日均开发 >160 and low score high | 开发范围可能偏宽 | 收窄关键词、增加排除词、复核目标客户画像 |
| 可打招呼率 low | 可触达客户池偏小 | 优化关键词、联系人覆盖、评分规则 |
| 发送率 =0 | 当前尚未启动邮件触达 | 检查域名、发件账号、回复邮箱、模板、任务状态 |
| 发送率 low | 可打招呼资源尚未充分使用 | 建立固定发送节奏，检查发送额度 |
| 触达率 low | 邮件送达基础需要排查 | 拉取未触达原因，检查地址、域名/IP、黑名单 |
| 打开率 low | 邮件吸引力或人群匹配需优化 | 优化标题、发送时间、联系人职位、模板首屏 |
| 打开>=100 and reply=0 | 有打开但尚未转化为回复 | 复盘正文卖点、CTA、报价/样品引导、二三轮跟进 |

### Page 5: Action Plan

Purpose: turn diagnosis into CSM/customer joint action.

```markdown
## 建议优化动作

| 优先级 | 动作 | 负责人 | 观察周期 | 复看指标 |
|---|---|---|---|---|
| 高 | {动作1} | {客户/客成/研发} | 7天 | {指标} |
| 中 | {动作2} | {客户/客成} | 14天 | {指标} |
| 中 | {动作3} | {客户/客成} | 30天 | {指标} |
```

Default action plan:

1. 7 days: fix configuration and obvious blockers.
2. 14 days: optimize keywords, subject, content, and sending rhythm.
3. 30 days: review delivery/open/reply changes and decide next iteration.

### Page 6: Meeting Talk Track

Purpose: give sales/CSM a spoken script after showing the report.

Template:

```markdown
从数据看，咱们现在不是简单的“系统有没有开发客户”的问题。系统已经开发了 {开发数} 家潜客，日均 {日均开发} 家，说明获客供给是有基础的。

当前更需要重点优化的是后半段：{主要卡点1}、{主要卡点2}、{主要卡点3}。

所以这次建议我们不泛泛讨论效果，而是把问题拆到具体环节：
第一，确认开发关键词和目标客户画像是否准确；
第二，排查邮件未触达的具体原因；
第三，复盘打开后为什么还没有形成回复，并优化正文卖点、报价/样品引导和后续跟进。

我们建议先按 7/14/30 天做一轮优化复盘，重点看 {复看指标1}、{复看指标2}、{复看指标3} 是否改善。
```

## Visual Style Guidance

If creating Word/HTML/PPT:

- Use one customer-facing title page.
- Use 4-6 pages/sections, not a long technical report.
- Use red/amber/green status tags sparingly.
- Use tables more than paragraphs.
- Put conclusions before evidence.
- Keep every issue tied to a next action.
- Do not include backend-only field explanations unless needed.

## Minimum Required Data

Required:

- customer name;
- diagnosis period;
- developed company count;
- callable company count;
- sent company count;
- delivered company count;
- opened company count;
- reply/inquiry count.

Useful but optional:

- low-score company count;
- no-contact company count;
- sender domain count and health;
- undelivered reason distribution;
- title/template/batch/round data;
- reply content classification.

If optional fields are missing, mark them as `待补充`, not guessed.
