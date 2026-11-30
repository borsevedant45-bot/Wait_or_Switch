# Wait or Switch

## Product idea and PRD

**Working title:** Wait or Switch  
**Product type:** Corridor-specific public transit decision assistant  
**Status:** Concept PRD; target city and corridor are to be selected after a data-access check.

## 1. The idea

Wait or Switch helps a rider waiting for a bus decide whether to keep waiting or take another bus to the same destination. It compares the likely time to reach the destination under each plan, accounts for uncertainty and walking time, and explains its recommendation.

If the current bus is late, the product does not automatically tell the rider to switch. It checks whether a practical alternative is catchable and likely to get the rider there sooner. It returns one of three outcomes:

- **WAIT** — staying with the current bus is likely to be better.
- **SWITCH** — an alternative is likely to get the rider there sooner by a meaningful amount.
- **NO CLEAR ADVANTAGE** — the plans are close, or the data is not good enough to make a responsible recommendation.

When supported by the data, the product also tells the rider when to check again or the latest sensible time to leave for the alternative.

## 2. Problem statement

> How might we help riders on one bus corridor decide whether—and until when—to wait by comparing uncertain journey times for waiting and practical alternatives, while making the quality of the information visible?

## 3. Product rationale

Live arrival times, schedules, alerts, cancellation information, and alternative routes are already available in many transit apps. Google Maps, Moovit, and Transit document some combination of these features. The product should not claim to be unique because it displays live ETAs or alternative routes.

The product’s differentiation hypothesis is that riders need a clearer answer to a different question: **given the information available now, is waiting or switching more likely to get me to my destination sooner?** Whether current tools already answer that well must be checked on the selected corridor.

## 4. Users and context

**Primary user:** A bus rider already waiting at a stop, with a destination in mind and at least one plausible alternative service.

**Core situation:** The current bus is delayed, explicitly cancelled, or no longer has a reliable live update. The rider needs to compare staying with the current plan against switching.

**User need:** “Tell me what is likely to happen if I wait, what is likely to happen if I switch, and how sure you are about that comparison.”

## 5. Goals and non-goals

### Goals

- Compare plans by likely time from the rider’s current stop to their destination.
- Include walking, waiting, riding, transfers, and the final walk.
- Make data freshness and prediction limitations visible.
- Recommend WAIT, SWITCH, or NO CLEAR ADVANTAGE.
- Avoid recommending an alternative the rider cannot realistically catch.
- Evaluate recommendations against actual observed outcomes and simple baselines.

### Non-goals for v1

- A citywide or multi-city trip planner.
- Ticketing, payments, or feeder-vehicle dispatch.
- Crowd-density forecasting.
- Rider reports as a source for core decisions.
- Declaring a bus cancelled solely because its live location is missing.
- Using a generative AI model to calculate ETAs or choose the recommended route.

## 6. Main rider experience

1. The rider selects their current stop, bus route and direction, and destination.
2. The app shows the current trip and the state of its data.
3. The app estimates the time to destination if the rider waits.
4. It considers a small number of alternatives: the next trip on the same route, another route from the same stop, or a nearby stop the rider can reach in time.
5. It compares the likely destination arrival times, including walking and transfers.
6. It shows WAIT, SWITCH, or NO CLEAR ADVANTAGE with a short explanation.
7. It recalculates when there is a meaningful service or data change. A recommendation should not flip back and forth because of small ETA changes.

### Example recommendation

> **SWITCH — Route 24 from Stop B**  
> Walk about 3 minutes to Stop B. This plan is estimated to get you to your destination sooner than waiting for Route 12. Try to board by 8:46.  
> Live vehicle update received 30 seconds ago.

The times above are illustrative. A real recommendation must come from the selected corridor’s data and calibrated estimates.

## 7. Rider decision flow

```mermaid
flowchart TD
    A[Choose current stop, bus, and destination] --> B[Check live data, schedule, and trip status]
    B --> C[Estimate destination arrival if rider waits]
    C --> D[Find same-destination bus alternatives]
    D --> E{Can rider reach and catch an alternative?}
    E -- No --> F[Show WAIT or no better option]
    E -- Yes --> G[Estimate destination arrival for each plan]
    G --> H{Is one plan meaningfully and reliably better?}
    H -- Wait is better --> I[Recommend WAIT and show when to recheck]
    H -- Switch is better --> J[Recommend SWITCH and show boarding stop and switch-by time]
    H -- Unclear or data weak --> K[Show NO CLEAR ADVANTAGE and explain uncertainty]
    I --> L[Recalculate after a material update]
    J --> L
    K --> L
```

## 8. Decision and prediction rules

### Compare full plans

Estimate each plan from the rider’s current stop to the destination:

- **Wait plan:** time until the current bus arrives + ride time + transfers + final walk.
- **Switch plan:** walk to the alternative stop + wait for a bus the rider can catch + ride time + transfers + final walk.

The product should compare distributions or calibrated ranges of journey times, not just point estimates.

