# Last run: 2026-12-02 (learn task; fired ~19:15 UTC, 21:15 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world on local `main` at cd58edc;
  `add_repo` is not exposed as a tool in this session (the repo is already in scope), so the existing clone was
  used and `git pull origin main` reported it up to date. Supabase: the lowercase "supabase" connector failed with a
  proxy tunnel error at session start; the "Supabase" connector connected and was used. Web search and WebFetch
  worked. The LinkedIn help page on job-change notifications (linkedin.com/help/.../86236) refused the fetch
  (robots), so the Catch Up tab is sourced to TechCrunch's launch coverage instead.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (AI consulting, executive
  coaching, startups outbound guide; all blocked by the gate's trailing-"s" keyword matching), so none was resumed.
- Keyword (published): what is a job change signal in sales (learn, linkedin-signals cluster, lesson,
  informational, priority 3, difficulty medium). First keyword tried. blog_gate.py failed on the first run only on
  meta_description length (174 chars) and opening paragraph length (96 words), on the second run only on the
  opening paragraph (91 words), and passed on the third run with no warnings; blog_cloud.py sql printed
  "ready": true on its first and only run.
  "What Is a Job Change Signal in Sales? Three Kinds of Move"
  https://intentsly.com/learn/what-is-a-job-change-signal-in-sales
- Database: one upsert, the generated blog/out/what-is-a-job-change-signal-in-sales.sql (24,087 bytes, md5
  99db1a8adb2611c57da0b6945e29aba9), pasted whole into the Supabase connector. Returned slug
  what-is-a-job-change-signal-in-sales, status = published, published_at 2026-12-02 19:23:43 UTC. No other writes.
- Gate: 2,880 words by the gate's count including table cells (about 2,350 in prose with summary and FAQ, over the
  1,800 lesson guide but in line with the funding and hiring lessons), 9 H2, 6 FAQ, 9 internal links
  (/learn/what-is-a-champion-in-sales, /learn/what-is-a-trigger-event-in-sales, /learn/what-is-a-buying-signal,
  /learn/what-is-a-hiring-signal-in-sales, /learn/what-is-a-funding-signal-in-sales, /learn,
  /guides/track-job-changes-on-linkedin-for-sales, /features/linkedin-signals, /signal-playbook), 14 external
  source links, four tables (evidence, timing windows, four-question test, term comparison), a stats strip, one
  TIP callout, one message card, a five-item typed list and a three-step "this week" list.
- Sources opened for numbers: BLS Employee Tenure January 2026 (median 4.1 years; 20.6% with employer 12 months
  or less) and table 6 (management 6.1 years, sales and related 3.3); BLS JOLTS October 2026 (5.4 million hires,
  3.3 million quits); LinkedIn State of Sales 2022 (86% of sellers had a deal lost or stalled because a key
  stakeholder left; 750 buyers and 750 sellers); Intintoli, Serfling and Shaikh, JFQA 2017 abstract (suppliers
  lose sales after a customer's CEO change); UserGems' 5,000-opportunity analysis labelled as vendor data (54%
  larger deals, 12% shorter cycles). Ranking pages read for intent and gaps: Salesforge, Autobound, Komo,
  ZoomInfo, Saber, lemlist, UserGems, Datamagnet, Clay docs, the Indie Hackers post on the unsourced "70% in 100
  days" figure. Their multipliers (2x, 3-5x, 74%) were unsourced and are named as such, not used.
- Angle: ranking pages are vendor glossaries that define the signal as an alert and give contradictory timing
  windows (24-48 hours, 30 days, weeks 3-8, 90 days, 100 days) resting on a Gartner figure that Autobound itself
  footnotes as having no primary source; this page separates the three kinds of evidence (profile update, post by
  the person, exit at an account you serve), explains the profile-update lag, cites the one peer-reviewed study
  (incumbents losing, not newcomers winning), gives a four-question test and a three-row timing table, and states
  plainly that Intentsly reads posts and engagement rather than keeping a job-change database.
  Intentsly facts used: keyword-post monitoring and ICP scoring from product.md; the playbook's "12 buying signals
  worth chasing and 8 to ignore" (verified proof row). No price, no customer numbers, no Reddit or X claims. Job
  changes stated as not monitored as a database field.
- Push: `git push origin HEAD:main` succeeded (cd58edc..f004403) at 19:24:23 UTC.
- Post-push check (19:28 UTC, 4 minutes after the push): GitHub reports the "Workers Builds: hello-world" check for
  f004403 completed with conclusion success at 19:25:56 UTC, so the deploy ran, and the database row shows status =
  published. Could not open https://intentsly.com/learn/what-is-a-job-change-signal-in-sales or
  https://intentsly.com/sitemap.xml: WebFetch required a URL-provenance approval that nobody was present to grant
  (same as the 2026-12-01 and earlier 2026-12-02 runs), and the shell cannot reach intentsly.com (proxy refused).
  Whether the page renders and the sitemap lists it is unverified this run; the next run should re-check both.
- Queue: 7 `learn` keywords still queued after this run (next: "what is a discovery call in sales"), so no new
  keywords were added.
- For the founder:
  1. `scripts/blog_gate.py` `kw_in` strips every trailing "s" (`w.rstrip("s")`), so any keyword containing
     "business" or "process" can never pass the title/meta/H2 checks. Three complete drafts are still waiting on
     that one-line fix (strip a single "s"); the tasks are not allowed to edit `scripts/`.
  2. Lessons on signals keep saying "Intentsly reads posts and engagement, not a job-change database". If a
     job-change or new-role signal is on the roadmap (or if keyword agents already catch "excited to start" posts
     reliably), a line in product.md would let these pages say so with more confidence.
  3. A first-hand number for this cluster would help: how many of the 14 demos (or any customer's meetings) came
     from a new-role post, or a reply rate on messages sent to people who just posted about a new job. Lessons
     currently cite only government and third-party data.
  4. Allow intentsly.com for these sessions (Settings > Capabilities) so the post-push live check can run from the
     shell as a fallback when WebFetch needs an approval nobody is present to give.
