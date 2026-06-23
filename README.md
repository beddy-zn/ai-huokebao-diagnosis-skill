# AI Huokebao Diagnosis Skill

`ai-huokebao-diagnosis` is a Codex skill for diagnosing AI获客宝 customer usage data.

It helps sales, customer success, and product operations teams analyze:

- whether lead discovery volume is sufficient;
- whether developed leads can enter the greeting pool;
- lead quality issues such as low score and missing contacts;
- sending, delivery, open, reply, and inquiry bottlenecks;
- customer segmentation and CSM contact priorities;
- boss-facing reports, customer-facing diagnosis reports, and follow-up SOPs.

## What This Skill Is For

Use this skill when you have AI获客宝 Excel or Word data and need to answer business questions such as:

1. Is AI获客宝 producing enough usable leads?
2. Where is a customer stuck: development, greeting eligibility, sending, delivery, opening, or reply?
3. Which customers should customer success contact first?
4. What should sales, CSM, product, or R&D do next?
5. How should a customer-facing diagnosis report be written?

## Repository Structure

```text
ai-huokebao-diagnosis/
  SKILL.md
  agents/
    openai.yaml
  references/
    metric-cheatsheet.md
    diagnosis-call-sop.md
    customer-facing-report.md
```

## Installation

Clone this repository and copy the skill folder into your Codex skills directory.

### Windows PowerShell

```powershell
git clone https://github.com/<your-org-or-user>/ai-huokebao-diagnosis-skill.git
Copy-Item -Recurse -Force ".\ai-huokebao-diagnosis-skill\ai-huokebao-diagnosis" "$env:USERPROFILE\.codex\skills\ai-huokebao-diagnosis"
```

### macOS / Linux

```bash
git clone https://github.com/<your-org-or-user>/ai-huokebao-diagnosis-skill.git
mkdir -p ~/.codex/skills
cp -R ai-huokebao-diagnosis-skill/ai-huokebao-diagnosis ~/.codex/skills/
```

Restart Codex after installation so the skill list refreshes.

## Example Prompts

```text
调用 ai-huokebao-diagnosis skill，帮我诊断这份 AI获客宝客户使用数据，输出老板汇报版报告。
```

```text
调用 ai-huokebao-diagnosis skill，筛选表现好、有询盘，以及产品没用起来的客户，生成客成联系清单。
```

```text
调用 ai-huokebao-diagnosis skill，基于客户数据生成一份客户沟通版诊断报告和沟通话术。
```

## Important Notes

- The diagnostic thresholds in this skill are internal operating reference lines, not universal industry standards.
- Reply count should not be treated as a confirmed valid inquiry unless reply content has been classified.
- When diagnosing real customer data, remove internal or demo accounts before drawing conclusions.
- The skill is designed to separate confirmed facts, inferred judgments, and missing data.

## Public Release Check

This public package contains:

- diagnostic logic;
- metric formulas;
- reporting templates;
- customer success SOP references.

This public package does not include:

- original customer Excel files;
- customer contact details;
- private credentials;
- local machine paths;
- GitHub tokens or API keys.

## License

MIT License. See [LICENSE](LICENSE).

