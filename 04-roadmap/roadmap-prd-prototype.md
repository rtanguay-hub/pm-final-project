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

**Mood-Based Entry Point (A4a, v1)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The Big Picture

**Vision:** A Mood-Driven Seeker who knows the feeling but not the title gets from "I want something quiet" to pressing play in under a minute.

**Press Release**

> StreamLine now asks one question when you open the app: *what are you in the mood for tonight?* Pick Quiet, and the home screen shows only slow, gentle titles. No *Fast & Furious* when you asked for a quiet French drama, and no wall of loud new releases. Every mood shows at least 8 matching titles, and one tap starts the one you want.
>
> In research, Seekers described typing a feeling into search, getting an action film back (UXR-07), scrolling a "loud and new" home screen they couldn't filter (UXR-09), and closing the app 20 minutes later without watching anything (UXR-01). The Mood-Based Entry Point replaces that loop with one tap. Power Users who already know what they want can skip it, and Spotlight stays where it is.

**Success Metrics**

| Metric | Type | Target |
|---|---|---|
| Month 1 retention for new cohorts exposed to mood discovery | Primary | 79% → 84% (+5 pts over Spotlight cohorts) on the 50% new-sign-up A/B; leading indicator search-to-play 34% → 41% |
| Power User sessions per week | Guardrail | Stays at or above 4.6× (from 4.8×); also Spotlight engagement at or above 18% |

### 2. The Details

**User Stories**

1. **As a** Mood-Driven Seeker opening the app at night, **I want** to pick how I want to feel before I see any titles, **so that** I don't have to scroll a "loud and new" home screen to find something that fits.
   - *Acceptance:* The mood picker shows before the home rail with 6 moods + Skip. One tap applies a mood. No typing is required.
2. **As a** Seeker who picked Quiet, **I want** the rail to show only quiet titles and never action films, **so that** I can trust the results and stop second-guessing.
   - *Acceptance:* Every card carries the chosen mood tag. Zero cards carry a tag that clashes with that mood (see Smart Behaviors). The rail shows at least 8 cards.
3. **As a** Seeker who picked the wrong mood, **I want** to switch moods without starting over, **so that** I'm still choosing a title, not back where I started.
   - *Acceptance:* "Change mood" is visible on the rail. Picking a new mood re-filters in place in under 1 second with no page reload. Play is one tap from any card.

**Screens to Build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Mood picker** | Greeting ("What are you in the mood for tonight?"); 6 mood buttons (Cozy, Tense, Quiet, Funny, Moving, Thrilling), each with a one-line description; "Skip, show me everything" link; theme toggle |
| 2 | **Feature core: Filtered home rail** | Header with the active mood chip; "Change mood" control (the 6 moods as inline chips); mood rail of 8+ title cards (poster block, title, year, mood tag chip such as "Quiet · Drama", Play button); Spotlight rail below, unchanged |
| 3 | **Success: Now playing** | Title and mood that led to the play; "Playing now" state; time from app open to play; "Back to my mood rail" button |

**Functional Requirements** (from Must Have)

1. **FR1:** The picker shows 6 moods + Skip before any title rail. Each mood is a single tap target at least 44×44 px.
2. **FR2:** After a pick, the mood rail shows only titles whose tags include that mood.
3. **FR3:** Titles carrying a tag on the mood's exclusion list are never shown. For example, Quiet excludes `action` and `high-intensity`, so *Fast & Furious* can never appear for Quiet.
4. **FR4:** Every mood returns at least 8 titles. If a mood falls short, see Smart Behaviors; the rail is never empty.
5. **FR5:** Each card has a Play button. One tap goes to the Now playing screen: 2 taps from app open to play (mood, then Play).
6. **FR6:** "Change mood" re-filters the rail in place in under 1 second, without returning to Screen 1.
7. **FR7:** The Spotlight rail renders below the mood rail with the same content and order as today, protecting the 4.6× and 18% guardrails.

**Smart Behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| User picks Quiet or Moving | Exclude every title tagged `action` or `high-intensity`, even if it also carries the mood tag |
| User picks Cozy | Exclude `horror` and `high-intensity` |
| A mood has fewer than 8 clean matches | Fill from the nearest mood (Quiet ↔ Moving, Cozy ↔ Funny, Tense ↔ Thrilling), still applying the original mood's exclusions; label the fill cards "Close match" |
| User taps Skip | Show the default home screen with no mood rail; Spotlight first, unchanged |
| User changes mood 3+ times without playing | Show a short hint at the top of the rail: "Not quite? Try Moving", pointing to the nearest mood |
| User returns from Now playing | Restore the same mood rail and scroll position |

**Technical Constraints (what not to build)**

- No external APIs, no AI model calls, no network requests. The catalog is a hard-coded array of about 40 titles with mood and exclusion tags.
- No login, accounts, cookies or saved profiles.
- State is `useState`-style in-memory only (vanilla JS equivalent in the single-file prototype). Nothing persists across reloads.
- Single self-contained HTML file: no frameworks, CDNs, fonts or images. Posters are colored blocks.
- No real video playback. "Now playing" is a confirmation state.

### 3. The Logistics

**Features Out** (from Won't Have)

- Mood-aware search and "Because you watched" rewrite (A4 full rollout, Next)
- AI "Why You'll Love This" reasons (A2, a separate Now item)
- Per-user ranking or "Your Spotlight" queue (A5, Later)
- Language, decade or runtime filters (A9, cut)
- Onboarding taste quiz, accounts or saved mood history

**Edge Cases**

- **Thin mood:** Fewer than 8 clean titles → fill from the nearest mood with a "Close match" label; never show an empty rail.
- **Conflicting tags:** A title tagged both `quiet` and `action` → the exclusion wins and the title is hidden. Safety over recall.
- **Safety / hallucination guard:** The rail shows only titles that exist in the catalog array, with their stored tags. No generated titles, descriptions or mood claims. A mood chip appears on a card only if that tag is in the data.
- **Skip by a Power User:** The default home screen and Spotlight are untouched, so the 4.6× guardrail isn't affected by the picker.
- **Rapid mood switching:** The last tap wins; the rail never shows a mix of two moods.

**Decision Log**

| Decision | Why it protects scope |
|---|---|
| Fixed list of 6 moods, no free-text mood input | Parsing "slow quiet French drama" is search work (A4 full rollout). Six one-tap moods fix UXR-09 this sprint with 2 engineers + 1 designer. |
| Filter the existing rail with tag rules, no personalized ranking | Ranking needs taste data that A4a is meant to collect (A5, Later). Rules are testable, predictable, and enforce the exclusions that keep *Fast & Furious* out. |

**Evals**

| # | Eval | Target |
|---|---|---|
| 1 | **Mood accuracy:** share of cards on each mood rail that carry the chosen mood tag and zero excluded tags, across all 6 moods | 100% (fail the build on any miss) |
| 2 | **Time-on-task:** test participants (Seekers) go from app open to Play | Median under 60 s, ≤ 3 taps (vs. the 20-minute walk-out in UXR-01) |
| 3 | **Safety trigger:** clashing titles shown, e.g. any `action` title on Quiet or Moving, or any title not in the catalog | 0 occurrences in 100 scripted mood picks |

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single-file clickable prototype showing a Seeker going from mood picker to a filtered rail (with exclusions, so Quiet never shows *Fast & Furious*) to Now playing in 2 taps, with Skip and Spotlight kept for Power Users.
