# しょうぎ どうじょう (shogi-vs-cpu)

コンピュータと対戦する、本将棋のブラウザゲームです。8歳からを対象に、強さを選べます。

*Play shogi (Japanese chess) against the computer in your browser, with a choice of difficulty. → [English README](README.en.md)*

▶ [遊ぶ](https://ankardo.com/play/shogi-vs-cpu/)（スマホの縦向き・PC。無料で、広告も登録もありません）

<img src="https://ankardo.com/screenshots/shogi-vs-cpu/01.png" width="280" alt="対局中の画面">

## 遊び方

| 操作 | 起きること |
|---|---|
| 自分の駒か持ち駒を押す | 指せるマスに色が付く。そのマスを押すと指す |
| まった | 自分の番まで手を戻す |
| とうりょう | 負けを認めて終わる |
| さいしょから | 同じ強さで、初めからやり直す |

- 先手と後手、強さ（よわい・ふつう・つよい）を選んで始める
- 二歩などの反則になる手は、選べないようにしている
- 途中で閉じても、次に開いたときに続きから指せる

## 開発

TypeScript と Vite で書いています。Node.js 22 以上を使います。

```bash
npm ci
npm run dev     # 開発サーバ
npm test        # テスト
npm run build   # 型の検査とビルド
```

| 場所 | 中身 |
|---|---|
| `src/core/` | 将棋のルール。画面にも時間にも頼らない関数だけ |
| `src/ai/` | 局面の評価と CPU の読み |
| `src/ui/` | 盤・持ち駒・ボタンなどの画面 |
| `src/app/` | 対局の進行と、途中の保存 |

`develop` へのマージで確認用のプレビュー、`main` へのマージで本番に、GitHub Actions が公開します。

## 詳しい文書

- [設計書](docs/superpowers/specs/2026-08-17-shogi-vs-cpu-design.md)と[実装計画](docs/superpowers/plans/2026-08-17-shogi-vs-cpu.md)
- [開発の手引き](docs/development.md)：開発の手順と、構成の決まり
- [公開の設定の注意](docs/deploy.md)：公開の設定で注意すること
