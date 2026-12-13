# Tideledger Cove

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/c/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/laithzz21/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/c/best-fishing-game-20261213-1200/leaderboard)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/laithzz21/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/c/best-fishing-game-20261213-1200/leaderboard)

One dock, one day of light, every fish in the ledger. You are Maren of
Tideledger Cove, fishing from the old planks while the sun crosses the
water. Cast into the shallows for quick little fish or charge a long cast
into deep water where the bramble pike and the Old King Carp live. Feel
the nibbles, strike on the big dip, then work the line tension against a
surging fish — and before dusk, sell the basket at the dockside shop and
see what the day was worth.

## How to play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static
server). It plays fully offline: one self-contained file, no network, no
build step.

- **A / D or arrow keys** — walk the dock (and lean against a hooked fish's pull)
- **Mouse** — aim the cast; the dotted arc previews the flight
- **Hold Space / mouse, release** — charge power and cast (watch the cove wind)
- **Space / click** — strike the instant the bobber plunges; early strikes in
  the bite window set a deep hook
- **Hold Space / mouse while reeling** — gain line, but tension climbs;
  release to rest, especially when the fish surges
- **1–4** — choose bait: Crumb, Worm, Glow Grub, Royal Shrimp
- **L / Tab** — the tideledger & dockside shop (sell the basket, buy bait,
  upgrade the willow rod, braided line and dock lantern)
- **P / Esc** — pause · **M** — sound on/off · **Enter** — start / next day

Nine original species from the Pebble Minnow to the Old King Carp, each
with its own depth, weight range and price per kilo. Far casts reach deep
water and bigger fish; better bait tilts the odds; dusk brings Lantern
Eels and Moon Mackerel that a dock lantern makes more valuable. A hot
streak of catches fattens prices, a snapped line ends it. The day runs
06:00–19:00 in three minutes of light; whatever is still in the basket at
dusk is sold automatically, and coins, bait and gear carry to the next day.

Runs are seeded (`?seed=7`), and screenshots are staged deterministically
with `?shot=cover|cast|catch|log&seed=7` (see `shots.json`).

## Entry note

Built for the make.fun competition **best-fishing-game-20261213-1200**
("Make the best fishing game"). `main.ts` (Node 22, standard library only)
copies `game/` and `screenshots/` into the output directory and writes
`dossier.json` with `buildDossier` from the vendored
`vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Original idea, art, names and WebAudio bleeps; MIT licensed.
