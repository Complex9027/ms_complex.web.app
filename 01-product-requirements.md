# MS-COMPLEX! V2 — Product Requirements Document (PRD)

**Version:** 1.0 (planning baseline)  
**Date:** 2026-11-12  
**Status:** Draft for design review; not a claim that implementation is complete  
**Project:** MS-COMPLEX! V2  
**Repository:** `Complex9027/ms-complex-v2` (private)  
**Product type:** Responsive web-based learning platform with progressive-web-app enhancements  
**Document owner:** Project owner; implementation assisted by ChatGPT/Codex  
**Companion document:** `docs/06-system-architecture.md`

> **Decision legend:** **Established requirement** = supplied in prior project discussions; **Recommended default** = proposed here, subject to review; **Deferred** = designed for later but excluded from first release. Existing code is a reference for feature discovery, **not** an implementation dependency.

---

## 1. Product vision

**Vision:** Build a reliable, extensible and visually professional learning workspace where a student can select an examination track, study structured lessons, work with PDFs and notes, practise quizzes, receive useful progress feedback, and use carefully controlled AI study tools—all through a consistent experience across desktop and mobile.

**Problem to solve:** Study material and tools become fragmented across pages, external PDFs, note applications, quiz generators and disconnected progress histories. The new product should bring them into a coherent workflow rather than reproduce the old website's tightly coupled HTML/JS structure.

**Product principles:**
1. **Learning before decoration:** fast navigation, readable content and minimal distraction.
2. **One connected workspace:** exam → subject → topic → lesson → notes/PDF → quiz → progress.
3. **Accessible by default:** keyboard support, useful contrast, readable formulas and mobile usability.
4. **Privacy and permission by design:** user data separated and role-gated in the database, not just hidden in the UI.
5. **Cost-aware and modular:** no accidental reliance on billable services, and no vendor lock-in at feature boundaries.
6. **Progressive delivery:** complete and test each vertical slice before expanding.
7. **Source-controlled documentation:** requirements, design decisions and code evolve together.

## 2. Goals, success measures and non-goals

### 2.1 Product goals
- **G1 — Discoverability:** A student can locate a subject and topic in an examination track without needing instructions.
- **G2 — Continuity:** The system remembers accessible lesson progress, bookmarks, quiz history and notes according to the documented sync limitations.
- **G3 — Study tools:** The student can read and annotate a supported local PDF, create notes and practise quizzes.
- **G4 — Content quality:** Editors can create drafts; designated administrators control publication.
- **G5 — Security:** A student cannot read another student's private notes, attempts, progress or profile.
- **G6 — Sustainability:** Development and first release operate within verified free-tier capabilities, with clear constraints for unavailable paid features.
- **G7 — Maintainability:** The project is understandable, tested and organised into functional modules.

### 2.2 Proposed measurable acceptance targets
These are **targets**, not claims of measured performance:
- At least 90% of pilot users can find a specified topic and open its lesson without assistance.
- Core task flow (login → lesson → practice quiz → progress) completes end-to-end in staging.
- Zero critical or high-severity authorization failures in the pre-release security test suite.
- All major application routes remain usable at 360 px viewport width and on keyboard alone.
- WCAG 2.2 AA is the accessibility target for interactive core screens.
- Lighthouse performance score ≥90 on representative public/static pages under defined conditions; measure authenticated routes separately and avoid treating a single synthetic score as a guarantee.
- Crash-free navigation during defined pilot test sessions; document and resolve blockers before release.

### 2.3 Non-goals for the first release
- Paid subscriptions, purchases and financial transactions.
- Real-time live classes or conferencing.
- Open social networking or public messaging.
- High-stakes, tamper-proof remote examinations.
- Automatic cloud storage/sync of arbitrary uploaded PDF binaries on Firebase Spark.
- Native Android/iOS apps.
- Fully autonomous publication of AI-generated academic content.
- Bulk migration of unverified data from the old website.

## 3. Audience and user types

| Persona | Primary need | Access model |
|---|---|---|
| Visitor | Understand the service; sign in | Public pages only |
| Registered, pending user | Know whether access is approved | Own limited account data and pending page |
| Student | Study, practise and track progress | Published content and their own data |
| Content editor | Prepare and revise lessons/quizzes | Drafts and editor tools; no unrestricted role management |
| Administrator | Review content, approve accounts, manage catalog | Explicit administrative powers |
| Owner | Govern roles, deployment and policies | Highest trust level; manually bootstrapped |

