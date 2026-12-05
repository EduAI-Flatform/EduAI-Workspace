# EduAI Admin UI & Admin Completion Roadmap

**Program:** `ADMIN-UI`  
**Status:** PLANNED  
**Target:** `https://eduai.giaoducso.org.vn/admin/dashboard/*`  
**Execution model:** major-phase owner start; autonomous same-phase delivery thereafter

## Objective

Bring the existing EduAI Admin from a mixed set of polished and developer-looking screens to one coherent, professional, responsive and accessible administration experience without changing payment/authorization semantics accidentally.

## Roadmap

1. `ADM-00` — Admin UI Baseline & Inventory
2. `ADM-01` — Admin Design System & Shell
3. `ADM-02` — Shared Admin Component Foundation
4. `ADM-03` — Governance & Platform Operations
5. `ADM-04` — Commerce & Benefits Operations
6. `ADM-05` — Career & Mentor Operations
7. `ADM-06` — Mobile, Tablet & Accessibility Hardening
8. `ADM-07` — Admin Runtime UAT & Visual Acceptance

## Sequence

`ADM-00 → ADM-01 → ADM-02 → ADM-03 → ADM-04 → ADM-05 → ADM-06 → ADM-07`

ADM-00/01/02 are foundation gates and must not be skipped. ADM-06/07 are cross-surface closeout phases, not substitutes for page-level verification in ADM-03/04/05.

## Design principles

- Stitch MCP before any substantial new UI/redesign.
- Audit and preserve existing good Stitch surfaces; do not redesign for novelty.
- Build a shared Admin design language before page-by-page polish.
- Use existing EduAI token foundation: blue/navy/white, purple accent, semantic state colors.
- Prefer information hierarchy, readable density and predictable actions over decorative dashboard effects.
- Mobile is a deliberate composition, not desktop stacked vertically.
- Verify 320/375/390/412/768/1024/1440.

## Admin surface families

### Platform governance
Overview, Users, Moderation, Audit logs.

### Commerce and benefits
Commerce, Membership, Voucher, Scholarship, TMI Rewards.

### Career and mentor
Jobs, Job Applications, Mentor Approval.

## Program-level completion gates

```text
STITCH=PASS
IMPLEMENTATION=PASS
DESIGN_SYSTEM=PASS
DESKTOP=PASS
TABLET=PASS
MOBILE=PASS
ACCESSIBILITY=PASS
FUNCTIONAL_TESTS=PASS
REGRESSION=PASS
RUNTIME_UAT=PASS
PR_REVIEW=PASS
CI=PASS
REMOTE_MAIN_VERIFIED=PASS
BRANCH_CLEANUP=PASS
```

Missing an applicable gate means `VERIFYING`, not `DONE`.

## Financial boundary

Admin Commerce UI may display and operate only through existing authorized contracts. This roadmap does not authorize payment activation, settlement/reconciliation changes, real refunds or any mutation that conflicts with the active AI-DOS payment lane.

## Delivery checkpoint — 2026-12-05

Conversation delivery batches `ADMIN-UX-01…10` are distinct from the canonical `ADM-00…07` phase IDs above. Do not infer canonical phase completion from batch numbering.

- Frontend PR #66 deployed the first batch; test-fixture follow-up PR #67 was merged as `03efc127845aacf83b6b59a873124657241f9a5a`; CI and production deployment succeeded.
- Batch 06–10: [Frontend PR #68](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/pull/68), head `9645808543d8d859d4652fb5916e43ac065b144e`. Targeted account, benefits, career, partner, platform governance and accessibility hardening. No backend authorization or financial mutation changes.
- Verification: [Frontend CI](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/47476128683). Status at checkpoint: in progress. Synthetic regression tests added; full authenticated production UAT, visual acceptance and canonical completion gates remain open.

Keep `VERIFYING` for this delivery batch until applicable gates have recorded evidence. No real user, wallet, payment or policy mutations were performed for testing.
