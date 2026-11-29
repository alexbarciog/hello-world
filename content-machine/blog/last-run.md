# Last run: 2026-11-29 (learn task; fired about 19:10 UTC, 21:10 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world on local `main`; `add_repo` is not
  exposed as a tool in this session, so the existing clone was used and `git pull origin main` reported up to
  date at 9a4bb7f. Supabase: the lowercase "supabase" connector failed with a proxy tunnel error at session
  start; the "Supabase" connector connected and was used. Web search worked; pages were opened through the
  web-fetch agent (no direct WebFetch tool). The Gartner "B2B buying journey" page returned a client error, so
  the "6 to 10 decision makers" figure that the ranking pages attribute to Gartner is not used.
  Before this run: 2 pages published on 29 Nov and 17 in the last 7 days; daily cap 7 and weekly cap 45 not
  reached.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (two solutions pages and
  the startups outbound guide, all for the `kw_in` trailing-s gate bug on "business" and "process"), so none was
  resumed.
- Keyword (published): what is a decision maker in b2b sales (learn, fundamentals cluster, lesson, informational,
  priority 3, difficulty medium). First keyword tried. blog_gate.py failed once (meta_description 165 chars,
  opening paragraph 100 words) and passed on the second run; blog_cloud.py sql printed "ready": true on its first
  and only run, no warnings.
  "What Is a Decision Maker in B2B Sales? Who Really Says Yes"
  https://intentsly.com/learn/what-is-a-decision-maker-in-b2b-sales
  Title similarity against the closest published title (buying committee lesson) is 0.584 (limit 0.75); the
  first candidate "... Definition and Test" scored 0.746 against the champion lesson and was dropped.
- Database: one upsert, the generated blog/out/what-is-a-decision-maker-in-b2b-sales.sql (19,364 bytes, md5
  dce5fbc427925e9f6a45410b6bc5d544), pasted whole into the Supabase connector. Returned slug
  what-is-a-decision-maker-in-b2b-sales, status = published, published_at 2026-11-29 19:28:36 UTC. No other
  writes.
- Gate: 2,329 words by the gate's count including table cells (sibling lessons: buying committee 2,359, champion
  2,383), 9 H2, 6 FAQ (57 to 70 words each), 8 internal links (/learn, three lessons, one guide,
  /features/linkedin-signals, /signal-playbook), 3 external links, NOTE and EXAMPLE callouts, two tables (three
  meanings of the term; who decides by company size), one three-question step list, one three-action list.
- Angle: page one is Bullseye, SalesHive, amplifa, nrev, getbackdrop and branding5 glossaries plus Dock, ZoomInfo
  and Prospeo guides; all are vendor funnels that define the term as budget plus sign-off, list roles, and cite
  size figures mostly without links. This page separates the three meanings (signer, economic buyer, buying
  group), gives a who-decides-by-company-size table, a three-question test in the exact words, three cases where
  the decision maker is the wrong first contact, and the two LinkedIn searches that surface one before the first
  call. Outside numbers come only from pages opened today: Forrester State of Business Buying 2026 blog (nearly
  18,000 buyers; 13 internal and 9 external participants; procurement decides 53% of the time), Belkins 2026
  buying committee study (1,871 ICP submissions; 4.6 titles per SMB deal; 45.2% list 1 to 3; CTO 65.4%, CEO
  33.8%, owner 16.8%; labelled as intended targeting), Wynter survey (300 leaders at $50M+ companies; 30% of CFOs
  final-approval gatekeepers; 78% of finance leaders verify independently; group of five; shortlist of three).
  Intentsly facts: the 14-demo story only; no price, no reply-rate figure.
- Keywords: 10 `learn` keywords remain queued after this run (next: what is a prospect list in sales), so no new
  keywords were added.
- Live check (19:33 UTC, 4 minutes after the 19:29:20 UTC push): NOT CONFIRMED from this session. The web-fetch
  agent could not open https://intentsly.com/sitemap.xml or the page URL (fetch permission for intentsly.com
  was requested and nobody was there to answer it), curl from the sandbox cannot reach intentsly.com, and the
  repository has no GitHub Actions workflow to read a deploy status from. The database row is published
  (status = published, 19:28:36 UTC) and the commit is on origin/main at b3e740c, which is what previous runs
  needed for the page to go live; the founder should open the URL once to confirm.
- For the founder: (1) the three drafts in blog/drafts/ stay blocked until the one-character `kw_in` fix in
  scripts/blog_gate.py is made by hand (rstrip("s") strips the s from "business" and "process"); (2) a sentence or
  two on how the 14 demos were qualified (who the founders were, company size, what they replied) would let the
  lessons use the story more specifically than "founders complaining about cold outreach burnout"; (3) the 21%
  reply rate row in proof.md reads "verified: say ..." rather than "verified", so the gate never counts it; if
  the figure may be used, a plain "verified" status cell would let it through.
