# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B6 · Driver Alert Notifications
Directly addresses missing route-change notifications.
- **My finalized Must-Haves (after overriding the AI):** - **Propagate the latest route assignment to the affected driver promptly.** An alert without the updated route does not solve the misery.
- **Notify the driver in-app when a route is reassigned**, identifying that a change occurred and opening the current route.
- **Show the authoritative, latest route when the driver opens the alert**, not stale route details from an outdated notification.
- **Record when the updated assignment reaches the driver app** so the primary metric can be measured.
- **Handle temporary delivery failures with retry or a visible failure state**; don’t silently treat an undelivered alert as received.
- **What I demoted from Must → Should/Won’t, and why:** ### SHOULD HAVE


- Show an acknowledgment that the driver has seen the update.
- Give the dispatcher a clear status when delivery fails or the driver has not acknowledged the change.
- Support notification preferences without suppressing essential route-change alerts.


### COULD HAVE


- Let drivers acknowledge or flag a route change directly from the notification.
- Add a concise change summary, such as the affected stops or effective time.
- Extend the alert framework to other operational events after the route-change pilot.


### WON’T HAVE (NOW)


- Compliance-flag notifications; they are outside this route-reassignment moment of misery.
- Predictive ETAs, AI recommendations, or route optimization changes.
- A full dispatcher dashboard redesign or replacement for every WhatsApp workflow.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** It explicitly limits the prototype to simulated, local notification states—so it can test the workflow without implying that real-time delivery or the one-minute success metric has been validated.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The biggest gap is a **mismatch between the PRD’s outcome and its technical constraints**: it promises prompt, reliable delivery and a measured “received within one minute” metric, but the prototype is required to use local state with no real push, API, or persistence. Its delivery timing and 100% rate are simulated, so it can validate the interaction—not prove the outcome.


The prototype also exposed two unresolved behaviors:


- **“Received” isn’t defined:** does it mean the app got the update, the driver saw it, or acknowledged it?
- **Offline behavior is unclear:** the dispatcher has the new route while the offline driver sees a cached version. Should the driver stop, continue, or use a manual fallback?
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/ViShamir/ViProdSchool/blob/main/04-roadmap/0-routelogic-driver-alert-prototype.html
