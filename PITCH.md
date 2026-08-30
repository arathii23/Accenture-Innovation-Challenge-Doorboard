# DoorBoard — Pitch script

**Team:** Sap_accenture · PatientTriage.ai · Accenture Innovation Challenge 2026
10 slides, ~3 minutes spoken, live demo on Floor mode.

Deck: `DoorBoard_Round2.pptx` · Run: `python3 -m streamlit run app.py` · Film: `video/FILM.md` · Host: `HOSTING.md`

> After Cloud deploy, put the public URL here: **Hosted demo:** _pending_

---

## Slide 1 — The gap

ESI scores one person. The night needs a door list.

Sixteen of our thirty patients are ESI 3. Inside that tie, the order is one tired nurse's judgement. Published work puts nurse triage accuracy at 59.8%, and 41.4% at the ESI 2/3 boundary — the boundary that decides who deteriorates in a chair.

**Say:** "Who goes next, into which open space, on the first minutes of data."

## Slide 2 — Product in one line

DoorBoard is a live ED door list. AI suggests, the charge nurse decides, nothing is written to a chart.

## Slide 3 — Live demo, 60 seconds

1. **Next up** — read the five-second reasons, hit **Send**.
2. Try to move a held patient down — the safety confirmation stops you.
3. **Busy night** — 3× volume with a shifted acuity mix.

Do not talk over the click where the whole list reorders. That is the moment.

## Slide 4 — What we can prove

| | Normal | 3× surge |
|---|---|---|
| Under-triage | 0.0% | 0.0% |
| Over-triage | 13.3% | 23.3% |
| Critical sensitivity | 100% | 100% |

**Say:** "Under-triage is zero. Over-triage is what that costs, and in surge the cost goes up while the line holds. Here is the curve we picked the cutoff from."

Then show the threshold sweep. This is the slide that separates a claim from a result.

## Slide 5 — Time to first assessment

DoorBoard 23.2 min to unstable. ESI-only 29.4. First-come-first-served 59.4. Mild waits go up 75 minutes.

**Say:** "We shorten dangerous waits, not every wait, and we tell you which. That number is computed by a replay in the repo, not typed into a slide."

## Slide 6 — Where the numbers come from

NEWS2 for adults. PEWS against APLS bands for children, five age strata. Every deviation is listed.

**Say:** "Round 1, we had one pediatric band from zero to seventeen. A sixteen-year-old with a resting heart rate of sixty-four was flagged as concerning, because he was carrying infant thresholds. That is the exact error the brief warns about, one level down. We found it, we fixed it, and the before-and-after is a panel in the product."

Owning this is stronger than hoping nobody checks.

## Slide 7 — Rules are the floor, the model is the ceiling

A calibrated gradient-boosted model predicts P(critical within 4h). AUC 0.82, Brier 0.134, reliability curve on screen.

**Say:** "It takes the maximum. The model can raise someone the rules under-rate — here it pulls the hypoxic asthmatic child up. It can never lower anyone. If the model is wrong in the unsafe direction, nothing happens."

Then, before anyone asks: "It is trained on a synthetic cohort. The generative process is written out so you can check it is not circular. Swapping in MIMIC-IV-ED is one function."

## Slide 8 — Governance

DPDP s.7 for triage — a collapsing patient does not consent to being scored. s.6 consent for retraining, which is where a refusal actually bites. s.9 for the five children in the room, the highest-penalty part of the Act.

**Say:** "The model input is twelve physiological features. No caste, no religion, no address, no payer. That is a bias control as much as a privacy one."

## Slide 9 — Market and roadmap

KATE predicts a better ESI for one patient. We consume ESI and rank the room against live space. Complementary, not competing.

Phase 0 is replacing our synthetic evidence with real retrospective data and clinician-adjudicated labels. That is the first phase, not the last.

## Slide 10 — Ask

**Say:** "Judge the fact that we can tell you our under-triage rate, what it costs, and show you the curve we chose it from. Nobody in this category publishes that."

---

## Answers to the questions we expect

**"Where did your weights come from?"** NEWS2 and APLS. Deviations listed in `bands.DEVIATIONS`, three of them, all raising sensitivity.

**"Your evidence is synthetic."** Yes, and we said so first. What we are demonstrating is that the measurement apparatus exists and the tuning is honest. Phase 0 replaces the cohort.

**"Who labelled the reference set?"** We did. It is a team consensus over synthetic patients and it is labelled as not-ground-truth in the code, the UI and the README.

**"Isn't the 0% under-triage number circular — you picked the cutoff that produces it, on the same set you're measuring it on?"** Yes, and we're saying so before you ask. The rule threshold is swept and fixed against these 30 patients (`TUNING_NOTE` in the code says this explicitly); there's no held-out set for the rules the way there is for the ML layer (train/calibrate/test, 2,940/1,260/1,800). What the sweep actually proves is that the tuning is *honest* — you can see exactly what under-triage costs in over-triage at every cutoff — not that the approach generalizes. Phase 0's real cohort is where the threshold gets tested on data it wasn't fit to.

**"Isn't 13% over-triage bad?"** It is the price of 0% under-triage on this set, and we can move it — the sweep shows exactly what each cutoff buys and costs.

**"What if the model is wrong?"** It can only lift. The rules floor holds.

**"How fast?"** 0.67 ms per patient, 52 ms for the room, 139 ms at 90 patients.
