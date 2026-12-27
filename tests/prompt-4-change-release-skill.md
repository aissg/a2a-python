# Task: create the reference skill `change-release-skill`

## 1. What you are making

Our bank uses GitHub Spec Kit with AI coding agents. The agents follow a constitution that uses company terms without defining them. Create a reference skill that defines these terms from company sources, so an agent can apply the rules without guessing.

The reader is an AI agent that knows nothing about our bank. It must be able to reach a clear answer from your text, for example Yes, No, or "ask this role".

## 2. Find the sources first

1. Search our company sources with every tool you have: intranet, policy library, document search, wikis. Start with: goto/sdlc, the test management standard, the GSNOW change management guide, the release process guide, the penetration testing guidance.
2. If sources disagree, prefer the policy or standard itself, then the process guide, then the glossary, then a team wiki. Record the conflict in `gaps.md`.
3. Before you write anything, show me this table and wait for my OK: `Term | Source title | Link | Version or date | Owner | Found Yes/No`.

If you can't reach company sources, stop and tell me which documents to attach.

## 3. Rules

- **Company sources only.** Never expand an acronym or define a term from general knowledge. The same letters often mean something else outside the bank.
- **Not found means not defined.** Write `[NEEDS CLARIFICATION: term: question]` in the skill, and add a line to `gaps.md`.
- **Cite every definition:** title, link, section, and version or date.
- **Use your own words.** Extract what an agent needs; don't copy whole policy sections.
- **No lists or statuses that change,** such as approved products, IDs or contacts. Name the system that holds the current value.
- **No real data.** No client data, credentials, production values or names of people. Use roles, and mark invented examples as invented.
- **Safe defaults and stop conditions go in `SKILL.md`,** not only in a reference file, because the agent may not open the reference. If no source states a default, propose one in `gaps.md` and don't add it to the skill.

## 4. Terms to define

"Check" shows the highest-priority constitution check whose rule uses the term: P1 and P2 block the work, P3 is only reported. Do P1 terms first.

Define only the terms in this table. Other company terms in section 5 belong to these skills: `data-classification-skill`, `mer-governance-skill`, `sdlc-controls-skill`.

| Term | File in `references/` | Check | Questions the skill must answer |
|---|---|---|---|
| Test Plan: levels, types, scope | `test-plan.md` | P1 at plan | What must it contain? Which levels and types exist, and which are mandatory for which change? Is there a template? |
| Controlled non-prod env | `test-plan.md` | P1 at plan | Which environments qualify, and which controls make one controlled? |
| Performance-testing evaluation | `test-plan.md` | P1 at plan | Which criteria decide whether performance testing is needed, and how is the decision recorded? |
| Documented manual test | `test-plan.md` | P1 at tasks | What must the record contain to be accepted? |
| Rollback plan | `rollback-change.md` | P1 at plan | What must it contain, and what makes one acceptable? |
| GSNOW, Change Ticket, CHG | `rollback-change.md` | P1 at every stage | What is each, how do they relate, what is the ID format, and which states matter? |
| Normal change | `rollback-change.md` | P1 at plan | What are the change types? Which questions decide the type? What does a normal change require? |
| Production deployer | `rollback-change.md` | No check | Who may deploy, and how is it kept separate from the developer when a pipeline deploys? |
| DevCloud Test Report, TES report | `release-evidence.md` | No check | What is each, when is which one used, and what must it show? |
| SBC | `release-evidence.md` | No check | What does it stand for, what does it record, and how is it produced? |
| RLC checks | `release-evidence.md` | No check | What does it stand for, which checks run, and when? |
| Test evidence retention | `release-evidence.md` | No check | Which evidence, and where must it be stored? |
| VM11 pen test, where applicable | `security-testing.md` | P3 at plan | Which applications need it? Which questions give a clear Yes or No? How is it booked, and how long before go-live? |
| VM15 evidence, production tollgate | `security-testing.md` | No check | What evidence is meant, when is it current, and what happens at the tollgate? |
| Pre-prod | `security-testing.md` | P3 at plan | Which environment is this, and what must be complete before deploying to it? |

