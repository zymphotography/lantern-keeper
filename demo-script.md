# Lantern Keeper 守灯人 — Demo Narration Script

Target runtime: ~95 seconds (under 2 minutes). Narration: 258 words.
Subtitles in `demo.mp4` match this script sentence by sentence.

## Script (with shot list)

**[0:00 — Title card]**
This is Lantern Keeper, an on-chain lantern-lighting game. A fresh board every epoch, about fourteen hours.

**[0:09 — gnoweb home page, epoch board]**
Every epoch, a fresh five-by-five board of river lanterns appears. Golden
lanterns score ten, red three, plain one — and dark lanterns score zero and
break your combo.

**[0:21 — Board diagram with combo path]**
You get eight moves per epoch. Light a lantern next to your previous pick
and your combo multiplies: times two, times three, all the way up. Routing
is everything.

**[0:33 — Player page, mid-run]**
Here is a real run on a local Gno node. Four adjacent lanterns in, the combo
is already paying four times — twenty-six points, and the golden lantern is
still ahead.

**[0:45 — Player page, final board]**
Eight moves later: one hundred forty-eight points. The last pick, a golden
lantern at combo times eight, alone paid eighty. One step into the dark, and
the chain would have died.

**[0:57 — Fairness / seed slide]**
The board is fair by construction. Each cell is derived from a public,
deterministic seed — a hash of the epoch and the cell number. Anyone can
recompute the whole board and verify it was never changed mid-epoch. No
oracle, no operator, no rerolls.

**[1:12 — Leaderboard on gnoweb home]**
Come back epoch after epoch and your streak pays a bonus. Scores, streaks
and the leaderboard all live in the realm itself — no server, no database,
no admin key.

**[1:24 — Closing card]**
Under the hood it is a single Gno realm with zero external dependencies: a
crossing function for moves, events for indexers, and Render pages for the
board and every keeper. Light your lanterns, keep the streak, and climb the
board. See you at the tavern.

## Production notes

- Screenshots in `shots/` were captured from a local `gnodev` node
  (1920×1080) after playing real `Light(cell)` transactions with `gnokey`:
  keeper 1 lit cells 15→10→11→12→7→8→9→14 for 148 points; keeper 2 lit
  0→1 (dark, combo broken)→2→7 for 10 points.
- Voiceover: Cloudflare Workers AI Aura TTS (`@cf/deepgram/aura-2-en`; MeloTTS was deprecated 2026-11-20),
  generated per segment; burned-in English subtitles match the script.
