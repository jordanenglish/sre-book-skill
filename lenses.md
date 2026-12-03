# Review lenses

A lens is the set of chapters to load for one kind of artifact, plus the order to work in. Read the chapters, then judge the artifact against them. Do not review from memory of the book.

## How to run a review

1. Identify the artifact type and pick one lens. If two apply (for example an RFC that defines SLOs), run the primary lens and add only the "first" chapters of the second.
2. Read the relevant sections of the "first" chapters (see "Reading a chapter" in `SKILL.md`). Each "then" chapter is listed with the condition that calls for it: read one only when that condition holds for this artifact, and no more than two. If a finding needs support that no loaded chapter gives, check `chapters.md` before dropping or asserting the finding.
3. Read the artifact itself when it can be reached: the real rule, document, config, or data. Use whatever tool reaches it: the monitoring system for alert rules and dashboards, the SLO tool, the repo for config, the paging and ticketing systems for on-call and incident data.
   - If the user only described the artifact, try one lookup. If it finds nothing, or the user gave no way to find it, review the description and say so in the first line of the report. A failed or empty lookup means "not found", never "does not exist".
   - Figures the user supplies (fire counts, page counts) are taken as given and labeled as the user's. Verify them only if the user asks or a finding depends on a number that looks inconsistent.
   - List under "Not assessed" what the real artifact would have settled.
4. Turn the "Start with" items and the chapters' guidance into questions about this artifact. For each, decide: met, not met, cannot tell. Only "not met" and material "cannot tell" items become findings.
5. State each suggested change in the user's own tooling, translating Google-internal systems where needed.
6. Report in the format below.

## Finding format

Rank by consequence, highest first. Keep the list short: a review that returns fifteen findings has not prioritized.

```
### <n>. <Finding in one sentence>
- **Weight:** high | medium | low
- **Evidence:** <what in the artifact shows this, quoted or referenced>
- **Book:** <SRE Book or Workbook> ch. <N>, "<chapter title>" (<source URL>): <the principle, paraphrased in one sentence>
- **Suggested change:** <concrete change in the user's tooling>
- **Scale note:** <only if the book's guidance assumes Google's size or team model>
```

Close with:

- **What already matches the book:** two or three items, so the review is not only negative.
- **Not assessed:** anything the lens covers that the artifact or available data could not answer.
- A one-line reminder that the book is guidance, not a requirement, when a finding conflicts with a local constraint (compliance control, contract, team size).

Weight guide:

- **High:** users can be hurt and nobody finds out, or responders are misdirected (missing symptom alert, no rollback path, unbounded retry, no backup restore test, an SLO nobody measures).
- **Medium:** sustained cost to the team or slower recovery (noisy or unactionable pages, cause-based paging, manual toil that scales with load, no error budget consequence).
- **Low:** clarity and upkeep (undocumented SLI definition, unused signals, missing revisit date).

## Lenses

### Alert rule or paging policy

- **First:** `B ch06-monitoring-distributed-systems`, `B ch10-practical-alerting`
- **Then:**
  - `W ch05-alerting-on-slos`: the service has an SLO, or the rule is a raw threshold that could become a burn-rate alert. Needed for any finding that recommends burn-rate parameters.
  - `W ch08-on-call`: the artifact mentions a runbook or lacks one, or the question is how new alerts get reviewed before paging.
  - `B ch11-being-on-call`: page counts or frequency are given and the load on the rotation is in question.
  - `W ch04-monitoring`: the question is about the monitoring system or how alert logic is tested, not one rule.
  - `B ch29-dealing-with-interrupts`: the alert routes to tickets or interrupts, not pages.
- **Start with:** symptom or cause; what the responder does; whether it can fire with no user impact; whether another page covers it; whether a threshold alert should be an SLO burn-rate alert; where the notification goes (page, ticket, or a channel nobody reads).

### SLI or SLO definition

- **First:** `B ch04-service-level-objectives`, `W ch02-implementing-slos`
- **Then:** `W ch03-slo-engineering-case-studies`, `W app-a-slo-document`, `B ch03-embracing-risk`, `B app-a-availability-table` (what a target allows in downtime)
- **Start with:** whether the SLI reflects user experience; exact definition (events counted, where measured, window); percentile versus mean; number of SLOs; whether the target came from current performance alone; whether a budget and a policy exist.
- **Template:** appendix `W app-a-slo-document` (see `template` mode)

### Error budget policy

- **First:** `W app-b-error-budget-policy`, `B ch03-embracing-risk`
- **Then:** `W ch02-implementing-slos` (getting stakeholder agreement), `B ch01-introduction` (the error budget as the SRE and developer contract)
- **Start with:** who agreed to it; what happens when the budget is spent; exceptions; what forces a postmortem; who settles disputes; revisit date.
- **Template:** appendix `W app-b-error-budget-policy` (see `template` mode)

### Design document, RFC, or architecture

