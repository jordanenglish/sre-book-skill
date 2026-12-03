---
name: sre-book
description: Google's "Site Reliability Engineering" book and "The Site Reliability Workbook" as a reference and a review lens. Answers what the books say on a topic (SLOs, error budgets, toil, monitoring and alerting, on-call, incident response, postmortems, overload and cascading failure, release and canarying, data integrity, launches, team models) with chapter citations and source links, reviews a concrete artifact (alert rule, SLO, error budget policy, design, rollout process, postmortem, on-call rotation, pipeline) against the relevant chapters, and outlines documents following the appendices (SLO document, error budget policy, postmortem, incident state document, launch checklist, production meeting). Routes each question to the right chapters and reads them live from sre.google. Read-only and in-chat only. Invoke for "/sre-book <question or artifact>", "what does the SRE book say about X", "what does the workbook say about X", "review this alert/SLO/design/postmortem against the SRE book", "SRE-book lens on X", "is this good SRE practice", "give me the SRE book template for X", "which chapter covers X".
---

# sre-book

Two books, both free to read online at sre.google:

- **Site Reliability Engineering** (2016): 34 chapters and appendices A to F. Principles and how Google does it.
- **The Site Reliability Workbook** (2018): 21 chapters, a conclusion, and appendices A to C. How to implement the same ideas, with worked examples.

This skill ships no book content. It holds a topic router, review lenses, and a chapter index (`chapters.md`), and reads the chapters live. All paths below are relative to this skill directory.

## Reading a chapter

Look up the chapter ID in `chapters.md` for its URL.

- **Local notes first.** If `book/<id>.md` or `workbook/<id>.md` exists in this directory, read it instead of fetching. Those are the user's own private notes (see README) and are not part of this repo.
- **Otherwise fetch.** Pull only the parts you need, so a whole chapter does not land in context:
  - Outline: `curl -sL <url> | pandoc -f html -t plain --wrap=none | grep -nE '^[A-Z][^.]{3,80}$' | head -60`
  - Passage: `curl -sL <url> | pandoc -f html -t plain --wrap=none | grep -n -m1 -A40 "<distinctive phrase or heading>"`
  - Each page may contain the chapter text twice; `-m1` keeps the first copy.
  - Without pandoc, a WebFetch of the URL with a specific question works for depth, but it paraphrases, so do not use it for quotations.
- Load three chapters at most per answer.

## Modes

Infer the mode from the ask. If it is unclear, answer as `ask`.

| Mode | The ask looks like | Load |
|---|---|---|
| `ask` | "What does the book say about X", "which chapter covers X", "what is the rule of thumb for X" | One to three chapters from the router |
| `review` | "Review this X against the SRE book", "is this good practice", an artifact plus a request for an SRE read | `lenses.md`, then the lens's "first" chapters |
| `template` | "Give me a template for X", "draft an SLO doc / error budget policy / postmortem" | The matching appendix |

### `ask`

1. Find the topic in the router. Read the relevant sections of the chapters on that row that bear on the question: the Book for principle and reasoning, the Workbook for how to implement. Skip a listed chapter that plainly does not apply.
2. Lead with the answer, then the detail.
3. Cite every claim: book, chapter number, chapter title, source URL.
4. Give numbers exactly as the chapter states them, and say when a figure is an example from Google rather than a rule. When the two books state the same idea differently, report both with their own citations. Do not merge them into one figure.
5. If the user asked how it applies to them, translate Google-internal systems (Borg, Borgmon, Chubby, GSLB, and so on) into the user's own stack, and say that this is your mapping, not the book's.
6. If the book does not cover it, say so plainly. Do not fill the gap from general knowledge and attribute it to the book.

### `review`

Follow `lenses.md`: pick the lens, read its chapters, read the real artifact, and report in the finding format defined there. Findings are guidance from the books, not requirements.

### `template`

| Document | Appendix |
|---|---|
| SLO document | `W app-a-slo-document` |
| Error budget policy | `W app-b-error-budget-policy` |
| Postmortem | `B app-d-example-postmortem` |
| Incident state document | `B app-c-incident-document` |
| Launch checklist | `B app-e-launch-checklist` |
| Production meeting | `B app-f-production-meeting` |
| Production best-practices checklist | `B app-b-service-best-practices` |

