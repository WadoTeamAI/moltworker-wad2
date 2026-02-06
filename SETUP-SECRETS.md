# Moltworker シークレット設定手順（本番デプロイ用）

記事「真のセキュア個人 AI エージェント」に沿った、本番デプロイのためのシークレット設定チェックリストです。

## 前提

- **Cloudflare Workers Paid**（月 $5）が有効
- **Anthropic API キー**（または AI Gateway）を用意済み
- ターミナルはプロジェクトルート `c:\Users\wad04\Documents\Moltworker` で実行

---

## 0. 事前準備：Cloudflare にログイン（必須）

シークレットを設定する前に、Wrangler で Cloudflare に認証する必要があります。

```powershell
npx wrangler login
```

ブラウザが開くので、Cloudflare アカウントでログインし、許可してください。  
ログイン後は「1. 必須シークレット」から進めてください。

> **補足:** 非インタラクティブ環境（CI など）では、[API トークン](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) を作成し、`CLOUDFLARE_API_TOKEN` 環境変数に設定します。

---

## 1. 必須シークレット

### 1.1 Anthropic API キー（直接利用の場合）

```powershell
npx wrangler secret put ANTHROPIC_API_KEY
```

プロンプトが表示されたら [Anthropic Console](https://console.anthropic.com/) で取得した API キーを貼り付けて Enter。

### 1.2 ゲートウェイトークン（UI アクセス用・最重要）

**Windows（PowerShell）でトークン生成：**

```powershell
# 64文字のランダムトークン（hex）を生成
$bytes = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$token = [BitConverter]::ToString($bytes).Replace("-","").ToLower()
Write-Host "ゲートウェイトークン（控えておくこと）: $token"
$token | npx wrangler secret put MOLTBOT_GATEWAY_TOKEN
```

- 表示されたトークンは **必ず安全な場所に保存** する
- `.env` やリポジトリには絶対に書かない
- アクセス URL: `https://<your-worker>.workers.dev/?token=ここにトークン`

**Git Bash / WSL がある場合（openssl 使用）：**

```bash
MOLTBOT_GATEWAY_TOKEN=$(openssl rand -hex 32)
echo "Your gateway token: $MOLTBOT_GATEWAY_TOKEN"
echo "$MOLTBOT_GATEWAY_TOKEN" | npx wrangler secret put MOLTBOT_GATEWAY_TOKEN
```

---

## 2. Cloudflare Access（Admin UI 保護・強く推奨）

Admin UI（`/_admin/`）を Zero Trust で保護するために必要です。

### 2.1 Workers で Access を有効化

1. [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages) → 対象 Worker（例: `moltbot-sandbox`）を選択
2. **Settings** → **Domains & Routes** → `workers.dev` の行の `...` → **Enable Cloudflare Access**
3. **Manage Cloudflare Access** で許可するメールや IdP を設定
4. Access アプリの **Application Audience (AUD)** をコピー → 次の `CF_ACCESS_AUD` で使う

### 2.2 シークレットを設定

```powershell
# チームドメイン（例: myteam.cloudflareaccess.com）
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN

# 上でコピーした AUD
npx wrangler secret put CF_ACCESS_AUD
```

チームドメインは [Zero Trust Dashboard](https://one.dash.cloudflare.com/) → **Settings** → **Custom Pages** で確認できます。

---

## 3. R2 永続ストレージ（推奨）

コンテナ再起動後もペアリング・会話履歴を残す場合に必要です。

### 3.1 R2 API トークン作成

1. [Cloudflare Dashboard](https://dash.cloudflare.com/) → **R2** → **Overview**
2. **Manage R2 API Tokens** → 新規トークン作成
3. **Object Read & Write** を付与し、バケット `moltbot-data`（初回デプロイで自動作成）を指定
4. **Access Key ID** と **Secret Access Key** をコピー

### 3.2 シークレットを設定

```powershell
npx wrangler secret put R2_ACCESS_KEY_ID
npx wrangler secret put R2_SECRET_ACCESS_KEY
npx wrangler secret put CF_ACCOUNT_ID
```

**CF_ACCOUNT_ID**: ダッシュボードでアカウント名横の `...` → **Copy Account ID** で取得。

---

## 4. デプロイ

```powershell
npm run deploy
```

初回は 1〜2 分かかることがあります。

---

## 5. アクセス確認

| 用途 | URL |
|------|-----|
| Control UI（チャット） | `https://<your-worker>.workers.dev/?token=あなたのゲートウェイトークン` |
| Admin UI（ペアリング・R2・再起動） | `https://<your-worker>.workers.dev/_admin/`（Access 認証あり） |

**重要**: Control UI を使う前に、Admin UI で **デバイスペアリング** を完了してください（新規デバイスは承認が必要）。

---

## 5.5 Docker を入れずにデプロイする（GitHub Actions）

**Docker は「ビルド時」にだけ使われます。** Moltworker の**実行はすべて Cloudflare 上**なので、セキュリティ上ローカル PC に Docker を入れても実行環境はローカルに来ません。  
それでも「ローカルに Docker を入れたくない」場合は、**GitHub Actions でビルド＆デプロイ**すると、あなたの PC には Docker 不要です。

### 手順

1. このリポジトリを **GitHub にプッシュ**（フォークでも自分のリポジトリでも可）。
2. GitHub の **Settings → Secrets and variables → Actions** で次を追加：
   - `CLOUDFLARE_API_TOKEN`: [Cloudflare で API トークンを作成](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)し、**Edit Cloudflare Workers** 権限を付与したトークンを登録。
3. ワークフロー `.github/workflows/deploy.yml` を追加済みなら、**main ブランチへ push** するか、Actions タブから **Run workflow** でデプロイが走ります。

Worker 用のシークレット（`ANTHROPIC_API_KEY` など）は、これまでどおり **手元で `npx wrangler secret put`** で設定してください。CI は「イメージのビルドとデプロイ」だけ行い、シークレットは既に Cloudflare 側に入っている前提です。

---

## 6. セキュリティ運用のポイント（記事より）

- **SANDBOX_SLEEP_AFTER**: 未設定なら `never`（常時稼働）。コールドスタートを避けたいならこのまま推奨。
- **AI Gateway**: Anthropic を AI Gateway 経由にするとレート制限・ログ監視が可能。README の「Optional: Cloudflare AI Gateway」を参照。
- ゲートウェイトークンは **共有しない・.env に書かない**。
- 定期的に `npx wrangler secret list` で設定漏れ・不要シークレットを確認。

---

## 7. オプション（必要に応じて）

| シークレット | 用途 |
|-------------|------|
| `AI_GATEWAY_API_KEY` / `AI_GATEWAY_BASE_URL` | Anthropic を AI Gateway 経由にする |
| `TELEGRAM_BOT_TOKEN` | Telegram 連携 |
| `DISCORD_BOT_TOKEN` | Discord 連携（セキュリティリスクに注意） |
| `CDP_SECRET` / `WORKER_URL` | ブラウザ自動化（CDP） |
| `SANDBOX_SLEEP_AFTER` | 例: `10m` で 10 分後にスリープ（コスト削減） |

---

## トラブルシューティング

- **Admin にアクセスできない**: `CF_ACCESS_TEAM_DOMAIN` と `CF_ACCESS_AUD` が正しく設定されているか、Access アプリの対象パスに `/_admin/*` が含まれているか確認。
- **ゲートウェイが起動しない**: `npx wrangler secret list` と `npx wrangler tail` でログ確認。
- **R2 がマウントされない**: 3 つとも設定されているか確認（`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `CF_ACCOUNT_ID`）。本番デプロイ時のみ有効で、`wrangler dev` では使えません。

詳細はプロジェクトの **README.md** を参照してください。
