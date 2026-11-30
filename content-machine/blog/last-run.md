# Last run: 2026-11-30 (learn task; fired ~19:00 UTC, 21:00 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world on local `main`; `add_repo` is not
  exposed as a tool in this session, so the existing clone was used and `git pull origin main` brought it to
  df7f678. Supabase: the lowercase "supabase" connector failed with a proxy tunnel error at session start; the
  "Supabase" connector connected and was used. Web search worked; pages were opened through the web-fetch agent
  (no direct WebFetch tool). One fetch of hunter.io failed on a provenance check because the URL came from memory;
  after a web search returned the same URL it opened normally.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (two solutions pages and the
  startups outbound guide), so none was resumed.
- Keyword (published): what is a prospect list in sales (learn, fundamentals cluster, lesson type, informational,
  priority 3, difficulty medium). First keyword tried. blog_gate.py failed once (meta description 162 chars, no H2
  with the keyword, opening paragraph 95 words, title within 0.75 similarity of the social-listening lesson) and
  passed on the second run; blog_cloud.py sql printed "ready": true on its first and only run, no warnings.
  "What Is a Prospect List in Sales? Columns, Size and Refresh"
  https://intentsly.com/learn/what-is-a-prospect-list-in-sales
- Database: one upsert, the generated blog/out/what-is-a-prospect-list-in-sales.sql (17,492 bytes, md5
  74007256290e6ef72c0e3bffc467a57e), pasted whole into the Supabase connector. Returned slug
  what-is-a-prospect-list-in-sales, status = published, published_at 2026-11-30 19:27:39 UTC. No other writes.
- Gate: 2,166 words by the gate's count including table cells (about 1,900 in prose with FAQ, about 1,580 without),
  9 H2, 6 FAQ (52 to 66 words each), 8 internal links (/features/linkedin-signals, /case-studies,
  /guides/build-b2b-prospect-list, /learn/what-is-sales-prospecting, /learn/what-is-an-ideal-customer-profile,
  /learn/what-is-a-buying-signal, /learn, /signal-playbook), 2 external source links (Hunter's State of Cold Email
  2025, BLS Employee Tenure in 2026 release), NOTE and TIP callouts, a nine-column template table, a three-way
  comparison table, a three-step "this week" list.
- Angle: the ranking pages (Cognism, Yesware, SalesIntel, Evaboot, Saleshandy, Tamtam and Empiraa glossaries) are
  contact-data vendors that define the list as "a database of potential customers" and route to their product. This
  page defines the list by its unit (a named person plus a reason to contact them now, with a last-checked date),
  gives nine columns with a sort order, sets a list-size rule from Hunter's 11-million-email data (5.8% replies at 50
  or fewer recipients vs 2.1% at 1,000+), a refresh rule from the BLS tenure release (20.6% of workers with a year or
  less of tenure), and puts prospect list, lead list and target account list in one table.
  Intentsly facts used: the story file (14 qualified demos in 14 days, zero manual outreach, 4x reply rate, most leads
  from real-time signals), the verified proof rows (30/30 daily caps with 15 recommended, 12 signals and 8 to ignore)
  and product.md features (keyword posts, post engagement on competitor posts, scoring). No price stated.
- Queue: 9 `learn` keywords still queued (discovery call, account-based marketing, sales pipeline, lead in sales,
  hot lead, cold lead, lead response time, job change signal, intent scoring), so no new keywords were added.
- For the founder: (1) the per-agent and reply-rate proof rows were not needed here, but a real number on how many
  signals a typical agent surfaces per week would let the next lessons quantify the "reason column"; (2) a short
  story about one customer's list before and after Intentsly (even anonymised) would give the lead/hot lead/cold lead
  lessons a first-hand example instead of a labelled hypothetical; (3) confirm whether the Signal Playbook includes a
  LinkedIn search string per signal, since the pages currently say "LinkedIn trigger and a script" per product.md.
- Post-push check (4 minutes after the push, 19:32 UTC): NOT VERIFIED. The web-fetch agent's requests for
  https://intentsly.com/sitemap.xml and https://intentsly.com/learn/what-is-a-prospect-list-in-sales were held
  behind a fetch-permission prompt that nobody was present to answer (two attempts), and curl from the workspace
  cannot reach intentsly.com (proxy allowlist, 403). The database row is status = published and the push landed on
  main as 0a6d012, so the page should be live once the deploy finished; please open the URL to confirm. This is the
  second run in a row blocked on the same prompt: approving fetches of intentsly.com once would fix it for future runs.
