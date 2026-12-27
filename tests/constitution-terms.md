# Undefined company terms in the baseline constitution

**Source:** UBS Baseline Constitution 1.1.0, §0 to §2.4 · **Terms:** 68 entries in 4 skills · **Date:** 27 Dec 2026

The constitution uses these terms without defining them. Until a skill defines them, the agent can only guess or write `[NEEDS CLARIFICATION]`.

"Highest check" is the highest-priority Spec Kit check (§2.5.3) whose rule uses the term. "No check" means the rule applies but Spec Kit doesn't test it. The checks for a rule may depend on more than one term.

## Skills, in the order to create them

| Order | Skill | Prompt file | Entries | On a P1 check |
|---|---|---|---|---|
| 1 | `data-classification-skill` | `prompt-1-data-classification-skill.md` | 12 | 9 |
| 2 | `mer-governance-skill` | `prompt-2-mer-governance-skill.md` | 23 | 12 |
| 3 | `sdlc-controls-skill` | `prompt-3-sdlc-controls-skill.md` | 18 | 5 |
| 4 | `change-release-skill` | `prompt-4-change-release-skill.md` | 15 | 7 |

## 1. `data-classification-skill`

| Term | Kind | Rules | Highest check | Defined in |
|---|---|---|---|---|
| CID | Bank term | A-03, EE-SEC-07, EE-OPS-03 | P1 at every stage | `references/cid.md` |
| PII | Bank term | EE-OPS-03 | P2 at converge | `references/cid.md` |
| BigID finding | Tool | EE-SEC-07 | P2 at converge | `references/cid.md` |
| Data classification, data class | Everyday word, bank meaning | EE-AI-01, EG-REQ-01, EG-MER-07 | P1 at specify, plan | `references/classification-scale.md` |
| Confidential+ | Bank term | EE-TD-01 | P1 at plan | `references/classification-scale.md` |
| Prod data | Everyday word, bank meaning | A-03, EE-TD-01 | P1 at every stage | `references/test-data.md` |
| Anonymised | Everyday word, bank meaning | EE-TD-01 | P1 at plan | `references/test-data.md` |
| Synthetic data | Everyday word, bank meaning | EE-TD-01 | P1 at plan | `references/test-data.md` |
| Prod-equivalent access | Everyday word, bank meaning | EE-TD-01 | P1 at plan | `references/test-data.md` |
| Secrets, credentials | Everyday word, bank meaning | A-03, EE-SEC-06, EE-OPS-03 | P1 at every stage | `references/secrets.md` |
| Cycode finding | Tool | EE-SEC-06 | P2 at converge | `references/secrets.md` |
| Legal/regulatory requirements | Everyday word, bank meaning | EG-REQ-01 | P1 at specify | `references/regulatory-requirements.md` |

## 2. `mer-governance-skill`

| Term | Kind | Rules | Highest check | Defined in |
|---|---|---|---|---|
| MER | Bank term | A-05, EE-RV-03, EG-MER-03, EG-MER-05, EG-MER-06, EG-MER-07, EG-MER-08, EG-ARC-02, EG-REL-03 | P1 at every stage | `references/mer.md` |
| AD | Bank term | EG-MER-03 | P1 at tasks, analyze | `references/mer.md` |
| ICC | Bank term | EG-MER-03 | P1 at tasks, analyze | `references/mer.md` |
| KPC | Bank term | A-05 | P1 at tasks, analyze | `references/mer.md` |
| Triggered | Everyday word, bank meaning | EG-MER-03, EG-MER-05 | P1 at tasks, analyze | `references/mer.md` |
| Implemented, Exception Agreed | Bank term | EG-MER-05 | No check | `references/mer.md` |
| MER Change Log | Bank term | EG-MER-07 | P3 at plan | `references/mer.md` |
| Divisional MER Contacts | Bank term | EG-MER-08 | P3 at plan | `references/mer.md` |
| Evidence types: Auto, Hybrid, CDC, Architectural, Manual | Bank term | EG-MER-04 | P3 at converge | `references/evidence-types.md` |
| SERA | Bank term | EG-REQ-03, EG-MER-02, EG-MER-07 | P1 at plan | `references/sera.md` |
| SERA triggers: new data class, interface, hosting, jurisdiction or AI use | Everyday word, bank meaning | EG-REQ-03, EG-MER-07 | P1 at plan | `references/sera.md` |
| Significant change | Everyday word, bank meaning | EG-REQ-03, EG-REQ-04, EG-MER-02, EG-ARC-01 | P1 at plan | `references/significant-change.md` |
| SWC | Bank term | EE-ARC-03, EG-REQ-03, EG-MER-01 | P1 at plan | `references/swc.md` |
| i-SAC | Bank term | EG-MER-01 | P3 at plan | `references/swc.md` |
| Owner role | Everyday word, bank meaning | EG-MER-01 | P3 at plan | `references/swc.md` |
| MER Exception Handling | Bank term | EG-MER-06 | P1 at every stage | `references/exceptions.md` |
| Solution Owner | Everyday word, bank meaning | EG-MER-02 | P3 at plan | `references/roles.md` |
| Architect | Everyday word, bank meaning | EG-REQ-04, EG-ARC-01 | P1 at plan | `references/roles.md` |
| Test Manager | Everyday word, bank meaning | EG-MER-04, EG-TST-02 | P3 at converge | `references/roles.md` |
| CDC DA | Bank term | EG-REQ-04, EG-ARC-02 | P1 at plan | `references/roles.md` |
| CDC sign-off, CID MERs | Bank term | EG-ARC-02 | P3 at plan | `references/roles.md` |
| SAD | Bank term | EG-ARC-01 | P3 at plan | `references/architecture-cloud.md` |
| ATO | Bank term | EG-MER-08 | P3 at plan | `references/architecture-cloud.md` |

