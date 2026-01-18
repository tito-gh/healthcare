# サーバーデプロイガイド - 同僚と共有する方法

## 概要

ローカルで動作しているDify（http://localhost）を外部公開し、同僚がブラウザからアクセスできるようにする方法を説明します。

---

## 方法比較

| 方法 | コスト | セットアップ | セキュリティ | 推奨用途 |
|------|--------|-------------|-------------|---------|
| **ngrok** | 無料〜 | 5分 | △ | 一時的な共有・デモ |
| **Cloudflare Tunnel** | 無料 | 15分 | ○ | 継続的な共有 |
| **Tailscale** | 無料 | 10分 | ◎ | チーム内限定共有 |
| **VPS移行** | $10〜/月 | 1時間 | ○ | 本番運用 |

---

## 方法1: ngrok（最速・お試し向け）

### 1.1 インストール

```bash
# Ubuntuの場合
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update && sudo apt install ngrok

# または直接ダウンロード
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz
tar -xvf ngrok-v3-stable-linux-amd64.tgz
sudo mv ngrok /usr/local/bin/
```

### 1.2 アカウント設定

1. https://ngrok.com で無料アカウント作成
2. ダッシュボードからAuthTokenを取得
3. 認証:
   ```bash
   ngrok config add-authtoken YOUR_AUTH_TOKEN
   ```

### 1.3 トンネル起動

```bash
# Dify（ポート80）を公開
ngrok http 80
```

### 1.4 共有

出力されるURLを同僚に共有:
```
Forwarding  https://xxxx-xxxx-xxxx.ngrok-free.app -> http://localhost:80
```

### 注意点
- 無料プランはURLが毎回変わる
- 接続数制限あり（40接続/分）
- 8時間でセッション切れ

---

## 方法2: Cloudflare Tunnel（推奨・継続利用向け）

### 前提条件
- Cloudflareアカウント（無料）
- 独自ドメイン（Cloudflareで管理）

### 2.1 cloudflaredインストール

```bash
# Debian/Ubuntu
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared.deb
```

### 2.2 認証

```bash
cloudflared tunnel login
# ブラウザが開くのでCloudflareにログイン
```

### 2.3 トンネル作成

```bash
# トンネル作成
cloudflared tunnel create dify-rwd

# 作成されたトンネルIDを確認
cloudflared tunnel list
```

### 2.4 設定ファイル作成

```bash
mkdir -p ~/.cloudflared

cat > ~/.cloudflared/config.yml << 'EOF'
tunnel: dify-rwd
credentials-file: /home/tito0617/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: rwd.your-domain.com
    service: http://localhost:80
  - service: http_status:404
EOF
```

### 2.5 DNS設定

```bash
cloudflared tunnel route dns dify-rwd rwd.your-domain.com
```

### 2.6 Dify環境変数更新

```bash
# /home/tito0617/work/dify/.env を編集
CONSOLE_WEB_URL=https://rwd.your-domain.com
SERVICE_API_URL=https://rwd.your-domain.com
APP_WEB_URL=https://rwd.your-domain.com
TRIGGER_URL=https://rwd.your-domain.com
```

### 2.7 サービス起動

```bash
# Dify再起動
cd /home/tito0617/work/dify
docker compose down && docker compose up -d

# トンネル起動（フォアグラウンド）
cloudflared tunnel run dify-rwd

# または、サービスとして登録
sudo cloudflared service install
sudo systemctl start cloudflared
sudo systemctl enable cloudflared
```

### 2.8 共有

同僚に `https://rwd.your-domain.com` を共有

---

## 方法3: Tailscale（チーム内限定・最もセキュア）

社内チームだけでアクセスする場合に最適。

### 3.1 インストール

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

### 3.2 認証

```bash
sudo tailscale up
# ブラウザでログイン
```

### 3.3 共有設定

1. https://login.tailscale.com/admin/machines でマシン確認
2. 同僚もTailscaleをインストール・同じネットワークに参加
3. マシンのTailscale IP（100.x.x.x）でアクセス

```
http://100.x.x.x:80  # Tailscale IP
```

### 利点
- VPN不要で安全なP2P接続
- ファイアウォール設定不要
- 社内ネットワーク感覚で使える

---

## 方法4: VPSへの移行（本番運用向け）

### 推奨VPS

| サービス | 最小構成 | 月額 | 特徴 |
|---------|---------|------|------|
| さくらVPS | 2GB RAM | ¥1,738 | 国内、安定 |
| ConoHa VPS | 2GB RAM | ¥1,848 | 国内、高速 |
| Vultr | 2GB RAM | $12 | グローバル |
| Hetzner | 4GB RAM | €4.5 | コスパ最強 |

### セットアップ手順（概要）

```bash
# 1. VPSにSSH接続
ssh root@your-vps-ip

# 2. Docker & Docker Compose インストール
curl -fsSL https://get.docker.com | sh
apt install docker-compose-plugin

# 3. Difyクローン
git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env

# 4. 環境変数編集
vi .env
# CONSOLE_WEB_URL, SERVICE_API_URL などを設定

# 5. 起動
docker compose up -d

# 6. Nginx リバースプロキシ設定（HTTPS用）
apt install nginx certbot python3-certbot-nginx
# nginx設定とSSL証明書取得
```

---

## セキュリティ考慮事項

### 認証の追加

Difyにはビルトインの認証がありますが、追加で:

```bash
# Basic認証をnginxで追加
sudo htpasswd -c /etc/nginx/.htpasswd username

# nginx設定に追加
location / {
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://localhost:80;
}
```

### IP制限

```bash
# nginx設定でIP制限
allow 203.0.113.0/24;  # 会社のIP
deny all;
```

---

## 推奨フロー

### 開発・テスト段階
1. **ngrok** で即座に共有
2. 同僚からフィードバック取得
3. ワークフロー改善

### 継続運用段階
1. **Cloudflare Tunnel** または **Tailscale** に移行
2. 固定URLで安定アクセス

### 本番運用
1. **VPS** に移行
2. 適切なセキュリティ設定
3. バックアップ設定

---

## クイックスタート（ngrok）

今すぐ同僚と共有したい場合:

```bash
# 1. ngrokインストール（初回のみ）
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz
tar -xvf ngrok-v3-stable-linux-amd64.tgz
sudo mv ngrok /usr/local/bin/

# 2. 認証（初回のみ）
# https://ngrok.com でアカウント作成後
ngrok config add-authtoken YOUR_TOKEN

# 3. 起動
ngrok http 80

# 4. 表示されたURLを同僚にSlack等で共有
```

これで数分で共有可能です。
