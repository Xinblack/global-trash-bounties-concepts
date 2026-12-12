# Volume 2 · From Pin to Payout

**A field manual for the first 3–5 Global Trash Bounties jobs in Nouakchott**

**Status:** proposed pilot procedure, not local authorization or a live service. No site, operator, receiving facility, payment provider or funder is assumed to have agreed. A local operating partner must adapt and sign off on this procedure before any paid work. Start with [Volume 1](01-a-cleanup-you-can-prove.md) for the system model and use the [printable pilot workbook](../playbooks/nouakchott-pilot-workbook.md) at the briefing table.

The test is not whether a block looks cleaner in a photo. It is whether a small crew can complete an agreed job without improvising around safety or disposal, be paid what it earned, and show what happened without exposing anyone. The workbook is deliberately usable with paper and a restricted ledger. Build software only where the first run shows a repeated failure.

## 1. Pick a route that fits the pilot

Select **one bounded route**, one operating partner, one trained crew, one authorized pickup arrangement, one confirmed receiving route, one funding source, and one approved payout method with a fallback. Screen potential routes with the community and site authority. Check whether existing collection already covers the location and whether the project would displace current workers or duplicate a service. If so, co-design a complement or choose a different site.

Choose pedestrian-only ground away from moving traffic, active works, water and drains. Limit the pilot to ordinary, visible litter the operator and receiver have explicitly accepted. Use neither roadside cleanup nor dumping remediation as a first test. Do not add new material classes, bigger areas, or new partners mid-run just to hit a job count. Three properly reconciled jobs are more informative than five rushed ones.

**Hard gates before calling the crew:** written route permission; operator and worker terms reviewed locally; insurance and incident/support contacts confirmed; site-specific safety briefing agreed; pickup and disposal acceptance confirmed in writing with a sample ticket; whole-job budget funded; payout and failover rehearsed; private records and appeal channel ready. The receiver must confirm the material, hours, evidence, and safe refusal procedure directly. A pin on a map or a facility named in a demo is not confirmation.

## 2. Put names against the decisions

| Role | Owns | Does not own |
| --- | --- | --- |
| Scout / reporter | Report the visible issue, suggest a scope, and flag likely duplicates. | Permission to enter, crew dispatch, or acceptance of disposal. No pay per pin. |
| Local field lead + named backup | Walk-through, safety brief, crew dispatch, allowed boundary, and restart or cancellation. | Changing agreed pay after acceptance or reviewing their own work. |
| Crew lead / crew | Accept scope and terms, stop unsafe work, record what was done, and file a dispute. | Extending the route or handling excluded material. |
| Hauler / receiver | Confirm pickup and actual receiving decision as two distinct events. | Declaring the original site completely cleaned or triggering crew pay by themselves. |
| Independent validator | Review site, pickup and receiving records; state what is proven and what is unresolved. | Validating their own work or modifying the ledger. |
| Finance reviewer + payment approver | Confirm funding, payables, payout instructions, provider settlement, and approved exceptions. | Overriding a safety stop or turning a provider submission into a settlement. |

In a small team, combine administrative duties only where they don't make someone their own reviewer. A person who created the claimed evidence cannot be its sole validator; the same person must not both amend a payable and authorize its disbursement. If a necessary role has no independent backup, pause that decision rather than filling in a second signature later.

**Anyone on site can call a stop without losing the right to report it or having pay automatically docked.** Only the field lead or backup can reopen after a fresh check and an explanation the crew understands. Tell the crew the private support route and give them a non-app option before dispatch. The payer must confirm in advance how time worked, cancellations, travel or standby where applicable, and partial safe work will be handled under local terms.

## 3. One ordinary job, end to end

This walk-through is fictional. Its money and event states are in the [synthetic example](../examples/volume-02-pilot-reconciliation.json); the numbers are integer test units, not Mauritanian rates or a pay recommendation.

1. **Report → screen.** A Scout reports litter on a short pedestrian segment. Operations checks overlaps, verifies boundaries in person, and records exclusions. There is one canonical job ID; additional reports are linked to it, not paid as extra jobs.
2. **Cost → fund.** The lead fixes the allowed work, the timing window, crew pay terms, pause rules, approved pickup and destination. Finance records the agreed quote and confirms cleared funding for the scope and contingency. A pledge is not funding. Do not post a job before this gate.
3. **Claim → brief.** The crew hears the scope, material limits, support channel, expected payment timing and rules on a safety stop. Have someone explain the key points back in the crew's preferred language. They receive the route and payout terms on paper or through a private message. No public roster.
4. **Work → stage.** The crew records a baseline and a comparable after observation. They capture the measure consistently, for example three tagged bags, not an invented weight. Stage only at the agreed pickup point. If nothing can be collected safely, leave it in place and open an exception; don't move it for a photo.
5. **Pick up → receive.** The hauler confirms possession and counts the tags at pickup. A distinct record from the receiver confirms acceptance. Match agreed material category, quantity and unit. Two counts from the same uploaded photo are not two records. If the receiver measures a different unit, preserve both observations, and reconcile rather than estimating a conversion.
6. **Review → pay.** The validator checks scope, comparable observations and the receiving record. The finance reviewer verifies approved payables against the agreed terms and authorizes the payment workflow through the separate approver. If the transfer is merely accepted by the provider, mark it issued, not settled. Protect worker pay even if disposal proof is delayed; outcome acceptance is not the same decision.
7. **Close → learn.** Record actual cost, returned or confirmed unused funds, actual payment timing and exceptions. Revisit the same route within a pre-agreed window, such as two weeks, where practicable. If litter returns, report recurrence separately rather than deleting the original cleanup or claiming durable improvement.

