# CareerPortal UX Blueprint v1

**Status:** Interactive concept / proposal — not approved final UI. **Date:** 2026-12-15. **Target:** Web MVP, desktop and mobile-responsive layouts. Mobile is a first-class responsive design target; native iOS/Android is deferred.

## Experience objective
Optimise for qualified interview opportunities per candidate. The experience should make job discovery, match reasoning, application preparation, review and tracking understandable and trustworthy.

## Product principles
1. Clarity over AI theatre: show evidence behind match scores and generated content.
2. Trust before automation: show source, freshness, confidence, review requirements and outcomes.
3. Candidate control: AI can propose, extract, rank and draft; deterministic policy and explicit approval control external actions.
4. One clear primary action per page; progressively disclose detail.
5. Every data-heavy experience defines loading, empty, partial, error, retry and success states.
6. Desktop-first, responsive, accessible and keyboard navigable.

## MVP navigation
Dashboard · Find jobs · Saved jobs · Applications · My profile · Resume library · Settings.
Detail/workspace views: Job details · Application preparation · Review and approval · Application details.
Authentication and full onboarding remain a follow-up design pass; OIDC/account decisions are not final.

## Screen responsibilities
### Dashboard
Recommended jobs, application summary, pending reviews, profile completeness and recent activity. Primary actions: explore jobs, continue review, open tracker and complete profile.

### Find jobs
Search, location/sort controls, result count, role/company/location/type, sourced compensation only, posted/freshness information, match score and save action. Empty/filter states and source-unavailable state required.

### Saved jobs
Shortlist, saved date, match and freshness, open details, remove and prepare. Include empty and expired/closed states.

### Job details and match explanation
Role/company, location/seniority, sourced compensation and posted/verified date. Show matched requirements, missing requirements and evidence from candidate profile. Score is a prioritisation aid, not a guarantee.

### Application preparation
Select source resume; show tailored draft, change summary, grounded answers and readiness checklist. Support edit/regenerate. Label queued, processing, ready, partial, failed and missing-evidence states.

### Review and approval
Show resume diff, editable answers, missing fields, sensitive/unknown field warnings and consent summary. Candidate approves the exact artifact and answer version. Material changes invalidate previous approval.

### Applications tracker
Filter/search and status list. Proposed states: Draft, Preparing, Needs review, Approved, Submitting, Submitted, Failed, Needs reconciliation, Interview, Rejected, Withdrawn. Show next action and updated timestamp.

### Application details
Timeline, exact artifact/answer version, approvals, submission attempts, external receipt/reference and reconciliation state. Unknown outcome must block blind resubmission.

### Profile
Personal details, experience, education, skills/evidence, career goals and preferences. Distinguish user-confirmed from extracted/unverified facts.

### Resume library
Source documents, versions, upload status, parse state, generated role-specific versions and linked applications.

### Settings
Account, notifications, secure integrations, permissions, privacy, export and deletion controls. Never ask for employer portal passwords.

## Core journeys
1. Candidate setup → resume upload → extracted facts review → role/location preferences → recommendations.
2. Find jobs → inspect match evidence → save or prepare → choose source resume → draft materials → review → approve exact version → supported submission.
3. Track status → show receipt → reconcile unknown outcome before any retry.

## Visual design direction
Calm, clean and professional. Light neutral canvas, white surfaces, dark navy text, restrained blue primary actions and teal trust/success accents. Avoid visual noise, excessive gradients and decorative AI motifs.

## Prototype notes
The clickable concept is a self-contained HTML page. It includes dashboard, job search, saved jobs, job detail, preparation, approval review, applications tracker, application detail, profile, resume library and settings. All sample data is fictional. Actions are local demonstrations; there is no backend, authentication, real upload, AI inference or actual application submission.

## UX-to-API alignment

| Experience | Expected backend dependency |
|---|---|
| Dashboard | Profile completeness, recommendations, application summary, activity |
| Jobs/search | GET /jobs, filters, cursor and match evidence |
| Job detail | GET /jobs/{jobId}, candidate match evidence |
| Saved jobs | Bookmark create/list/remove endpoints (not yet in initial OpenAPI) |
| Profile | GET/PUT /me/profile and facts/experience/education endpoints |
| Resume library | Upload intent, completion, document metadata and parse status |
| Preparation | Application draft, prepare command, generated artifacts and answers |
| Review | Answer updates, validation and version-bound approval |
| Submission | Supported submission request, domain status and receipt |
| Tracker/detail | Application list/detail, timeline, attempts and reconciliation |
| Settings | Notifications, integration state, consent and privacy APIs |

The existing OpenAPI file covers only initial Phase 1 endpoints. This mapping is a design dependency list, not a claim all routes exist.

## Mobile responsive design

See [MOBILE-UX-SPEC.md](MOBILE-UX-SPEC.md) for mobile navigation, screen-by-screen layouts, touch interactions, responsive behaviour and acceptance checks. The shared prototype uses a five-item mobile bottom navigation (Home, Jobs, Saved, Applied, Profile), stacked content, touch-sized controls, and a temporary drawer for secondary navigation. Application review is section-by-section rather than a side-by-side document comparison.

## Open design decisions
- Product brand/logo and exact visual tokens.
- Authentication/onboarding and account provider.
- Dashboard hierarchy after candidate walkthroughs.
- Match-score explanation, freshness wording and missing-salary presentation.
- Resume diff interaction pattern and mobile detail.
- First permitted job sources and supported ATS connectors.
- Mobile-specific layouts and action patterns.

## Acceptance criteria before visual freeze
- Every MVP page has defined content, actions and states.
- Core journeys work without dead ends.
- Loading, empty, error, partial and success states exist.
- Approval is tied to exact artifact/answer version.
- UI statuses map to backend domain states.
- Desktop and mobile layouts have been reviewed.
- Conduct a candidate walkthrough before implementation freeze.

## Source context
Derived from CareerPortal Main Architecture, Domain & Data Architecture, Engineering Implementation Specification and HLD reviewed 2026-12-15. Temporal PoC gate, staged cloud-cost plan and private-data controls remain unchanged.
