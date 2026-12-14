# Product Kanban

Last reviewed: 2026-11-30 (America/Managua)

This is the only current source for work status and priority. Detailed requirements remain in the linked plans and runbooks, but their checklists do not determine what is active.

Product goal: maintain a useful free GS1 logistic-label tool that helps users complete clear shipping tasks and creates qualified opportunities for tailored implementations.

## Working Policy

- Flow: **Backlog → Ready → In progress → Review → Accomplished**.
- Work-in-progress limit: **one item** across In progress and Review.
- Select work by user value, data or standards risk, evidence, and effort.
- Every implementation item needs acceptance criteria, appropriate tests, a release note when user-visible, and a short entry in [`WORK_LOG.md`](./WORK_LOG.md).
- **In progress** means implementation is actively underway. Move a fully implemented item to **Review** once its acceptance evidence is ready, even if review, merge, or deployment is still pending. Move it to **Accomplished** after the required release is confirmed.
- Start the work-log entry when there is a meaningful implementation increment. Mark it as awaiting review/release when applicable, then update the same entry with actual release evidence; do not defer recording completed work until a later feature.
- Keep private usage evidence in the git-ignored `usage_log/` directory.

## Work in Progress

### `OPS-002` — Serve fixed guide samples without function invocations

- Need: the guide generates fixed example PDFs on request, and their responses miss the Vercel CDN cache.
- Outcome: generate the same public sample PDFs at build time and serve them as static assets without changing personalized responses.
- Acceptance: all three existing sample URLs serve the same PDF contents with same-origin framing and security headers; the Vercel build contains static PDFs rather than a sample-rendering function; capture an approximately 30-minute privacy-safe production CPU and request baseline.
- Dependencies: the existing sample data and production label renderer; no deployment or database migration.
- Status: Implementation complete; capturing the production baseline before review. Prioritized by the developer ahead of localization.

## Review

### `CONTACT-001` — Replace the personal contact email with the business request path

- Need: public pages expose the owner's personal Gmail address, and a direct-email fallback bypasses the request form.
- Outcome: form submissions deliver through Resend to `info@sscc-labels.com`; the guide's "Contact me directly" link, its `guide_email_fallback` analytics placement, and direct-email fallback copy in delivery-failure messages are removed; the privacy contact becomes `info@sscc-labels.com`. Includes the pending Spanish home-page copy and home-page list-style refinements from the localization review, per developer request.
- Acceptance: no personal email remains in source, message catalogs, or tests; unit tests cover the new recipient and retry-only failure guidance; guide browser coverage asserts the request form has no mailto link; `npm run quality` passes; the release note is published with the release.
- Evidence: `npm run quality` passes (28 unit-test files, 220 tests, Svelte/TypeScript checks, database check, Vercel build); focused guide Playwright check passes 1/1. No live request email was sent.
- Dependencies: receiving at `info@sscc-labels.com` is handled by forwarding to the owner's existing mailbox (developer-confirmed 2026-11-30); direct receiving with forwarding is a later owner task. The Resend sender remains `AUTH_EMAIL_FROM`.
- Status: merged to staging as PR #76 (`95ef556`) and developer-tested on 2026-11-30. A follow-up staging PR publishes the release note; production promotion pending.

### `FEEDBACK-003` — Link the generator's tailored scenario to the request form

- Need: signed-in users encounter the customer-specific implementation scenario in the generator but have no direct path to the tailored-request form and must re-enter their contact details.
- Outcome: provide an accessible action from the tailored scenario to the existing form, prefilled from the signed-in user's account and saved company settings.
- Acceptance: the action opens the form with tailored project selected; authenticated name/email and configured company are prefetched server-side and remain editable; no personal data enters the URL or analytics; anonymous form use and all three supported generator workflows remain unchanged; existing form failure recovery is preserved; focused browser coverage and `npm run quality` pass.
- Scope: no new request pipeline, database storage, schema migration, or showcase; only the controlled request type may appear in the URL.
- Evidence: `npm run quality` passes (27 unit-test files, 211 tests, no Svelte/TypeScript warnings, database check, and production build); focused Playwright coverage passes 3/3, including synthetic signed-in prefills, private/no-store response headers, editable values, placeholder-company omission, the request link, and existing label workflows. No live request email was sent.
- Status: Ready for developer review on `feature/authenticated-tailored-request-prefill`; no staging deployment or production release has been performed for this follow-up.
- Source: [Authenticated tailored-request shortcut](./FEEDBACK_003_AUTHENTICATED_TAILORED_REQUEST.md).

