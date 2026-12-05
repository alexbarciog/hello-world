---
published_at: 2026-12-05T21:27:26.821851+02:00
title: What Is a Sales Pipeline? Stages, Exit Criteria and Coverage
slug: what-is-a-sales-pipeline
section: learn
primary_keyword: what is a sales pipeline
secondary_keywords: sales pipeline stages, sales pipeline vs sales funnel, pipeline coverage, sales pipeline definition
cluster: fundamentals
type: lesson
meta_title: What Is a Sales Pipeline? Stages, Exit Criteria, Coverage
meta_description: A sales pipeline is the list of open deals that passed an entry rule, tracked by stage. Definition, five stages with exit criteria, why 3x coverage misleads.
excerpt: A sales pipeline is the list of deals you are working, tracked by stage. The ranking definitions skip the two decisions that make it useful: what lets a deal in, and what has to be true before it moves. This lesson gives both as a copy-paste sheet, plus the coverage maths behind the 3x rule.
original_angle: Unlike the pages ranking now, this one defines a sales pipeline as a list of deals that passed an entry rule, gives the entry rule and the exit criteria for each stage as a copy-paste sheet, shows with the coverage formula why the 3x rule is wrong for most small teams, puts pipeline next to funnel, process and forecast in one table, and reports one first-hand pipeline (14 demos in 14 days) with its limits stated.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-05
---
> [!SUMMARY]
> - A sales pipeline is the list of open deals you are working, each sitting in one named stage.
> - The stages only mean something once you write an entry rule and an exit criterion for each one.
> - The common coverage rule of thumb fits one win rate and one cycle length; use the formula with your own numbers.
> - This week: write the entry rule, write five exit criteria, count your open deals by stage.

**A sales pipeline is the list of deals a seller is actively working, with each deal placed in one named stage between first contact and a signed agreement.** That is the short answer to "what is a sales pipeline". The ranking pages call it "a visual representation" of where prospects are, which is true and not very useful. What makes a pipeline worth keeping is two decisions the definitions skip: what earns a deal a place in stage one, and what has to be true before it moves.

## Why does a sales pipeline matter?

A pipeline matters because it turns "how are sales going?" into a question with a countable answer. Without one, the answer lives in a rep's head, next week's revenue is a guess, and the person running outbound cannot tell whether the problem is too few conversations or too many that stall.

The time pressure is real. Salesforce's fifth State of Sales survey, 7,775 sales professionals polled in late 2022, found reps spend 28% of their week actually selling ([Salesforce](https://www.salesforce.com/news/stories/sales-research-2023/)). A pipeline is how the other 72% gets spent on the right deals rather than on whichever one emailed last.

