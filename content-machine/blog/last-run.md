# Last run: 2026-12-04 (guides task; fired ~08:20 UTC, 10:20 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world and in scope; `add_repo` is not
  exposed as a tool in this session, so `git pull origin main` was run (be0fadb, already up to date, on branch
  main). The lowercase "supabase" connector failed with a proxy tunnel error at session start; the "Supabase"
  connector connected and was used. Web search worked. WebFetch: LinkedIn's own help pages are blocked
  (robots / reCAPTCHA); LinkedIn's pressroom "Content search" PDF redirects to an Adobe asset URL that needed a
  URL-provenance approval nobody was present to grant, as did scommunity.linkedin.com; the ligosocial.com post
  returned a client error. All other sources opened.
- Drafts in progress: all three drafts in `blog/drafts/` carry a `blocked:` line (AI consulting, executive coaching,
  startups outbound guide; same kw_in trailing-"s" gate bug), so none was resumed.
- Keyword (published): how to search linkedin posts by keyword to find leads (guides, linkedin-signals, guide,
  commercial, priority 1, difficulty low). First keyword tried.
  "How to Search LinkedIn Posts by Keyword to Find Leads"
  https://intentsly.com/guides/search-linkedin-posts-by-keyword-to-find-leads
- Gate: blog_gate.py passed on the first run (3,048 words by the gate's count including table cells, 10 H2, 6 FAQ,
  8 internal links, 6 external links, no warnings). blog_cloud.py sql printed "ready": true first time.
- Database: one upsert, the generated blog/out/search-linkedin-posts-by-keyword-to-find-leads.sql (24,206 bytes,
  md5 d2940b17a3a573eaaf3b7f33cb918094), pasted whole into the Supabase connector. Returned slug
  search-linkedin-posts-by-keyword-to-find-leads, status = published, published_at 2026-12-04 08:37:13 UTC.
  No other writes.
- Page shape: summary box, 90-word answer, What you need, Steps 1 to 6 as H2s (first search and Posts tab; intent
  phrase bank table; Posts filter table with 10 filters; three-question reply rule with a labelled hypothetical
  agency, Pike & Lantern; reply-then-connect with a message card; daily routine), stats strip, Where this goes
  wrong with a fix table, What to do with the list, FAQ. Internal links: /learn/what-is-a-buying-signal,
  /guides/linkedin-search-operators-for-prospecting, /guides/qualify-leads-before-outreach,
  /guides/write-linkedin-outreach-message, /features/linkedin-signals, /try-ai, /signal-playbook, /guides.
- Sources opened today and cited: blog.linkedin.com April 2021 search announcement (Posts filter by author, date,
  industry; sort by most recent; 35% YoY engagement from content searches); news.linkedin.com/about-us (+1.4B
  members); linkedapi.io "Searching for posts" docs (filter list; LinkedIn may widen a narrow query); gijn.org Henk
  van Ess (Author company vs From company); zapier.com LinkedIn search guide (operators); favikon.com June 2026
  (Google site: fallback); community.clay.com thread (native search misses posts). Opened but not cited:
  skylead.io filters guide (updated 2026-09-15, six Posts filters, consistent with the table), socialmediatoday.com
  2017, blog.hubspot.com prospecting tips, indiehackers.com post, Breakcold and Blaze help docs.
- Intentsly facts used: verified proof.md rows only (14 qualified demos in 14 days, zero manual outreach, 12 signals
  worth chasing and 8 to ignore) and brain/stories/dogfooding-14-demos.md. Features only from brain/wiki/product.md
  (keyword posts, post engagement, ICP scoring, AI SDR handling replies on LinkedIn). No price stated. No Reddit/X
  features claimed.
- Unverified-by-source procedural details kept because they describe the LinkedIn UI rather than a statistic:
  the Date posted options (past 24 hours, past week, past month), Sort by options (Top match, Latest), Posted by
  options and the Content type examples. Linked API documents pastWeek, latest, images and peopleYouFollow as
  example values; the rest is UI knowledge. If Alex sees a different filter list on his account, the table in
  Step 3 is the place to correct.
- Guides keywords still queued after this run: 12. Above the 5 threshold, so no new keywords were added.
- Push: `git push origin main` was rejected as "behind its remote counterpart" even though origin/main (be0fadb) was
  the parent of the new commit; `git push origin HEAD:main` succeeded (be0fadb..b7592f7, 08:38:12 UTC), the same
  quirk as the 2026-12-03 run.
- Post-push check (08:42 to 09:05 UTC): WebFetch refused the intentsly.com sitemap and article URLs, the homepage
  and a case-study URL with a URL-provenance approval nobody was present to grant, and the shell's proxy returns
  403 for intentsly.com, so the live page and sitemap could not be opened from this session. What could be
  checked: the GitHub check run "Workers Builds: hello-world" for commit b7592f7 completed with conclusion
  success at 08:38:57 UTC (Cloudflare build 5e2b4575), and the database row is status = published. Treat "live"
  and "in the sitemap" as inferred from a successful deploy, not seen.
- For Alex: (1) this guide would be stronger with one real number from the product, e.g. how many keyword-post
  signals an average agent finds per week, or which three intent phrases produce the most meetings across
  customers; (2) proof.md still has no verified customer count or signal-to-meeting conversion figure; (3) the
  three blocked drafts need the kw_in fix in scripts/blog_gate.py (strip one trailing "s", not all) before they can
  publish, which this task is not allowed to make; (4) if LinkedIn's own help pages matter as sources, they cannot
  be fetched from here (robots / reCAPTCHA).
