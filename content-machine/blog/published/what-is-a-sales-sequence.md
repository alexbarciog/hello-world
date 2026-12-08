---
published_at: 2026-12-08T21:27:27.122344+02:00
title: What Is a Sales Sequence? The Five Fields and a Spec Sheet
slug: what-is-a-sales-sequence
section: learn
primary_keyword: what is a sales sequence
secondary_keywords: sales sequence definition, sales sequence vs sales cadence, sales sequence example, sales sequence steps, outbound sales sequence
cluster: outbound
type: lesson
meta_title: What Is a Sales Sequence? Definition, Fields and Example
meta_description: A sales sequence is the ordered set of outreach steps a tool runs for one prospect. See the five fields every sequence stores, an example and a spec sheet.
excerpt: A sales sequence is the saved, tool-run version of a cadence, and every sequencing tool stores the same five fields. This lesson defines the term from the vendors' own documentation, shows a labelled example, puts sequence next to cadence, campaign and workflow, and gives a spec sheet to fill in before you open a tool.
original_angle: Unlike the pages ranking now, this one defines a sales sequence as the five fields every sequencing tool stores (enrollment, steps, delays, conditions, exits) and shows those fields from the vendors' own documentation (HubSpot's unenrollment list, Dynamics 365 step types, Reply.io execution rules) rather than glossary prose. It gives a one-page spec sheet and a labelled example sequence the reader can copy, states what the touch-count data actually measured (Yesware tracked phone and email only and analysed six touches), names LinkedIn's daily volume as a design constraint no ranking page mentions, and shows what changes when the enrollment field is a LinkedIn signal instead of a list, with one first-hand number labelled as one company over two weeks.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-08
---
> [!SUMMARY]
> - A sales sequence is the ordered set of outreach steps, with delays and exit rules, that a tool runs for one prospect.
> - Every sequencing tool stores the same five fields: enrollment, steps, delays, conditions and exits.
> - Most sequences go wrong in the first field and the last one, not in the messages between them.
> - Copy the spec sheet below, fill in the five fields, then build it in whatever tool you use.

**A sales sequence is the ordered set of outreach steps, each with a channel, a message and a wait time, that a sales tool runs for one prospect until that prospect replies, books a meeting or reaches the last step.** That is the short answer to "what is a sales sequence". The word comes from the software: HubSpot and Dynamics 365 call the object a sequence, Salesloft calls the same thing a cadence, and most glossaries treat the two words as synonyms.

## Why does a sales sequence matter?