Managing it also seems to pay, with the usual caution about an old and small study. A 2015 survey of 62 B2B companies by Vantage Point Performance and the Sales Management Association found 44% rated themselves ineffective at managing their pipeline, companies with a formally defined sales process reported 18% higher revenue growth than those without one, and companies whose managers spent at least three hours a month on pipeline management reported 11% higher growth ([CustomerZone360 on the Vantage Point survey](https://www.customerzone360.com/inside-sales-lead-management/articles/399607-vantage-point-outlines-three-best-practices-sales-pipeline.htm)). Self-reported, mostly large companies, a decade old; the direction still matches what most small teams see once they write the stages down.

```stats
28% | of a rep's week spent selling, Salesforce State of Sales (7,775 respondents, 2022) | https://www.salesforce.com/news/stories/sales-research-2023/
44% | of 62 surveyed B2B companies rated their pipeline management ineffective (2015) | https://www.customerzone360.com/inside-sales-lead-management/articles/399607-vantage-point-outlines-three-best-practices-sales-pipeline.htm
18% | higher reported revenue growth with a formally defined sales process (same survey) | https://www.customerzone360.com/inside-sales-lead-management/articles/399607-vantage-point-outlines-three-best-practices-sales-pipeline.htm
```

Take a labelled hypothetical. Harbourline Payroll sells payroll software to construction firms, and its founder has "about fifteen things going on": three real proposals, five people who replied once in September, seven names she means to contact. A pipeline would say three deals in proposal, two in meeting, none in qualification, and seven names that are not deals yet, which changes what she does on Monday.

## How does a sales pipeline work?

A sales pipeline works as a set of stages, an entry rule that admits a deal to the first stage, and an exit criterion for each stage that must be true before the deal moves. IBM, TechTarget and Salesforce list six or seven stages that begin with "prospecting" ([IBM](https://www.ibm.com/think/topics/sales-pipeline), [TechTarget](https://www.techtarget.com/enterprise-software/definition/What-is-a-sales-pipeline), [Salesforce](https://salesforce.com/eu/resources/articles/sales-pipeline)). Prospecting is work, not a deal, so in the sheet below it sits outside the pipeline and feeds it.

Here is a five-stage sheet sized for a company of 1 to 200 people that runs its own outbound. Copy it, then change the exit criteria to match how your buyers actually decide.

| Stage | A deal enters when | A deal leaves when (exit criterion) | Typical stall |
|---|---|---|---|
| 0. Prospect (outside the pipeline) | A person matches your ideal customer profile | They do something observable: post about the problem, comment on a competitor, change jobs, reply to you | Treating this list as the pipeline |
| 1. Qualified | The entry rule is met (below) | You have confirmed need, who decides and a rough timing, in their words | "Qualified" means "replied once" |
| 2. Meeting | A discovery call or demo is on the calendar | The call happened and a next step with a date was agreed | Demo done, no next step |
| 3. Proposal | A written offer with a price has been sent | The decision maker has read it and raised their objections or none | Sent to a champion, never reaches the buyer |
| 4. Commitment | Terms are agreed verbally or by email | The agreement is signed or the deal is marked lost with a reason | "Waiting on legal" for months |

Two rules make the sheet work. A deal moves only when the exit criterion is true, never because time passed or the rep feels good about it. A deal that stops meeting its criterion goes back a stage or out of the pipeline with a loss reason, which is what keeps the count honest.

### What is the entry rule?

The entry rule is the test a person has to pass to become a deal in stage one, and it is the decision most pipelines never make. The ranking pages start at "prospecting", so anyone a rep added from a list counts as pipeline. That is why a pipeline of 200 "leads" can produce no revenue: most of it is a contact list wearing a pipeline's clothes.

The simplest entry rule that works for small outbound teams is a [buying signal](/learn/what-is-a-buying-signal) plus fit: the person matches the ideal customer profile and has done something observable that suggests the problem is live, such as posting a question, commenting on a competitor's post, following a competitor's page or starting a new role. Finding those people by hand means reading LinkedIn every morning; Intentsly watches [keyword posts, post engagement and competitor followers on LinkedIn](/features/linkedin-signals) and scores each person against your profile, so the entry rule is checked for you and the pipeline fills with people who did something this week.

One first-hand example, with its limits. When we launched Intentsly we ran one pipeline on our own product: founders posting complaints about cold outreach burnout were the entry rule, the AI SDR sent the LinkedIn connection requests and messages and held the conversation, and demos were booked by the system. The result was 14 qualified demos in 14 days with zero manual outreach and a reply rate 4x our previous cold campaigns ([case study](/case-studies)). That is one company over two weeks, so it shows the entry rule worked for us and says nothing about your market.

> [!TIP]
> Write the entry rule as one sentence a new hire could apply without asking you. "Matches the profile and has posted, commented or changed jobs in the last 14 days" is a rule. "Seems interested" is not.

## How do you measure a sales pipeline?

Four numbers describe a pipeline: how many deals sit in each stage, the share that moves from one stage to the next, the average days a deal spends in each stage, and the win rate from stage one to signed. Every ranking page names these; the one most pages get wrong is coverage.

Pipeline coverage is the value of open pipeline divided by the revenue target for the period, and the rule you will read everywhere is that it should be 3x. Jason Jordan's post on the Salesforce blog shows the catch: coverage needed equals quota divided by win rate, divided by how many times the pipeline turns over in a year, so 3x is right only when the win rate is 33% and the cycle is one year, and a rep with a 10% win rate needs 10x ([Salesforce blog](https://www.salesforce.com/blog/sales/pipeline-coverage/)). Storm Ventures reaches the same place from the quarterly side: 3x fits a 33% close rate on 90-day deals, while a 90-day cycle at a 20% close rate needs 5x ([Storm Ventures](https://www.stormventures.com/blog-posts-and-rts/gtm-metric-1-will-i-make-the-quarter-do-we-have-enough-pipeline-coverage)). Put your own win rate and cycle length in and the number is rarely three.

For a small team running outbound on LinkedIn there is a second constraint the coverage pages skip: how fast the pipeline can refill. Intentsly's own caps are 30 messages and 30 connection requests per LinkedIn account per day, 15 recommended, with up to 2 accounts per plan, so nobody adds 200 qualified deals in a week by sending harder. The measure that matters is deals entering stage one per week against the number the formula says you need, which is why the entry rule and the [sales cadence](/learn/what-is-a-sales-cadence) behind it count for more than the CRM.

## Sales pipeline vs sales funnel vs sales process vs forecast

The ranking pages agree that a pipeline is the seller's view and a funnel is the buyer's, and most teams can leave it there ([Nutshell](https://www.nutshell.com/blog/sales-pipeline-vs.-funnel/)). Keeping four terms apart still helps when someone asks "what does the pipeline look like?" and means three different things.

| Term | What it is | Unit | Answers the question |
|---|---|---|---|
| Sales pipeline | The open deals, each in a stage | Deals, right now | What are we working and where is each one stuck? |
| Sales funnel | How many people move from one stage to the next, drawn as narrowing volumes | A cohort over time | Where do we lose people, and at what rate? |
| Sales process | The stages, entry rule and exit criteria themselves | A document | What does a deal have to do to move? |
| Forecast | Pipeline value weighted by stage win rates and dates | Money, by period | What will close this quarter? |

The process is the rulebook, the pipeline is the current state, the funnel is the history of that state, and the forecast is the pipeline with probabilities attached. The lesson on [what a sales qualified lead is](/learn/what-is-a-sales-qualified-lead) covers stage one's handoff; the lesson on [what a discovery call is](/learn/what-is-a-discovery-call-in-sales) covers stage two's exit criterion.

## How to use a sales pipeline this week

Three actions, each under an hour, in this order.

1. **Write the entry rule.** One sentence, with the profile fit and the observable event, and a time window. Move everyone in your current "pipeline" who does not pass it back to the prospect list; the number that remains is your real pipeline. The [guide to setting up signal-based outbound](/guides/set-up-signal-based-outbound) shows how to make the event part of the rule.
2. **Write five exit criteria.** Use the sheet above, then edit each criterion until it describes something you can see in an email, a calendar or a signed document. Review every open deal against them once and move the ones that fail.
3. **Count by stage and date.** For each stage, write the number of deals and the date the oldest one entered. Then put your win rate and cycle length in the coverage formula from the Salesforce post above and compare the answer to what you have. The gap tells you whether this week's job is more entries or faster exits.

## Related lessons

[What is sales prospecting?](/learn/what-is-sales-prospecting) covers the work that feeds stage one. [What is a buying signal?](/learn/what-is-a-buying-signal) defines the event most entry rules are built on. [What is a sales cadence?](/learn/what-is-a-sales-cadence) covers the follow-up that moves a deal from entry to meeting. The [Learn index](/learn) lists the rest.

The fastest way to write an entry rule is to pick the signals from the free [Buying Signal Playbook](/signal-playbook): 12 buying signals worth chasing and 8 to ignore, each with the LinkedIn trigger that reveals it, so stage one fills with people who did something rather than people you found.

## FAQ

### What are the stages of a sales pipeline?

Most definitions list six or seven: prospecting, qualification, first contact or meeting, proposal, negotiation, close, and sometimes post-sale. A smaller team does better with five, with prospecting kept outside the pipeline as the work that feeds it: qualified, meeting, proposal, commitment, and signed or lost. Fewer stages with clear exit criteria beat more stages with none.

### What is the difference between a sales pipeline and a sales funnel?

A pipeline is the seller's list of open deals and the stage each one is in, so it describes the present. A funnel is the count of people who moved from each stage to the next over a period, drawn as narrowing volumes, so it describes the past. You manage the pipeline deal by deal; you read the funnel to find which stage leaks.

### How many deals should be in a sales pipeline?

Enough that the open value, multiplied by your win rate and divided by how often the pipeline turns over, covers the target. The common 3x rule only fits a 33% win rate with a one-year cycle, per the [coverage formula on the Salesforce blog](https://www.salesforce.com/blog/sales/pipeline-coverage/); a lower win rate needs more, a shorter cycle needs less. Start from your own two numbers rather than the rule of thumb.

### What is the difference between a sales pipeline and a sales process?

The sales process is the rulebook: the stages, the entry rule and the exit criterion for each stage, written down once. The sales pipeline is the current state of deals moving through that rulebook. Two reps can share one process and have very different pipelines, which is the point: the process makes their pipelines comparable.
