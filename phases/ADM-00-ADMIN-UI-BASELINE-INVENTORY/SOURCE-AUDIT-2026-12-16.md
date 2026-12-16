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