## 5. The constitution rules that use these terms

Read these to see how each term is used. Don't change them.

- **A-04** Agents MUST NOT merge, approve MRs, raise/approve change tickets, or deploy.
- **EE-BLD-03** Build provenance + checksum recorded (SBC); release linked to a Change Ticket ID.
- **EE-TST-01** Each acceptance criterion → ≥1 automated test or documented manual test.
- **EE-TST-05** NFRs mapped to test types incl. performance-testing evaluation.
- **EG-MER-02** SERA done before pre-prod for new apps; updated annually or on significant change; affirmed by Solution Owner.
- **EG-SEC-01** ASF-scope apps: VM15 evidence current at production tollgate.
- **EG-SEC-02** VM11 pen test before first go-live and every 12 months where applicable.
- **EG-TST-01** Test in controlled non-prod env per Test Plan (levels, types, scope).
- **EG-TST-02** DevCloud Test Report or TES report signed by Test Manager, linked on CHG.
- **EG-TST-03** Retain detailed test evidence ≥2 years.
- **EG-REL-01** Normal changes via approved GSNOW Change Ticket with rollback plan.
- **EG-REL-03** RLC checks (Test Report, MER status, SBC) fixed at source, never bypassed.
- **EG-REL-04** Developer ≠ production deployer; deploy via pipeline only.

## 6. Files to produce

```text
change-release-skill/
├── SKILL.md
└── references/
    ├── test-plan.md
    ├── rollback-change.md
    ├── release-evidence.md
    └── security-testing.md
review/
├── gaps.md
├── sources.md
└── test-questions.md
```

### `SKILL.md`, under 300 lines

```markdown
---
name: change-release-skill
description: "UBS testing, change and release terms: Test Plan, controlled non-prod environment, rollback plan, GSNOW, Change Ticket, normal change, Test Report, TES, SBC, RLC, VM11 pen test and VM15 evidence. Use when a plan needs a test plan, rollback plan or pen test decision, or when release evidence is prepared."
---

# UBS testing, change and release

## How to use this skill
1. Find the term in the table below.
2. If a check depends on it, read the reference file named in that row before deciding.
3. Follow its "How to decide" steps. Do not decide from general knowledge.
4. If you need a current value, get it from the system named. If you can't, write `[NEEDS CLARIFICATION: term: question]`.

## Hard rules
- Never invent an ID, approver, classification, status or scope.
- [Each mandatory rule, stop condition or default that the sources state, with its source]

## Terms
| Term | Meaning in one sentence | Read when | File |
|---|---|---|---|

## Where current values live
| Value | System | Who can help (role) |
|---|---|---|
```

### Each file in `references/`

One section per term, in this shape. Leave out a line only if it can't apply.

```markdown
## [Term]
- **Stands for:** [the expansion, exactly as the source gives it]
- **Meaning:** [one or two plain sentences]
- **How to decide:** [numbered steps or questions that end in a clear answer]
- **Examples:** [two or three, marked as invented]
- **Not this:** [what is often confused with it]
- **Decided by:** [role]
- **Current value:** [system that holds it]
- **What to write in spec.md, plan.md or tasks.md:** [the exact line or fields]
- **Source:** [title, link, section, version or date]
```

A reference file never sends the reader to another reference file.

### Files in `review/`, for me and not part of the skill

- **`gaps.md`:** `Term | What is missing or in conflict | Sources checked | Role likely to know | Proposed default, if any`
- **`sources.md`:** `Source title | Link | Owner | Version or date | Classification of the document`
- **`test-questions.md`:** for each term with a P1 or P2 check, one realistic question with its expected answer and source: `Term | Question | Expected answer | Source`

## 7. Check before you finish

- Every term in section 4 is defined with a source, or marked `[NEEDS CLARIFICATION]` and listed in `gaps.md`.
- No expansion or definition comes from general knowledge.
- Every "How to decide" ends in a clear answer.
- Every file in `references/` is named in `SKILL.md`, with a "Read when".
- There are no real client data, credentials, names of people, or lists that will go out of date.

Then give me the files and three things: how many terms you defined, how many are open, and the highest classification of any source you used.
