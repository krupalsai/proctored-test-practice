# Practice proctored test

A single-page rehearsal for real proctored tests and AI interviews. It checks the full setup — camera, microphone, entire-screen share, check-in photo, fullscreen — then runs a short timed test with the same rules real proctoring tools enforce: no tab switches, no copy/paste, no shortcut combos, face visible, quiet room.

## Use it

Open the live page in Chrome or Edge on a laptop/desktop:

https://krupalsai.github.io/proctored-test-practice/

1. First pick your side: **Candidate** (you take the test) or **Interviewer** (you watch the candidate's live camera, screen, violations, flags and snapshots in the monitor panel).
2. Optional live link between two devices: the candidate taps **Create session code** and shares the 6-character code; the interviewer picks Interviewer on their device, enters the code, and watches the candidate's camera and screen live (WebRTC, device-to-device; nothing is recorded or stored).
3. Allow camera + microphone when asked.
4. Share your **entire screen** (not a single tab or window).
5. Capture the check-in photo.
6. Start the test and sit the full 10 minutes without switching tabs. Aim for **0 violations**.

The interviewer sees the candidate's check-in photo, live camera and screen, every action as a live event, a camera snapshot every 60 seconds, and at the end a full report: score, violations, flags, integrity verdict, snapshot strip (movement evidence) and the complete integrity log.

If the camera shows "device not found": plug in the USB webcam, turn ON Windows Settings → Privacy & security → Camera and Microphone, close other apps using the camera (Meet, Zoom, Teams), then tap Allow camera + mic again.

The 6 questions are simple aptitude averages. The score is not the point — the point is proving your camera, mic, screen share and fullscreen setup works before the real test, and learning which keys and actions real proctoring tools flag.

## Hotkey trainer

Before starting, use the hotkey trainer on the page: click the box and press any key or combo (Ctrl+C, F12, Alt+F4…) to see instantly what it does and how real proctored tests treat it.

## Notes

- Everything runs locally in your browser. No video, audio, photo or answers leave your machine.
- One tab switch counts as one violation (blur + visibility events from the same action are counted once, like real tools).
- Screen share is required to start where the browser supports it.
- Built as interview/test tech rehearsal. Not affiliated with any proctoring vendor.
