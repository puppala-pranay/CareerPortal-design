# CareerPortal Mobile UX Specification

**Version:** 1.0  
**Date:** 2026-12-15  
**Status:** Design proposal for review  
**Target:** Responsive mobile web MVP; native iOS/Android implementation is deferred.

## Product decision

Design mobile as a first-class responsive experience within the existing Next.js web application. Do not introduce a separate native application or React Native codebase for the eight-week MVP. Preserve one information architecture, shared design tokens, shared domain/API contracts, and mobile-specific interaction patterns.

## Mobile navigation

Use a fixed five-item bottom navigation:
- Home → Dashboard
- Jobs → Find jobs
- Saved → Saved jobs
- Applied → Applications
- Profile → My profile

Resume library and Settings remain reachable from the Profile area. Desktop keeps the left sidebar. On narrow screens the sidebar is a temporary drawer, not the primary navigation.

## Mobile screen specifications

### Dashboard
- Single-column content with two-column compact summary metrics.
- Recommended jobs as vertically stacked cards.
- Pending review and next-action cards near the top.
- Primary actions use full-width/touch-friendly controls.
- Bottom navigation remains visible.

### Find jobs
- Search occupies the full row.
- Location and sort controls share the next row.
- Additional filters become horizontally scrollable chips or a bottom sheet in a later interaction refinement.
- Job cards stack company mark, role, location, match evidence and actions.
- Save and view controls have touch-sized targets.
- Preserve match score caveat and job freshness.

### Saved jobs
- Compact vertical cards with saved date, match, freshness and open/remove actions.
- Empty state explains how to save an opportunity.
- Closed or stale jobs remain visibly labelled rather than silently disappearing.

### Job details
- Single-column role description followed by match evidence.
- Match breakdown and missing requirements are readable without side-by-side panels.
- Prepare Application action stays accessible near the bottom of the viewport.
- Match score is a prioritisation aid, never a hiring guarantee.

### Application preparation
- Step indicator scrolls horizontally when necessary.
- Resume selection and generated content use stacked cards.
- Long resume content is split into readable sections.
- Save draft and continue actions remain clear.
- Processing, partial, failed and missing-evidence states are explicit.

### Review and approval
- Never force two full documents into a side-by-side comparison.
- Provide a section-by-section change review: original → tailored, with added/removed/rewritten indicators.
- Answers are editable in individual cards.
- Missing facts, sensitive declarations and uncertain fields are called out.
- Approval is bound to the exact artifact and answer version; material edits invalidate approval.
- Keep final consent language explicit.

### Applications tracker
- Use compact application cards on mobile rather than a wide desktop table.
- Show role, company, status, updated date and next action.
- Search and status filters collapse into a compact filter row or sheet.
- Preserve all statuses including Needs reconciliation.

### Application details
- Vertical timeline.
- Submission receipt and document/version metadata in separate cards.
- Unknown submission outcome is prominent and blocks blind resubmission.

### Profile
- Single-column form fields and grouped sections.
- Clearly distinguish candidate-confirmed facts from extracted/unverified facts.
- Save feedback and validation errors appear near the relevant fields.

### Resume library
- Resume documents as stacked cards with source/generated labels, parse status and version date.
- Upload control is full-width and clearly states supported file types/limits once defined.
- Generated versions link to the relevant job/application.

### Settings
- Group notification, integration, privacy and account controls into readable sections.
- Permission and data-deletion actions require clear confirmation.
- Never request employer portal passwords.

## Shared responsive behaviour

- Breakpoint at 620px for bottom navigation and mobile layout; tablet layout begins above it.
- Touch targets should aim for at least 44px height.
- No hover-only functionality.
- Use safe-area insets for bottom navigation.
- Keep page content clear of fixed bottom navigation.
- Tables must either become cards or remain intentionally horizontally scrollable.
- Avoid horizontal page overflow.
- Respect system text scaling and keyboard focus.
- Provide visible focus, disabled, loading, empty, error, partial and success states.

## Mobile-specific acceptance checks

1. All 11 current prototype views remain reachable on a 375px-wide viewport.
2. Primary actions are reachable without horizontal scrolling.
3. Bottom navigation does not cover the last content/action.
4. Job cards and form controls fit narrow screens.
5. Long application tables are intentionally scrollable or converted to cards.
6. Application review is a stacked, section-by-section experience.
7. Desktop navigation is replaced by mobile navigation below the breakpoint.
8. No real candidate data or external application submission is used in the prototype.

## Scope boundary

This is a responsive mobile web design specification. Native app packaging, push notifications, offline sync, biometric authentication, app-store release and native device integrations are not part of the MVP design commitment. Revisit after usage evidence.