## 4. Exceptions the first rehearsal must include

| Condition | First move | What happens next | What must stay separate |
| --- | --- | --- | --- |
| Two reports for the same pile | Compare scope, date and site privately. Link confirmed duplicates to one canonical job without erasing the reports. | Overlapping but distinct work gets reviewed before approval. If crews were wrongly dispatched twice, investigate both agreements and pay obligations; do not erase earned crew pay. | Duplicate bounty or Scout fee prevention is not a pay cancellation rule. |
| Sharp, unknown container, chemical, medical waste, unsafe access or injury | Stop in the affected area, keep others away without putting anyone at risk, and use the locally approved escalation or emergency route. Do not handle or transfer the item. | Log the facts and response privately. Resume only with cleared hazard and reapproval; otherwise cancel or rescope under the agreed terms. For an injury, follow the local emergency plan and seek appropriate care. | No “completed” label for an excluded hazard. No retaliation or automatic docking for a stop. |
| Receiver refuses a load or accepts only part | The hauler reports the refusal and keeps responsibility under the pre-agreed local plan; no roadside offload or unsanctioned rerouting. | Use an authorized route only once acceptance is confirmed. Record accepted and refused portions in the original unit, with the reason and resolution deadline. Pay earned crew amounts per terms. | Pickup does not prove disposal. A review hold on the sponsor receipt is not a crew-pay hold. |
| Provider accepted transfer; settlement is unknown | Capture the original provider reference; mark issued/pending and tell the worker privately. Query the provider before considering any resend. | A confirmed final failure can use the approved fallback after checking no settlement and recording a successor attempt. If the provider can't establish the outcome, escalate to finance and the operator under the pre-agreed worker protection plan without blindly sending a duplicate. | One payable, multiple attempted transfers if needed, at most one intended settlement. If two settle, handle it as a reconciliation incident, not an automatic deduction. |
| Phone loses signal or evidence can't upload | Record job ID and stage on paper or an approved offline queue. Keep capture time and sync time distinct. | Sync and acknowledge the same record when connected. Lost evidence goes to a second reviewer for corroboration; it isn't automatically fraudulent and doesn't automatically cancel earned pay. | “Recorded offline” does not mean “received by server.” Do not ask for a public post or more invasive proof as a shortcut. |

**Disputes:** acknowledge privately within the locally agreed window; assign someone who was not the subject of the report; log the disputed amount or outcome and pay undisputed earned amounts when due. Record the decision, evidence reviewed, next review deadline and appeal contact. Keep paper or assisted intake available. If there is no independent reviewer, escalate to the operating partner's designated backup before closing.

For examples of conservative litter-pick exclusions, see [North Northamptonshire Council's safety guidance](https://www.northnorthants.gov.uk/street-cleansing/community-litter-picks). This is a comparator, not Nouakchott authority. For privacy review consult [Mauritania APD's compliance guidance](https://www.apd.mr/fr/guide-de-conformite/) and locally verify the basis, access, retention, and processing arrangements before storing real records.

## 5. The minimum ledger and review rules

Track separately: **job state, custody and disposal, review decision, each payable and payout attempt, and permission to publish**. Internal receipts can hold proof references; public reports use generalized geography and only redacted totals after a small-group re-identification check. No faces, plates, exact pins, worker details, wallet details, or original files belong in the public repo. No credentials, exports, or real signed sheets belong in it either.

- Use one stable job ID. Every event has its own ID, actor role, observation time and optional sync time. Correct by adding a record that supersedes the previous one, not by editing away a refusal or missed deadline.
- For an uncertain or duplicate payment, reconcile by payable ID, provider reference and verified settlement. An adjustment requires a reason and a separate approval. A rounding residual stays explicitly accounted for. Finance checks every amount in exact currency units without mixing currencies.
- Review the pilot as of a stated cutoff. Use **funds received = settled outflows + approved unpaid obligations + unused funds still held**, after including reconciled refunds or any other settled outflow in the settled column; separately list any unreconciled difference. Don't count the same pending payment in the settled and unpaid columns.
- Hold an impact claim if receiving evidence or scope is disputed. Issue a redacted result only after independent review. Only say **crew paid** when payments are reconciled. A cautious update like “work recorded; disposal not yet verified” is better than a premature success story.
- Permit no new target or leaderboard based on bags, reports, or dollars moved. More bags can reflect a worse baseline or double counting. Record labor, exceptions and repeat litter as observations for Volume 3, not as conclusions about another city.

## 6. When to run the next job

Rehearse an ordinary job and every exception above with fake records and no live money first. Then run one authorized job and review the entire chain before releasing the next small group. Keep an exception owner and deadline visible internally. Stop new jobs if anyone is unsafe, custody is unclear, private data was exposed, or pay is overdue or in doubt.

At the end, tally **planned, funded, started, stopped, accepted at disposal, reviewed and crew paid** separately. Keep all started jobs in the denominator. Count open pay, safety, disposal and privacy cases; record reconciliation differences and actual cost per verified cleanup, using the spending on unsuccessful started jobs as part of pilot cost. Report denominators and unknowns. Do not extrapolate an impact rate from 3–5 jobs.

**Proceed to another local run** only if the complete chain worked, the operator and crew sign off, and there are no unresolved critical safety, disposal, payout or privacy issues. **Proceed to a city transfer conversation** only after an approved local repeat and a candidate operator can meet the separate [City Test gates](../playbooks/city-test.md). If the operation doesn't clear those gates, document why and run a narrower rehearsal rather than recruiting or fundraising around an unproved promise.
