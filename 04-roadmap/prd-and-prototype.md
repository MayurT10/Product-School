# B6 · Driver Alert Notifications Helps drivers with route changes, but only once there's signal., Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Driver

## 1. The Big Picture
- **Vision:** Every driver knows about every route change as soon as her phone can receive it, without having to call dispatch to check.
- **Press release:** RouteLogic Velocity brings route changes to rural drivers the moment they're back in range

For a driver on rural routes, losing signal can mean losing track of what has changed. A stop gets added or cancelled while she's out of range, and her morning plan is suddenly wrong. With Driver Alert Notifications, RouteLogic holds the changes she couldn't receive and delivers them automatically when her connection returns.

Each alert says which stop changed, how and when. No refreshing, guessing or calling dispatch to find out what she missed: she can see what's different and get on with her route.
- **Success metric:** The share of route-change alerts delivered within 1 minute of the driver reconnecting. Measure a baseline in week 1, then set the target.
- **Guardrail:** Driver CSAT for Core Dispatch stays at or above 4.0 (currently 4.3), and daily use of the Live Dispatch Board doesn't fall below 88%.

## 2. The Details
### User stories
- As a rural-route driver, I want to be alerted when a stop is added, cancelled or reordered, so that I don't drive an outdated route.
- As a rural-route driver, I want changes I missed to arrive when signal returns, so that I don't have to refresh or call dispatch.
- As a rural-route driver, I want to see which stop changed, how and when, so that I can adjust my route quickly.
### Screens to build
- 1. Home: today's stop list, a signal status indicator and a banner showing new route changes.
- 2. Core: route-change alerts showing the stop, type of change and time, with a "Mark as seen" button.
- 3. Confirmation: "You're up to date", with the revised stop list and a "Back to route" button.
### Functional requirements
- The system must create an alert for every stop added, cancelled or reordered on the driver's active route.
- The system must deliver alerts to a connected driver within 1 minute of the change.
- The system must hold every alert that cannot be delivered while she is offline.
- The system must deliver held alerts within 1 minute of reconnection, without any action from her.
- The system must show the stop name, type of change and time of change on every alert.
- The system must deliver each alert only once.
### Smart behaviors (Situation → Outcome)
- If a stop changes while the driver is online → show an alert banner.
- If a stop changes while she is offline → hold the alert for later delivery.
- If signal returns → deliver all held alerts, newest first.
- If a stop is cancelled → label it "Cancelled" instead of silently removing it.
- If she taps "Mark as seen" → clear the banner and show the confirmation screen.
- If there are no new changes → show no banner.
### Technical constraints
- Prototype only: React useState; no external APIs, database or login.
- Use sample stop data and a manual online/offline toggle to simulate signal.
- Simulate notifications as in-app banners; no real push service.
- No SMS, satellite fallback, chat, compliance flags or Coordinator screens.
- No offline stop-list caching or offline stop completion.
- "Mark as seen" stays on the device and is not reported to dispatch.

## 3. The Logistics
### Features out
- No SMS or satellite fallback.
- No offline stop-list caching or offline stop completion.
- No two-way chat with dispatch.
- No custom alert rules or Coordinator configuration screen.
- No compliance flags, muting or alert history in this release.
### Edge cases & safety guard
- No signal → hold alerts and show "Offline: your route may be out of date".
- Several changes to one stop → show only its latest state and time.
- Same alert received twice → display it once.
- Stop cancelled while she is heading to it → show a prominent "Cancelled" alert.
- No new changes → show no alert banner.
- Safety: never invent or guess a route change.
- Safety: never say "You're up to date" while offline or before syncing finishes.
- Safety: never require her to read or tap while driving; alerts must wait until she is stopped.
### Decision log
- Removed SMS and satellite fallback to focus on reliable delivery when signal returns.
- Moved offline caching and stop completion to a separate PRD to keep B6 limited to route-change alerts.
### Evals
- Accuracy: 100% of test alerts show the correct stop, change type and time.
- Time-on-task: at least 90% of test drivers identify what changed within 10 seconds, while parked.
- Safety: zero false "You're up to date" messages across all offline and partial-sync tests.

## MoSCoW scope
- **Must:** Send a push alert when a stop is added, cancelled or reordered on the driver's active route.; Hold alerts she couldn't receive and deliver them automatically when signal returns.; State which stop changed, how, and when, so she can act without calling dispatch.
- **Should:** Open the affected stop in the updated list when she taps the alert.; Merge repeated changes into one summary of the latest state, so reconnecting doesn't flood her.; Let her acknowledge a change, so dispatch can see she has it.
- **Could:** Add compliance flags as a second alert type.; Let her mute non-urgent alerts until the shift ends.; Keep a history of the day's route changes.
- **Won't (now):** SMS or satellite fallback for no-signal areas.; Offline stop-list caching or offline stop completion, which need their own PRD.; Two-way chat with dispatch.; Custom alert rules or a Coordinator configuration screen.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
