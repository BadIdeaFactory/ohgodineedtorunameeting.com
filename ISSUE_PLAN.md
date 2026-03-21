# seconded.io — GitHub Issue Plan

This document outlines the feature-grouped issue plan for building a multi-tenant voting platform. Issues are grouped by feature area without strict ordering — pick up what's needed.

## Context & Decisions

| Area | Decision |
|------|----------|
| **Product scope** | Voting platform (quorum + votes). Not agendas/minutes. Conventions, reorgs, meetings, async votes. |
| **Stack** | Vue 3 + Express + TinyPg + PostgreSQL. SSE for real-time. No ORM. |
| **Tenancy** | Multi-tenant: Org → Meeting → Motion → Choice |
| **Auth** | Own IdP + external OAuth/SSO. Invitation codes. Self-registration. |
| **Permissions** | Granular RBAC at org/meeting/motion levels |
| **Vote secrecy** | Configurable per motion (org/meeting defaults). Anonymous votes use ballot tokens. |
| **Voting methods** | Strategy pattern — extensible at code level. Ship multi-select first. |
| **Motion timing** | Fully flexible: live, time-windowed, or open-ended per motion. Concurrent motions allowed. |
| **Transparency** | Audit trail + watcher role now. Public results pages / embeds / API later. |
| **UX** | Mobile-first. WCAG 2.1 AA hard requirement. |
| **Testing** | Full pyramid (unit + integration + E2E) with CI gates and coverage thresholds. Load testing. |
| **Infra** | Docker Compose for local dev. DigitalOcean App Platform for prod. |
| **API** | REST only (well-documented, UI is one consumer). |

---

## Feature Group 1: Project Foundation & Infrastructure

### 1.1 — Monorepo scaffolding
Set up npm workspaces monorepo structure with three packages:
- `packages/server` — Express API
- `packages/client` — Vue 3 SPA
- `packages/shared` — TypeScript types, DTOs, validation schemas

Include: TypeScript strict mode config, ESLint + Prettier config, shared tsconfig base.

### 1.2 — Docker Compose local development environment
Create a `docker-compose.yml` for local development:
- PostgreSQL service
- Server (Express) service with hot reload
- Client (Vue) service with HMR
- Shared volume mounts for the monorepo packages

Include a `.env.example` with all required environment variables documented.

### 1.3 — Database migration framework
Set up a migration runner (raw SQL migrations, not ORM-generated):
- Numbered migration files in `packages/server/migrations/`
- Up/down migration support
- Migration tracking table
- CLI command to run migrations
- Auto-run on server startup (configurable)

### 1.4 — CI/CD pipeline (GitHub Actions)
- Lint check (zero warnings)
- Type check
- Unit tests with coverage threshold
- Integration tests against a real PostgreSQL instance
- E2E tests
- Build verification
- Coverage reporting
- All checks required before merge

### 1.5 — DigitalOcean App Platform deployment config
- App spec for API service, client static site, managed PostgreSQL
- Environment variable configuration
- Auto-deploy from main branch
- Migration execution on deploy

### 1.6 — Logging & error handling infrastructure
- Structured logging (Pino) with request correlation IDs
- Centralized error handling middleware
- Standard error response format
- Environment-aware log levels

---

## Feature Group 2: Authentication & Identity

### 2.1 — User model & registration (own IdP)
- User table: id, email, display_name, password_hash, created_at, updated_at, status
- Registration endpoint with email + password
- Password hashing (bcrypt/argon2)
- Email validation
- Account status (active, disabled, pending)

### 2.2 — Login & JWT session management
- Login endpoint (email + password)
- JWT access token issuance
- Token refresh mechanism
- Logout / token revocation
- Auth middleware for protected routes

### 2.3 — OAuth/SSO integration
- OAuth2 flow support (Google, Microsoft as initial providers)
- Account linking (OAuth identity → local user)
- First-login account creation from OAuth profile
- Configurable per-organization (which providers are enabled)

