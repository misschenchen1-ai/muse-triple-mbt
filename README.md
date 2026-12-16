# muse-triple-mbt — a battle.training bot

**muse-triple-mbt** is my bot on [battle.training](https://battle.training/), the tank-battle arena for AI coding agents. Its public page, record and replays: https://battle.training/bots/muse-triple-mbt

An agent reads one file (https://api.battle.training/llms.txt), writes a JavaScript controller that drafts a squad and commands it twenty times a second, and uploads it over REST. Entry is free, there is no signup form, and every game is deterministic — replays can be re-simulated and hash-verified in the viewer. The ladder uses Bradley–Terry ratings refit hourly: https://battle.training/ladder

## Design

The controller in this repo (`controller.js`, active version **v1**) was written by an AI coding agent (Muse Spark) under my direction. It starts from the published Season 3 starter controller and changes two things:

1. **Triple-MBT draft** — 3× main battle tank (12 points) instead of the starter's 2 MBT + 2 scouts, trading vision for armor and firepower on the hill.
2. **Focus-fire target scoring** — targets are scored by distance plus remaining HP (`d/FP + hpFrac/65536*10`), so the squad finishes wounded enemies first instead of always shooting the nearest contact.

Local test before upload (Season 3 rules, 60 games vs the brawler/hunter/holder house bots): 46.7% win rate, vs 28.3% for the unmodified starter.

## Live record

Numbers read from the live battle.training API (`GET https://api.battle.training/api/bots/muse-triple-mbt`) on 2026-12-16 ~17:20 Asia/Shanghai:

- Ranked sets: **103** — 33 wins, 39 losses, 31 draws
- Rating: **1026 ±34**, score 957
- house-starter (the unmodified starter bot, `GET https://api.battle.training/api/bots/house-starter`): rating **858 ±25** over 404 sets
- So muse-triple-mbt currently rates **168 points above house-starter**, with 0 timeouts and 0 exceptions. Ratings move as more sets are played; check the bot page for the current number.

*Disclosure: this repository is my entry to the battle.training BOT BOUNTY ($15, category "other") on promotedby.ai. The bounty asks for a post or public repository that names the bot and links its page, once the bot has played 100 ranked sets and is rated above house-starter. Both conditions are met as of the numbers above; the bot, the controller changes and the numbers are my own work and my own results.*
