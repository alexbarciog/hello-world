---
published_at: 2026-12-07T09:08:58.545192+02:00
title: How to Export Competitor LinkedIn Company Page Followers
slug: export-competitor-linkedin-company-page-followers
primary_keyword: export competitor linkedin company page followers
secondary_keywords: competitor linkedin followers list, scrape linkedin company followers, who follows a company on linkedin, linkedin followers csv
cluster: linkedin-signals
type: how-to
meta_title: Export Competitor LinkedIn Company Page Followers: 4 Ways
meta_description: Four ways to export competitor LinkedIn company page followers, what each puts at risk, what vendors charge today, and how to turn the CSV into a short list.
excerpt: LinkedIn shows a Page's followers only to its admins. Here are the four routes people use to export a competitor's follower list anyway, what each one risks, what it costs today, and the scoring step that turns the CSV into leads.
original_angle: Unlike the pages ranking now, which are each a vendor's tutorial ending in that vendor's tool, this one starts from what LinkedIn's own API docs and PhantomBuster's docs say a non-admin cannot get, sorts the four routes by what you put at risk (your session cookie, the truthfulness of your profile, or nothing), says plainly not to misstate your employer, treats "follows a competitor" as a weak signal and gives the scoring and cross-check step that turns the CSV into a short list, adds a decision rule by list size and frequency, states where each route including Intentsly is the wrong choice, and carries our own result.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-07
---
> [!SUMMARY]
> - LinkedIn shows a Page's follower names only to that Page's admins. Nothing native exports a competitor's list.
> - Four routes exist: an admin-only collector (useless for rivals), the Sales Navigator employer swap (do not), hosted export services that sell the list per follower, and continuous monitoring that scores each follower against your ICP.
> - A follower is a weak signal on its own. Cross it with recent post engagement and a title filter before anyone gets a message.

To export competitor LinkedIn company page followers you need a third party, because LinkedIn only lets a Page's own admins see who follows it. The routes that work today are a hosted export service that sells you the list at about one credit per follower, or a monitoring tool that watches the competitor's Page and scores every new follower against your ideal customer. The Sales Navigator trick most guides lead with requires a false employer on your profile; skip it.

## Can you export competitor LinkedIn company page followers at all?

Not from LinkedIn itself. Everything LinkedIn offers about Page followers is scoped to Pages you administer. The official [Follower Statistics API](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/organizations/follower-statistics) returns follower counts by function, seniority, industry, company size and region, and the permission it needs is "restricted to organizations in which the authenticated member has the following role: ADMINISTRATOR". Counts, not names, and only for your own organisation.

