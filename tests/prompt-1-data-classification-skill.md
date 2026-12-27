# Task: create the reference skill `data-classification-skill`

## 1. What you are making

Our bank uses GitHub Spec Kit with AI coding agents. The agents follow a constitution that uses company terms without defining them. Create a reference skill that defines these terms from company sources, so an agent can apply the rules without guessing.

The reader is an AI agent that knows nothing about our bank. It must be able to reach a clear answer from your text, for example Yes, No, or "ask this role".

## 2. Find the sources first

1. Search our company sources with every tool you have: intranet, policy library, document search, wikis. Start with: the data classification standard, the CID or client data policy, the test data standard, the secrets management standard.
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

Define only the terms in this table. Other company terms in section 5 belong to these skills: `mer-governance-skill`, `sdlc-controls-skill`, `change-release-skill`.

| Term | File in `references/` | Check | Questions the skill must answer |
|---|---|---|---|
| CID | `cid.md` | P1 at every stage | What counts as CID, by category? Which fields are harmless alone but become CID together? What is explicitly not CID? What is the default for data nobody has classified yet? |
| PII | `cid.md` | P2 at converge | How does PII differ from CID in bank usage, and where do they overlap? Which handling rule wins when data is both? |
| BigID finding | `cid.md` | P2 at converge | What does a finding mean, who must act on it, and what closes it? |
| Data classification, data class | `classification-scale.md` | P1 at specify, plan | What are the levels, in order, lowest first? How is a mixed dataset classified? Who decides? How does a repo get its data class and where is that recorded? |
| Confidential+ | `classification-scale.md` | P1 at plan | Which levels does the plus sign include? |
| Prod data | `test-data.md` | P1 at every stage | What counts as production data? Does a copy, extract or screenshot count? Does it stop counting after masking? |
| Anonymised | `test-data.md` | P1 at plan | What is the bank's standard? How does it differ from masked, tokenised or pseudonymised? Who confirms that data meets it? |
| Synthetic data | `test-data.md` | P1 at plan | Which ways of producing it are accepted? May it be derived from production data? |
| Prod-equivalent access | `test-data.md` | P1 at plan | Which controls must an environment have to qualify? |
| Secrets, credentials | `secrets.md` | P1 at every stage | What counts as a secret? Where must it be stored? What must happen, and how fast, when one leaks? |
| Cycode finding | `secrets.md` | P2 at converge | What does a finding mean, who must act on it, and what closes it? |
| Legal/regulatory requirements | `regulatory-requirements.md` | P1 at specify | Which categories must a spec consider, by jurisdiction and business line? Which questions identify the ones that apply? Who confirms the answer? |

## 5. The constitution rules that use these terms

Read these to see how each term is used. Don't change them.

- **A-03** No secrets, credentials, CID or prod data in specs, prompts, code, tests, logs.
- **EE-SEC-06** No secrets in code; Cycode findings fixed before merge; leaked secrets rotated.
- **EE-SEC-07** No CID in code/config/fixtures; act on BigID findings.
- **EE-TD-01** Synthetic data by default; Confidential+ prod data MUST be anonymised or env gets prod-equivalent access.
- **EE-OPS-03** Structured logs with correlation ID; no secrets/CID/PII.
- **EE-AI-01** Only AI tools approved for repo data class; agent files reviewed like code.
- **EG-REQ-01** spec.md MUST state FR+NFR, data classification, legal/regulatory requirements.
- **EG-MER-07** Re-assess SERA on new data class, interface, hosting, jurisdiction or AI use; track MER Change Log.

## 6. Files to produce

```text
data-classification-skill/
├── SKILL.md
└── references/
    ├── cid.md
    ├── classification-scale.md
    ├── test-data.md
    ├── secrets.md
    └── regulatory-requirements.md
review/
├── gaps.md
├── sources.md
└── test-questions.md
```

### `SKILL.md`, under 300 lines

```markdown
---
name: data-classification-skill
description: "UBS data classification: CID, PII, classification levels, Confidential+, production, anonymised and synthetic data, secrets, and legal or regulatory requirements. Use when a spec, plan, task, code, test, log or prompt touches client, personal, production or confidential data."
---

# UBS data classification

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
