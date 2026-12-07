# GTM Launch Plan — Pre-Sign-off Review (Mood-Based Search)

> Working notes, not the Deliverable 6 file. `gtm-and-dashboard.md` is still the template to fill in.
> Status: **Plan committed as written.** Author decisions recorded below; remaining review items deferred.

## Plan (as submitted for review)

- **Scenario:** StreamLine (B2C)
- **Feature:** Mood-Based Search
- **Goal:** Engagement. Helps users find and enjoy content that matches their mood. Today's search, discovery, and recommendation features don't support searching by mood, and sometimes suggest titles that clash with the user's mood.
- **Audience:** Mood seekers: customers looking for content based on how they feel.
- **Launch tier:** M, targeted. Aimed at customers who search by mood today but don't engage with the content they find.
- **Channels:**
  1. Owned: emails introducing the feature to existing users
  2. Paid: micro-paid content creators who mention the new search feature
  3. Owned: _[channel 3 — TBD]_
- **Enablement & assets:** Launch email, copy for content creators, and possibly some B-roll.
- **Ownership:** PM owns the plan and metrics. Marketing owns the email, creator copy, and B-roll.
- **Timeline:** Week 1, emails to existing customers. Week 2, content creators.
- **Success metrics:**
  - Searches ending in a play: 34% → 39%
  - Time watched: 19 → 21 min (+10%)
  - **Bad signal:** people use the feature but plays don't change

---

## Author decisions after review

| Review item | Decision | Rationale |
|---|---|---|
| Cut paid creators or move them to a separate acquisition test | **Kept as a channel** | Author disagrees; creators remain part of the launch mix. |
| Add a revenue/ARR line to justify Tier M | **Dropped** | ARR impact is expected long term but isn't measurable within the 90-day window. The tier is justified by engagement only. |
| All other items (below) | **Deferred** | Not addressed before this commit; revisit before GA. |

---

## Review summary

**Verdict at review: not ready for sign-off.** The goal and audience fit together well. The open issues are channel fit, an empty Channel 3, ownership gaps, and how the metrics are worded.

1. **Audience follows from the goal.** It's defined by behavior (mood searches that don't end in a play), which makes it an engagement audience. Still needed: a definition analytics can pull, the segment size, and a holdout.
2. **Tier.** Tier M is plausible for a targeted segment of existing users once reach is stated. *(ARR line dropped per author decision.)*
3. **Channels.**
   - **Email:** reaches existing users but arrives after the moment of need. Send it only to the segment, triggered by behavior, with a deep link into mood search.
   - **Creators:** reach mostly non-users, so their effect is hard to tie to segment metrics, and starting in week 2 mixes their results with the email cohort's. *(Kept per author decision. Consider a tracked link so creator-driven users can be separated in the readout.)*
   - **Channel 3:** empty. Recommended: **in-product**. Show a mood prompt when a search query matches a mood term, add a mood entry point to the search empty state, and show a one-time tooltip.
4. **Ownership & gaps.** "Marketing" isn't a named owner. Activities with no owner: segment build/holdout (analytics), in-product entry points (design/eng), creator sourcing and contracts, creator disclosure/legal review, support FAQ. Still undecided: creator budget, a yes/no on B-roll, and real dates (creator contracts usually take 2–4 weeks, so a week-2 creator push needs contracts already signed).
5. **Metrics.**
   - 34% → 39% is **+5 percentage points (~15% relative)**, not "+5%." State it as points.
   - Time watched needs a unit (per active user per week?) and a population (the segment).
   - Measure against a holdout. Add a guardrail so overall search-to-play and recommendation-rail plays don't fall more than 1 pt.
   - The bad signal needs a threshold, a date, and an action, for example:
     - **Relevance failure (day 7):** feature adoption ≥ X% but mood-search-to-play ≤ 34% → hold creator spend and fix ranking.
     - **Mood mismatch (day 7):** more than 25% of plays from mood search end within 3 minutes → review the mood categories that are failing.
     - **Discovery failure (day 7):** adoption below X/2% → fix in-product placement first.

---

## Open checklist (deferred)

- [ ] Fill Channel 3 (recommended: in-product)
- [ ] Define the segment in a way analytics can pull, with size and a 10% holdout
- [ ] Write the primary metric as "+5 pts"; give time watched a unit and a population
- [ ] Add thresholds, dates, and actions to the bad signal
- [ ] Put a named owner on every activity, including creator contracts and legal review
- [ ] Lock dates, the creator budget, and a yes/no on B-roll
- [ ] Add tracked links for creator traffic so it can be separated from the email cohort
