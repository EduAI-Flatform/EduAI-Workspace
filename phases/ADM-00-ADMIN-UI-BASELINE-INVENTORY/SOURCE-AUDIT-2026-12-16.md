# ADM-00 — Source audit (2026-12-16)

Status: IN_PROGRESS; source-only audit, not runtime acceptance.

## Basis
Workspace AGENTS.md, state/PROJECT-STATE.md, state/DEPENDENCY-GRAPH.md, state/BLOCKERS.md, engineering working rules and frontend architecture, ADM-00 dossier, frontend main source. Frontend and backend root AGENTS.md absent (404).

## Admin route inventory
| Route after /admin/dashboard | Source | Preliminary classification |
|---|---|---|
| / | AdminDashboardHome | NEEDS_POLISH |
| /finance | AdminFinancePanel | NEEDS_POLISH |
| /users | AdminUserManagementPage | NEEDS_POLISH |
| /moderation | AdminModerationPage | NEEDS_POLISH |
| /audit-logs | AdminAuditLogPage | NEEDS_POLISH |
| /requests | AdminRequestsPage | NEEDS_POLISH |
| /platform-settings | AdminPlatformSettingsPage | NEEDS_POLISH |
| /membership | redirect to platform-settings?group=membership | NEEDS_POLISH |
| /vouchers | AdminVoucherManagementPage | NEEDS_POLISH |
| /scholarships | AdminScholarshipManagementPage | NEEDS_POLISH |
| /tmi | AdminTmiManagementPage | NEEDS_POLISH |
| /commerce | AdminCommercePage | NEEDS_POLISH |
| /receipt-review | AdminReceiptReviewPage | NEEDS_POLISH |
| /gds-withdrawals | AdminGdsWithdrawalsPage | NEEDS_POLISH |
| /revenue-sharing | AdminRevenueSharingPage | NEEDS_POLISH |
| /jobs | AdminJobManagementPage | RAW_UI |
| /job-applications | AdminJobApplicationsPage | NEEDS_POLISH |
| /mentors | AdminMentorApprovalPage | RAW_UI |

All classifications provisional pending authenticated seven-width runtime and Stitch evidence; none claimed STITCH_APPROVED.

## Confirmed source issues
1. AdminDashboard.tsx declares sidebar public 'Trang chủ' alongside 'Tổng quan'; remove only sidebar duplicate, preserve public route.
2. AdminJobManagementPage.tsx always renders authoring form when selected=null; Create button merely resets fields. Replace with explicit create/edit mode.
3. AdminMentorApprovalPage.tsx renders Approve and Reject for already decided records, disabling only matching action; no explicit success notice. Audit backend transitions before change.
4. AdminReceiptReviewPage.tsx requires eligible bank evidence and two independent reviews; screenshot error root cause unverified, do not weaken verification.
5. Voucher, Scholarship and TMI Rewards pages contain create/edit forms; inspect full state and default visibility before modification.
6. Existing Playwright tests and previous deployment records do not prove current authenticated production PASS.

## ADM-01/02 design handoff
Blue/navy/white base, purple accent; list-first page composition, compact Create, icon View/Edit/Delete, detail drawer, explicit form dialog, state-aware approval, shared table/mobile card/filter/status/confirm primitives. Preserve financial, authorization and backend semantics. Stitch review required before substantial redesign.

## Remaining ADM-00 gates
Full render/state and backend contract inspection; Stitch evidence inventory; authenticated route tests at 320/375/390/412/768/1024/1440; keyboard/focus/overflow/error/filter/pagination; baseline test execution, CI and reviewed merge. No PASS asserted. SPR25-007 financial gate remains unchanged.

## Additional inspection — 2026-12-16
- Live authenticated Commerce tab was readable through connected browser at /admin/dashboard/commerce, last opened 2026-12-16 01:57:57 UTC. It displayed the Admin grouped sidebar, public Trang chủ duplicate, Commerce tabs (catalog, orders, reconciliation, refunds, legacy entitlements), search and saleability filter, paginated catalog and no selected-course edit form. This is a read-only snapshot of **one** route, not seven-width interactive UAT.
- Voucher page: source line 183 renders voucher form unconditionally; Create button resets form and selection. Violates list-first requirement.
- Scholarship page: source line 94 renders campaign form unconditionally; create() resets state. Violates list-first requirement.
- TMI Rewards page: source line 210 renders reward form unconditionally; Create button resets state. Violates list-first requirement.
- Jobs: unconditional form; Mentors: already decided records keep disabled approval controls, as above.
- Browser connector supports listing tabs and reading page text only. It cannot navigate, resize, click or capture seven-width screenshots. Therefore ADM-00 runtime acceptance cannot truthfully be marked PASS with available access. No synthetic test or CI was executed.
- Prior Workspace roadmap reports post-deployment authenticated UAT and branch cleanup pending; do not confuse historic CI success with this branch's CI.

