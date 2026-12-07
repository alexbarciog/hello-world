# Brief: export competitor linkedin company page followers

Date: 2026-12-07. Section: blog. Type: how-to. Intent: commercial.

## Intent
The searcher wants a named list (name, title, company, profile URL) of the people who follow a rival's
LinkedIn Page, in a CSV they can filter and message. They already suspect LinkedIn does not hand this
over and want to know which workaround works, what it costs and what it risks. Top results are vendor
how-tos with 3 to 5 methods, a comparison table and a FAQ. Match that format.

## Pages opened today (2026-12-07)
- Evaboot, "How to Scrape LinkedIn Followers from Competitors" (updated 9 Sep 2026): secondary account +
  competitor as employer + Sales Navigator "Following your company" + Evaboot export; also post engagers,
  event attendees, group members. States non-admins cannot see the list; Sales Navigator search caps at
  2,500 results; HAR method stops around 500 to 1,000.
- Leadsforge, "How to Scrape LinkedIn Company Followers of Competitors" (6 Jul 2026): Leadsforge Followers
  feature ($49/month for 2,000 credits, 100 free), the Sales Navigator profile-swap, PhantomBuster
  (admin pages only, 10,000 per run), post engagers, event attendees. Says the "Export Followers" button
  in admin analytics gives counts, not names.
- GTM Plays, "How to Export LinkedIn Company Followers" (updated 3 Nov 2026): admin "All followers" view
  (on screen only), analytics XLS export has no names, Pages Data Portability API; Live Leads at 1 credit
  per follower, ICP-filtered mode adds a flat 500-credit fee, delivery 2 to 6 hours, CSV/Excel.
- ScrapeLi, "LinkedIn Company Followers Scraper: How to Export a List" (20 Nov 2026): 1 credit per
  follower, 3,000 credits for $13.50, 100-record minimum per company order, free preview; says the
  "Following your company" filter only works for your current employer and advises against misstating it.
- PhantomBuster support, "How to Use the LinkedIn Company Follower Collector" (updated 8 Jul 2026):
  "LinkedIn only lets page admins view/export their page's followers"; up to 10,000 per run; fields
  fullName, profileUrl, headline, connectionDegree, followedAt.
- PhantomBuster blog, "How to identify a company's LinkedIn audience from public signals" (modified
  22 Jun 2026): you "can't download or view a complete list of followers"; proxies are post engagers,
  employees' commenters, groups, events.
- Dripify help, "How to find competitors' page followers using Sales Navigator": change the company on
  your profile to the competitor, then use "Following your company".
- Microsoft Learn, LinkedIn Follower Statistics API: counts by function, seniority, industry, staff
  range, geo; permission rw_organization_admin, "Restricted to organizations in which the authenticated
  member has the following role: ADMINISTRATOR"; top 100 per facet.
- LinkedIn, Sales Navigator advanced search filters page: lists "Following Your Company" and "Buyer
  Intent" as lead filters (stored copy, 6 Dec 2026).
- Apify, "LinkedIn Company Followers - Export Audience" actor: needs your own li_at cookie; $0.025 per
  follower scraped; maxFollowersPerCompany defaults to 200; 1.0 rating from one review.
- SalesRobot, "How to see who follows a company on LinkedIn" (5 Mar 2026): non-admins cannot view a
  complete list; PhantomBuster pricing table.
- Search Engine Land on LinkedIn "View Page Followers": admins can sort followers by company, industry,
  location. NatLawReview (6 Sep 2023): Pages can see which other Pages follow them.
- LinkedIn Help pages (126090, 81340) and the User Agreement could not be opened from this run
  (robots disallowed / permission needed); LinkedIn-side facts come from the Microsoft API docs and
  from vendor pages, attributed as such.

## What every page covers
Admin analytics are aggregate; the Sales Navigator "Following your company" trick with a swapped
employer; one hosted export tool (the vendor's own); post engagers as a fallback; a legal paragraph.

## What no page covers
- A plain statement of what each route requires you to put at risk: your own LinkedIn session cookie,
  a false employer on your profile, or nothing (hosted service, vendor's data).
- A reason not to do the employer swap beyond "LinkedIn's terms", in one sentence.
- What a follower actually is. Every page treats "follows competitor" as intent. Followers include
  the competitor's customers, employees, candidates, investors and people who clicked once in 2019.
  Nobody gives a scoring step that separates them.
- Which followers are worth a message: the ones who also engaged recently. No page cross-references
  the follower CSV with engager lists.
- A decision rule by list size and frequency (one-off list vs continuous).
- Where each route, including Intentsly, is the wrong choice.

## Questions people ask
- Can you see who follows a company page on LinkedIn?
- Can you export LinkedIn company followers to CSV?
- Does the "Following your company" filter work for a competitor?
- Is scraping LinkedIn followers against LinkedIn's rules?
- How much does it cost to export followers?
- Is a competitor's follower a good lead?

## Who ranks
Vendor blogs (Evaboot, Leadsforge, GTM Plays, ScrapeLi, SalesRobot) and Apify actor pages. No large
publications. The keyword is narrow enough as is.

## Unlike the pages ranking now, this one ...
... starts from what LinkedIn's own API docs and PhantomBuster's docs say a non-admin cannot get, sorts
the four routes by what you put at risk (your session, your profile's truthfulness, or nothing), says
plainly not to misstate your employer, treats "follows a competitor" as a weak signal and gives the
scoring and cross-check step that turns the CSV into a short list, adds a decision rule by list size and
frequency, states where each route including Intentsly is the wrong choice, and carries our own result.
