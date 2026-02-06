# Moltworker を最初からやり直す手順

このドキュメントに沿って、**1 から順に**進めてください。Worker 名は **moltworker-wad**、URL は **https://moltworker-wad.gaityu0325.workers.dev** です。

---

## ステップ 0: 前提

- **Cloudflare アカウント**（Workers Paid 月 $5 推奨）
- **Anthropic API キー** … [console.anthropic.com](https://console.anthropic.com/) で取得
- ターミナルは **PowerShell**、作業フォルダは `c:\Users\wad04\Documents\Moltworker`

---

## ステップ 1: Cloudflare にログイン

```powershell
cd c:\Users\wad04\Documents\Moltworker
npx wrangler login
```

ブラウザが開いたら Cloudflare でログインし、「許可」を押す。

---

## ステップ 2: Worker 用シークレット（必須 2 つ）

### 2.1 ゲートウェイトークン（控える）

```powershell
$bytes = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$token = [BitConverter]::ToString($bytes).Replace("-","").ToLower()
Write-Host "ゲートウェイトークン（必ず控える）: $token"
$token | npx wrangler secret put MOLTBOT_GATEWAY_TOKEN
```

**表示された 64 文字のトークンをメモ**。あとで Control UI の URL に使う。

### 2.2 Anthropic API キー

```powershell
npx wrangler secret put ANTHROPIC_API_KEY
```

プロンプトが出たら、[Anthropic Console](https://console.anthropic.com/) で取得した API キーを貼り付けて Enter。

---

## ステップ 3: Cloudflare API トークン（GitHub Actions 用）

GitHub からデプロイするために、Cloudflare で **API トークン** を 1 つ作る。

1. [API トークン作成](https://dash.cloudflare.com/profile/api-tokens) を開く。
2. **Create Token** → **Create Custom Token**。
3. **Permissions** で以下を追加：
   - **Account**: Workers Scripts → **Edit**
   - **Account**: Workers R2 Storage → Edit
   - **Account**: Workers KV Storage → Edit
   - **Account**: Account Settings → Read
   - **User**: User Details → Read
   - **User**: User Memberships → Read
4. **Account resources** で「Include」→ 自分のアカウントを選択。
5. **Create Token** → 表示されたトークンを **1 回だけ** コピー（あとで GitHub に登録する）。

---

## ステップ 4: GitHub に API トークンを登録

1. **https://github.com/mkmk0909/moltworker-wad** を開く。
2. **Settings** → **Secrets and variables** → **Actions**。
3. **New repository secret**。
4. Name: `CLOUDFLARE_API_TOKEN`、Secret: ステップ 3 でコピーしたトークン → **Add secret**。

---

## ステップ 5: デプロイを実行

次のどちらかでよい。

**A. 手動で 1 回だけ**
- **Actions** タブ → **Deploy to Cloudflare** → **Run workflow** → **Run workflow**。

**B. main に push する**
```powershell
cd c:\Users\wad04\Documents\Moltworker
git add -A
git status
git commit -m "Deploy" --allow-empty
git push github main
```

**Actions** で実行が緑の ✓ になるまで待つ（1〜2 分程度）。

---

## ステップ 6: Admin UI に入る（ペアリング）

デプロイが成功したら、**Admin UI** でデバイスをペアリングする。

### 方法 A: Cloudflare Access を使う（メール PIN）

1. [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages) → 左で **Workers** → **moltworker-wad** を開く。
2. **Settings** → **Domains and Routes** → `workers.dev` の行の **…** → **Enable Cloudflare Access**。
3. [Zero Trust](https://one.dash.cloudflare.com/) → **Access** → **Applications** で、該当アプリの **Policy** を追加：**Emails** → 自分のメール（例: `gaityu0325@gmail.com`）→ **Allow**。
4. ブラウザで **https://moltworker-wad.gaityu0325.workers.dev/_admin/** を開く → メールで PIN が届く → 入力してログイン。

### 方法 B: いったん DEV_MODE で入る（Access がうまくいかないとき）

メールが届かないなどで Access で入れない場合：

```powershell
cd c:\Users\wad04\Documents\Moltworker
"true" | npx wrangler secret put DEV_MODE
```

**Workers & Pages** で **moltworker-wad** → **Settings** → **Domains and Routes** → `workers.dev` の **…** から **Cloudflare Access を無効化**。

その後、**https://moltworker-wad.gaityu0325.workers.dev/_admin/** を開く（ログインなしで入れる）。ペアリングが終わったら：

```powershell
npx wrangler secret delete DEV_MODE
```

再度 **Domains and Routes** で **Cloudflare Access を有効化** する。

---

## ステップ 7: Control UI（チャット）を使う

1. Admin UI で **デバイスをペアリング** しておく。
2. ブラウザで次の URL を開く（`あなたのゲートウェイトークン` はステップ 2.1 で控えた 64 文字）：

   **https://moltworker-wad.gaityu0325.workers.dev/?token=あなたのゲートウェイトークン**

---

## よく使う URL 一覧

| 用途           | URL |
|----------------|-----|
| Admin UI       | https://moltworker-wad.gaityu0325.workers.dev/_admin/ |
| Control UI     | https://moltworker-wad.gaityu0325.workers.dev/?token=**（控えたトークン）** |

---

## 注意

- ダッシュボードに **moltworker-wad** が Git 連携プロジェクトと Worker の両方ある場合、**Workers** 一覧の **moltworker-wad**（wrangler でデプロイした方）を操作する。
- ゲートウェイトークンは他人に教えず、`.env` やリポジトリに書かない。

詳細やオプション（R2、Access の AUD など）は **SETUP-SECRETS.md** を参照。
