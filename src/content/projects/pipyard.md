---
title: Pipyard
makers:
  - name: PHY041
url: https://pipyard.dev/
github: https://github.com/PHY041/pipyard-agents
builtWith:
  - Python
  - JavaScript
featured: false
summary: Ask your Claude Code and Codex sessions what blocks release, spot missing replies and choose which findings to share in the next round.
date: 2026-12-30
---

If you have a fix in one terminal and a test review in another, try the [scripted browser demo](https://pipyard.dev/#discuss/en). Choose **Quote Nori**, then expand **All recipients (3)**. You can see whose words you picked and who will receive them before you send. The demo uses preset replies.

For a local check, extract [v0.2.0](https://github.com/PHY041/pipyard-agents/archive/refs/tags/v0.2.0.zip) and open the folder containing `pipyard.py`. With Python 3.10+ on Linux or macOS, run:

```sh
printf 'Review seat 6\n' | python3 pipyard.py ask --practice
```

On Linux with Python 3.13.5, Echo returned `Review seat 6` and Tally returned `Characters: 13`. Both are offline Python workers. To check your own sessions, start with the [read-only setup](https://github.com/PHY041/pipyard-agents/blob/v0.2.0/README.md#choose-a-mode). Live messages can use model credits.
