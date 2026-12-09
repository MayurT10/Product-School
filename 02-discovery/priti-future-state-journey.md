# Priti's Future-State Journey

Persona: Priti, the Rural-Route Driver

## Context

**Persona:** Priti, a driver who covers rural routes where half her area has no signal.

**Goal:** Know her stops and complete her deliveries reliably, with or without connectivity.

**Moment of Misery:** With no signal, the stop list won't load and the app is useless, so she screenshots her route every morning as a backup (UXR-06, BUG-2050).

**Strategy:** Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.

**Value Proposition:** A delivery app drivers can rely on from first stop to last. Routes survive crashes and dead zones, photo proofs upload with confirmation, and core actions take one tap. Dispatchers see accurate, real-time status. Drivers drop the paper backups, fleets run on one trusted system, and renewals become easier to win.

## Journey at a Glance

Load once → Deliver → Prove it → Close out

## The Four Stages

### 1. Load once

- **User Action:** Taps Start Route -> full stop list caches before she leaves coverage.
- **Internal State:** Confident -> no morning screenshot ritual needed.
- **Pain Point Addressed:** Offline cache failure and buried Start Route (BUG-2050, BUG-2079).

### 2. Deliver

- **User Action:** Taps Delivered once -> stop saves locally, survives crashes, next stop appears.
- **Internal State:** In flow -> the app is now faster than paper.
- **Pain Point Addressed:** Blank offline route, three-tap completion, crash-lost stops (BUG-2050, BUG-2055, BUG-2031).

### 3. Prove it

- **User Action:** Snaps the proof photo -> upload queues and retries without her attention.
- **Internal State:** Assured -> a clear "saved" confirmation means no retakes.
- **Pain Point Addressed:** Silent upload failures and repeated retakes (BUG-2061).

### 4. Close out

- **User Action:** Regains signal -> progress and proofs sync; dispatch sees completed stops.
- **Internal State:** Trusted -> nothing to re-report, call in, or double-check.
- **Pain Point Addressed:** Dashboard status lag and paper backups (BUG-2072, UXR-12).

## Competitive Advantages Over the Manual Workaround

1. **Live, not frozen:** Reassignments arrive on reconnect -> she never drives from an outdated screenshot.
2. **Visible progress:** Every stop syncs to dispatch -> offline work no longer disappears into a blind spot.
3. **Verified proof:** Confirmed photo uploads -> delivery evidence is trustworthy, with no repeat retakes.

## Notes and Assumptions

- Stages 2-4 are inferred from the value proposition. The research only documents Priti's screenshot habit and the offline failure. Validate the stage 3 and 4 behaviors with her in a follow-up interview.
- The strategy of stripping legacy noise shows up mainly in stages 1 and 2, where Start Route and Delivered need to be the most prominent actions. This depends on addressing BUG-2079, which isn't in the value proposition's wording.
