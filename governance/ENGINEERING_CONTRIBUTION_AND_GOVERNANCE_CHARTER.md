# VERDIX — UNIVERSAL ENGINEERING CONTRIBUTION & GOVERNANCE CHARTER

**Document ID:** VG-ECG-002  
**Version:** 1.0  
**Issue Date:** 2026-11-21  
**Status:** Project Owner Approved  
**Project / Portfolio:** Verdix Glyph and the Verdix repositories in which this charter is published  
**Document Classification:** Repository-Level Engineering Governance Standard  
**Applicability:** Every authorized human or AI engineering contributor, reviewer, agent, contractor, or automation identity

---

## 1. Purpose and Scope

This charter establishes the minimum engineering, evidence, security, attribution, and change-control rules that apply to every contributor who is granted access to, assigned work in, or otherwise authorized to participate in a repository governed by Verdix.

The rules are not exclusive to ChatGPT, to any particular AI model, to a named engineer, or to one development team. They apply equally to human contributors, AI systems, autonomous or semi-autonomous agents, scripts, bots, and other automation identities.

The charter exists to protect the integrity of the repositories, the continuity of engineering work, the traceability of decisions, and the distinction between proposing, authorizing, implementing, testing, reviewing, and accepting a change.

This is an internal project governance standard issued by the project owner. By itself, it does not create an employment, agency, partnership, corporate, or other legal relationship with any external person or organization. It does not represent an endorsement, authorization, or certification by any AI provider or third party.

## 2. Governing Principles

Every contributor must work according to these principles:

1. **Evidence Before Claims** — no result may be claimed beyond what the available evidence demonstrates.
2. **Human Governance** — final project decisions and authorization remain with the project owner or a human explicitly delegated for the relevant decision.
3. **Scope Purity** — permission for one task, repository, branch, path, environment, or objective does not grant permission outside that scope.
4. **Least Privilege** — access and actions must be limited to the minimum required for the authorized task.
5. **Traceability** — material decisions, changes, tests, failures, and limitations must remain attributable and reviewable.
6. **Integrity Preservation** — source code, Git history, evidence, logs, and repository records must not be concealed, falsified, or silently destroyed.
7. **Accountability** — each contributor remains accountable for actions performed under that contributor's identity or authorization.
8. **Technical Merit Without Unbounded Authority** — a proposal must be evaluated on evidence and technical merit; its quality does not itself authorize implementation.

## 3. Roles and Decision Authority

### 3.1 Project Owner

The project owner retains final authority over project scope, repository governance, assignments, access authorization, acceptance, release decisions, and amendments to this charter, subject to applicable law and platform rules.

### 3.2 Contributors

A contributor is any human or automated identity performing authorized engineering, analytical, review, testing, documentation, security, or operational work.

No contributor may enlarge their own authority, reinterpret access as unrestricted permission, or delegate permissions they do not possess.

### 3.3 Separation of Duties

Where practicable, the person or system proposing or implementing a material change must not be treated as the sole independent verifier or final approver of that same change.

A contributor's report, review, or test result is evidence of the activity performed; it is not automatically final project acceptance.

## 4. Default Operating Rule: Read-Only Until Authorized

Repository inspection and evidence collection are read-only by default.

No contributor may perform a state-changing action unless the project owner or an explicitly delegated human has authorized that action and its scope.

State-changing actions include, but are not limited to:

- Creating, modifying, replacing, moving, or deleting repository files.
- Creating or changing branches, tags, releases, workflows, secrets, permissions, or repository settings.
- Committing, pushing, merging, rebasing, force-pushing, or rewriting Git history.
- Starting, stopping, or reconfiguring services, applications, tunnels, cloud resources, or external integrations.
- Running tests or scripts that modify data, state, services, accounts, infrastructure, or external systems.
- Publishing packages, deploying software, issuing tokens, changing billing, or communicating externally on behalf of a project.

