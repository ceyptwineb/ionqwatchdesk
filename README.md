# IONQ Watchdesk — Cloudflare版

Netlify版をCloudflare Workers + D1へ移植した個人用ニュース監視ダッシュボードです。

## 復活する機能

- 5分ごとの自動収集（Cron Triggers）
- Google News、Nasdaq、SEC、量子専門媒体の収集
- 日本語タイトル翻訳と翻訳キャッシュ
- 重複通知の抑制
- Discord / Pushover通知
- 投稿済み、読めない媒体の永続保存
- GPTs用コピーと元記事リンク

## 初回セットアップ

```bash
npm install
npx wrangler login
npx wrangler d1 create ionq-watchdesk
```

表示された `database_id` を `wrangler.toml` の `REPLACE_WITH_D1_DATABASE_ID` と置き換えます。

秘密情報を登録します。

```bash
npx wrangler secret put DISCORD_WEBHOOK_URL
npx wrangler secret put REFRESH_SECRET
```

SEC向け連絡先も設定する場合：

```bash
npx wrangler secret put SEC_USER_AGENT
```

デプロイ：

```bash
npm run deploy
```

デプロイ後、表示されたURLを `wrangler.toml` の `WATCHDESK_URL` に入れて、もう一度 `npm run deploy` を実行します。

## GitHubから自動デプロイ

`.github/workflows/deploy.yml` を同梱しています。GitHubリポジトリの
Settings → Secrets and variables → Actions に以下を登録します。

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

以後は `main` ブランチへpushすると自動デプロイされます。DiscordのWebhookは
GitHub Secretsではなく、`wrangler secret put DISCORD_WEBHOOK_URL` でWorkerへ直接登録します。

初回Cronは現在の記事を既知として登録し、過去記事を大量通知しません。2回目以降、新着だけDiscordへ通知します。
