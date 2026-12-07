---
published_at: 2026-12-07T21:31:12.293581+02:00
title: What Is Pipeline Coverage in Sales? Formula and Real Ratio
slug: what-is-pipeline-coverage-in-sales
section: learn
primary_keyword: what is pipeline coverage in sales
secondary_keywords: pipeline coverage ratio, pipeline coverage formula, 3x pipeline coverage, good pipeline coverage ratio
cluster: fundamentals
type: lesson
meta_title: What Is Pipeline Coverage in Sales? Formula, Real Ratio
meta_description: Pipeline coverage in sales is open pipeline divided by the period's target. The formula, what the 3x rule assumes, and how to work it in deals, not dollars.
excerpt: Pipeline coverage is the value of your open deals divided by the revenue you have to close in the period. The ranking pages all give the 3x rule and a dollar example; this lesson shows what 3x assumes, works the formula in deals for a small team, and turns the ratio into the number that matters, deals entering per week.
original_angle: Unlike the pages ranking now, this one works the coverage formula in deals rather than dollars so a team without a CRM report can use it, states what the 3x rule assumes with the two sources that show it, turns the ratio into "qualified deals that must enter per week" for a LinkedIn-capped outbound team, gives a copy-paste coverage sheet and a coverage vs forecast coverage vs weighted pipeline table, and reports one first-hand pipeline with its limits.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-07
---
> [!SUMMARY]
> - Pipeline coverage is the value of your open deals divided by the revenue target for the period.
> - The common three-times rule assumes a one-in-three win rate and one sales cycle per period; use your own numbers.
> - A small team can work the formula in deals instead of dollars and get a usable answer in a minute.
> - The number to manage is deals entering the pipeline per week, because coverage today is a snapshot you cannot change this week.

**Pipeline coverage in sales is the total value of the open deals in your pipeline divided by the revenue you have to close in the same period, written as a ratio such as 3:1.** That is the short answer to "what is pipeline coverage in sales". Coverage of 3:1 means you have three dollars of open deals for every dollar of target, which is enough only if roughly one dollar in three closes before the period ends.

## Why does pipeline coverage matter?

Coverage matters because it is the earliest number that says whether a target is reachable, while there is still time to do something about it. Win rate and cycle length tell you what happened. Coverage, read at the start of a quarter, tells you whether the quarter can happen at all.

The pressure to know early is widespread. Jason Jordan's post on the Salesforce blog cites the 2023 State of Sales report finding that 72% of sellers expected to miss quota that year ([Salesforce blog](https://www.salesforce.com/blog/sales/pipeline-coverage/)). A seller who reads coverage in week one of the quarter finds out in week one; a seller who reads only the forecast finds out in week eleven.

Take a labelled hypothetical. Marrow Studio is a four-person Webflow agency that needs three new clients this quarter. Its founder has eight open proposals and feels fine. Last year she won one proposal in four, so eight proposals should produce two clients, not three; she is one deal short with twelve weeks to find it. That is what coverage tells her that the proposal count alone does not.

## How do you calculate pipeline coverage in sales?