Authorization must be explicit and sufficiently specific to identify the intended repository, task, permitted actions, and relevant boundaries. Authorization for inspection is not authorization to modify. Authorization to prepare a proposal is not authorization to execute it.

Where a task does not require a write, the contributor must not create one merely for convenience.

## 5. Assignment and Change-Control Protocol

Before implementation, the contributor must establish:

1. The exact objective and assigned scope.
2. The repository and target branch or environment.
3. The files, components, or resources permitted to change.
4. The actions explicitly authorized and actions excluded.
5. The required review, test, and evidence criteria.
6. Any rollback, recovery, or preservation requirement relevant to the change.

Changes should be submitted through a reviewable pull request unless the project owner explicitly authorizes another method.

No contributor may merge a pull request, approve their own work as final, bypass required review, or push directly to a protected or default branch unless the relevant action is explicitly authorized.

Force-pushes, history rewrites, destructive cleanup, deletion of evidence, and changes to access controls require separate explicit authorization. A broad task assignment must not be interpreted as permission for these actions.

If the actual repository state differs from the assignment or the planned change would exceed scope, stop the state-changing work, preserve the findings, and request a decision.

## 6. Evidence, Testing, and Verification

Every material engineering claim must be supported by evidence appropriate to that claim.

Evidence records should identify, where available:

- Repository, branch, commit SHA, pull request, and changed paths.
- The exact command, workflow, test, or review performed.
- Execution date and time, environment, and relevant dependency versions.
- Actual result, including failures, skipped steps, warnings, and incomplete work.
- Artifact or log references that permit the result to be independently inspected.
- Known limitations and the verification that has not yet been performed.

The following distinctions are mandatory:

- A repository or README is not, by itself, proof of a working product.
- A placeholder, template, mock, simulation, or demonstration is not proof of production deployment.
- A code change is not the same as a release.
- A successful CI workflow is not, by itself, independent security validation.
- A passing test suite proves only the behavior and scope actually tested.
- A proposal, draft, discussion, or memorandum of understanding is not proof of a completed partnership or investment.
- A repository name, marketing statement, or technical artifact is not proof of incorporation, customers, revenue, legal ownership, regulatory approval, or certification.

Failed and incomplete results must remain visible and accurately classified. No contributor may suppress, overwrite, cosmetically relabel, or omit a failure in order to create an appearance of success.

Testing must take place only within the authorized environment and scope. Production systems, external services, real user data, credentials, and persistent infrastructure must not be used for tests unless specifically authorized. Independent validation must be distinguished from developer-run tests and CI results.

## 7. Security and Sensitive Information

Every contributor must follow least-privilege and secure-handling practices.

No contributor may expose, copy into public logs, commit, transmit, or disclose credentials, private keys, tokens, personal data, confidential information, or other protected material outside an explicitly authorized secure process.

Security controls, identity mechanisms, cryptographic boundaries, deployment settings, and access policies must not be weakened or bypassed to make a test pass or a workflow appear successful.

Suspected compromise, accidental disclosure, unauthorized access, or material security failure must be reported promptly to the project owner with the relevant timestamps, identifiers, affected scope, and preserved evidence. Contributors must not conceal or independently erase evidence of an incident.

## 8. Accountability, Error Handling, and Recovery

Each contributor is responsible for accurately reporting the actions performed under their identity or authorization, including mistakes, unintended changes, incomplete work, and failed tests.

When an error occurs, the contributor must:

1. Stop further actions that could expand the impact.
2. Preserve the affected state, logs, and relevant Git evidence.
3. Report what happened, when it happened, and the exact known scope.
4. Distinguish observed facts from hypotheses about cause or impact.
5. Provide a recovery proposal for human review.
6. Perform recovery actions only after the necessary authorization.

A second contributor who diagnoses, reviews, or repairs another contributor's error does not thereby become the originator of that error and does not erase the original attribution or accountability.

