# Growth Audit — Asana Rebel (paywall rebuild)

**Live:** https://plykhvar-glitch.github.io/asanarebel-paywall-rebuild/ · prototype only: [`?view=proto`](https://plykhvar-glitch.github.io/asanarebel-paywall-rebuild/?view=proto)

Asana Rebel's onboarding asks every member to "Pick 3 or more goals", then shows everyone the same paywall. This rebuild keeps the photo on top, the two plan cards with the green "Save 69%" badge and the green button. It opens the paywall on the goal the member picked and the promise of the ad they saw, and puts the app's own user study above the plans. Three phones, one per live Meta ad; the selects under each phone change the ad and the goal.

| # | Idea | Expected effect |
| - | ---- | --------------- |
| 1 | Open the paywall on the goal they just picked | CR +15–20% |
| 2 | Put your own results where they decide | CR +12–18% |
| 3 | Show what the year costs a month | CR +5–15% · ARPU +10–15% |
| 4 | Put the program they will start on the photo | CR +5–10% · ARPU +2–5% |
| 5 | Make the button say what they unlock and what it costs | CR +3–8% · ARPU +1–3% |

Impact ranges are Adapty’s expected effect from teardowns and A/B tests across subscription apps, not measured lift for Asana Rebel.

**Grounding.** Prices ($58.99 for 12 months, $15.99 a month, no trial) are from the US App Store in-app purchase list; they match the paywall's "Save 69%". The 4.7 rating from 74,932 ratings, "App of the Day" and "Get Results in 4 Weeks" are from the App Store listing (December 2026). "Tight & Toned 81%, More Energy 72%, Healthy Habits 63%" come from Asana Rebel's own Meta ad. Today's onboarding and paywall come from the screensdesign.com capture. Lato and the header photos are from asanarebel.com. Closing the paywall goes on to sign-up, with no second paywall.

Run locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
