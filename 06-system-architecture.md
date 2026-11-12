# MS-COMPLEX! V2 — Master System Blueprint

**Version:** 1.0 (architecture proposal)  
**Date:** 2026-11-12  
**Status:** Draft: architecture/design before implementation  
**Repository:** `Complex9027/ms-complex-v2`  
**Companion:** `docs/01-product-requirements.md`

> **Scope boundary:** This document describes what should be built, how the parts communicate, and how to control cost, security and complexity. It does **not** mean the backend is already deployed, providers are connected or the design is approved. The existing `ms_complex.web.app` site remains live and untouched during V2 development.

---

## 1. Architecture executive summary

**Recommended pattern:** A modular React/TypeScript single-page application with Firebase Authentication, Cloud Firestore and Firebase Hosting, browser-local storage for private PDF binaries, and a separately deployable **optional trusted API** for later AI generation and verified quiz grading.

Why this approach:
- The student experience can launch without paid Cloud Functions or Firebase Storage.
- Learning modules share one navigation/design system but are isolated in code.
- Firestore Security Rules enforce per-user access and published-content boundaries.
- Heavy PDF and optional AI code can be lazy-loaded.
- Later backend, object storage and search providers can be exchanged behind interfaces.
- The existing website is treated as a reference, not as a codebase to port.

### 1.1 Proposed architecture diagram

```mermaid
flowchart LR
    U[Student / Editor / Administrator] --> B[Browser: React + TypeScript SPA]
    B --> H[Firebase Hosting: public app shell]
    B --> A[Firebase Authentication]
    B --> F[Cloud Firestore]
    B --> L[Browser IndexedDB: local PDF binaries + viewer cache]
    B --> P[PDF.js: local viewer and text extraction]
    B -. P1 AI request .-> W[Trusted API Gateway: Cloudflare Worker candidate]
    W -. optional .-> G[Gemini API or approved AI provider]
    W -. verified scoring P1 .-> S[Protected quiz answers + trusted attempt writes]
    S -. backend-authorized access .-> F
```

**Trust boundaries:** Browser and user files are untrusted. Firebase Authentication proves an identity, not an admin role. Firestore Security Rules are the principal access control for browser-driven data. The future API gateway independently validates identity, permissions, payloads, quotas and provider calls. The service worker is not an authorization layer.

## 2. Architecture decision records (ADR)

| ADR | Decision | Reason | Revisit when |
|---|---|---|---|
| A-001 | React + TypeScript + Vite | Modular UI, typing, development speed, mature ecosystem | Build/performance data suggests change |
| A-002 | React Router | Nested route layouts and deep-link navigation | Strong concrete routing issue emerges |
| A-003 | CSS design tokens + reusable components | Consistent light/dark themes without heavy dependency | Design system proves insufficient |
| A-004 | Firebase Auth + Firestore | Existing familiarity, rules-based user data access, Spark-compatible start | Quotas or product needs change |
| A-005 | Firebase Hosting | Existing deployment experience | Operations/traffic demand alternative |
| A-006 | PDF.js loaded only on PDF routes | Mature rendering with lower initial application cost | Proven technical gap |
| A-007 | IndexedDB for local private PDF files | Avoid paid Storage dependency in P0 | Private cloud object storage approved |
| A-008 | AI via separate trusted endpoint, not browser | Keeps provider secrets off clients; controls abuse | Provider/backend selected |
| A-009 | Firestore as canonical progress/notes store | Cross-device sync for structured private records | Data scale justifies a change |
| A-010 | No authoritative scoring solely in browser | Prevents misrepresentation of easily forged scores | Trusted backend available |
| A-011 | Small feature modules; not microservices | Reduces maintenance overhead for one-developer project | Clear operational need for split |
| A-012 | New V2 project isolated from live V1 | Protects functioning site during development | Controlled final migration/cutover |

**Avoid premature stack additions:** Do not introduce a paid design platform, search SaaS, Redis, container infrastructure, microservices, multiple frontend frameworks or extra state libraries merely because they are popular.

## 3. Environments and deployment separation

| Environment | Location | Purpose | Safety constraint |
|---|---|---|---|
| Local development | Windows + VS Code | Normal coding and tests | `.env.local` never committed |
| Local emulators | Firebase Auth/Firestore emulators | Test authorization and CRUD | Use seeded fake users/data |
| V2 staging | Separate Firebase project if accessible on Spark | Integration and tester review | Must **not** share production project or overwrite V1 Hosting |
| V1 production | Existing `ms_complex.web.app` site | Remains live as a reference | No V2 deployment until explicit cutover approval |
| V2 production | Planned release destination | Serve approved replacement | Backup/migration and rollback prerequisite |

