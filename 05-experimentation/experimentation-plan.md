# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Validate the **Mood-Based Entry Point** (6 mood chips that filter the home rail) with a pre-registered, user-level A/B test before investing in full mood search. The pain point is the "moment of misery": users browse for 20 minutes and close the app without watching (UXR-01), partly because search and recommendations ignore mood (UXR-07, UXR-02, UXR-09). Searches ending in a play have fallen from 41% to 34%.

The test isolates one change, the mood filter. Card Play buttons and ranking are the same in both arms, and the mood rail uses control's ranking model filtered by mood tag. It runs on **new subscribers in their first 30 days**, 50/50, **~2,750 per arm (5,500 total)**: 80% power to detect a +3-pt Month 1 retention lift at α = 0.05. Enrollment closes on day 55 and the readout is on day 90. Prerequisites: confirm ≥100 eligible new subscribers/day, and check that mood tags are accurate on the catalog.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | I believe a Mood-Based Entry Point (6 mood chips filtering the home rail) for new subscribers who choose by feeling rather than by title will raise qualified-play rate per browse session by ≥ +3 pts vs control, without lowering Month 1 retention, within 90 days. |
| Experiment design (A/B, etc.) | A/B, 50/50, randomized at the user level, counted once a user first reaches the home screen. **Control:** current home screen, no mood filter. **Variant:** identical except for mood chips that filter the rail (same ranking model, Play buttons on both arms). New subscribers, ~2,750/arm, enrollment closes on day 55, readout on day 90. Decide on weeks 2+ to exclude novelty. |
| Primary metric | **Qualified-play rate per browse session:** % of home-screen sessions with a play of ≥10 min in the same session. Two-sided test, p < 0.05. Business confirmation: Month 1 retention vs holdout. Diagnostics: time to first qualified play; % of sessions with ≥5 min browsing and no play (the 'gave up' rate). |
| Guardrail metric | Power User sessions/week (no drop > 3% relative); search-to-play rate (no drop > 2 pts); Spotlight rail plays/user (no drop > 10% relative); total viewing hours/user (no drop > 2% relative). Health: sample-ratio mismatch, home-screen load time, crash rate. |
| Decision rule (ship / kill / pivot) | **Ship:** primary lift ≥ +3 pts at p < 0.05 (weeks 2+), Month 1 retention lift ≥ 0 with 95% CI excluding a loss > 1 pt, and all guardrails pass. **Pivot (iterate):** primary wins but the retention CI includes a loss > 1 pt, or Spotlight plays drop > 10% (engagement moved between rails, not added). **Kill:** primary flat or negative (p ≥ 0.05 or lift < +1 pt), any guardrail breaks at full sample, or Power User sessions/week drop > 5% at any interim check (early stop). No peeking: primary checked once at full sample. |

## Findings & decision _(after running it)_

**Not yet run.** The plan above is pre-registered. Before launch:
- Confirm daily eligible traffic (≥100 new subscribers/day). If it's lower, extend the test or treat retention as directional and decide on the primary metric alone.
- Check mood-tag accuracy on the catalog. If "Quiet" surfaces Fast & Furious, the test measures bad metadata, not the feature.
- Name the decision owner. The result is binding unless the test is shown to be broken (sample-ratio mismatch, instrumentation failure).

Findings and the ship / pivot / kill call will be recorded here at the day-90 readout.
