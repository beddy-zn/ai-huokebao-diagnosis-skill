---
name: ai-huokebao-diagnosis
description: Diagnose Fumamx/孚盟 AI获客宝 customer usage data and create customer-success actions, boss-facing reports, sales focus analysis, customer contact lists, and product-operation SOPs. Use when the user provides AI获客宝 Excel/Word data or asks about 日均开发潜客、可打招呼、60分以下、无联系人、发送率、触达率、打开率、询盘/回复、行业适配、客户分层、客成诊断、第二期数据、研发补数、客户联系清单、或AI获客宝客户诊断指南/skill.
---

# AI获客宝客户诊断

Use this skill to diagnose AI获客宝 customer usage as a business operator, not only as a spreadsheet calculator. The output must answer: product value, suitable customer types, where each customer is stuck, why inquiries happen or do not happen, and what sales/customer success should do next.

## Quick Start

1. Inspect all sheets and columns before analysis.
2. Confirm data scope, period, and whether internal accounts are included.
3. Remove internal/related entities when the task is for real customer diagnosis: names containing `孚盟`, `孚荃`, `焦点科技`, or user-provided internal names.
4. Calculate platform totals and customer-level metrics.
5. Diagnose by funnel order, not by isolated指标.
6. Separate confirmed facts, inferred judgments, and missing data.
7. Output business actions: who to contact, why, and what to say.

## Reference Files

Load these only when needed:

- `references/metric-cheatsheet.md`: metric formulas and common thresholds.
- `references/diagnosis-call-sop.md`: customer success 1V1 diagnosis meeting workflow, pre-call checklist, and call flow. Use when the user asks how to contact customers, run diagnosis meetings, or train customer success/sales.
- `references/customer-facing-report.md`: professional customer-facing diagnosis report structure for sales/CSM conversations. Use when the user asks for a report that can be shown to a customer before or during a sales/customer-success meeting.

## Core Funnel

Analyze in this order:

1. 开发潜客: can the product produce enough potential companies?
2. 可打招呼: how many developed companies can enter greeting?
3. 潜客质量: 60分以下占比、无联系人占比、已建档/删除/拉黑.
4. 发送: is the customer actually using the available greeting pool?
5. 触达: are sent emails delivered?
6. 打开: are recipients interested enough to open?
7. 回复/询盘: are opens converting into replies or validated inquiries?
8. 建档/跟进/AI营销: is the lead being converted into long-term customer assets?

## Required Metrics

Use total-based rates for platform-level judgment:

- 可打招呼率 = 可打招呼数 / 开发潜客数
- 60分以下占比 = 60分以下潜客数 / 开发潜客数
- 无联系人占比 = 无联系人潜客数 / 开发潜客数
- 发送率 = 已发送企业数 / 可打招呼数
- 触达率 = 已触达企业数 / 已发送企业数
- 打开率 = 已打开企业数 / 已触达企业数
- 打开后回复率 = 回复数 / 已打开企业数
- 发送到回复率 = 回复数 / 已发送企业数
- 触达到回复率 = 回复数 / 已触达企业数

When a denominator is 0, do not calculate a rate; mark it as `不可计算`.

## Diagnostic Thresholds

Use two kinds of thresholds and label them clearly:

### Data-derived internal diagnosis lines

Use when enough customer data is available. Calculate distribution by customer: average, median, P25, P75, P90. Explain percentiles in plain language: sort all customers from low to high; P25 is the level around the bottom 25%; P75 is the level around the top 25% threshold.

Default internal lines from prior AI获客宝 analysis:

| Metric | Diagnosis |
|---|---|
| 日均开发潜客 | `<80` 供给不足; `80-120` 合理; `120-160` 偏高但可接受; `160+` 需复核 |
| 可打招呼率 | `<20%` 明显偏低; `20%-28%` 低于整体; `28%-40%` 正常; `40%+` 较好 |
| 60分以下占比 | `<50%` 较好; `50%-67%` 可接受; `67%-75%` 偏高; `75%+` 明显偏高 |
| 发送率 | `=0` 未启动; `0%-50%` 执行不足; `50%-80%` 可提升; `80%+` 执行充分 |
| 触达率 | `<70%` 明显偏低; `70%-75%` 预警; `75%-80%` 常规; `80%+` 较好 |
| 打开率 | `<30%` 明显偏低; `30%-38%` 低于整体; `38%-44%` 常规; `44%+` 较好; `50%+` 优秀 |
| 打开后回复 | 打开`>=50`且回复`=0`预警; 打开`>=100`且回复`=0`为打开后未转化; 打开`>=200`且回复`=0`高优先级复盘 |