1. Read the appendix and give the user a section outline for their document, in your own words, with a line crediting the appendix and its link.
2. If the user gave context (a service, an incident), fill in what is known and leave the rest as marked blanks. Never invent values. Mark any figure taken from the appendix example as the book's example, for the user to accept or change.
3. Output in chat. Write to a file or anywhere else only if the user asks.

## Topic router

Format: topic keywords, then chapter IDs from `chapters.md`, most relevant first. `B` is the SRE Book, `W` is the Workbook.

### Risk, SLOs, error budgets

- Risk tolerance, cost of reliability, availability target, error budget concept: `B ch03-embracing-risk`, `W ch02-implementing-slos`
- SLI, SLO, SLA definitions, choosing indicators and targets, percentiles: `B ch04-service-level-objectives`, `W ch02-implementing-slos`
- Implementing SLOs step by step, SLI specification and implementation, SLI menu by service type, critical user journeys, decision matrix, getting stakeholder agreement: `W ch02-implementing-slos`, `W ch03-slo-engineering-case-studies`
- Error budget policy, release freeze, what to do when the budget is spent: `W app-b-error-budget-policy`, `B ch03-embracing-risk`
- Example SLO document: `W app-a-slo-document`
- Nines, allowed downtime per year, month, week, day: `B app-a-availability-table`

### Monitoring and alerting

- Golden signals, symptoms versus causes, black-box and white-box, when to page: `B ch06-monitoring-distributed-systems`, `W ch04-monitoring`
- Burn rate, multiwindow alerts, alerting on SLOs, precision and recall of alerts, reset time: `W ch05-alerting-on-slos`
- Alert rules on time series, Borgmon and Prometheus-style rules, counters versus gauges, recording rules, hold duration and flapping, alert routing: `B ch10-practical-alerting`
- Monitoring system features, metrics versus logs, testing alerting logic, managing monitoring config: `W ch04-monitoring`
- Alert fatigue, noisy pages, unactionable alerts: `B ch06-monitoring-distributed-systems`, `B ch11-being-on-call`, `W ch08-on-call`
- Runbooks and playbooks for alerts, reviewing new alerts before they page: `W ch08-on-call`, `B ch01-introduction`

### Toil, automation, simplicity

- Toil definition, the 50% cap, measuring toil, engineering versus operational work: `B ch05-eliminating-toil`, `W ch06-eliminating-toil`
- How the 50% splits (on-call share versus other operational work), the team-level rule: `B ch11-being-on-call`, `B ch01-introduction`
- Value of automation, automation hierarchy, destructive automation and safety limits: `B ch07-automation-at-google`
- Simplicity, boring systems, removing code, essential versus accidental complexity, Hyrum's Law: `B ch09-simplicity`, `W ch07-simplicity`
- Building tools and software inside an operations team, intent-based capacity planning: `B ch18-software-engineering-in-sre`

### On-call and interrupts

- Rotation size, shift length, pages per shift, on-call compensation and balance, stress: `B ch11-being-on-call`, `W ch08-on-call`
- Interrupts, flow state, context switching, ticket duty versus project work: `B ch29-dealing-with-interrupts`
- Operational overload, embedding someone to fix an overloaded team: `B ch30-operational-overload`, `W ch17-overload`
- Onboarding to on-call, shadowing, training exercises, Wheel of Misfortune: `B ch28-accelerating-sre-on-call`, `W ch08-on-call`

### Incidents, troubleshooting, postmortems

- Incident command, roles, declaring an incident, handoff, live incident document: `B ch14-managing-incidents`, `W ch09-incident-response`, `B app-c-incident-document`
- What to do when systems break, test-induced and change-induced emergencies: `B ch13-emergency-response`
- Troubleshooting method, hypothesis testing, triage before root cause, bisection, what changed last: `B ch12-effective-troubleshooting`
- Postmortem culture, blamelessness, when to write one, good and bad examples, action items: `B ch15-postmortem-culture`, `W ch10-postmortem-culture`, `B app-d-example-postmortem`
- Outage tracking, aggregating alerts into incidents: `B ch16-tracking-outages`
- What most often causes outages: `W app-c-postmortem-analysis`

### Release, change, configuration, testing

