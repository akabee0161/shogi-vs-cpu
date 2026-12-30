# 公開の設定で注意すること

紹介は [README](../README.md) にある。

## デプロイ

`main` への push で GitHub Actions がビルドし、Cloudflare Workers Static Assets へデプロイする。

ビルド設定で注意する点:

- `vite.config.ts` の `base` は `/play/shogi-vs-cpu/`
- `vite.config.ts` の `build.outDir` は `out/play/shogi-vs-cpu`（`out` 直下にすると、パス付きルートの Workers では deploy が失敗する）
- `wrangler` は `^4` 系に固定し、CI の Node.js は 22 以上にする
- Worker は `new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' })` の形で生成する（文字列パス指定は base path 配下で 404 になる）