### Operation-manual reference lines

Use for customer success meetings and onboarding guidance, especially when sample data is small:

- 日均开发: `80-120` 家企业 as initial reference.
- 60分以上潜客占比: 操作手册建议关注是否超过 `50%`.
- 60-80分潜客精准度: 操作手册参考 `80%+`.
- 80分以上潜客精准度: 操作手册参考 `90%+`.
- 触达率: 操作手册参考 `65%+`; internal analysis may use stricter `70%-80%`.
- 打开率: 操作手册参考 `20%-25%+`; internal analysis may use stricter distribution lines.
- 询盘观察: 操作手册可用“每1000个触达至少观察到1个询盘”作为沟通口径, but do not promise it as a guarantee.

Always state which threshold source is being used.

## Segment Customers for Customer Success

When the user asks whom to contact, produce a customer contact list with reason and talk track.

Recommended segments:

| Segment | Rule | Action |
|---|---|---|
| 表现好-有回复/询盘近似 | 回复数 > 0 | Confirm inquiry quality; collect case; study keywords, title, SOP, and follow-up |
| P0-未启动发送 | 可打招呼 > 0 and 已发送 = 0 | Contact immediately; check domain, sender, reply mailbox, SOP, template, task status, permissions |
| P1-发送执行不足 | 已发送 > 0 and 发送率 < 50% | Push usage rhythm; check domain quota, manual pause, template completeness |
| P1-触达异常 | 已发送 >= 50 and 触达率 < 70% | Request delivery failure reasons; check address inexistence, IP/domain rejection, blacklists |
| P1-打开偏低 | 已触达 >= 50 and 打开率 < 30% | Optimize subject, target role, send time, product wording |
| P1-打开后未回复 | 已打开 >= 100 and 回复 = 0 | Rewrite body, CTA, quotation/sample prompt, second/third round follow-up |

Export contact lists as Excel when useful. Include:

- 联系类型
- 优先级
- 客户名称
- company_id
- 核心指标
- 诊断原因
- 建议联系目的
- 建议沟通重点

## Diagnose Each Funnel Stage

### 开发潜客

Judge whether supply is enough. If 日均开发 `<80`, check keywords, target countries, buyer type, company size, exclusions, and whether the task is near the 5000-company cap. If 日均开发 `>160`, check whether broad terms are generating low-quality leads.

Conclusion pattern:

> 开发数量是否达标，不只和行业有关，更和主营产品清晰度、关键词、目标市场、排除规则和任务阶段有关。

### 可打招呼

可打招呼 is the first quality gate. Analyze it together with:

- 60分以下占比
- 无联系人占比
- 已建档/删除/拉黑
- 任务重设 or newly created leads waiting for send window

Do not infer 可打招呼 as `开发 - 60分以下 - 无联系人`; these fields can overlap and system rules may include other filters. Use the system-provided 可打招呼 field when available.

### 发送

Sending is usage execution. Low sending does not always mean the customer is lazy. Check sender domain, sender account, reply mailbox, SOP, template, task status, permissions, domain quota, and whether the customer paused sending.

### 触达

If 触达 is low, do not optimize subject first. First inspect delivery failure reasons:

- 地址不存在
- 服务器不可达
- IP/域名被拒
- 黑名单/取消订阅
- 垃圾邮件/反垃圾拦截
- 发件人/收件人被拒
- 域名不足 or sending queue

### 打开

Opening reflects interest and message attractiveness after delivery. Analyze subject, template, product specificity, recipient role, target country, send time, batch, and round.

If only open count is available by batch/round but delivered count is missing, say:

> 只能判断打开贡献，不能判断打开率，因为缺少触达分母。

### 回复/询盘

