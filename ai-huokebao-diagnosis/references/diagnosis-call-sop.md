# AI获客宝客户诊断会 SOP

Use this reference when preparing a customer success 1V1 diagnosis, customer contact plan, or customer-health review.

Source: `AI获客宝客户诊断指南.docx`.

## Purpose

Run a structured diagnosis to help a customer understand:

- whether AI获客宝 is producing enough leads;
- whether leads are accurate enough;
- whether greeting emails are sent, delivered, opened, and replied to;
- which configuration or operation issue blocks results;
- what the customer and CSM should change next.

## Before the Diagnosis

### 1. Book the diagnosis

Priority contact: enterprise account admin or actual product owner.

Confirm:

- meeting time;
- backend access;
- Feishu/Tencent Meeting or remote meeting tool;
- customer’s current questions, suggestions, needs, and product feedback.

Suggested wording:

> 您好，看到咱们的 AI获客宝已使用了一段时间，为了帮助您更好地提升获客效果，我们可以安排一次免费的 1V1 健康诊断。我会带您全面复盘当前设置和效果，并提供具体优化建议。您看 XX 时间方便吗？

### 2. Understand the customer

Collect these fields before the call.

Customer business:

- main products and export categories;
- target markets, such as Europe/US, Southeast Asia, Middle East;
- product admin and actual users;
- new customer or old customer;
- current acquisition channels, such as exhibition, Google, social media, existing Fumamx usage.

Account and configuration:

- number of sender domains;
- whether daily quota is used up;
- domain health, downgrade, blacklist records;
- whether AI获客宝 is enabled normally;
- whether auto filing, auto assignment, and AI营销 linkage are enabled;
- mailbox count, mailbox activity, bounce frequency.

Customer usage data:

| Stage | Metrics |
|---|---|
| AI获客 | 开发到企业数量, 联系人数量, 发送域名配置成功数量, 60分以下企业数量, 已建档企业数量, 手动删除企业, 没有联系人企业, 最终可参与打招呼企业 |
| AI打招呼 | 已发送邮件企业, 已发送邮件, 已送达邮件企业, 已打开邮件企业, 已回复邮件数量 |
| AI营销 | 营销方案数量, 营销范围, 客户池, 客户营销类型, 是否运行, each layer’s sender/delivery/open/reply data |

Customer pain and expected outcome:

- no leads;
- no opens;
- no replies;
- no inquiries;
- does not know how to follow up;
- complains about server, quota, lead quality, email effect;
- wants quantity, precision, fast inquiries, or orders;
- wants training, custom configuration, or advanced setup.

Pre-fill this information into a diagnosis collection table before the meeting.

## During the Diagnosis

Suggested duration: 1 hour.

### Step 1: AI获客 diagnosis

Recommended time: 5-15 minutes.

Check task configuration:

| Checkpoint | Optimization |
|---|---|
| Is the official website clear and accessible? | Website content affects AI company profile judgment. |
| Are product keywords specific? | Use concrete product terms, e.g. `FDA认证冻干宠物食品`, not broad words like `礼品`. |
| Are other requirements filled in? | Detailed extra requirements are critical for precision. |
| Has the AI-generated company/buyer profile been reviewed and adjusted? | Guide customer to use natural language to adjust product keywords, certifications, countries, buyer types, company size, and exclusions. |

Check AI获客 result:

| Checkpoint | Reference line | Action |
|---|---:|---|
| Daily developed leads | 80-120 | If below, check whether scope is too narrow or task is near 5000-company cap. |
| 60+ score leads share | 50%+ | If below, record and escalate to product/operation owner. |
| 60-80 score precision | 80%+ | If below, first check keywords, then company information and buyer profile. |
| 80+ score precision | 90%+ | If below, first check keywords, then company information and buyer profile. |

Important: these are operation-manual reference lines. If customer dataset is large enough, use data-derived internal diagnosis lines from SKILL.md and label the source.

### Step 2: AI打招呼 diagnosis

Recommended time: 10-20 minutes.

| Checkpoint | Reference line | Possible cause | Action |
|---|---:|---|---|
| 已打招呼数量 | should be close to eligible 60+ leads | already filed customers, same-day/T-1 leads waiting, task reset | confirm eligible pool, created date, task reset history |
| 触达率 | 65%+ reference | domain blacklisted, sender irregularity, illegal content, invalid mailbox | inspect failure reasons and domain health |
| 打开率 | 20%-25%+ reference | weak subject, wrong send time, target mismatch | improve subject, product wording, target role, send time |
| 询盘 | roughly 1 inquiry per 1000 reached as observation | weak content value, unclear CTA, not reaching key person, auto replies | review reply content, body, CTA, recipient role |
| Inquiry email content | must be reviewed manually | reply may be invalid or auto reply | classify reply into valid inquiry/invalid |

### Step 3: Build follow-up actions

For every issue, define:

- problem;
- evidence;
- likely cause;
- owner;
- action;
- deadline;
- metric to check after 7/14/30 days.

Example:

| Problem | Evidence | Action |
|---|---|---|
| Low daily development | 日均 <80 | Add product synonyms, application terms, target countries; loosen buyer type if too strict. |
| Low greeting pool | 可打招呼率 low, 60分以下 high | Refine keywords and buyer profile; add exclusions for irrelevant industries. |
| Not started sending | 可打招呼 >0, 发送=0 | Check sender domain, sender account, reply mailbox, SOP, templates, task status. |
| Low delivery | 触达率 low | Pull delivery failure reasons; check invalid address, domain/IP rejection, blacklist. |
| Low open | 送达够但打开低 | Rewrite subject; include product keyword, country/industry relevance, recipient variable. |
| Open but no reply | 打开>=100, 回复=0 | Rewrite body, CTA, quotation/sample prompt, second/third-round follow-up. |

## Diagnosis Talk Tracks

### When the customer says “没有潜客”

> 我们先不直接判断产品有没有开发能力，先看日均开发量和 7 天均值。如果日均低于 80，通常要检查关键词是否太窄、目标市场是否太少、排除规则是否过严，或者任务是否接近 5000 家上限。

### When the customer says “客户不准”

> 需要拆成两层看：一是开发数量够不够，二是质量是否达标。我们会看 60 分以下占比、60-80 分样本精准度、80 分以上样本精准度。如果低分比例高，先优化关键词、目标客户画像和排除规则。

### When the customer says “为什么没有发送”

> 不是所有开发到的潜客都会直接打招呼。系统会先判断评分、联系人、建档状态、删除/拉黑、发送窗口和域名额度。我们先看可打招呼池，再排查发件人、回复地址、SOP、模板和任务状态。

### When the customer says “为什么触达低”

> 触达低时，第一步不是改标题，而是看邮件是否成功送达。常见原因包括地址不存在、服务器不可达、IP/域名被拒、黑名单、垃圾邮件过滤、发件人或收件人被拒。需要先拉未触达原因。

### When the customer says “打开了但没有询盘”

> 打开说明标题和人群有一定吸引力，但回复取决于正文价值、CTA、报价/样品引导、二三轮跟进和业务员承接。我们需要复盘正文内容和后续跟进，而不是只看打开率。

## After the Diagnosis

Output a concise action record:

1. 当前客户卡在哪一环节.
2. 证据是什么.
3. 本周要改什么.
4. 谁负责.
5. 7/14/30 天后看什么指标.

Recommended follow-up metrics:

- 日均开发潜客
- 可打招呼率
- 60分以下占比
- 发送率
- 触达率
- 打开率
- 回复数/有效询盘数
- AI营销是否开启 and whether existing customers are being nurtured

