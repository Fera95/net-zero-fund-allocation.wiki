# Net Zero Fund Allocation — Analytics Technical Assessment

A Databricks → Tableau pipeline that recommends how to allocate a fictional £50M, 3-year UK Net Zero fund across local authorities, built for the Senior Specialist Analytics Developer technical assessment.

## Project at a Glance

- **Fund:** £50M over 3 years, split across 3 lanes — Emissions Reduction, Renewable Deployment, Waste & Circular Economy
- **Pipeline:** Databricks (Bronze → Silver → Gold) feeding a Tableau Public dashboard
- **Deadline:** 7 calendar days from receipt, one ZIP submission
- **Architecture:** Clean Architecture (framework-free `domain` + `use_cases`) with a Screaming root package name

## Repository Structure

```
net_zero_fund_allocation/
├── domain/        # Entities — pure Python, zero deps
├── use_cases/     # Priority index, allocation, QC — unit-tested without Databricks/Tableau
├── ports/         # Interfaces adapters implement
├── adapters/      # Databricks (PySpark), Tableau (Hyper API), local file IO
├── reporting/     # Written Summary + AI-usage log helpers
└── tests/
```

## Wiki Pages

- [Databricks and Tableau Setup](Databricks-and-Tableau-Setup) — first-timer walkthrough for both tools, plus the "running behind" triage list

## Planning Documents

Drafted before any code was written; not checked into this repo, kept here as reference:

- [Analytics Services Technical Assessment — TDD/SDD First Analysis](https://claude.ai/artifact/71nJjzUu8tT4K46iYPhn3c) — requirements read-through, black-box and phase diagrams
- [Solution BPMN — Proposed Technical Architecture](https://claude.ai/artifact/UVDkjeLVmrLwSN34ntaM1x) — the Bronze/Silver/Gold → Tableau → packaging flow
- [Package Diagram — Solution Components](https://claude.ai/artifact/4zwWnYnRSkQvf3SE18Up1v) — domain/use_cases/ports/adapters, with Input/Process/Output/Constraints per package
- [Execution Plan — Kanban Backlog, Roadmap & First Steps](https://claude.ai/artifact/8egJQKuWr8MTLxYCPT3VTp) — the 24-story, 6-day backlog this repo's Issues are built from

## Progress Tracking

Issues carry an `epic:*` label (`setup`, `discovery`, `databricks`, `tableau`, `docs`, `senior-addendum`) and a `day:*` label (`1`–`6`). Filter the repository's Project board by `day` to see what's in scope for today.
