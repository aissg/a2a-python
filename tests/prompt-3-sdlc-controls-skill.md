# Task: create the reference skill `sdlc-controls-skill`

## 1. What you are making

Our bank uses GitHub Spec Kit with AI coding agents. The agents follow a constitution that uses company terms without defining them. Create a reference skill that defines these terms from company sources, so an agent can apply the rules without guessing.

The reader is an AI agent that knows nothing about our bank. It must be able to reach a clear answer from your text, for example Yes, No, or "ask this role".

## 2. Find the sources first

1. Search our company sources with every tool you have: intranet, policy library, document search, wikis. Start with: goto/sdlc, the application security standard, the cryptography standard, the strategic platform catalogue, the open source policy, the approved AI tools page.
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

Define only the terms in this table. Other company terms in section 5 belong to these skills: `data-classification-skill`, `mer-governance-skill`, `change-release-skill`.

| Term | File in `references/` | Check | Questions the skill must answer |
|---|---|---|---|
| BBS, ARP, MAC | `access-control.md` | P1 at plan | For each: what is it, when is it used, and how does an application integrate with it? How do you choose between them? What about service-to-service access? |
| Approved crypto | `crypto.md` | P2 at converge | Where is the approved list? Which algorithm types, libraries and key stores does the standard allow in principle? What is the minimum TLS version? |
| Strategic platforms | `platforms.md` | P1 at plan | What makes a platform strategic? Where is the current list? What must an ADR for a deviation contain, and who approves it? |
| EOL runtime, remediation item | `platforms.md` | P1 at plan | Which date counts as end of life? Where is the lifecycle list? What must a remediation item contain? |
| DevCloud, central DevCloud runners | `platforms.md` | No check | What is DevCloud, and how do you tell a central runner from another one? |
| ChangeMan | `platforms.md` | No check | Which code belongs there instead of GitLab? |
| Restricted repo | `platforms.md` | No check | Which artifact repository qualifies, and which access settings make it restricted? |
| Significant decisions | `decisions.md` | P1 at plan | Which decisions need an ADR and which don't? Is there a bank ADR template? |
| SDLC coding standard | `code-standards.md` | P3 at plan | Where is the standard for each language? What applies to a language without one? |
| Blocker, Critical, High; static violation | `code-standards.md` | No check | Which tool and severity scale do these come from? What counts as new? |
| High-risk paths | `code-standards.md` | P3 at plan | Which criteria make a path high-risk? Which paths nearly always qualify? |
| MR template checklist | `code-standards.md` | No check | Where is the official template, and which items are mandatory? |
| Work item ID | `code-standards.md` | P3 at converge | Which systems and ID formats are accepted? |
| Nexus, new OSS/licences approved | `dependencies.md` | P3 at plan | How is a new library or licence approved, who approves it, and where is the status? |
| ASF-scope | `dependencies.md` | No check | What does ASF stand for, which applications are in scope, and where is the flag? |
| Fortify, Nexus IQ | `dependencies.md` | No check | What does integrating each tool require, and which results block? |
| AI tools approved for the data class | `ai-tools.md` | P1 at plan | Where is the approved list? How does the data class limit which tools and models may be used? |
| Control codes: CM6, CM8, CM9, CM11, CM13/13a/31, CM16, CM19, CM21, CM22, RM7, SG3, VM11, VM15, IS-DD-2, DP-CID-7, ASA1 | `control-codes.md` | P3 at plan | For each code: its title, a one-line purpose and its source. An index only. |

Apart from VM11 and VM15, the control codes appear only in the section headings of the constitution. Do `control-codes.md` last.

## 5. The constitution rules that use these terms

Read these to see how each term is used. Don't change them.

- **EE-VC-01** Code and config MUST be in DevCloud GitLab (ChangeMan: mainframe; SAP: SAP only).
- **EE-VC-03** Commits/MR titles MUST start with a work item ID.
- **EE-BLD-01** Release builds MUST run on central DevCloud runners and declare artifacts.
- **EE-BLD-02** Release artifacts MUST be immutable in restricted repo (pipeline write, humans read-only).
- **EE-RV-02** High-risk paths (§5) MUST have CODEOWNERS.
- **EE-RV-03** MR template checklist: style, reuse, naming, error handling, no malicious/out-of-scope change, no static-violation increase, libraries approved, MERs enforced.
- **EE-CQ-01** Follow SDLC coding standard or §4 overlay; reference it in README.
- **EE-CQ-03** Static analysis on every MR; block on new Blocker/Critical or High security findings.
- **EE-CQ-04** No new warnings, dead/commented-out code; TODO needs work item ID.
- **EE-SEC-03** Approved crypto only; TLS everywhere; no custom crypto.
- **EE-SEC-04** Server-side authZ, deny by default; access only via BBS/ARP/MAC.
- **EE-DEP-01** Resolve from Nexus; pin via lockfile; new OSS/licences approved.
- **EE-DEP-02** SCA in CI; ASF-scope apps MUST integrate Fortify + Nexus IQ.
- **EE-DEP-04** No new EOL runtimes; existing ones need remediation item.
- **EE-ARC-01** Significant decisions as ADR in docs/adr/ (Context, Decision, Consequences, Status).
- **EE-ARC-02** Prefer strategic platforms; deviation needs ADR.
- **EE-ARC-03** README: purpose, owner, SWC ID, coding standard, build/test/run.
- **EE-AI-01** Only AI tools approved for repo data class; agent files reviewed like code.
- **EG-SEC-01** ASF-scope apps: VM15 evidence current at production tollgate.
- **EG-SEC-02** VM11 pen test before first go-live and every 12 months where applicable.

## 6. Files to produce

```text
sdlc-controls-skill/
├── SKILL.md
└── references/
    ├── access-control.md
    ├── crypto.md
    ├── platforms.md
    ├── decisions.md
    ├── code-standards.md
    ├── dependencies.md
    ├── ai-tools.md
    └── control-codes.md
review/
├── gaps.md
├── sources.md
└── test-questions.md
```

### `SKILL.md`, under 300 lines

```markdown
---
name: sdlc-controls-skill
description: "UBS SDLC engineering controls: BBS, ARP, MAC, approved crypto, strategic platforms, end-of-life runtimes, ADR threshold, coding standards, high-risk paths, ASF scope, dependency approval, approved AI tools and control codes. Use when a plan chooses an access model, platform, runtime, library, crypto or AI tool, or when code is checked against SDLC rules."
---

# UBS SDLC engineering controls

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
