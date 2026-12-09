# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Priti, the Rural-Route Driver
Role: A driver who covers rural routes where half her area has no signal.
- **Goal, what is this user ultimately trying to achieve?:** Goal: Know her stops and complete her deliveries reliably, with or without connectivity.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Friction (Moment of Misery): With no signal, the stop list won't load and the app is useless, so she screenshots her route every morning as a backup. (UXR-06, BUG-2050)
- **External tools, the outside platforms or tools the user is forced to use:** Phone screenshots of her route (the only workaround documented for Priti, UXR-06)
Paper manifest (not attributed to Priti specifically; 5 of 7 drivers in the focus group keep one, UXR-12, so it's a plausible but unconfirmed addition to her kit)
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Opens the app each morning while she still has signal and loads her stop list. (Stated: she screenshots "every morning.")
Screenshots the route, capturing her stops as static images. (Stated, UXR-06.)
Drives out of coverage, where the app cannot load the stop list (BUG-2050). (Stated.)
Navigates from the screenshots instead of the app. (Inferred.)
Tracks completed stops mentally or by hand, since a screenshot cannot be updated. (Inferred.)
Reports delivery status later, once signal returns, or by contacting dispatch. (Inferred; Diego's text-the-dispatcher behavior in UXR-01 is a comparable pattern but is not Priti's.)
- **Core frustration, the exact moment the process feels most “broken”:** It is static. A screenshot cannot reflect reassignments, and reassignments already take 8-15 minutes to reach drivers even with signal (BUG-2044). Offline, she cannot receive changes at all.
It is a manual daily tax. She repeats the ritual every morning, before any delivery happens.
It depends on a morning snapshot being complete. If she captures it late or incompletely, or the list changes after, she has no fallback.
It disconnects her from the system. She cannot mark stops delivered in-app, so her progress is invisible to dispatchers until she reconnects. This compounds the status-lag problem already seen on the dispatcher board (BUG-2072).
It leaves proof-of-delivery exposed. Photo uploads already fail silently on weak signal (BUG-2061), so rural delivery evidence is at risk too.
- **The evidence, a specific quote or behavior from the research that proves this:** It is invisible to the business. The research documents Priti's screenshot habit and the offline bug
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/MayurT10/Product-School/blob/main/02-discovery/priti-future-state-journey.html
