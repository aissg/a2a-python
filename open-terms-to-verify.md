# Verify the suggestions for 26 open constitution terms

**Date:** 27 Dec 2026 · **Constitution:** UBS Baseline Constitution 1.1.0

## Your task

You found no company source for these 26 terms. Each now has a suggestion. Check every suggestion against company sources and tell me whether it's right.

- **Terms 1, 2, 6 and 7:** the suggestion is the constitution owner's own decision. Report any company source that disagrees with it.
- **All other terms:** the suggestion is an unverified AI draft. It is not evidence, so don't cite this file as a source.

### How to verify

1. Do the P1 terms first.
2. Search company sources again, using the wording in the "Suggestion" and "Where the constitution uses it" columns. Prefer the policy or standard itself over guides, wikis and decks.
3. Give each term one verdict:
   - **Confirmed:** a company source supports the suggestion.
   - **Corrected:** a company source says something different. Give the correct wording.
   - **Partly confirmed:** a source supports part of it. Say which part is still open.
   - **No source found:** say what you searched and which role to ask.
4. Never confirm a suggestion because it sounds reasonable. Never expand an acronym from general knowledge.
5. Don't change the skills or the constitution until I reply.

### Extra checks

- **1, PII:** your sources say "personal data". Does the bank's definition of "personal data" cover more than PII? If so, which of the two should EE-OPS-03 use?
- **4, SERA triggers:** EG-MER-02 says "updated annually or on significant change", while EG-MER-07 lists five other triggers. Which list does the SERA guidance support?
- **6, Owner role:** is the "owner" in EG-MER-03 and EE-ARC-03 the same role?
- **7, BBS, ARP, MAC:** the constitution writes "BBS", but the owner's note wrote "BSS". Which is correct? The suggestion says only what kind of systems they are, so find what each stands for, when to use each, and the rule for service-to-service access.
- **20 and 23:** find the primary source behind the summary deck.

### What to return

One table with all 26 terms, in this order: `# | Term | Verdict | Final wording | Source (title, link, section, version or date) | Still open, and who to ask`

Below it, list each constitution rule that needs new wording, with the current and the proposed text.

## Terms

Priority is that of the highest Spec Kit check on a rule that uses the term. P1 and P2 block the work, P3 is only reported, and "Not checked" means Spec Kit doesn't test the rule. In "Where the constitution uses it", the text is exact and the term is in bold.

### data-classification-skill: terms 1 to 3

