# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Frontline Coordinator
- **Goal , what this user is ultimately trying to achieve:** Keep drivers on the right routes and respond quickly when plans change.
- **Friction / moment of misery , the specific pain blocking their goal:** Route reassignments reach drivers 8–15 minutes late, so drivers may head in the wrong direction.
- **Current workaround , the external tool or manual process they rely on (M2):** Coordinators use a WhatsApp group to communicate route changes.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Frontline coordinators struggle with a complex, unreliable product, undermining trust and putting adoption and customer renewals at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Keep deliveries moving with dependable routes, simple driver workflows, and timely dispatch visibility—even when conditions change.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** My M2 was: It is essential that the updates are real time and reliable due to the nature of the process. The app is neither.
Logically could be but there is no evidence of cause and effect.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** **Match:** Only partly. M2 is that updates aren't real-time or reliable, and the WhatsApp hack answers it. The workflow data measures completion and task time, and it has no step for sending or confirming route changes, so it doesn't directly show M2. The closest signals are the drop-offs after Route Assignment and the 8.2 vs 4.0 min gap, and both are consistent with the hack.


**Does it explain avoidance?** No. The large drop-offs and time gaps show that coordinators leave the workflow, but not why. The biggest gaps are in Compliance Checks, Handoff and Reporting, which our research doesn't cover, so the avoidance could come from other causes. Any link to unreliable updates is plausible but unproven, as there's no evidence of cause and effect.

**What the research actually says about route assignment:**


- **Delays are in delivery, not assignment.** BUG-2044 and UXR-02 say reassignments take 8–15 minutes to *reach drivers*. The dispatcher's step itself isn't described as slow.
- **The nearest complaint is about quality.** UXR-05 and BUG-2068 say the optimizer sends drivers down closed roads. That is a different problem from speed.


**What is reasonable to conclude:**


- Three signals point at the same area: the drop-off after Route Assignment, the time gap, and the real-time and routing complaints.
- That makes a strong triangulated hypothesis that route assignment is a key friction point for coordinators.


**Why it falls short of cause:**


- **The signals measure different things.** Delayed delivery, poor route quality and a long task time can each lead to avoidance, and the data can't say which one does.
- **Compliance Checks undercut a single-cause story.** It has a similar drop-off and a larger gap, with no matching complaints in our research.
- **Drop-off may not mean avoidance.** Users who finish assigning may simply skip later steps.


**A defensible way to put it:** "Route assignment is the most likely contributor to coordinator avoidance. Complaints and data converge on it, but causation is unconfirmed." Task-level data on what happens in those 8.2 minutes would confirm it.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** **Closest cell:** Coordinators × Core Dispatch (4.1) is the nearest match, but it's imperfect. It scores strong, which fits M2 as a reliability problem rather than a feature problem. Scheduling (2.6, weak) is a possible link, but it's only a proxy.


**NPS and urgency:** The fall from +18 to −12 (please confirm the minus sign), together with 31 minutes of daily time lost and 4 of 5 accounts citing complexity as a churn reason, supports urgency and renewal risk. It doesn't measure market share.


**Hook:** Complexity is backed by the churn data, but M2 is about reliability, so the hook may need to cover both.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** **Qualitative evidence (M2)**


"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02)

BUG-2044 corroborates it: reassignments take 8–15 minutes to reach drivers, with no push notification.


**Draft hypothesis**

We believe that coordinators distrust the app's route updates, because reassignments reach drivers 8–15 minutes late, and that this is why they fall back to WhatsApp, abandon the workflow after route assignment, and rate the product less favorably. If we make route changes arrive promptly and visibly confirmed, we expect coordinator workflow completion and NPS to recover, and the pilot's +34% route-assign speed supports this direction. We'll know we're right if WhatsApp use for reassignments falls and drop-off after Route Assignment shrinks.


Two caveats still apply:


- **Causality:** the quantitative data is consistent with this but doesn't prove it.
- **Speed vs. delivery:** the pilot measured assignment speed, not how fast updates reach drivers.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** - **Route Assignment time:** **8.2 min vs. a 4.0 min benchmark** (+4.2 min). The step is about twice as slow as it should be, and the workflow funnel loses **23 points there (94% → 71%)**.
- **Coordinator Core Dispatch CSAT:** **4.1/5.0**, which is strong. This is context rather than confirmation, because the pain is in reliability and timeliness, not in core dispatch features themselves.
- **Time lost to manual workarounds:** **31 min per day vs. ~9 two years ago** (3.4×). This shows how much the manual workarounds, including the WhatsApp hack, now cost.


