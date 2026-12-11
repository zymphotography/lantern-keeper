# 🏮 Lantern Keeper 守灯人

A lantern-lighting game that lives entirely on-chain, built for the
[Gnome Tavern Hackathon](https://dorahacks.io/hackathon/gnome-tavern/detail)
on the Gno.land Onyx testnet.

Every epoch (10,000 blocks, roughly 14 hours) a fresh 5×5 board of river
lanterns is derived from a public, deterministic seed. Every player faces
the same board but lights their own copy of it, choosing up to 8 lanterns.
Routing matters: scoring lanterns lit next to your previous pick multiply
your combo, while a dark lantern scores nothing and breaks the chain.
Playing consecutive epochs builds a streak that pays a bonus. Scores,
streaks and the leaderboard all live in the realm — there is no server,
no database and no admin key.

## Live deployment

- **Network:** Onyx testnet (`onyx-1`), RPC `https://rpc.onyx.testnets.gno.land:443`
- **Realm path:** `gno.land/r/g14s2rsexg3420fzdmvglq98cfge9z7r2n76tndl/lanternkeeper`
- **Web view:** https://onyx.testnets.gno.land/r/g14s2rsexg3420fzdmvglq98cfge9z7r2n76tndl/lanternkeeper
- **Deployment tx:** `kn802SKg4UkB2yr4eB0AfYSIr/WIDOC6NRq+NJniam8=` (height 1788385)

## How to play

Cells are numbered 0–24, left to right, top to bottom:

```
 0  1  2  3  4
 5  6  7  8  9
10 11 12 13 14
15 16 17 18 19
20 21 22 23 24
```

Each cell hides one lantern kind, fixed for the whole epoch:

| Lantern | Points | Share of board |
|---------|--------|----------------|
| 🌟 golden | 10 | ~8% |
| 🏮 red | 3 | ~30% |
| 🕯️ plain | 1 | ~47% |
| 🌑 dark | 0, breaks combo | ~15% |

- Call `Light(cell)` to light a lantern. You get **8 moves per epoch**.
- A scoring lantern **adjacent** to your previous pick raises your combo
  multiplier (×2, ×3, …); a non-adjacent pick resets it to ×1, and a dark
  lantern resets it to ×0.
- **Streaks:** playing consecutive epochs pays a bonus of `streak − 1`
  points (capped at 10) on the first move of each epoch.
- **Anti-spam:** one board per address per epoch, a hard move cap, and a
  minimum 2-block gap between moves, so scripts cannot brute-force the
  board inside a single block. Only user accounts can play — other realms
  cannot light lanterns on your behalf.

With `gnokey`:

```bash
gnokey maketx call \
  -pkgpath gno.land/r/g14s2rsexg3420fzdmvglq98cfge9z7r2n76tndl/lanternkeeper \
  -func Light -args 12 \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 \
  <your-key-name>
```

Or open the realm in gnoweb and use the built-in function form.

## Fairness: the board is fixed in advance

The board for an epoch is derived purely from the epoch number:

```
kind(epoch, cell) = bucket( sha256("lanternkeeper:<epoch>:<cell>")[0] % 100 )
```

`BoardSeed(epoch)` publishes the seed hash on the home page, and
`cellKind` is a pure function — anyone can recompute the whole board and
verify it was never changed mid-epoch. There is no randomness oracle to
trust and no operator who can reroll a bad board.

## Architecture

One realm, zero external dependencies (standard library only), so it
deploys anywhere Gno runs:

```
lanternkeeper/
  lanternkeeper.gno       game logic, state, Render pages, events
  lanternkeeper_test.gno  unit tests (12 tests)
  gnomod.toml             module definition
```

- **State:** a `map[address]*Player` plus an insertion-ordered index for
  deterministic leaderboard scans. Each player record packs the epoch
  board into a 25-bit mask, so per-player storage stays tiny.
- **Entry point:** `Light(cur realm, cell int) int` — a crossing function
  that authorizes on `cur.Previous()` (user accounts only) and delegates
  to a pure internal `light(caller, height, cell)`, which is what the
  unit tests exercise.
- **Views:** `PlayerInfo(addr)`, `Stats()`, `CurrentEpoch()`,
  `BlocksLeftInEpoch()`, `BoardSeed(epoch)`.
- **Render:** `Render("")` draws the epoch board, rules and leaderboard
  as Markdown with emoji lanterns; `Render("player/<address>")` draws one
  keeper's board and record.
- **Events:** every move emits `LanternLit` (player, epoch, cell, kind,
  points, combo) for indexers and live feeds.

## Run it locally

Requires the Gno toolchain (`gno`, `gnokey`, `gnodev`) v1.8.1:

```bash
export GNOROOT=/path/to/gno-1.8.1   # source tree matching the binaries

cd lanternkeeper
gno fmt -w .
gno lint .
gno test -v .        # 12 tests: scoring, combos, streaks, caps, Render

# Local node with the realm preloaded:
gnodev local ./lanternkeeper
# then query the page:
gnokey query -remote 127.0.0.1:26657 vm/qrender \
  -data "gno.land/r/g14s2rsexg3420fzdmvglq98cfge9z7r2n76tndl/lanternkeeper:"
```

## Roadmap

- Seasonal boards (festival lantern sets with special kinds)
- Keeper profiles with display names via `r/sys/users`
- Team / guild streaks and a weekly tournament board
- A gnoweb front-end skin with clickable cells

## License

MIT
