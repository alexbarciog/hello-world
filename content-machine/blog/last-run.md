# Last run: 2026-12-10 (blog task; fired ~06:30 UTC, 08:30 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world and in scope; `add_repo` is not
  exposed as a tool in this session, so `git pull origin main` was run (8a0e2bc, already up to date, on main).
  The lowercase "supabase" connector again reported a proxy tunnel failure at session start; the "Supabase"
  connector worked (a read-only count of today's posts returned 0 before publishing). Web search and WebFetch
  worked for search-returned URLs; two typed URLs (the 95-5 page and the 6sense report) needed a search first
  because the permission prompt was not answered, after which the search-returned links fetched normally.
- Drafts in progress: all four existing drafts still carry a `blocked:` line, so none was resumed. Unchanged.
- Keyword (PUBLISHED): linkedin intent signals (blog, linkedin-signals, explainer, informational, priority 2,
  difficulty medium). First page published today across all tasks (cap 7).
  "LinkedIn Intent Signals: Two Kinds, and How to Read Each"
  https://intentsly.com/blog/linkedin-intent-signals
- Research (all opened this run): six ranking vendor pages (productquant.dev, clearcue.ai, scaliq.ai,
  fjordgtm.com, prospectzero.com, connectsafely.ai), none with a sourced statistic; LinkedIn's own buyer-intent
  glossary page (the ten-row table of Buyer Intent signals with "Identity visible" / "Buyer profile visible"),
  LinkedIn's compare-plans page (Core US$119.99, Advanced US$159.99, stored copy of 9 December), LinkedIn's
  engage-prospects page, and three LinkedIn Sales Navigator community posts (the Buyer Intent vs Category Intent
  post of 30 June 2026, the Q3 2022 Buyer Intent announcement, the March 2024 alerts list). Outside statistics
  used, each linked in its paragraph: 6sense 2025 Buyer Experience Report via the Business Wire release (94%
  ranked preferred vendors before first contact, 80% won by the pre-contact favourite, 4,000+ buyers) and the
  LinkedIn B2B Institute 95-5 page. The "4 to 6x", "2 to 3x" and "240%" claims on ranking pages were dropped as
  unsourced. The LinkedIn Help article a108023 is robots-blocked and was not used. Brief at
  blog/briefs/linkedin-intent-signals.md.
  Angle: the phrase means two things (LinkedIn's Buyer Intent, which scores interest in YOU and shows no name
  for four of its ten signals; and public signals, which show interest in the CATEGORY and always name the
  person), with a reading rule per public signal, a "how many signals before you write" rule, and where
  Intentsly is the wrong choice (email-first teams, website-visit signals).
  Intentsly facts used: 14 qualified demos in 14 days, zero manual outreach, 4x reply rate, most leads from
  real-time signals (story); 12 signals worth chasing and 8 to ignore; 2 accounts, 30/30 a day, 15
  recommended; LinkedIn only; /try-ai with no account. No price. One fix during the truth pass: an early draft
  said "nobody was visiting our company page" at launch, which is not in the story, so it was replaced with the
  story's own framing (incumbents had the brand awareness, we had none).
- Gate: passed on the first run, no warnings: 3,231 words by the gate's count (tables inflate it; the body is
  closer to 2,500 words of prose), 9 H2, 6 FAQ, 11 internal links, 8 external links. blog_cloud.py sql printed
  "ready": true.
- Database: one insert, the generated blog/out/linkedin-intent-signals.sql (26,389 bytes, md5
  14c44c838989d85b5512a58ee2313fd3), run through the Supabase connector. Returned slug linkedin-intent-signals,
  status = published, published_at 2026-12-10 07:05:02 UTC. Verified afterwards with a read-only select: the
  stored content_md has the same length (21,253 chars) and md5 (544b7b0bea0765d69795da5e7dc498d9) as the draft
  body, word_count 3231, 4 secondary keywords. One honest note: when the SQL was transcribed into the connector
  call, two lines of the `on conflict ... do update set` clause (`article_type` and `author_name`) ended up in
  swapped order. The set of assignments is identical and the clause did not execute (the slug was new), so the
  stored row is exactly what the file specifies, but the statement text was not character-for-character the
  file's. No other writes.
- Queue: 15 `blog` keywords still queued (next by order: common room alternatives for startups, linkedin hashtag
  engagement leads, who viewed my competitor's linkedin post); 53 queued across all sections. No new keywords
  added (threshold is 5).
- Push: see the commit `blog: publish linkedin-intent-signals` on main. The push redeploys the site; the live
  page and sitemap were not fetched in this run (typed intentsly.com URLs need a permission approval here).
  Alex: open https://intentsly.com/blog/linkedin-intent-signals once to confirm it rendered.

## For the founder
- This article leans on the same 14-demos story as the pillar and the statistics page. One dated first-hand
  number about public signals specifically (for example, the share of booked meetings that came from a
  competitor-post comment vs a keyword post, across customers, with a month) would give the linkedin-signals
  cluster a figure nobody else has.
- proof.md rows whose status reads "verified: ..." (21% reply rate, 1,000 leads per agent, 2 to 4 meetings,
  Mike Ruiz quote) are still not loaded by scripts/gate.py because it requires the cell to equal "verified"
  exactly, so those numbers stay out of articles. Either split the phrasing note into a separate column or
  accept that they are unused.
- The four blocked solutions drafts still need the one-character fix in scripts/blog_gate.py `kw_in` (strip one
  trailing "s", not all of them).
- The LinkedIn Help article on Buyer Intent (linkedin.com/help/linkedin/answer/a108023) blocks fetching. If you
  can paste its text into brain/ (as a dated note), future Sales Navigator articles can cite the official help
  page instead of community posts.