**Important URL detail:** The `ms_complex.web.app` default hostname belongs to the existing Firebase project. A separate staging project has a different default hostname. To retain that original site address, plan a controlled deployment to the original Hosting project **only after** readiness checks, or choose and configure a custom domain later. Never assume simply switching repositories transfers the URL.

### 3.1 Branch strategy
- `main`: documented, reviewed baseline; always buildable.
- `feature/<name>`: one scoped feature/architecture task.
- Pull request: references requirement ID, screenshots for UI, test evidence, risk notes.
- Tags: `v0.1.0` first functioning vertical slice; `v1.0.0` first approved release (proposed naming).
- Treat CI as a merge gate; avoid direct experimental work on `main`.

## 4. Repository layout (target; do not generate all code at once)

```text
ms-complex-v2/
├── README.md
├── .gitignore
├── .env.example
├── package.json
├── vite.config.ts
├── tsconfig.json
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
├── public/
│   ├── manifest.webmanifest
│   └── icons/
├── docs/
│   ├── 01-product-requirements.md
│   ├── 02-feature-catalogue.md
│   ├── 03-user-roles-and-permissions.md
│   ├── 04-sitemap-and-navigation.md
│   ├── 05-user-journeys.md
│   ├── 06-system-architecture.md
│   ├── 07-database-schema.md
│   ├── 08-api-specification.md
│   ├── 09-security-model.md
│   ├── 10-design-system.md
│   ├── 11-testing-plan.md
│   ├── 12-deployment-plan.md
│   └── 13-cost-and-service-limits.md
├── design/
│   └── figma-project-reference.md
├── src/
│   ├── app/                # providers, routes, global error boundaries
│   ├── components/         # shared semantic UI components
│   ├── styles/             # design tokens and global CSS
│   ├── lib/                # firebase config, validation, utilities
│   ├── services/           # typed repositories and API gateway clients
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── catalog/
│   │   ├── lessons/
│   │   ├── pdf-studio/
│   │   ├── notebook/
│   │   ├── quizzes/
│   │   ├── progress/
│   │   ├── bookmarks/
│   │   ├── settings/
│   │   └── admin/
│   └── types/
├── workers/                 # optional P1 trusted backend, not P0 prerequisite
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── rules/
│   └── e2e/
└── .github/
    └── workflows/
        └── ci.yml
```

**Coding boundary:** A feature owns its screens, hooks and view-specific components. Shared backend access lives behind typed service functions. No view should directly scatter large Firestore queries throughout JSX. Shared UI components should be domain-neutral; keep lesson- or quiz-specific components in their feature folder.

## 5. Application layers and component contracts

| Layer | Responsibility | Must not do |
|---|---|---|
| `app/` | Providers, routing, authenticated layout, error/loading boundaries | Own business data transformations |
| `components/` | Accessible reusable presentation | Call arbitrary admin APIs |
| `features/` | User journeys, forms, study experiences | Embed unprotected credentials |
| `services/` | Data access, DTO mapping, validation, caching strategy | Rely on UI as security enforcement |
| `lib/` | Provider configuration and pure utilities | Mix unrelated feature state |
| Firestore rules | Data ownership, membership, privileged writes | Trust client-controlled claims |
| Optional API Worker | Secret-bearing calls, validation, limits and authoritative grading | Accept browser-provided roles/scores |

**State ownership recommendation:**
- URL state: selected exam/subject/lesson, safe filters and tab state.
- Firebase Auth provider: identity/session.
- Membership provider: separate approval and role document, with loading/error states.
- Firestore: canonical server-persisted notes/progress/lesson metadata.
- IndexedDB: private local PDF binaries and device-specific reader state.
- Component state: temporary forms, dialogs, editor drafts before save.

Avoid a second ad-hoc router, multiple overlapping event buses or a giant global object as in legacy structures.

## 6. Authentication, membership and authorization

### 6.1 Membership lifecycle

```mermaid
stateDiagram-v2
    [*] --> Anonymous
    Anonymous --> Pending: Sign up / first login
    Pending --> Approved: Admin approves
    Pending --> Suspended: Admin suspends
    Approved --> Suspended: Admin suspends
    Suspended --> Approved: Admin restores
    Pending --> Deleted: Account removed
    Approved --> Deleted: Account removed
    Suspended --> Deleted: Account removed
```

**Recommended roles:** `student`, `editor`, `admin`, `owner`. **Account state:** `pending`, `approved`, `suspended` is a separate field. Role and state are not synonymous.

### 6.2 Access matrix (recommended baseline)

