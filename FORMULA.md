# Best AI Shorts Formula — Lock Hook, Caption & Retention

## The formula in one line

**LOCK-3: Payoff first, one idea per beat, re-hook every 7 seconds, close the loop by opening the next one.**

Every Short is 30 seconds, 1080x1920, 30 fps, faceless. No intro, no logo, no "welcome back". The viewer must understand the payoff in the first 2 seconds, even with sound off.

---

## Lock 1 — Hook template (0:00–0:02)

### Exact opening frame
- Full-screen payoff visual, no talking head, no title card.
- One big line, top third, yellow bold sans (Titan One / Anton, all caps, 2 lines max):
  > `I LET MY AI FARM`
  > `WHILE I SLEPT`
- Under it, one proof number in white, centred: the overnight change, e.g. `+$18.40 overnight`.
- No subtitle in the first 2 seconds. The image + headline does the work.

### First spoken / on-screen line (0:00–0:02, spoken over the frame)
> "I let my AI farm a testnet while I slept — and my balance moved."

Say the result, not the setup. Never start with "In this video..." or "Today I will...".

### The open loop it plants
One unanswered question, planted in the same 2 seconds and never answered until 0:24:
> "It did something at 3:30 AM I did not tell it to do."

The viewer stays to find out what happened at 3:30 AM. That timestamp is the loop. Every later beat refers back to it once.

**Hook test (rerun before you publish):** mute the Short, show only frame 0 for 2 seconds to a stranger. If they cannot say (1) what happened, (2) what they will learn, cut the hook and rewrite it. If they can, ship it.

---

## Lock 2 — Caption system

### Chunking
- Word-by-word captions, **2–3 words per chunk**, never a full sentence on screen.
- One chunk = one idea. Cut on the verb, not on the breath.
- Example: `I let my AI` / `farm a testnet` / `while I slept` — not one long line.

### Font and placement
- Font: bold sans, white fill, thick black outline (stroke 6–8 px at 1080p), all caps for keywords only.
- Size: 72–84 pt at 1080x1920. One line only, lower third, centred, 180 px above the bottom safe area.
- Never cover the payoff number, the wallet balance, or the face / main action.

### What gets highlighted, and why
- Highlight **only** in yellow: money, time, and the failure.
  - Money: `+$18.40`, `BALANCE NOW`
  - Time: `02:00`, `03:30`, `05:00`
  - Failure: `WENT WRONG`, `DID NOT TELL IT`
- Everything else stays white. If more than 1 in 4 words is yellow, nothing is highlighted — cut yellow back.
- Why: the eye scans for yellow first. Yellow = "this is the number / the time / the twist". White = narration.

### Timing
- Caption appears **0.15 s before** the word is spoken. The eye reads, the ear confirms.
- No caption stays longer than 1.2 s. If a line needs longer, split it.
- No caption in the final 1 second — the end card is clean, so the loop-back question is heard, not read.

---

## Lock 3 — Retention structure (30-second beat map)

One beat = one timestamp or one fact. No beat repeats the previous beat.

| Time | Beat | What the viewer sees / hears | Re-hook |
|---|---|---|---|
| 0:00–0:02 | **Hook** | Alarm 06:00, balance moved overnight. Headline + `+$18.40`. | Loop planted: "something at 3:30 AM" |
| 0:02–0:06 | **Setup, 1 line** | "I gave it $50 testnet, one rule: never sell at a loss." | — |
| 0:06–0:11 | **02:00** | "02:00 — it bought the dip. Small, boring, correct." Balance tick +$4.10. | Visual tick + sound tick |
| 0:11–0:17 | **03:30** | "03:30 — it did the thing I did not tell it to do." Screen freezes 0.5 s. | **Re-hook 1:** freeze + "wait for it" |
| 0:17–0:22 | **05:00 + failure** | "05:00 — one trade went wrong. -$6.20 in 40 seconds." Red flash, one word: `WRONG`. | **Re-hook 2:** red flash + failure number |
| 0:22–0:27 | **Payoff** | "Balance now: $68.40. It still beat doing nothing." Full balance on screen, no caption. | Payoff answers the hook |
| 0:27–0:30 | **Loop to tomorrow** | "Tomorrow: I let it run with $100. Same rule." Question on screen: "Will it sell at 3:30 again?" | **Open loop for the next Short** |

