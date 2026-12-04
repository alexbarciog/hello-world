# Last run: 2026-12-04 (learn task; fired ~19:05 UTC, 21:05 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world and in scope; `add_repo` is not
  exposed as a tool in this session, so `git pull origin main` was run (ac63119, already up to date, on branch
  main). The lowercase "supabase" connector failed with a proxy tunnel error at session start; the "Supabase"
  connector connected and was used. Web search and WebFetch worked for every page opened.
- Drafts in progress: all four existing drafts carry a `blocked:` line (AI consulting, executive coaching,
  bookkeeping, startups outbound guide), so none was resumed.
- Keyword (PUBLISHED): what is account-based marketing (learn, fundamentals, lesson, informational,
  priority 3, difficulty high).
  "What Is Account-Based Marketing (ABM)? Tiers, Cost and Fit"
  https://intentsly.com/learn/what-is-account-based-marketing
- Research: Salesforce ABM guide (updated 2026-10-02; its ROI figures carry no source, so none were used),
  Wikipedia, TechTarget (Essex, 2023), LinkedIn Marketing Solutions glossary, Ahrefs beginner's guide,
  MarTech small-team guide. Brief at blog/briefs/what-is-account-based-marketing.md. Figures used: the 2022
  Momentum ITSMA / ABM Leadership Alliance survey (28% of budgets, 77% revenue growth) via TechTarget;
  Gartner's 10-to-15-account pilot via TechTarget; tier sizes and tool costs via Ahrefs; one-to-few as the
  small-team tier via MarTech; Bev Burgess / 2003 / ITSMA via Wikipedia. Every figure links to the page it
  came from in the same paragraph or table row.
- Gate: passed first time (blog_gate: 2,370 words by its count, 9 H2, 6 FAQ, 11 internal links, 6 external
  links, no warnings). One truth-pass edit after that (one-to-one tier size changed from "5 to 10, often
  fewer" to "1 to 10 at a time" with both sources named). blog_cloud.py sql printed "ready": true (2,372
  words). Title similarity to the account-based-prospecting lesson checked at 0.707 (limit 0.75).
- Database: one upsert, the generated blog/out/what-is-account-based-marketing.sql (21,310 bytes, md5
  8faefb6d14ab930a4356d563bcd3b80f), pasted whole into the Supabase connector. Returned slug
  what-is-account-based-marketing, status = published, published_at 2026-12-04 19:22:06 UTC. No other writes.
- Page shape (per page-write.md /learn): summary box, bold one-sentence definition, "in plain terms",
  "Why does it matter" with a labelled hypothetical (Ledgerline, credit unions), three-tier table with a
  source column, NOTE on Burgess's five types, ABM vs ABP vs ABS vs inbound vs lead-based table, cost and
  who should not do it, four-stage loop as steps, one contextual Intentsly sentence at the signal step,
  first-hand note from the 14-demos story with its limits stated, "this week" three actions, TIP, related
  lessons (account-based prospecting, ICP, intent data), Learn index, FAQ x6. CTA: /signal-playbook.
  Intentsly facts used: 14 qualified demos in 14 days (verified), keyword-post and competitor-engagement
  monitoring with ICP scoring (product.md), 12 signals / 8 to ignore (verified). No price stated.
- Keywords: 5 `learn` keywords still queued (what is a sales pipeline, what is a lead in sales, what is a hot
  lead in sales, what is a cold lead in sales, what is intent scoring in b2b sales). Not fewer than 5, so no
  new keywords were added this run.
- Live check: NOT COMPLETED. Pushed at 19:22:53 UTC (3024ca4). Four minutes later WebFetch refused both
  https://intentsly.com/learn/what-is-account-based-marketing and https://intentsly.com/sitemap.xml with a
  URL-provenance approval that nobody was present to grant, curl from the shell was blocked by the proxy
  allowlist (403), and no GitHub Actions run or deployment is attached to the commit. The database row is
  published and the push landed, so the page should be live once the site redeploys; Alex should open the
  URL once to confirm.

## For Alex
- The three "...business" solutions drafts (bookkeeping, AI consulting, executive coaching) are still
  blocked by the gate's kw_in stripping every trailing "s" from "business". A one-character fix in
  scripts/blog_gate.py (strip one "s", not all) would release all three; this task is not allowed to edit
  scripts/.
- The learn queue is down to 5. Next learn run that publishes will drop it to 4 and trigger a keyword
  top-up per skills/blog-keywords.md; if there are terms you want covered, add them to blog/keywords.json
  with section "learn" and type "lesson".
- First-hand material would lift these lessons: any customer who runs a named-account list alongside
  Intentsly signals, or your own view on whether Intentsly customers should keep a target account list.
