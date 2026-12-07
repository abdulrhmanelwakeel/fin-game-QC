# Fin-Game — Mobile Application QA

![Type](https://img.shields.io/badge/QA-Manual%20Testing-blue)
![Test%20Cases](https://img.shields.io/badge/Test%20Cases-1%2C536-success)
![Defects](https://img.shields.io/badge/Defects%20Logged-41-critical)
![Platform](https://img.shields.io/badge/Platform-Mobile%20(Android%20%7C%20iOS)-lightgrey)
![Language](https://img.shields.io/badge/Localization-Arabic%20%7C%20English-informational)

Manual QA deliverables for **Fin-Game** — a gamified financial-literacy mobile app aimed
at improving financial literacy among young users in Egypt (MVP: *Learn → Simulate → Earn
Points*). This repository contains the full test-case suite, the defect log, and the
requirements specification the testing was traced against.

> **Discipline:** functional & non-functional testing, requirements-based test design,
> execution, defect reporting, and regression testing across all 7 product epics.

---

## Product under test

Fin-Game teaches financial concepts through educational videos, quizzes, and a simplified
virtual-money investment simulator, with a points/leaderboard gamification layer. Testing
was organized around the SRS epics:

1. **User Management** — registration, login/logout, profile, edit profile, language (AR/EN), password recovery
2. **Learning Content** — video upload/management, browse by category, playback, completion tracking, reward points
3. **Investment Simulator** — virtual EGP 100,000 balance, buy/sell stocks, portfolio, P&L, admin stock pricing
4. **Quiz System** — quiz creation/management, MCQs, taking quizzes, scoring, history, edit/delete
5. **Points System** — points accounts, earning from videos/quizzes/simulator, balance, history, level progression
6. **Leaderboard** — global ranking, top 10, personal rank, real-time updates, admin view
7. **Admin Dashboard** — admin auth, user/content/quiz/simulator management, leaderboard monitoring

Full requirements are in [`docs/Fin-Game_SRS_V1_0.pdf`](docs/Fin-Game_SRS_V1_0.pdf).

---

## Test execution summary

| Metric | Result |
|---|---:|
| Total test cases designed | **1,536** |
| ✅ Passed | 442 |
| ❌ Failed | 61 |
| ⏸️ Blocked | 979 |
| 🚫 Cancelled | 3 |
| **Pass rate (of executed)** | **~88%** |
| Defects logged | **41** |

> The large **Blocked** count reflects the MVP build stage — many designed cases cover
> features that were not yet available to execute against. Test design ran ahead of the
> build so coverage was ready as features landed. Pass rate is measured over executed
> cases (Passed vs. Failed).

## Coverage by test type

| Test type | Cases |
|---|---:|
| Functional | 1,483 |
| Non-functional | 53 |

## Coverage by priority

| Priority | Cases |
|---|---:|
| High | 1,032 |
| Medium | 453 |
| Low | 51 |

---

## Defect summary

41 defects were logged during test execution. Breakdown by **stage** and **label**:

| Testing stage | Count |  | Label | Count |
|---|---:|---|---|---:|
| Functional Testing | 27 |  | Code Error | 37 |
| Regression Testing | 13 |  | Enhancement | 3 |
| Requirements Validation | 1 |  | Missing Requirement | 1 |

Status: **40 Done** (fixed/verified) · 1 Backlog.

A GitHub-readable defect list — with descriptions for the top issues — is in
[`reports/bug-report-summary.md`](reports/bug-report-summary.md). The complete log is in
[`bug-reports/FinGame_Bug_Report.xlsx`](bug-reports/FinGame_Bug_Report.xlsx).

**Examples of defects found:**

- **Videos do not grant points or update completion status on iOS** (regression) — broke the core reward loop
- **Parent Phone field accepts invalid-length numbers** without validation (profile)
- **Academic Year dropdown shows school levels when "University" is selected** (form logic)
- **Feature 2.1 missing information** — gap caught during requirements validation

---

## Repository structure

```
fin-game-qa/
├── README.md                        ← you are here
├── test-cases/
│   └── FinGame_Test_Cases.xlsx      ← 1,536 cases: execution, retesting & regression tracking
├── bug-reports/
│   └── FinGame_Bug_Report.xlsx      ← full defect log (stage, label, status, sprint, dates)
├── reports/
│   └── bug-report-summary.md        ← defect list rendered for GitHub
└── docs/
    └── Fin-Game_SRS_V1_0.pdf        ← software requirements specification (context)
```

## How to read this repo

1. Start with the **[defect summary](reports/bug-report-summary.md)** — it renders directly here on GitHub.
2. Open **`test-cases/`** for the full test design and execution results (download to view in Excel).
3. Use **`docs/Fin-Game_SRS_V1_0.pdf`** to see the requirements each case was written against.

## Tools & environment

- **Test management:** structured Excel suite with execution, retesting and regression columns
- **Defect tracking:** task-board bug log (stage, label, status, sprint, start/end dates)
- **Types performed:** functional · non-functional · regression · requirements validation
- **Platform:** Mobile (Android & iOS), bilingual Arabic / English

---

*This repository is a QA portfolio artifact. It documents test design and results for the
Fin-Game MVP and contains no application source code or credentials.*