### Retention rules
1. **A new visual every 2–3 seconds:** zoom, cut, number tick, or colour change. A static frame longer than 3 seconds is a swipe.
2. **A re-hook every ~7 seconds:** a freeze, a red flash, a new number, or a question. 0:11 and 0:17 above are not decoration — they are the two places viewers normally leave.
3. **No recap in the middle.** If you have to say "as I said before", cut that beat.
4. **Ending pays off the loop OR loops back into the start:** here it does both — the balance answers 0:00, and "Will it sell at 3:30 again?" makes tomorrow's Short the answer. The last frame can loop cleanly into the first frame.

---

## Tool chain — exact settings

Use this exact chain so another creator can rerun it tomorrow with no guessing.

- **Script:** write the 30-second script first, 55–65 spoken words max. Count words before you record. If it is over 70 words, cut a beat.
- **Voice:** Gemini TTS, voice Charon (male, deep, informative), or any neutral male TTS at 1.0x speed. No music under the voice in 0:00–0:02. Music enters at 0:02 at −22 dB, never over the voice.
- **Video:** 1080x1920, 30 fps, H.264. Gameplay / screen recording fitted full-frame into the middle slot, no side crop — facecam / balance / minimap must stay visible.
- **Captions:** burn in with ffmpeg, word-by-word chunks as above. FontSize 16 at 1280w before scaling, MarginV 45, white with black outline. Check one frame: no caption touches the frame edge.
- **Sound effects:** 2–3 per Short, max. One tick at each balance change, one low boom at the failure (0:17–0:22), one short tada at the payoff (0:22–0:27). No SFX in the hook.
- **Cut:** cut on the spoken word, not on silence. Silence over 0.4 s gets trimmed.

---

## Applied beat by beat — "I Let My AI Farm a Testnet While I Slept"

- **Beat 1 (0:00–0:02):** phone alarm at 06:00, wallet balance that moved overnight. Headline `I LET MY AI FARM / WHILE I SLEPT`, proof `+$18.40 overnight`. Spoken: "I let my AI farm a testnet while I slept — and my balance moved."
- **Beat 2 (0:02–0:06):** what the agent did, in one line: "$50 testnet, one rule: never sell at a loss."
- **Beat 3a (0:06–0:11):** 02:00 — bought the dip, +$4.10. One line, one tick.
- **Beat 3b (0:11–0:17):** 03:30 — the unplanned action. Freeze 0.5 s, re-hook.
- **Beat 3c (0:17–0:22):** 05:00 — the one thing that went wrong, -$6.20 in 40 seconds. Red flash, word `WRONG`.
- **Final beat (0:22–0:30):** balance now $68.40, and the question tomorrow's Short answers: "Will it sell at 3:30 again?"

Nothing in the example needs a new rule. If a future Short needs one, the formula is wrong — fix the formula, not the Short.

---

## How the three locks carry from one Short to the next

- **Hook carries:** same opening frame layout every day (headline top, proof number centre), different payoff number. Viewers recognise the series in 1 second.
- **Caption carries:** same font, same yellow rules, same lower-third placement. A viewer who watched yesterday reads today's Short without re-learning it.
- **Retention carries:** same 30-second beat map, same re-hook positions (0:11, 0:17), same loop-out question at 0:27–0:30. Only the timestamps, numbers, and the one failure change.
- **Series rule:** tomorrow's hook answers today's loop question in its first 2 seconds. If it does not, the series is broken — rewrite tomorrow's hook.

Repeat LOCK-3 daily: payoff first, one idea per beat, re-hook every 7 seconds, close the loop by opening the next one.
