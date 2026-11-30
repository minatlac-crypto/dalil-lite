# C1 — Platform and Device Baseline (Dalil Lite, Phase 1)

**Owner:** Mina Kamal (Member C) · **Approver:** Member A · **Date:** 2026-11-30
**Status:** PROPOSED. Evidence for Windows is recorded. Android, team devices, Arabic voice and approval are still open (see section 6).

## 1. Baseline decision (proposed)

| Target | Baseline | Reason |
|--------|----------|--------|
| Windows | **Windows 10 22H2 (build 19045) and Windows 11.** Floor = Windows 10 22H2. | Windows 10 22H2 is the machine Member C actually has. Flutter's Windows target supports Windows 10 and later (confirm with `flutter doctor` at install). 22H2 is the final Windows 10 release, and Microsoft's regular support for Windows 10 ended 14 Oct 2025, so Windows 11 is also accepted wherever a member has it. |
| Android | **Android 8.0 (API 26) or higher** | `flutter_tts` documents pause (a workaround on Android) and progress events from API 26. The plugin's own minimum is API 21, so 26 is a project choice, subject to the C3 spike. |

Not promised: anything older than the above, until the team tests it.

## 2. Device inventory

| ID | Device | OS / build | RAM / CPU | Owner | Role |
|----|--------|-----------|-----------|-------|------|
| W1 | Dell laptop (model: ______) | Windows 10 22H2, build 19045.6466 | 4 GB / Intel Core i5-3317U 1.70 GHz | Mina | Primary Windows test device. Low RAM, so builds will be slow. |
| A1 | Spare Android phone (model: ______) | Android ___ (API ___), not yet inspected | ___ | Mina | Candidate Android test device |
| — | Team devices | to collect from Seif, Omar, Hossam | | | |

The iPhone is not a project target and is not used.

## 3. Assistive technology and TTS voices

| Platform | Screen reader | English voice | Arabic voice |
|----------|---------------|---------------|--------------|
| Windows W1 | Narrator (built in); NVDA ___ (installing) | ______ (exact name) | **None installed** by default. See section 5. |
| Android A1 | TalkBack: not yet checked | pending | pending |

## 4. Emulator fallback

- **Windows:** no VM fallback on W1 (4 GB RAM is too little to run a VM). Fallback is a teammate's Windows PC.
- **Android:** an Android emulator is not realistic on W1 (4 GB RAM). Fallback is a teammate's physical Android phone.
- Even where an emulator runs, its voices and audio behave differently from a real phone. The final voice and interruption tests (TTS-07, TTS-08) must use a physical device.

## 5. Findings and risks

1. **W1 has 4 GB RAM.** Flutter builds with Visual Studio and the Android toolchain will be slow, and an emulator is not viable. Mitigation: use VS Code, close other apps while building, and run heavy builds on a teammate's PC if needed.
2. **No Arabic TTS voice on Windows by default.** Only English is installed. The Arabic voice must be added through an Arabic language pack. This is also a product finding: Windows 10 users who want Arabic reading will need to install it. Record the exact voice name once installed.
3. **Android device not verified.** If A1 is below API 26, it cannot be used for the TTS-04 and TTS-06 tests as designed.

## 6. Acceptance checklist

- [x] Windows baseline proposed (Windows 10 22H2 + Windows 11)
- [x] Windows device recorded (W1)
- [ ] Android baseline confirmed against a real device
- [ ] Narrator/NVDA/TalkBack availability checked (Narrator done; NVDA installing; TalkBack pending)
- [ ] Arabic and English voice names recorded
- [ ] Emulator/fallback recorded (done above; confirm with team)
- [ ] Team devices collected
- [ ] Every member can run both targets (Day 3 checkpoint)
- [ ] Member A approval
