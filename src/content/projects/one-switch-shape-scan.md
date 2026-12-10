---
title: One-Switch Shape Scan
makers:
  - name: PlayDrop Team
url: https://www.playdrop.ai/create/learn/make-a-game-with-one-switch#playtest
builtWith:
  - JavaScript
  - HTML Canvas
  - AI-assisted development
featured: false
summary: A playable JavaScript experiment in automatic scanning and one-button input, with a test builders can try on a keyboard or touchscreen.
date: 2026-12-07
---

One-Switch Shape Scan is an AI-assisted browser exercise by the PlayDrop Team. A highlight moves across three doors, each marked with a shape. Wait for the door that matches the target and press Space once or tap the large on-screen switch. The exercise uses 1.5- and 2.5-second scan intervals. A missed selection shows a cross and restarts the scan at the first door. A match shows a tick before the next round.

If you build a version with an AI coding agent, give it one shared selection handler for keyboard and touch. Have the handler ignore repeated keydown events and input while success or error feedback is showing. Keep the scan interval separate from the rule that checks the selected shape.

Try the demo using only Space through both rounds, then repeat using only the on-screen switch. Press deliberately on the wrong door once. On the retry, check that the highlight returns to the first door and advances at the same speed. Ask a playtester whether an error came from reading the shape or missing the highlight. That tells you whether to change the instructions or adjust the timing.