| # | Term | Priority | What's missing | Where the constitution uses it | Suggestion | Who would know |
|---|---|---|---|---|---|---|
| 1 | PII | P2 | No company source defines or expands PII; the sources only talk about "personal data". | EE-OPS-03 (§1.7): Structured logs with correlation ID; no secrets/CID/**PII**.<br>Check EE-OPS-03 (converge P2): Logs are unstructured, lack a correlation ID, or contain secrets, CID or **PII**. | **Owner decision:** PII means "Personally Identifiable Information", a standard industry term. Replace the wording in EE-OPS-03 with it. | Group Data Protection Office or DISO |
| 2 | Confidential+ | P1 | No source uses the term. Does it mean Confidential and Strictly Confidential? | EE-TD-01 (§1.6): Synthetic data by default; **Confidential+** prod data MUST be anonymised or env gets prod-equivalent access.<br>Check EE-TD-01 (plan P1): The test data source is not stated, or **Confidential+** production data is used without anonymisation or prod-equivalent access. | **Owner decision:** Replace with "Confidential or Strictly Confidential" in EE-TD-01 and drop "Confidential+". | Constitution owner or Group CISO |
| 3 | Legal/regulatory requirements | P1 | Which categories a spec must cover, by jurisdiction and business line, and who confirms them | EG-REQ-01 (§2.1): spec.md MUST state FR+NFR, data classification, **legal/regulatory requirements**.<br>Check EG-REQ-01 (specify P1): spec.md lacks the FRs, the NFRs, the data classification, or the **legal/regulatory requirements**. | spec.md states the jurisdictions, the business line, and which Compliance or Legal role confirmed the requirements. The skill links to their list and doesn't copy it. | Compliance or Legal |

### mer-governance-skill: terms 4 to 6

| # | Term | Priority | What's missing | Where the constitution uses it | Suggestion | Who would know |
|---|---|---|---|---|---|---|
| 4 | SERA triggers | P1 | What counts as "new" for each trigger (data class, interface, hosting, jurisdiction, AI use) | EG-MER-07 (§2.2): Re-assess SERA on **new data class, interface, hosting, jurisdiction or AI use**; track MER Change Log.<br>EG-MER-02 (§2.2): SERA done before pre-prod for new apps; **updated annually or on significant change**; affirmed by Solution Owner.<br>EG-REQ-03 (§2.1): spec.md links GitLab epic/stories, impacted SWCs, **SERA-update Y/N**, significant-change Y/N.<br>Check EG-MER-07 (plan P3): A **SERA trigger** (**new data class, interface, hosting, jurisdiction or AI use**) is not flagged.<br>Check EG-REQ-03 (specify P3, plan P1): spec.md lacks the GitLab epic/story link, the impacted SWCs, or the **SERA-update** or significant-change answer. | New means not covered by the last approved SERA. If unsure, answer Yes. | SERA team or MER governance |
| 5 | Significant change | P1 | General criteria for a Yes or No, and who confirms the answer | EG-REQ-04 (§2.1): New app or **significant change** involves Architect and CDC DA.<br>EG-REQ-03 (§2.1): spec.md links GitLab epic/stories, impacted SWCs, SERA-update Y/N, **significant-change Y/N**.<br>EG-MER-02 (§2.2): SERA done before pre-prod for new apps; updated annually or on **significant change**; affirmed by Solution Owner.<br>EG-ARC-01 (§2.3): SAD updated and Architect-reviewed before first release and each **significant change**.<br>Check EG-REQ-04 (plan P1): A new app or **significant change** does not involve an Architect and CDC DA.<br>Check EG-REQ-03 (specify P3, plan P1): spec.md lacks the GitLab epic/story link, the impacted SWCs, or the SERA-update or **significant-change** answer. | Yes if a SERA trigger applies or the architecture described in the SAD changes. The Architect confirms. If unsure, answer Yes. | Divisional CTO or MER Working Group |
| 6 | Owner role | P3 | Which role EG-MER-01 means; the application manager (SWCM) is the likely candidate | EG-MER-01 (§2.2): Repo linked to i-SAC SWC and **owner role** (§5).<br>Check EG-MER-01 (plan P3): The repo has no i-SAC SWC or **owner role** in §5.<br>Failure report (§2.5.2): Not blocking: P3 \| [Rule ID] \| [reason] \| [**owner role**] \| due [when]<br>EG-MER-03 (§2.2): Each triggered MER/AD/ICC in backlog and §5 map: MER→req→task→evidence→**owner**.<br>EE-ARC-03 (§1.8): README: purpose, **owner**, SWC ID, coding standard, build/test/run. | **Owner decision:** The application manager (SWCM). Name this role in EG-MER-01. | Constitution owner |

### sdlc-controls-skill: terms 7 to 19

| # | Term | Priority | What's missing | Where the constitution uses it | Suggestion | Who would know |
|---|---|---|---|---|---|---|
| 7 | BBS, ARP, MAC | P1 | What each stands for, when each is used, how an app integrates, and service-to-service access | EE-SEC-04 (§1.4): Server-side authZ, deny by default; access only via **BBS/ARP/MAC**.<br>Check EE-SEC-04 (plan P1): No access model, or access is not via **BBS/ARP/MAC**. | **Owner decision:** These are internal access entitlement systems. | IS-AC-1 MER Expert |
| 8 | Strategic platforms | P1 | What makes a platform strategic, where the list is, what a deviation ADR must contain, and who approves it | EE-ARC-02 (§1.8): Prefer **strategic platforms**; deviation needs ADR.<br>Check EE-ARC-02 (plan P1): A **non-strategic platform** is used without an ADR. | Strategic means on the divisional CTO's list; the skill links to it. Anything else needs an ADR in the EE-ARC-01 format. The approver is still open. | Divisional CTO |
| 9 | DevCloud, central DevCloud runners | Not checked | How to tell a central runner from another one | EE-BLD-01 (§1.1): Release builds MUST run on **central DevCloud runners** and declare artifacts.<br>EE-VC-01 (§1.1): Code and config MUST be in **DevCloud GitLab** (ChangeMan: mainframe; SAP: SAP only).<br>EG-TST-02 (§2.4): **DevCloud Test Report** or TES report signed by Test Manager, linked on CHG. | Central means run by the DevCloud team, not registered by a project. The runner tag or group that shows this is still open. | DevCloud platform team |
| 10 | ChangeMan | Not checked | Which code belongs in ChangeMan instead of GitLab | EE-VC-01 (§1.1): Code and config MUST be in DevCloud GitLab (**ChangeMan**: mainframe; SAP: SAP only). | EE-VC-01 already answers this: mainframe code goes in ChangeMan, everything else in GitLab, except SAP code. | Mainframe platform owner |
| 11 | Restricted repo | Not checked | Which artifact repository qualifies, and which access settings make it restricted | EE-BLD-02 (§1.1): Release artifacts MUST be immutable in **restricted repo** (pipeline write, humans read-only). | EE-BLD-02 already gives the settings: the pipeline writes, people only read. Only the repository's name is missing. | DevCloud or artifact repository owner |
| 12 | SDLC coding standard | P3 | Where the standard is for each language, and what applies to a language without one | EE-CQ-01 (§1.3): Follow **SDLC coding standard** or §4 overlay; reference it in README.<br>EE-ARC-03 (§1.8): README: purpose, owner, SWC ID, **coding standard**, build/test/run.<br>Check EE-CQ-01 (plan P3): No **coding standard** is named. | The skill links to the standard for each language. A language without one uses its §4 overlay; with no overlay, plan.md names the public standard it follows. | SDLC owner |
| 13 | Blocker, Critical, High; static violation | Not checked | Which tool and severity scale these come from, and what counts as "new" | EE-CQ-03 (§1.3): Static analysis on every MR; block on **new Blocker/Critical or High security findings**.<br>EE-RV-03 (§1.2): MR template checklist: style, reuse, naming, error handling, no malicious/out-of-scope change, no **static-violation increase**, libraries approved, MERs enforced. | New means not on the target branch before the merge request. Blocker and Critical look like SonarQube levels, and High like Fortify. The tools are still to be confirmed. | SDLC tooling owner |
| 14 | High-risk paths | P3 | Which criteria make a path high-risk | EE-RV-02 (§1.2): **High-risk paths** (§5) MUST have CODEOWNERS.<br>Check EE-RV-02 (plan P3): **High-risk paths** are not listed in §5. | Paths that handle login and access control, secrets and crypto, CID, pipelines and infrastructure code, or database migrations. Each repo lists its own in §5. | Architect or security champion |
| 15 | MR template checklist | Not checked | Where the official template is, and which items are mandatory | EE-RV-03 (§1.2): **MR template checklist**: style, reuse, naming, error handling, no malicious/out-of-scope change, no static-violation increase, libraries approved, MERs enforced. | The eight items in EE-RV-03 are the mandatory minimum. Only the template's location is missing. | SDLC owner |
| 16 | Work item ID | P3 | Which systems and ID formats are accepted | EE-VC-03 (§1.1): Commits/MR titles MUST start with a **work item ID**.<br>EE-CQ-04 (§1.3): No new warnings, dead/commented-out code; TODO needs **work item ID**.<br>Check EE-CQ-04 (converge P3): There is a new warning, dead or commented-out code, or a TODO without a **work item ID**. | A GitLab issue ID, because EG-REQ-03 already links GitLab epics and stories. Any other accepted tracker is still open. | SDLC owner |
| 17 | Nexus, new OSS/licences approved | P3 | How a new library or licence is approved, who approves it, and where the status is | EE-DEP-01 (§1.5): Resolve from **Nexus**; pin via lockfile; **new OSS/licences approved**.<br>EE-RV-03 (§1.2): MR template checklist: style, reuse, naming, error handling, no malicious/out-of-scope change, no static-violation increase, **libraries approved**, MERs enforced.<br>Check EE-DEP-01 (plan P3): A **new library or licence** has no approval status. | Until the owner answers: plan.md lists every new library and licence as "approval not confirmed". Being available in Nexus doesn't count as approval. | Open-source governance owner |
| 18 | ASF-scope | Not checked | Which applications are in scope, and where the flag is held (only the expansion "Application Security Framework" was found) | EE-DEP-02 (§1.5): SCA in CI; **ASF-scope** apps MUST integrate Fortify + Nexus IQ.<br>EG-SEC-01 (§2.3): **ASF-scope** apps: VM15 evidence current at production tollgate. | Each repo records ASF scope Yes or No in §5. If it isn't recorded, treat the app as in scope. | ASF team |
| 19 | Fortify, Nexus IQ | Not checked | What integrating each tool requires, and which results block | EE-DEP-02 (§1.5): SCA in CI; ASF-scope apps MUST integrate **Fortify + Nexus IQ**. | Both run in CI on every merge request. Until the ASF team gives its levels, block on those in EE-CQ-03. | ASF team |

### change-release-skill: terms 20 to 26

| # | Term | Priority | What's missing | Where the constitution uses it | Suggestion | Who would know |
|---|---|---|---|---|---|---|
| 20 | Controlled non-prod env | P1 | Which environments qualify and which controls make one controlled; only the constitution owner's summary deck covers it, not a primary source | EG-TST-01 (§2.4): Test in **controlled non-prod env** per Test Plan (levels, types, scope). | Named in the Test Plan, deployed by pipeline, restricted access, test data as in EE-TD-01. | Test Manager or TDEG Office |
| 21 | Performance-testing evaluation | P1 | Which criteria decide whether performance testing is needed, and how the decision is recorded | EE-TST-05 (§1.6): NFRs mapped to test types incl. **performance-testing evaluation**.<br>Check EE-TST-05 (plan P1): An NFR has no test type, or the need for **performance testing was not evaluated**. | Needed if an NFR sets a response time, throughput or volume target, or the change affects one. The Test Plan records "needed" or "not needed" with the reason. | Test Manager (owner of the Technology Testing Guidelines) |
| 22 | Documented manual test | P1 | What a manual test record must contain to be accepted | EE-TST-01 (§1.6): Each acceptance criterion → ≥1 automated test or **documented manual test**.<br>Check EE-TST-01 (converge P2): An acceptance criterion has neither an automated test nor a **documented manual test**. | Acceptance criterion, steps, expected result, actual result, tester role, date, build version and a link to the evidence. | Test Manager |
| 23 | Production deployer | Not checked | Who may deploy, and how that is kept separate from the developer when a pipeline deploys; only the constitution owner's summary deck covers it | EG-REL-04 (§2.4): Developer ≠ **production deployer**; deploy via pipeline only. | The pipeline deploys, and whoever approves the production job must not be an author of the change. | Technology Services Service Control |
| 24 | SBC | Not checked | What it stands for, what it records, and how it's produced | EE-BLD-03 (§1.1): Build provenance + checksum recorded (**SBC**); release linked to a Change Ticket ID.<br>EG-REL-03 (§2.4): RLC checks (Test Report, MER status, **SBC**) fixed at source, never bypassed. | No suggestion on the name. EE-BLD-03 uses it for build provenance and checksum; the owner needs to confirm that. | SDLC or DevCloud owner |
| 25 | VM11 pen test, where applicable | P3 | Which applications need it, how it's booked, and how long before go-live | EG-SEC-02 (§2.3): **VM11 pen test** before first go-live and every 12 months **where applicable**.<br>Check EG-SEC-02 (plan P3): A required **pen test** is not scheduled.<br>Heading §2.3: Architecture & Security: ASA1, **VM11**, VM15 | Until the owner answers: plan one before every first go-live, or record in §5 why it doesn't apply and which role confirmed that. | ASF or penetration testing team |
| 26 | VM15 evidence, production tollgate | Not checked | Which evidence is meant, when it counts as current, and what happens at the tollgate | EG-SEC-01 (§2.3): ASF-scope apps: **VM15 evidence** current at **production tollgate**.<br>Heading §1.4: Secure Coding & Scanning: RM7, SG3, **VM15**, IS-DD-2, DP-CID-7<br>Heading §1.5: Dependencies: **VM15**<br>Heading §2.3: Architecture & Security: ASA1, VM11, **VM15** | Probably scan results, because the constitution lists VM15 over its scanning and dependency rules. Spec Kit doesn't check this. | ASF team |
