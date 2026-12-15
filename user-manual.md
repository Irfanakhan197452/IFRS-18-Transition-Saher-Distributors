# User Manual: IFRS 18 Transition Paper Workflow

**Project:** IFRS 18 Transition Paper for Saher Distributors Limited
**Status:** Revised draft for review (15 December 2026)
**Basis:** Prepared only from verified project records. Anything not supported by those records is marked **Not verified**.

---

## 1. Purpose and records

This manual explains how the IFRS 18 Transition Paper was produced, so the process can be repeated or audited.

| Record | What it shows |
|---|---|
| Claude conversation (14–15 Dec 2026) | Instructions, approvals, research, checks, reviews, corrections |
| Project folder | Files listed in Section 7 |
| Local Git history | Repository origin, clone and commits |
| ChatGPT findings IR-01 to IR-09 | As supplied by the user |

**Not verified:**
- the user's ChatGPT conversation beyond the nine findings supplied;
- any push to GitHub;
- the original ICAP assignment PDF, which was not shared.

## 2. Roles

| Participant | Role |
|---|---|
| **User** | Set the brief; supplied figures; made judgements and approvals; ran the ChatGPT review; made the Git commits |
| **Claude** | Research and source checks; reconciliation; drafting; checks and scoring; self-review; corrections; Word conversion |
| **ChatGPT** | Independent review (IR-01 to IR-09) |
| **GitHub** | Remote repository for version control |
| **Official sources** | IFRS Foundation/IASB, SECP and ICAP |

Claude accessed the project folder through the Claude desktop app. It did not run Git commands.

## 3. Workflow procedure

### Step 1: Brief and rules
The user set the outcome, format, constraints, five pass/fail checks and four graded areas (target at least 9.5/10 each). The rules applied throughout:
- use only the figures provided;
- cite official sources;
- never invent sources or references;
- disclose anything unverified;
- seek approval before material judgements;
- keep the paper in Markdown until Word conversion is approved.

### Step 2: Data intake and reconciliation
- The project folder held only `README.md`, so Claude asked for the figures. The user supplied the FY2026 profit or loss statement, breakdowns, cash flow items and covenant details.
- Claude reconciled all subtotals; they agreed. Two cash differences were found: interest paid 395 vs finance costs 410, and interest received 135 vs bank profit 140.
- **User decisions:**
  - FY2026 used for illustration only; FY2028 is the first IFRS 18 year and FY2027 the comparative;
  - distribution treated as the main business activity, labelled as an assumption;
  - the interest differences disclosed as unresolved;
  - no effective tax rate assumed;
  - covenant figures illustrative only.

### Step 3: Research and verification
- **Sources read:**
  - the IFRS 18 and IAS 7 texts;
  - SECP S.R.O. 2444(I)/2025;
  - ICAP's Reports of the Boards 2025;
  - the IFRIC and IASB Updates.
- Paragraph numbers were recorded only after reading. Firm publications were used only to locate official sources.
- **Cached pages:** the web-reading tool returned out-of-date copies that did not show the December 2026 IFRIC addendum. Claude reported the final decision as unverified in more than one round, until it read the live pages at the URLs the user supplied. Both decisions (MPMs—Public Communications, and Labels of Subtotals) were then confirmed.
- **Access limit:** the browser could not open the IFRS 18 standard, so ¶118(b) was paraphrased, not quoted.

### Step 4: Findings and approval
Several rounds of findings separated three kinds of item:
- **Confirmed facts:** functional expense presentation; the inventory write-down in cost of sales; the 30% equity-accounted associate.
- **Assumptions:** main business activity; scrap sales; the supplier exchange loss.
- **Missing information:** FY2027 figures; expense allocations; impairments; NCI; loan terms; tax effect; WWF; status of investor briefings.

The user approved the findings before drafting.

### Step 5: Drafting
Claude drafted `ifrs18-paper.md`. It covers the executive summary, assumptions, Pakistan regulation, IFRS 18 requirements, transition, illustrative impact, recommendations, missing information, "Could Not Verify" and References.

### Step 6: Checks and scoring
After each draft, Claude ran five checks:
1. citations against verified references;
2. arithmetic recomputed in code, reconciling to profit before tax of 1,510;
3. word count of 2,000–3,000;
4. only provided figures used;
5. References and "Could Not Verify" present.

It also scored the four graded areas. The user confirmed three paragraph references (¶53, ¶61, ¶70). Claude replaced a dated ICAP source with ICAP's own documents.

