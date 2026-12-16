# Owner policy supersession — effective 2026-11-18

**OWNER-REVIEW-OPTIONAL-2026-11-18:** An independent human code reviewer, reviewer assignment, and a separate reviewer approval are **NOT mandatory** for implementation, PR merge or software deployment. The project agent/authorized maintainer must conduct direct technical review and complete the applicable tests, security/privacy checks, exact-SHA build, release evidence and rollback verification. An independent peer review is optional if expressly wanted, never a standing blocker.

This supersedes *only* older mandatory independent code-review rules anywhere below or elsewhere in this repository. It does **not** waive legal/regulatory/institutional approvals, signed exam/trading authority, security boundaries, CI/testing requirements, existing GitHub protected-branch controls, or approved project acceptance criteria. Do not fake reviews, bypass protected rules or call incomplete tests passed. Continue source/provenance accounting and ship qualified features promptly.

Canonical portfolio policy: https://github.com/galapoto/Projects/blob/main/docs/governance/OWNER_REVIEW_OPTIONAL_2026_11_18.md

---

# Repository agent instructions

Preserve this repository's existing restrictions, code ownership and approvals.

## REA-FIRST-001 — mandatory owner priority: reuse before build (2026-10-29)

**All future approved coding, architecture, testing, website/app/webapp, API and substantial refactor work MUST use reuse-first intake.** Search this repository and its history, authorized internal components and licensable upstream code before new implementation. For comparable authorized websites, software, APIs, desktop/mobile binaries or application behavior, evaluate the [REA reverse-engineering toolkit](https://github.com/morluto/rea) and record `REA_APPLIED`, `REA_NOT_APPLICABLE` or `REA_BLOCKED` with reason. Prefer static/read-only investigation and evidence before code generation; pin reviewed tool versions and preserve unknowns.

**Maximize lawful reuse:** reuse verified licensed code unchanged, then clean/adapt it, then implement only missing requirements. Reuse up to 100% of relevant permitted source, never assume REA MIT grants rights to third-party proprietary code/assets or that modifying unlicensed code solves licensing. For protected examples, implement independently from authorized interface/behavior requirements. No circumvention or unauthorized analysis.

**Every build/agent report MUST give:** exact plan ID and baseline SHA; inspected upstream paths/commits/licenses; REA status/targets/permission/evidence; reused unchanged vs adapted vs new code; objective tests and exact CI/stage/live results; comparable measured engineering-time savings or `savings=unknown`; and DONE / IN PROGRESS / NOT STARTED / BLOCKED. Generated code or REA findings alone are not shipping proof.

Canonical owner directive: [ObumDelivery REA-FIRST-001](https://github.com/obumai/obum-delivery/blob/main/docs/REA_FIRST_MANDATORY_REUSE_STANDARD.md) and [decision template](https://github.com/obumai/obum-delivery/blob/main/docs/REA_REUSE_DECISION_TEMPLATE.md). This addendum **does not override stricter existing repository authorization, security/privacy, protected branch, CI, release, credential or production rules** and grants no cross-repository writes. REA itself is not yet proven installed or CI-enforced.

## FEATURE-FIRST-001 — immediate user-visible per-feature delivery (owner directive 2026-11-04)

**MANDATORY standing rule:** Develop the smallest complete user outcome, with beautiful product-specific UI, real backend/data flow as needed, access controls, failure/retry, meaningful tests, recoverability and a working entry in the ObumAI launcher/sidebar (plus native product navigation) for authorized users. **Ship each independently qualified feature as soon as its own approved checks pass; never accumulate ready features while waiting for a full application, unrelated milestones or a redesign.** Bootstrap every new application with a release route and UI shell alongside its first useful feature. For shared non-UI libraries, prove actual adoption by a real consumer instead of inventing a tile.

Use the canonical [FEATURE-FIRST-001 standard](https://github.com/obumai/obum-delivery/blob/main/docs/FEATURE_FIRST_001_STANDARD.md) and [feature contract](https://github.com/obumai/obum-delivery/blob/main/templates/FEATURE_FIRST_001_FEATURE_CONTRACT.yaml). Declare `SOURCE_READY`, `CI_QUALIFIED`, `STAGED`, `DEPLOYED_DARK`, `RELEASED`, `USER_VERIFIED` honestly; only `USER_VERIFIED` is **SHIPPED**, based on actual deployed artifact/role-appropriate UI journey and recovery evidence. Use current native Woodpecker/ObumDelivery where designated, trusted promotion, REA-FIRST reuse, product-specific boundaries and existing security/Director/approval/incident holds. This is an owner policy, **not automatic CI enforcement or blanket production/deploy authorization**. On blocked releases, report the precise missing proof, owner and next action; do not label invisible, disabled, mock or draft-only code as shipped.

## LEAN-REA-FLOW-001 — mandatory lean reuse, flow-first UX and proof after every run (7 Nov 2026)

Before writing fresh code, examine the exact existing source and suitable authorized upstream donors; **show each donor project/repository URL, pinned SHA, copied original file, sanitized/adapted destination, what was adopted into the real runtime, and why any remaining original code was necessary**. Distinguish actual code copying from an interface wrapper, a fake SDK, a design inspiration or research. If nothing was copied, say **"Copied: none"** with the reason. Reuse the smallest component; keep architecture, runtime, dependencies and bundle light; avoid parallel engines and unnecessary abstractions. Measure footprint/performance differences or write **NOT_MEASURED**.

Prefer **action-oriented visual flows** and progressive disclosure to heavy explanatory text: a clear primary action, honest clickable cards, minimal microcopy, responsive light/dark accessible UI, real results and failure states. At the end of **every run**, publish source/donor evidence, reuse vs sanitized vs new files, size/dependency delta, before/after user flow, actual test/CI state, exact PR/SHA, and **user-verified usable features with real route/launcher evidence (or NONE VERIFIED)**. Preserve **FEATURE-FIRST-001**, **REA-FIRST-001**, all stricter legal/security/independent review/deployment rules. No policy-only commit is evidence of a shipped feature or automatically enforced CI.

Canonical: https://github.com/obumai/obum-delivery/blob/main/docs/LEAN_REA_FLOW_001_STANDARD.md
Receipt: https://github.com/obumai/obum-delivery/blob/main/templates/LEAN_REA_FLOW_001_RUN_RECEIPT.md

## GALAPOTO-INDEPENDENT-REVIEW-001 — mandatory independent-agent review assignment (8 Nov 2026)

**For EVERY commit/PR/release that requires independent review, the project lead agent owns getting that review assigned in the same run.** Search capable, available, independent reviewers in this repository FIRST, then in authorized adjacent repositories under the same `galapoto/*` GitHub account. Assign an eligible reviewer instead of waiting for the owner to find one or accumulating CI-qualified work. Verify the reviewer is not the author, implementer or the same agent/session under another name; check expertise, availability and actual target-repository access.

Request review using a real GitHub reviewer account/team when permitted. If an independent adjacent agent lacks such an account, create a linked, traceable PR/issue handoff (exact source SHA, review scope, reviewer identity, security/tests and outcome), **without pretending a GitHub review request or approval occurred**. Never grant cross-repo access by assumption, impersonate an account, expose secrets or substitute an AI review for a required human/security/owner approval. If no qualified reviewer is available, document `REVIEWER_UNAVAILABLE`, the repositories/people checked, and the smallest actionable escalation; keep required approvals and release holds intact.

Record `REVIEW_REQUIRED`, `REVIEWER_ASSIGNED`, `REVIEWED`, `REQUIRED_APPROVALS_MET`, `MERGED_MAIN`, `CI_QUALIFIED_MAIN`, `RELEASED` and `USER_VERIFIED` as distinct evidence states. Once independently approved, ship each independently qualified user-visible feature promptly via the repository's approved **main** release route; never confuse a reviewer assignment, CI success or main merge with verified production usability. Preserve stricter project security, privacy, branch, legal and production controls.

**Canonical owner policy + receipt:** [GALAPOTO-INDEPENDENT-REVIEW-001](https://github.com/galapoto/Projects/blob/main/docs/governance/GALAPOTO_INDEPENDENT_REVIEW_ASSIGNMENT_001.md).

## TYPE-TASTE-UI-2026-11-19 — Design, font and typography skills
For UI or user-facing copy changes, read https://github.com/galapoto/Projects/blob/main/docs/governance/TYPE_TASTE_UI_2026_11_19.md and apply the relevant pinned Web Typography, Font Pairing, Apple HIG, Emil Kowalski, Impeccable, Taste and UI-UX Pro Max techniques. Record actual skill use, legally reusable sources/versions, accessibility, dark/light and responsive behavior, tests, and released user outcome. REA and lawful reuse come first; ship the smallest qualified user feature promptly. **Independent peer review is OPTIONAL** under OWNER-REVIEW-OPTIONAL-2026-11-18. Preserve existing stronger security, approval, CI, legal and release rules. Non-UI modules mark visual criteria NOT_APPLICABLE.

## Repository delivery and home terminal · 2026-12-16

Use an existing authorized delivery route first and verify the actual target. When owner execution is needed, push the tested package, scripts, checksums and instructions to this project's GitHub repository before handing off. Keep one checkout per project on the home computer. Supply the branch, exact commit, clean-checkout `git pull --ff-only` and a command from the repo root for the browser home terminal. No separate device downloads, committed secrets, automatic execution on pull or new GitHub Actions requirement. Preserve existing checks, access controls and release approvals.


## INTELLIGENCE-EFFICIENCY-001 v1.0
Use the lowest sufficient model and reasoning effort; prefer deterministic automation where appropriate. Preserve quality, security, existing acceptance and release controls. Every run must end with Summary and Next action. Next action identifies the following run's objective, recommended available model, reasoning strength, speed, execution environment, justification, escalation condition, usable deliverable and continuation prompt. State when advanced reasoning is unnecessary. Preserve compact checkpoints. Do not claim unsupported model changes or incur additional costs without approval.
