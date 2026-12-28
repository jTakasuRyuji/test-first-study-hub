# Google Cloud Associate Cloud Engineer (ACE) 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Google Cloud ACE 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/test-first-study-hub/exams/google-cloud/ace/)**

このスタディガイドは、**Google Cloud Associate Cloud Engineer（ACE）** 試験に合格するための日本語学習ガイドです。実務でよく使う `gcloud` / `kubectl` / Terraform の基本から、VPC・IAM・GKE・Compute Engine・Cloud Run・監視運用までを網羅しています。同リポジトリ内の [practice-exam.html](practice-exam.html) で実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#section-1-setting-up-a-cloud-solution-environment">分野 1: 環境のセットアップ (~20%)</a>
3. <a href="#section-2-planning-and-configuring-a-cloud-solution">分野 2: 計画と構成 (~17.5%)</a>
4. <a href="#section-3-deploying-and-implementing-a-cloud-solution">分野 3: デプロイと実装 (~22.5%)</a>
5. <a href="#section-4-ensuring-successful-operation">分野 4: 正常な運用の確保 (~20%)</a>
6. <a href="#section-5-configuring-access-and-security">分野 5: アクセスとセキュリティの構成 (~20%)</a>
7. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://cloud.google.com/learn/certification/guides/cloud-engineer">Associate Cloud Engineer Exam Guide (Google Cloud)</a>
- **試験形式**: 120 分 / 50〜60 問 / 受験料 $125 / 推奨経験 6 か月以上の Google Cloud 実務 / 有効期限 3 年

## Section 1: Setting up a Cloud Solution Environment
- **プロジェクトと課金**: 組織・フォルダ・プロジェクト構成、API 有効化（`gcloud services enable`）、課金アカウント連携、予算アラート・BigQuery への課金エクスポート。
- **CLI ツール**: `gcloud init`、`gcloud config set project`、`gcloud storage`（旧 `gsutil` の後継推奨）、`bq`、`kubectl`。

## Section 2: Planning and Configuring a Cloud Solution
- **コスト見積もり**: Google Cloud Pricing Calculator、確約利用割引（CUD）、継続利用割引（SUD）、Spot VM。
- **コンピュート選定**: Compute Engine（カスタムマシンタイプ、マネージドインスタンスグループ MIG）、GKE（Autopilot vs Standard）、Cloud Run、Cloud Run functions。
- **ストレージ＆DB 選定**: Cloud Storage（ライフサイクル・バージョニング・Signed URL）、Cloud SQL、Spanner、Firestore、Bigtable、BigQuery。

## Section 3: Deploying and Implementing a Cloud Solution
- **Compute Engine**: 起動スクリプト（startup-script）、インスタンステンプレート、MIG のオートスケーリング＆自動修復、スナップショット。
- **GKE & コンテナ**: `gcloud container clusters get-credentials`、`kubectl apply -f`、Deployment / Service（ClusterIP / NodePort / LoadBalancer）、Horizontal Pod Autoscaler (HPA)、**Artifact Registry**。
- **ネットワーキング**: **グローバル VPC**（サブネットはリージョナル）、ファイアウォールルール（優先度 0〜65535、小さいほど高優先度、ターゲットタグ / サービスアカウント）、**Cloud NAT**、**Cloud Load Balancing**（HTTP(S) / TCP / 内部 LB）、VPC ネットワークピアリング、共有 VPC。
- **IaC**: **Terraform**（Infrastructure Manager）。

## Section 4: Ensuring Successful Operation
- **マネージドインスタンスグループ運用**: ローリングアップデート、ヘルスチェック。
- **Observability**: **Cloud Monitoring**（アップタイムチェック、アラートポリシー、Ops Agent によるメモリ/ディスクメトリクス収集）、**Cloud Logging**（ログルーターシンクで BigQuery / Cloud Storage / Pub/Sub へエクスポート）、Cloud Trace、Error Reporting。

## Section 5: Configuring Access and Security
- **IAM ベストプラクティス**: 事前定義ロール（Predefined Roles）＞ 基本ロール（Owner/Editor/Viewer は本番非推奨）、カスタムロール、Google グループ単位での権限付与。
- **サービスアカウント**: VM や GKE（**Workload Identity Federation**）へ最小権限のサービスアカウントをアタッチし、**JSON キーファイルの発行を極力避ける**。
- **監査ログ**: 管理アクティビティ（デフォルト有効・無効化不可）、データアクセス（デフォルト無効・BigQuery のみ有効）、システムイベント。

## Service Name Changes Tracking
| 旧名称 | 現名称（Google Cloud 準拠） | 備考 |
| --- | --- | --- |
| `gsutil` | **`gcloud storage`** | Cloud Storage 操作の新推奨 CLI |
| Google Container Registry (GCR) | **Artifact Registry** | コンテナイメージ保存の推奨サービス |
| Stackdriver Logging / Monitoring | **Cloud Logging / Cloud Monitoring** | Google Cloud Observability |
| Cloud Functions | **Cloud Run functions** | サーバーレス関数 |
| Preemptible VM | **Spot VM** | 最大 91% 割引の余剰キャパシティ VM（24時間制限撤廃） |
