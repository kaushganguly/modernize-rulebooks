# Modernize rulebooks

Central standards for the GitHub Copilot modernization agent. These files stay in this repository. Do not copy them into application repositories.

The agent reads them during plan and execute when `portfolio_url` points here.

## Files

| File | What it decides |
| --- | --- |
| [rulebook/charter.md](rulebook/charter.md) | Scope and strategy: what is in bounds, and whether to rehost, replatform, or refactor. |
| [rulebook/targets.md](rulebook/targets.md) | Approved targets: framework versions, Azure services, and source-to-target mappings. |
| [rulebook/policies.md](rulebook/policies.md) | Enforceable standards: security, naming, required controls, and quality gates. |

## What a plan run produces

`modernize plan create` fetches the three files and writes the result into the app repository, not into this one.

```text
.github/modernize/<plan-name>/
├── plan.md
├── rulebook-compliance.md
└── .metadata/tasks.json
```

Review `plan.md` and `rulebook-compliance.md` before `modernize plan execute`. The compliance report maps each rule to a plan task.