**Recommended default:** Registration is allowed, but new users remain `pending` until approved. Treat this as a product decision to confirm before production. Login and account creation alone must never grant access to private or administrative data.

## 4. Content and academic structure

### 4.1 Initial examination tracks (established from previous discussions)

| Track | Initial areas |
|---|---|
| BSF RO/RM | Physics, Chemistry, Mathematics, English |
| AHC RO/ARO | General Studies, Current Affairs; additional sections when confirmed |
| O Level | IT Tools & Network Basics; Web Designing & Publishing; Python; IoT; Practical & Project |
| CSIR NET Mathematics | Mathematics; General Aptitude |

The spelling and syllabus taxonomy must be confirmed against the intended examinations before public launch. The product should not encode examination-specific syllabus headings deep in React components.

### 4.2 Canonical hierarchy
`Exam Track → Subject → Unit/Chapter → Topic → Lesson → Learning Resource`

A lesson can contain structured content blocks: explanatory text, headings, tables, mathematical expressions, linked resources, PDF references, callouts, embedded practice and revision pointers.

All academic content carries: a stable ID, title, summary, ownership, ordering, status (`draft`, `in_review`, `published`, `archived`), timestamps, version number and optional source/review metadata.

## 5. Core information architecture

**Public:** Landing/overview (may be minimal in MVP), Login, Register, Reset password, Terms/Privacy (before public launch).

**Student navigation:** Dashboard, My Exams, Learning Library, PDF Studio, Notebook, Quiz Studio, My Progress, Bookmarks, Profile/Settings.

**Administrative navigation:** Overview, Users & Approvals, Exam Catalog, Lessons & Resources, Quiz Review & Publishing, System Status/Audit (capability-dependent).

**Recommended route map** (final route names to be agreed during frontend architecture):

```text
/
/login
/register
/reset-password
/pending
/app
/app/exams
/app/exams/:examId
/app/subjects/:subjectId
/app/topics/:topicId
/app/lessons/:lessonId
/app/library
/app/pdf
/app/pdf/:documentId
/app/notebook
/app/quizzes
/app/quizzes/:quizId
/app/quiz-studio
/app/progress
/app/bookmarks
/app/settings
/admin
/admin/users
/admin/catalog
/admin/content
/admin/quizzes
```

Navigation behaviour:
- Desktop: persistent or collapsible sidebar with readable section labels.
- Mobile: accessible compact navigation with clear current-location indicator.
- Breadcrumbs for deeply nested study routes.
- Deep links and browser back/forward must work.
- Global search starts with accessible *published catalog metadata*; full-text indexing is a later decision.

## 6. Detailed functional requirements

Priority definitions: **P0** = first working release; **P1** = next release; **P2** = future enhancement. P0 scope must remain achievable before expanding.

### 6.1 Identity and onboarding

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| AUTH-01 | Email/password authentication with sign out | P0 | Registered student can log in and sign out; protected pages deny access after logout |
| AUTH-02 | Google sign-in | P0 | User identity links to an account/profile; duplicate account path is handled |
| AUTH-03 | Password reset | P0 | Reset workflow reachable from login; handles errors without disclosing user details unnecessarily |
| AUTH-04 | Account status gate: pending, approved, suspended | P0 | Non-approved members cannot query protected catalog or private workflows |
| AUTH-05 | Basic profile and preferences | P0 | Own display name/theme/preferred track persist within permitted fields |
| AUTH-06 | Account deletion/export workflow | P1, before broad public release | Clear request procedure and verified handling of associated records |
| AUTH-07 | Phone authentication | P2 | Included only after support, cost, abuse prevention and need are reviewed |

### 6.2 Dashboard and examinations

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| DASH-01 | Personal dashboard with continue-learning card | P0 | Most recent available lesson opens correctly |
| DASH-02 | Exam-track selector and subject catalog | P0 | Catalog is ordered, filterable and permission-safe |
| DASH-03 | Learning hierarchy and breadcrumbs | P0 | Exam → subject → topic → lesson navigation works by direct URL |
| DASH-04 | Bookmarks and recently visited items | P0 | Bookmarked published lesson visible across authenticated sessions |
| DASH-05 | Personalized recommendations | P2 | Explainable and opt-in; not needed to study |

