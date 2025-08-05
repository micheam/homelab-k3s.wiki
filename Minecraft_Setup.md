# Minecraft on K3s セットアップメモ

## 概要

Apple M1 Mac mini（Fedora Asahi Remix）上のK3sクラスタでMinecraftサーバーを構築し、GitOpsで管理する環境を整備しました。

## 環境情報

- **ハードウェア**: Apple Mac mini (M1, 2020)
- **OS**: Fedora Linux Asahi Remix 41 (Server Edition) aarch64
- **Kubernetes**: K3s v1.32.3+k3s1
- **ノード名**: localhost.localdomain
- **IPアドレス**: 192.168.1.23

## セットアップ手順のまとめ

### 1. GitOpsリポジトリの準備

```bash
# リポジトリ作成
mkdir homelab-k3s
cd homelab-k3s
git init

# ディレクトリ構造を作成
mkdir -p apps/{minecraft,argocd/applications}
mkdir -p infrastructure/storage
mkdir -p scripts/{minecraft,setup}
mkdir -p docs/apps
```

### 2. ローカル設定ファイルの作成

```bash
cd apps/minecraft/
cp config.env.example config.env      # 環境変数設定
cp pv.yaml.example pv-local.yaml      # PersistentVolume設定

# config.envに既存のMinecraftサーバー設定を移行
# pv-local.yamlのノード名を"localhost.localdomain"に修正
```

### 3. K3sへのデプロイ

```bash
# Minecraftデータ用ディレクトリ作成
mkdir -p /home/micheam/minecraft-data/worlds

# デプロイ実行
sudo k3s kubectl apply -k apps/minecraft/

# 状態確認
sudo k3s kubectl get all -n minecraft
sudo k3s kubectl get pv,pvc -n minecraft
```

### 4. 接続情報

#### Vanillaサーバー
- **サーバーアドレス**: `${NODE_IP}:30565`
- **確認方法**:
  ```bash
  sudo k3s kubectl get nodes -o wide
  ```
- **Minecraftバージョン**: 最新版（自動更新）
    なお、イメージは java24-graalvm にしてみた

#### Fabricサーバー（Modded）
- **サーバーアドレス**: `${NODE_IP}:30566`
- **サーバータイプ**: Fabric with performance mods
- **自動インストールMod**: Fabric API, Sodium, Lithium, Iris Shaders
- **クライアント要件**: 上記のModを全てインストール済みのFabricクライアント

## Fabricサーバーのセットアップ

### 概要
パフォーマンス最適化ModとシェーダーサポートをもつFabricサーバーを追加しました。Vanillaサーバーとは別のポートで動作します。

### 含まれるMod
- **Fabric API**: Fabric Modの基盤
- **Sodium**: クライアント側のレンダリング最適化
- **Lithium**: サーバー側のティック処理最適化
- **Iris Shaders**: OptiFine互換のシェーダーサポート

### クライアント側の準備

