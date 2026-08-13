# IV Consulting コーポレートサイト

株式会社 IV Consulting の公式Webサイト。[Astro](https://astro.build) 製の完全静的サイト。GitHub Pages で公開。

サイトのデザイン・構成の詳細は [`website/README.md`](website/README.md) を参照。

## 開発

```bash
cd website
npm install
npm run dev      # http://localhost:4321
npm run build    # website/dist に静的出力
```

## デプロイ

`main` への push で `.github/workflows/deploy.yml` が `website/` をビルドし GitHub Pages へ公開する。
