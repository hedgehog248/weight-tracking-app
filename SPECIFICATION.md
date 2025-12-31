# Weight Tracking App 仕様書

## 1. プロジェクト概要

### 1.1 プロジェクト名
Weight Tracking App（体重記録アプリケーション）

### 1.2 目的
ユーザーが体重を記録・管理できるWebアプリケーション

### 1.3 現在の開発状況
初期開発段階。基本的なアーキテクチャとログイン画面の骨組みが実装されている状態。

## 2. システムアーキテクチャ

### 2.1 全体構成
- **フロントエンド**: Next.js + TypeScript + Material-UI
- **バックエンド**: Flask (Python)
- **インフラ**: AWS CDK
- **開発環境**: Docker Compose

### 2.2 ディレクトリ構成
```
weight-tracking-app/
├── main/
│   ├── frontend/
│   │   ├── app/              # Next.jsアプリケーション
│   │   └── docker/           # フロントエンド用Dockerfile
│   └── backend/
│       ├── app/              # Flaskアプリケーション
│       └── docker/           # バックエンド用Dockerfile
├── infra/                    # AWS CDKインフラコード
└── docker-compose.yml        # ローカル開発環境設定
```

## 3. フロントエンド仕様

### 3.1 技術スタック
- **フレームワーク**: Next.js 14.1.4
- **言語**: TypeScript 5.x
- **UIライブラリ**: Material-UI (@mui/material) 5.15.15
- **スタイリング**: Emotion (@emotion/react, @emotion/styled)
- **実行環境**: Node.js 21.7.1

### 3.2 ページ構成

#### 3.2.1 ホームページ (`/`)
**ファイル**: `main/frontend/app/pages/index.tsx`

**機能**:
- バックエンドとの接続テスト用ページ
- ボタンをクリックすると`http://localhost:5000/hi`にリクエストを送信
- レスポンスメッセージを画面に表示

**実装詳細**:
- Material-UIのButtonコンポーネントとBoxコンポーネントを使用
- `useState`でメッセージ状態を管理
- エラーハンドリング実装済み

#### 3.2.2 ログインページ (`/login`)
**ファイル**: `main/frontend/app/pages/login.tsx`

**機能**:
- ユーザー認証用のログインフォーム
- ユーザー名とパスワードの入力フィールド
- ログイン成功時にダッシュボードへリダイレクト

**実装詳細**:
- Material-UIのTextField、Button、FormControlを使用
- `useState`でユーザー名とパスワードの状態を管理
- `useRouter`でページ遷移を制御
- **注意**: 現在はモック実装（`response = true`で常にログイン成功）
- バックエンドとの認証連携は未実装

#### 3.2.3 ダッシュボード (`/dashboard`)
**ファイル**: `main/frontend/app/pages/dashboard.tsx`

**機能**:
- ログイン後のメイン画面
- ウェルカムメッセージを表示

**実装詳細**:
- 現在は"WELCOME!"のみ表示
- 体重記録機能は未実装

### 3.3 開発サーバー設定
- **ポート**: 3000
- **起動コマンド**: `npm run dev`
- **ホットリロード**: 有効

## 4. バックエンド仕様

### 4.1 技術スタック
- **フレームワーク**: Flask 2.3.2以上
- **言語**: Python 3.12.3
- **CORS**: flask-cors 4.0.1以上

### 4.2 アプリケーション構成

#### 4.2.1 アプリケーションファクトリ
**ファイル**: `main/backend/app/__init__.py`

**機能**:
- `create_app()`関数でFlaskアプリケーションインスタンスを生成
- CORSを有効化（全オリジン許可）
- ブループリント登録

#### 4.2.2 エントリーポイント
**ファイル**: `main/backend/app/main.py`

**設定**:
- ホスト: `0.0.0.0`
- ポート: `5000`

### 4.3 APIエンドポイント
**ファイル**: `main/backend/app/routes.py`

| エンドポイント | メソッド | 説明 | レスポンス |
|--------------|---------|------|-----------|
| `/` | GET | ヘルスチェック用 | "Hello, World!" |
| `/hi` | GET | 接続テスト用 | "Hi" |

**注意**: 現在は基本的なテスト用エンドポイントのみ。体重記録用のAPIは未実装。

### 4.4 開発サーバー設定
- **ポート**: 5000
- **起動コマンド**: `flask --app main run --host 0.0.0.0`
- **デバッグモード**: docker-composeで自動リロード有効