#### 1. Fabric Loaderのインストール
1. [Fabric公式サイト](https://fabricmc.net/use/installer/)からインストーラーをダウンロード
2. Minecraft 1.21.8（または対応バージョン）を選択してインストール

#### 2. 必須Modのダウンロード
以下のModを`.minecraft/mods/`フォルダに配置：
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [Sodium](https://modrinth.com/mod/sodium)
- [Lithium](https://modrinth.com/mod/lithium)
- [Iris Shaders](https://modrinth.com/mod/iris)

#### 3. シェーダーパック（オプション）
シェーダーを使用する場合は、`.minecraft/shaderpacks/`フォルダに配置

### デプロイ手順

```bash
# ローカル設定の初期化
./scripts/setup/init-local.sh

# 設定ファイルの編集
vim apps/minecraft-fabric/config.env
vim apps/minecraft-fabric/pv-local.yaml

# デプロイ
sudo k3s kubectl apply -k apps/minecraft-fabric/

# 状態確認
sudo k3s kubectl get all -n minecraft-fabric
```

### Fabricサーバーの運用

#### ログ確認
```bash
sudo k3s kubectl logs -n minecraft-fabric -l app=minecraft-fabric -f
```

#### コンソールアクセス
```bash
sudo k3s kubectl exec -it -n minecraft-fabric deployment/minecraft-fabric-server -- rcon-cli
```

#### 再起動
```bash
sudo k3s kubectl rollout restart -n minecraft-fabric deployment/minecraft-fabric-server
```

#### Mod更新
`config.env`の`MODRINTH_PROJECTS`を編集後、再デプロイ：
```bash
sudo k3s kubectl apply -k apps/minecraft-fabric/
sudo k3s kubectl rollout restart -n minecraft-fabric deployment/minecraft-fabric-server
```

## 今後の運用

### 日常的な操作

#### サーバーログの確認
```bash
sudo k3s kubectl logs -n minecraft -l app=minecraft -f
```

#### サーバーコンソールへのアクセス
```bash
sudo k3s kubectl exec -it -n minecraft deployment/minecraft-server -- rcon-cli
```

#### サーバーの再起動
```bash
sudo k3s kubectl rollout restart -n minecraft deployment/minecraft-server
```

#### リソース使用状況の確認
```bash
sudo k3s kubectl top pod -n minecraft
```

### ワールド管理

#### バックアップの作成
```bash
cd ~/homelab-k3s
./scripts/minecraft/backup.sh
```

バックアップは`~/minecraft-backups/`に保存されます。

#### ワールドの切り替え
```bash
./scripts/minecraft/switch-world.sh <world-name>
```

複数のワールドは`/home/micheam/minecraft-data/worlds/`に保存されます。

### 設定変更

#### ゲーム設定の変更
1. `apps/minecraft/config.env`を編集
2. 変更を適用：
   ```bash
   sudo k3s kubectl apply -k apps/minecraft/
   sudo k3s kubectl rollout restart -n minecraft deployment/minecraft-server
   ```

#### 主な設定項目
- `DIFFICULTY`: 難易度（peaceful/easy/normal/hard）
- `GAMEMODE`: ゲームモード（survival/creative/adventure/spectator）
- `MAX_PLAYERS`: 最大プレイヤー数
- `MEMORY`: メモリ割り当て（例: 4G）
- `WHITE_LIST`: ホワイトリスト有効化（true/false）

### サーバーアップデート

#### 最新版への更新
```bash
cd ~/homelab-k3s
./scripts/minecraft/update.sh latest
```

#### 特定バージョンへの更新
```bash
./scripts/minecraft/update.sh 1.20.4
```

### トラブルシューティング

#### Podが起動しない場合
```bash
# 詳細情報を確認
sudo k3s kubectl describe pod -n minecraft -l app=minecraft

# イベントログを確認
sudo k3s kubectl get events -n minecraft --sort-by='.lastTimestamp'
```

#### PVCがBoundされない場合
```bash
# PVとPVCの状態確認
sudo k3s kubectl get pv,pvc -n minecraft

# ノード名の確認
sudo k3s kubectl get nodes
```

#### 接続できない場合
```bash
# サービスの確認
sudo k3s kubectl get svc -n minecraft

# ファイアウォールの確認
sudo firewall-cmd --list-ports
```

### GitOps運用

#### 設定変更の流れ
1. ローカルで設定ファイルを編集
2. `git add`で変更をステージング（`config.env`と`pv-local.yaml`は除外）
3. `git commit`でコミット
4. `git push`でGitHubへプッシュ
5. 将来的にはArgoCDが自動的に変更を検出・適用

#### リポジトリ構造
```
homelab-k3s/
├── apps/minecraft/         # Minecraft Vanillaサーバー
│   ├── *.yaml             # Kubernetesマニフェスト（Git管理）
│   ├── *.example          # 設定テンプレート（Git管理）
│   ├── config.env         # 実際の設定（Git管理外）
│   └── pv-local.yaml      # ローカルPV設定（Git管理外）
├── apps/minecraft-fabric/  # Minecraft Fabricサーバー（Modded）
│   ├── *.yaml             # Kubernetesマニフェスト（Git管理）
│   ├── *.example          # 設定テンプレート（Git管理）
│   ├── config.env         # 実際の設定（Git管理外）
│   └── pv-local.yaml      # ローカルPV設定（Git管理外）
└── scripts/minecraft/      # 運用スクリプト
```

### 将来の拡張

#### 新しいアプリケーションの追加
1. `apps/`に新しいディレクトリを作成
2. 同様の構造でマニフェストを配置
3. `apps/argocd/applications/`にApplication定義を追加

#### ArgoCD導入時
```bash
# ArgoCDインストール
./scripts/setup/install-argocd.sh

# Application適用
sudo k3s kubectl apply -f apps/argocd/applications/minecraft.yaml
sudo k3s kubectl apply -f apps/argocd/applications/minecraft-fabric.yaml
```

## 注意事項

1. **セキュリティ**: `config.env`と`pv-local.yaml`には個人情報が含まれるため、絶対にGitにコミットしない
2. **バックアップ**: 定期的なワールドデータのバックアップを推奨
3. **メモリ**: サーバーのメモリ使用量を監視し、必要に応じて`MEMORY`設定を調整
4. **アップデート**: Minecraftの大型アップデート時は互換性に注意

## 参考情報

- **K3s公式ドキュメント**: https://docs.k3s.io/
- **itzg/minecraft-server**: https://github.com/itzg/docker-minecraft-server
- **Kustomize**: https://kustomize.io/