Legend: R=read, C=create, U=update, P=publish, M=manage; `own` = only user's records; `pub`=published.

| Resource / action | Pending | Student | Editor | Admin | Owner |
|---|---|---|---|---|---|
| Own profile | R/U limited | R/U limited | R/U limited | R/U limited | R/U limited |
| Own membership status | R | R | R | R | R |
| Published catalog/lessons | — | R(pub) | R(pub) | R(pub) | R(pub) |
| Private notes/progress | — | R/C/U own | R/C/U own | R/C/U own | R/C/U own |
| Draft content/quiz | — | — | R/C/U assigned | R/C/U | R/C/U |
| Publish/archive catalog | — | — | — | P | P |
| Account approval/suspension | — | — | — | M within policy | M |
| Assign admin/owner role | — | — | — | — | M |
| Production configuration | — | — | — | — | M |

**Account bootstrap:** After first owner sign-in, establish the initial `owner` membership via a **trusted administrative console/authorized privileged operation**, not via a public self-registration API. Member creation in a browser, if allowed at all, must be constrained to `pending` + `student` and a strict field allowlist. All further role elevation is owner-only.

**Admin actions:** A browser-based admin UI is not itself a trusted backend. Firestore rules must enforce allowable transitions and field restrictions even when a malicious user writes via the Firebase SDK directly. Where a feature requires a **tamper-proof** audit log, verified score or privileged side effect, add the trusted backend before claiming that guarantee.

### 6.3 Authorization checkpoints
1. Authenticated user ID from Firebase Auth.
2. `memberships/{uid}` is loaded and status is approved.
3. Requested operation passes role/content/owner rules.
4. Rule denies unknown, missing or malformed membership records by default.
5. Sensitive data queries include explicit owner/status filters because **Firestore rules are not filters**.
6. Gateway requests independently verify the Firebase ID token and membership, not a client-supplied `role` string.

## 7. Firestore data model (proposed logical schema)

This is a logical first pass. Before coding, `docs/07-database-schema.md` must define exact field types, indexes, validation and security rules per collection. Firestore document size, read/write billing and query patterns shape the final design.

### 7.1 Global account and catalog collections

| Path | Key fields | Writers | Readers |
|---|---|---|---|
| `users/{uid}` | displayName, preferences, createdAt, updatedAt | Owner of permitted profile fields; admin restricted | Owner; admin for support |
| `memberships/{uid}` | status, role, approvedAt, approvedBy, allowedTracks | Trusted bootstrap and authorized admin/owner with role restrictions | Self; authorized admin |
| `examTracks/{examId}` | slug, title, sortOrder, isPublished | Admin/owner | Approved user if published |
| `subjects/{subjectId}` | examTrackId, title, sortOrder, isPublished | Admin/owner | Approved user if published |
| `units/{unitId}` | subjectId, title, sortOrder, isPublished | Admin/owner | Approved user if published |
| `topics/{topicId}` | unitId, title, sortOrder, isPublished | Admin/owner | Approved user if published |
| `lessons/{lessonId}` | topicId, title, summary, contentBlocks, version, publishedAt, isPublished | Authorized publisher | Approved user if published |
| `resources/{resourceId}` | lessonId/topicId, label, type, visibility, URL/source rights | Authorized publisher | Approved user if published |
| `contentDrafts/{draftId}` | kind, ownerUid, fields, reviewStatus, version | Editor/admin per policy | Assigned editor/admin |

**Recommended separation:** Student-readable published content is distinct from editor-only drafts. Do not make a single broad `list()` query over mixed private/draft/public collections and expect rules to filter prohibited items. For very long lessons, split ordered content blocks into subcollections or otherwise keep documents within Firestore limits.

### 7.2 Student-private collections

| Path | Key fields | Writers | Readers |
|---|---|---|---|
| `userNotes/{uid}/items/{noteId}` | title, body, examTrackId, topicId, updatedAt | Same `uid` | Same `uid` |
| `userBookmarks/{uid}/items/{bookmarkId}` | targetType, targetId, createdAt | Same `uid` | Same `uid` |
| `userProgress/{uid}/items/{lessonId}` | status, lastVisitedAt, completedAt, revisionFlag | Same `uid` with validated fields | Same `uid` |
| `userDocuments/{uid}/items/{docId}` | filename, contentHash, pageCount, localOnly, updatedAt | Same `uid` | Same `uid` |
| `userAnnotations/{uid}/docs/{docId}/items/{annotationId}` | page, anchor, quote/geometry, kind, note, updatedAt | Same `uid` | Same `uid` |
| `practiceAttempts/{uid}/items/{attemptId}` | quizId, answers, score, scoreType=`practice`, submittedAt | Same `uid` with strict practice-only fields | Same `uid` |
| `verifiedAttempts/{uid}/items/{attemptId}` | quizId, result, resultVersion, verifiedAt | Trusted server only | Same `uid`; authorized admin limited |