## 3. `sdlc-controls-skill`

| Term | Kind | Rules | Highest check | Defined in |
|---|---|---|---|---|
| BBS, ARP, MAC | Bank term | EE-SEC-04 | P1 at plan | `references/access-control.md` |
| Approved crypto | Everyday word, bank meaning | EE-SEC-03 | P2 at converge | `references/crypto.md` |
| Strategic platforms | Everyday word, bank meaning | EE-ARC-02 | P1 at plan | `references/platforms.md` |
| EOL runtime, remediation item | Everyday word, bank meaning | EE-DEP-04 | P1 at plan | `references/platforms.md` |
| DevCloud, central DevCloud runners | Bank term | EE-VC-01, EE-BLD-01 | No check | `references/platforms.md` |
| ChangeMan | Tool | EE-VC-01 | No check | `references/platforms.md` |
| Restricted repo | Everyday word, bank meaning | EE-BLD-02 | No check | `references/platforms.md` |
| Significant decisions | Everyday word, bank meaning | EE-ARC-01 | P1 at plan | `references/decisions.md` |
| SDLC coding standard | Everyday word, bank meaning | EE-CQ-01, EE-ARC-03 | P3 at plan | `references/code-standards.md` |
| Blocker, Critical, High; static violation | Everyday word, bank meaning | EE-RV-03, EE-CQ-03 | No check | `references/code-standards.md` |
| High-risk paths | Everyday word, bank meaning | EE-RV-02 | P3 at plan | `references/code-standards.md` |
| MR template checklist | Bank term | EE-RV-03 | No check | `references/code-standards.md` |
| Work item ID | Everyday word, bank meaning | EE-VC-03, EE-CQ-04 | P3 at converge | `references/code-standards.md` |
| Nexus, new OSS/licences approved | Everyday word, bank meaning | EE-RV-03, EE-DEP-01 | P3 at plan | `references/dependencies.md` |
| ASF-scope | Bank term | EE-DEP-02, EG-SEC-01 | No check | `references/dependencies.md` |
| Fortify, Nexus IQ | Tool | EE-DEP-02 | No check | `references/dependencies.md` |
| AI tools approved for the data class | Everyday word, bank meaning | EE-AI-01 | P1 at plan | `references/ai-tools.md` |
| Control codes: CM6, CM8, CM9, CM11, CM13/13a/31, CM16, CM19, CM21, CM22, RM7, SG3, VM11, VM15, IS-DD-2, DP-CID-7, ASA1 | Bank term | EG-SEC-01, EG-SEC-02 | P3 at plan | `references/control-codes.md` |

## 4. `change-release-skill`

| Term | Kind | Rules | Highest check | Defined in |
|---|---|---|---|---|
| Test Plan: levels, types, scope | Everyday word, bank meaning | EG-TST-01 | P1 at plan | `references/test-plan.md` |
| Controlled non-prod env | Everyday word, bank meaning | EG-TST-01 | P1 at plan | `references/test-plan.md` |
| Performance-testing evaluation | Everyday word, bank meaning | EE-TST-05 | P1 at plan | `references/test-plan.md` |
| Documented manual test | Everyday word, bank meaning | EE-TST-01 | P1 at tasks | `references/test-plan.md` |
| Rollback plan | Everyday word, bank meaning | EG-REL-01 | P1 at plan | `references/rollback-change.md` |
| GSNOW, Change Ticket, CHG | Bank term | A-04, EE-BLD-03, EG-TST-02, EG-REL-01 | P1 at every stage | `references/rollback-change.md` |
| Normal change | Everyday word, bank meaning | EG-REL-01 | P1 at plan | `references/rollback-change.md` |
| Production deployer | Everyday word, bank meaning | EG-REL-04 | No check | `references/rollback-change.md` |
| DevCloud Test Report, TES report | Bank term | EG-TST-02, EG-REL-03 | No check | `references/release-evidence.md` |
| SBC | Bank term | EE-BLD-03, EG-REL-03 | No check | `references/release-evidence.md` |
| RLC checks | Bank term | EG-REL-03 | No check | `references/release-evidence.md` |
| Test evidence retention | Everyday word, bank meaning | EG-TST-03 | No check | `references/release-evidence.md` |
| VM11 pen test, where applicable | Bank term | EG-SEC-02 | P3 at plan | `references/security-testing.md` |
| VM15 evidence, production tollgate | Bank term | EG-SEC-01 | No check | `references/security-testing.md` |
| Pre-prod | Everyday word, bank meaning | EG-MER-02 | P3 at plan | `references/security-testing.md` |

## Not covered here

- **Terms only the LangChain overlays use** (approved AI gateway, sandbox, MCP allowlist, autonomy level): they need their own `ai-governance-skill`.
- **General engineering terms** (ADR, SCA, TLS, FR/NFR, CODEOWNERS): the agent already knows these.
- **Current lists and statuses** (approved platforms, triggered MERs, SWC IDs): the skills say where to look, they don't copy the list.
