---
published_at: 2026-12-09T21:26:58.561320+02:00
title: What Is a Lead in Sales? The Three Parts Every Lead Needs
slug: what-is-a-lead-in-sales
section: learn
primary_keyword: what is a lead in sales
secondary_keywords: sales lead definition, lead vs prospect, lead vs opportunity, types of leads in sales, qualified lead meaning
cluster: fundamentals
type: lesson
meta_title: What Is a Lead in Sales? The Three Parts Every Lead Needs
meta_description: A lead in sales is a person you can reach, who fits, and who gave you a reason to write. The three-part test, lead vs prospect vs opportunity, and lead types.
excerpt: A plain definition of a lead in sales, a three-part test that tells you whether a name is a lead yet, a table of lead vs prospect vs opportunity vs contact, why Salesforce and HubSpot mean different things by "lead", the lead types, and three actions for this week.
original_angle: Unlike the pages ranking now, this one gives a three-part test (a reachable person, a fit, a reason) that says whether a name is a lead yet and what you have if it is not, shows that "lead" is a pre-conversion record in Salesforce and a lifecycle stage in HubSpot so teams stop arguing about the word, puts lead, prospect, opportunity and contact in one table with the handoff that moves each, and counts a public buying action from someone who has never heard of you as a lead, using the one first-hand case in brain/.
first_hand: brain/stories/dogfooding-14-demos.md
checked_on: 2026-12-09
---
> [!SUMMARY]
> - A lead in sales is a specific person you can contact, who plausibly fits what you sell, and who gave you one reason to get in touch.
> - Miss one of the three parts and you have something else: an account, a contact, or a name on a list.
> - A prospect is a lead that passed qualification; an opportunity is a prospect with an agreed next step and a deal record.
> - Salesforce and HubSpot define "lead" differently, which is why two teams at one company count leads differently.
> - This week: write your one-sentence definition, re-count last month's leads with the test, add one public source.

**A lead in sales is a specific person (or company) you can contact, who plausibly fits what you sell, and about whom you know one thing that gives you a reason to get in touch.** That is the short answer to "what is a lead in sales". Each part can be missing: a company with no named person is an account, a fitting person with no reason is a contact, and a reason with no fit is noise. Most arguments about lead counts are about which part a team skips.

## Why does the definition of a lead matter?

Because the word gets used for five different things. A form fill, a row in a purchased list, a referral, a LinkedIn connection and a demo request all get called leads, and a team that counts them together cannot tell whether last month was good. Marketing reports 400 leads, sales says 12 were real, and both are right by their own definition.

A labelled example. Suppose a four-person agency sells HubSpot migrations. In one week it collects 80 names from a webinar, 6 downloads of its migration checklist, one referral from a client, and one LinkedIn post by a marketing manager asking which CRM her team should move to. By the definition above, the webinar names are contacts until something else happens, the checklist downloads are leads if the role and company size fit, and the referral and the public post are leads with the strongest reasons in the batch.

