# Last run: 2026-11-30 (solutions task; fired ~13:30 UTC, 15:30 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world on local `main`; `add_repo` is not
  exposed as a tool in this session, so the existing clone was used and `git pull origin main` brought it to
  56ebbfa. Supabase: the lowercase "supabase" connector failed with a proxy tunnel error at session start; the
  "Supabase" connector connected and was used. Web search worked; pages were opened through the web-fetch agent
  (no direct WebFetch tool). Two data pages (lightcast.io, reveliolabs.com) could not be opened in this run, so
  the statistics the sibling fractional pages took from them were not reused.
  Before this run: 1 page published on 30 Nov and 16 in the last 7 days; daily cap 7 and weekly cap 45 not reached.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (two solutions pages and the
  startups outbound guide), so none was resumed.
- Keyword (published): how to find clients as a fractional cro (solutions, find-customers cluster, landing type,
  commercial, priority 3, difficulty low). First keyword tried. blog_gate.py failed once (title lacked the loose
  keyword match because it had no "a"/"as" token; opening paragraph 111 words) and passed on the second run;
  blog_cloud.py sql printed "ready": true on its first and only run, no warnings.
  "How to Find Fractional CRO Clients Before a VP Sales Hire"
  https://intentsly.com/solutions/find-clients-as-a-fractional-cro
- Database: one upsert, the generated blog/out/find-clients-as-a-fractional-cro.sql (22,294 bytes, md5
  31743ad0bf4b25759501873a3610c8ab), pasted whole into the Supabase connector. Returned slug
  find-clients-as-a-fractional-cro, status = published, published_at 2026-11-30 13:53:42 UTC. No other writes.
- Gate: 2,826 words by the gate's count including table cells, 7 H2, 5 FAQ (58 to 67 words each), 15 internal
  links (/learn/what-is-a-hiring-signal-in-sales, /blog/find-b2b-leads-on-reddit, /learn/what-is-an-ideal-customer-profile,
  /guides/track-hiring-signals-for-sales, /guides/track-job-changes-on-linkedin-for-sales,
  /guides/find-decision-makers-on-linkedin, /guides/write-linkedin-outreach-message, /features/linkedin-signals,
  /features/ai-sdr, /case-studies, /solutions/lead-generation-for-consultants, /solutions/find-clients-as-a-fractional-cfo,
  /solutions, /try-ai, /signal-playbook), 3 external source links (SaaStr/Pave tenure data, Fractional Jobs' Fractional
  Work Report, The CRO Report), TIP and NOTE callouts, the required signal table (5 rows), the Intentsly mapping
  table, a 5-step week-one plan, one message card.
- Angle: no page targets "fractional CRO" plus "find clients"; the results are generic fractional-client playbooks
  (ExecRoster, Fractional Jobs, GTMnow, Hey CMO) that rank channels for every function and never name the moment a
  company buys sales leadership. This page gives the five LinkedIn moments (VP Sales job post, sales leader leaving,
  first AE hires, founder-led sales ceiling, post-raise GTM build) with the Jobs-tab or Posts-tab search and the
  first message for each, a week-one plan at an hour a day, and the honest case for network, referral partners and
  marketplaces using Fractional Jobs' own survey numbers.
  Intentsly facts used: the story file (14 qualified demos in 14 days, zero manual outreach, 4x reply rate, founders
  complaining about cold outreach burnout, AI SDR handled replies and booking, most leads from real-time signals) and
  the verified proof rows (~1,000 leads a month per agent, 2 to 4 meetings a week, 2 accounts, 30/30 caps with 15
  recommended, 12 signals and 8 to ignore) plus product.md confirmed features (keyword posts, post engagement,
  competitor page followers and engagers, hashtag engagement, scoring, verified emails, export, AI SDR on LinkedIn
  only, Cal.com/Google Calendar, HubSpot, four languages). The page states that job posts are not monitored and
  that Reddit and X are manual channels. No price stated.
- Queue after this run: 10 `solutions` keywords queued (next: how to get clients for a content marketing agency),
  3 `solutions` keywords blocked.
- Post-push check (4 minutes after the push, 13:58 UTC): NOT VERIFIED. The web-fetch agent's requests for
  https://intentsly.com/sitemap.xml and https://intentsly.com/solutions/find-clients-as-a-fractional-cro were held
  behind a fetch-permission prompt that nobody was present to answer, and curl from the workspace cannot reach
  intentsly.com (proxy allowlist). The database row is status = published and the push landed on main as 71d52f7,
  so the page should be live once the deploy finished; please open the URL to confirm.

## For the founder
- A real fractional-CRO or sales-consultant customer story would replace the "we are not a fractional CRO practice"
  paragraph with first-hand material; even one anonymised engagement (signal spotted, message sent, outcome) would do.
- The three blocked solutions drafts (AI consulting, executive coaching, startups outbound process) still wait on the
  `kw_in` trailing-s gate behaviour for keywords ending in "business"/"process"; a decision on whether to fix the
  gate or rephrase those keywords would unblock them.
- lightcast.io and reveliolabs.com fetches were refused this run; if those sources matter for future fractional
  pages, confirming they can be opened (or supplying the figures) would help.
