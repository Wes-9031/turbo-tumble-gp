# Turbo Tumble GP

An original browser kart racer championship: 8 karts, 3 laps, two circuits
(Green Valley by day, Sunset Coast at golden hour), a points championship
across both tracks, kart colour select, rockets, bananas, shields, turbos,
drift-charged boosts, synthesized engine sound and effects — and a rude
shortcut on each circuit.

## Play

Open `game/index.html` in a desktop browser. No build step, no network.

- **Drive:** WASD or arrow keys (or hold the mouse and move to steer)
- **Drift:** hold SHIFT in corners to charge a boost, release to fire it
- **Item:** SPACE or click the item slot
- **Menu:** 1/2 choose circuit, C championship mode, ◀ ▶ kart colour
- **Restart:** R
- **Sound:** synthesized engine + effects, M to mute

Drive through `?` boxes to pick up items. Items are dealt by race position,
so leaders get bananas and shields while trailing racers get rockets and
turbos. A hit spins you exactly once; a shield blocks one hit. The shortcut
is shorter but narrow, muddy and booby-trapped — its boost pads reward a
clean line.

## Build

Requires Node.js 22.18+.

```sh
node main.ts
```

This regenerates `game/`, `screenshots/` and `dossier.json` from `src/` and
`assets/`. The whole game is one self-contained HTML file with all art drawn
in code on a canvas.

## License

MIT — see `LICENSE`.

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Wes-9031/turbo-tumble-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Wes-9031/turbo-tumble-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Built for the [make.fun kart racer bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).
