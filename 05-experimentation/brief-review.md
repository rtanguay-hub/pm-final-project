# A/B Experiment Brief — Pre-Launch Review (Mood-Based Entry Point)

> Working notes, not the Deliverable 5 file. `experimentation-plan.md` is still the template to fill in.
> Status: **Not ready to launch.** Unresolved; to revisit.

## Original brief (as submitted for review)

- **Scenario:** StreamLine (B2C)
- **Hypothesis:** I believe Mood-Based Entry Point (6 moods filtering the existing rail; fits one sprint; tests the +5 pt Month 1 retention bet) for The Mood-Driven Seeker (an engaged subscriber who knows the feeling they want from tonight's viewing but rarely knows a specific title) will result in search-to-play conversion of 38% or higher and Month 1 retention up 3 pts or more vs holdout, with both guardrails held, measured by a +5 pts change in Month 1 retention for new cohorts exposed to mood discovery (North-star 79% → 84%, +5 pts over Spotlight cohorts), within 90 days. We will protect Power User sessions per week.
- **Baseline:** Searches ending in a play fell 7 pts (41% → 34%). Supporting research: UXR-07 (a search for "slow quiet French drama" returns Fast & Furious), UXR-01 (users close the app after 20 minutes without watching).
- **MDE:** +5 pts · **Sample/arm:** 1,543 · **Split:** 50/50 · **Significance:** p < 0.05
- **Control:** User searches, gets bad results (UXR-07). They browse a "loud and new" home screen with no mood filter (UXR-09), get sequel recommendations in "Because you watched" (UXR-02), and close the app after 20 minutes (UXR-01).
- **Variant:** A filtered home rail with a header showing the active mood chip, a "Change mood" control (6 inline mood chips), and a mood rail of 8+ title cards (poster, title, year, mood tag chip, Play button). Spotlight rail below, unchanged.

---

## Verdict

**Not ready to launch.** The idea is sound. The brief has four structural problems:

1. **The sample size was calculated from the wrong baseline.** 1,543 per arm matches search-to-play going from 41% to 46%. But 41% is the old rate. Today's rate is 34%, and the actual decision metric is retention.
2. **The primary metric measures a surface the variant doesn't change.** The variant changes the home screen, not search.
3. **The people the hypothesis is about differ from the people the metric counts.** The persona is "engaged subscribers," but the metric is "new cohorts."
4. **Each threshold uses a different number.** Success is +3 pts, the MDE is +5 pts, and the North-star is +5 pts measured against Spotlight cohorts rather than the holdout.

## 1. Is the variant one change?

**No. It bundles at least five changes:**

| # | Change | Why it breaks attribution |
|---|---|---|
| a | **Mood chips** (filter by 6 moods) | This is the change being tested. |
| b | **New mood rail** with its own title selection and ranking | A good rail could win without anyone using the chips, because it shows better titles. |
| c | **Mood tag chips on cards** ("Quiet · Drama") | New labels on titles can raise clicks even if no one uses the filter. |
| d | **Play button on every card** | **Biggest problem.** One-tap play raises play rate regardless of mood filtering. |
| e | **Spotlight rail moves down** | Not really "held constant." Its engagement will drop, which affects play metrics and the retention comparison. |

**Fixes:**
- Remove the Play button from cards in the variant, or add it to control's rails too (cleaner).
- Fill the mood rail using control's ranking model, filtered by mood tag, so the only difference is the filter.
- Report Spotlight engagement as a guardrail.
- Optional third arm: mood rail at a fixed default mood, no chips. This isolates whether the chips matter. Skip it if traffic can't support three arms.

## 2. Does the primary metric measure the moment of misery?

**No.** The pain point is *"browsed for 20 minutes, closed the app without watching"* (UXR-01). Search-to-play misses it:

- **The variant doesn't touch search.** Users who pick a mood from home never search, so they never enter the metric.
- **Selection effects can push it the wrong way.** If mood chips take away the easy searches, the remaining searches are the hard cases, so search-to-play could fall while the feature works (or rise for unrelated reasons).
- **Month 1 retention is the business outcome, not the misery.** It lags 30 days and has many causes.

**Recommended primary metric:** **Qualified-play rate per browse session.** This is the % of home-screen sessions that lead to a play of ≥10 minutes within the session, for users randomized at the user level and counted once they reach the home screen.

Diagnostics:
- Median time from opening the home screen to the first qualified play.
- % of sessions that end with no play after ≥5 minutes of browsing (the "gave up" rate).

Keep Month 1 retention as the **business confirmation metric**, powered on its own. Move search-to-play to the guardrails.

**Population fix:** pick one.
- **New subscribers**, so Month 0→1 retention applies. Change the persona to "new subscriber who chooses by feeling."
- **Existing engaged subscribers.** Then use 30-day churn or viewing days/week instead of Month 0→1 retention.

## 3. Primary vs. guardrail

- **Two primaries joined by AND** (search-to-play ≥38% AND retention +3). Requiring both lowers the real chance of detecting a true effect, possibly below 50%.
- **Retention appears three times with three jobs:** hypothesis outcome (+3 vs holdout), measure (+5 pts), and North-star (79→84 vs *historical* Spotlight cohorts). The historical comparison shouldn't drive the decision.
- **"Both guardrails held," but only one is named**, with no threshold.

**Proposed metric structure:**

| Role | Metric | Rule |
|---|---|---|
| Primary | Qualified-play rate per browse session | Two-sided test at p < 0.05 |
| Business confirmation | Month 1 retention (one defined population) | Must not be worse; directional lift reported |
| Guardrail 1 | Power User sessions/week | Must not drop by more than 3% relative (one-sided non-inferiority, α = 0.05) |
| Guardrail 2 | Search-to-play rate | Must not drop by more than 2 pts |
| Guardrail 3 | Spotlight rail plays per user | Must not drop by more than 10% relative |
| Guardrail 4 | Total viewing hours per user | Must not drop by more than 2% relative |
| Health | Sample-ratio-mismatch check, home-screen load time, crash rate | Standard |

## 4. Sample size and duration

Two-sided test at α = 0.05, 80% power:

| Scenario | Baseline → Target | n per arm needed |
|---|---|---|
| **What 1,543 actually matches** | Search-to-play 41% → 46% | **~1,540** |
| Search-to-play from the **current** baseline | 34% → 39% | ~1,450 |
| Search-to-play to the success bar | 34% → 38% | ~2,250 |
| Retention at the MDE | 79% → 84% | ~950 |
| **Retention at the success bar** | 79% → 82% | **~2,750** |

- At 1,543 per arm there's **about 55% power** to detect the +3-pt retention lift you'd ship on. Close to a coin flip.
- Powering for +5 but shipping at +3 contradicts itself. If +3 is worth shipping, power for +3: **~2,750 per arm (5,500 total)**.
- **Duration:** Month 1 retention takes 30 days to mature. To finish in 90 days, enrollment closes by about day 55 (30 days maturation + ~5 days analysis), which needs about **100 eligible new subscribers per day**. Below that, retention won't reach significance in 90 days: run longer, or treat retention as directional and decide on the primary.
- **Novelty effect:** read the primary for week 1 and weeks 2–4 separately; decide on weeks 2+.
- **Open item:** confirm daily eligible traffic.

## 5. Shipping criteria: rewritten decision rule

**Current wording leaves open:** point estimate vs. significance, holdout vs. Spotlight cohorts, which guardrails at what thresholds, and what to do with a mixed result.

**Rewrite (pre-register before launch):**

> **Population:** New subscribers in their first 30 days, randomized 50/50 at the user level, counted once they first reach the home screen. Target: 2,750 per arm. Enrollment closes on day 55; readout on day 90.
>
> **SHIP** if all hold:
> 1. Qualified-play rate per browse session is higher in the variant, at p < 0.05 two-sided, with a lift of ≥ +3 pts, measured on weeks 2+ of each user's time in the test.
> 2. Month 1 retention lift vs holdout is ≥ 0 (point estimate), and its 95% CI excludes a loss of more than 1 pt.
> 3. Every guardrail passes its non-inferiority bound (section 3 table).
>
> **ITERATE** (don't ship; redesign and retest) if:
> - The primary wins but retention's CI includes a loss of more than 1 pt, **or**
> - The primary wins but Spotlight plays fall more than 10% (engagement moved between rails rather than added).
>
> **KILL** if any:
> - The primary is flat or negative (p ≥ 0.05, or lift < +1 pt) at full sample.
> - Any guardrail breaks its bound at full sample.
> - Power User sessions/week drop by more than 5% relative at any interim check (early stop).
>
> **No peeking:** primary checked once at full sample; the only early stop is the guardrail check above.
>
> **Decision owner:** _____. The result is binding unless the data shows the test was broken (sample-ratio mismatch, instrumentation failure).

---

## Pre-launch checklist

- [ ] Remove the card Play button, or give control the same button
- [ ] Fill the mood rail from control's ranking model, filtered by mood tag
- [ ] Choose one population: new subscribers or engaged existing subscribers
- [ ] Make qualified-play rate per browse session the primary; move search-to-play to guardrails
- [ ] Name a second guardrail and give every guardrail a numeric threshold
- [ ] Redo the power calculation at ~2,750 per arm; confirm ≥100 eligible new subscribers/day
- [ ] Use a single retention target (+3 vs holdout); drop the +5 / Spotlight-cohort framing from the decision rule
- [ ] Check mood-tag accuracy on the catalog first (if "Quiet" surfaces Fast & Furious, the test measures bad metadata)
