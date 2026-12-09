# Hackathon submission

Metrics was built for the Imperial Global Hackathon Hong Kong and Macau 2026. This page holds the judge-facing material that used to sit in the main README.

<p align="center">
  <img src="assets/readme/banner.svg" alt="Metrics: the work-injury event record for delivery riders" width="100%">
</p>

<p align="center"><i>"Statutory compensation for injuries at work."</i> Hong Kong 2026 Policy Address, para 385</p>

<p align="center">
  <b>Imperial Global Hackathon Hong Kong and Macau 2026</b> · University track · Challenge 6, open challenge · Team Metrics
</p>

## For the judges

Five minutes to verify everything yourself: [docs/JUDGES_GUIDE.md](JUDGES_GUIDE.md). How we answered Imperial's feedback on our problem statement: [docs/research/IMPERIAL_FEEDBACK.md](research/IMPERIAL_FEEDBACK.md).

Imperial's suggested workflow is effectively the marking scheme. Here is where each step lives.

| Step | What Imperial asked for | Where it is |
|---|---|---|
| 1. Evidence base | Ten or more peer-reviewed sources, scale and burden, the named gap | [Evidence base](BUSINESS.md#evidence-base), [docs/research/EVIDENCE_TABLE.md](research/EVIDENCE_TABLE.md), [docs/research/MARKET_REFRAMING.md](research/MARKET_REFRAMING.md) |
| 2. Design and build | Research-grade prototype, replicable methods, failure modes | Live site, [ml/](../ml/), [firmware/](../firmware/), [hardware/](../hardware/), [What this does not prove](DETECTOR.md#what-this-does-not-prove) |
| 3. Validate and stress-test | Real or simulated data, sensitivity, uncertainty, honest limits | Bootstrap CIs, leave-subjects-out folds, a synthetic rider set it never trained on, threshold sweep, [validation/](../validation/) |
| 4. Translation | Regulatory path, financial model, stakeholders, risk register | [Business model](BUSINESS.md#business-model), [docs/research/INSURANCE_MODEL.md](research/INSURANCE_MODEL.md), [docs/research/GOVERNANCE.md](research/GOVERNANCE.md) |

**STEMB convergence.** Engineering builds the detector and the app. Natural sciences builds the helmet clip and the drop rig. Medicine sets the triage bands from head-impact literature. Business designs the parametric trigger and who pays whom. Law maps the record to the proposed regime and the privacy ordinance. Take any one out and the record stops being usable by the people who need it.

**Why open challenge.** Occupational injury of platform workers is not ageing, AI governance, green tech, TCM or infrastructure. It sits in Challenges 1 to 5's blind spot and is anchored in para 385 of the 2026 Policy Address.

## Team

| | Pillar | Role |
|---|---|---|
| Karina Kalicka-Molin | Engineering | ML, software |
| Simone Copetti | Engineering | ML, software |
| Hannes Ganske | Natural sciences | Hardware, CAD, electronics |
| Maalon Jochmann | Medicine and health | Legal and regulatory research, trauma triage |
| Alysa de Haas | Business | Business case, insurance mechanism |

## Key dates

| Date | |
|---|---|
| 25 Oct 2026, 23:59 HKT | Submission deadline |
| 14 Nov 2026 | Grand Final, HKSTP Data Technology Hub, Tseung Kwan O |