## Ready

### `LOCALIZATION-001` — Add Spanish localization

- Need: Spanish-speaking users need to understand and use the app, including generating labels whose human-readable content is in Spanish.
- Outcome: keep English as the default and add Spanish across the application with an EN/ES switch in the top-right navigation, language-aware URLs, and in-app translations.
- Acceptance: Paraglide.js is integrated with SvelteKit for English and Spanish; unprefixed requests resolve the saved language choice before `Accept-Language` (including regional `es-*` tags) and redirect to `/es/` when Spanish is selected; only the EN/ES switch updates the long-lived first-party preference cookie; the switch preserves equivalent routes or falls back to the Spanish home; translations are bundled in-app; document language, localized SEO, and generated emails use the appropriate language, with emails following the initiating page/form; saved labels retain their creation language and rendering/template version so reprints preserve the same visible wording/layout, user values, and barcode/GS1 data regardless of current app language (file bytes need not match); legacy labels default to English; PDF/ZPL accents, fonts, and layout are verified; tests cover localization and regression behavior.
- Scope: English and neutral Latin American Spanish across public, authentication, and signed-in application experiences, including all app-generated emails and PDF/ZPL label wording. Only the language switch updates the remembered preference; `/es/` is a temporary Spanish override and English remains unprefixed. Persist label locale and preserve versioned rendering for faithful reprints; existing labels without locale remain English. Reprints preserve visible label and barcode/data content, not necessarily file bytes. Translate emails using the initiating page/form language. The product owner reviews Spanish translations before release. Translate product-authored content, not user-provided shipment/company/product values or GS1 data; use in-app message catalogs.
- Tools: Paraglide.js SvelteKit integration (`npx sv add paraglide="languageTags:en,es"`); existing SvelteKit hooks/routing, `Intl` locale formatting, Vitest, and Playwright; focused PDF/ZPL text, accent/font, and representative-layout checks. No external runtime translation or geolocation service is planned.
- Status: Paused in Ready while `OPS-002` is prioritized; the existing localization implementation and release remain pending. Requirements: [Localization](./LOCALIZATION.md).

### `FEEDBACK-001` — Make tailored requests clear and actionable

- Need: customer-specific requirements appear unavailable, and the general contact links do not help visitors explain what they need.
- Outcome: distinguish the three free workflows from tailored work and provide separate public request paths for product suggestions and tailored-project inquiries.
- Acceptance: a public form validates and emails requests to `info@sscc-labels.com` through the existing Resend integration; visitors receive clear success and retry feedback; spam protection and privacy disclosures are in place; analytics records successful submissions using controlled categories only; no inquiry content is persisted by the application; a draft release note is prepared for release; the screenshot showcase remains out of scope.
- Decisions: email-only delivery to `info@sscc-labels.com` (recipient updated by `CONTACT-001`); no private in-app inbox, database storage, or screenshot showcase.
- Evidence: focused unit tests, request-event privacy tests, public guide browser checks including network-failure input retention and 390 px overflow, and `npm run quality` pass.
- Status: Staging flow tested; awaiting production promotion, with no pending implementation; release note remains a draft.
- Source: [Tailored request requirements](./FEEDBACK_REQUESTS.md).

Items are ordered. Start only the first item unless new evidence changes priority.

### `DOC-003` — Reduce duplicated repository documentation

- Need: repository-wide guidance, feature documentation, historical snapshots, and conflicting release instructions are mixed together.
- Outcome: keep one concise, canonical feature → staging → master release guide; remove obsolete package analysis; align supporting release docs; keep Architecture focused on system structure and link to feature references.
- Acceptance: supporting docs agree with merge-commit promotion and no reverse sync; migration order and environment safeguards remain clear; Architecture avoids duplicating feature specifications; references resolve and formatting passes.
- Dependencies: current release guide, preview runbook, and focused feature documentation.
- Status: Ready for developer review.

