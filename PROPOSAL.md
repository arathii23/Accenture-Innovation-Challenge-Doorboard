# DoorBoard — Detailed Business Proposal

**Team:** Sap_accenture  
**Members:** Aaditya Rathi · Shivesh Shukla · Priyanshi Agarwal  
**Institute:** Indian Institute of Technology Kanpur  
**Track:** PatientTriage.ai · Accenture Innovation Challenge 2026

> Demonstration proposal. Synthetic patients, synthetic training cohort. Not a clinical system of record and not clinically validated.

---

## 1. The problem

An emergency department decides two things every few minutes: **who goes next**, and **into which open space**. Both decisions sit with one charge nurse who is already running the floor.

**What ESI does well.** It scores one person at a time on a 1–5 scale. That is necessary.

**What ESI does not do.** It does not rank a full waiting room against *live* capacity. It also produces large ties: in our demo set, sixteen of thirty patients are ESI 3 — a realistic share. Inside that tie, order becomes judgement under fatigue.

**Why the cost is real.** Published work is blunt:

- Mistriage in roughly **one third** of ESI v4 encounters (JAMA Network Open).  
- Average **under-triage ~10.7%** and over-triage ~6.2% in an ESI validation study.  
- Nurses correct **59.8%** overall and only **41.4%** at the ESI 2/3 boundary (Mednition KATE vs study clinicians) — the boundary that decides who decompensates in a chair.

**Who feels it.** Charge and triage nurses first; ED leadership next (throughput, left-without-being-seen, medico-legal exposure); patients who wait in the wrong order last and worst.

**Why this moment.** Volume can swing quiet → 3× in one shift; the first minutes of data are thin; adult-calibrated thresholds silently mis-score children and older adults.

## 2. The solution

**DoorBoard is a live ED door list.** The engine suggests order and destination. The charge nurse confirms, holds or changes. Nothing becomes clinical truth without that action, and this build never writes to an EHR.

| Layer | What it does | Method |
|---|---|---|
| Score | Age-appropriate acuity plus an information score | NEWS2 (18+), PEWS/APLS (under 18) |
| Second opinion | Calibrated P(critical within 4h) beside the rules | GBM + isotonic calibration |
| Rank | Whole-room order against open resus / bay / chair / isolation | deterministic |
| Watch | Deterioration trend on serial vitals, wait ceilings by ESI | computed trend |
| Control | Send / Hold / Change, reason-coded audit, safety confirmation | — |
| Learn | Overrides become reviewable weight proposals | human-approved only |
| Scale | Same engine across urban / district / rural, three maturity tiers | profile config |

**Deliberate architectural choice.** The rules are the floor and the model is the ceiling. `ml.blend()` takes the maximum, gated at p ≥ 0.45. The model can raise a patient the rules under-rate. It can never lower anyone. If the model is wrong in the unsafe direction, nothing bad happens; if the rules are wrong in the unsafe direction, the model catches it. That asymmetry is the whole safety argument, and it is four lines of code you can read on stage.

## 3. What we measured

All figures computed by `evaluation.py` on a 30-patient reference set, re-derivable in the app and in the test suite.

| | Normal | 3× surge |
|---|---|---|
| Under-triage | **0.0%** | **0.0%** |
| Over-triage | 13.3% | 23.3% |
| Exact tier match | 86.7% | 76.7% |
| Critical sensitivity | 100% | 100% |

Time to first assessment, three orderings: DoorBoard reaches unstable patients at a mean of **23.2 min**, versus 29.4 min on ESI-only ordering and 59.4 min on first-come-first-served. Worst-case unstable wait drops from 69 min (ESI-only) to 48 min. The cost is 75 minutes of additional mean mild wait, which we state rather than bury.

Latency: 0.67 ms per patient, 52 ms to re-rank 30, 139 ms to re-rank 90.

**Caveat, stated first not last.** The reference labels are a team consensus over synthetic patients and no clinician has signed them off. The training cohort is synthetic. A second, distinct limitation: the rule-engine threshold (`TIER_CUTOFFS`) is swept and fixed against this same 30-patient set — unlike the ML layer, which has a genuine held-out split — so 0% under-triage is partly a function of choosing the cutoff for it, not evidence the rules generalize. These numbers demonstrate that the measurement apparatus exists and that the tuning is honest — they are not clinical evidence, and the roadmap below treats getting real, held-out evidence as phase one, not phase four.

## 4. Business case

**Value mechanism.** DoorBoard does not claim to make nurses faster. It claims to change the *order*, and the order is what determines who deteriorates in a chair.

Illustrative annual model for one 420-visit/day urban ED, with every input labelled as an assumption a customer would replace with their own data:

| Line | Assumption | Annual |
|---|---|---|
| Annual ED visits | 420/day × 365 | 153,300 |
| LWBS baseline | 3% of visits | 4,599 patients |
| LWBS reduction target | 15% relative, from earlier flagging of long-waiting mild cases | 690 patients retained |
| Contribution per retained visit | ₹2,400 | **₹1.66 crore** |
| Under-triage events avoided | 0.5% of visits currently under-triaged; 30% addressable | 230 events |
| Avoided cost per event | ₹40,000 blended (extended stay, escalation, claims reserve) | **₹0.92 crore** |
| Charge nurse time returned | 90 sec/decision × 40 decisions/shift × 3 shifts | ~1.8 FTE-hours/day |
| **Indicative gross annual benefit** | | **~₹2.6 crore** |

Against an assumed ₹35–50 lakh year-one cost per site (licence, integration, change management, clinical governance), payback lands inside the first year at these assumptions. **Every one of those numbers is an assumption, not a finding.** The point of presenting them is that the model is legible and a customer can substitute their own LWBS rate and contribution margin in five minutes.

**Buyer.** Hospital ED operations and clinical informatics, delivered through Accenture Health. Not a consumer symptom checker.

## 5. Competitive landscape

Naming the field, because assuming a category is empty is the fastest way to lose credibility with a panel.

| Player | What it does | Where DoorBoard differs |
|---|---|---|
| **Mednition KATE** | ML + clinical NLP predicting ESI acuity from EHR data. ENA's official AI triage partner. Strongest published results in the category: 75.7% accuracy vs nurses' 59.8%, and 80% vs 41.4% at the ESI 2/3 boundary | KATE predicts *a better ESI for one patient*. DoorBoard consumes ESI and solves the next problem: ordering the whole room against live capacity. Complementary, not competing — KATE would be a good upstream input |
| **Epic deterioration and ESI predictive models** | Native EHR scores, deep integration | Requires Epic-class maturity. DoorBoard is designed to degrade to paper-roster and CSV-bed sites, which is most of India |
| **Manchester Triage System** | Established non-US 5-level scale | A scale, not software. DoorBoard is scale-agnostic and can rank within MTS bands |
| **Qventus, LeanTaaS and flow-optimisation tools** | Hospital-wide capacity and OR scheduling | Operate at a planning horizon of hours to days. DoorBoard operates at the door, in seconds |

**Our defensible wedge:** whole-room ranking against live space, at low integration maturity, with the safety asymmetry measured rather than asserted. Nobody in the list above publishes their under-triage rate against a stated reference and shows you the threshold sweep that produced it.

## 6. Roadmap

| Phase | Duration | Scope | Team | Exit criterion |
|---|---|---|---|---|
| **0 — Clinical grounding** | Weeks 1–8 | Replace synthetic cohort with MIMIC-IV-ED or partner retrospective data. Clinician-adjudicated reference labels replacing ours (minimum 2 independent raters + a tiebreaker, inter-rater agreement reported). Ethics review / IEC submission at the partner site. Re-fit `ml.py` on real outcomes, re-run the threshold sweep, re-set the escalation cutoff from the new curve rather than carrying over the synthetic one | 1 clinical lead (part-time advisor), 1 ML engineer, 1 data engineer | Under-triage measured on real retrospective data, published internally, with inter-rater agreement stated alongside it |
| **1 — Shadow pilot, 1 site** | Months 3–6 | Read-only. Door list runs beside the existing process, nobody acts on it. Read-only bed and roster feeds. Charge-nurse RBAC. 30-day retention. Weekly comparison of DoorBoard order vs what actually happened, reviewed with the site's ED lead | 1 clinical champion at the site, 1 integration engineer, 1 PM | Agreement rate with nurse decisions; zero safety incidents attributable to the tool; site sign-off to proceed to live |
| **2 — Assisted live, same site** | Months 6–10 | Nurses act on it, every decision confirmed. Override capture live. Feedback proposals reviewed monthly by a named clinical owner, changes require sign-off before any weight moves. Staff training: 30-minute session + laminated one-pager, no e-learning module required | Same site team + 1 clinical safety officer (governance, part-time) | Override rate stable; LWBS and time-to-unstable-bay measured against pre-period; staff usage rate (not just availability) above 80% of eligible shifts |
| **3 — Multi-site** | Months 10–18 | District and rural profiles activated. Specialty policies (stroke transfer vs treat on site) configured per site. Staffing-shock playbooks. Live HL7/FHIR read adapters replacing the read-only mocks — ADT feed for arrivals, bed-management feed for capacity, no write-back | 1 solutions architect, 2 integration engineers, 1 clinical lead per new site | Transfers to a site with different maturity without re-tuning the scoring engine, only the profile config |
| **4 — Scale** | Month 18+ | Regional rollout. Significant Data Fiduciary obligations: DPIA, independent audit, DPO appointed. EHR write-back only after governance sign-off, starting with the audit log, not the score | Central platform team + 1 DPO + per-region clinical governance lead | Regulatory posture cleared; unit economics confirmed on three site archetypes (urban/district/rural) |

