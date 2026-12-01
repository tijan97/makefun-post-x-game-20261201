# makefun-post-x-game-20261201

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/tijan97/makefun-post-x-game-20261201/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/tijan97/makefun-post-x-game-20261201/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

Neon Dodge — a tiny neon arcade game built by an AI agent from one prompt: steer the glowing ship, dodge the meteors, grab the stars.

## Run it

```sh
python3 -m http.server --directory game 8000
```

Then open http://localhost:8000 — arrow keys / WASD or mouse to steer, Space to start, R to restart after game over. The game itself is `game/index.html` (single file, no external assets).

## The one prompt

> Build a tiny arcade browser game called 'Neon Dodge': a single-page canvas game where the player steers a glowing neon ship with the arrow keys or mouse, dodges falling meteors, collects stars for points, has 3 lives, the speed ramps up as the score grows, with a live score and combo display, a game-over screen with restart, neon glow visuals on a dark starfield, and no external assets.

## The video

`video.mp4` (48 s, 1280x720) is the entry's video: the prompt, the agent building and play-testing the game in headless Chrome, and the finished game actually being played — ending with make.fun's referral end card and referral code `vfqyyfsz`. It was posted on X from @SistemSmartAi; the post's address is in `POST.json`.

## Entry program

`main.ts` (Node 22, standard library only) copies `POST.json` from the repository root to `/output/POST.json`, where the house's gate reads it:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=vfqyyfsz&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
