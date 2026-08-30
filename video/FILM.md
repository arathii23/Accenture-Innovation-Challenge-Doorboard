# Film this — Round 2 demo video (Sap_accenture)

Hospital: **Kaveri General Hospital, Bengaluru**  
Team: **Sap_accenture** · Accenture Innovation Challenge 2026 · PatientTriage.ai

Judges mark **reinvention** only if they **see the whole list move**. Do not talk over that click.

**Score impact:** This video + a hosted link matter more than any further engine tweak. Film this before polishing copy.

## Run (local or hosted)

```bash
cd /path/to/round2
python3 -m pip install -r requirements.txt
python3 -m streamlit run app.py
```

- Local: http://localhost:8501 · full screen  
- Hosted: paste the Streamlit Cloud URL from [HOSTING.md](../HOSTING.md) once live  

**Stop any old server first.** Sign in as **Priya Nair (Charge nurse)**. Stay on **Floor** for beats 1–4; switch to **Demo** only for beat 5.

### What the Floor looks like (match the frame)

1. Blue header — hospital + Floor / Demo  
2. **Open spaces** — full-width strip (Resus / Bays / Chairs / Isolation)  
3. Three columns — **Next up** (left) · **Waiting list** (middle) · **Your desk** (right)

## Five beats. Target ~2:30–2:45.

### Beat 1 — 0:00–0:25 · setup (do not click yet)

Frame: Open spaces + Next up #1 + middle list visible.

**Say:**  
“Kaveri General, Bengaluru. ESI scores one person. Half this room can look like ESI 3. ESI cannot say who goes next, or into which open space. DoorBoard proposes that. It is not in the chart until I confirm.”

Point at **In 5 seconds** on Next up, then the Open spaces strip.

### Beat 2 — 0:25–1:05 · the reinvention click

On **Your desk → Floor events**, click: **Patient getting worse · bay free**

**Silence** until Joseph needs your eye / list reorders and a bay shows free.

On **Next up** or the event card: **Accept move** (or Send).

**Then say:**  
“First minutes only — what they said, how they look, vitals if taken. Same ESI 3. The **whole** list moved. That is ranking the room, not a new score.”

If the table does not obviously reorder, **re-record this beat**.

### Beat 3 — 1:05–1:40 · you still decide

On Next up: **Change** on a name → Keep / Move up / Send with a typed reason.

**Say:**  
“I disagree. Reason stays on the board. I still decide. Chart write stays off.”

Optional: switch middle filter to **Needs your eye** and tap Chart / Change once — shows the worklist without hunting.

### Beat 4 — 1:40–2:05 · surge honesty

Desk: **Busy night — many more arrivals**

**Say:**  
“Three times the volume. We protect the unstable first. Mild waits can grow — on purpose. We say that out loud.”

Optional one-liner: auto queue-watch ticks safe waits without a button.

### Beat 5 — 2:05–2:40 · Evidence (Demo mode)

Switch header to **Demo**. Open **Evidence · how we know it works**.

**Say:**  
“Under-triage zero on our reference set. Over-triage is the price — thirteen percent. NEWS2 and PEWS, not a private thermometer scale. The charge nurse still confirms. Sap_accenture. Accenture Innovation Challenge 2026.”

Stop. Do **not** open Model AUC unless a judge asks — keep the video short.

## Do not say

LangGraph, agents, we replace nurses, everyone waits less, live FHIR, “0% under-triage in every hospital forever.”

## File name

`Sap_accenture_YourCampus.mp4` (or `.mov`)