Divide the value of open deals by the target for the period. Every ranking glossary states the formula the same way: HubSpot's example is $500,000 of pipeline against a $100,000 quarterly target, a 5:1 ratio ([HubSpot](https://www.hubspot.com/glossary/sales-pipeline-coverage)); DealHub's is $1,250,000 against $500,000, which is 2.5:1 ([DealHub](https://dealhub.io/glossary/pipeline-coverage/)).

Two decisions sit inside that division, and the glossaries skip both.

1. **Which deals count.** Only deals that passed your pipeline's entry rule, with an expected close date inside the period. A deal that closes next quarter covers next quarter. GitLab's handbook is the only ranking page that writes this down: it measures open pipeline against the remainder of the quarter's target and tracks it separately by stage ([GitLab handbook](https://handbook.gitlab.com/handbook/sales/field-operations/sales-strategy/analytics/pipeline-management-tools)).
2. **Which target.** The revenue still to close, not the original quota. If you have already booked a third of the quarter, coverage is open pipeline against the remaining two thirds.

### How do you work pipeline coverage in deals instead of dollars?

Most ranking pages assume a CRM report of pipeline value. A team of 1 to 200 people often has a handful of open deals of similar size, so count deals. The formula does not change: deals needed in the pipeline equals deals you must win divided by your win rate. monday's article gives the same relationship as a target ratio, ideal coverage equals one divided by win rate, so a 20% win rate needs 5:1 and a 50% win rate needs 2:1 ([monday CRM](https://mondaycrm.ai/blog/crm-and-sales/what-is-sales-pipeline-coverage/)).

Here is the sheet. Copy it, fill in the four inputs from your own last two quarters, and the last row is your answer.

| Line | What to write | Marrow Studio (hypothetical) |
|---|---|---|
| A. Deals to win this period | From the revenue target divided by your average deal size | 3 |
| B. Win rate from pipeline entry to signed | Signed deals divided by deals that entered, last two quarters | 1 in 4 |
| C. Deals needed in the pipeline | A divided by B | 12 |
| D. Deals open now that close in this period | Count them, by close date, not by hope | 8 |
| E. Coverage | D divided by C, or D divided by A as a multiple of target | 8 of 12 needed, so two thirds of the way there |
| F. Entries needed per week | (C minus D) divided by weeks left, plus one more for every deal that will go stale | 4 over 12 weeks, so about 1 every 3 weeks |

Line F is the one most pages never reach, and it is the only one a founder can act on this week.

## What does the three-times pipeline coverage rule assume?

The rule you will read on most pages, usually written 3x, is that pipeline should be three times the target. It is right for exactly one combination of inputs. Jason Jordan shows that coverage needed is quota divided by win rate divided by the number of sales cycles in the period, so 3x fits a 33% win rate with a one-year cycle, while a 10% win rate needs 10x and a 50% win rate needs 2x ([Salesforce blog](https://www.salesforce.com/blog/sales/pipeline-coverage/)). Storm Ventures reaches the same place from the quarterly side: 3x works for a 33% close rate on 90-day deals, a 20% close rate on 90-day deals needs 5x, and across 30 to 270-day cycles and 20% to 40% close rates the required coverage runs from 0.83x to 15x ([Storm Ventures](https://www.stormventures.com/blog-posts-and-rts/gtm-metric-1-will-i-make-the-quarter-do-we-have-enough-pipeline-coverage)).

The segment benchmarks are softer still. Outreach lists 3 to 5x for enterprise, 2.5 to 4x for mid-market and 2 to 3x for high-velocity SMB ([Outreach](https://www.outreach.ai/resources/blog/sales-pipeline-coverage-ratio)); forecastio gives the same three bands ([forecastio](https://forecastio.ai/blog/pipeline-coverage)); monday gives 4:1 to 6:1 for enterprise, 3:1 to 4:1 for mid-market and 2:1 to 3:1 for SMB ([monday CRM](https://mondaycrm.ai/blog/crm-and-sales/what-is-sales-pipeline-coverage/)). None of the three names a dataset behind the bands. Treat them as the range other people picked and use line C of the sheet instead.

> [!WARNING]
> Coverage can be too high. A pipeline at eight times target usually means deals that should have been marked lost are still open, which makes the forecast worse, not better. Several of the ranking pages say the same; the fix is the exit criteria from the [sales pipeline lesson](/learn/what-is-a-sales-pipeline), not a bigger number.

## Pipeline coverage vs forecast coverage vs weighted pipeline

Three numbers get called "coverage" in the same meeting. They answer different questions.

| Term | What is divided by the target | Answers | Source |
|---|---|---|---|
| Pipeline coverage | The full value of open deals closing in the period | Is there enough raw material? | [DealHub](https://dealhub.io/glossary/pipeline-coverage/) |
| Weighted pipeline coverage | Each deal's value multiplied by its stage probability, so a $100,000 deal at a 50% stage counts $50,000 | How much of that material is likely to close? | [Outreach](https://www.outreach.ai/resources/blog/sales-pipeline-coverage-ratio) |
| Forecast coverage | The forecast itself, built from historical win rates, as a share of target (a $600,000 forecast on a $1 million target is 60%) | Will we make the number on current evidence? | [Outreach](https://www.outreach.ai/resources/blog/sales-pipeline-coverage-ratio) |

Pipeline coverage is the first of these and the only one a small team needs weekly; Clay's glossary suggests a formal review weekly or every two weeks ([Clay](https://clay.com/glossary/pipeline-coverage)). Weighted coverage needs stage probabilities you can only trust after a few dozen closed deals, and forecast coverage is downstream of both.

## What does pipeline coverage look like for a small outbound team?

For a team that finds its deals on LinkedIn, coverage has a ceiling the ranking pages do not mention: the refill rate. Intentsly's own caps are 30 messages and 30 connection requests per LinkedIn account per day, 15 recommended, with up to 2 accounts per plan. Nobody adds a quarter's worth of qualified deals in a week by sending more, so line F of the sheet, entries per week, has to be reachable with the conversations you can actually start.

That moves the work from the ratio to the entry rule. A deal enters the pipeline when a person fits your [ideal customer profile](/learn/what-is-an-ideal-customer-profile) and has shown a [buying signal](/learn/what-is-a-buying-signal), such as posting about the problem or engaging with a competitor. Reading LinkedIn every morning to find those people is the manual version; Intentsly watches [keyword posts, post engagement and competitor followers on LinkedIn](/features/linkedin-signals) and scores each person against your profile, so the entries on line F come from people who did something this week rather than from a list.

One first-hand pipeline, with its limits. When we launched Intentsly we ran one pipeline on our own product: founders posting about cold outreach burnout were the entry rule, the AI SDR sent the LinkedIn connection requests and messages and held the conversation, and the system booked the demos. The result was 14 qualified demos in 14 days with zero manual outreach and a reply rate 4x our previous cold campaigns ([case study](/case-studies)). The case study records no coverage ratio, so it proves nothing about multiples; what it shows is that the entry rule and the refill rate were the parts we could move.

## How to use pipeline coverage this week

Three actions, in order, each under an hour.

1. **Count the deals that close this period.** Open each deal, write the expected close date in the buyer's words, and move anything with no date or a date outside the period out of the count. The deals that remain are line D. Most teams find the count is smaller than the pipeline they talk about.
2. **Fill the sheet with your own win rate.** Use signed deals divided by deals that entered the pipeline over the last two quarters, not a figure from a benchmark page. Line C minus line D is your gap; divide it by the weeks left for line F.
3. **Set a weekly entry target and a cadence to hit it.** Line F is a number of new qualified conversations per week. Decide where they come from, write the first message, and put the follow-ups in a [sales cadence](/learn/what-is-a-sales-cadence) so an entry does not quietly die after one reply. The [guide to setting up signal-based outbound](/guides/set-up-signal-based-outbound) covers the rest of the setup.

## Related lessons

[What is a sales pipeline?](/learn/what-is-a-sales-pipeline) defines the pipeline whose value coverage measures, with the entry rule and exit criteria. [What is a sales qualified lead?](/learn/what-is-a-sales-qualified-lead) covers the handoff that marks a deal's entry. [What is a buying signal?](/learn/what-is-a-buying-signal) explains the event most entry rules are built on. The [Learn index](/learn) lists the rest.

The fastest way to raise line F is to pick entry signals you can see: the free [Buying Signal Playbook](/signal-playbook) lists 12 buying signals worth chasing and 8 to ignore, each with the LinkedIn trigger that reveals it, so the deals entering your pipeline this week are people who did something rather than names you found.

## FAQ

### What is a good pipeline coverage ratio?

The one the formula gives for your win rate and cycle length. Coverage needed equals the target divided by your win rate, divided by how many sales cycles fit in the period, per [Jason Jordan on the Salesforce blog](https://www.salesforce.com/blog/sales/pipeline-coverage/). A one-in-three win rate with one cycle per period gives 3x; a lower win rate needs more, a shorter cycle needs less. Benchmarks by segment are other people's guesses.

### How do you calculate pipeline coverage in sales?

Divide the value of open deals expected to close in the period by the revenue still to close in that period. Count only deals that passed your pipeline's entry rule and have a close date inside the period. A small team can do the same sum in deals: deals open now divided by deals needed, where deals needed is deals to win divided by win rate.

### What is three-times pipeline coverage?

Open pipeline worth three times the target. The rule assumes about one dollar in three closes and that the whole pipeline turns over once in the period, which Storm Ventures shows fits a 33% close rate on 90-day deals ([Storm Ventures](https://www.stormventures.com/blog-posts-and-rts/gtm-metric-1-will-i-make-the-quarter-do-we-have-enough-pipeline-coverage)). With a different win rate or cycle, three is the wrong number.

### What is the difference between pipeline coverage and forecast coverage?

Pipeline coverage divides the full value of open deals by the target, so it measures raw material. Forecast coverage divides the forecast, which already applies historical win rates to that pipeline, by the target, so it measures the expected outcome. A team can have 4x pipeline coverage and 60% forecast coverage at the same time, as in [Outreach's example](https://www.outreach.ai/resources/blog/sales-pipeline-coverage-ratio).

### Should pipeline coverage be weighted?

Not until you have enough closed deals to trust a probability per stage, which for most small teams means a few dozen. Weighting a $100,000 proposal at 50% only helps if deals at proposal really close half the time ([Outreach](https://www.outreach.ai/resources/blog/sales-pipeline-coverage-ratio)). Before that, unweighted coverage against a strict close-date count is more honest than a weighted number built on guessed percentages.