### `RENDER-001` — Improve PDF label rendering consistency

- Need: representative labels showed inconsistent separator weights, tight text clearance, mixed label typography, and cramped data cells.
- Outcome: standardized stroke hierarchy, 4 pt text clearance, bold field labels, wider count/gross-weight cells, and wrapped long PO numbers in structured transport labels.
- Acceptance evidence: `npm run quality` passes (26 test files, 197 unit tests, TypeScript check, and Vercel build); representative PDFs regenerated under `.output/representative-pdfs`.
- Status: Ready for developer review.
- Source: visual inspection of representative labels on 2026-10-28.

### `EXPORT-002` — Download saved labels as ZPL

- Need: users need a `.zpl` file for ZPL-compatible thermal printers.
- Outcome: download a saved label as PDF or ZPL, selecting 203, 300, or 600 dpi for ZPL without allocating another SSCC.
- Acceptance: authenticated, owner-scoped downloads; original template/layout and GS1 data preserved; supported printer resolutions use whole-dot barcode modules and checked quiet zones; user text cannot inject printer commands; visible download/retry controls; existing PDFs remain compatible; public guide explains PDF/ZPL downloads and the announcement appears in What's New and `/updates`.
- Evidence: `npm run quality` passes (19 files, 112 unit tests, Vercel build); focused browser ZPL/PDF download and retry check passes; 11 representative PDFs match the original renderer byte-for-byte; built public pages `/`, `/updates`, and `/guide` render the ZPL announcement and guidance.
- Status: prior review evidence retained; no AI implementation work remains; awaits developer closeout after the `PRINT-001` production release.
- Release: release note enabled and public guidance complete in app content; ready for developer review, merge, and deployment.
- Dependencies: existing saved-label/settings APIs and GS1 encoder; no migration, print bridge, or external rendering service. Physical printer verification remains `VERIFY-001`.
- Architecture: includes the `ARCH-001` shared-layout extraction needed by this concrete export.
- Source: user request on 2026-10-08; [ZPL export reference](./labels/ZPL_EXPORT.md).

### `UX-001` — Immediate history refresh and PDF recovery

