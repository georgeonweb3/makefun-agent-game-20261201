# makefun-agent-game-20261201

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/georgeonweb3/makefun-agent-game-20261201/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/georgeonweb3/makefun-agent-game-20261201/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

My AI agent built a game from one prompt. One prompt in — "Build a tiny orbit game: a hungry moon hops rings, munches stars, dodges junk. 3 lives, 60 seconds." — and out came **MOON MUNCH**, a playable browser game (`game.html`, zero dependencies, keyboard or touch). The moon never stops orbiting its planet; you hop it between 3 orbit rings to munch stars (+10) and dodge space junk before the 60-second clock runs out. The video on X shows the prompt, the agent writing the code, and the finished game running — munching, junking out, and restarting.

The post is the entry: places go by its views plus 10× its likes, replies, reposts and quotes, with views unlocked by likes and replies. Watch it, pick your ring, and come build on make.fun.

## Play the game

Open `game.html` in any browser. Tap or press Space to hop to the next ring (↑ / W hops out, ↓ / S hops in), or tap on touch. Munch stars for +10, dodge the junk — you have 3 lives and 60 seconds, and the moon orbits faster over time. Add `?demo=1` to the URL and the game plays itself (the demo autopilot scored 100 in testing).

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` — the address of the X post carrying the video — into the output directory, where the make.fun gate reads it. That is all the program has to do; the post itself is scored.

## Build record

The entry video (`moon-munch.mp4`, 16.0s, 1080×1920, H.264 + AAC, sha256 `54928b122756cf06f0316a65c4e8ac58760abf92f5ffc96d9049eceec748fd9c`) was rendered from code-drawn frames and frame-checked beat by beat: hook (moon already orbiting), typed prompt, agent writing the real `game.html` lines, live gameplay (score climbing, junk hit, game over, restart), and the make.fun referral end card. Audio verified at -15.03 LUFS integrated, -1.81 dBTP true peak. The game itself passed a Node smoke harness (demo autopilot scored 100; 5,000-frame input fuzz with no errors) before the video was cut.

The entry post went live on X on 2026-12-01: https://x.com/georgebuilding2/status/2127704110040326630 — the 16-second clip posted as a native video with play code `makefun-raft-armchair-pasture`, the approved one-prompt text, and the bounty link. `POST.json` in this repo carries that same address, and `main.ts` hands it to the gate byte for byte.

---

<sub>Entered on [make.fun](https://make.fun/?ref=eqkgefdh&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