### 6.3 Lesson and material library

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| LEARN-01 | Render text, lists, math, tables, references and images safely | P0 | Representative academic content is readable on desktop/mobile |
| LEARN-02 | Track completed/in-progress lessons | P0 | A learner can set/clear status and see it on dashboard |
| LEARN-03 | Published resource directory | P0 | Accessible only where permitted; broken links handled |
| LEARN-04 | Content versioning and revision history | P1 | Updates can be identified and reviewed without silently overwriting source |
| LEARN-05 | Advanced full-text search | P1/P2 | Search feasibility and cost approved first |

### 6.4 PDF Studio

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| PDF-01 | Open a user-selected PDF locally | P0 | File stays on the user's device unless they explicitly authorize a supported upload |
| PDF-02 | Page navigation, zoom, document search | P0 | Works on representative PDF documents and long files |
| PDF-03 | Highlight text, add annotations, bookmarks | P0 | Annotation can be revisited on the same local document |
| PDF-04 | Remember local document state | P0 | Reopening a retained local file restores its saved viewer state where technically possible |
| PDF-05 | Link document notes to notebook | P1 | User can navigate between note and source page |
| PDF-06 | Cross-device sync of private PDF binaries | Deferred | Requires separately approved private storage, billing and security design |
| PDF-07 | OCR for scanned PDFs | P2 | Separate capability and cost assessment |

**Important limitation:** P0 PDF binaries are stored in the browser's permitted local storage, or reopened from the user's chosen file. Local files are **not automatically available across devices**; local storage may be cleared by the browser. Store a content hash and use an explicit reattach flow. Cloud notes/metadata sync must never be described as cloud PDF sync.

### 6.5 Notebook Studio

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| NOTE-01 | Create, edit, rename and delete private study notes | P0 | Own note is accessible after re-login; other students cannot query it |
| NOTE-02 | Organize notes by exam/subject/topic | P0 | Filter and links work; deleted topics do not crash note view |
| NOTE-03 | Basic rich text and math-friendly formatting | P1 | Content is safely rendered and editor output validated |
| NOTE-04 | Autosave with visible status | P0 | User sees saved/error state and cannot silently lose uncommitted edits |
| NOTE-05 | Note templates and export | P1 | Export produces a usable local file |
| NOTE-06 | AI-powered note summaries | P1 | Requires explicit request, privacy notices and safe backend gateway |

### 6.6 Quiz Studio and practice

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| QUIZ-01 | Manually authored multiple-choice quizzes | P0 | Published quiz can be opened, answered and submitted |
| QUIZ-02 | Question-by-question review and explanations | P0 | Explanations appear after submission, never before if configured hidden |
| QUIZ-03 | Practice score and attempt history | P0 | Label scores as **practice/self-reported** if checked entirely in the browser |
| QUIZ-04 | Editor draft → review → publish workflow | P0 | Editors cannot unilaterally grant themselves owner/admin rights |
| QUIZ-05 | AI-generated question drafts from selected text or an approved PDF excerpt | P1 | Generated items start as drafts and require review before public publishing |
| QUIZ-06 | Secure server-verified scoring and protected answer keys | P1 | Correct answers and grading are never trusted to the learner's browser |
| QUIZ-07 | Quiz difficulty, topic filters and timed sessions | P1 | Quiz settings remain deterministic during an attempt |
| QUIZ-08 | Analytics and adaptive quizzes | P2 | Depends on reliable, privacy-conscious event and scoring system |

**Trust distinction:** A browser can inspect any answer key it downloads and can forge a browser-calculated score. P0 practice outcomes are useful for study but **not** authoritative assessment results. Production-grade verified results require a trusted backend.

### 6.7 Progress, revision and profile

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| PROG-01 | Per-lesson status, completion count and revision flags | P0 | Dashboard and topic list show consistent status |
| PROG-02 | Quiz practice history | P0 | User sees their own attempts, date and explained score type |
| PROG-03 | Revision queue | P1 | User can mark a lesson for review and finish that review |
| PROG-04 | Weekly and subject-level summaries | P1 | Totals use documented definitions, not inflated activity counts |
| PROG-05 | Portable data export | P1 | Student can obtain a usable copy of supported records |