**Local storage:** IndexedDB contains device-specific selected PDF binary or reference, local viewer preferences and non-sensitive caches. `userDocuments` stores **metadata only**; a cloud metadata record never guarantees that the PDF binary exists on another device. Use a document content hash and explicit reattachment to associate annotations correctly.

### 7.3 Quizzes and trusted operations

| Path | Key fields | Writers | Readers |
|---|---|---|---|
| `quizDrafts/{draftId}` | ownerUid, questionDrafts, reviewStatus | Editor/admin | Authorized editor/admin |
| `quizzes/{quizId}` | title, topicId, version, questionCount, settings, published | Admin/owner | Approved students if published |
| `quizzes/{quizId}/questions/{questionId}` | prompt, choices, order, media | Admin/owner | Approved students if quiz published |
| `quizAnswerKeys/{quizId}` | correctChoices, explanations, scoringVersion | Privileged admin/server | Editors/admin if explicitly needed; **never students** |
| `aiJobs/{uid}/items/{jobId}` | type, status, createdAt, errorCode, outputRef | Trusted worker/server | Owner for permitted metadata |
| `auditEvents/{eventId}` | actorUid, action, target, timestamp, requestId | **Trusted server**, P1 | Authorized admin/owner only |

**Important P0/P1 distinction:** A practice quiz can include answer explanations in a browser-delivered post-submission payload, but this is not secure high-stakes grading. For a later **verified** quiz, question content must not include hidden answer keys. The future gateway reads protected keys via approved server credentials and creates `verifiedAttempts` directly.

**Optional optimization:** Avoid huge append-only event streams in Firestore initially; they can consume a free-tier read/write allowance quickly. Use aggregated progress where practical.

### 7.4 Data invariants
- Every user-owned record lives under the authenticated UID and cannot be reassigned by a client.
- Profile edits cannot change `role`, `status`, approval timestamps or system fields.
- Catalog/slugs/foreign keys are validated before publish; deleting a parent may require soft deletion or migration of children.
- Published lesson/quiz versions are stable for an in-progress attempt; a new version should not silently rewrite old results.
- Quiz attempts have immutable submission timestamps and an explicit trust level.
- For annotation integrity, anchors identify PDF hash, page and selected text/coordinates; annotations on unmatched file versions must not be silently merged.
- Private data is not included in public Hosting responses or general PWA cache storage.
- Never trust client-maintained counters, admin claims or AI billing numbers for quota enforcement.

## 8. Firestore rules specification (not executable code yet)

The actual rules must be written and tested with the emulator before any usable app release.

**Rule groups:**
1. **Default deny:** no catch-all allow.
2. **Self profile:** owner can read/update only permitted fields; strict create schema; no role/status properties.
3. **Membership:** self read; registration creates a fixed pending/student record (if that flow is selected); no self-promotion; only permitted admin/owner status actions; owner-only role assignment.
4. **Catalog:** approved users read published records; authorized editors read their drafts; admin-only publish/archive.
5. **Notes/progress/bookmarks/annotations:** paths must match `request.auth.uid`; updates restrict data types, size and mutable keys.
6. **Quiz private records:** students can read published questions only; cannot read private answer keys; practice records constrained to practice type; verified records server-only writes.
7. **Admin:** access checked against trusted membership; suspended admin access denied; owner role cannot be assigned by admin.
8. **Queries:** query predicates align with rules; no unbounded listing of another learner's private data.

**Security rules test matrix, minimum:**
- Anonymous user cannot list private catalog, notes or memberships.
- Pending user cannot access published catalog (if approval-gated default is selected).
- Student A cannot read/write Student B notes, progress, annotations or attempts.
- Student cannot make self approved/editor/admin/owner.
- Editor cannot publish or elevate a role.
- Admin cannot mint owner or bypass forbidden fields.
- Suspended account cannot use protected flows even with an existing session.
- Student cannot read unpublished lessons or `quizAnswerKeys`.
- Student cannot create a server-verified attempt.
- Malformed/oversized writes are rejected where rules can enforce limits.
- Queries with improper filters fail as designed.

**Caution:** A security rule that allows one matching path may override an intended narrower deny; test rule overlap. Do not assume UI tests alone verify authorization.

## 9. PDF Studio architecture and persistence

### 9.1 PDF processing flow

