# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Rural-Route Driver Role: A driver who covers rural routes where half her area has no signal.
- **Primary metric:** Offline stop-list load success on no-signal routes, plus the share of rural stops completed in-app. Target (my proposal): above 95% load success, with a baseline measured first.
- **Moment of misery:** With no signal, the stop list won't load and the app is useless, so she screenshots her route every morning as a backup.
- **Guardrail:** Driver CSAT for Core Dispatch must stay at or above 4.0 (currently 4.3, "Strong"). Daily use of the Live Dispatch Board (currently 88% of drivers) must not fall.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 1 | 3 | Time Sinker | Now | Saves compliance time but doesn't load a stop list offline. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Next | Costly AI work with no effect on offline load or rural stops. |
| B3 Shift Handoff Wizard | 1 | 3 | Time Sinker | Cut | Handoff savings don't touch the no-signal problem |
| B4 Mobile-First Coordinator Dashboard | 3 | 2 | Fill-In | Cut | Wrong persona, and reworking dispatch risks both guardrails. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | A progress bar is no use if the stop list won't load. |
| B6 Driver Alert Notifications | 5 | 4 | Major Project | Now | Helps drivers with route changes, but only once there's signal. |
| B7 Contextual AI ETA Display | 1 | 2 | Fill-In | Later | ETA adoption isn't our metric and adds clutter for drivers. |
| B8 Fleet Analytics Manager View | 4 | 5 | Major Project | Now | Sales and manager request with no driver benefit. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Possible audit need, but no impact on rural drivers. |
| B10 In-App Coordinator Training | 1 | 3 | Time Sinker | Cut | Trains Coordinators and leaves the driver's problem unsolved. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, Saves compliance time but doesn't load a stop list offline.
- **B6 Driver Alert Notifications**, Helps drivers with route changes, but only once there's signal.
- **B8 Fleet Analytics Manager View**, Sales and manager request with no driver benefit.

### NEXT, GA Release (weeks 5-8)
- **B2 Smart Daily Report Auto-Fill**, Costly AI work with no effect on offline load or rural stops.

### LATER, backlog
- **B5 Step Progress Indicator**, A progress bar is no use if the stop list won't load.
- **B7 Contextual AI ETA Display**, ETA adoption isn't our metric and adds clutter for drivers.
- **B9 Compliance Audit Trail Export**, Possible audit need, but no impact on rural drivers.

### ✂ Cut List
- **B3 Shift Handoff Wizard**, Handoff savings don't touch the no-signal problem
- **B4 Mobile-First Coordinator Dashboard**, Wrong persona, and reworking dispatch risks both guardrails.
- **B10 In-App Coordinator Training**, Trains Coordinators and leaves the driver's problem unsolved.
