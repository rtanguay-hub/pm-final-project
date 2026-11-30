# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: **Spotlight** · Persona: **the Mood-Driven Seeker** · Primary metric: **Month 1 retention 79% → 84%** · Guardrail: **Power User sessions/week ≥ 4.6×** (also Spotlight engagement ≥ 18%) · Team: 2 engineers + 1 designer · 3-week sprint (Nov 30 – Dec 18, 2026)._

Scoring rule: Value 4–5 = high, Effort 1–2 = low. High value + low effort = **Quick Win**; high value + high effort = **Major Project**; low value + low effort = **Fill-In**; low value + high effort = **Time Sinker**. A4 is split into a v1 (A4a, Now) and its full rollout (A4, Next).

### Scoring

| ID | Feature | Value (1 to 5) | Effort (1 to 5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A4a | Mood-Based Entry Point (v1) | 5 | 3 | Major Project | 70 Core | Now | Goes straight at the moment of misery: no way to filter a "loud and new" home screen by mood (UXR-09); 6 moods filtering the existing rail fits one sprint and tests the +5 pt Month 1 retention bet. |
| A4 | Mood-Based Entry Point (full rollout) | 5 | 5 | Major Project | 70 Core | Next | Takes mood beyond the home rail to search and "Because you watched", so "slow quiet French drama" stops returning *Fast & Furious* (UXR-07, UXR-02); too big for one sprint. |
| A2 | "Why You'll Love This" Label | 4 | 2 | Quick Win | 70 Core | Now | Cuts the 20-minute decision paralysis that ends in no play (UXR-01) by telling the Seeker why a title fits; one line on existing cards, no change to Power User flows. |
| A5 | Personalized Spotlight Queue | 4 | 4 | Major Project | 70 Core | Later | Extends Spotlight (63% → 79% retention already) into a per-taste list, but depends on mood signals A4a hasn't collected yet; parked until A4a data exists, and must hold Spotlight engagement ≥ 18%. |
| A7 | Curator Profiles | 4 | 4 | Major Project | 10 Explore | Later | Unproven bet that human taste translates feelings into titles better than the algorithm; could also deepen Power User sessions, but needs editorial staffing we don't have this quarter. |
| A6 | Spotlight Digest Email | 3 | 2 | Fill-In | 20 Adjacent | Later | Weekly email lives outside the in-app moment where the Seeker gives up; better once A4a/A5 give us mood-matched picks to send. |
| A1 | Spotlight Curated Rail | 3 | 1 | Fill-In | 70 Core | Cut | Spotlight already gives Power Users curated content, so a second hand-picked rail adds little and does nothing for the Seeker turning a mood into a title. |
| A3 | Hidden Gem Badge | 2 | 1 | Fill-In | 70 Core | Cut | A quality badge doesn't answer "what fits my mood tonight" and adds noise to a home screen Seekers already call "loud and new" (UXR-09). |
| A9 | Advanced Filter Engine | 3 | 3 | Time Sinker | 70 Core | Cut | Decade/language/runtime filters are a Power User tool; the Seeker knows a feeling, not attributes, and A4 covers the filtering infrastructure. |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Solves connectivity, not discovery; no link to Month 1 retention for Seekers who never find a title to download. |
| A8 | Watch Party (Spotlight) | 2 | 5 | Time Sinker | 10 Explore | Cut | Sync playback + chat is the heaviest build on the list and solves social viewing, not "what do I feel like watching". |

### Now

_Sized to this cycle: 1 major project (first shippable version) + 1 quick win, both aimed at Month 1 retention._

| ID | Feature | What ships | When it's done |
|---|---|---|---|
| A4a | Mood-Based Entry Point (v1) | A mood picker on login (6 moods, e.g. Cozy, Tense, Quiet, Funny, Moving, Thrilling, plus "Skip") that filters the existing home rail using genre/tag metadata. Behind a feature flag, A/B tested on 50% of new sign-ups. Designer owns the picker (wk 1); 1 engineer full sprint, 2nd engineer joins in wk 3. | **Dec 18 (end of wk 3):** live for the 50% new-cohort test, with Month 1 retention, search-to-play, and Power User sessions/week + Spotlight engagement guardrail dashboards reporting. |
| A2 | "Why You'll Love This" Label | One-line AI reason on Spotlight and home-rail title cards (hover on web/TV focus, long-press on mobile), generated from the viewer's recent watches and title tags; template fallback if no reason scores high enough. 1 engineer, wks 1–2. | **Dec 11 (end of wk 2):** shipped to the test cohort, label-view → play rate tracked; engineer moves to A4a for wk 3. |

### Next

_Next 1–2 cycles. Scoping started; one line each._

- **A4 · Mood-Based Entry Point (full rollout):** extend mood to search ("slow quiet French drama") and the "Because you watched" row, and roll out to 100% if A4a clears the 30-day guardrail checkpoint.

### Later

_10% explore bets plus the rest of the backlog. Fill-Ins are distractions this quarter._

- **A7 · Curator Profiles (10 Explore):** Seekers who follow a curator find a mood-matched title faster than with the algorithm alone. _Request from: Editorial team, backed by Power User feedback on curated content._
- **A5 · Personalized Spotlight Queue:** new Seekers land on a "Your Spotlight" list built from their A4a mood picks, lifting Month 1 retention while Spotlight engagement holds ≥ 18%. _Request from: Personalization / data science team, as a follow-on to Spotlight._
- **A6 · Spotlight Digest Email:** lapsed new subscribers come back in Month 1 through 3 mood-matched picks a week. _Request from: Lifecycle / CRM marketing._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A9 | Advanced Filter Engine | Time Sinker. Attribute filters (decade, language, runtime) serve Power Users who already know what they want; the Seeker knows a feeling. A4 builds the filtering infrastructure we actually need. |
| A10 | Offline Download | Time Sinker. Solves connectivity, not discovery, and needs DRM/licensing work with no path to Month 1 retention. |
| A1 | Spotlight Curated Rail | Fill-In, but a no this quarter. Spotlight already covers curated content for Power Users, so the guardrail is protected without it, and it doesn't help Seekers go from a mood to a title. Revisit only if Power User sessions drop toward 4.6×. |
| A3 | Hidden Gem Badge | Fill-In, but a no this quarter. Doesn't answer "what fits my mood tonight" and adds another badge to a home screen Seekers already find "loud and new" (UXR-09). |
| A8 | Watch Party (Spotlight) | Time Sinker. Heaviest build on the list (sync playback + chat), would take the whole team for the cycle, and solves social viewing, not mood discovery. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0** (A4a = 70 Core, A2 = 70 Core). Both slots go to the core discovery experience because that's where Month 1 retention moves and the team only has room for two items. No 20 Adjacent item scored high enough to earn a slot, and the only high-value 10 Explore bet (A7, Value 4) is too big to take the second slot alongside A4a.

Whole backlog for reference (11 scoring rows): 7 Core (64%) / 2 Adjacent (18%) / 2 Explore (18%). The 20 and 10 buckets live in Later and Cut this quarter.

_AI-assisted draft: scores, dates, and request sources need PM and team review before committing the roadmap._

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