### Step 7: Independent-review handoff
Claude prepared `ifrs18-independent-review-handoff.md`. It contains the brief, figures, decisions, rubric, source register, self-assessment and the paper verbatim. Claude confirmed the embedded paper matched the draft byte for byte.

### Step 8: Self-review and independent review
- **Claude's self-review (F1–F9):** Claude noted it was not independent and lowered its scores to 9.0. Key findings:
  - the WWF point contradicted the statement that profit before tax is unchanged;
  - the December 2026 IASB exposure draft was missing;
  - the C3 reconciliation was incomplete;
  - lease-interest sensitivity was missing.
- **ChatGPT's review (IR-01 to IR-09):** supplied by the user. It added three points the self-review missed:
  - the nature of expenses in each function line;
  - the ¶67 tax reference;
  - presenting the vehicle gain as a judgement.

### Step 9: Consolidated corrections
- Claude merged overlapping findings into one plan, **C1–C12**. F9 was resolved by the verified Labels of Subtotals decision. Claude re-checked ¶67 before revising.
- The user approved the plan with two clarifications:
  - the vehicle gain stays Operating only as a disclosed judgement;
  - the illustrative reconciliation must show each line's original amount, reclassification and category, and must not be called the FY2027 C3 reconciliation.
- Claude revised the paper and issued a correction log.

### Step 10: Re-verification and Word conversion
- **Checks rerun:** all five passed (2,897 words including References), and all four areas were rescored at 9.5.
- **Conversion:** after approval, Claude created `ifrs18-paper.docx` (A4, 9 pages).
- **Match check:**
  - the Word text matched the Markdown word for word; the title, which the comparison tool omits, was confirmed separately;
  - all 7 tables and 8 links were present;
  - every page was inspected;
  - the Markdown file was unchanged.

## 4. Version control (GitHub)

| Item | Local record |
|---|---|
| Remote | `https://github.com/Irfanakhan197452/IFRS-18-Transition-Saher-Distributors.git` (branch `main`) |
| Clone | 14 Dec 2026, 20:45 (UTC+5) |
| Commit 1 | 15 Dec 2026, 14:02, "Initial IFRS 18 paper draft" |
| Commit 2 | 15 Dec 2026, 14:10, "Improve IFRS 18 paper citations" |
| Commit 3 | 15 Dec 2026, 15:22, "ifrs18-independ review-handoff" |

All commits were made from the user's Git account.

**Not verified:**
- whether any commit was pushed;
- commits of the revised paper, the Word file or this manual. No commit after 15:22 appears locally.

**Recommended:** commit at each approval gate with a clear message, push, and confirm on GitHub.

## 5. Quality controls

| Control | How applied |
|---|---|
| Approval gates | No drafting, revision or conversion without user approval |
| No invention | Missing data shown as "Not available"; no rates, allocations or contract terms assumed |
| Labelling | Each item marked as fact, assumption, judgement, illustrative or provisional |
| Source discipline | Official sources only; references checked before use |
| Transparency | "Could Not Verify" section in the paper; unverified items flagged here |
| Arithmetic | Recomputed in code after each revision |
| Two reviews | Self-review and independent review combined into one plan |

## 6. Lessons and limitations

1. Cached pages can be out of date. Check the live official page before calling a recent decision unverified.
2. One IFRS 18 paragraph was paraphrased because the standard could not be opened in the browser.
3. Missing company data limits the paper to an illustrative analysis (paper, Section 9).
4. A self-review is not independent; the ChatGPT review found three issues it missed.
5. The 3,000-word limit required compressing sections when corrections were added.

## 7. File register

| File | Produced by | Status |
|---|---|---|
| `README.md` | Repository | From GitHub clone |
| `ifrs18-paper.md` | Claude | Approved for conversion |
| `ifrs18-paper.docx` | Claude | Conversion approved |
| `ifrs18-independent-review-handoff.md` | Claude | Used for ChatGPT review |
| `user-manual.md` | Claude | This draft |

The source register (R1–R8) is in the References section of the paper.

## Appendix: Key user decisions

1. FY2026 illustrative; FY2028 first year, FY2027 comparative.
2. Distribution as the main business activity (assumption).
3. Interest differences unresolved; no effective tax rate assumed.
4. Covenant and EBITDA figures illustrative only.
5. Functional presentation, inventory write-down and 30% associate confirmed.
6. Findings approved; drafting authorised.
7. Revised structure accepted, provided business impacts stay covered.
8. Final IFRIC decisions verified from official URLs supplied by the user.
9. Correction plan C1–C12 approved with clarifications on C2 and C8.
10. Word conversion approved.
11. User Manual outline approved.
