# wl95dev-portfolio — Development Roadmap

## Product vision

Build a personal engineering website and its own management/operations console, housed in a long-lived monorepo that can accommodate future small applications. The public website should communicate professional experience, projects and writing; the private console should manage content, internationalisation, monitoring and automated quality checks.

The goal is to demonstrate end-to-end product ownership: requirements, architecture, implementation, delivery, operation and evidence-based improvement. Release useful vertical slices early rather than waiting for every planned feature.

## Agreed direction

- **C-end:** Next.js + TypeScript; creative, responsive portfolio using Three.js/WebGL, GSAP and Framer Motion where each adds value.
- **B-end:** React + TypeScript (Vite proposed).
- **Backend:** Go is the preferred candidate for the shared portfolio/CMS API; final framework and implementation decisions belong to Phase 1. Keep domain logic, persistence and authoritative access control in the backend, not duplicated in Next.js.
- **Database:** MongoDB.
- **Optional BFF:** Node.js + TypeScript, introduced only when frontend-specific aggregation, transformation or integration needs justify an independent service. Initially connect the clients to the backend directly (Next.js may perform server-side fetching). A BFF must not duplicate business rules or bypass backend authorisation.
- **Repository:** polyglot monorepo; pnpm workspace for JavaScript/TypeScript packages, Go Modules for Go services, and language-native tooling for future applications. Each application can build, test and deploy independently.
- **Public site:** `wl95dev.io` (planned domain); single-page portfolio with anchor navigation; `/blog` and `/blog/[slug]` for articles.
- **Admin:** private authenticated management console; `admin.wl95dev.io` is a proposed routing arrangement.
- **Deployment:** Docker Compose, Nginx reverse proxy, DNS, HTTPS and CI/CD; start with a simple deployment and evolve based on measured needs.
- **Future applications:** small projects may live in this workspace under their own application directories. Their scope, technology and deployment decisions remain independent.
- Engineering and travel posts may coexist in the blog. Support categories/tags in the data model; separate sections only when content volume warrants it.
- Do not include private credentials, unpublished personal data or proprietary employer code in this public repository.

## Proposed workspace structure

```text
wl95dev-portfolio/
├── apps/
│   ├── portfolio/           # C-end Next.js
│   ├── admin/               # B-end React
│   ├── api/                 # Portfolio/CMS API (Go preferred)
│   ├── bff/                 # Optional Node.js BFF (deferred)
│   └── worker/              # Background inspection jobs (Node.js candidate)
├── packages/
│   ├── contracts/           # Language-neutral API contracts (OpenAPI candidate)
│   ├── api-client/          # Shared TypeScript client (when needed)
│   ├── config/              # Shared tooling configuration
│   └── utils/               # Stable, genuinely reusable utilities
├── tests/
│   ├── e2e/
│   └── performance/
├── infrastructure/
├── docs/
│   ├── product/
│   ├── architecture/
│   └── adr/
├── .github/workflows/
├── pnpm-workspace.yaml
└── todo.md
```

This is a proposed structure, not a generated scaffold. Create directories/packages only when they have actual consumers. Future products can add their own frontend/API/worker packages as needed; do not force them to use the portfolio API or database. Keep secrets, data ownership, permissions and deployment boundaries explicit. Sharing a repository does not require sharing a runtime or release cycle.

## Phase 1 — Product definition and architecture

- [ ] Define audiences (recruiters, engineering readers and general visitors) and the owner/operator workflow.
- [ ] Specify public pages and navigation: About Me, Experience, Projects, Blog and Contact; blog listing and detail routes.
- [ ] Define the B-end scope: content management, i18n, analytics/errors, quality inspections and release history.
- [ ] Prioritise MVP and later capabilities; identify acceptance criteria and non-functional requirements (accessibility, performance, SEO, security, reliability).
- [ ] Collect visual references and establish a design direction, responsive layout and motion guidelines.
- [ ] Document system context, application boundaries, data ownership, API contracts and rendering/publishing strategy.
- [ ] Record meaningful architecture decisions and alternatives, including Go vs Node.js for the backend, polyglot monorepo trade-offs, modular boundaries and criteria for introducing a Node.js BFF. Treat Go as preferred, not yet a final commitment.

**Exit criteria:** A concise product brief, initial design references and architecture/ADR documents provide enough guidance to implement the first working slice.

## Phase 2 — Monorepo and engineering foundation

