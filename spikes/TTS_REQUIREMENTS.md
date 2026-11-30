# C2 — TTS Requirements (Dalil Lite, Phase 1)

**Owner:** Mina Kamal (Member C) · **Approver:** Member A · **Date:** 2026-11-30
**Status:** PROPOSED. Thresholds are provisional until measured in C3, as with A3. Not yet approved.

**Assumptions**
- Arabic and English are both required at MVP quality, with the **same pass bar**. (Plan open question 5; to be confirmed.)
- Targets: Windows (per C1 baseline) and Android (per C1 baseline).
- First smoke-test candidate: `flutter_tts`. This is a test subject, not a decision. C3 decides.

## Requirements

| ID | Pri | Requirement | Pass bar (provisional) |
|----|-----|-------------|------------------------|
| TTS-01 | Must | Arabic and English text is read aloud | Passages P1–P2 read with no skipped or garbled words, per language, per platform |
| TTS-02 | Must | Play starts speech | Speech audible within 1 s of Play (short passage) |
| TTS-03 | Must | Pause stops speech | Audio stops within 0.5 s of Pause |
| TTS-04 | Must | Resume continues from the pause point | After pausing at 3 different points in P5, resume continues within the **same sentence**, never from the start |
| TTS-05 | Must | Speed control | At least 3 audibly distinct speeds (slow / normal / fast), roughly 0.5×–2× of normal; record the raw engine values |
| TTS-06 | Must | Progress events while speaking | **Sentence-level minimum**; word-level is the target. Record the granularity actually delivered per platform |
| TTS-07 | Must | Interruption handling | On audio-focus loss (call, other audio app, app minimised): no crash, no silent hang, UI state is accurate (paused or stopped), and the user can resume or restart from the last sentence |
| TTS-08 | Must | Coexists with screen readers (NVDA, Narrator, TalkBack) | Play, Pause and speed are reachable and announced by name; screen-reader and TTS speech overlap for no more than the control announcement (about 1 s); otherwise document the supported configuration |
| TTS-09 | Should | Mixed Arabic/English text | P3 is intelligible in both languages in one utterance |
| TTS-10 | Should | Numbers and dates | P4 is read correctly in both languages |

A requirement with no measurable result is **Blocked**, not Pass. A Blocked Must triggers the fallback below.

## Known risks, from `flutter_tts` documentation (verify in C3)
- Speech marks are listed for Android (API 26+) but **not for Windows**, so TTS-06 on Windows is the main risk.
- Android has no native pause. The plugin works around it using range callbacks (API 26+), and offsets reset on resume. TTS-04 must be tested, not assumed.
- `isLanguageAvailable` is not listed for Windows. Check Arabic voices through the voice list and OS settings.

## Fallback if TTS-06 fails on a platform
Speak **one sentence at a time** from the app: the app splits the page text into sentences and queues them itself. Progress is then known per sentence without engine events, and pause/resume becomes "stop and replay the current sentence". C3 must test this; C8 is the time-boxed spike if C3 is inconclusive.

Test passages and the results sheet: `TTS_TEST_PASSAGES_AND_RESULTS.md`.