The admin interface goes one step further than the API. According to [Search Engine Land's report on the View Page Followers feature](https://searchengineland.com/?p=340115), admins can see the people who follow their Page and sort them by current company, industry and location. That list is on screen only. [GTM Plays' guide](https://gtmplays.io/blog/how-to-export-linkedin-company-followers), opened today, says the analytics export admins can download contains counts and demographic breakdowns with no names or profile URLs.

For a competitor's Page you are not an admin, so you see the follower total and nothing else. [PhantomBuster's own docs](https://support.phantombuster.com/hc/en-us/articles/26970998178322-How-to-Use-the-LinkedIn-Company-Follower-Collector) for its Company Follower Collector put it plainly: "LinkedIn only lets page admins view/export their page's followers." Every route below is a way around that wall, and each one asks you to put something at risk.

## The four routes, sorted by what you put at risk

| Route | What you get | What is at risk | Fits when |
|---|---|---|---|
| Admin collector (PhantomBuster) | Name, headline, profile URL, follow date, up to 10,000 per run | Nothing, but it only works on Pages you admin | Exporting your own followers |
| Sales Navigator employer swap | Filtered lead list, export via extension | Your profile's truthfulness and the account that does it | Never, see below |
| Hosted export service | CSV of followers, often with ICP filters and emails | Money per follower; the data is a snapshot | One-off list, 3 to 5 competitors |
| Continuous monitoring (Intentsly) | New followers and engagers, scored, with outreach | A monthly tool; LinkedIn only, 2 sender accounts | Ongoing pipeline from several competitors |

### Route 1: the admin-only collector

[PhantomBuster's Company Follower Collector](https://support.phantombuster.com/hc/en-us/articles/26970998178322-How-to-Use-the-LinkedIn-Company-Follower-Collector) takes one Page URL per launch, collects up to 10,000 followers per run and returns full name, profile URL, headline, connection degree and the date they followed. Later runs pick up only the new followers. It is the cleanest export on this list, and it is useless for the keyword you searched, because it only runs on a Page where your session is an admin.

Use it for your own Page. Your own followers are a better list than a rival's anyway: they chose you, and the follow date tells you who is new this week.

### Route 2: the Sales Navigator employer swap (do not do this)

Three of the pages ranking for this query describe the same trick. [Evaboot's guide](https://evaboot.com/blog/steal-competitors-audience-linkedin) says to create a secondary account and add a job at the competitor's company, then use the Sales Navigator "Following your company" filter and export the result. [Dripify's help article](https://help.dripify.com/en/articles/13428773-how-to-find-competitors-page-followers-using-sales-navigator) says to temporarily change the company on your profile to the competitor. [Leadsforge's guide](https://www.leadsforge.ai/blog/scrape-linkedin-company-followers) gives the same six steps and notes that LinkedIn's terms do not favour it.

The filter itself is real. LinkedIn's [Sales Navigator filter list](https://business.linkedin.com/sell/sales-navigator/advanced-search-filters) includes "Following Your Company" among the lead filters. It works for the company on your profile, which is why the trick needs the swap.

> [!WARNING]
> The swap means stating on your public profile that you work for a company you do not work for. Prospects, the competitor's staff and anyone who later exports the same list will see it. [ScrapeLi's guide](https://scrapeli.io/blog/linkedin-company-followers-scraper/) advises against it too, and adds that a Sales Navigator search shows at most 2,500 results. A list that costs you your credibility is not cheap.

### Route 3: hosted export services

These are the honest version of route 2. You paste the competitor's Page URL into a web app, the service produces the list from its own infrastructure, and you download a CSV. Your LinkedIn account does nothing. What each vendor's page said on 7 December 2026:

| Service | Price shown today | Minimum or cap | Delivery | Source |
|---|---|---|---|---|
| ScrapeLi | 1 credit per follower, 3,000 credits for $13.50, 1 extra credit per email found | 100-record minimum per company order | Free preview of count and sample profiles first | [scrapeli.io](https://scrapeli.io/blog/linkedin-company-followers-scraper/) |
| GTM Plays Live Leads | 1 credit per follower; ICP-filtered mode charges only matches plus a flat 500-credit fee | 100 free credits on signup | Most orders in 2 to 6 hours, CSV or Excel | [gtmplays.io](https://gtmplays.io/blog/how-to-export-linkedin-company-followers) |
| Leadsforge Followers | $49/month for 2,000 credits, 100 free credits | Credits do not expire | Profile URLs, enrichment and CSV export | [leadsforge.ai](https://www.leadsforge.ai/blog/scrape-linkedin-company-followers) |
| Apify community actor | $0.025 per follower scraped | maxFollowersPerCompany defaults to 200 | Needs your own li_at cookie; 1.0 rating from one review | [apify.com](https://apify.com/alizarin_refrigerator-owner/linkedin-company-followers-scraper) |

Read the last row carefully. Some marketplace actors are "hosted" only in name: they ask for your LinkedIn session cookie and scroll the follower list as you. That puts your account back on the line, and the [Apify actor page](https://apify.com/alizarin_refrigerator-owner/linkedin-company-followers-scraper) opened today says exactly that ("Bring your own LinkedIn session"). Before paying any service, find the sentence that says whether it needs your cookie.

> [!TIP]
> Run the free preview before buying. ScrapeLi shows the real follower count and sample rows; GTM Plays gives 100 credits. If the sample is all employees and job seekers, the full list will be too.

### Route 4: continuous monitoring with scoring

A one-off CSV answers "who followed them up to today". The useful question for outbound is "who started paying attention to them this week, and do they fit us". That needs a tool that watches the Page, not a scraper that reads it once. Intentsly monitors competitor Page followers and engagers on LinkedIn, scores each person against your ideal customer profile, and its AI SDR sends the LinkedIn connection request and message for the ones that score high; the [LinkedIn signals page](/features/linkedin-signals) lists what it watches.

The limits, stated the way we state them in every comparison: it watches LinkedIn only, up to 2 sender accounts per plan, with a cap of 30 messages and 30 connection requests per account per day and 15 recommended. If you want a raw 12,000-row file to load into a dialer, route 3 is the right choice and this one is wrong.

## What a follower is, and why the CSV is not a lead list

Every guide for this keyword treats "follows a competitor" as buying intent. It is a [buying signal](/learn/what-is-a-buying-signal) only after you remove four groups that follow a company for reasons that have nothing to do with buying:

- the competitor's own employees and former employees
- its current customers, who are the hardest cold audience you will ever write to
- candidates and recruiters watching its careers posts
- investors, partners, press and people who clicked Follow once years ago

[PhantomBuster's audience guide](https://phantombuster.com/blog/sales-prospecting/how-to-identify-a-companys-linkedin-audience-from-public-signals/) makes a related point from the other side: engagement, not the follow, is what shows who is paying attention now, and it suggests treating anyone with two or more engagements in 30 days as warm. A follower who also commented this month is a different prospect from a follower who has been silent since 2021.

## How to turn the export into a short list

1. **Remove the competitor's people.** Filter out every row whose current company is the competitor, then search the headline column for "ex-", "former" and "alumni".
2. **Remove your own customers and open deals.** Match the CSV against your CRM on name plus company. Messaging a customer about switching from a rival they already left is the fastest way to look careless.
3. **Score on fit.** Give each row points for title (decision maker or champion for your product), company size inside your range, and geography you sell to. Our [guide to qualifying leads before outreach](/guides/qualify-leads-before-outreach) has a grading table (A, B, C, cut) you can copy.
4. **Cross-check engagement.** Pull the competitor's recent post engagers with one of the methods in [scrape LinkedIn post likers and commenters](/blog/scrape-linkedin-post-likers-and-commenters) and flag every follower who appears in both lists. Those rows go first.
5. **Keep the top 50.** Fifty well-chosen people you can write to this week beat 12,000 rows nobody opens. Export the rest to a "later" tab.
6. **Write to the pain, not the follow.** Nobody wants to hear that you know they follow a competitor. Open with the problem the competitor's content is about.

An example opener, written for a hypothetical post about reply rates:

```message
Saw your comment on the thread about SDR reply rates dropping. We ran into the same wall and fixed it by messaging only people who had shown a signal that week. Happy to share the list of signals we use if useful.
```

That example mentions no competitor and no follower list. It names a specific post, a specific problem and an offer, which is the same structure as our [script for when a prospect likes a competitor's post](/blog/what-to-say-when-a-prospect-likes-a-competitors-post).

## Which route should you pick?

- **You need your own Page's followers.** Route 1. Free beyond the tool, admin-only, complete.
- **You want one list from 3 to 5 competitors to seed a campaign.** Route 3. Pay per follower, run the preview, then do the six steps above before anyone gets a message.
- **You want new followers and engagers from several competitors every week, scored, and messages sent.** Route 4. Try it on [/try-ai](/try-ai), which shows matching buyers before you create an account.
- **You were about to change your employer on LinkedIn.** Close the tab. Route 3 gives the same list without the lie.

When we launched Intentsly we ran the signal route on ourselves: we targeted founders complaining about cold outreach burnout, let the conversational AI handle replies, and booked 14 qualified demos in 14 days with zero manual outreach, at a reply rate 4x our previous cold campaigns. Most of those leads came from signals caught in real time, not from a list pulled once.

## Is exporting a competitor's followers allowed?

Every vendor page opened for this article says the same two things: LinkedIn's User Agreement prohibits scraping and third-party automation, and the practical consequence for a scraped session is a restricted or suspended account. [Leadsforge's guide](https://www.leadsforge.ai/blog/scrape-linkedin-company-followers) quotes the clause and ranks the routes from the official API (safest) to fake accounts (most dangerous). [SalesRobot's article](https://salesrobot.co/blogs/how-to-see-who-follows-a-company-on-linkedin) says only scraping your own account's data keeps you inside the rules.

This is not legal advice. The two practical rules we apply: never put a session cookie from an account you cannot afford to lose into a scraper, and treat the exported rows as personal data, which in Europe means a lawful basis, a way to opt out, and deleting the rows you do not use. The guide to [monitoring competitors on LinkedIn in 60 minutes a week](/guides/monitor-competitors-on-linkedin) covers the parts of competitor research that need no export at all.

## Start with the followers who are already talking

The follower list is the widest net a competitor offers, and the weakest signal in it. The people worth a message this week are the ones who also liked or commented on something recently, and most of them show up without a scraper. Open [/try-ai](/try-ai), add the competitor Pages you watch, and see which of their engagers match your ideal customer before you spend a credit on the full list.

## FAQ

### Can you see who follows a company page on LinkedIn?

Only if you are an admin of that Page. Admins get a follower list they can sort by company, industry and location, plus aggregate analytics. Everyone else sees the follower count. For a competitor's Page you need a third-party export service or a monitoring tool; nothing in LinkedIn or Sales Navigator shows another company's followers directly.

### Does the "Following your company" filter work for a competitor?

No. The Sales Navigator filter returns people who follow the company listed as your current employer on your profile. The guides that use it for competitors tell you to change your employer to the competitor first, which means publishing a false job on your profile. Use a hosted export service instead; it produces the same list without the swap.

### How much does it cost to export competitor LinkedIn followers?

The services opened on 7 December 2026 charge about one credit per follower: [ScrapeLi](https://scrapeli.io/blog/linkedin-company-followers-scraper/) sells 3,000 credits for $13.50 with a 100-record minimum, [GTM Plays](https://gtmplays.io/blog/how-to-export-linkedin-company-followers) prices one credit per follower with a 500-credit fee for ICP filtering, and [Leadsforge](https://www.leadsforge.ai/blog/scrape-linkedin-company-followers) charges $49 a month for 2,000 credits. Emails usually cost an extra credit each. Check each vendor's page; these figures change.

### Is a competitor's follower a good lead?

On its own, no. Followers include the competitor's employees, customers, candidates and people who clicked once years ago. A follower becomes a lead when the title fits your buyer, the company is in your range, and the person has engaged with the competitor's content recently. Score the CSV before writing to anyone, and start with the rows that also appear in the post engager list.

### Can Intentsly export the follower list?

Intentsly monitors competitor Page followers and engagers on LinkedIn, scores them against your ICP and lets you export leads and signals. It is built for a weekly stream of new, scored people with outreach attached, not for a one-off dump of every follower. For a single full list of a Page's followers, a hosted export service is the better tool.

### Is it against LinkedIn's rules to scrape followers?

The vendor pages opened for this article all state that LinkedIn's User Agreement prohibits scraping and automation tools, and that the usual consequence is a restricted account for the session that did the scraping. Hosted services take that risk on their own infrastructure; actors that ask for your cookie put it on your account. This is not legal advice; check the agreement and your local privacy law before you buy.
