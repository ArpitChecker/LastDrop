# LastDrop

**Checks every night-shift cab route before it leaves, and watches every trip until each woman employee is home.**

**Live tool:** https://arpitchecker.github.io/LastDrop/

---

## The problem

Indian IT, BPO and services companies drop thousands of employees home after night shifts. For women employees, the dangerous moments are well known: being the **last drop**, alone with the driver, and anything that happens off the planned route.

For years Karnataka's law addressed this directly: a woman was not to be the first pick-up or the last drop on a night cab, guards were required in those situations, and vehicles were to be checked on their routes. In 2026 an amendment to the Karnataka Shops and Commercial Establishments Act **removed these statutory safeguards**, and the state's IT employees' union has asked for them to be restored ([The News Minute](https://www.thenewsminute.com/karnataka/karnataka-it-union-demands-rollback-of-law-removing-womens-night-shift-safeguards)).

Companies can still keep these rules as their own policy. But in practice:

- **Routes are built for distance, not safety.** A routing engine that minimises kilometres will happily drop the only man first.
- **Transport desks check manually**, across hundreds of routes, minutes before cabs leave.
- **GPS tracking exists, but nobody watches every trip.** Deviations, unexplained stops and GPS blackouts are found after the fact, if at all.

## What LastDrop does

### 1. Plan: check every route before it leaves
- Simulates who is on board after each drop and flags any route where **a woman is left alone with the driver** without an escort (which covers "woman as last drop").
- Explains the risk in plain words: *"After Arjun's drop at Hebbal, Priya and Neha ride with only the driver for about 10.8 km, and Neha is the last drop."*
- Offers a **one-click fix**: the shortest safe re-ordering (a man dropped last), with the extra distance it costs, or assigning an escort when no re-ordering can make it safe.

### 2. Watch: monitor the trip until everyone is home
Every GPS ping is checked against the planned road route and the rules:

| Alert | Trigger (default, configurable) | Suggested action |
|---|---|---|
| Woman alone with the driver | Only women on board and no escort | Call her now, send the nearest escort |
| Route deviation | More than 400 m off the planned route for 2 pings | Call the driver, share location with security |
| GPS dark | No ping for 2 minutes | Call the driver, then the passengers |
| Unscheduled stop | Stationary 4 minutes away from any drop point | Call the driver |
| Dropped away from home | Drop more than 200 m from the registered address | Call her to confirm where she is |
| Left before she was home | Cab moves 150 m before her safe-arrival confirmation | Call her, send the cab back |

At the end it produces a **trip report** for the security desk: every arrival time, every alert, with time and location.

### 3. Use your own data
Upload a roster CSV (stops per trip) and optionally a GPS log CSV, and LastDrop checks your real routes and replays your real trips. Files never leave the browser; only stop coordinates are sent to the routing service.

## Try it in 60 seconds

1. Open the live tool. Two of tonight's four demo routes are flagged. Click **Reorder** on T1 and **Assign an escort** on T2: the risk count drops to zero.
2. Go to **Watch a trip live**, pick *Cab leaves before she confirms she's home*, press **Play**.
3. Watch the alert fire, then copy the trip report.

The demo roster uses real Bengaluru localities around Manyata Tech Park and real road routes; the people and GPS traces are simulated.

## How it works

- **Plan check:** for each drop order, track who remains on board after every drop; flag the first point where only women remain without an escort. Fixes search all drop orders (up to 7 stops) for the shortest one that is safe.
- **Routing:** real road routes from the public [OSRM](https://project-osrm.org/) service, with a straight-line fallback if it is unavailable.
- **Monitor:** a rule engine over the GPS stream: point-to-route distance, ping gaps, dwell detection away from drop points, drop and confirm events, and an on-board roster that updates at every drop.
- **Map:** Leaflet with OpenStreetMap tiles, darkened with CSS for a night console. No API keys needed.
- **Stack:** one HTML file, plain JavaScript, no backend.

## Product decisions and trade-offs

- **Prevent first, then monitor.** Most risk is decided when the route is built. Catching an unsafe drop order before the cab leaves is cheaper and safer than any alert during the trip.
- **"Alone with the driver" instead of only "last drop".** The literal rule misses the case where two women ride alone together after the only man is dropped. The tool checks the underlying risk.
- **Show the cost of the fix.** A safe re-ordering usually adds a few kilometres. Showing that number lets the transport desk make the trade-off consciously instead of silently choosing the cheaper route.
- **Every alert comes with an action.** A night desk handling many trips needs to know what to do, not just what happened.
- **Thresholds are policy, not code.** Each company sets its own limits on the Rules page.

## What success looks like

- Routes leaving with a woman alone with the driver: **0**
- Time from a deviation or GPS blackout to a call from the desk
- Share of women's drops with a confirmed safe arrival
- Extra kilometres spent on safe re-ordering (the cost of the policy)

## Roadmap

- Pick-up trips (woman as first pick-up) and mixed pick-up/drop routes
- Live GPS feed instead of uploaded logs
- One-tap safe-arrival confirmation for employees (SMS or WhatsApp)
- Escort allocation across all routes of a shift

## Sources

- [The News Minute: Karnataka IT union demands rollback of law removing women's night-shift safeguards](https://www.thenewsminute.com/karnataka/karnataka-it-union-demands-rollback-of-law-removing-womens-night-shift-safeguards)
- [Nishith Desai Associates: Karnataka's good practices for women's safety in the tech sector](https://nishithdesai.com/research-and-articles/hotline/hr-law-hotline/state-government-recommends-best-practices-for-safety-of-women-employees-in-indias-technology-sector-5889)
- [Deccan Herald: Delhi Police order to drop women employees at home, 8 pm to 7 am](https://www.deccanherald.com/india/drop-women-employees-at-homes-after-8-pm-to-7-am-delhi-police-133143.html)
- [The Tribune: Chandigarh directives for night travel by women staff](https://www.tribuneindia.com/news/chandigarh/firms-get-dos-and-donts-for-night-travel-by-women-staff-433377)

---

Built by **Arpit**.
