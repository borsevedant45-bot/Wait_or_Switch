Wait or Switch: a bus decision assistant that tells you whether to keep waiting or take a different bus.

The problem

Every bus rider knows the moment. Your bus is late, the ETA keeps changing, and another route to your destination might be a short walk away. Do you keep waiting or move? Most transit apps show live arrivals, schedules and alternative routes, but they leave the comparison to you. A wrong guess costs real time. You can switch just before your original bus arrives, or wait for a bus that has been quietly cancelled.

Who it's for

Bus riders already waiting at a stop with a destination in mind and at least one plausible alternative service. This matters most to daily commuters on corridors with overlapping routes, where a bad call repeats every day.

What we will build

Wait or Switch will answer one question: given the information available right now, is waiting or switching more likely to get me to my destination sooner?

The rider will pick their stop, route, direction and destination. The app will then:

Compare full journeys, not just ETAs. It will add up waiting, riding, transfers, and the walking to an alternative stop and from the final stop.
Use ranges, not single numbers. Each plan will get a likely window of arrival times.
Give one of three answers with a plain-language reason:
WAIT: staying with the current bus is likely better.
SWITCH: an alternative is likely to save a meaningful amount of time, with a switch-by time when the data supports one.
NO CLEAR ADVANTAGE: the plans are close or the data is too weak to say.
Show how good the data is. Data freshness (live, stale, schedule-only, unavailable), trip status (predicted, confirmed cancelled, stop skipped, no live confirmation) and forecast status (calibrated, limited history, no reliable prediction) will be kept separate. A missing GPS signal will be shown as "no live confirmation", never as a cancellation.
Only suggest alternatives the rider can catch. If nothing practical exists, it will say so instead of inventing an option.
Stay stable. It will recalculate only on material changes, so the advice doesn't flip with every small ETA wobble.
How we will use Gemini

Gemini will be the explanation layer, not the decision-maker, and that is deliberate. Wrong ETAs and made-up reasons are the main risk in this product, so every number and the recommendation itself will come from a deterministic, explainable decision engine built on transit-feed data.

Once the engine produces a structured result (recommendation, time ranges, route, stop, reason, data state), the backend will pass it to Gemini. Gemini will turn it into a short, friendly message and can translate it into the rider's language. Gemini's text will be checked against the engine's output, and if it adds unsupported details or is unavailable, the app will fall back to a fixed template. The API key will stay on the backend in Secret Manager and never reach the browser.

We will build the project in Google Antigravity, which will help us plan and write the adapter, the decision engine and the UI. It will run on Google Cloud (Cloud Run, Cloud Scheduler, Firestore/Cloud SQL, Secret Manager).

Why it matters

The aim is a clear, honest answer in the few seconds a rider has to decide. When the answer is uncertain, the app will say so and won't fake precision. Because every recommendation will be logged next to what actually happened, it can be tested against simple baselines (always wait, schedule only, trust the source ETA), and we will report coverage, width and decision regret instead of just claiming it works.

What's next

After the hackathon, a limited live pilot on one corridor, once data-quality and evaluation gates are met. After that, rider reports, occupancy data and more 
corridors.
