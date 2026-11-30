# Last run: 2026-11-30 (blog task; fired 06:52 UTC, 08:52 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world on local `main`; `add_repo` is not
  exposed as a tool in this session, so the existing clone was used and `git pull origin main` reported up to
  date at fb919d5. Supabase: the lowercase "supabase" connector failed with a proxy tunnel error at session
  start; the "Supabase" connector connected and was used. Web search worked; pages were opened through the
  web-fetch agent (no direct WebFetch tool).
  Before this run: 0 pages published on 30 Nov and 16 in the last 7 days; daily cap 7 and weekly cap 45 not reached.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (two solutions pages and
  the startups outbound guide, all for the `kw_in` trailing-s gate bug on "business" and "process"), so none was
  resumed.
- Keyword (published): we booked 14 demos in 14 days with our own product (blog, data cluster, data type,
  informational, priority 2, difficulty low). First keyword tried. blog_gate.py failed once (opening paragraph
  94 words) and passed on the second run; blog_cloud.py sql printed "ready": true on its first and only run,
  no warnings.
  "We Booked 14 Demos in 14 Days With Our Own Product: The Setup"
  https://intentsly.com/blog/14-demos-in-14-days-with-our-own-product
- Database: one upsert, the generated blog/out/14-demos-in-14-days-with-our-own-product.sql (17,752 bytes, md5
  e0ed4d83ae7046d8f21a08eb53a2c197), pasted whole into the Supabase connector. Returned slug
  14-demos-in-14-days-with-our-own-product, status = published, published_at 2026-11-30 07:01:05 UTC. No other
  writes.
- Gate: 2,057 words by the gate's count including table cells, 7 H2, 5 FAQ (41 to 56 words each), 8 internal
  links (/case-studies, /guides/set-up-signal-based-outbound, /features/linkedin-signals,
  /learn/good-reply-rate-for-linkedin-outreach, /solutions/find-customers-for-a-startup,
  /blog/ai-sdr-for-founders-and-small-teams, /try-ai, /pricing), 5 external links, NOTE, WARNING, TIP and
  EXAMPLE callouts, two tables (the run at a glance; four limits), two step lists, one stats strip, one message
  card labelled as an illustration.
- Angle: the phrase has no third-party ranking page; search returns a Product Hunt thread ("24 demos in 4 days",
  method never given), SaaStr's 4,495-email AI SDR write-ups, SignalFire's AI SDR practitioner piece and a
  Sales.co founder's review on Indie Hackers. All give a headline number and hide the targeting. This page is the
  run itself: the targeting (founders posting about cold outreach burnout, caught in real time), what the AI SDR
  did and did not do, a "what this does not prove" table (one run, one buyer type, vendor writing, a multiple
  not a rate), and a copy of the setup sized to one LinkedIn account at 15 messages a day.
  Intentsly facts used: the story file (14 qualified demos in 14 days, zero manual outreach, 4x reply rate,
  most leads from real-time signals, founders complaining about cold outreach burnout, conversational AI handled
  replies, demos booked by the system) and the verified proof rows (2 accounts, 30/30 caps with 15 recommended,
  7-day trial) plus product.md confirmed feature descriptions (signal types, scoring, calendar link, languages).
  Deliberately NOT claimed: the number of LinkedIn accounts used, the send count, the absolute reply rates, the
  qualification criteria, what happened after the demos, the message copy, how much time was spent reviewing
  threads, and any price. The article says so in plain words where a reader would expect each of those.
  Outside numbers only from pages opened today: Belkins 2026 LinkedIn study (7.2% overall reply rate on 15M+
  touchpoints; funnel 18.7% accepted, 17.6% replied, 1.3% booked), Overloop June 2026 (10.4% reply rate on
  post-connection messages, 13.2M requests), SaaStr July 2025 (4,495 emails in two weeks, cold segment performed
  worst), SaaStr March 2026 (prove the motion with a human first; 30 to 45 minutes a day for 60 to 90 days),
  Indie Hackers 2026 (warm-reply window "about an hour. Maybe two."; AiSDR benchmark 1 to 3 meetings per
  hundred leads). The 21% reply rate, 2 to 4 meetings a week and ~1,000 leads per agent rows were not used
  because their status cell is not a plain "verified".
- Keywords: 18 `blog` keywords remain queued after this run (next: phantombuster alternatives for linkedin), so
  no new keywords were added. No keyword was blocked.
- Live check: NOT CONFIRMED from this session (same as previous runs: the sandbox cannot reach intentsly.com and
  there is no deploy workflow to read). The database row is published and the commit is on origin/main, which is
  what previous runs needed for the page to go live; the founder should open the URL once to confirm.
- For the founder: (1) the story file still says "Founder: add the details only you know"; the article openly
  says it does not publish the qualification criteria, the absolute reply rates, the send count, the number of
  accounts used, or what happened after the 14 demos. Any of those, written as a line in
  brain/stories/dogfooding-14-demos.md, would let the next revision replace "we have not published" with the
  number. (2) The three drafts in blog/drafts/ stay blocked until the one-character `kw_in` fix in
  scripts/blog_gate.py is made by hand (rstrip("s") strips the s from "business" and "process").
  (3) The 21% reply rate, 2 to 4 meetings a week and ~1,000 leads per agent rows in proof.md carry a status cell
  of "verified: say ..." rather than "verified", so the gate never counts them; if the figures may be used, a plain
  "verified" status cell (with the phrasing rule moved into the Claim cell) would let them through.
