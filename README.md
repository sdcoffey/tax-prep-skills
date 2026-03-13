# Tax Prep Skills

This repo contains Codex skills for conservative, source-cited tax prep workflows.

Right now it includes one skill, `federal-tax-prep`, focused on straightforward U.S. individual federal income tax returns for tax year 2025. The skill is designed to help with filing requirement checks, filing status selection, standard-vs-itemized deduction comparisons, core credit evaluation, and creation of a clear filing checklist from common taxpayer documents.

## What's Included

- `federal-tax-prep/SKILL.md`: the main workflow and operating instructions for the skill
- `federal-tax-prep/references/tax-year-2025-federal.md`: quick-reference tax-year values and filing thresholds
- `federal-tax-prep/references/irs-guides.md`: index of the main IRS forms, instructions, and publications used by the skill
- `federal-tax-prep/references/irs-downloads/`: cached IRS source material and PDFs
- `federal-tax-prep/assets/forms/f1040-fillable.pdf`: fillable Form 1040 asset for document-driven workflows

## Skill Scope

The current skill is intentionally narrow:

- Federal individual returns only
- Simple 1040/1040-SR workflows and common schedules
- Common credits such as Child Tax Credit, EITC, and Child and Dependent Care Credit
- Audit-friendly output with assumptions, computed values, and IRS citations

It is not intended for more complex scenarios like multi-state returns, rental activity, advanced capital transactions, foreign reporting, trusts/estates, or nuanced legal interpretation without an explicit pause and review.

## How To Use It

Use this repo in a Codex environment that supports local skills, then invoke the `federal-tax-prep` skill when you want help with a simple 2025 federal filing workflow.

Typical use cases:

- determine whether someone is required to file
- choose the likely filing status
- organize W-2 and 1099 inputs into a 1040-oriented summary
- compare standard deduction against itemizing
- estimate tax, credits, payments, and expected refund or balance due
- produce a filing checklist with required forms and missing information

## Repo Layout

```text
.
├── README.md
└── federal-tax-prep/
    ├── SKILL.md
    ├── assets/
    │   └── forms/
    └── references/
        ├── irs-guides.md
        ├── tax-year-2025-federal.md
        └── irs-downloads/
```

## Maintenance Notes

If this repo expands or rolls to a new tax year, the main things to refresh are:

- annual thresholds, deduction amounts, and credit values
- IRS instructions and publication links
- downloaded IRS PDFs and supporting guidance
- any scope notes affected by tax law changes

## Important Note

This project is for informational workflow support, not legal or tax advice. Final filing decisions should be reviewed against the latest IRS instructions, and users with complex situations should consult a licensed tax professional.
