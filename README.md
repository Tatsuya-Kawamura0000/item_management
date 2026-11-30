# 賞味期限管理アプリケーション

冷蔵庫の食材を管理し、食品ロスと買い物時の重複購入を減らすための Web アプリケーションです。
スマートフォンでレシートを撮影すると、AI が画像を解析して食材を登録候補として抽出します。登録した食材は期限・買い物リスト・レシピ提案と連携して管理できます。

**[アプリを試す](https://item-management-jkf3.onrender.com)**

> 初回アクセス時は、ホスティングサービスの起動に少し時間がかかる場合があります。

<!--
スクリーンショットを準備後、ここに追加する。
- docs/images/receipt-camera.png: スマートフォンのレシート撮影画面
- docs/images/receipt-analysis.png: AI 解析結果の確認・修正画面
- docs/images/dashboard.png: ダッシュボード画面
-->

## 開発背景

冷蔵庫にある食材の期限を切らしてしまったり、在庫を把握できず同じ食材を買ってしまったりした経験から開発しました。
在庫を記録するだけではなく、期限への気づき、買い物、献立作成までを一連の流れとして支援することを目指しています。

## 主な機能

### レシート撮影と AI 画像解析

- スマートフォンのカメラでレシートを撮影
- OpenAI API による画像解析で、食品の名称・数量・単位・カテゴリー・期限を抽出
- 解析結果を確認・修正してから、複数の食材をまとめて登録

カメラ撮影はスマートフォンでの利用を想定しています。AI の解析結果をそのまま保存せず、ユーザーが確認できるフローにすることで、利便性とデータの正確性の両立を図っています。

### 食材・期限管理

- 食材の登録、編集、検索、カテゴリー分類
- 期限切れ・期限間近の食材をダッシュボードで可視化
- 複数食材のまとめ編集、消費済みへの変更、お気に入り登録

### 買い物と献立

- 在庫から買い物リストへ食材を追加
- 購入した食材を在庫へ反映
- 在庫食材をもとに、ジャンル・時短・低カロリーなどの条件を指定して AI レシピを提案
- レシピの登録、編集、履歴管理

### 通知とモバイル対応

- 期限が近い食材をメールと Web Push で通知
- PWA 対応により、スマートフォンでアプリのように利用可能
- GitHub Actions から定期的に Push 通知処理を実行

## 技術スタック

- バックエンド: Java 21, Spring Boot 3.4, Spring Security, Spring Validation
- フロントエンド: Thymeleaf, JavaScript, CSS, Bootstrap
- データベース: PostgreSQL
- データアクセス: MyBatis
- 外部 API: OpenAI API, SendGrid, Web Push (VAPID)
- インフラ・運用: Docker, Render, GitHub Actions
- テスト: JUnit 5, Mockito

## 設計・実装のポイント

- Controller / Service / Mapper のレイヤーに責務を分け、画面や API の処理と業務ロジック、データアクセスを分離しています。
- Spring Security と BCrypt による認証を実装し、ユーザーごとに食材・買い物リスト・レシピを管理しています。
- Service 層を中心に単体テストを追加し、食材登録、期限判定、ユーザー登録、買い物リスト、レシピのロジックを検証しています。
- Web Push の購読情報を保持し、期限が近い食材がある利用者に通知できる構成にしています。

## ローカルでの実行

### 必要環境

- Java 21
- PostgreSQL

### 環境変数

以下を `.env` または実行環境の環境変数に設定します。`.env` は Git 管理対象外です。

- `DATABASE_URL`
- `DATABASE_USERNAME`
- `DATABASE_PASSWORD`
- `OPENAI_API_KEY`（AI レシピ提案・レシート画像解析）
- `SENDGRID_API_KEY`（メール通知）
- `VAPID_PUBLIC_KEY`、`VAPID_PRIVATE_KEY`、`VAPID_SUBJECT`（Web Push）
- `PUSH_NOTIFICATION_SECRET`（定期 Push 通知の実行エンドポイント保護用）

PostgreSQL に `src/main/resources/schema.sql` を適用した後、次のコマンドで起動します。

```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```

Windows では `gradlew.bat` を利用してください。

### テスト

```bash
./gradlew test
```

## 今後の改善

- 画面操作・API応答の計測とボトルネックの特定による、レスポンス速度の改善
- AI 画像解析の認識精度を検証・改善する仕組みの追加
- テスト対象の拡大
