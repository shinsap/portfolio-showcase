# Hokkaidoku

## Overview

Hokkaidoku is a Hokkaido-themed logic puzzle PWA where players help Ezo deer find their territories. Players place one deer in each colored region, row, and column, without letting any deer touch.

Public URL: https://hokkaidoku.nortelia.co.jp/

Status: Test version / public

The source repository is private.

## Key Features

- Daily puzzle and free play
- Generated boards from 6×6 to 12×12, each with one solution and no guessing required
- Collectible Hokkaido facts (50) and illustrated scenes (20); one scene unlocks every 5 total clears, and all 20 unlock at 100
- Hints that explain their reasoning
- Japanese and English support
- Works offline and requires no installation
- Local save data with a transfer code

## Scenery Collection Update (v1.13, December 2026)

The scenery collection grew from 10 to 20 scenes. The rule stays the same, one scene per 5 total clears, so a new player unlocks all 20 at 100 clears. For existing players, saved data is left as it is and the remaining scenes unlock one at a time at each later milestone, rather than all at once. A scene can be viewed offline after it has been displayed once online.

## Development Process

Product planning, game design, and acceptance decisions were led by Shinya. Claude Code handled implementation, and Codex handled code review.

## Stack

- TypeScript
- Vite
- Web Worker
- PWA
- Cloudflare Workers
- PostHog

---

[Portfolio](../README.md) · [日本語](../ja/projects/hokkaidoku.md)
