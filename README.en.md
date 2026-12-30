# Shogi Dojo (しょうぎ どうじょう, shogi-vs-cpu)

Play shogi (Japanese chess) against the computer in your browser. It is made for ages 8 and up, with a choice of difficulty.

*[日本語の README](README.md)*

▶ [Play](https://ankardo.com/play/shogi-vs-cpu/) (phone in portrait or PC; free, with no ads or sign-up; in Japanese)

<img src="https://ankardo.com/screenshots/shogi-vs-cpu/01.png" width="280" alt="A game in progress">

## How to play

| Action | Result |
|---|---|
| Tap one of your pieces, on the board or in hand | The squares it can move to light up; tap one to move |
| まった (take back) | Goes back to your previous turn |
| とうりょう (resign) | Ends the game as a loss |
| さいしょから (restart) | Starts over at the same level |

- Choose who goes first and the level: よわい (easy), ふつう (normal), or つよい (hard)
- Illegal moves, such as placing two pawns in one column, cannot be selected
- If you close the page, you can continue the same game next time

## Development

Written in TypeScript with Vite. You need Node.js 22 or later.

```bash
npm ci
npm run dev     # development server
npm test        # tests
npm run build   # type check and build
```

| Path | Contents |
|---|---|
| `src/core/` | The rules of shogi: pure functions, independent of the screen and time |
| `src/ai/` | Position evaluation and the computer's search |
| `src/ui/` | The board, pieces in hand, and buttons |
| `src/app/` | Game flow and saving a game in progress |

GitHub Actions publishes a preview when changes are merged to `develop`, and the live version when they are merged to `main`.

## Documentation (in Japanese)

- [Design](docs/superpowers/specs/2026-08-17-shogi-vs-cpu-design.md) and [implementation plan](docs/superpowers/plans/2026-08-17-shogi-vs-cpu.md)
- [Development guide](docs/development.md): how to develop it, and how the code is divided
- [Publishing notes](docs/deploy.md): notes on the publishing setup