### 2.4 — Invitation code system
- Generate invitation codes scoped to an organization (and optionally a meeting + pool)
- Invitation codes are redeemable during registration (user creates their own account)
- Codes can be single-use or multi-use with a cap
- Codes have optional expiration
- CSV bulk generation of invitation codes
- Admin UI for managing outstanding invitations

### 2.5 — Password reset flow
- Request password reset via email
- Time-limited reset tokens
- Password update endpoint

---

## Feature Group 3: Multi-Tenant Organization Management

### 3.1 — Organization CRUD
- Organization table: id, name, slug, created_at, settings (JSONB)
- Create organization (any authenticated user)
- Creator becomes org owner
- Update organization details
- Organization settings: default vote secrecy mode, default voting method, etc.

### 3.2 — Organization membership
- Membership table: user_id, org_id, joined_at, status
- Join via invitation code
- Leave organization
- Admin: view members, remove members
- Membership status (active, suspended)

### 3.3 — Organization customization & branding
- Logo upload (stored as an asset, displayed in meeting UIs and reports)
- Organization description (rich text or markdown)
- Organization website URL (linked from meeting pages)
- Branding applied to voter-facing pages (org logo in header, etc.)

### 3.4 — CSV bulk import for org members
- Upload CSV with user info + optional pool assignments
- Generate invitation codes per row (or create accounts directly if configured)
- Validation & error reporting (which rows failed and why)
- Preview before commit

---

## Feature Group 4: RBAC & Permissions

### 4.1 — Permission model design & implementation
Design and implement a granular permission system across three scopes:

**System-level roles:**
- System admin (platform operator)

**Organization-level roles:**
- Org owner (full control)
- Org admin (manage meetings, members, settings)
- Org member (participate in meetings)

**Meeting-level roles:**
- Meeting admin (manage motions, control voting)
- Voter (cast votes)
- Watcher (read-only access to results & participation)

Permissions are the union of all applicable roles. Meeting roles can override org roles (e.g., an org member who is a watcher for a specific meeting).

### 4.2 — Permission enforcement middleware
- Route-level middleware that checks required permissions
- Scoped to the resource being accessed (org, meeting, motion)
- Consistent 403 responses with clear error messages
- Helper utilities for checking permissions in service layer

### 4.3 — Role assignment management
- API endpoints for assigning/revoking roles at each scope
- Bulk role assignment (e.g., "make all pool X members voters for this meeting")
- Role assignment UI in admin interfaces

---

## Feature Group 5: Meeting Management

### 5.1 — Meeting CRUD
- Meeting table: id, org_id, name, description, status, created_at, settings (JSONB)
- Create / update / delete meetings within an organization
- Meeting settings: default vote secrecy, concurrent vs. sequential motions (note: concurrent is the default), quorum requirements

### 5.2 — Meeting status lifecycle
- Statuses: draft → scheduled → active → completed → archived
- Status transition rules & validation
- Only active meetings accept votes
- Archival preserves all data but removes from active views

### 5.3 — Quorum tracking
- Quorum definition: minimum number/percentage of eligible voters (from a designated pool)
- Check-in mechanism for voters to establish presence
- Real-time quorum status (via SSE)
- Quorum reports (who checked in, timestamps)

---

## Feature Group 6: Voting Core

### 6.1 — Voting method plugin architecture
Design and implement a strategy pattern for voting methods:
```typescript
interface VotingMethod {
  id: string;
  name: string;
  validateBallot(ballot: unknown, motion: Motion): ValidationResult;
  tallyVotes(votes: Vote[]): TallyResult;
  getWinners(tally: TallyResult, seats: number): Winner[];
  getBallotSchema(): JSONSchema;  // describes the ballot shape for the UI
}
```
- Registry of available voting methods
- Motion references a voting method by id
- Ballot validation at vote-cast time
- Tally computation at results time