The reason part is the one buyers now make hardest to see. In a Gartner survey of 645 B2B buyers run from August to September 2025, buyers used an average of seven information sources during a recent purchase ([Gartner, 20 May 2026](https://www.gartner.com/en/newsroom/press-releases/2026-05-20-gartner-survey-finds-sixty-nine-percent-of-b-two-b-buyers-turn-to-sales-reps-to-validate-ai-generated-insights)), and an earlier release from the same fieldwork found that 67% prefer a rep-free buying experience ([Gartner, 9 March 2026](https://www.gartner.com/en/newsroom/press-releases/2026-03-09-gartner-sales-survey-finds-67-percent-of-b2b-buyers-prefer-a-rep-free-experience)). Most of the research happens where you cannot see it, so the moments where it does show are worth more than the size of your list.

## The three-part lead test

Run every new name through three questions. A name is a lead when all three answers are yes; the right-hand column says what you have when one is no.

| Part | The question | Yes looks like | If the answer is no, you have |
|---|---|---|---|
| A person you can reach | Do I have a name and a channel where this person reads messages? | Jane Doe, head of marketing, LinkedIn profile or work email | An account or a company name, not a lead |
| A fit | Would I want this deal if it closed? Right role, right company size, a problem I solve | A marketing lead at a 40-person SaaS that runs its own outbound | A contact who should stay out of the pipeline |
| A reason | Can I name, in one sentence, something this person did or something that happened to them? | "You asked on Thursday which CRM to move to", "your company just hired its first SDR" | A suspect: a cold name that fits but has given you nothing to say |

Two consequences follow. A purchased list holds suspects, because its rows pass the first part and sometimes the second, and each row becomes a lead only when a reason appears. And a reason does not have to involve you: a person who asked in public which tool to buy has never heard of your company and is still a lead, because your first line can quote them. The lesson on [what a buying signal is](/learn/what-is-a-buying-signal) separates the public actions that count as a reason from the noise.

> [!TIP]
> Write the reason in the lead's record as a sentence, not a tag. "Downloaded checklist" tells the next person nothing; "downloaded the migration checklist twice in one week, team of 40" tells them what to write.

## Lead vs prospect vs opportunity vs contact

The four terms describe the same person at different points, and what separates them is a handoff. Gartner's sales glossary defines a prospect as a potential customer who has been qualified as meeting specific criteria that indicate an ability and likelihood to buy ([Gartner glossary](https://gcom.pdo.aws.gartner.com/en/sales/glossary/sales-prospect)). So the move from lead to prospect is qualification, and the move from prospect to opportunity is an agreed next step with a deal record behind it.

| Term | What it is | What moves it to the next one | Who usually owns it |
|---|---|---|---|
| Contact | A person record: name, role, channel. No claim about fit or reason | A reason appears (an action, an event, a referral) | Marketing or the CRM |
| Lead | A reachable person who fits and has given you a reason | Qualification: you confirm need, timing and who decides | Whoever can write the first message today |
| Prospect | A lead that passed qualification and is talking to you | An agreed next step: a scoped call, a proposal, a trial with a date | Sales |
| Opportunity | A prospect with a deal record, an expected value and a close date | Stages of your pipeline until closed won or closed lost | The account owner |

The checklist in [what a sales qualified lead is](/learn/what-is-a-sales-qualified-lead) covers the lead-to-prospect handoff in detail, and [what a sales pipeline is](/learn/what-is-a-sales-pipeline) covers what happens once a deal record exists.

## Why your CRM's "lead" is not your colleague's

The two most common CRMs use the word for different objects, and most lead-count arguments trace back to this.

In Salesforce, a lead is a record type. It holds a potential customer who expressed interest and exists until someone converts it, at which point Salesforce creates an account, a contact and an opportunity from the lead's information ([Salesforce Trailhead, Create and Convert Leads](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/create-and-convert-leads-lightning)). Every new name entered as a lead is a lead until conversion, whatever it has done.

In HubSpot, "Lead" is a lifecycle stage. It sits between Subscriber and Marketing Qualified Lead and means a contact that converted on your website or through some other interaction beyond a subscription sign-up ([HubSpot Knowledge Base, Use lifecycle stages](https://knowledge.hubspot.com/records/use-lifecycle-stages)). A newsletter subscriber is a Subscriber, not a Lead, and a person who filled in a form moves on to Marketing Qualified Lead once marketing marks them ready for sales.

> [!NOTE]
> The fix takes ten minutes: write your own one-sentence definition, pin it where the team can see it, and map it to a CRM stage. "A lead is a named person who fits the profile and did something in the last 30 days" is enough. The CRM word can stay whatever the vendor chose.

## What are the types of leads in sales?

Two sets of labels exist, and they answer different questions. Temperature labels describe what the person has done and how recently. Qualification labels describe who in your company has checked the lead and against what.

| Label | What it tells you | Who decides | Lesson |
|---|---|---|---|
| Cold lead | Fits the profile; no recent action you can name | Nobody; it is the default | [What is cold outreach?](/learn/what-is-cold-outreach) |
| Warm lead | One recent, specific action: with you, through a referral, or in public | Whoever spotted the action | [What is a warm lead?](/learn/what-is-a-warm-lead) |
| Hot lead | Asked for the sale or close to it: demo, quote, proposal | The lead, by asking | Same lesson as warm |
| Marketing qualified lead (MQL) | Crossed a score threshold marketing set, usually from downloads and page visits | Marketing | [What is a marketing qualified lead?](/learn/what-is-a-marketing-qualified-lead) |
| Sales qualified lead (SQL) | Sales checked fit, need, timing and authority and accepted it | Sales | [What is a sales qualified lead?](/learn/what-is-a-sales-qualified-lead) |
| Product qualified lead (PQL) | Used the product on a free plan or trial in a way that predicts an upgrade | Product data | [What is a product qualified lead?](/learn/what-is-a-product-qualified-lead) |

A cold lead is the one case where the test and common usage disagree. Most pages call a name that fits but has done nothing a cold lead; by the test above it is a suspect until a reason appears. Keep the common term if your team uses it, but keep the two piles apart in your counts.

## Where do sales leads come from?

Three places, and the third is the one most explainers leave out.

1. **They came to you.** Pricing page visits, checklist downloads, trial sign-ups, replies to a newsletter. This is the classic inbound lead. It only exists once people have found you.
2. **You went to them.** A list built from a search, a directory or a data tool. The rows pass the first two parts of the test and wait for the third. [What is a prospect list in sales?](/learn/what-is-a-prospect-list-in-sales) covers how to build and refresh one.
3. **They acted in public about the problem.** A founder asks on LinkedIn which outreach tool to switch to, a head of sales comments under a competitor's pricing announcement, a marketing lead starts following three vendors in your category. None of them knows you, and all three pass the test. Reading those posts by hand is the morning job; Intentsly's [LinkedIn signals](/features/linkedin-signals) watch keyword posts, post engagement and competitor followers and score each person against your customer profile, so the list of people with a reason is ready before you open LinkedIn.

We ran the third source on ourselves at launch: our own LinkedIn signals, aimed at founders complaining in public about cold-outreach burnout, with the conversations handled by our AI SDR. The result was 14 qualified demos in 14 days with zero manual outreach, and a reply rate 4x our previous cold campaigns. Most of those leads came from signals caught in real time, which means they passed the third part of the test before we wrote a word.

## How to use this definition this week

Three actions, in order, each under an hour.

1. **Write the sentence.** One line, with the three parts filled in for your business: who you can reach, what fit means (role, company size, one problem), and how recent a reason has to be. Put it at the top of your CRM's lead view or your spreadsheet.
2. **Re-count last month.** Take every name that was called a lead in the last 30 days and run it through the table. Count how many pass all three parts. That number, not the original one, is your lead volume, and the gap between the two tells you which part your sources skip. The guide on [how to qualify leads before outreach](/guides/qualify-leads-before-outreach) is the hands-on version of this step.
3. **Add one public source.** Pick one competitor's LinkedIn page and two phrases your buyers use when deciding. Each morning, note who posted or commented, and check them against the sentence. By Friday you will have leads who have never heard of you, with a reason you can quote in the first line.

## Related lessons

This lesson opens the fundamentals series in the [Learn index](/learn). [What is a warm lead?](/learn/what-is-a-warm-lead) goes deeper on the reason part and the three sources of warmth. [What is lead qualification?](/learn/what-is-lead-qualification) covers the handoff that turns a lead into a prospect, with the frameworks most teams use. [What is an ideal customer profile?](/learn/what-is-an-ideal-customer-profile) is the fit part written out as a worksheet, including the disqualifiers.

If you want a tested list of the public actions that count as a reason, the free [Buying Signal Playbook](/signal-playbook) names twelve signals worth chasing and eight to ignore, with the LinkedIn trigger and a script for each.

## FAQ

### What is the difference between a lead and a prospect?

A lead is a reachable person who fits your profile and has given you a reason to get in touch. A prospect is a lead that has been qualified: someone confirmed the need, the timing and who decides, and the person is talking to you. Every prospect was a lead first; most leads never become prospects, either because qualification fails or because nobody runs it.

### Is a contact the same as a lead?

No. A contact is a person record with a name, a role and a channel, and it makes no claim about fit or timing. A contact becomes a lead when it fits your customer profile and you can name one thing the person did or one thing that happened to them. In HubSpot a lead is a contact or company at the Lead lifecycle stage; in Salesforce a lead is a separate record until it is converted.

### What is a qualified lead?

A qualified lead is a lead that someone has checked against a defined set of criteria and accepted. Who checks decides the label: marketing qualified leads crossed a score threshold marketing set, sales qualified leads were reviewed by a rep for fit, need, timing and authority, and product qualified leads used a free plan or trial in a way that predicts an upgrade.

### Is a purchased list a list of leads?

Usually not. A purchased list holds names that pass the first part of the test (you can reach them) and sometimes the second (they fit), but almost never the third, because nothing on the row tells you what the person did recently. Treat the list as a list of suspects. Each row becomes a lead when a reason appears, such as a new role, a funding round or a public post about the problem.

### What is the difference between a lead and an opportunity?

A lead is a person with a reason to be contacted; an opportunity is a deal. An opportunity has a record with an expected value, a close date and a stage, and it belongs to a prospect who agreed to a next step. In Salesforce, converting a lead creates the opportunity; in HubSpot, a contact reaches the Opportunity stage once it is associated with a deal.
