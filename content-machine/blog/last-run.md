# Last run: 2026-12-07 (blog task; fired ~06:40 UTC, 08:40 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world and in scope; `add_repo` is not
  exposed as a tool in this session, so `git pull origin main` was run (d258450, already up to date, on branch
  main). The lowercase "supabase" connector failed with a proxy tunnel error at session start; the "Supabase"
  connector connected and was used. Web search and WebFetch worked for pages that came from search results.
  LinkedIn Help pages (126090, 81340), LinkedIn's User Agreement and the Buyer Intent glossary page could not
  be opened (robots disallowed / permission needed), so LinkedIn-side facts come from the Microsoft Learn API
  docs and vendor pages, attributed as such.
- Drafts in progress: all four existing drafts carry a `blocked:` line (AI consulting, executive coaching,
  bookkeeping, startups outbound guide), so none was resumed. They still wait on the `kw_in` fix in
  scripts/blog_gate.py (strips every trailing "s"), which this task is not allowed to make.
- Keyword (PUBLISHED): export competitor linkedin company page followers (blog, linkedin-signals, how-to,
  commercial, priority 2, difficulty medium).
  "How to Export Competitor LinkedIn Company Page Followers"
  https://intentsly.com/blog/export-competitor-linkedin-company-page-followers
- Research: Evaboot (updated 9 Sep 2026), Leadsforge (6 Jul 2026), GTM Plays (updated 3 Nov 2026), ScrapeLi
  (20 Nov 2026), PhantomBuster support article (updated 8 Jul 2026) and audience guide (modified 22 Jun
  2026), Dripify help, Microsoft Learn Follower Statistics API, LinkedIn Sales Navigator filter list (stored
  copy), Apify community actor page, SalesRobot (5 Mar 2026), Search Engine Land, NatLawReview. Brief at
  blog/briefs/export-competitor-linkedin-company-page-followers.md. Every vendor price and cap in the article
  is dated 7 December 2026 and linked to the page it came from in the same paragraph or table row.
  Intentsly facts used: 14 qualified demos in 14 days, zero manual outreach, reply rate 4x previous cold
  campaigns (brain/stories/dogfooding-14-demos.md); competitor Page followers and engagers monitoring, ICP
  scoring, AI SDR sends LinkedIn connection requests and messages, export of leads and signals, 2 sender
  accounts, 30/30 daily caps with 15 recommended (product.md). No price, no Reddit/X claims.
  Note: the gate recognises only proof.md rows whose status cell is exactly `verified`; the rows for the 21%
  reply rate, ~1,000 leads/month and 2 to 4 meetings/week read `verified: say ...`, so the gate flagged 21%
  and those three figures were left out of the article rather than touching proof.md.
- Gate: first run failed on two items (meta_description 165 chars; 21% not recognised as verified proof),
  fixed in one pass. Second run passed: 2,393 words by the gate's count (2,408 after the final edits), 8 H2,
  6 FAQ, 7 internal links, 12 external links, no warnings. blog_cloud.py sql printed "ready": true.
- Database: one upsert, the generated blog/out/export-competitor-linkedin-company-page-followers.sql
  (22,000 bytes, md5 49ccb29ad2b2f59ba76cdcd3299617f7), run unchanged through the Supabase connector.
  Returned slug export-competitor-linkedin-company-page-followers, status = published, published_at
  2026-12-07 07:08:53 UTC. No other writes.
- Queue: 16 `blog` keywords still queued (61 across all sections; next blog: common room alternatives for
  startups). No new keywords added.
- Live check: NOT VERIFIED from this run (intentsly.com needs a WebFetch permission nobody is present to
  grant, and the shell cannot reach it through the proxy). The database row is published and the push went
  through, so the page should be at the URL above after the redeploy; please open it once.
- For the founder: (1) the four blocked drafts need the one-line `kw_in` fix in scripts/blog_gate.py, which
  these tasks may not touch; (2) if the 21% reply rate, ~1,000 leads/month and 2 to 4 meetings/week rows in
  brain/wiki/proof.md are meant to be usable, their status cell needs to read exactly `verified` (the
  phrasing note can move into the Claim cell), otherwise the gate rejects them every time; (3) a first-hand
  number on competitor-follower signals would make this article and the engager guides stronger, for example
  how many of Intentsly's booked meetings started from a competitor Page follow or engagement; (4) confirm
  the price so the corrections.md ban can be lifted.
