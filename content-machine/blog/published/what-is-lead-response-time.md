---
published_at: 2026-12-01T21:27:11.106276+02:00
title: What Is Lead Response Time? Formula, Benchmarks and Limits
slug: what-is-lead-response-time
section: learn
primary_keyword: what is lead response time
secondary_keywords: lead response time definition, lead response time formula, speed to lead, average lead response time, lead response time benchmark
cluster: fundamentals
type: lesson
meta_title: What Is Lead Response Time? Formula, Benchmarks and Limits
meta_description: Lead response time is the gap between a lead's first action and your first reply. The formula, where the 5-minute numbers come from, and targets per lead type.
excerpt: A definition of lead response time by when the clock starts and stops, a five-column sheet to measure it, the five studies everyone quotes with their sample sizes, and targets per lead type instead of one five-minute rule.
original_angle: Unlike the pages ranking now, this one defines lead response time by when the clock starts and stops for three kinds of lead (a form, a referral, a public buying signal), puts the five studies everyone quotes in one table with their sample size and what each measured, gives a five-column measurement sheet and three numbers to report instead of an average, and sets targets per lead type.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-01
---
> [!SUMMARY]
> - Lead response time is the gap between the moment a lead does something and the moment a person on your side replies to them.
> - Measure it from the lead's action, not from when the lead reached your inbox, and report the median and the slowest tenth, not the average.
> - The famous "5 minutes" and "21 times" figures come from one 2007 study of six companies' call logs; the effect is real, the ratios are not yours.
> - A public post from a buyer is a lead too, and its clock started when they posted.

**Lead response time is the time between a lead's first action, such as submitting a form, replying to a message or posting that they need help, and the first reply from a person on your team.** That is the short answer to "what is lead response time". It is measured per lead and reported as a median across leads, and it matters because the lead's attention is highest at the moment they acted and falls from there. The number is only useful if everyone agrees when the clock starts.

## Why does lead response time matter?

Lead response time matters because the person who just acted is, at that moment, thinking about the problem you solve, and a few hours later they are thinking about something else. Every study of the metric finds the same shape: the odds of reaching and qualifying a lead fall quickly with each hour of delay. The disagreement is only about how steep the fall is.

