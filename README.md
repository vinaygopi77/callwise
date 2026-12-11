# Callwise: one ask, many calls

A concept exploration of a voice AI that **calls several shops at once** for you
(AC repair, plumber, movers), compares what they said, and comes back with prices,
time slots and proof clips. You approve the plan, step in only when the AI needs you,
and your address is shared only with the shop you book.

**Live demo:** https://vinaygopi77.github.io/callwise/

Open it on a phone (Chrome or Safari). Add `#b` to the link to see results variant B.

## What to try
1. Open the **Callwise** tab (last tab) and tap the mic, or type "AC repair under 800".
2. Approve the plan, then watch 5 calls run live.
3. Answer the "Needs you" question (tap, type or speak).
4. Book from the results, then check the privacy receipt.
5. Settings (gear icon): 11 languages, Simple mode for parents, privacy and recordings.

## Design themes covered
- **AI-native design language:** listening / thinking / acting states, confidence, handover, undo and override.
- **Text and voice:** read or listen, reply chips, voice replies, Telugu-English and Hinglish lines, 11 languages.
- **Privacy by pattern:** recording disclosure, shop consent, pause recording, OTP protection, step-by-step sharing, retention and delete controls.

## Notes
- Shops, prices, calls and voices are **simulated sample data**. No real calls are made.
- Real voice input works in Chrome when microphone access is allowed; otherwise a demo voice plays.
- Test results (decision time, variant, trust rating) are saved only on the device and can be copied as CSV.

Single-file web app: everything is in `index.html`.