```text
User selects local PDF
    ↓
Validate size/type and show file access disclosure
    ↓
Load via PDF.js in browser (worker-backed)
    ↓
Extract searchable text where present
    ↓
PDF viewer renders only needed pages
    ↓
Annotations are saved using file hash + page/anchor data
    ↓
Local binary/view state stored in IndexedDB where supported
    ↓
Optionally sync annotation metadata to the owner's Firestore documents
```

**Security and performance rules:**
- Check upload type, size and fail gracefully on malformed PDFs.
- PDF.js worker should be compatible with the bundled viewer version.
- Lazy-load the PDF feature; do not load the full renderer on initial dashboard entry.
- Prefer browser rendering to sending private PDF data to a server.
- Limit local caches and provide an explicit clear-local-data function.
- Never create `fetch` routes that mirror arbitrary authenticated PDFs into a public cache.
- Inactive tabs and large documents should not render all pages simultaneously.
- Use proper text/position anchors; highlights tied only to raw absolute screen coordinates are brittle.
- Do not claim OCR support without a separate OCR component.

### 9.2 PDF sync tiers

| Capability | P0 | P1/P2 |
|---|---|---|
| Read local PDFs | Yes | Yes |
| Search/zoom/navigation | Yes | Yes |
| Highlight, bookmarks, annotations | Yes | Yes |
| Cloud sync of notes/annotation metadata | Optional in P0 with user scope | Improved conflict handling |
| Cloud storage of private PDF binary | No | Only with approved private storage solution |
| OCR and AI document summaries | No | Explicit opt-in; separate provider review |

**File-size policy:** Set a tested initial size ceiling after benchmarking rather than promising 200 MB uploads. Browser memory, mobile limits and Firebase Hosting do not justify unlimited upload handling.

## 10. Quiz engine architecture

### 10.1 Question schema proposal

```text
Quiz
  id, version, topicId, title, published, orderMode,
  durationSec?, explanationPolicy, scoringMode

Question (public)
  id, promptBlocks, choiceIds[], choices[], difficulty,
  mediaRefs[], order, type='single_choice'

Answer key (private, server use)
  quizId, quizVersion, answersByQuestionId,
  explanationByQuestionId, scoringPolicyVersion

Attempt
  uid, quizId, quizVersion, selectedChoices,
  submittedAt, score, trustLevel = 'practice' | 'verified'
```

### 10.2 Submission modes

**P0 — Practice mode:** Client evaluates a published learning quiz and shows explanations after submission. Its attempt history is explicitly labeled `practice`; the browser score is not trusted for permissions, ranking, certificates or exam placement. Content authors may choose that explanations/answers are not fetched until submission for normal UX, but browser-side delivery offers no security guarantee.

**P1 — Verified mode:** A backend endpoint accepts answers, fetches private authoritative keys, validates question/version eligibility, applies scoring and writes a trusted attempt. The backend must not accept a client-provided `score`, `role`, `submittedAt` or answer key as authoritative. Protect against duplicate submissions with attempt IDs/idempotency and documented time policy.

**AI quiz generation:** AI generates a draft with schema validation and error correction; an editor reviews factual accuracy, option quality, answer ambiguity and explanation before publication. Do not accept generated JSON as safe or correct without validation.

## 11. Optional API gateway — P1

**Candidate:** Cloudflare Workers, subject to validated terms, execution limits and account eligibility. Another suitably trusted backend can replace it without redesigning React features.

### 11.1 Proposed API surface

| Method | Path | Purpose | Trust |
|---|---|---|---|
| `POST` | `/v1/ai/quiz-drafts` | Generate draft questions from selected content | Auth + approved membership + rate limits + provider key |
| `POST` | `/v1/ai/explain` | Explanation for approved selected text | Auth + consent/size limit |
| `POST` | `/v1/quiz-attempts/verified` | Score and save verified attempt | Auth + private answer keys + idempotency |
| `GET` | `/v1/health` | Public minimal health result, if needed | No secret/data leak |

**Standard response shape:** `{ ok, data, error: { code, message }, requestId }`. Data fields and validation schemas must be documented before any endpoint exists.

### 11.2 Security checklist for every protected API
- Verify Firebase ID token cryptographically: issuer, audience/project ID, expiry, signature and revoked/suspended status as required.
- Fetch current membership from a trusted source; do not trust `role` in request body or a cached browser flag.
- Verify request origin/CORS policy, but **never** treat CORS as authentication.
- Validate method, body type, schema, length, allowed content sources and permissible operation.
- Keep AI provider keys and service-account secrets in server-side secret storage only.
- Enforce per-user limits server-side; don't claim robust quotas from browser counters.
- Sanitize/minimize logs; avoid personal PDF text or full prompts in standard diagnostics.
- Return safe error codes and request IDs, not exception dumps or service credentials.
- Validate AI output against a strict schema and require content review.
- Test token expiration, abuse cases, malformed payloads, quota exhaustion, provider errors and retry safety.

