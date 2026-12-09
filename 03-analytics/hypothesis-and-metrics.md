# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Rural-Route Driver Role: A driver who covers rural routes where half her area has no signal.
- **Goal , what this user is ultimately trying to achieve:** Know her stops and complete her deliveries reliably, with or without connectivity.
- **Friction / moment of misery , the specific pain blocking their goal:** With no signal, the stop list won't load and the app is useless, so she screenshots her route every morning as a backup.
- **Current workaround , the external tool or manual process they rely on (M2):** Phone screenshots of her route , Paper manifest , spreadsheets, phone calls
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Getting too complex forcing frontline teams towards workarounds and putting enterprise retention and competitive advantage at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For the end users, prioritising essential workflows, reducing complex processes and simplifying and driving velocity for field adoption.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Only partly. Drivers do use just a few core features, and everything else is at 15% or less. But the 42% is for coordinators, not drivers (15%). Priti's pain is the stop list failing offline, which is a core feature breaking, not an unused one. So the 42% doesn't match her.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** No. The workflow data is about coordinators, who abandon the process after route assignment (69%) and spend 14.6 min on compliance checks against a 3-min benchmark. That explains coordinator workarounds. It doesn't explain Priti's screenshots, which come from losing signal, not from slow steps.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Cell: Drivers × Core Dispatch (4.3) is where her problem lives, but it scores high, so the average is probably hiding the rural, offline drivers. Drivers × Compliance (2.8) is the nearest weak cell, but it only fits if photo proof counts as compliance.
NPS: Yes, it supports the urgency. Coordinator NPS fell from +18 to −12, daily time lost rose 3.4×, and 4 of 5 accounts cite complexity as a churn reason. But it's coordinator data, and the cited cause is complexity, not reliability.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Priti, rural-route driver: "No signal in half my area and the app is useless offline. Stop list won't load. I screenshot my route every morning as a backup."
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Closest confirmed numbers: ~35% of proof-of-delivery uploads fail on weak signal (BUG-2061), and 5 of 7 drivers keep a paper manifest as a backup (UXR-12).
Business impact: coordinator NPS fell from +18 to −12, and 4 of 5 accounts now cite complexity as a churn reason.
Gap: no data yet measures offline failures for rural drivers specifically, so the M3 numbers support the pattern, not Priti's exact case.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: A driver on rural routes where half her area has no signal.
Goal: Know her stops and complete deliveries reliably, with or without connectivity.
Friction: Confirmed in the interviews and bug reports. The M3 snapshots show Core Dispatch scoring high for drivers (4.3), so the average likely hides this segment.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Rural drivers can't rely on the app without signal, so they rebuild their route by hand and work outside the system.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Behavior change: Drivers stop using screenshots and paper and complete stops in the app, even offline.
Retention and churn: Dispatchers see accurate status, which reduces the driver friction behind the renewal risk (UXR-10).
Revenue: Fewer at-risk accounts means renewals become easier to win.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Offline stop-list load success on no-signal routes, plus the share of rural stops completed in-app. Target (my proposal): above 95% load success, with a baseline measured first.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Driver CSAT for Core Dispatch must stay at or above 4.0 (currently 4.3, "Strong"). Daily use of the Live Dispatch Board (currently 88% of drivers) must not fall.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Timeline (proposed): 6 weeks with a pilot group of rural drivers, after a 2-week baseline.
Scale: Load success reaches the target, in-app completion rises, and the guardrails hold.
Pivot: Offline load improves but workarounds persist, or baseline data shows the real pain sits with coordinators.
Kill: No measurable improvement in load success or workaround use by week 6.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Priti says the app won't load her stops without signal, so she screenshots her route every morning. About 35% of proof photos also fail to upload on weak signal, and 5 of 7 drivers carry paper backups. I believe that making the app work offline for rural drivers like Priti will help them stop using paper and screenshots. We will measure this by how often the stop list loads offline, aiming for 95% (we need to measure the starting point first). We will keep driver Core Dispatch satisfaction at 4.0 or higher (it is 4.3 now). After a 6-week pilot, we will decide whether to go ahead or stop."