## 5. インフラ仕様

### 5.1 AWS CDK構成
**ファイル**: `infra/lib/infra-stack.ts`

### 5.2 ネットワーク構成

#### 5.2.1 VPC
- **名前**: WeightTrackingAppVpc
- **CIDR**: 10.0.0.0/16

#### 5.2.2 サブネット構成

**パブリックサブネット**:
- **名前**: WeightTrackingAppPublicSubnet
- **タイプ**: PUBLIC
- **用途**: インターネット向けリソース用

**プライベートサブネット**:
- **名前**: WeightTrackingAppPrivateSubnet
- **タイプ**: PRIVATE_ISOLATED
- **CIDRマスク**: /24
- **用途**: データベースなどの内部リソース用

### 5.3 スタック情報
- **スタック名**: WeightTrackingAppStack
- **環境**: 現在は環境非依存設定

## 6. 開発環境

### 6.1 Docker Compose構成
**ファイル**: `docker-compose.yml`

#### 6.1.1 フロントエンドサービス
- **ビルドコンテキスト**: `./main/frontend/app`
- **Dockerfile**: `./main/frontend/docker/Dockerfile`
- **ポート**: 3000:3000
- **ボリューム**: `./main/frontend/app:/app`（ホットリロード用）
- **コマンド**: `npm run dev`

#### 6.1.2 バックエンドサービス
- **ビルドコンテキスト**: `./main/backend/app`
- **Dockerfile**: `./main/backend/docker/Dockerfile`
- **ポート**: 5000:5000
- **ボリューム**: `./main/backend/app:/app`（ホットリロード用）
- **コマンド**: `flask --app main run --host 0.0.0.0`

### 6.2 起動方法
```bash
docker-compose up
```

### 6.3 アクセスURL
- **フロントエンド**: http://localhost:3000
- **バックエンド**: http://localhost:5000

## 7. 未実装機能

### 7.1 認証・認可
- [ ] 実際のユーザー認証機能
- [ ] パスワードハッシュ化
- [ ] JWT/セッション管理
- [ ] ユーザー登録機能

### 7.2 体重記録機能（コア機能）
- [ ] 体重データの登録API
- [ ] 体重データの取得API
- [ ] 体重データの更新API
- [ ] 体重データの削除API
- [ ] データベース設計・実装

### 7.3 フロントエンド機能
- [ ] 体重入力フォーム
- [ ] 体重履歴一覧表示
- [ ] グラフによる可視化
- [ ] データのフィルタリング・ソート

### 7.4 インフラ
- [ ] データベース（RDS等）の構築
- [ ] アプリケーションサーバー（EC2/ECS/Fargate）の構築
- [ ] ロードバランサーの設定
- [ ] セキュリティグループの設定
- [ ] CI/CDパイプライン

## 8. セキュリティ考慮事項

### 8.1 現在の課題
- ログイン機能がモック実装（セキュリティリスク）
- CORSが全オリジン許可状態
- 認証・認可機能が未実装
- HTTPSが未設定

### 8.2 今後の対応が必要な項目
- [ ] 適切な認証機構の実装
- [ ] CORSの適切な設定
- [ ] 環境変数による機密情報管理
- [ ] SSL/TLS証明書の設定
- [ ] 入力バリデーション
- [ ] SQLインジェクション対策
- [ ] XSS対策

## 9. Git履歴（最近のコミット）

1. `1ed0900` - CDKでとりあえずVPCとサブネットを作る
2. `1f11b5a` - frontとbackを繋げる
3. `26ee44a` - make gitignore file
4. `8fa88f6` - create docker-compose file
5. `e38f927` - dockerfile for backend

## 10. 今後の開発ロードマップ（推奨）

### フェーズ1: 基本機能実装
1. データベース設計・構築
2. 体重記録のCRUD API実装
3. フロントエンドの体重記録UI実装
4. 認証機能の実装

### フェーズ2: 機能拡張
1. 体重データのグラフ表示
2. 目標体重設定機能
3. 統計情報の表示

### フェーズ3: インフラ整備
1. AWSへのデプロイ
2. CI/CDパイプライン構築
3. モニタリング・ロギング設定

---

**作成日**: 2025-12-31
**バージョン**: 1.0
**ステータス**: 初期開発段階
