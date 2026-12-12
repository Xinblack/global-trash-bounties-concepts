# Volume 1 · A cleanup you can prove

**Status:** public concept. **Pilot priority:** one approved zone in Nouakchott, then selective Phase 2 replication. **Core question:** can we connect a funded job to accepted disposal and a settled, traceable worker payment?

## What the prototype gets right

The [public Global Trash Bounties demo](https://globaltrashbounty.web.app/) makes civic work legible: someone funds a specific job, someone does it, someone removes the waste, and someone checks the result. A fifth role, Scout, turns a donor's blank page into a scoped local opportunity. The demo describes a Scout fee only after verified completion (3–5% in its example) and no Scout fee for a donor's direct posting. Those are prototype rules, not deployed commissions, prices, or contracts.

On the public site, keep it to **Fund a job → See the proof**. Workers should instead see **What it pays → What it's safe to collect → How to get paid**. Keep geofencing, routing, fund rules, and the validator queue in the operational screens. Lead locally with what can be tested in Nouakchott, not claims about global coverage.

## The first upgrades, in order

| Priority | Improvement | Proof before calling it ready |
| --- | --- | --- |
| P0 | Separate demo copy from real activity. Clearly mark simulations, remove example personal details, reconcile displayed fees and task counts. | Read-only mobile review: no simulated activity appears as live, no identity or precise pin appears on a public receipt. |
| P0 | Let the field lead reject unsafe or unlicensed jobs before listing. Assign an authorized pickup route and known receiving destination. | One signed local handling and acceptance checklist per pilot location. Location names in the prototype are not contracts. |
| P0 | Show crew net pay, payout timing, supplies, exceptions and appeal before acceptance. No recruiting against optimistic fundraising projections. | Crew can explain the rate and appeal route; sponsor knows what is included and reconciles total cost. |
| P1 | Give Scout submissions duplicate checks, quality review, and one fee policy. | Duplicate report and dispute cases cannot pay twice. No fee for number of pins submitted. Keep pilot compensation separate if referral economics harm worker pay. |
| P1 | Make field evidence low-bandwidth and recoverable. | Interrupted upload can resume without creating a second job, losing notes, or counting submission as delivery. |
| P1 | Introduce a public receipt and pilot scorecard after redaction review. | Every public claim traces to authorized evidence, while private metadata and images are absent from public outputs. |

Resolve three concrete calculator issues before public fundraising: the $300 seed example implies $300–$400 for 15–20 jobs at $20 each before extras; bag-tier endpoints must not overlap; and integer currency allocation must reconcile to the published total. Replace “zero administrative waste” with an honest, itemized claim. Do not treat the prototype's fee percentages as commitments.

## The system behind the simple screen

### One ordered job timeline

`reported → screened → costed → funded → claimed → cleaned → picked up → accepted at disposal → reviewed → payout issued → payout settled`

A job can instead be paused, declined, disputed, or cancelled. Keep **work**, **funding**, **handoff**, **verification**, and **payout** as separate status fields in storage. “Funds committed” is not cash received. “Payout issued” is not a cleared payment. A rejection at the receiving facility is a failed disposal handoff, even if the site looks clean.

| Actor | Can record | Can't conclude on their own |
| --- | --- | --- |
| Scout or donor | Report, general location, estimate, and public-safe description | Safety approval, disposal, or payout. |
| Operations lead | Location clearance, permitted materials, route, scope and crew assignment | Self-approval of a job they worked; release of money alone. |
| Crew | Acceptance, progress, reviewed handoff, and appeal | Disposal acceptance or cleared payment from a photo. |
| Hauler and receiver | Pickup and facility receipt/order confirmation | Sponsor financial reconciliation. |
| Validator | Compare before/after, worker handoff and receiving receipt; accept, hold or request review | Approve their own work or set payment amounts. |
| Finance reviewer | Verify funding, reconcile payout reports and document exceptions | Mark work complete or change proof. |

Small pilots can share operational staffing, but don't let the same person produce all proof and authorize payment. Where a conflict is unavoidable, add a named independent sign-off before releasing the public outcome claim. Volunteers are not substitute handlers for unsafe waste.

### Minimal data, not a blockchain

- **Job:** opaque job ID, city/zone, permitted waste class, scoped quantities, safety review, crew agreement and private assignment.
- **Evidence:** evidence type, original capture time and later sync time, owner-authorized access, issuer, scope, checks, and supersedes pointer. Duplicate photos and impossible jumps are review signals, not automatic fraud findings. Don't punish someone for a weak signal or a cheap phone.
- **Handoff:** distinct pickup ID and receiving ticket ID; link quantities and discrepancies. Confirm who can legally accept each waste type and what to do if a load is refused.
- **Ledger:** integer minor units, currency, quote version, funding receipt, approved payables, payment-provider reference and reconciled status. Deduplicate callbacks by provider plus event ID, and payouts by job plus payable version. Do not claim escrow before counsel and a provider confirm the custody arrangement. No job is offered based on unconfirmed donations.
- **Appeal:** a visible report/appeal route for unsafe work, identity problems, disputed evidence, delayed pay or rejected waste. Keep a human callback or staffed route available if phones or connectivity fail.
- **Public receipt:** generalized zone, job status, aggregate quantities with unit, and reconciliation status. Omit exact pins, faces, names, IDs, plates, bank details and unredacted photos, including from files and metadata. Review whether even aggregate detail can identify a crew in a small zone.

An MVP can use a form and a controlled ledger with named operators. Once the first field run reconciles, automate idempotent ingest, permissioned dashboards, notifications and sponsor exports. If a portable proof token is worth doing later, start with a non-transferable receipt whose underlying claim can be corrected or revoked. No sellable token, offsets, environmental multiplier or asset-value claim is needed.

### Operational and financial gates

- **Field safety:** agree handling rules, approved sites, appropriate tools/PPE, weather and traffic stop criteria, incidents/reporting, and local crew protections. Do not send people to handle sharps, chemicals, medical or other hazardous waste through a standard litter job.
- **Payout:** know who holds funds, what initiates the payout, how settlement is confirmed, who can approve exceptions, and how to pay/resolve a dispute if the wallet route fails. Guarantee nothing until the rail and worker agreement are checked locally.
- **Privacy:** obtain local guidance on processing, retention and access, including evidence that crosses borders. [Mauritania's data protection authority](https://www.apd.mr/fr/plan-stragtegique-2023-2026/) is a starting point, not clearance.
- **Giving:** start with an appropriate sponsor or authorized giving partner. Keep unrestricted sponsor funding, any Sadaqah, and any proposed Zakat tracks separate. Do not collect under or advertise Zakat eligibility until qualified local counsel and an appropriate scholar have reviewed the model, eligibility, custody and allocation. [Islamic Relief's Zakat policy](https://islamic-relief.org/zakat-policy/) is an operational example, not an approval of this project.
- **Proof of dependencies:** the [central bank's annual report](https://bo.bcm.mr/sites/default/files/2026-07/Rapport%20annuel%202025-BCM.pdf#page=43) names wallets, but that does not establish an integration. [UNECE identifies Tivirit](https://unece.org/taxonomy/term/645); verify the prototype's named receiving point with the operator instead of assuming those names refer to the same place.

## Phase 1: earn the right to expand

Choose one approved Nouakchott zone, one accountable local operator, one sponsor, one appropriate crew and haul route, and one confirmed receiver. Run **3–5** small, safely scoped jobs. Reconcile every job from scope and funding to accepted disposal and cleared payment. Keep an incident and exception log rather than dropping unsuccessful bounties from reports.

Track the count of funded/accepted/completed/received/paid jobs separately; actual cost per accepted cleanup; elapsed time from completion to settled worker payment; payment failures; refusals; safety incidents; and disputes open/closed. Report unavailable fields as unknown. Approval to expand should require a usable disposal and pay chain, a sustainable quote that includes operations costs, and resolution of safety or payout exceptions. A pilot is not a representative global impact result.

## Phase 2: test a city system, not a copy of the map

Keep the five roles and evidence model. Swap local permitting, contracts, disposal, currency, language, worker protections, and payout rails through the [City Test playbook](../playbooks/city-test.md). Run the first US test where an existing cleanup partner will co-design it. Atlanta West End is the first candidate from the original strategy; Los Angeles is second for a supplemental route with existing teams. Compare at least two non-US partner paths after Nouakchott, but do not launch them simultaneously.

Position the pilot as **more credible proof and better worker follow-through**, not as a competing crew taking over a city's operations. Start with a small recurring route sponsor or city partner before raising equity. A readiness brief should show the actual cost stack, operating obligations, reconciled settlement, public-safe sample receipt and your unresolved risks. Keep a venture deck separate from a city inquiry or charitable ask; each funds a different thing.

## One decision to take to a partner

Ask the local lead for one test route, one named operating organization, and a confirmed receiving handoff. Ask a potential sponsor for a short discovery conversation about covering a **fully costed** proof-of-work pilot, not a commitment or a speculative valuation. See [unsent outreach templates](../outreach/outreach-drafts.md).