- [ ] Initialise pnpm workspace and TypeScript conventions; if Go is selected, initialise its own Go module and native tooling.
- [ ] Scaffold portfolio, admin and API applications without implementing unrelated products.
- [ ] Establish package boundaries, linting, formatting, type checking and environment configuration.
- [ ] Set up local MongoDB with Docker Compose and safe example environment files.
- [ ] Define language-neutral API contracts (OpenAPI preferred); generate or maintain a typed TypeScript client for both frontends and validate contracts across language boundaries.
- [ ] Establish baseline unit/integration test commands and CI checks scoped to affected applications.
- [ ] Document local development and how new small apps can be added independently.

**Exit criteria:** A clean checkout can install, start and validate the initial apps locally, without relying on production secrets.

## Phase 3 — C-end portfolio (first visible release)

- [ ] Implement a one-page, responsive portfolio with `#about`, `#experience`, `#projects`, `#blog` and `#contact`.
- [ ] Implement navbar anchor scrolling, direct hash navigation and active section tracking.
- [ ] Provide blog preview cards that link to `/blog` and a simple article-detail template.
- [ ] Build the core design system and responsive typography/layout.
- [ ] Add creative 3D/WebGL and motion experiences progressively using Three.js, GSAP and Framer Motion; avoid overlapping animation responsibilities.
- [ ] Ensure all essential content and navigation work without WebGL or motion; support keyboard navigation and reduced-motion preferences.
- [ ] Establish SEO metadata, accessible semantics and an initial performance baseline.
- [ ] Use mock/static content initially, then substitute the API in the next vertical slice.

**Exit criteria:** A usable, visually polished portfolio works on desktop and mobile, with or without animation. It is eligible for an early static/public release.

## Phase 4 — Backend foundation and authentication

- [ ] Design MongoDB collections, indexes, validation, public/admin API boundaries and error contracts.
- [ ] Implement backend modules for portfolio content and publishing using the language/framework selected in Phase 1.
- [ ] Implement secure single-owner admin authentication and server-side authorisation; add session expiry and logout.
- [ ] Define content access rules so public clients can retrieve published content only.
- [ ] Add input validation, structured errors, safe logging and health/readiness endpoints.
- [ ] Add integration tests for authentication, access control and persistence.

**Exit criteria:** An unauthenticated user cannot call admin operations or access draft data; a verified administrator can securely manage stored content via API.

## Phase 5 — B-end CMS and content publishing

- [ ] Build an admin shell and dashboard; use a practical React UI library if appropriate.
- [ ] Implement editing, ordering and appropriate visibility controls for About Me, Experience, Projects and Contact.
- [ ] Manage media references/uploads with type and size validation; keep private files separate from public media.
- [ ] Implement Draft → Preview → Publish/Unpublish, version history and rollback.
- [ ] Connect the C-end to published content via the backend API; define SSR/SSG/ISR per route. Reassess whether an independent BFF is justified by actual client requirements.
- [ ] Trigger authenticated Next.js cache revalidation after publication; report/retry failed refreshes without losing the published version.
- [ ] Track publication results and release history; add integration/E2E coverage for the full editing-to-publication path.

**Exit criteria:** Editing a draft does not change the public site. Publishing changes C-end content without a code deployment; publication and rollback can be verified.

## Phase 6 — Blog and i18n publishing

- [ ] Implement CMS article editing (Markdown or another agreed content format), slug, tags/categories, metadata, draft and publish.
- [ ] Implement `/blog` listing and `/blog/[slug]` detail with engineering and travel posts together.
- [ ] Provide safe article rendering, SEO, canonical URLs, sitemap and link handling.
- [ ] Separate UI translation dictionaries, localised portfolio content and independently publishable article translations.
- [ ] Define initial supported languages, default locale, fallback rules and URL strategy.
- [ ] Implement translation editing, coverage/missing-key checks and per-locale publishing in the B-end.
- [ ] Test locale switching, incomplete translations, draft visibility, cache refresh and public rendering.
- [ ] Keep additional category pages/search/filtering deferred until justified by content volume.

**Exit criteria:** The administrator can publish a new article and update translations independently of deploying frontend code, with safe fallback behaviour and no exposure of drafts.

## Phase 7 — Analytics, error monitoring and observability

