# Video pack — under 3 minutes

**File name when you export:** `TeamName_CampusName.mp4` (or `.mov`)  
**Length:** 2:00–2:30. Hard cap **3:00**.  
**What judges must see:** the **whole list moving**, not a talking head.

**Primary (Round 1 + Round 2 base):** Streamlit app at repo root.

```bash
cd /path/to/round2
pip install -r requirements.txt
streamlit run app.py
```

Browser opens (usually `http://localhost:8501`). Full screen. The board looks like a wall track list. Open the **left sidebar** only while recording and click **1 → 5**. Collapse it for still shots.

Backup click-board (no Python): `video/board.html` in Chrome.

---

## What you need (nothing else)

| Resource | Use |
|---|---|
| `video/board.html` | The board. Click **1 → 5** while recording. |
| This script | Voiceover. One person. |
| Screen record | Mac: **QuickTime → New Screen Recording**. Or Zoom record a share. |
| Quiet room + mic | Phone voice memo is fine if you overlay in iMovie/CapCut. |
| 16:9 | Laptop screen. Do not film vertical. |
| Optional | One person as “charge nurse” tapping Accept (you click button 4). |

**Do not need:** hospital, actors in scrubs, stock footage, background music (copyright risk), EHR, real names of patients.

---

## Three beats = the whole film

| Time | On screen | You say (short) | Think-about shown |
|---|---|---|---|
| **0:00–0:20** | Click **1**. Same ESI 3s. Resus occupied. | “ESI says how sick one person is. It does not say who goes next, or into which open space.” | Average score fails the room |
| **0:20–0:55** | Click **2**. **Do not talk over the motion.** Then one sentence. | After rows move: “First minutes only — what they said, how they look, vitals if taken. Chair 12 was quiet. Heart rate rose. Bay opened. The **whole** order changed.” | First minutes + worst case (quiet drifter in surge) |
| **0:55–1:25** | Click **3**, pause, click **4**. | “The assistant **may decide** it will not say can-wait if oxygen was never taken. It **only recommends** who moves. The charge nurse **seals** — or overrides with a reason on the board.” | Decide vs recommend |
| **1:25–1:50** | Click **5**. | “It will not cut every wait. It cuts **dangerous** wait. Replay yesterday before a hospital goes live. AI drafts the room. The nurse signs it.” | Innovation + humans in the lead |
| **1:50–2:10** | Hold KPI log. Fade. | Team name. Stop. | |

If you run long, **cut 5** to one sentence. Never cut beat 2.

---

## Voiceover (read this)

**[Beat 1]**  
An emergency department is not a queue. Half this room has the same score. Resus is full. ESI cannot break the tie.

**[Beat 2 — wait until Chair 12 jumps]**  
In the first minutes we only have their words, how they look, and vitals when they exist. The worst case is not a busy night. It is the quiet patient during a surge. Heart rate up. Bay six just opened. The board ranks the **whole** room — who next, which space — and says why.

**[Beat 3]**  
The assistant does not practise medicine. It may **refuse** a can-wait when vitals are missing. It **recommends** the order. The charge nurse **decides**. Draft until she seals. Nothing written to the chart.

**[Close]**  
We do not promise everyone waits less. We shorten the wait that kills. Replay a shift, then the next hospital. AI drafts. The nurse signs.

---

## How to record (Mac)

1. Open `board.html` in Chrome. Hide bookmarks. Full screen.  
2. QuickTime Player → File → New Screen Recording → select **this window only**.  
3. Click **Reset**, start record, wait 1 second, then **1, 2, 3, 4, 5** with pauses as in the table.  
4. Stop.  
5. iMovie or CapCut: drop the screen file, drop your voice memo, trim to **&lt; 3:00**, export 1080p.

**Pause 2 seconds after click 2** so judges see rows move.

---

## Do not put in the video

- LangGraph, agents, other hackathon products  
- “Night Law” / legal record / we replace nurses  
- Real patient data  
- More than one KPI speech  
- Architecture diagrams  

---

## After export

- Watch once: **did the list physically reorder?** If no, re-record beat 2.  
- Audio louder than you think.  
- Submit with the slides: naming `TeamName_CampusName`.
