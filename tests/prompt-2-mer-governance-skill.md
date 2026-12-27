# Task: create the reference skill `mer-governance-skill`

## 1. What you are making

Our bank uses GitHub Spec Kit with AI coding agents. The agents follow a constitution that uses company terms without defining them. Create a reference skill that defines these terms from company sources, so an agent can apply the rules without guessing.

The reader is an AI agent that knows nothing about our bank. It must be able to reach a clear answer from your text, for example Yes, No, or "ask this role".

## 2. Find the sources first

1. Search our company sources with every tool you have: intranet, policy library, document search, wikis. Start with: goto/mers, the SERA guidance, the i-SAC user guide, the MER exception process, the Azure onboarding (ATO) guide.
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

Define only the terms in this table. Other company terms in section 5 belong to these skills: `data-classification-skill`, `sdlc-controls-skill`, `change-release-skill`.

| Term | File in `references/` | Check | Questions the skill must answer |
|---|---|---|---|
| MER | `mer.md` | P1 at every stage | What is it, what does it require, and what is its ID format? How does a team find the ones that apply? |
| AD | `mer.md` | P1 at tasks, analyze | What is it, and how does it relate to a MER? |
| ICC | `mer.md` | P1 at tasks, analyze | What is it, and how does it relate to a MER? |
| KPC | `mer.md` | P1 at tasks, analyze | What is it, how does it relate to a MER, and when must a task name one? |
| Triggered | `mer.md` | P1 at tasks, analyze | What makes a MER, AD or ICC triggered? Where is the triggered list for an application? |
| Implemented, Exception Agreed | `mer.md` | No check | What are all the MER statuses? What must be true for each of these two? Who sets them? |
| MER Change Log | `mer.md` | P3 at plan | What is it, who maintains it, and what must a team do when it changes? |
| Divisional MER Contacts | `mer.md` | P3 at plan | Where is the directory, and for which questions is a contact needed? |
| Evidence types: Auto, Hybrid, CDC, Architectural, Manual | `evidence-types.md` | P3 at converge | For each type: what is it, what proof is accepted, who provides it, and who accepts it? |
| SERA | `sera.md` | P1 at plan | What is it, what are its inputs and outcome, how long is it valid, and what does affirming it mean? |
| SERA triggers: new data class, interface, hosting, jurisdiction or AI use | `sera.md` | P1 at plan | What counts as new for each trigger? Which questions give a clear SERA-update Yes or No? |
| Significant change | `significant-change.md` | P1 at plan | What are the criteria? Which questions give a clear Yes or No? Who confirms it? What does a Yes require? |
| SWC | `swc.md` | P1 at plan | What is it, what is the ID format, and when is an SWC impacted by a change? What does a new application do before it has one? |
| i-SAC | `swc.md` | P3 at plan | What does it hold, and how is a repo linked to an SWC in it? |
| Owner role | `swc.md` | P3 at plan | Which role is this, and where is it recorded? |
| MER Exception Handling | `exceptions.md` | P1 at every stage | What are the steps, who approves, how long may an exception last, and what must its record contain? |
| Solution Owner | `roles.md` | P3 at plan | What does this role decide, and where is the holder recorded? |
| Architect | `roles.md` | P1 at plan | Which architect role is meant, when must it be involved, and what proves a review? |
| Test Manager | `roles.md` | P3 at converge | What does this role sign, and who may hold it? |
| CDC DA | `roles.md` | P1 at plan | What is it, when is it required, and what proves its involvement? |
| CDC sign-off, CID MERs | `roles.md` | P3 at plan | What is CDC? Which MERs are CID MERs? What does the sign-off look like, and who gives it? |
| SAD | `architecture-cloud.md` | P3 at plan | What is it, what must it contain, where is it kept, and when is it out of date? |
| ATO | `architecture-cloud.md` | P3 at plan | What is it, which Azure applications need it, what are its stages, and where is the status? |

## 5. The constitution rules that use these terms

Read these to see how each term is used. Don't change them.

- **A-05** Every task MUST reference ≥1 FR/NFR and its MER/KPC where applicable.
- **EE-RV-03** MR template checklist: style, reuse, naming, error handling, no malicious/out-of-scope change, no static-violation increase, libraries approved, MERs enforced.
- **EE-ARC-03** README: purpose, owner, SWC ID, coding standard, build/test/run.
- **EG-REQ-03** spec.md links GitLab epic/stories, impacted SWCs, SERA-update Y/N, significant-change Y/N.
- **EG-REQ-04** New app or significant change involves Architect and CDC DA.
- **EG-MER-01** Repo linked to i-SAC SWC and owner role (§5).
- **EG-MER-02** SERA done before pre-prod for new apps; updated annually or on significant change; affirmed by Solution Owner.
- **EG-MER-03** Each triggered MER/AD/ICC in backlog and §5 map: MER→req→task→evidence→owner.
- **EG-MER-04** Evidence per type: Auto, Hybrid, CDC, Architectural, Manual (Test Manager).
- **EG-MER-05** No prod deployment unless all triggered MERs Implemented or Exception Agreed.
- **EG-MER-06** Exceptions only via MER Exception Handling; recorded in §5 with expiry.
- **EG-MER-07** Re-assess SERA on new data class, interface, hosting, jurisdiction or AI use; track MER Change Log.
- **EG-MER-08** Azure apps follow ATO; contacts from Divisional MER Contacts (roles, not names).
- **EG-ARC-01** SAD updated and Architect-reviewed before first release and each significant change.
- **EG-ARC-02** New/changed data flows need CDC DA; CID MERs need CDC sign-off.
- **EG-TST-02** DevCloud Test Report or TES report signed by Test Manager, linked on CHG.
- **EG-REL-03** RLC checks (Test Report, MER status, SBC) fixed at source, never bypassed.

## 6. Files to produce

```text
mer-governance-skill/
├── SKILL.md
└── references/
    ├── mer.md
    ├── evidence-types.md
    ├── sera.md
    ├── significant-change.md
    ├── swc.md
    ├── exceptions.md
    ├── roles.md
    └── architecture-cloud.md
review/
├── gaps.md
├── sources.md
└── test-questions.md
```

### `SKILL.md`, under 300 lines

```markdown
---
name: mer-governance-skill
description: "UBS MER and application governance: MER, AD, ICC, KPC, SERA, significant change, SWC, i-SAC, MER evidence and exceptions, SAD, ATO, CDC DA and governance roles. Use when a spec, plan or task must state SWCs, a SERA or significant-change answer, triggered MERs, evidence, exceptions or approver roles."
---

# UBS MER and governance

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