### 6.8 Administration and publication

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| ADMIN-01 | Pending-user review and approval/suspension | P0 | Authorization is enforced by Firestore rules/trusted operations |
| ADMIN-02 | Manage exam/subject/topic catalog | P0 | Only authorized roles modify catalog |
| ADMIN-03 | Create and edit draft lessons/resources | P0 | Drafts invisible to ordinary students |
| ADMIN-04 | Publish/archive content and quizzes | P0 | Student access changes correctly after publication |
| ADMIN-05 | Auditable admin changes | P1 | Trusted audit trail only once server-supported operations exist; P0 client logs are not authoritative |
| ADMIN-06 | Import/bulk management | P2 | Supports preview, validation and rollback before mass writes |

### 6.9 AI study assistant

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| AI-01 | AI feature placeholder/provider-independent interface | P0 | App works fully when AI is disabled |
| AI-02 | Generate quiz drafts from an explicit selection | P1 | Requests pass through a controlled server endpoint, never a browser-exposed model key |
| AI-03 | Ask questions about explicitly selected lesson content | P1 | User sees uncertainty indicators and can check the original source |
| AI-04 | Summarize notes or PDF excerpts with consent | P1 | User chooses what text is sent; private PDFs not sent silently |
| AI-05 | Quotas and abuse prevention | P1 | Per-user quotas and request size are enforced by trusted infrastructure |
| AI-06 | Automated study planning and adaptive generation | P2 | Requires evaluation for academic reliability, privacy and ongoing cost |

No AI output is automatically academic fact or automatically publishable. Label generated drafts and require editorial validation.

### 6.10 PWA, theme and device support

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| UI-01 | Professional light and dark modes | P0 | No unreadable contrast and preference persists |
| UI-02 | Responsive layouts | P0 | Dashboard and study flow usable on mobile/tablet/desktop |
| UI-03 | PWA manifest and installable app shell | P1 | Meets installability checks on supported browsers |
| UI-04 | Offline access to approved static resources | P1 | Private/API responses are never opportunistically cached by a general service-worker rule |
| UI-05 | User-specific offline study data | P2 | Requires local privacy, logout and conflict-resolution design |
| UI-06 | Notifications/reminders | P2 | Opt-in and not required for core functionality |

## 7. End-to-end journeys (acceptance scenarios)

### Journey J1: New user
1. Visitor chooses registration or approved Google/email login.
2. Identity account is created or linked without duplicate private profiles.
3. A membership record begins in the `pending` state (recommended default).
4. Pending screen explains status; user cannot open learning or admin data.
5. Authorized admin approves the account.
6. Upon a fresh permissions check, the student sees the dashboard.

**Pass:** A manually modified URL or browser state cannot circumvent approval.

### Journey J2: Study a lesson
1. Student opens Dashboard → Exam → Subject → Topic.
2. Student selects a published lesson.
3. Student reads structured content and math; can bookmark.
4. Student marks lesson complete and may create a linked note.
5. Dashboard progress updates consistently.

**Pass:** Direct URLs work, including on browser refresh; private/draft content remains unavailable.

### Journey J3: Read and annotate a PDF
1. Student explicitly picks a PDF from their device.
2. Viewer opens with search, zoom and page controls.
3. Student adds a highlight and bookmark.
4. Viewer saves local document state and annotation data.
5. On reopen, reattaches matching file if browser data is no longer present.

**Pass:** App clearly explains local-only file limits; file is not sent to a remote AI/storage service without user action.

### Journey J4: Practice quiz
1. Student picks a published, valid quiz.
2. Student answers questions and submits once.
3. Interface calculates and labels practice results (P0) and displays explanations.
4. Attempt is saved to the student's private history.
5. Later P1 verified scoring separates trusted scores from P0 practice results.

**Pass:** Correct answers are not represented as secure in the P0 browser-only mode.

### Journey J5: Publish content
1. Editor creates lesson/quiz draft in authorized draft area.
2. Editor marks draft as ready for review.
3. Admin reviews wording, syllabus fit, sources and answer quality.
4. Admin publishes and links item to correct exam hierarchy.
5. Student sees the newly published content after refresh/query update.

**Pass:** Drafts never leak into student catalog queries or direct URLs.

## 8. UI/UX and design system requirements

**Visual direction:** Modern, restrained educational design. Light theme built on white/neutral surfaces, dark-charcoal typography and a small set of accent colors. Dark theme with equivalent contrast. Avoid heavy gradients, tiny typography and decorative complexity.

**Foundational tokens:** Color roles (not raw hardcoded colors), typography scale, spacing (4/8 px rhythm), radius scale, elevation, focus indicators, motion, breakpoints and z-index convention.