### Recommendation policy

Let T-wait be the estimated time to destination if the rider waits, and T-switch the estimated time if they switch. Let delta be the minimum time saving that makes switching worthwhile.

- Recommend **SWITCH** only when the probability that T-switch is at least delta faster than T-wait exceeds a configured threshold and the data passes minimum quality checks.
- Recommend **WAIT** when waiting is meaningfully and reliably better.
- Otherwise recommend **NO CLEAR ADVANTAGE**.

For offline replay, the team may start by exploring a 5-minute saving and a 70% probability threshold. These are **test parameters, not validated user requirements**. Compare multiple thresholds before deciding whether any are suitable for a live pilot.

### Arrival windows

- Estimate windows from historical prediction errors or observed arrivals, conditioned where data allows on route, stop, prediction horizon, time of day, and update age.
- Evaluate windows on held-out data. An “about 8 in 10” label is only valid if the nominal 80% window achieves approximately 80% coverage on that held-out sample.
- Report both interval coverage and interval width. A very wide window can cover arrivals without being useful.
- When there is not enough history, say that the prediction is not calibrated. Do not invent a confidence label.
- GTFS Realtime has an optional uncertainty field, but its definition is only a rough expected error and does not define a precise statistical meaning. Do not treat that field alone as a calibrated confidence interval.

### Data and service states

Keep data freshness separate from the bus’s service status and the forecast’s calibration:

| Dimension | States shown or used in v1 |
|---|---|
| Data freshness | Live and fresh; live but stale; schedule only; unavailable or conflicting |
| Trip status | Predicted; agency-confirmed cancelled; stop skipped; no live confirmation |
| Forecast status | Calibrated; limited history; no reliable prediction |

Missing GPS is **no live confirmation**, not proof of cancellation. “Suspected missed” service may be explored later, after a rule is defined and validated against historical data.

### Alternative eligibility

An alternative must:

- Reach the rider’s selected destination.
- Be reachable within the time available to catch it.
- Include walking, waiting, ride, transfer, and final-walk time.
- Meet a minimum data-quality gate of its own.
- Respect the rider’s maximum walk and transfer preferences where the data supports them.

If no alternative meets these conditions, show “No better option nearby” or “Not enough information to recommend switching.”

## 9. Functional requirements

| Priority | Requirement |
|---|---|
| Must | Select a stop, route, direction, and destination on the chosen corridor. |
| Must | Ingest published routes, stops, schedules, and available live vehicle positions, trip updates, and service alerts. |
| Must | Show whether the information is live, stale, schedule-only, or unavailable. |
| Must | Estimate the destination-arrival time for waiting and for up to two practical alternatives. |
| Must | Include walking to alternative stops and from the final stop. |
| Must | Return WAIT, SWITCH, or NO CLEAR ADVANTAGE with a reason. |
| Must | Show a switch-by or recheck time only when the underlying estimates support one. |
| Must | Avoid making a recommendation when the current trip or alternative data is too weak. |
| Must | Log the inputs, prediction, recommendation, and observed outcome for authorized evaluation. |
| Later | Add rider reports, occupancy inputs, QR stop entry, or additional corridors. |

## 10. Corridor and data gate

The city and corridor are not selected yet. Choose the corridor only after checking:

- Access to route, stop, direction, and schedule data.
- Access to live vehicle positions or trip updates, with usable timestamps and identifiers.
- How cancellations and skipped stops are represented.
- Whether historical snapshots or observed arrivals are available for calibration.
- Whether the team is allowed to collect and retain the data.
- Whether the corridor has practical alternatives to compare.

A 10–20 minute bus headway with overlapping services may be a useful search heuristic, but it is not a hard selection rule.

If live access or historical data is unavailable, build a replay or simulated demonstration mode and label it clearly. Do not present simulated data as live service information.

## 11. Success measures

Evaluate the product against:

- Coverage and width of the calibrated arrival windows.
- ETA error compared with schedule-only and source-feed predictions.
- How often a SWITCH recommendation actually saves the configured minimum time.
- How often switching loses time, including cases where the original bus arrives first.
- Median and high-percentile decision regret versus the better choice in hindsight.
- Accuracy of cancelled, skipped, stale, and no-live-confirmation states.
- Useful disruption lead time and false-alert rate.
- Share of scenarios with a supported recommendation versus abstention.

Replay the same observations against simple baselines: always wait, schedule only, trust the source ETA, and the best local competitor app available on the corridor. A small set of rider interviews can guide the design but is not a representative demand survey.

## 12. Technical architecture

The first version can be a responsive web app or PWA backed by a Cloud Run service. The frontend requests recommendations from the backend; it never calls Gemini directly.

```mermaid
flowchart LR
    A[Transit agency feeds] --> B[Cloud Scheduler]
    B --> C[Feed collector on Cloud Run]
    C --> D[(Firestore or Cloud SQL)]
    C --> E[(Cloud Storage archive, if permitted)]
    F[Rider browser or PWA] --> G[Cloud Run web app and API]
    G --> D
    G --> H[Deterministic ETA and decision engine]
    H --> G
    G -. optional wording only .-> I[Gemini API]
    J[Secret Manager] --> G
    G --> F
```