### 11.3 AI privacy and cost policy
- Gemini app subscriptions and the **Gemini Developer API** have separate usage and billing arrangements; assume no included API allowance based solely on a consumer subscription.
- Google documents that content sent through certain Gemini API free tiers may be used to improve products; confirm provider model/tier terms before transmitting private notes or PDFs.
- Default the app's API-driven AI features **off** until a provider, consent, quotas and safe data-use path are explicitly approved.
- First experiment with non-private public sample paragraphs in a sandbox, not real private student documents.
- Allow AI functionality to fail without disabling the rest of the learning app.

## 12. Cost and quotas register (official provider docs, checked 2026-11-12)

| Service | Free-tier consideration | Architectural consequence |
|---|---|---|
| Firebase Hosting | Spark has no-cost quotas and restrictions | Monitor transfer/storage; deploy only built static assets |
| Firebase Authentication | Supported methods/quotas vary; phone features may differ | Email/password + Google first; review phone separately |
| Cloud Firestore Standard | Free tier currently lists 1 GiB stored, 50,000 reads/day, 20,000 writes/day and 20,000 deletes/day for eligible database | Avoid high-frequency listeners/writes and oversized documents |
| Cloud Storage for Firebase | Blaze required, including access to default buckets, from 2026-02-03 | **Not a P0 dependency** |
| Firebase Cloud Functions | Deployment/use requires eligibility/billing arrangements beyond assumed Spark setup | **Not a P0 dependency** |
| Cloudflare Workers Free | Published 100,000 requests/day with 10 ms CPU per request and other restrictions | Future gateway must be benchmarked; no unlimited guarantees |
| Gemini Developer API | Model-specific free and paid tiers and data-use conditions | No AI key in frontend; separate approval before use |
| Figma Starter | Free offering with collaboration/feature limits that can change | Stay within available plan; no purchase needed to draft screens |
| GitHub / VS Code / local tests | Free entry options; hosted runner quotas can apply | Run heavy tests locally if necessary |

**Cost policy:** No credit-card setup, paid plan or usage-based billing is required merely to start development. If a desired P1 capability cannot safely operate without billing, it stays deferred rather than being silently enabled.

**Firestore budgeting tip:** Initial dashboard should query only needed user documents and paginated catalog pages. A real-time listener on many high-volume collections can exhaust read quotas. Define indexes and cache strategy based on measured query counts.

## 13. PWA and caching policy

**Allowed initial cache categories:** Build-hashed, public static app assets, icons and possibly explicitly designated public learning assets that are safe to share.

**Forbidden general cache categories:** Firebase Auth responses, tokens, user profile/notes, private annotation APIs, AI request/response bodies, verified attempts, authenticated Firestore responses, signed URLs and arbitrary same-origin GET requests.

**Implementation strategy:**
1. Begin with a normal online SPA; do not introduce a service worker until normal behavior is reliable.
2. Add PWA manifest and an explicit, versioned asset allowlist in P1.
3. Ensure cache invalidation on deploy.
4. Separate locally owned user documents in IndexedDB by UID/device and provide a clear-local-data action.
5. On logout, clear private in-memory state and evaluate whether local private caches should be purged; never expose a prior user's notes after a new account signs in.
6. Test offline/online transitions, stale assets, multi-account use and content updates.

**Offline guarantee boundary:** Offline app shell availability is not the same as offline availability of every authenticated lesson or cloud-synced note.

## 14. Security threat model (priority threats)

| Threat | Impact | Required control |
|---|---|---|
| Student accesses another student's private notes | Private-data breach | UID-scoped Firestore rules and denial tests |
| Client changes own role/approval | Privilege escalation | Immutable/privileged membership fields, explicit rule checks |
| Exposed AI API key | Unauthorized cost/abuse | Server-only secret and per-user quotas |
| Browser-forged score | Fraudulent result | P0 practice label; P1 server-calculated trusted results |
| XSS in notes/lessons | Account/data compromise | Safe renderers, sanitization for rich text, no raw unsanitized HTML |
| Malicious PDF/file | Stability or exploit risk | Maintained PDF.js, validation, isolation, size/memory controls |
| Cache leakage between accounts | Privacy incident | No private HTTP caching; account-aware local data handling |
| Broken access after suspension | Unauthorized continued access | Server/data-rule membership checks; timely state refresh |
| Unreviewed AI content | Wrong academic guidance | Draft-only workflow, source review and human publication |
| Uncontrolled file upload | Storage/billing abuse | No P0 cloud upload; future size/type/ownership limits |
| CI or repository secret disclosure | Credential compromise | `.gitignore`, secret scanning, no credential commits |
| Unapproved live deployment | Service outage | Isolated staging, release checklist and rollback procedure |

