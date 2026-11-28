# Last run: 2026-11-28 (learn task; fired about 19:05 UTC, 21:05 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world, in scope, checkout at origin/main
  fc4b28f (detached HEAD as on previous runs); `add_repo` is not exposed as a tool in this session, `git pull
  origin main` reported already up to date. Supabase: the lowercase "supabase" connector failed with a proxy tunnel
  error at session start; the "Supabase" connector connected and was used. Web search worked; pages were opened
  through the web-fetch agent (no direct WebFetch tool). 1 page published today before this run (solutions,
  13:54 UTC) and 17 in the last 7 days; daily cap 7 and weekly cap 45 not reached.
- Drafts in progress: the three drafts in `blog/drafts/` still carry a `blocked:` line (two solutions pages and
  the startups outbound guide, all for the `kw_in` trailing-s gate bug on "business" and "process"), so none was
  resumed. The one-character fix in scripts/blog_gate.py is outside what this task may edit.
- Keyword (published): what is a funding signal in sales (learn, linkedin-signals cluster, lesson, informational,
  priority 3, difficulty medium). First keyword tried. blog_gate.py failed once (the hypothetical example carried a
  "$6 million" figure, which the statistics check flagged; the amount was removed, the example stays labelled
  hypothetical) and passed on the second run; blog_cloud.py sql printed "ready": true on its first and only run,
  no warnings.
  "What Is a Funding Signal in Sales? Rounds, Timing, Limits"
  https://intentsly.com/learn/what-is-a-funding-signal-in-sales
  Title similarity against the closest published title (hiring signal lesson) is 0.69 (limit 0.75); the first
  candidate title ("... Definition and a Test") scored 0.786 against the buying signal lesson and was dropped.
- Database: one upsert, the generated blog/out/what-is-a-funding-signal-in-sales.sql (20,880 bytes, md5
  71a71abb405605f83c1e054cb75bbe33), pasted whole into the Supabase connector. Returned slug
  what-is-a-funding-signal-in-sales, status = published, published_at 2026-11-28 19:28:45 UTC. Verified with a
  read: section learn, article_type lesson, word_count 2474, reading_minutes 11, 6 FAQ entries, 5 secondary
  keywords; md5 of the stored content_md (56e607f4d7ad18ee65d35c13bf10a18b, 15,712 chars) equals the md5 of the
  content_md value in the SQL file. No other writes.
- Gate: 2,474 words by the gate's count including table cells and front matter (sibling lessons: hiring signal
  2,252, trigger event 2,091, sales accepted lead 2,074), 9 H2, 6 FAQ, 9 internal links, 8 external links, one
  stats strip (3 sourced numbers), one TIP callout, one message card, four tables (evidence, two windows,
  four-question test, term comparison), one numbered type list.
- Angle: page one is Autobound, Saber, Buska, Origami, PravRaha, Flowleads, lemlist and Landbase, all vendor
  glossaries or vendor posts. They disagree on the outreach window by a factor of about ninety (lemlist 48 hours,
  Autobound 30 days, Landbase and Saber 30 to 90 days, Origami 60 to 90, Flowleads months 2 to 3, PravRaha 60 to
  180 labelled as assumptions) and none sources it; nearly every multiplier on page one (3x, 4x, 4.3x, 40 to 60%
  spend lift, 12.3% reply, 47% meeting rate) is unsourced or sourced to a page that lacks the number. This lesson
  separates the three pieces of evidence (announcement, person's post, Form D filing) and what each proves,
  explains the lag between close and announcement from the SEC's own 15-day Form D deadline, gives two windows
  instead of one, lists the false positives (debt, bridge, secondary, grants, old rounds), a four-question test,
  and the funding -> hiring -> buying signal chain linking the three lessons. Brief at
  blog/briefs/what-is-a-funding-signal-in-sales.md.
- Sources opened on 28 November 2026 and cited: NVCA, PitchBook-NVCA Venture Monitor page (Q3 2026: $98.4B
  across an estimated 5,012 US deals); Carta, "Time Between Startup Rounds Is Finally Trending Down" (median Seed
  to Series A 1.9 years in Q4 2025, 9,843 rounds); SEC, "Filing a Form D Notice" (15 days after the first sale)
  and "What is Form D?" (public on EDGAR); Crunchbase News Q3 2025 recap (seed for more than 3,500 companies,
  early stage for more than 1,700); Autobound and PravRaha glossaries (definitions); lemlist and PravRaha
  (timing claims). Opened but not cited: Saber, Buska, Origami, Flowleads, Landbase. Not reachable:
  carta.com/data/state-of-private-markets-q3-2026 (client error); the Crunchbase Q3 2026 recap URL never
  surfaced in search results, so the Q3 2025 recap was used and labelled with its quarter.
- Intentsly mention: one contextual sentence in "How to use funding signals this week" (LinkedIn signal
  monitoring flags people who post about a raise with your keywords and scores them against the ICP; it reads
  LinkedIn posts, not Crunchbase or EDGAR). No price, no feature beyond brain/wiki/product.md, no customer numbers
  used. CTA is /signal-playbook per the /learn rule.
- Keywords: 11 learn keywords remain queued (above the 5 in RUN.md step 6), so none were added. blog_next.py puts
  "what is a decision maker in b2b sales" next. No queued learn keyword contains "business" or "process" (the gate
  bug).
- Caps: 2 pages published today across all tasks (daily cap 7), 18 in the last 7 days (weekly cap 45).
- For the founder: (1) the one-character `kw_in` fix in scripts/blog_gate.py would unblock the three stuck drafts;
  (2) a first-hand example of a funding post Intentsly caught (even anonymised: the keyword, the stage, what was
  sent, whether it booked) would let the funding and hiring lessons replace the labelled hypothetical with a real
  one; (3) a one-line confirmation of which raise-related keywords ("raised", "Series A", "funding round",
  "excited to announce") an agent can monitor would let the "How to use this week" step name them; (4) allow
  intentsly.com under Settings > Capabilities so runs can verify the live page and sitemap directly.
- Push: the checkout was again a detached HEAD at origin/main, so the commit went up with `git push origin HEAD:main`
  (fc4b28f..77d8715, 19:29 UTC, fast-forward) and local `main` was moved to it. Nothing rebased or forced. Only
  the five files under content-machine/ (brief, published page, keywords.json, log.jsonl, last-run.md) changed.
- Live check (19:34 to 19:39 UTC, 4 to 10 minutes after the push): not possible from this run, as on the previous
  runs. The web-fetch permission prompt for intentsly.com/sitemap.xml and the page URL was not answered (unattended
  run) and a site: search does not list the page yet (expected minutes after publish). The database row is
  published and the push to main is what triggers the redeploy, so the page should be live and in the sitemap, but
  that is unverified from here. Alex or the next run should open
  https://intentsly.com/learn/what-is-a-funding-signal-in-sales and https://intentsly.com/sitemap.xml to confirm.