**Cloud components to consider**

- **Cloud Run:** Host the web/API service and, if needed, a separate feed collector.
- **Cloud Scheduler:** Trigger feed collection at an interval compatible with the transit provider’s feed and terms.
- **Firestore or Cloud SQL:** Store normalized latest service state and historical observations; select one after confirming the data model.
- **Cloud Storage:** Archive raw feed snapshots only if licensing and retention rules permit.
- **Secret Manager:** Store Gemini and transit-provider credentials.
- **Cloud Logging and Monitoring:** Track feed failures, stale updates, recommendation errors, and service health.

## 13. Antigravity development workflow

Antigravity is the coding environment and agent; Google Cloud hosts the deployed product.

1. Put this PRD, sample transit data, and interface states in the project.
2. Ask Antigravity to propose an implementation plan before editing.
3. Build the frontend against sample responses first.
4. Implement the transit-data adapter and deterministic ETA/decision engine as separate modules.
5. Add replay scenarios for delay, cancellation, stale data, no alternative, and uncertain comparisons.
6. Review Antigravity’s diffs and generated configuration before accepting them. Use its browser workflow where available to inspect the local app.
7. Ask Antigravity to prepare a container and Cloud Run deployment configuration; review it before deployment.
8. Deploy the reviewed container to Cloud Run and configure secrets in Google Cloud.

The decision engine should remain deterministic and explainable. Antigravity may help create and revise its code, but the deployed product’s recommendation must come from that engine and the transit data.

## 14. Gemini API key: where it belongs

Gemini is optional for v1’s core function. It does **not** calculate bus ETAs, determine cancellation, choose the alternative, or set the switching threshold.

If Gemini is used, call it only from the backend to turn a completed, structured decision into plain-language wording or a translation. For example, the backend can pass the already-computed recommendation, time range, route, stop, reason, and data state. The app must keep those numbers authoritative and fall back to a fixed template if Gemini is unavailable or returns unsupported details.

**Key handling**

- Create or manage the key through Google AI Studio, following the current key type and restriction guidance.
- For local development, read it from a local environment variable such as GEMINI_API_KEY; keep local secret files out of source control.
- For deployment, store it in Google Cloud Secret Manager and expose it only to the Cloud Run backend service.
- Never put it in browser code, a mobile bundle, a public environment variable, Git, logs, or Antigravity prompts.
- Use separate development and production credentials, restrict the key to Gemini API use, and configure billing alerts.
- Transit-feed credentials and any mapping/routing credentials are separate from the Gemini key.

## 15. Main risks and safeguards

| Risk | Safeguard |
|---|---|
| Rider switches just before the original bus arrives | Compare full journey distributions; use conservative, validated thresholds; include a catch-by time only when supported. |
| Stale or mismatched trip data | Check timestamps and identifiers; expose freshness; abstain when data conflicts. |
| A missing location is mistaken for a cancellation | Display “No live confirmation”; require explicit agency status for “confirmed cancelled.” |
| Arrival windows look precise but are poorly calibrated | Hold out evaluation data, report width and coverage, and suppress calibration language when evidence is sparse. |
| Recommendation oscillates as ETAs shift | Recalculate on material changes and use a stability rule for non-urgent updates. |
| Gemini invents a reason or time | Keep all decisions and numeric values in deterministic code; validate or use a fixed-text fallback. |
| Feed storage violates provider terms | Confirm access and retention rights before archiving. |

## 16. Delivery phases

1. **Choose corridor:** Confirm feeds, access rights, alternatives, and local app coverage.
2. **Replay prototype:** Build the UI and deterministic comparison against recorded or clearly simulated scenarios.
3. **Backtest:** Calibrate ETA windows, tune decision thresholds, and compare to baselines.
4. **Limited live pilot:** Enable recommendations only where data-quality and evaluation gates are met.
5. **Later expansion:** Consider crowd reports, occupancy, QR entry, and additional corridors after validating the core decision.

## References

- [GTFS Realtime reference](https://gtfs.org/documentation/realtime/reference/)
- [GTFS Realtime best practices](https://gtfs.org/documentation/realtime/realtime-best-practices/)
- [Transit: identifying live, scheduled, and cancelled trips](https://help.transitapp.com/article/445-how-to-track-departures-on-your-transit-line)
- [Moovit features](https://moovit.com/features/)
- [Google Antigravity overview](https://antigravity.google/docs/overview?tab=ide)
- [Gemini API key security and management](https://ai.google.dev/gemini-api/docs/api-key)
- [Cloud Run secrets](https://docs.cloud.google.com/run/docs/configuring/services/secrets)
- [Cloud Run development requirements](https://docs.cloud.google.com/run/docs/developing)