- [ ] Decide which signals are useful: visits/page views, frontend errors, backend errors, request latency, uptime and real-user Web Vitals.
- [ ] Implement minimal privacy-conscious event collection and server-side structured logging with request correlation.
- [ ] Redact secrets and personal information; rate-limit ingestion, define retention and cap storage growth.
- [ ] Provide health checks and service status; start with lightweight aggregation and storage, using specialist tooling when warranted.
- [ ] Build B-end charts and filters for traffic, error summaries, performance trends and recent failures.
- [ ] Verify metrics against known test events; distinguish real-user telemetry from synthetic inspections.
- [ ] Document monitoring limitations and how to investigate a failure.

**Exit criteria:** Known frontend/backend failures and test traffic produce identifiable, correctly scoped dashboard records, without leaking sensitive data or disrupting the public site.

## Phase 8 — Automated E2E and performance inspection

- [ ] Implement Playwright user journeys for navigation, blog rendering, locale switching and CMS draft/publish/rollback.
- [ ] Establish Lighthouse-based synthetic performance, accessibility, best practices and SEO inspections with baseline measurements.
- [ ] Implement authenticated manual triggers, scheduled inspection and optional post-publication smoke tests.
- [ ] Design job state (queued/running/succeeded/failed/timed out), result records, bounded retry and concurrency limits.
- [ ] Execute inspection jobs outside HTTP request handling; isolate browser test execution from the production API and restrict targets/commands to approved configurations.
- [ ] Store run summaries, logs and reports; expose history, status, failure context and comparisons in the B-end.
- [ ] Keep destructive tests in a dedicated test environment and prevent synthetic test events from contaminating production analytics.
- [ ] Decide whether a separate worker/queue is required; Node.js/TypeScript is a candidate for the Playwright/Lighthouse runner even if the core backend is Go. Add Redis/BullMQ only if the job workload justifies them.

**Exit criteria:** The administrator can start a permitted inspection, monitor its status and review actual results from the B-end. A failure or timeout is recorded without making the public site unavailable.

## Phase 9 — Infrastructure, deployment and CI/CD

- [ ] Define development, staging (if needed) and production configuration; keep secrets outside Git.
- [ ] Build independently deployable images/artifacts for C-end, B-end, API, worker and BFF (if introduced), using language-specific build/test steps.
- [ ] Deploy on a VPS using Docker Compose and Nginx; configure domain/subdomain routing and HTTPS.
- [ ] Protect admin/API access and database network boundaries; expose only required public endpoints.
- [ ] Establish GitHub Actions build/test/release workflows for changed applications and documented rollback.
- [ ] Add readiness checks, resource limits, log rotation, persistent volumes and automated database backups.
- [ ] Test restoration and a failed deployment recovery; document manual operational procedures.
- [ ] Ensure the routing/deployment design can add future apps without requiring changes to unrelated products.

**Exit criteria:** Public portfolio and authenticated admin run on the intended domain arrangement; a repeatable deployment, rollback and restore procedure has been verified.

## Phase 10 — Production release and continuous improvement

- [ ] Perform functional, accessibility, security and performance verification before production launch.
- [ ] Publish initial professional content and representative engineering/travel blog posts.
- [ ] Record actual baseline quality metrics and the known limitations of the first release.
- [ ] Maintain issues, changelog, release notes and prioritised backlog; use actual feedback and telemetry to guide changes.
- [ ] Publish case studies/engineering notes explaining important decisions, trade-offs, measured outcomes and lessons learned.
- [ ] Review shared packages when a second small application has a genuine reuse case; promote reusable code only after evidence of multiple consumers.
- [ ] Evaluate additional capabilities (advanced monitoring, queue, object storage, automation) when needed.

**Exit criteria:** A maintained production website and console with documented operating procedures and credible evidence of full-stack engineering and product decisions.

## Working agreements

- [ ] Keep this roadmap current; check off tasks only after verified acceptance criteria.
- Deliver vertical slices and deploy early. Basic CI, security, accessibility and testing begin in Phase 2 rather than being postponed to the end.
- Prefer a modular monolith and simple infrastructure until real constraints warrant change.
- Application-specific logic belongs to its owning application; only stable cross-app contracts/configuration/utilities belong in shared packages.
- Avoid introducing new frameworks, services or packages solely for résumé value.
- Use ADRs for consequential decisions; keep documentation proportional to complexity.
- This roadmap does not commit to a deadline, future product scope, paid infrastructure purchase or additional technology beyond the agreed direction.
