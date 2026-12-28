# ChatScout Architecture

## Product

ChatScout is a global community-discovery directory for Instagram, WhatsApp, Telegram and Discord. Visitors search and browse by topic, platform, category, language, region, age and size; inspect community details and trust/freshness signals; then follow the original invite link to join.

The current product also includes community-owner submission, claim and listing-update flows; authenticated owner dashboards; admin moderation, verification, category, import, quality, health, report and audit tools; discovery analytics; and scheduled community monitoring/discovery jobs.

**Not yet a complete marketplace:** brand self-serve onboarding, campaign creation and approval, audience matching, campaign delivery/measurement, contracts, invoicing, admin payout operations and an owner earnings ledger are not end-to-end product flows yet. Any public copy about admin earnings must describe the opportunity as planned/available only where the actual operational program exists, not as guaranteed income.

## Stack and hosting

- Next.js App Router, React, TypeScript
- Supabase PostgreSQL, Auth and Storage
- Vercel hosting and scheduled route execution
- Feature-oriented server-side data access and Server Actions
- ESLint; TypeScript strict mode is configured, although Next build currently suppresses TypeScript build errors. This suppression is technical debt and should be removed after the remaining type errors are fixed.

## Main architecture

- `src/app/`: public pages, owner workspace, admin/controller pages and API routes.
- `src/components/`: shared layout, UI, community cards and discovery controls.
- `src/features/communities/`: community queries, published-page filters, presentation mapping and published count.
- `src/features/discovery/`: homepage, intent search, discovery ingestion and search presentation.
- `src/features/submissions/`, `claims/`, `owner/`, `owner-workspace/`: community submission, ownership claim, listing updates and owner-facing tools.
- `src/features/moderation/`, `quality/`, `health/`, `community-monitor/`: review/approval, directory-quality scoring and listing health.
- `src/features/analytics/`, `demand/`: discovery events and demand signals.
- `src/features/admin/` and admin routes: privileged operational workflows.
- `src/lib/supabase/`: public SSR clients, privileged server-only client and authorization helpers.
- `supabase/migrations/`: schema, RLS, RPCs, triggers and storage policies.
- `docs/`: architecture, product notes and implementation roadmap.

## Security boundaries

- Public pages read published community/category data through server-side feature data-access modules.
- Admin and Controller operations require Supabase Auth and server-side allow-list authorization.
- Privileged Supabase secret keys must stay server-only and must never use a `NEXT_PUBLIC_` environment variable.
- Submission, claim, owner update, image upload and moderation paths must validate ownership, payloads and permitted transitions server-side.
- Public-schema tables should retain RLS and least-privilege grants. Any security-definer RPC, view, storage policy or privileged route needs explicit review.
- Cron routes require a server-side secret.
- Avoid storing raw IP addresses or unnecessary personal data in analytics.

## Environment configuration

See `.env.example` for the documented public Supabase URL/publishable key, server-only secret key, site URL, admin/controller user ID allow-lists, cron secret and optional Resend settings. Production values belong in Vercel/Supabase secret configuration, not Git.

## Quality and release process

Current repository has ESLint and Next build scripts, but no established automated test suite and no general pull-request CI workflow. The Next.js configuration currently has `typescript.ignoreBuildErrors` enabled; this must be removed only after the real type errors are fixed and CI proves a clean typecheck/build.

Before production releases, validate:
1. lint, TypeScript and production build;
2. anonymous browse/search/community detail and join redirect;
3. Google sign-in, submission, claim and owner-update authorization;
4. moderation approval/rejection and notifications;
5. admin/controller access separation and audit records;
6. discovery, health and quality cron authentication and idempotence;
7. RLS, Storage policies, migration history and secret handling;
8. mobile/responsive UI, SEO, error/empty states and real-user journeys.

## Remaining end-to-end product work

See [Platform Completion Roadmap](./platform-completion-roadmap.md). The most substantial missing product surface is a real brand-to-community campaign and admin earnings workflow. It should be designed around verified campaign terms, audience matching, owner consent, deliverable tracking, fraud/quality review, transparent earnings and safe payout operations rather than adding a superficial “earn money” badge.
