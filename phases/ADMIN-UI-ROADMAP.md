# EduAI Admin UI & Admin Completion Roadmap

**Program:** `ADMIN-UI`  
**Status:** VERIFYING  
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

## Delivery checkpoint — 2026-12-05 (production deployment verified)

Conversation delivery batches `ADMIN-UX-01…10` are distinct from the canonical `ADM-00…07` phase IDs above. Do not infer canonical phase completion from batch numbering.

- Frontend PR #66 deployed the first batch; test-fixture follow-up PR #67 was merged as `03efc127845aacf83b6b59a873124657241f9a5a`.
- Batch 06–10: [Frontend PR #68](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/pull/68) merged into `main` at `8f27c5e2f2497bba381723f6a910649608e4720e`.
- [Frontend CI #47479027184](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/47479027184): all four jobs succeeded. Unit/build report: 171 test files and 797 tests passed; production dependency audit `npm audit --omit=dev --audit-level=high` found 0 vulnerabilities. GDS responsive browser run reported 194 passed, including the new seven-width Admin queue and mobile keyboard checks; no flaky test was reported in the post-merge run.
- [Production deployment #47479027173](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/47479027173): Validate/build, VPS deploy and notification jobs all succeeded. The VPS checked out the exact merge SHA, built `dist`, passed `nginx -t`, reloaded Nginx, and the HTTPS root health check passed.
- Deployment-time `npm ci` also reported 4 audit findings in the full dependency tree (3 moderate, 1 high); the production-only audit passed. Treat this as a development/build dependency follow-up, not as a production dependency audit failure.
- The connected Chrome tab currently available to the read-only Browser connector was last opened before this deployment. It cannot refresh/navigate or interact, and the web reader cannot access the authenticated admin route. Therefore post-deploy authenticated visual/runtime UAT is not yet evidenced.
- The merged feature branch `feat/admin-ux-06-10-hardening` still exists. The available GitHub actions in this session do not expose a branch-delete operation, so branch cleanup remains pending.

Keep the overall program at `VERIFYING`, not `DONE`, until authenticated post-deploy runtime/visual UAT and branch cleanup have evidence. No real user, wallet, payment, refund, reconciliation or policy mutation was performed for acceptance.


## Follow-up verification — 2026-12-05

- [Frontend PR #69](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/pull/69) merged at `1cf1ab708a85eb72a79b834f3d974f3415b7931f` after all four PR CI jobs passed.
- [Production deployment #47483562639](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/47483562639) succeeded. It checked out the exact main SHA, rebuilt the frontend, passed `nginx -t`, reloaded Nginx and passed direct HTTPS GET checks for 24 routes (Admin pages, membership configuration query, profile, billing, billing detail, settings and support), each returning HTTP 200.
- Post-push [Frontend CI #47483562694](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/47483562694) was still running at this checkpoint; its final result must be checked before closing the CI gate.
- The authenticated Chrome Admin tab available to the read-only browser connection remains last opened on 2026-12-04, before this deployment. The connector exposes tab listing and page reading only, not refresh/navigation/click; the authenticated live visual UAT therefore still requires a refreshed browser session and cannot be marked PASS from stale page text.
- Feature branches `feat/admin-ux-06-10-hardening` and `fix/deploy-admin-route-smoke` remain on the remote after merge. The current GitHub connector exposes no branch-delete operation; do not claim branch cleanup is complete.

The 24-route check proves server-side SPA fallback/direct URL delivery (HTTP 200), not authenticated React rendering or the correctness of data returned by admin APIs. Keep `RUNTIME_UAT` and `BRANCH_CLEANUP` open; overall program remains `VERIFYING`. No production write, refund, payment, settlement, or policy mutation was performed.