**Security review gate:** Before connecting actual Firebase Firestore production data, enumerate each collection and write positive/negative rule tests. A non-admin must be unable to call privileged operations even when bypassing React UI entirely.

## 15. Testing strategy and release gates

### 15.1 Test levels

| Test level | Tool candidate | Minimum coverage |
|---|---|---|
| Unit | Vitest | Formatting, progress logic, quiz pure functions, validators |
| Component | Testing Library | Auth states, quiz interactions, notes autosave feedback |
| Rules | Firebase Emulator Suite | Ownership, role escalation, pending/suspended, drafts and private answers |
| Integration | Local emulators + app | Main study flow and data persistence |
| End-to-end | Playwright | Sign in → lesson → note → practice quiz → progress; admin publish |
| API (P1) | Bruno / automated HTTP tests | Auth token, payload validation, quota/abuse, AI errors |
| Accessibility | Axe checks + manual keyboard | Focus, labels, dialog behavior, contrast, meaningful names |
| Performance | Browser profiler + Lighthouse | Dashboard bootstrap, PDF lazy loading, long lessons |
| Security | Rule abuse tests + code review | Deny-by-default, no unsafe HTML, secret handling |

### 15.2 CI pipeline contract

On each pull request, run as appropriate:
1. Dependency install with lockfile.
2. TypeScript check.
3. ESLint and format check.
4. Unit tests and Firestore rules tests.
5. Production build.
6. Selected smoke E2E tests (where runner budget allows).
7. Report result and block merge on failures.

No automated deploy to the V1 production site from feature branches. Release credentials must be least-privileged, never pasted into chat or committed.

### 15.3 Release checklist
- Main student flows pass.
- Access controls and negative test cases pass.
- Staging project uses correct Firebase project ID and data.
- Academic content and question explanations reviewed.
- Mobile, keyboard and dark-mode states inspected.
- No private data in app cache or console logs.
- Privacy/terms/account deletion path reviewed before broad public users.
- Monitoring and rollback steps documented.
- Explicit owner approval to deploy to production.

## 16. Design system and Figma handoff

**One master Figma file** is sufficient at this stage. Suggested pages:

```text
00 — Overview & Design Brief
01 — Foundations: typography, colors, spacing, breakpoints
02 — Components & UI States
03 — Auth & Approval
04 — Dashboard & Navigation
05 — Exam Catalog and Learning Path
06 — Lesson & Resource Library
07 — PDF Studio
08 — Quiz Studio
09 — Notebook Studio
10 — Progress, Profile and Settings
11 — Admin
12 — Mobile and Tablet
13 — Interactive Prototype
```

**Design-to-code handoff requirements:**
- Named design tokens, not a collection of isolated RGB values.
- Component variants and states; no duplicated one-off controls.
- Approved responsive measurements and content overflow behavior.
- Example long titles, math formulas, zero-data and error states.
- Keyboard focus and accessible labels for each control.
- All final icons and image assets have licensing/source notes.
- Prototype connects: Login → Dashboard → Exam → Topic → Lesson → Note → Quiz → Progress.

**Review sequence:** Establish foundations and navigation first; then design one complete student journey; then extend the reusable system to PDF, Quiz, Notebook and Admin. Do not attempt 30 disconnected polished screens before validating the primary flow.

## 17. Suggested development work packages

**Package P0-0 — Documentation & Figma foundations**
- Finalize the two baseline documents, product decisions, roles and sitemap.
- Draft design foundations, low-fidelity wireframes and clickable student flow.
- Exit: coherent UX and security plan; no major unresolved P0 blocker.

**Package P0-1 — Shell, Auth and access gate**
- Fresh Vite/React/TS app and routing, semantic layout, light/dark tokens.
- Firebase Auth, memberships, pending/suspended states and error boundaries.
- Rules/emulator tests for auth and account isolation.
- Exit: unapproved user cannot reach protected data.

**Package P0-2 — First vertical slice**
- Seed one examination track, one subject, one topic and one real lesson.
- Read lesson, bookmark it and save progress; include a note and one manually authored practice quiz.
- Exit: whole flow works under test without hardcoded fake security.

**Package P0-3 — PDF and Notebook**
- PDF.js local viewer; annotations/bookmarks; IndexedDB persistence and reattach flow.
- Private cloud notes, autosave, links where supported.
- Exit: file/privacy limitations are visible; no cross-user data access.