**Component inventory:** Button, link, input, select, dialog, drawer, toast, tab, breadcrumb, sidebar, card, exam tile, subject tile, table, skeleton, empty/error/permission states, math block, lesson renderer, quiz answer control, PDF toolbar, note editor, admin approval row and status indicator.

**System states:** Every substantial screen needs loading, empty, error, offline/unsupported and success states; not just the polished 'happy path'.

**Responsive validation:** 360 px and 390 px mobile, ~768 px tablet, 1280+ px desktop. These are test targets, not exclusive breakpoints.

**Language:** UI copy and study content style should be kept configurable. Draft English-first UI; support Hinglish study explanations where appropriate. Existing study-note preference for Roman-script Hinglish should not be silently imposed as the only language for all users.

## 9. Data, privacy and content integrity

- Collect the minimum student profile information necessary for login and learning functionality.
- Keep personal notes, quiz history, annotations and progress under strong owner-based access rules.
- Never rely on a hidden React button to protect sensitive operations.
- Do not place PDF binaries, private study text or secrets into public Hosting assets.
- Do not publish materials without permission or appropriate content rights.
- Clearly distinguish authored/verified academic content from AI-generated drafts.
- Define account deletion, retention, content reporting, privacy disclosure and terms before broad public onboarding.
- Avoid unnecessary contact details, messaging systems or public profiles, especially for younger learners.
- AI requests should disclose which selected data is transmitted and to which provider; review the provider's data-use terms before sending private study content.
- Error logs and analytics must omit credentials, auth tokens and unneeded personal document text.

## 10. Technical and non-functional product requirements

| Area | Requirement |
|---|---|
| Authentication | Protected routes verify auth AND membership status; handle session expiry |
| Data security | Firestore rules enforce ownership, roles, published-state and immutable fields |
| Maintainability | TypeScript, module boundaries, documented decisions, tests and CI |
| Reliability | Explicit loading/error states, autosave feedback, recoverable retry paths |
| Performance | Lazy-load PDF.js and high-cost modules; track route-size budgets |
| Accessibility | WCAG 2.2 AA target, keyboard navigation, labels, focus order, contrast |
| Compatibility | Modern supported Chrome, Edge, Firefox and Safari; responsive tests |
| Offline | Static app shell only initially; document-specific cache policy |
| Observability | Privacy-respecting error capture and performance measurement; no leaked secrets |
| Content QA | Fact checking for academic material, source attribution, approved publishing |
| Platform cost | No billable feature activated without explicitly approved billing decision |
| Deployment | Local → isolated staging → production with rollback plan |

## 11. Release scope and priorities

### P0 — Useful first release (MVP)
- Authentication, pending/approved gating, basic profiles.
- Professional responsive design shell, theme, nav and error states.
- Exam catalog; subject/chapter/topic/lesson navigation.
- Safe published content renderer; basic content/admin workflow.
- Private notes, bookmarks and lesson progress.
- Local PDF open/search/zoom/highlight/bookmark with an honest local persistence model.
- Manually authored published quizzes, self-check practice scoring and private attempt history.
- Tests for role gating, privacy and the main student journey.

### P1 — Advanced learning
- AI quiz generation **as reviewable drafts**, safe provider gateway and quotas.
- Verified grading/answer-key protections through a trusted backend.
- Richer notebook, content revision history, more detailed analytics.
- PWA installability, controlled offline assets and PDF-note links.
- User data export/deletion and trusted audit trail before broad rollout.

### P2 — Expansion
- OCR, advanced search, adaptive study, recommendations, optional notifications.
- Cloud PDF synchronization after private storage, budget, privacy and billing decisions.
- Bulk content imports and potential native apps only if justified.

## 12. Success metrics (privacy-aware)

| Metric | Definition | Interpretation |
|---|---|---|
| Onboarding completion | Approved accounts reaching dashboard / approved accounts logging in | Measures access-path usability |
| Lesson engagement | Distinct published lessons viewed per active learner over a defined period | Avoid equating page loads with learning |
| Lesson completion | Lessons deliberately marked complete / assigned or visited lessons | User-controlled and reversible |
| Practice completion | Submitted practice attempts / started practice attempts | Separate browser-only and verified score types |
| Returning learner | Active learner in two consecutive defined 7-day windows | Retention; not a target for manipulative engagement |
| Content reliability | Published pages passing link/source QA / pages reviewed | Helps editors maintain quality |
| Support burden | Number of blocking bugs per pilot test round | Quality gate for release |