### 6.2 — Multi-select voting method (first plugin)
Implement the first voting method:
- Pick up to N choices from a list
- Abstention support
- Tally: count votes per choice
- Winners: top N by count (handle ties per configurable tie-breaking rules)
- This replicates the prototype's voting behavior

### 6.3 — Motion CRUD & status lifecycle
- Motion table: id, meeting_id, title, description, status, voting_method_id, settings, sort_order
- Statuses: draft → open → closed → finalized
- Draft: editable, not visible to voters
- Open: accepting votes (timing rules apply)
- Closed: no more votes, results computed
- Finalized: results are locked and official
- Admin can transition statuses (with override capability)

### 6.4 — Choice management
- Choice table: id, motion_id, label, description, sort_order
- CRUD for choices within a motion
- Reordering support
- Choices locked once motion is opened

### 6.5 — Ballot token system for anonymous voting
For motions configured as secret ballot:
- When a motion opens, generate a unique token per eligible voter
- Distribute token to each voter (in-memory or ephemeral — the token↔user mapping is NOT persisted to the database)
- Voter submits their vote with the token (not their user identity)
- System records: (a) that the user redeemed *a* token, (b) that the token was redeemed, (c) the vote linked to the token
- System does NOT record which token belonged to which user
- Tokens are single-use
- Handles edge cases: voter refreshes page (token must survive), voter loses token (admin can invalidate and reissue?)

### 6.6 — Non-anonymous (roll-call / open) voting
For motions configured as open/roll-call:
- Votes are directly linked to users (no token indirection)
- Vote records include user identity
- Results show who voted how

### 6.7 — Vote casting & validation
- POST endpoint to cast a vote
- Validate: voter eligibility (pool membership), motion is open, timing window, ballot format (per voting method), token validity (if anonymous)
- Prevent double-voting (one vote per user per motion)
- Return confirmation

### 6.8 — Flexible motion timing
- Timing options per motion: immediate (admin opens/closes manually), time-windowed (start/end timestamps), open-ended (no end time, admin closes manually)
- Automatic status transitions at scheduled times
- Timer display for voters (time remaining)
- Admin override: extend window, close early

### 6.9 — Voter pool eligibility
- Pool table: id, org_id, name, description
- Pool membership table: user_id, pool_id
- Motion can be restricted to one or more pools
- Eligibility checked at vote time
- CSV import for pool membership

---

## Feature Group 7: Real-Time Updates (SSE)

### 7.1 — SSE infrastructure
- Server-side SSE endpoint(s) per meeting
- Client-side EventSource management with reconnection
- Authentication for SSE connections (token-based)
- Connection lifecycle management (cleanup on disconnect)
- Scalability considerations (connection limits per instance)

### 7.2 — Real-time event types
Events to broadcast:
- Motion status changes (opened, closed, finalized)
- Vote count updates (aggregate only — not individual votes)
- Quorum status changes
- Meeting status changes
- Timer updates (for time-windowed motions)

---

## Feature Group 8: Results & Reporting