**Package P0-4 — Content Admin and expanded catalog**
- Draft/review/publish UI; role-limited actions; complete priority exam taxonomy.
- Exit: editor/admin workflows and negative security cases pass.

**Package P0-5 — MVP hardening**
- Responsive and accessibility review, performance budget, PWA decision, staging pilot.
- Exit: all defined P0 acceptance criteria and deployment prerequisites pass.

**P1 — Trusted AI and verified assessment**
- Decide provider/API terms, build worker secrets/auth/quota layer, generate drafts, introduce verified scores, advanced notebook and PWA.
- Exit: independent gateway tests and operational quota monitoring.

## 18. Codex operating protocol (once architecture/design are approved)

**Use Codex as an implementation agent**, not as an unsupervised project manager. Give it a narrow issue with references to these docs.

Every task should provide:
- **Context:** requirement ID, approved Figma screen or component spec, relevant schema/rules.
- **Boundary:** exact module and files allowed to change.
- **Constraints:** no paid service, no V1 production changes, no secrets, no new stack without approval.
- **Acceptance:** observable functional result, security tests, screenshots as appropriate.
- **Verification:** commands run, failing tests and unresolved limitations.
- **Delivery:** branch/commit/PR summary, changed files and instructions for local review.

**Example first coding task (only after design sign-off):**

> Initialize a React + TypeScript + Vite application for MS-COMPLEX V2. Implement only the approved shared layout shell, light/dark design tokens and routing placeholders from `docs/01-product-requirements.md` and `docs/06-system-architecture.md`. Do not connect production Firebase, deploy, introduce AI/Storage APIs or create fake authorization. Include accessible layout components and a working test/build setup. Report exactly what changed and how to test it.

**Agent review policy:** Inspect changed files and run local tests before merge. Do not let an agent change Firebase rules, production deploy settings, role policies or service secrets without explicit approval and test evidence.

## 19. Open architecture decisions and recommendations

| Question | Recommendation | Timing |
|---|---|---|
| Registration and approval | Pending-by-default, admin approval | Before auth schema |
| Public vs private catalog | Approved learners only in MVP | Before catalog rules |
| Staging Firebase | Separate V2 project + emulators | Before Firebase integration |
| Persist large note bodies | Firestore for modest documents; size cap; reconsider on evidence | Before notebook code |
| Private PDF storage | IndexedDB/local file, no Spark cloud upload | Before PDF feature |
| Quiz score trust | Practice only P0; verified backend P1 | Before quiz publishing |
| AI provider and consent | Disabled P0; explicitly review provider terms | Before AI code |
| Full text search | Begin with structured filters/catalog metadata | After content size measured |
| Audit trail | P0 basic history only; authoritative server-written audit P1 | Before claiming compliance |
| Shared community content | Admin-reviewed only; no student-to-student posting in P0 | After moderation design |
| Service worker | Add only after private-cache threat review | After normal web reliability |
| Site cutover | Written release approval and rollback | After staging pilot |

## 20. Decisions that are **not** made yet

No implementation should assume any of the following has been approved: a paid cloud account, Cloud Storage or R2 enrollment, a specific Gemini model, AI access to real user PDFs, public user profiles, an open social feed, mobile push notifications, automatic content publication, guaranteed exam-syllabus completeness or immediate replacement of `ms_complex.web.app`.

## 21. First review checkpoint (do this before code)

1. Compare the PRD's **P0/P1/P2 table** with your actual launch priorities.
2. Approve or revise the ten product decisions in the PRD.
3. Approve the account role/state matrix, especially account approvals and publishing authority.
4. Agree that local-only PDF binaries and browser-only practice scoring are explicitly labelled.
5. Confirm one initial representative learning track for the first vertical slice.
6. Begin Figma with design tokens and the end-to-end student journey.
7. Only after this, create small Codex tickets and implement them in the private repository.

---

## Authoritative provider reference links (reviewed 2026-11-12)
- Firebase pricing: https://firebase.google.com/pricing/
- Firebase Cloud Storage Blaze requirement: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Cloud Firestore free quota: https://docs.cloud.google.com/firestore/quotas
- Firestore Security Rules: https://firebase.google.com/docs/firestore/security/get-started
- Rules are not filters: https://firebase.google.com/docs/firestore/security/rules-conditions
- Cloudflare Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- Gemini API billing: https://ai.google.dev/gemini-api/docs/billing
- Gemini API pricing and use of data: https://ai.google.dev/gemini-api/docs/pricing

**Change policy:** All significant architecture changes should be recorded as a new ADR, linked to the corresponding product requirement and tested before merge.
