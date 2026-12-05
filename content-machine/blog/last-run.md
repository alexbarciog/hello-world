# Last run: 2026-12-05 (learn task; fired ~19:10 UTC, 21:10 Bucharest)

- Setup: no PAUSE file. Repository already cloned at /home/claude/hello-world and in scope; `add_repo` is not
  exposed as a tool in this session, so `git pull origin main` was run (f211de3, already up to date, on branch
  main). The lowercase "supabase" connector failed with a proxy tunnel error at session start; the "Supabase"
  connector connected and was used. Web search and WebFetch worked for every page opened except
  salesforce.com/blog/sales-pipeline/ (client error) and shopify.com (not fetched).
- Drafts in progress: all four existing drafts carry a `blocked:` line (AI consulting, executive coaching,
  bookkeeping, startups outbound guide), so none was resumed. They are still waiting on the `kw_in` fix in
  scripts/blog_gate.py (strips every trailing "s"), which this task is not allowed to make.
- Keyword (PUBLISHED): what is a sales pipeline (learn, fundamentals, lesson, informational, priority 3,
  difficulty high).
  "What Is a Sales Pipeline? Stages, Exit Criteria and Coverage"
  https://intentsly.com/learn/what-is-a-sales-pipeline
- Research: IBM Think (updated Mar 2026), TechTarget (Sep 2024), Salesforce EU article (modified Oct 2026),
  Nutshell pipeline vs funnel (updated Oct 2026), lemlist (updated Sep 2026), Jason Jordan's pipeline coverage
  post on the Salesforce blog (Apr 2023), Storm Ventures GTM Metric #1 (2016), Salesforce State of Sales 5th
  edition news page (Dec 2022), CustomerZone360 write-up of the Vantage Point / Sales Management Association
  62-company survey (2015). Brief at blog/briefs/what-is-a-sales-pipeline.md.
  Figures used, all from pages opened today and linked in the same paragraph or stats line: 28% of a rep's week
  spent selling (Salesforce, 7,775 respondents); 44% ineffective at pipeline management, 18% higher growth with
  a formal sales process, 11% with 3+ hours a month of pipeline management (Vantage Point survey, with its age
  and sample stated); coverage formula and the 3x / 33% / 10x figures (Salesforce blog); 3x at 33% on 90-day
  deals and 5x at 20% (Storm Ventures). Intentsly facts: 14 demos in 14 days and 4x reply rate (case study),
  the 30/30/15 caps and 2 accounts, the playbook's 12 and 8. No price. Features named are only those in
  product.md (keyword posts, post engagement, competitor followers, ICP scoring, AI SDR on LinkedIn).
- Gate: first run failed on three items (meta_description 161 chars, opening paragraph 97 words, "33%" and
  "3x" in a FAQ answer and the summary box without a link in the same paragraph). Fixed in one pass, one FAQ
  dropped to keep the lesson near the /learn length; second run passed (2,125 words by the gate's count,
  about 1,880 words of prose, 7 H2, 4 FAQ, 10 internal links, 8 external links, no warnings).
  Title similarity to every published title stayed under the 0.75 limit. blog_cloud.py sql printed
  "ready": true.
- Database: one upsert, the generated blog/out/what-is-a-sales-pipeline.sql (18,097 bytes, md5
  6b0963f7db02336361fd79a829dba59a), run unchanged through the Supabase connector. Returned slug
  what-is-a-sales-pipeline, status = published, published_at 2026-12-05 19:27:22 UTC. No other writes.
- Page shape (per page-write.md /learn): summary box, bold one-sentence definition, "Why does it matter" with
  sourced numbers, a stats strip and a labelled hypothetical (Harbourline Payroll), "How does it work" with a
  five-stage sheet (enters when | exit criterion | typical stall), an entry-rule H3 with the one contextual
  Intentsly sentence and the 14-demos example with its limits, a TIP, "How do you measure" with the coverage
  maths, pipeline vs funnel vs process vs forecast table, "this week" steps, related lessons, playbook CTA, FAQ.
- Keywords: 4 `learn` keywords were left queued after this publish (fewer than 5), so 8 were added per
  skills/blog-keywords.md, each searched today with who-ranks recorded: sales velocity, sales cycle, pipeline
  coverage, win rate, lead nurturing in b2b, sales sequence, sales playbook, engagement signal in sales.
  "what is a sales play" was searched and skipped (results are all about playbooks). 12 `learn` keywords now
  queued; next up: what is a lead in sales.
- For Alex to supply: (1) a real pipeline example from an Intentsly customer or from our own CRM (stage
  counts, win rate, cycle length) so the coverage section can show the formula on real numbers instead of
  vendor examples; (2) confirmation of whether "job change" / profile-change signals are a live feature, since
  product.md does not list them and the lesson had to leave them out of the Intentsly sentence; (3) the
  kw_in fix in scripts/blog_gate.py so the four blocked drafts can go out.
- Post-push check (19:33 to 19:45 UTC): push landed on origin/main at 53a97fd (19:29 UTC). The live page and
  the sitemap could NOT be verified from this session: WebFetch refused https://intentsly.com/learn/what-is-a-sales-pipeline
  and https://intentsly.com/sitemap.xml because nobody was present to approve the URL, the shell cannot reach
  intentsly.com (proxy allowlist), and the /learn index WebFetch returned was a cached copy from 2026-12-03
  (41 lessons), so it says nothing about today's deploy. The database row is published and the commit is on
  main, so the page should appear once the deploy finishes; Alex should open the URL once to confirm.