- **First:** `B ch22-addressing-cascading-failures`, `B ch21-handling-overload`, `B ch09-simplicity`, `W ch12-non-abstract-design`
- **Then, by topic:**
  - Load balancing: `B ch19-load-balancing-frontend`, `B ch20-load-balancing-datacenter`, `W ch11-managing-load`
  - State, leader election, locking: `B ch23-managing-critical-state`
  - Data durability, backup, restore: `B ch26-data-integrity`
  - Configuration surface: `W ch14-configuration-design`, `W ch15-configuration-specifics`
  - Testing strategy: `B ch17-testing-reliability`
  - Complexity: `W ch07-simplicity`
- **Start with:** behavior at and beyond capacity; retries, timeouts, and deadlines; what fails when a dependency fails; what state is critical and how it is recovered; whether the design is simpler than the alternatives; capacity estimate with numbers.
- **Handoff:** for a full RFC review with source-tiered findings use a dedicated RFC review process and cite these chapters as its SRE-book source.

### Release, rollout, or canary process

- **First:** `W ch16-canarying-releases`, `B ch08-release-engineering`
- **Then:** `B app-b-service-best-practices` (progressive rollouts, fail sanely), `B ch27-reliable-product-launches`, `W ch14-configuration-design` (config changes as releases)
- **Start with:** whether every change is staged, config included; canary population and duration; which metrics judge the canary and whether they are SLO-related; automatic rollback; build reproducibility; who can bypass the process and how that is recorded.
- **Handoff:** for a specific GitHub PR use `pr-review`.

### Postmortem or incident review

- **First:** `B ch15-postmortem-culture`, `W ch10-postmortem-culture`
- **Then:** `B app-d-example-postmortem`, `W app-c-postmortem-analysis`, `B ch16-tracking-outages`
- **Start with:** blameless language; quantified impact; root causes versus trigger; action items with owners, types, and tickets, including at least one that prevents recurrence; "where we got lucky"; whether it was reviewed and shared.
- **Template:** appendix `B app-d-example-postmortem` (see `template` mode)
- **Handoff:** if the organization has its own post-incident review process, that is the official record; this lens reviews against the books.

### Incident response process or a live incident's handling

- **First:** `B ch14-managing-incidents`, `W ch09-incident-response`
- **Then:** `B ch13-emergency-response`, `B ch12-effective-troubleshooting`, `B app-c-incident-document`
- **Start with:** clear roles and a single commander; a live shared record; explicit handoffs; when an incident is declared; exit criteria; whether responders mitigate before diagnosing.
- **Template:** appendix `B app-c-incident-document` (see `template` mode)
- **Handoff:** this lens is for reviewing the process or the handling afterward.

### On-call rotation health

- **First:** `B ch11-being-on-call`, `W ch08-on-call`
- **Then:** `B ch29-dealing-with-interrupts`, `B ch30-operational-overload`, `B ch28-accelerating-sre-on-call` (onboarding), `W ch17-overload` (team overload)
- **Start with:** rotation size and shift length; pages per shift over the last quarter; share that was actionable; time split between operations and project work; night pages; onboarding and shadowing; whether follow-up work from pages gets done.
- **Data:** paging-system alert history and schedules; on-call handoff notes.

### Toil assessment

- **First:** `B ch05-eliminating-toil`, `W ch06-eliminating-toil`
- **Then:** `B ch07-automation-at-google`, `B ch18-software-engineering-in-sre`
- **Start with:** whether the work meets the book's definition of toil; how much of the team's time it takes and how that is measured; whether it grows with service size; what automating or eliminating it would cost against what it saves.

### Launch or production readiness

- **First:** `B ch27-reliable-product-launches`, `B app-e-launch-checklist`, `B app-b-service-best-practices`
- **Then:** `B ch32-evolving-sre-engagement-model`, `W ch18-engagement-model`
- **Start with:** walk the service through `B app-e-launch-checklist` and `B app-b-service-best-practices`, then report the gaps as findings.

### Batch job, cron, or data pipeline

- **First:** `B ch24-distributed-periodic-scheduling`, `B ch25-data-processing-pipelines`, `W ch13-data-processing`
- **Then:** `B ch26-data-integrity`
- **Start with:** idempotency; what happens on a skipped or doubled run; behavior when a run overlaps the next; load spikes on shared schedules; how completeness and freshness are measured; restart and backfill.

### Team model, engagement, or organizational change

- **First:** `W ch18-engagement-model`, `B ch32-evolving-sre-engagement-model`, `W ch20-team-lifecycles`
- **Then:** `W ch01-how-sre-relates`, `W ch19-reaching-beyond`, `W ch21-organizational-change`, `B ch31-communication-and-collaboration`, `B ch33-lessons-learned`
- **Start with:** what the platform team owns versus the application teams; entry and exit criteria for support; how priorities are agreed; how the change is being introduced.
- **Scale note:** always required for this lens. The book assumes dedicated SRE teams per product area.