- Need: a saved label is currently missing from history until its automatic PDF download succeeds, encouraging unnecessary SSCC creation after a download failure.
- Outcome: show the saved record immediately and explain how to download it from history without creating another SSCC.
- Acceptance: history refreshes after save confirmation while the PDF request is pending; HTTP/network download failures show saved-label recovery guidance; history downloads reuse the saved record; successful downloads and save failures retain their correct behavior.
- Status: returned to Ready while the user-requested ZPL export takes priority.
- Evidence planned: focused browser regression checks and `npm run quality`.
- Dependencies: existing save, history-list, and PDF-download APIs; no migration or new service.
- Source: [Work Plan §4](./WORK_PLAN.md#4-improvements).

| Order | ID         | Outcome                                                                                       | Why now                                             | Detailed source                                                                      |
| ----: | ---------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------ |
|     3 | `DATA-001` | Prevent SSCC reallocation for at least one year after shipment, with clear retention behavior | GS1 identifier integrity and real-world data safety | [GS1 requirements](./GS1_REQUIREMENTS.md#allocating-serial-shipping-container-codes) |

## Backlog

| ID             | Theme                | Desired outcome                                                                                                                     | Notes or dependency                                                                                                                                                                                                                                |
| -------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SEARCH-001`   | Existing labels      | Filter SSCC, GTIN, and lot search by creation date                                                                                  | Small user-facing improvement                                                                                                                                                                                                                      |
| `INSIGHT-001`  | Product evidence     | Review Search Console and accumulated product events, then adjust priorities                                                        | Requires enough usage data; do not infer adoption from clicks alone                                                                                                                                                                                |
| `FEEDBACK-002` | User research        | Interview or survey repeat creators, one-time creators, configured non-creators, and signup-only users                              | Record task, printer, output, and obstacle without placing identities in Git                                                                                                                                                                       |
| `LABEL-001`    | Identifier lifecycle | Make reprint of an existing logistic unit distinct from allocating a new SSCC                                                       | Depends on lifecycle rules from `DATA-001`                                                                                                                                                                                                         |
| `LABEL-002`    | Compatibility        | Preserve saved label data and renderer versions as settings and layouts evolve                                                      | Existing `v1`–`v4` compatibility is the baseline                                                                                                                                                                                                   |
| `PRODUCT-002`  | Product data         | Complete product identification with GPC, image URL, and target market (ISO country codes)                                          | Depends on `PRODUCT-001`; requires a product-table migration and updates to product validation, API, and UI                                                                                                                                        |
| `PRODUCT-003`  | Product data         | Add searchable GPC and country lookups to the Saved Products form                                                                   | Depends on `PRODUCT-002`; uses static built-in GPC and ISO country lists                                                                                                                                                                           |
| `BATCH-001`    | Label output         | Generate multiple basic SSCC labels as one multi-page PDF, allocating a new SSCC for each and advancing the serial reference        | Depends on atomic `allocateSSCC`, the basic SSCC renderer, and a true multi-page PDF writer; preserve the existing 4 × 3 single and 4 × 6 two-copy basic SSCC layouts; cap the requested count; no migration if each label is stored independently |
| `WORKFLOW-001` | New labels           | Select the next scenario from repeated requests or a tailored engagement                                                            | Candidates include AI (01), mixed units, perishables, and retailer-specific routing guides                                                                                                                                                         |
| `DELIVERY-001` | Migrations/releases  | Complete fresh and incremental migration verification, release gates, smoke checks, and recovery documentation                      | Detailed delivery backlog remains in the professional plan                                                                                                                                                                                         |
| `DELIVERY-003` | Migrations/releases  | Keep staging available for release-critical verification and detect stale deployments without reverse-syncing `master` to `staging` | After a release merge, `master` may be one merge commit ahead while both branches have the same tree; that is expected                                                                                                                             |
| `OPS-001`      | Operations           | Add privacy-safe error monitoring, structured logs, readiness/uptime checks, and alerts                                             | Keep operational telemetry separate from product analytics                                                                                                                                                                                         |
| `SEC-001`      | Security             | Add `SECURITY.md`, scanning, secret rotation, access review, and auth/header/database review                                        | Prioritize before commercial expansion                                                                                                                                                                                                             |
| `RECOVERY-001` | Continuity           | Document provider recovery limits and run a non-production restore drill; add incident and outage runbooks                          | Do not copy production personal data into the drill                                                                                                                                                                                                |

## Blocked or Deferred

| ID              | Item                                                                         | Reason to wait                                      | Resume condition                                              |
| --------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------- |
| `VERIFY-001`    | Print representative labels and verify them with a physical scanner/verifier | Required hardware is unavailable                    | Printer and suitable scanner/verifier available               |
| `ANALYTICS-001` | Compare update viewers, feature-link users, and later successful use         | Current cohort is small and coverage began recently | Enough external usage accumulates for a meaningful comparison |
| `AUTH-001`      | Apple OAuth and email verification                                           | No demonstrated user need yet                       | Repeated user/customer need or contractual requirement        |

## Accomplished

### `UX-004` — Reduce first-use friction

- Outcome: improved public first-use guidance, static production-renderer label samples, first-label setup guidance, CAPTCHA recovery, and optional Print Bridge onboarding.
- Acceptance evidence: `npm run quality` and focused Playwright checks passed; production-preview verification confirmed the guide layouts, mobile overflow behavior, and CAPTCHA recovery without bypassing verification.
- Release evidence: production deployment confirmed by the developer on 2026-11-12.
- Source: [First-use experience improvements](./UX_FIRST_USE_IMPROVEMENTS.md).

### `UX-003` — Dedicated product and printer pages with validated settings

- Outcome: `/products` and `/printer` are dedicated pages linked from the sidebar; saved products carry brand and net content for GS1 alignment; the saved-labels table groups SSCC and type with clearer column space and consistent download/print actions; the Settings form validates company name, GS1 Company Prefix, extension digit, and serial reference before saving.
- Acceptance evidence: `npm run quality` passes (25 files, 188 unit tests, TypeScript check, Vercel build) and the full Playwright suite passes 9/9 locally against the developer Neon branch, including brand, net content, settings validation, and history rendering. PR #48 checks pass Quality and E2E on the disposable Neon branch; the developer accepted the staging smoke check.
- Release evidence: squash-merged into `master` in pull request #48 on 2026-10-22 (commit `56c1a7f`) and deployed to `www.sscc-labels.com`. The `2026-10-22-settings-validation` and `2026-10-21-saved-products` What's New entries are published.
- Decisions: `labelSettingsSchema` mirrors `validateLabelSettings`, the settings form records the same operational events as `POST /api/settings`, and the unused `productSchema` was removed in favor of the authoritative server validation.
- Dependencies: Zod 4 and Superforms; existing product and settings APIs.

### `UX-002` — Public and application route groups with a dark-mode shell

- Outcome: `(public)`, `(auth)`, and `(app)` SvelteKit route groups; the public group keeps a top marketing header and footer, and the application group uses a fixed left sidebar (Dashboard, Label Generator, Saved Labels, Statistics for owners, Settings) with an account header for profile and logout.
- Acceptance evidence: `npm run quality` passes (25 files, 188 unit tests, TypeScript check, Vercel build); a focused browser check confirmed both shells in both themes, the class-based `dark` state and pre-paint restore, the sidebar drawer at a 390 px viewport, the generator split pane, and the post-sign-up client-side redirect. The full Playwright suite passes 9/9 locally, and PR #48 checks pass Quality and E2E.
- Release evidence: squash-merged into `master` in pull request #48 on 2026-10-22 (commit `56c1a7f`) and deployed to `www.sscc-labels.com`. The `2026-10-22-app-shell-and-dark-mode` What's New entry is published and visible on production.
- Dependencies: none.

### `PRODUCT-001` — Saved products for repeat label creation

- Outcome: a small per-account product list — product name, brand, net content, internal reference, and GTIN — that pre-fills product fields when creating a label. Shipment-specific values (lot, date, count, weight, addresses) remain per-label entries and are never stored in the product list.
- Acceptance evidence: authenticated, owner-scoped product create/list/update/delete with per-account GTIN uniqueness; a failed GS1 check digit remains a visible warning recorded by `gs1_valid` while labels keep rejecting invalid GTINs; selecting a product fills only product fields; deleting a product never changes saved labels, SSCCs, or template versions. `npm run quality` passes and the full Playwright suite passes 9/9 locally; PR #48 checks pass Quality and E2E.
- Release evidence: delivered through pull requests #44, #46, and #48; squash-merged into `master` on 2026-10-22 (commit `56c1a7f`). Migrations `0009`, `0010`, and `0011` were applied to production by guarded run 39882279880 before the merge, and the `2026-10-21-saved-products` What's New entry is published from 2026-10-22.
- Remaining: none for the feature. Developer database migrations `0009`–`0011` were applied by guarded run 39882741690 after the release.
- Dependencies: existing shared validation and label APIs; measurement-plan event contract additions; no renderer, SSCC-allocation, or template-version change.

### `EXPORT-003` — Restore the label settings form removed by the Excel export

- Outcome: the Settings page offers the label settings form, the LAN printer settings, and the Excel data export together.
- Acceptance evidence: `npm run quality` passes (22 files, 151 unit tests, no Svelte diagnostics, TypeScript project check, and Vercel build); the CI end-to-end job applies migrations to a fresh branch and all 8 tests pass, including the label-settings save and persistence path; a local browser check confirms the form renders with all four fields, the Data Export button, and the LAN printer section.
- Release evidence: merged into `master` in pull request #40 on 2026-10-21 (commit `fa11edd`) and promoted to `staging` in pull request #41. The restored form is covered by the `data_export_excel` What's New entry; no separate announcement was published because the removal was never announced.
- Root cause: pull request #39 merged with a failed Quality check and a skipped end-to-end job, so the removed form was never exercised.

### `DEPS-001` — SvelteKit 3 upgrade

- Outcome: the application builds, type-checks, and runs on `@sveltejs/kit@3.0.0`; the `config_file_unsupported` failure that broke every build is resolved.
- Acceptance evidence: `npm run quality` passes (22 files, 151 unit tests, no Svelte diagnostics, TypeScript project check, and Vercel build); dev and preview servers return HTTP 200 for `/`, `/login`, `/signup`, and `/privacy`; the public reCAPTCHA key reaches the browser payload in both modes and the private database variable resolves without warnings.
- Release evidence: merged into `master` in pull request #40 on 2026-10-21 (commit `fa11edd`) and promoted to `staging` in pull request #41. No user-visible behavior change, so no What's New entry was required.

### `DELIVERY-002` — Developer database migration target in CI

- Outcome: a manually dispatched `dev` target applies the committed migrations to the developer database in the non-production Neon project.
- Acceptance evidence: the dispatch offers `dev`; the job accepts only the reviewed `master` or `staging` Git branches, targets the existing non-production `main` branch, uses the non-production Neon credential, needs no confirmation, and refuses to create a missing branch; a wrong branch name fails with the list of available branches; the run reports the resolved target, project, branch, and database environment. The `nonproduction` migration target and database environment pass the existing `resolveMigrationTarget` and `assertDatabaseEnvironment` guards.
- Release evidence: merged into `master` in pull request #40 on 2026-10-21 (commit `fa11edd`). On 2026-10-21 the developer dispatched the `dev` target from `master` and the migration applied successfully; the developer database then reported nine applied migrations and the `print_bridge_host`, `print_bridge_port`, `printer_hostname`, `printer_port`, and `printer_dpi` columns on `label_settings`. The same guarded job applied the pending staging migration after pull request #41.
- Decisions: the target is named `dev` because the database is the developer one rather than a deployed environment. It is restricted to the reviewed `master` and `staging` Git branches so unreviewed schema cannot reach the shared developer database. It requires no confirmation because the production project, credential, and confirmation field are never involved.

### `EXPORT-001` — Download all user data as Excel

- Outcome: a user can download their account details, company settings (including the GS1 company prefix), and every label they created as a single `.xlsx` file with "Account & Settings" and "Labels" sheets.
- Acceptance evidence: the export endpoint returns 401 without a session and 503 without a database, and scopes every query to the current user id; the response uses the `.xlsx` MIME type with a dated attachment filename and `private, no-store`; a successful export records a `data_export_succeeded` operational event with `documentFormat: 'xlsx'`. `npm run quality` passes (22 files, 151 unit tests, and Vercel build). No browser download of a generated workbook was performed, so the produced file contents are verified by code review only.
- Release evidence: merged into `master` in pull request #39 (commit `f1219f8`); the `data_export_excel` What's New entry is published from 2026-10-20 and reaches the home page, `/updates`, and the What's New panel.
- Dependencies: none; the exporter reads the existing user, label-settings, and label tables.

### `PRINT-001` — Send saved labels through the local print bridge

- Outcome: bridge setup guidance, per-user printer settings, connection check, and Print via bridge for saved labels; PDF/ZPL downloads and existing SSCCs are preserved.
- Acceptance evidence: prior `npm run quality` passed (151 unit tests and Vercel build); three focused mocked browser checks passed; migration snapshots contained only the five intended settings columns.
- Release evidence: on 2026-10-16 the developer reported production deployment and successful recovery through the guarded production migration workflow. The AI did not independently inspect production or execute the migration.
- Remaining hardware validation belongs to `VERIFY-001`; successful database recovery does not establish physical printer/scanner compatibility.
- Reference: [LAN printing](./labels/LAN_PRINTING.md).

### `DOC-002` — Document feature deployment from staging to production

- Outcome: a deployment guide covering the current GitHub/Vercel/Neon flow, commands, documentation, verification, and recovery.
- Acceptance evidence: workflow/runbook cross-check complete; 56 local document links and 15 shell examples validated; Markdown formatting and `npm run quality` pass (151 unit tests and Vercel build). No E2E needed for documentation-only work.
- Release evidence: merged into `master` in commit `f521af6`; the guide is [HOW_TO_DEPLOY_A_NEW_FEATURE.md](./HOW_TO_DEPLOY_A_NEW_FEATURE.md).

| Area                | Delivered outcome                                                                                                                                                     | Evidence                                                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Delivery foundation | Pinned Node/npm, local quality command, GitHub Quality and isolated E2E, guarded Neon environments, stable staging, Vercel adapter, and controlled dependency updates | [Professional delivery plan](./PROFESSIONAL_DELIVERY_PLAN.md), [runbook](./professional-delivery/PD-05_PREVIEW_ENVIRONMENT_RUNBOOK.md) |
| Authentication      | Email/password and Google sign-in, protected data, password recovery, logout refresh, and safe Google error recovery                                                  | [Password recovery runbook](./auth/PASSWORD_RECOVERY_RUNBOOK.md)                                                                       |
| Product analytics   | Privacy-safe GA4 events, persisted operational events, owner-only 7/30-day statistics, and private dated usage reports                                                | [Measurement plan](./analytics/MEASUREMENT_PLAN.md)                                                                                    |
| Label correctness   | Atomic SSCC allocation, shared validation, GS1-128 rendering, physical-dimension preflight checks, and legacy label compatibility                                     | [Architecture](./ARCHITECTURE.md)                                                                                                      |
| Supported workflows | Transport identification and identical-content logistic-unit flows with scenario-specific forms and 4 × 3, 4 × 6, and 6 × 8 PDF layouts                               | [Workflow reference](./labels/GUIDED_LABEL_WORKFLOWS.md)                                                                               |
| User guidance       | First-label onboarding, automated label checks, public What's New history, and a public supported-label guide with direct generator links                             | `/dashboard`, `/updates`, and `/guide`                                                                                                 |
| Documentation flow  | One authoritative Kanban board, concise AI handoffs, reconciled repository documentation, and a token-efficient AI read order                                         | `DOC-001`; `AGENTS.md`, `docs/KANBAN.md`, and `docs/WORK_LOG.md`                                                                       |

## Documentation Map

Use this map to avoid loading every Markdown file into an AI session.

| Document                                                                     | Role                                                                                 |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [`../AGENTS.md`](../AGENTS.md)                                               | Stable AI collaboration rules and read order                                         |
| [`KANBAN.md`](./KANBAN.md)                                                   | Current priority and status; authoritative board                                     |
| [`WORK_LOG.md`](./WORK_LOG.md)                                               | Concise dated handoffs and decision evidence                                         |
| [`WORK_PLAN.md`](./WORK_PLAN.md)                                             | Detailed product analysis and candidate requirements                                 |
| [`PROFESSIONAL_DELIVERY_PLAN.md`](./PROFESSIONAL_DELIVERY_PLAN.md)           | Detailed delivery, security, operations, and recovery backlog                        |
| [`../README.md`](../README.md)                                               | Setup, stack, environment contract, and repository entry point                       |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md)                                   | Branch, quality, PR, dependency, and release workflow                                |
| [`HOW_TO_DEPLOY_A_NEW_FEATURE.md`](./HOW_TO_DEPLOY_A_NEW_FEATURE.md)         | Staging-to-production release steps, migration commands, and documentation checklist |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md)                                       | Current system structure and durable technical constraints                           |
| [`GS1_REQUIREMENTS.md`](./GS1_REQUIREMENTS.md)                               | SSCC allocation and aggregation rules                                                |
| [`GS1_LOGISTIC_LABEL_GUIDE.md`](./GS1_LOGISTIC_LABEL_GUIDE.md)               | App-specific analysis of the source GS1 guideline                                    |
| [`labels/GUIDED_LABEL_WORKFLOWS.md`](./labels/GUIDED_LABEL_WORKFLOWS.md)     | Current workflow inputs, AIs, layouts, and compatibility                             |
| [`PRIVACY.md`](./PRIVACY.md)                                                 | Canonical repository privacy statement                                               |
| `analytics/*.md`, `auth/*.md`, `professional-delivery/*.md`                  | Focused measurement, authentication, environment, and baseline runbooks              |
| [`../.github/pull_request_template.md`](../.github/pull_request_template.md) | Pull-request review checklist                                                        |

Ignored `.aider*` files are generated local AI-tool history and are not project documentation.