Treat reply count as inquiry approximation unless the dataset includes validated inquiry status.

Required caveat:

> 回复不等于有效询盘。需要结合回复内容判断是否为采购咨询、报价/样品需求、自动回复、拒绝、退订或无效回复。

Analyze:

- Total replies after cleaning internal accounts.
- Customers with replies.
- Reply concentration: Top 5/10/20 customers.
- Replies by batch and round.
- Ratio estimates: sent/reply, reached/reply, opened/reply.
- Correlation with sent, reached, opened, callable, and daily development.

Use “effective scale” language:

> 回复数量更依赖有效规模，即发送、触达、打开是否跑起来；回复率更依赖潜客精准度、标题、正文、CTA 和跟进承接。

## Sales Focus Logic

Prioritize sales targets with:

- 外贸属性强
- 产品明确
- B2B采购场景清晰
- 目标买家容易定义
- 主营产品可被关键词准确表达
- 愿意持续发送 and has staff to follow up
- 可打招呼率高
- 低分占比可控

Default priority industries, subject to data validation:

- 机械/工业设备
- 五金/金属制品
- 化工/橡塑/新材料
- 食品/农产品/生物
- 纺织/服装/箱包
- 家居/日用品/厨具

Treat `泛进出口/商贸` and `暂无法识别` as labels needing manual主营业务 review.

## Data Quality Checks

Always check anomalies:

- 可打招呼数 = 0
- 已发送数 > 可打招呼数
- 已触达数 > 已发送数
- 已打开数 > 已触达数
- 回复数 > 已打开数
- internal accounts not removed
- broad industry labels not refined

For every anomaly, output:

- 企业名称
- 行业 if available
- 开发潜客
- 可打招呼
- 已发送
- 已触达
- 已打开
- 回复
- 异常类型
- 可能原因

## Reporting Templates

### Boss-facing report

Use:

1. 一句话结论
2. 数据口径 and cleaning rules
3. 全链路总览
4. 关键断点
5. 询盘/回复分析
6. 行业 and representative companies
7. 客户分层诊断
8. Sales/customer success/product actions
9. Missing data and risk boundaries

Tone: objective, concise, business-facing. Put conclusions before tables. Avoid overpromising.

### Customer success contact list

Use:

1. Summary counts by segment.
2. Excel workbook with sheets: 总览, 综合联系清单, 表现好_有询盘, P0_未启动发送, P1_发送执行不足, P1_触达异常, P1_打开偏低, P1_打开后未回复, 全量客户汇总.
3. Include talk tracks for each segment.

### Customer-facing diagnosis report

When the output is for sales or CSM to show a customer, read `references/customer-facing-report.md`.

Principles:

1. Do not expose internal labels such as `P0/P1`, platform-wide customer ranking, or “low quality customer” wording.
2. State the customer’s current situation in neutral business language.
3. Put one page of conclusions before detailed metrics.
4. Show only metrics that support an action.
5. Every issue must map to a next-step action and an expected follow-up metric.
6. Separate confirmed facts from suggested checks.

Default customer-facing structure:

1. 诊断结论摘要
2. 当前获客链路表现
3. 做得好的地方
4. 主要提升空间
5. 优化建议 and 7/14/30-day follow-up plan
6. Meeting talk track

### R&D data requests

Ask for:

- 未触达原因 by customer/date/domain/reason.
- 打开 analysis by batch/round/title/template/send time/recipient role, with delivered denominator and unique open count.
- 回复内容 classification: valid inquiry, purchase intent, quotation/sample, auto reply, rejection, unsubscribe, invalid.
- 未发送原因: domain, sender, reply mailbox, SOP, template, task status, permissions, customer pause.

## Customer Diagnosis Meeting

When the user asks for 客户诊断, 联系客户, 客成 SOP, or training CSMs, read `references/diagnosis-call-sop.md`.

Core meeting flow:

1. Pre-call: collect company product, target market, users, channels, account setup, pain points, and data.
2. During call: diagnose AI获客 configuration, result quality, AI打招呼 delivery/open/reply, then AI营销/建档 follow-up.
3. After call: output action list, owner, deadline, expected metric improvement, and follow-up date.
