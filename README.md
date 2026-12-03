# HR salary proposal tool

An Excel tool that turns an interview into a salary proposal: it scores how well a candidate fits the job description, suggests an offer inside a market range, compares it with the candidate's current package, and lays everything out on one page for approval.

> **Data notice:** All names, IDs, pay figures and company details in this repo are fictional sample data created for this demo. No real employee, candidate or company data is included. The tool was rebuilt from scratch to show the method, in line with data-protection practice (e.g. PDPA).

> **Sample only.** Everything in this repository is invented: the company (Harbour Plant Pte Ltd), the candidate (Candidate A), the job requirements, the market ranges and every pay figure. Amounts are in sample currency units.

## Problem

Salary proposals for new hires were put together by hand each time: reading the CV against the job description, looking up market ranges, working out the current package, and writing a summary for the approver. It was slow, and two proposals for similar roles could be worked out in different ways.

## What was built / Approach

One Excel workbook with a fixed, step-by-step flow:

| Sheet | What it does |
|---|---|
| How to use | Short guide. Yellow cells are inputs, green cells are formulas. |
| Candidate & JD | Job requirements with a weight, a "must-have" flag and the level needed (1-5). The candidate is rated on each. The sheet works out a **fit score** (0-100%) and counts must-haves that are not fully met. |
| Market ranges | Salary range per role (P25 / P50 / P75). **In this sample the ranges are fictional.** The live tool uses published market survey ranges, which are not included here. |
| Package | Places the offer in the range from the fit score, applies a minimum increase over the current base pay, an optional cap at P75 and rounding, then compares **current vs proposed** pay (monthly and annual). |
| Proposal | A one-page summary (candidate, fit score, range, proposed pay, change, recommendation, sign-off lines), ready to print or save as PDF. |
| Settings | The rules: fit score for the bottom and top of the range, minimum increase, cap, rounding, passing fit score. |

How the offer is worked out (all visible in the `Package` sheet):

1. Position in range = (fit score - 50%) / (100% - 50%), kept between 0% and 100%.
2. Range-based offer = P25 + position x (P75 - P25).
3. Minimum offer = current base pay x (1 + minimum increase).
4. Proposed base pay = the higher of 2 and 3, capped at P75 if the setting is on, rounded.

The sample inputs are also in `sample-data/` as CSV files.

```
README.md
LICENSE
sample-data/candidate-sample.csv          (invented candidate and current package)
sample-data/job-requirements-sample.csv   (invented job requirements and ratings)
sample-data/market-ranges-sample.csv      (fictional ranges, not survey data)
workbook/hr-salary-proposal-tool.xlsx     (the tool, sample data only)
screenshots/                              (taken from the sample workbook)
```

## How AI was used

Julian designed and built the original tool. He uses Grok Bot and Claude Code in daily HR work to improve tools like this one. This public sample was rebuilt with Claude Code from synthetic data only.

## Result

Built and implemented. It scores candidate fit against a job description, places a suggested offer in sample market ranges, compares it with the current package, and produces a one-page proposal.

## Screenshots

Taken from the sample workbook (rendered with LibreOffice, so fonts may differ slightly from Excel).

**Candidate fit score**
![Candidate fit score](screenshots/01-candidate-fit-score.png)

**Sample market ranges (fictional)**
![Sample market ranges](screenshots/02-sample-market-ranges.png)

**Current vs proposed package**
![Current vs proposed package](screenshots/03-current-vs-proposed-package.png)

**One-page proposal**
![One-page proposal](screenshots/04-one-page-proposal.png)

## License

MIT - see [LICENSE](LICENSE).