**Caveat:** These figures confirm friction in the coordinator workflow, not the specific 8–15 minute update delay. No metric measures update propagation, and the reassignment time isn't a bad-UX measure on its own.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** **Persona:** Frontline coordinator.


**Role:** A fleet dispatcher who coordinates drivers, assigns routes, and monitors delivery progress during a shift.


**Goal:** Keep drivers on the right routes and respond quickly when plans change.


**Friction (reconciled across M2 and M3):** The coordinator reassigns a route, but updates don't reach drivers promptly or reliably, so the app can't be trusted for real-time coordination. They fall back to WhatsApp as the "real system."
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** **Problem you are solving:** This initiative removes the delay and uncertainty in route reassignments, which reach drivers 8–15 minutes late and leave coordinators to duplicate every change in WhatsApp because they can't trust the app.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** **Strategic outcome:** Coordinators trust the app as their single, real-time system for route changes.


**Behavior change:** They reassign routes in the app only, without repeating them in WhatsApp, and more of them finish the daily workflow.


**Business impact:**


- **Churn and retention:** This addresses the frontline distrust behind 4 of 5 accounts citing complexity as a churn reason, and the renewal risk in UXR-10.
- **Revenue:** It protects existing revenue, and the data doesn't quantify any further effect.


**Caveat:** These links are hypotheses, not proven.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** **Primary success metric:** Median time from route reassignment to driver receipt in the app.


- **Baseline:** 8–15 minutes (BUG-2044).
- **Why this one:** It measures the friction directly and moves within days of a release, well before NPS or churn can respond.
- **Companion signal:** Workflow completion after Route Assignment, currently 71%. If it rises, the gap is closing for coordinators too.


The data doesn't give a target for this metric, so you'll need to set one, for example "under 1 minute."
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** **Guardrail metric:** Manager CSAT for Reporting, currently **4.5/5.0**.


- **Why this one:** Managers are the buyers, and Reporting is the strength that "is why we bought it" (UXR-10). Simplifying the frontline experience must not erode that value, because it protects the existing base and renewals.
- **Secondary guardrail:** Coordinator CSAT for Core Dispatch, currently **4.1**. It's the one cluster coordinators rate strongly, so it shouldn't fall as the reassignment flow changes.


The data gives no set threshold, so you'd need to define one, for example "no drop of more than 0.2 points."
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** **Decision window:** 6 weeks after release to a pilot group of coordinators. This is a proposal, not something from the data. The leading metric moves within days, and 6 weeks allows enough shifts to see workflow completion change. NPS and churn need longer, so treat them as later confirmation.


**Minimum threshold to proceed (illustrative, to be set with your team):**


- Median reassignment-to-receipt time drops from 8–15 min to under 1 min.
- Workflow completion after Route Assignment rises meaningfully from 71%, for example by 10 points.
- Guardrails hold: Manager Reporting CSAT stays near 4.5 and Coordinator Core Dispatch CSAT near 4.1.


**Decision rules:**


- **Scale:** The primary metric and the completion metric both hit their thresholds, and the guardrails hold.
- **Pivot:** Receipt time improves but completion doesn't. Then speed wasn't the cause, and you'd investigate the Compliance and Handoff steps.
- **Kill:** There's no meaningful movement in receipt time or completion, or a guardrail drops materially.


The pilot's earlier +34% route-assign speed supports starting, but it measured assignment speed, not delivery to the driver.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on dispatcher reports that reassigned routes take 8–15 minutes to reach drivers, forcing a fallback to WhatsApp (UXR-02, BUG-2044), and on the 71% workflow completion after Route Assignment, I believe that delivering route changes promptly and reliably for **frontline coordinators (fleet dispatchers)** will result in them trusting the app as their single system for dispatch changes, as measured by a **90% reduction** in median reassignment-to-receipt time (from 8–15 minutes to under 1 minute) and a **10-point increase** in workflow completion after Route Assignment. I will protect **Manager Reporting CSAT (4.5)** and **Coordinator Core Dispatch CSAT (4.1)**, and will make a go/no-go decision after a **6-week pilot**.


The 90% reduction, 10-point increase and 6-week window are my proposed targets. The data doesn't set them, so adjust them with your team.
