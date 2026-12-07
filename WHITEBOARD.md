# FSVC — What's Next
**Updated: March 14, 2026**

---

## CRITICAL PATH (blocks revenue)

### 1. End-to-End Build Test
The preview→checkout→build→deploy pipeline has never been tested end-to-end with real money. The codegen rewrite (3-call Claude pipeline) needs a live run to verify it produces a deployable app. Run a $497 test purchase through Stripe test mode and watch the full chain fire.

### 2. Landing Page Hero
The current landing page uses legacy CSS classes from the old design (globals.css has ~3,700 lines of dead CSS from prior iterations). The hero works but doesn't match the brand spec. Needs a clean rebuild with the FSVC brand system (accent #FF5C35, not #ff0080 neon).

### 3. Brand Color Mismatch
Tailwind config still has neon colors (`accent: #ff0080`, `accent-mid: #00ff88`, `accent-2: #00aaff`). Brand spec says `accent: #FF5C35`, `accent-2: #00C4A0`. The gradients in globals.css are also neon. This is a find-and-replace job but needs to be done carefully — every gradient, glow, and shadow reference.

---

## HIGH PRIORITY (user-facing gaps)

### 4. Missing Dashboard Routes
- `/api/context/*` — Dashboard context page is broken (no API)
- `/api/project/[id]/retry` — RetryButton calls this but it doesn't exist
- Change request UI in dashboard — model exists, API exists, but no dashboard UI for submitting change requests post-build

### 5. OpenClaw Post-Build Refinement
The `/api/projects/[id]/refine` endpoint exists but has incomplete GitHub file fetching. It's supposed to run 4 agents × 3 cycles on the deployed codebase to improve quality. Currently not wired into the build flow — could be automatic or manual from dashboard.

### 6. Second Template
Coaching is template #1 (lives in `/Volumes/Side Quests/coaching-app/`). Home services and fitness are next candidates. The template system was deleted in favor of prompt-stack architecture, but industry context files drive this now. Need to validate the codegen output quality for non-coaching industries.

---

## CLEANUP (tech debt)

### 7. globals.css Bloat
~3,700 lines. Most of it is dead CSS from old iterations (`.main-content`, `.value-prop-container`, `.feature-card`, etc.). The live site uses Tailwind classes. Audit and strip down to just the utilities layer, fluid typography vars, and brand gradients.

### 8. Webhook Drizzle Legacy
`app/api/webhooks/stripe/route.ts` still uses Drizzle for `toolPurchases` table (Bottleneck Labs tools). No Prisma model exists for it. Either migrate or remove if BL tools are handled separately.

### 9. Preview Data Persistence
Analysis data lives in browser sessionStorage until checkout. If user refreshes before paying, they lose their preview. Consider saving to DB on analysis (tied to conversation) so it survives page reloads.

---

## NICE TO HAVE

- **Custom domain flow** — UI exists, Vercel API wired, but needs testing
- **Eject service** — Code exists, generates self-hosting guide, needs dashboard button testing
- **OpenClaw Telegram intake** — Phase 4 on roadmap, not started
- **Responsive images** — No srcset/picture elements yet (scored 5/10 in audit)
- **Loading states** — No spinners during build provisioning on dashboard

---

## SCORES (OpenClaw audit, March 14)

| Area | Score |
|------|-------|
| Responsive Design | 7.2/10 |
| UI/UX Design | 8.1/10 |
| Visual Hierarchy | 9/10 |
| Component Consistency | 9/10 |
| Touch Targets | 9/10 |
| Navigation | 9/10 |
| Accessibility | 6/10 → fixed |
| Contrast | 7/10 → fixed |
| Viewport Units | 4/10 → fixed |
| Fluid Typography | 6/10 → fixed |