**Recommendation:** Start with coarse aggregate metrics and avoid third-party user tracking by default.

## 13. Dependencies, risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Free-tier limit or billing requirement | Feature unavailable/charges | Gate vendor choices, budget register and daily usage reviews |
| Accidental public data access | Severe privacy issue | Emulator rules tests and deny-by-default design |
| Browser-stored PDFs disappear | Data loss/confusion | Export/reopen path, clear UX and no cloud-sync promise |
| AI false answers | Academic misinformation | Source references, human review, draft-only publishing |
| Unreliable quiz scoring | Misleading rankings | Explicit P0 practice label, trusted scoring in P1 |
| Scope creep | Never-ending build | P0 boundaries, backlog and acceptance gates |
| Copying old architecture problems | Fragility | Fresh modular codebase, no wholesale port of old JS |
| Service-worker indiscriminate caching | Private data exposure | Explicit public asset allowlist and user-owned storage isolation |
| Content rights | Copyright complaints | Verify publishing rights and keep sourcing metadata |
| Production cutover too early | Live outage | Staging, test sign-off and rollback plan |

## 14. Product decision register

These are **recommended defaults**, not silently finalized user choices.

| ID | Decision | Recommended default | State |
|---|---|---|---|
| D-01 | Who may register? | Open registration; content access only after admin approval | Proposed |
| D-02 | Is the learning catalog public? | Private to approved accounts in P0 | Proposed |
| D-03 | Is uploaded PDF synced between devices? | No; local-only binary in P0 | Proposed due to Spark limits |
| D-04 | Is AI mandatory? | No; core learning works without it | Proposed |
| D-05 | Can editors publish? | No; admin/owner approval required | Proposed |
| D-06 | Can P0 scores be used for selection/ranking? | No; practice only | Proposed |
| D-07 | Source of migrated content? | Curated new content, not blind code/data migration | Proposed |
| D-08 | Default UI language? | English-first, optional Hinglish learning materials | Proposed |
| D-09 | Notifications? | Disabled until opt-in feature scoped | Deferred |
| D-10 | Public launch? | After privacy, security, QA and policy sign-off | Pending |

## 15. Milestones and definition of done

| Milestone | Deliverable | Exit criteria |
|---|---|---|
| M0 — Requirements | Approved PRD and prioritised backlog | Product scope is explicit; open decisions recorded |
| M1 — Architecture | Data model, access matrix, routing, API boundaries, cost register | Threats and Spark limitations addressed |
| M2 — Design | Figma design tokens, wireframes and validated main flows | Desktop/mobile states reviewed; prototype usable |
| M3 — Foundation | Git workflow, React shell, Auth, Firestore emulator and CI | Clean build/test; no production changes |
| M4 — Vertical slice | One exam → subject → lesson → note → quiz → progress | Full scenario works in staging with tests |
| M5 — MVP completion | Remaining P0 modules and admin | Functional + security + accessibility tests pass |
| M6 — Staging pilot | Pilot feedback, fixes and release notes | No critical blockers; rollback rehearsed |
| M7 — Production | Approved release of V2 | Explicit deployment decision and verified checks |

**A module is done only when** the design is coherent, functionality works, permissions are tested, empty/error states exist, mobile is usable, acceptance tests pass, and developer notes are updated. A polished screen alone is **not** complete.

## 16. Immediate next product-design deliverables

1. Confirm P0 feature list and the proposed decision register.
2. Create `docs/02-feature-catalogue.md` with one issue per user-visible capability.
3. Create `docs/03-user-roles-and-permissions.md` and executable denial/approval test matrix.
4. Create `docs/04-sitemap-and-navigation.md` and `docs/05-user-journeys.md`.
5. Set up Figma pages, starting with the navigation shell and a **single** fully designed study journey.
6. Do not start broad code generation until the design and architecture exit criteria are met.

---

## References for external constraints (checked 2026-11-12)
- Firebase pricing: https://firebase.google.com/pricing/
- Cloud Storage billing requirements: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Cloud Firestore security rules: https://firebase.google.com/docs/firestore/security/get-started
- Cloud Firestore quotas: https://docs.cloud.google.com/firestore/quotas
- Cloudflare Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- Gemini API pricing and data-use distinctions: https://ai.google.dev/gemini-api/docs/pricing

**Document control:** Changes to scope, release priority or access requirements must update this PRD and the architecture document in the same pull request when relevant.