A sequence matters because it moves follow-up out of a rep's memory and into a rule. Without one, the typical prospect gets a single message; with one, the second, third and fourth attempts go out whether or not anyone remembered. The tracked data says those later attempts are where replies come from: Yesware's analysis of 33 million email activities from eight technology companies found its best-performing cadence had six touches over about two weeks ([Yesware](https://www.yesware.com/blog/sales-cadence/)).

Take a labelled hypothetical. Halden Payroll sells payroll software to restaurant groups with 20 to 80 staff. Its founder sends 150 first messages in a week and follows up with the dozen people he happens to remember. A sequence would have followed up with all 150 on the days he chose, and stopped for the nine who replied.

## How does a sales sequence work?

A sequence works as five fields that the tool stores and runs. The glossary pages describe the output, touches spread over days; the vendors' own documentation shows the fields that produce it, and they are the same in every tool.

| Field | What it holds | Where you can see it in the tools |
|---|---|---|
| Enrollment | Who enters the sequence, and what counts as day 1 | Reply.io paces step 1 with a "max new daily contacts" setting, so a fixed number of people start each day ([Reply.io docs](https://how.reply.io/behavior/sequence-execution.md)) |
| Steps | The ordered list of actions: email, call, task, LinkedIn | Dynamics 365 groups them as steps, conditions, commands and LinkedIn activities ([Microsoft Learn](https://learn.microsoft.com/en-us/dynamics365/sales/create-and-activate-a-sequence)) |
| Delays | The wait before each step | Reply.io's default delays for new steps are 0, 2, 4, 7, 9 and 11 days, and weekends count ([Reply.io docs](https://how.reply.io/behavior/sequence-execution.md)) |
| Conditions | Branches that change the next step based on a result | Dynamics 365 condition steps branch on whether a completed activity met its condition ([Microsoft Learn](https://learn.microsoft.com/en-us/dynamics365/sales/create-and-activate-a-sequence)) |
| Exits | What removes the prospect before the last step | HubSpot unenrolls a contact on a reply, a booked meeting, an unsubscribe, a bounce or completion ([HubSpot Knowledge Base](https://knowledge.hubspot.com/sequences/unenroll-from-sequence)) |

Two of these fields decide almost everything, and they are the two the day-by-day templates skip. Enrollment decides whether the first line can say anything about the prospect. Exits decide whether a reply stops the machine, which is the line between a sequence and spam.

### What should the exit rules be?

Start from HubSpot's list, because it is the most complete one a vendor publishes. A contact leaves the sequence when they reply from any address, when anyone at their company replies if that option is on, when they book a meeting through a link in the sequence, when they unsubscribe, when their email bounces, or when they finish the last step ([HubSpot Knowledge Base](https://knowledge.hubspot.com/sequences/unenroll-from-sequence)). Whatever tool you use, check that it covers those six, then add a seventh of your own: a clear "no" in a LinkedIn reply, which no tool reads for you.

> [!WARNING]
> A reply stops the sequence only if the tool watches the same channel it sends on. A sequence that emails and messages on LinkedIn but detects only email replies will keep sending to people who already answered on LinkedIn. Check which channels your tool's reply detection covers before you turn on a multichannel sequence.

## What does a sales sequence look like?

Here is a six-step sequence for Halden Payroll, labelled as an example, for a prospect who entered on a LinkedIn signal: an operations director who commented on a post about payroll errors. Days are counted from enrollment.

| Step | Day | Channel | What it does |
|---|---|---|---|
| 1 | 0 | LinkedIn connection request | A note that quotes the comment |
| 2 | 2 | LinkedIn message | One question about the payroll error problem |
| 3 | 5 | Email | A short note with one relevant example, if no reply yet |
| 4 | 8 | LinkedIn | A comment on the prospect's latest post, no pitch |
| 5 | 12 | Email | One useful link, and a line saying you will stop |
| 6 | 14 | Exit | Marked finished; re-enter only on a new signal |

```message
Saw your comment on the payroll errors thread. We work with restaurant groups your size on exactly that. Does it happen at every pay run, or only when someone's hours change?
```

Condition on step 2: if the connection request from step 1 is still pending, skip the LinkedIn message and go straight to the email. Exit on any reply. The sequence is short because enrollment did the work: the prospect raised the subject, so the first line has something to quote and fewer attempts are needed.

The same six steps for a prospect pulled from a list would need a different first line, since there is nothing to quote, and would usually run longer. Yesware's data put the best cadence at six touches but only analysed the first six touches of each campaign, and the average campaign in its set ran 7.56 touches, so treat six as a floor the study could not see past rather than an optimum ([Yesware](https://www.yesware.com/blog/sales-cadence/)). Apollo's own guidance is 6 to 12 touchpoints over 2 to 4 weeks, and it cites no dataset for that range ([Apollo](https://www.apollo.io/insights/how-many-touchpoints-should-an-outbound-sales-sequence-have)).

## Sales sequence vs sales cadence vs campaign vs workflow

The ranking pages disagree with each other on sequence versus cadence. HubSpot says a sequence is the specific set of steps for one goal and a cadence is the broader rhythm set by leadership ([HubSpot](https://blog.hubspot.com/sales/sales-sequence)); Revenue.io says the two usually mean the same thing ([Revenue.io](https://www.revenue.io/inside-sales-glossary/what-is-a-sales-sequence)); DealHub lists cadence as a synonym ([DealHub](https://dealhub.io/glossary/sales-sequence/)). Use the word your tool uses, and keep the four neighbouring terms apart by scope.

| Term | What it is | Scope | How to tell it apart |
|---|---|---|---|
| Sales sequence | The ordered steps, delays and exits a tool runs for one prospect | One prospect, two to four weeks | It has an enrollment rule and an exit list |
| Sales cadence | The rhythm of attempts: how many, how far apart, on which channels | The same prospect, as a plan | It can exist on paper; a sequence lives in a tool |
| Campaign | One sequence sent to one batch of prospects with one message theme | A batch, with a start and an end date | It is measured as a group, such as reply rate per campaign |
| Workflow | Automation that acts on records: update a field, assign an owner, start a sequence | Any CRM object, any time | It does not talk to prospects by itself |

The [lesson on sales cadences](/learn/what-is-a-sales-cadence) covers the rhythm side: spacing, progression and four stop rules. This lesson covers the saved object that runs it.

## How do you use a sales sequence this week?

Three actions, each under an hour.

1. **Fill in the spec sheet before you open a tool.** Five rows: enrollment (who enters and what day 1 is), steps (channel and purpose of each), delays (days between steps), conditions (what changes the path), exits (what removes someone). If the enrollment row says "names from a list", write a second version where it says "did something on LinkedIn this week" and decide which one you will run. The [guide to setting up signal-based outbound](/guides/set-up-signal-based-outbound) shows how to build that enrollment rule.
2. **Write the first message for each enrollment type.** A signal-enrolled prospect gets a first line that quotes the signal; a list-enrolled prospect gets a first line about their company and nothing about themselves. The [guide to writing a LinkedIn outreach message](/guides/write-linkedin-outreach-message) has first-line patterns for each entry event.
3. **Run it on 15 prospects and count exits by reason.** Enter 15 people on one day, run every step, and record why each person left: reply, meeting, no, bounce, finished. After two weeks the exit list tells you whether your later steps earn anything in your market, which no vendor's benchmark can tell you.

LinkedIn is where the enrollment field meets a daily budget. Intentsly's own safety caps are 30 messages and 30 connection requests per LinkedIn account per day, with 15 recommended, and up to 2 accounts per plan, so a LinkedIn sequence is designed around roughly 15 new enrollments a day rather than a list of 500. Filling those 15 slots with people who did something this week is the manual part; Intentsly watches LinkedIn keyword posts, comments and competitor engagement, scores each person against your ideal customer profile, and its [AI SDR](/features/ai-sdr) sends the connection request and the messages and holds the conversation, so the enrollment field is a signal rather than a spreadsheet.

One first-hand number, with its limits. When Intentsly launched we ran one signal-enrolled sequence on our own product: founders posting about cold outreach burnout entered it, the AI SDR sent the LinkedIn connection requests and messages and held the conversations, and the system booked the demos. The result was 14 qualified demos in 14 days with zero manual outreach and a reply rate 4x our previous cold campaigns ([case study](/case-studies)). That is one company over two weeks, so it shows the enrollment rule worked for us and says nothing about your market.

## Related lessons

[What is a sales cadence?](/learn/what-is-a-sales-cadence) covers the rhythm, the touch-count studies and the stop rules. [What is a buying signal?](/learn/what-is-a-buying-signal) defines the events that make a good enrollment rule. [What is outbound sales?](/learn/what-is-outbound-sales) places the sequence inside the wider outbound motion. The [Learn index](/learn) lists the rest.

The quickest way to fill the enrollment row is the free [Buying Signal Playbook](/signal-playbook): 12 buying signals worth chasing and 8 to ignore, each with the LinkedIn trigger that reveals it and a script, so your sequence starts from a signal with its first line already written.

## FAQ

### What is the difference between a sales sequence and a sales cadence?

In day-to-day use, none; the vendor pages that rank for both terms use them interchangeably, and Salesloft names its sequence feature Cadence. Strictly, a cadence is the rhythm of attempts (how many, how far apart, on which channels) and can exist on paper, while a sequence is that rhythm saved in a tool with an enrollment rule and an exit list attached.

### How many steps should a sales sequence have?

Five to seven steps over two to three weeks is a sound default. The one tracked study that circulates, Yesware's, found its best cadence at six touches but only analysed six per campaign, and the vendor ranges of 6 to 12 are guidance rather than measurement. Shorten the sequence when the prospect entered on a signal you can quote in the first line.

### What channels should a sales sequence include?

For B2B, LinkedIn and email, with phone where your buyers answer it. LinkedIn is where a prospect's recent activity is visible, which gives the first line something to quote, and email carries the longer follow-up. Never send the same text on both channels, and confirm that your tool detects replies on every channel it sends on, or a reply will not stop the sequence.

### How do you stop a sales sequence when someone replies?

Turn on reply detection in the tool and check which channels it covers. HubSpot, for example, unenrolls a contact when they reply from the enrolled address or a different one, when they book a meeting through a sequence link, when they unsubscribe or when the email bounces. For LinkedIn replies, read them daily and mark the prospect finished by hand if the tool does not do it.

### Can a sales sequence run on LinkedIn?

Yes, with a volume limit that email does not have. Connection requests and messages are capped per account per day, so plan the sequence around a small number of new enrollments each day rather than a long list. Intentsly caps each account at 30 messages and 30 connection requests a day and recommends 15, which means roughly 15 new conversations a day per account.

### What is an example of a sales sequence?

A six-step sequence over two weeks for someone who commented on a relevant post: day 0 a connection request quoting the comment, day 2 a message with one question, day 5 an email with one example, day 8 a comment on their latest post, day 12 a last email saying you will stop, day 14 marked finished. Exit on any reply, and re-enter only when a new signal appears.