## Source-driven ADM-01/ADM-02 implementation evidence (owner-approved alternative to Stitch)
- Owner explicitly approved React/TypeScript/CSS and reuse of existing EduAI design instead of mandatory Stitch. ADM-01 shell remains the existing grouped navigation with 6 groups, active-route state, mobile toggle and Escape dismissal; duplicate public homepage entry removed in frontend PR #70. Avoid replacing existing navigation/auth/API or the mature Finance/Commerce surfaces.
- ADM-02 shared frontend primitives introduced in `src/features/dashboard/AdminDashboard/AdminPrimitives.tsx` and scoped CSS: `AdminEditorToggle`, `AdminStatus`, `AdminEmptyState`. Voucher, Scholarship and TMI pages now reuse the editor close action. Job, Voucher, Scholarship and TMI creation/editing panels are initially hidden until explicit action.
- Regression tests: Admin navigation, Admin primitives and TMI create-on-demand. CI for previous frontend commit `3544a13` concluded success. New commits still require final CI and responsive/authenticated runtime checks before declaring phase DONE.
- Deferred to later phase: membership card compact action redesign (ADM-04), mentor decision workflow (ADM-05), end-to-end seven-width production acceptance (ADM-06/07). These are not ADM-02 acceptance substitutes.
- No deployment, merge or authenticated production UAT is asserted by this record.

## Continuation — 2026-12-16 (owner requested ADM-00 through ADM-10)
- Workspace canonical roadmap uses ADM-00…07; the owner's additional 08–10 conversation delivery scope is not a substitute for canonical phase gates. Existing draft Workspace #75 and Frontend #70 retained; no force push or destructive operations. Compared main/dev: Workspace diverged (20 ahead, 3 behind); FE dev 6 behind and BE dev 2 behind at inspection. Do not blindly merge unrelated dev history.
- Latest prior FE CI [49710441027](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/49710441027) failed: 799/800 unit tests passed; one locale-coverage failure in AdminPrimitives.tsx line 17. Three browser CI jobs passed. Fixed localization using existing PlatformProvider, commit `915fd4b1890ff0fd7c86f5af88d79c51bae3dc04`; CI [49763620751](https://github.com/EduAI-Flatform/EduAI-Front-End-Web/actions/runs/49763620751) observed in progress, not PASS.
- Connected interactive Chrome authenticated production baseline: reloaded Commerce successfully, confirmed duplicate public Trang chủ link; navigated Voucher — create form immediately visible, and EXPIRED-named voucher shows enabled configuration. At requested viewport widths 320/375/390/412/768/1024/1440 client/scroll widths measured respectively 305/320, 360/360, 375/375, 397/397, 753/753, 1009/1009, 1425/1425 (vertical scrollbar excluded from client width). Form present at all seven; 320 shows 15px horizontal excess. Viewport reset. These are baseline DOM measurements, not full visual/a11y acceptance.
- Production QR receipt review displays actual generic error "Chưa thể hoàn tất. Vui lòng tải lại trạng thái và thử lại."; cause not yet confirmed. No financial write performed. Backend receipt claims API is platform_admin protected; preserve guard/settlement controls.
- Production mentor page confirmed approved record displayed disabled Duyệt and enabled Từ chối. Backend `MentorsService.setApproval` sets approved/rejected and audit record transactionally, rejects inactive/non-instructor approval; instructor activation is separate and requires approval and at least one availability slot. Directory requires approved + active + active instructor. Prisma model `MentorProfile` has three statuses and distinct isActive. No reason or distinct suspension field in current contract; do not invent either. FE commit `159facb1cb433c661b4fc3aae839496283c1ca35` distinguishes approval/activation, adds success notice, labels existing rejection of approved record as revocation and confirms before dispatch; tests updated, CI pending. No live mentor mutation.
- Reviewed membership and buyer-wallet schema definitions, receipt/admin routes and mentor DTO; schema source inspection is not a live Neon DB connection or proof of balances/settlement. Direct git clone access failed TLS certificate validation; GitHub connector used for authenticated repository changes instead. No live DB modifications or credentials changed.
- Gates still open: complete route/viewport/accessibility baseline, final FE CI and actual dev/preview authenticated validation, code review and main deployment gate, Membership/benefits and other page families, explicit separate financial defect resolution under current controls. Do not claim DONE or merge while gates missing.
