---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Are more than 400 the client companies today, the 1,200 of the referral page counting zero-cost conventions?
- [ ] Is the network more than 4,000 professionals today, against the 3,500 of the LinkedIn page?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Daniele Francescon General Manager since 2024-12, the title of his LinkedIn profile?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Can a company buy one service alone, the doctor without the psychologist?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Does a convention at zero cost give employees up to 60% off the public list?
- [ ] Is the setup of 15 days free of any one-off fee?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the programme priced per employee covered, the formula and the services moving the rate?

### [[02-wiki/01-product-marketing/01-context/01-messaging/faq.md]]

- [ ] Is full deductibility tied to a company regulation, the 5 per mille applying otherwise?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do companies of 100 to 5,000 employees with a welfare plan bring most of your revenue?
- [ ] Is segment B, one partner for four services, the one you win most often?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Does Serenis decline a company with fewer than five employees, under the referral page's five to ten?

### [[01-foundations/02-audience/03-archetypes/buying-committee.md]]

- [ ] In plant companies, does a company agreement with the unions decide the programme?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Do the weights fit your won deals, size at 25 and a named wellbeing programme at 20?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-director/profile.md]]

- [ ] HR Director is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/welfare-benefits-manager/profile.md]]

- [ ] Welfare and Benefits manager is our reading of who buys: right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/employee-experience-manager/profile.md]]

- [ ] Employee Experience manager is our reading of who buys: right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Which ranking or count proves "il centro medico online più scelto dalle aziende", against Unobravo's 450?
- [ ] Is the 99% renewal counted on companies with a paid agreement, over which period?

### [[01-foundations/04-narrative/uvp.md]]

- [ ] Is "Chi sta bene lavora meglio" the line you want the brain to lead with?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you map a prospect's health suppliers on one page for free, before the first quote?

### [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]]

- [ ] Are Unobravo, Centro Medico Santagostino and Carol the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