- Release engineering, hermetic builds, release branches, deployment philosophy: `B ch08-release-engineering`
- Canary, canary population and duration, canary metrics, rollout stages: `W ch16-canarying-releases`, `B app-b-service-best-practices`
- Configuration design, config as code, config languages, validating config: `W ch14-configuration-design`, `W ch15-configuration-specifics`
- Testing for reliability, test types, config tests, stress tests, canary rollout math, testing automation and disaster-recovery tools: `B ch17-testing-reliability`
- Launch coordination, launch checklist, readiness review: `B ch27-reliable-product-launches`, `B app-e-launch-checklist`

### Load, overload, failure

- Frontend load balancing, DNS and virtual IP balancing: `B ch19-load-balancing-frontend`, `W ch11-managing-load`
- In-datacenter load balancing, lame duck and graceful drain, subsetting, round robin variants, balancing policies: `B ch20-load-balancing-datacenter`
- Overload, load shedding, per-customer quotas, client-side adaptive throttling, criticality levels, retry budgets: `B ch21-handling-overload`, `W ch11-managing-load`
- Cascading failure, retry amplification, backoff and jitter, deadline propagation, queue management, health-check deaths, cold caches, recovering from a cascade: `B ch22-addressing-cascading-failures`
- Autoscaling interactions with load balancing and load shedding: `W ch11-managing-load`

### State, data, batch

- Distributed consensus, leader election, locking, quorum, replicated state: `B ch23-managing-critical-state`
- Cron at scale, periodic jobs, idempotency, skipped or doubled runs: `B ch24-distributed-periodic-scheduling`
- Pipelines, periodic versus continuous, pipeline SLOs (freshness, correctness), idempotent mutations, checkpointing, pipeline failure modes: `B ch25-data-processing-pipelines`, `W ch13-data-processing`
- Data integrity, backups versus archives, restore testing, soft deletion, replication is not a backup, point-in-time recovery: `B ch26-data-integrity`
- System design from requirements to capacity numbers (NALSD): `W ch12-non-abstract-design`

### Teams, engagement, organization

- What SRE is, tenets, the 50% rule at team level: `B ch01-introduction`, `W ch01-how-sre-relates`
- SRE versus DevOps, CALMS: `W ch01-how-sre-relates`
- Google's production stack (Borg, storage, networking, the example service): `B ch02-production-environment`
- Engagement model, production readiness review (PRR), taking on or handing back a service, platform versus application on-call: `B ch32-evolving-sre-engagement-model`, `W ch18-engagement-model`
- Starting or growing a reliability team, team lifecycle: `W ch20-team-lifecycles`, `W ch19-reaching-beyond`
- Organizational change management (Kotter, ADKAR), rolling out a tool or practice across teams: `W ch21-organizational-change`
- Production meetings, cross-team communication: `B ch31-communication-and-collaboration`, `B app-f-production-meeting`
- Practices from other industries, the books' closing arguments: `B ch33-lessons-learned`, `B ch34-conclusion`, `W ch22-conclusion`
- Whole-service best-practices summary: `B app-b-service-best-practices`

In every mode, if a topic has no listed chapter, check the titles in `chapters.md` (and grep any local notes) before deciding the books do not cover it.

## Guardrails

- **Read-only.** Output goes to chat. Never post or edit anything from this skill.
- **Cite or do not claim.** Every statement attributed to the books carries a chapter citation backed by what you actually read.
- **Guidance, not requirement.** The books describe what worked at Google. Say so when a finding conflicts with a compliance control, a contract, or team size.
- **Scale honesty.** Figures about rotation size, events per shift, and dedicated SRE staffing assume Google's model. State the principle behind the number when the number does not transfer.
- **Quote briefly.** Quote the passage the user asked for, up to one short paragraph, with attribution and the link. Paraphrase the rest and point to the section. Never reproduce a whole chapter or appendix.

## Provenance

- Site Reliability Engineering, edited by Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy. Copyright 2017 Google, Inc. O'Reilly Media. https://sre.google/sre-book/table-of-contents/
- The Site Reliability Workbook, edited by Betsy Beyer, Niall Richard Murphy, David K. Rensin, Kent Kawahara, and Stephen Thorne. Copyright 2018 Google, Inc. O'Reilly Media. https://sre.google/workbook/table-of-contents/
- Both licensed CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0/). This skill contains no text from either book.
