# Callwise: one ask, many calls

A concept exploration of a voice AI that **calls several shops at once** for you
(AC repair, plumber, movers), compares what they said, and comes back with prices,
time slots and proof clips. You approve the plan, step in only when the AI needs you,
and your address is shared only with the shop you book.

**Live demo (v2, after user testing):** https://vinaygopi77.github.io/callwise/

**Case study:** https://vinaygopi77.github.io/callwise/case-study/

**Version 1 (before testing):** https://vinaygopi77.github.io/callwise/v1/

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

## What changed in v2 (after testing with 4 people)
1. **Know who is coming:** results and booking show the technician, ID verification and jobs done; unverified shops are marked. From P3: “who are these people? We often don’t know who’s coming.”
2. **Job progress after booking:** assigned → on the way → repair done → pay and rate, with a door code and a late-arrival follow-up. From P2: “you should be able to see the progress and the next steps.”
3. **Clearer input and editable plan:** the task box says “Type or speak a task…”, the mic turns into a send arrow while typing and listens inside the box; on the plan, problem, area, time and budget are all editable (saved places, quick times or an exact time), and “Start” sits next to a mic button.
4. **Polish from a design review:** clearer OTP buttons, neutral call cards (green only for status), “See quotes” replaces Stop/Ask when calls finish, technician profile with sample photo, one main action on results, collapsible privacy receipt, and an Active job card on home that reopens the tracker.
