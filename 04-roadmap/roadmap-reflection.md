# Roadmap, PRD & Prototype (Module 4): Reflection

> Companion to `04-roadmap/roadmap-prd-prototype.md` and `04-roadmap/roadmap.html`.

## Your strategic anchors
- **Persona (M2), who are you solving for?:** The Mood-Driven Seeker: an engaged subscriber who knows the feeling they want from tonight's viewing but rarely knows a specific title.
- **Primary success metric (M3):** Month 1 retention for new cohorts exposed to mood discovery. 79% → 84% (+5 pts over Spotlight cohorts). Retention is the business outcome. Mo. 0→1 is where cohorts lose the most users (Full Library cohorts lost 32–37%), and discovery improvements have already moved it (Spotlight: 63% → 79%).
- **Leading indicator (M3):** Content searched then played, 34% → 41% (back to the level of 6 months ago). It's the first number that should move if mood matching works, well before Month 1 retention can be read.
- **Moment of misery (M2), the specific friction blocking the goal:** They type "slow quiet French drama" into search and get a Fast & Furious film (UXR-07). Giving up on search, they browse a home screen that is "loud and new" with no way to filter by mood (UXR-09), and the "Because you watched" row offers three more action sequels because they watched one (UXR-02). Twenty minutes later they close the app without watching anything (UXR-01).
- **Guardrail metric (M3), what must not drop or break:** Power User sessions per week. Stays at or above 4.6× (no drop of more than 5% from 4.8×). Power Users are 22% of the base at the highest LTV ($14.20), so mood discovery must not crowd out the curated content they rely on. Also watch Spotlight engagement (at or above 18%), since Spotlight already cuts Wanderer churn by 22 pts.

## Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):**
  - **A2: "Why You'll Love This" Label.** AI reason a title matches taste, on hover, cuts decision paralysis.
  - **A4: Mood-Based Entry Point.** Pick a mood on login to filter the rail.
  - **A5: Personalized Spotlight Queue.** AI "Your Spotlight" list per taste profile.

  I chose these because they all center on people's moods and tastes, which is exactly where the Seeker gets stuck. In the final roadmap, A4 is split in two so it fits a 3-week sprint: a v1 (A4a, Now) and the full rollout (A4, Next). A5 moved to Later because it depends on the mood data A4a has to collect first.

## Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):**
  - **A1 Spotlight Curated Rail: Later → Cut** (score unchanged: Value 3 / Effort 1, Fill-In). Spotlight already gives Power Users curated content, so the guardrail is protected without a second hand-picked rail, and it doesn't help Seekers get from a mood to a title.
  - **A3 Hidden Gem Badge: Later → Cut** (score unchanged: Value 2 / Effort 1, Fill-In). A quality badge doesn't answer "what fits my mood tonight" and adds clutter to a home screen Seekers already call "loud and new" (UXR-09).
  - **A5 Personalized Spotlight Queue: Next → Later** (score unchanged: Value 4 / Effort 4, Major Project). It needs mood signals A4a hasn't collected yet. Moving it also keeps Next smaller than Later after the two cuts.
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** No
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** No

## Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:**
  - **Major Project: A4a Mood-Based Entry Point (v1).** Mood picker on login (6 moods + Skip) filtering the existing home rail by genre/tag metadata. Feature-flagged A/B on 50% of new sign-ups. Designer owns the picker in wk 1; 1 engineer full sprint, 2nd engineer joins wk 3. Done Dec 18.
  - **Quick Win: A2 "Why You'll Love This" Label.** One-line AI reason on Spotlight and home-rail cards (hover on web, focus on TV, long-press on mobile) built from recent watches and title tags, with a template fallback. 1 engineer, wks 1–2. Done Dec 11.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** The Now lane is **100 / 0 / 0 (Core / Adjacent / Explore)** on purpose, because A4a and A2 are both Core. The team only has room for two items this cycle, and core discovery is where Month 1 retention moves. The 20 and 10 bets wait in Later: A6 (20 Adjacent) and A7 (10 Explore). Across the full backlog the split is 64 / 18 / 18.
- **What I cut, and the "no" I'm protecting the scope from:** I cut A1, A3, A8, A9, and A10. The "no" protects the sprint from anything that doesn't help a Seeker turn a mood into a title: extra curation and badges (A1, A3), attribute filters for Power Users (A9), and heavy builds unrelated to discovery (A8 Watch Party, A10 Offline Download).
- **My Later backlog: explore bets and requests I'm parking, and where each came from:**
  - **A7 Curator Profiles (10 Explore):** from the Editorial team, backed by Power User feedback on curated content.
  - **A5 Personalized Spotlight Queue:** from the Personalization / data science team, as a follow-on to Spotlight.
  - **A6 Spotlight Digest Email (20 Adjacent):** from Lifecycle / CRM marketing.