The most-quoted numbers come from a 2007 study by InsideSales and Dr. James Oldroyd of MIT, which analysed three years of call logs from six companies, covering more than 15,000 web leads and 100,000 call attempts. It found that calling a lead within 5 minutes rather than 30 minutes raised the odds of making contact 100x and the odds of qualifying the lead 21x, and that the odds of contact fell more than 10x within the first hour ([Lead Response Management Study, 2007](https://www.mortech.com/hs-fs/hub/25649/file-13535879-pdf/docs/mit_study.pdf)). Six companies' phone data from two decades ago is a narrow base for a universal rule, but the direction has held in every audit since.

Most companies do not get close. In Drift's 2017 secret-shopper test of 433 B2B SaaS companies, 7% replied within five minutes and 55% had not replied after five business days ([Drift Lead Response Survey, 2017](https://medium.com/marketing-102/we-tested-the-response-times-of-433-sales-teams-here-are-the-results-ef2fd005072e)). In Workato's 2026 test of 114 B2B companies, only one sent a personalised email within five minutes, the average email took 11 hours 54 minutes, and 31% of companies ever picked up the phone ([Workato, 2026](https://workato.com/the-connector/lead-response-time-study)).

A labelled example (hypothetical, not a customer): a founder sells payroll software to restaurant groups. A head of operations requests a demo at 10:14 on Tuesday and the founder replies on Thursday morning, a lead response time of about 45 hours. By then the operations lead has booked a call with the vendor who replied at 10:20.

## How do you calculate lead response time?

Lead response time for one lead is the timestamp of your first human reply minus the timestamp of the lead's action. Across many leads, report the median, not the average: one lead answered after a long weekend drags an average up and hides the fact that most leads were answered in twenty minutes. The hard part is agreeing on the two timestamps.

| Lead type | Clock starts when | Clock stops when |
|---|---|---|
| Inbound form or demo request | The lead submits the form | A person sends a reply the lead can answer (not the auto-confirmation) |
| Reply to your outreach | The lead's reply lands | Your next message, in the same thread |
| Referral or introduction | The introducer's email or message arrives | Your first message to the referred person |
| Public buying signal (a post asking for help, a comment on a competitor's post) | The post or comment is published | Your first message or comment to that person |
| Event or webinar sign-up | The registration | A personal follow-up, not the platform's reminder |

Two rules keep the numbers honest. First, an automated confirmation does not stop the clock; a reply the lead can respond to does. Second, measure from the lead's action, not from when the lead appeared in your CRM, because the gap between the two is a routing problem you should be able to see. LeanData's April 2026 guide makes the same split, calling the first part lead processing time and the second part rep response time ([LeanData, 2026](https://www.leandata.com/blog/lead-response-time/)).

A five-column sheet is enough to measure it. Add one row per lead:

| Column | What goes in it |
|---|---|
| Lead | Name and where they came from (form, reply, referral, post, event) |
| Action at | Timestamp of the lead's action, in one time zone |
| First reply at | Timestamp of the first human reply |
| Response time | First reply at minus Action at, in minutes |
| Inside target? | Yes or no against the target for that lead type (next section) |

From that sheet report three numbers each week: the median response time, the slowest tenth (sort the column and read the value one-tenth from the bottom), and the share of leads inside their target. The slowest tenth is where the after-hours and weekend leads live, and it is usually the number that explains lost deals.

> [!NOTE]
> Leads arriving when nobody is working are the main reason medians look fine while deals leak. If you run a one-person sales function, decide in advance what happens to a Friday-evening demo request, because "Monday morning" is a 60-hour response time.

## What is a good lead response time?

A good lead response time is under five minutes for a demo request or pricing enquiry, within the hour for a reply to your own outreach or a referral, and within the same business day for a content download or an event sign-up. One target for every lead type is a mistake: a person asking for a demo has decided to talk to vendors this week, while a person who downloaded a checklist may have no project at all.

The benchmarks on the ranking pages mostly trace back to a handful of audits, so it helps to see what each one measured before you adopt its number.

| Study | Sample | What it measured | Headline finding |
|---|---|---|---|
| [InsideSales and MIT, 2007](https://www.mortech.com/hs-fs/hub/25649/file-13535879-pdf/docs/mit_study.pdf) | 6 companies, 15,000+ leads, 3 years of call logs | Odds of contact and qualification by minutes to first call | 5 minutes vs 30 minutes: contact odds 100x, qualification odds 21x |
| [HBR audit, 2011, as summarised by Cience](https://www.cience.com/programmable-revenue/issue-01/the-42-hour-problem/) | 2,241 US companies, one test lead each | Whether and when companies responded at all | 37% within an hour, 23% never; the "42 hours" is an average among those that did reply |
| [InsideSales ResponseAudit, 2012](https://www.insidesales.com/responseaudit-research-aa-isp-2012/) | Five years of customer audits, size not stated | Time to first response | About 47 hours average, median under 3 hours, email used in 87% of responses |
| [InsideSales audit via HubSpot](https://blog.hubspot.com/sales/average-lead-response-time-sales-data) | Not stated | Time to first call, follow-up attempts | Median first call 3 hours 8 minutes, 47% never responded, median one attempt |
| [Drift, 2017](https://medium.com/marketing-102/we-tested-the-response-times-of-433-sales-teams-here-are-the-results-ef2fd005072e) | 433 B2B SaaS companies, secret shopper | Whether companies replied within 5 minutes and 5 days | 7% within 5 minutes, 55% not within 5 business days |
| [Workato, 2026](https://workato.com/the-connector/lead-response-time-study) | 114 B2B companies, demo requests | Time to personalised email and to a phone call | 1 of 114 emailed within 5 minutes, average email 11 h 54 min, 31% ever called |

Two things stand out. The conversion ratios (100 times, 21 times) come from one phone-based dataset nearly twenty years old, so quote them as a direction, not a forecast for your funnel. The audits of real companies agree that most firms take hours or days, so replying inside an hour already puts you ahead of most vendors your lead contacted that day.

> [!TIP]
> Set the target per lead type and track the share of leads inside it. "Median 22 minutes" sounds good until you learn that every demo request arriving after 17:00 waited until the next day.

## Lead response time vs speed to lead vs follow-up cadence

Three terms get used as one, and each measures a different thing. Speed to lead is the same metric with a vendor's name on it, usually narrowed to inbound forms. Follow-up cadence is what happens after the first reply.

| | Lead response time | Speed to lead | Follow-up cadence |
|---|---|---|---|
| Measures | Time from the lead's action to the first human reply | The same, usually for inbound forms only | The sequence of attempts after the first reply |
| Unit | Minutes, per lead; median across leads | Minutes, per lead | Attempts, channels and spacing over days |
| Answers the question | Did we reply while they were paying attention? | Did we reply to the form fast? | Did we keep going when the first reply got no answer? |
| Owned by | Whoever sees the lead first, often a founder or SDR | Marketing operations or sales operations | The seller working the lead |
| Common failure | Clock measured from CRM entry, not from the lead's action | Treated as the whole job; one fast reply then silence | Started without a first fast reply, so every attempt is cold |

The metrics belong together. A fast first reply gets attention; the [sales cadence](/learn/what-is-a-sales-cadence) keeps it when that reply goes unanswered, and the HubSpot write-up above found the median company made exactly one attempt. A [warm lead](/learn/what-is-a-warm-lead) that got one fast reply and then silence went cold for no reason.

## Does lead response time apply to outbound and buying signals?

Yes, and the clock is stricter. A person who posts on LinkedIn that they are looking for a bookkeeper, or who comments on a competitor's launch post asking about pricing, has acted in public, and every vendor who sees the post is a competitor for the reply. Nobody collects that lead into a CRM for you, so the response time runs from the moment of the post, whether or not you noticed it.

Two things change in practice. The first reply is a comment or message on the post itself and refers to what they said, not to your product. And the sheet needs a "found at" timestamp next to "action at", because the delay between a buyer posting and you seeing it is usually the whole problem.

```message
Saw your post this morning asking for a payroll tool that handles tips across three locations. We do exactly that for restaurant groups. Want me to send a two-minute walkthrough, or is a call easier?
```

Watching posts and replying inside the window is the manual part, and [Intentsly's AI SDR](/features/ai-sdr) replies on LinkedIn to the people its signals surface, holds the conversation and sends your calendar link, so the clock on a public signal does not wait for your next login. When we launched Intentsly we ran it this way, targeting founders who had just posted about cold outreach burnout: 14 qualified demos in 14 days with zero manual outreach, a reply rate 4x our previous cold campaigns, and most of those leads came from signals caught in real time (see [case studies](/case-studies)). The timing was the campaign.

## How to use lead response time this week

Three actions, each under an hour:

1. **Start the sheet.** Open a sheet with the five columns above and back-fill the last 20 leads from your inbox, CRM and LinkedIn messages. Write the median and the slowest tenth at the top. Most founders find the slowest tenth is measured in days.
2. **Set one target per lead type.** Five minutes for demo requests, one hour for replies and referrals, same business day for downloads and sign-ups, same day for public buying signals. Add the "Inside target?" column and count the yeses.
3. **Fix the clock, not the people.** For each lead outside its target, note where the time went: not seen, seen but routed to the wrong person, seen and parked. Not-seen leads need an alert or a tool; parked leads need a rule about who replies when the usual person is out.

If step 1 shows that your fastest replies go to form fills and your slowest go to buyers posting in public, the free [Buying Signal Playbook](/signal-playbook) lists 12 buying signals worth chasing and 8 to ignore, with the LinkedIn trigger and a reply script for each, so the public leads get answered as fast as the forms.

## Related lessons

- [What is a buying signal?](/learn/what-is-a-buying-signal) The public action whose clock starts when the buyer posts.
- [What is a warm lead?](/learn/what-is-a-warm-lead) What a fast reply protects and a slow one loses.
- [What is lead qualification?](/learn/what-is-lead-qualification) What the first reply is trying to establish.

More definitions are in the [Learn index](/learn).

## FAQ

### What is lead response time in simple terms?
Lead response time is how long a lead waits between doing something that shows interest, such as requesting a demo, replying to your message or posting that they need help, and getting a reply from a real person on your team. It is measured per lead in minutes and reported as a median across leads, with the slowest leads tracked separately.

### How do you calculate lead response time?
Subtract the timestamp of the lead's action from the timestamp of your first human reply, in minutes, for each lead. Then report the median across leads, the slowest tenth, and the share inside the target for that lead type. Measure from the lead's action, not from when the lead reached your CRM, and do not count automated confirmations as a reply.

### What is the 5-minute lead response rule?
The five-minute rule comes from a 2007 study by InsideSales and MIT of six companies' call logs covering more than 15,000 web leads, which found contact odds 100x higher and qualification odds 21x higher when leads were called within 5 minutes rather than 30 ([Lead Response Management Study](https://www.mortech.com/hs-fs/hub/25649/file-13535879-pdf/docs/mit_study.pdf)). Treat it as a target for demo requests, not every lead.

### What is a good lead response time?
Under five minutes for demo requests and pricing enquiries, within an hour for replies to your outreach and for referrals, and the same business day for downloads, event sign-ups and public buying signals. Audits of real companies find most take hours or days: Drift found 7% of 433 SaaS firms replied within five minutes ([Drift, 2017](https://medium.com/marketing-102/we-tested-the-response-times-of-433-sales-teams-here-are-the-results-ef2fd005072e)).

### What is the average lead response time?
It depends on who measured and how. Workato's 2026 test of 114 B2B companies found an average of 11 hours 54 minutes to a personalised email ([Workato, 2026](https://workato.com/the-connector/lead-response-time-study)), while an InsideSales audit reported a median first call of 3 hours 8 minutes and 47% of companies never responding ([HubSpot](https://blog.hubspot.com/sales/average-lead-response-time-sales-data)). Averages hide the leads nobody answered.

### Does lead response time matter for outbound sales?
Yes. When a buyer posts in public that they need something, or replies to your message, the clock starts at their action, and every vendor who saw it competes for the reply. Track a "found at" timestamp next to "action at" for these leads, because the gap between a buyer posting and you noticing is usually where the time goes.
