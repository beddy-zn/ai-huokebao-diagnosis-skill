# Publishing Guide

## Suggested Repository Name

`ai-huokebao-diagnosis-skill`

## GitHub Web Publishing

1. Open GitHub and create a new public repository named `ai-huokebao-diagnosis-skill`.
2. Do not initialize it with a README, because this package already contains one.
3. From this local folder, add the GitHub remote:

```bash
git remote add origin https://github.com/<your-org-or-user>/ai-huokebao-diagnosis-skill.git
git branch -M main
git push -u origin main
```

## GitHub CLI Publishing

If GitHub CLI is installed and authenticated:

```bash
gh repo create ai-huokebao-diagnosis-skill --public --source=. --remote=origin --push
```

## Release Checklist

- [ ] Confirm the repository is public.
- [ ] Confirm `README.md` installation commands use the final GitHub owner name.
- [ ] Confirm no customer raw data files were added.
- [ ] Confirm no credentials, tokens, or local-only paths were added.
- [ ] Confirm `ai-huokebao-diagnosis/SKILL.md` is visible at repository root level under the skill folder.