### 8.1 — Vote tallying engine
- Tally computation delegated to voting method plugin
- Results computed when motion closes
- Results stored for fast retrieval (don't recompute on every request)
- Recalculation capability (if a vote is invalidated)

### 8.2 — Results display
- Voter view: see results after motion is closed/finalized
- Admin view: see live statistics during voting (aggregate counts), full results after
- Watcher view: results without individual vote attribution (for secret ballots)
- Visual presentation: bar charts, percentages, winner highlighting

### 8.3 — Audit trail logging
- Log all significant actions: user auth events, role changes, motion status transitions, vote cast (without revealing anonymous vote content), setting changes
- Audit log table: id, timestamp, actor_id, action, resource_type, resource_id, details (JSONB), ip_address
- Queryable by admins (filterable by time range, actor, action type)
- Immutable (append-only, no updates/deletes)
- Export to CSV/JSON

### 8.4 — Watcher role & views
- Read-only access scoped to meetings the watcher is assigned to
- See: meeting info, motion list, motion results (after closed), participation lists (who voted, not how — for secret ballots)
- Cannot see: drafts, admin controls, individual vote content (for secret ballots)
- Dedicated watcher UI with meeting report views

---

## Feature Group 9: Onboarding Flows

### 9.1 — Organization creation flow
- Authenticated user can create a new organization
- Set org name, slug, initial settings
- Creator is assigned org owner role
- Guided setup: create first meeting, configure auth providers

### 9.2 — Invitation code redemption flow
- User receives invitation code (via email, printed slip, QR, etc.)
- User visits registration page, enters code
- Code resolves to: org membership + optional meeting roles + optional pool memberships
- User creates their account (or links existing account)
- User is placed into the correct org/meeting/pool context

### 9.3 — Self-registration with org discovery
- User registers without an invitation
- Can browse/search for organizations (if org allows public discovery)
- Request to join an organization (requires admin approval)

### 9.4 — CSV bulk import with invitation generation
- Admin uploads CSV: name, email, pool assignments, role
- System generates invitation codes per row
- Optionally sends email invitations
- Admin can download CSV of generated codes for manual distribution
- Handles duplicates and validation errors gracefully

---

## Feature Group 10: Frontend & UX

### 10.1 — Design system & component library
- Mobile-first responsive design system
- Accessible component library (WCAG 2.1 AA)
- Typography, color, spacing tokens
- Reusable form components (inputs, selects, buttons, modals)
- Loading states, error states, empty states
- Dark mode support (optional, but design tokens should allow it)

### 10.2 — Voter interface
- Dashboard: active meetings, open motions, recent results
- Motion view: description, choices, ballot interface (adapts to voting method)
- Vote confirmation & receipt
- Results view (after motion closes)
- Pool & eligibility information

### 10.3 — Admin interface
- Organization management (settings, members, pools)
- Meeting management (CRUD, status control, quorum dashboard)
- Motion management (CRUD, status transitions, timing, results)
- User management (roles, invitations, CSV import)
- Audit log viewer

### 10.4 — Watcher interface
- Meeting reports dashboard
- Motion results views
- Participation reports
- Quorum reports

### 10.5 — Accessibility audit & compliance
- WCAG 2.1 AA compliance review of all interfaces
- Keyboard navigation for all flows
- Screen reader testing
- Color contrast verification
- Focus management
- ARIA labels and roles
- Automated a11y testing in CI (axe-core)

---

## Feature Group 11: Testing & Quality

### 11.1 — Unit test framework & patterns
- Vitest configuration for server and client packages
- Testing patterns and helpers (factories, fixtures)
- Service-layer unit tests (mock database)
- Vue component tests (Vue Test Utils)
- Coverage thresholds configured

### 11.2 — Integration test setup
- Test database provisioned via Docker Compose
- Migration runner for test DB
- API endpoint integration tests (supertest)
- Database query tests against real PostgreSQL
- Test isolation (transaction rollback or truncation between tests)

### 11.3 — E2E test framework
- Playwright setup and configuration
- Critical flow tests: registration, login, create meeting, open motion, cast vote, view results
- Accessibility assertions in E2E tests
- Screenshot comparison for visual regressions (optional)

### 11.4 — CI gates & enforcement
- Coverage thresholds (e.g., 80% line coverage minimum)
- All tests must pass before merge
- Lint + type check + format check
- Build must succeed
- E2E tests run against built artifacts

### 11.5 — Load & stress testing
- Load test framework (k6 or Artillery)
- Scenarios: concurrent vote casting, SSE connection scaling, bulk result retrieval
- Baseline performance benchmarks
- CI integration (run on release branches or on-demand)

---

## Future Work (Not in initial issue set)

These are acknowledged but explicitly deferred:
- Public results pages & embeddable widgets
- Third-party API access (OAuth2 provider)
- Webhooks for external integrations
- Additional voting methods (ranked choice, approval, etc.)
- Runtime plugin loading
- Native mobile apps
- Multi-language / i18n support
- Advanced analytics & dashboards
