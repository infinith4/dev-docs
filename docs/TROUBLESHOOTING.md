# トラブルシューティング

## devcontainer 起動時のエラー

### Error: read ECONNRESET

**症状**:
```
Error: read ECONNRESET
at TLSWrap.onStreamRead (node:internal/stream_base_commons:216:20)
```

devcontainer 起動時に GitHub Container Registry (ghcr.io) から features をダウンロード中にネットワーク接続が切断される。

**原因**:
1. ネットワーク接続が不安定
2. プロキシやファイアウォールの制限
3. Docker のネットワーク設定の問題
4. タイムアウト

**解決策**:

#### 解決策 1: 簡素化した設定を使用（最速）

devcontainer.json を簡素化して features の数を減らす：

```json
{
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "lts"
    },
    "ghcr.io/devcontainers/features/docker-in-docker:2": {}
  }
}
```

プロジェクトルートにバックアップを作成済み：
- `devcontainer.json.backup` - 元の設定
- `devcontainer.json` - 簡素化した設定

#### 解決策 2: Docker/Rancher Desktop の再起動

```bash
# PowerShell で実行
Stop-Process -Name "rancher-desktop" -Force
# Rancher Desktop を再起動
```

または、タスクマネージャーから Rancher Desktop を再起動。

#### 解決策 3: Docker のキャッシュクリア

```bash
# PowerShell で実行
docker system prune -a --volumes
```

**警告**: 全ての未使用の Docker イメージとボリュームが削除されます。

#### 解決策 4: features を使わない設定（推奨）

features の代わりに Dockerfile で直接ツールをインストールする設定を用意しました：

1. `.devcontainer/icp-storage/devcontainer-no-features.json` を使用
2. `docker-compose-no-features.yml` を使用
3. `Dockerfile.alternative` を使用

**使い方**:
```bash
# devcontainer.json を置き換え
cp .devcontainer/icp-storage/devcontainer-no-features.json .devcontainer/icp-storage/devcontainer.json
```

#### 解決策 5: ネットワーク確認

```bash
# PowerShell で実行
# GitHub への接続確認
ping github.com

# ghcr.io への接続確認
nslookup ghcr.io

# プロキシ設定確認
echo $env:HTTP_PROXY
echo $env:HTTPS_PROXY
```

### プロキシ環境での設定

プロキシ環境の場合、`.devcontainer/icp-storage/devcontainer.json` に以下を追加：

```json
{
  "containerEnv": {
    "HTTP_PROXY": "http://proxy.example.com:8080",
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "NO_PROXY": "localhost,127.0.0.1"
  }
}
```

---

## DFX が起動しない

**症状**:
```bash
dfx start
# エラーが発生
```

**解決策**:

```bash
# DFX を停止して再起動
dfx stop
dfx start --clean --background
```

**クリーンスタート**:
```bash
# すべてのステートをクリア
rm -rf .dfx
dfx start --clean --background
```

---

## Canister にアクセスできない

**症状**:
- Frontend からのアップロードが失敗
- `Failed to start upload session`

**原因**:
1. `.env.local` の Canister ID が間違っている
2. DFX が起動していない
3. グループと Storage Canister が登録されていない

**解決策**:

```bash
# 1. DFX の起動確認
dfx ping

# 2. Canister ID の確認
dfx canister id managed
dfx canister id storage
dfx canister id streaming

# 3. グループの確認
dfx canister call managed listGroups "()"

# 4. グループがない、または Storage Canister が登録されていない場合
dfx canister call managed createGroup "(\"Default Group\")"
dfx canister call managed registerStorageCanister "(0, principal \"$(dfx canister id storage)\")"

# 5. 環境変数の確認（Frontend）
cat icp-storage/frontend/.env.local
```

---

## Frontend が起動しない

**症状**:
```bash
npm run dev
# エラーが発生
```

**解決策**:

```bash
cd icp-storage/frontend

# 1. node_modules と .next をクリア
rm -rf node_modules .next

# 2. 依存関係を再インストール
npm install

# 3. 起動
npm run dev
```

---

## アップロードが失敗する

**症状**:
- ファイルアップロードが途中で失敗
- タイムアウトエラー

**原因**:
1. ファイルサイズが大きすぎる
2. Chunk サイズが適切でない
3. ネットワークの問題

**解決策**:

### 1. 動画を圧縮してアップロード

```bash
cd batch-upload
npm run dev -- upload -f /path/to/video.mp4 -g "Group" --compress
```

### 2. Chunk サイズを調整

`.env` ファイルを編集：
```
CHUNK_SIZE=4194304  # 4MB に増やす（デフォルト: 2MB）
```

### 3. Frontend でのエラー確認

ブラウザの開発者ツール（F12）を開いて、コンソールのエラーメッセージを確認。

---

## ストリーミング再生が動作しない

**症状**:
- 動画プレイヤーが動画を再生できない

**既知の問題**:
Streaming Canister の実装に制限があります。query 関数ではクロス Canister 呼び出しができないため、Storage Canister からチャンクを取得できません。

**今後の対応**:
1. update 関数に変更
2. Streaming Canister にチャンクをキャッシュ
3. HTTP Gateway 経由での実装

詳細は [docs/logs/2025-11-20.md](logs/2025-11-20.md) を参照。

---

## Docker のトラブルシューティング

### Docker が起動しない

**Rancher Desktop の場合**:
1. タスクマネージャーから Rancher Desktop を終了
2. Rancher Desktop を再起動
3. Settings → Kubernetes → Reset Kubernetes

### Docker のリソース不足

Docker Desktop/Rancher Desktop の設定で、以下を増やす：
- メモリ: 最低 4GB、推奨 8GB
- CPU: 最低 2コア、推奨 4コア
- ディスク: 最低 20GB

---

## WSL のトラブルシューティング

### WSL が起動しない

```bash
# PowerShell で実行（管理者権限）
# WSL を再起動
wsl --shutdown
wsl

# WSL のバージョン確認
wsl --list --verbose

# Ubuntu を既定に設定
wsl --set-default Ubuntu-24.04
```

### WSL のディスク容量不足

```bash
# WSL 内で実行
# ディスク使用量確認
df -h

# 不要なファイルを削除
docker system prune -a --volumes
sudo apt-get autoremove
sudo apt-get clean
```

---

## Node.js のトラブルシューティング

### npm install が失敗

```bash
# npm キャッシュをクリア
npm cache clean --force

# node_modules を削除して再インストール
rm -rf node_modules package-lock.json
npm install
```

### バージョン不一致

```bash
# Node.js のバージョン確認
node --version

# 必要なバージョン: 18+ 推奨: 20 LTS
```

---

## 参考リソース

- [Dev Containers Documentation](https://code.visualstudio.com/docs/devcontainers/containers)
- [DFX Troubleshooting](https://internetcomputer.org/docs/current/developer-docs/getting-started/troubleshooting)
- [Docker Troubleshooting](https://docs.docker.com/config/daemon/troubleshoot/)
