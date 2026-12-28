# ChatScout Platform Completion Roadmap

This is the implementation backlog for moving ChatScout from a working community directory to a reliable end-to-end discovery and community-marketing platform. Work should ship in small reviewed PRs; do not deploy risky schema/security changes directly to production.

## Phase 0 — Release safety and truthfulness (P0)

- [ ] Add reproducible PR CI: install from lockfile, ESLint, TypeScript check, production build.
- [ ] Fix existing TypeScript errors and remove `typescript.ignoreBuildErrors`.
- [ ] Add automated tests for critical helpers and authorization/data-access paths; add browser E2E smoke tests for public discovery and owner/admin journeys.
- [ ] Reconcile local Supabase migration files with live migration history before any schema change; document a safe baseline and recovery strategy.
- [ ] Review Supabase advisors: leaked-password protection, permissive overlapping policies, auth RLS init plans, public-schema extension placement, foreign-key indexes and unused indexes.
- [ ] Audit all privileged routes, Server Actions, RPCs, Storage policies and admin/controller role separation; verify no secret key reaches browser bundles.
- [ ] Validate cron authentication, retry behavior, timeouts, idempotence and alerting.
- [ ] Add complete environment-variable documentation and production setup/runbook.
- [ ] Verify all public claims, badges, counts and monetization copy match real product behavior.

## Phase 1 — Discovery data quality and user experience (P1)

- [ ] Establish one canonical definition for published, reviewed, quality-eligible, healthy and joinable listings; label each count accurately.
- [ ] Fix filter parity across homepage, search, categories, collections and paginated published results (including age/platform/language/region/member ranges).
- [ ] Review discovery source provenance, duplicate resolution, invite-link freshness and auto-publish thresholds; remove generated placeholder descriptions from public records.
- [ ] Add data-quality dashboards and controlled bulk repair with audit trail and preview/dry-run.
- [ ] Test broken invite links, private/removed groups, platform fetch failures, stale metadata and false-positive health checks.
- [ ] Add search empty/loading/error states, mobile layout QA, accessibility and clear trust-signal explanations.
- [ ] Add useful SEO canonical/robots/sitemap/structured metadata checks and crawl/index monitoring.

## Phase 2 — Community-owner product (P1/P2)

- [ ] E2E test Google sign-in, submission, image upload, claim-code flow, admin review, owner update requests and notifications.
- [ ] Complete owner workspace: owned/claimed listings, status, edit history, performance analytics, broken-link alerts and support/report flows.
- [ ] Provide clear verification requirements, review SLA/status, appeals and abuse-prevention controls.
- [ ] Add rate limits, spam/duplicate detection, upload moderation and owner identity checks.
- [ ] Ensure owners only see/manage communities they legitimately own or have been approved to administer.

## Phase 3 — Brand campaign and admin earning platform (P2/P3)

This is a real product and operational layer, not a marketing badge. Build it only after legal, fraud, moderation and payment rules are decided.

- [ ] Brand account onboarding, organization verification and campaign brief creation.
- [ ] Campaign objectives, target categories/regions/languages/platforms, budget, deliverables, dates and eligibility rules.
- [ ] Community matching based on consented, accurate audience/listing signals; no invented audience demographics or reach.
- [ ] Owner/admin campaign invitation, opt-in, negotiation/approval and campaign terms.
- [ ] Campaign workspace with status, creative/content approval, placement links, deliverable evidence and deadlines.
- [ ] Tracking and transparent reporting: impressions/clicks only where measurable, attribution limits and anti-fraud controls.
- [ ] Fee, commission, cancellation, refund, tax and dispute rules; terms accepted by both sides.
- [ ] Earnings ledger with immutable event history, pending/approved/paid states, minimum payout and reconciliation.
- [ ] Secure payout provider integration and admin payout review; never collect raw card/bank credentials.
- [ ] Admin controls for brand/owner verification, campaign moderation, fraud reports, disputes, payout holds and audit trail.
- [ ] Public-facing monetization copy only after the campaign/payout workflow is live and supported by real terms.

## Phase 4 — Launch readiness and operations (P2)

- [ ] Production runbook, backups/restore test, incident response and key rotation.
- [ ] Monitoring for cron failures, discovery freshness, broken invites, email delivery, DB latency, storage egress and Vercel build/runtime errors.
- [ ] Privacy policy, terms, community rules, brand campaign terms, payout terms and data retention review.
- [ ] Analytics dashboard for funnel: search → community view → join click; owners and brands see only authorized aggregate data.
- [ ] Responsive QA across mobile/tablet/desktop, accessibility review, performance budgets and real-world moderated pilot.
- [ ] Release checklist and rollback procedure for app and DB migrations.

## Definition of done

A phase is complete only when implementation is merged, checks pass, critical journeys are tested against the intended environment, security/data behavior is reviewed, docs and environment setup are current, and production behavior is verified. A Git commit or successful Vercel build alone is not an end-to-end acceptance test.