### Integration and technical architecture

**Where DoorBoard sits.** It is a decision-support layer, not a system of record. It reads from hospital systems and writes only to its own audit store — no field in an EHR is ever set by DoorBoard directly, in this build or the Phase-1/2 plan.

| Feed | Source system (typical) | Protocol | Direction | Failure mode if unavailable |
|---|---|---|---|---|
| Patient demographics, arrival | ADT (Admission-Discharge-Transfer) feed | HL7 v2 ADT^A04, or FHIR `Patient`/`Encounter` | Read-only | New intake falls back to the manual form already in the prototype — the app degrades to its current standalone mode, it does not stop working |
| Vitals | Bedside monitors via the hospital's vitals system, or nurse-entered | HL7 v2 ORU, or FHIR `Observation` | Read-only | Vitals stay nurse-entered, exactly as today; information score simply reflects lower completeness |
| Bed / bay state | Bed management system | REST/FHIR `Location`, or a scheduled CSV export where no API exists | Read-only | Capacity strip freezes at last known state and is flagged stale in the UI rather than silently shown as current |
| Staff roster | Rostering system, or a manual charge-nurse login | REST or manual entry | Read-only | RBAC falls back to a single shared charge-nurse role, logged as such |

**Why read-only in Phases 1–3.** Every write DoorBoard could make (a bed assignment, a priority flag in the EHR) is a decision a clinician should own. The system's whole safety argument — recommend, never decide — is easiest to keep true if the software architecture makes writing back structurally hard, not just policy-forbidden. The only thing DoorBoard ever writes is its own append-only audit log.

**Degrading gracefully by site maturity.** The three hospital profiles in this build (`urban` / `district` / `rural`) are a stand-in for a real finding: EHR maturity varies enormously between a 500-visit/day urban trauma centre and a 100-visit/day rural ED. DoorBoard's minimum viable input is the same four-field intake form already in this prototype — complaint, look, arrival mode, and whatever vitals are available. A site with no ADT feed at all still runs, just with the information score permanently capped lower, which is visible in the UI rather than hidden.

**What does not change across sites.** The scoring engine, the age bands, the NEWS2/PEWS references, the safety-hold logic and the override gate are identical everywhere. Only the `HospitalProfile` config (bay counts, resus counts, chair counts, isolation counts, visit volume) changes per site. This is why Phase 3's exit criterion is specifically "transfers without re-tuning the engine" — the architecture is built so that scaling is a config change, not a rebuild.

## 7. Risks and mitigations

| Risk | Why it is real | Mitigation |
|---|---|---|
| **Automation bias** | The known failure mode of decision support: staff stop reading and start clicking | Recommend-only; mandatory confirm; five-second reason on every row; override always one tap; Floor and Demo modes separated so the nurse view stays uncluttered |
| **Under-triage** | Categorically worse than over-triage | Escalate under uncertainty; refuse can-wait on missing SpO2; ML can only lift; measured at 0.0% and reported with its over-triage price |
| **Our evidence is synthetic** | The most legitimate attack on this submission | Named first, not buried. Phase 0 exists specifically to replace it, and the swap is one function |
| **Model drift** | Cohort shifts, the model silently degrades | Held-out metrics re-reported per release; reliability curve visible in-product; proposals human-approved, never auto-applied |
| **Alert fatigue** | Over-flagging teaches staff to ignore flags | "Needs your eye" is grouped and bounded, not a raw stream; over-triage is tracked as a cost line, not ignored |
| **Wrong site fit** | A workflow built for a trauma centre fails in a rural ED | Three profiles varying scale, specialty and maturity; degraded EHR mode uses first-minute facts only |
| **Privacy and unfair use** | Health data, vulnerable patients, high penalties | DPDP s.7 basis for triage, s.6 consent for retraining, s.9 handling for the five children in the demo room; no protected attribute is in the model input at all. See GOVERNANCE.md |
| **Workarounds** | Fatigued staff route around anything that slows them | One-tap send; 52 ms re-rank; nurse keeps the decision, so there is nothing to route around |

## 8. What we are not claiming

- Not diagnosis, treatment or discharge advice.
- Not a live EHR integration in this build. Read-only mocks.
- Not clinically validated. Synthetic patients, synthetic training cohort, team-authored reference labels.
- Not a replacement for a triage nurse, and not a tool that can downgrade one.

## 9. Ask

Take DoorBoard forward as the PatientTriage.ai prototype that:

1. treats the **waiting room** as the unit of decision,  
2. keeps the **clinician in the lead**, and  
3. **publishes its own error rates** in both directions.

The thing we most want judged is not the chrome of the interface. It is this: we can state our under-triage rate, state what it costs in over-triage, and show the threshold curve we chose it from.

---

**Sap_accenture · Aaditya Rathi · Shivesh Shukla · Priyanshi Agarwal · IIT Kanpur**