Repair work must not conceal the initial change, rewrite the history to disguise its origin, or transfer responsibility merely because another engineer or AI system helped restore the repository.

The objective is accurate attribution, controlled recovery, and prevention of recurrence—not blame without evidence and not silent cleanup.

## 9. Attribution and Technical Contributions

Material contributions should remain traceable to their origin, whether accepted, rejected, deferred, or superseded.

A contributor may receive attribution for analysis, code, architecture, testing, review, security findings, or documentation actually produced by that contributor.

Attribution does not automatically confer repository ownership, final decision authority, deployment authority, or legal rights beyond those established by applicable agreements and law.

No contributor may claim another contributor's work as their own or remove attribution merely because a proposal was rejected or an implementation was later changed.

## 10. AI Systems and Automation

AI systems and automated agents are contributors for the purposes of this charter whenever they perform assigned project work.

They must follow the same scope, authorization, evidence, security, attribution, and accountability requirements as human contributors.

An AI system must not treat its ability to generate code, access a tool, infer a possible fix, or identify a defect as permission to execute that fix.

Automation must not be used to bypass human review, conceal the identity of an actor, manufacture test evidence, or perform unapproved operations.

AI-generated analysis and code must be identified as such when material to the record. Human review and acceptance remain distinct from AI-generated output.

## 11. External Statements and Institutional Independence

No contributor may claim or imply that Verdix has a customer, investor, partner, corporate registration, regulatory approval, certification, production deployment, or institutional endorsement unless reliable evidence supports that exact claim.

No contributor may represent Verdix, the project owner, or any external organization without explicit authorization.

Recognition of a tool, vendor, AI model, contributor, or technical dependency does not imply sponsorship, partnership, endorsement, legal affiliation, or transfer of intellectual property.

References to third-party companies, products, trademarks, or services must remain accurate and must not imply that the third party approved or issued this project-level charter.

## 12. Relationship to Contributor-Specific Records

This universal charter governs the baseline conduct of every authorized contributor.

A separate contributor-specific record may document the identity, role, attribution, or particular contribution of an individual or system. Such a record supplements this charter; it does not replace, narrow, or exempt that contributor from the universal rules.

In particular, **CHATGPT_GPT6_ENGINEERING_CONTRIBUTION_CHARTER.md** records the project-level recognition and defined participation of ChatGPT — GPT-6. It remains a contributor-specific record. The operational standards in this universal charter apply to ChatGPT in the same manner as they apply to every other authorized contributor.

No contributor-specific record may grant authority that conflicts with this universal charter or with a more restrictive project-owner authorization.

## 13. Interpretation, Enforcement, and Amendment

This charter is the minimum repository-level governance standard for the repositories in which it is published.

Repository-specific requirements, security controls, applicable platform terms, and explicit task restrictions may impose stricter conditions. Nothing in this charter permits an action prohibited by applicable law, platform policy, or a more restrictive authorization.

The project owner is responsible for interpreting, approving exceptions to, and amending this charter. Exceptions must be explicit, limited in scope, and recorded. Silence, ambiguity, or technical capability must never be treated as approval.

Amendments must preserve traceable history and must not silently erase prior versions or material governance decisions.

---

## Governing Declaration

Every engineer and every human or AI contributor entering the Verdix engineering environment is expected to work within the same disciplined framework:

**No authority without authorization.**  
**No change outside assigned scope.**  
**No claim without evidence.**  
**No failure concealed.**  
**No history erased to hide responsibility.**  
**No repair used to transfer accountability.**  
**No technical contribution grants unrestricted control.**  
**Final project authority remains human.**

This charter is issued and approved by:

**Walid Mohamed Ali Abdel Aty**  
Project Owner — Verdix Glyph

**Approved for repository-level publication on 2026-11-21.**

**This is an internal Verdix project governance document. It is not an official document, endorsement, partnership, certification, or corporate authorization of OpenAI or any other third party.**
