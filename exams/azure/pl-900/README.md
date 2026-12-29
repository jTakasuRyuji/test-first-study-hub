# Microsoft Certified: Power Platform Fundamentals (PL-900) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/azure/pl-900/practice-exam.html)  
> 📘 **公式試験ページ**: [Microsoft Certified: Power Platform Fundamentals (PL-900)](https://learn.microsoft.com/ja-jp/credentials/certifications/power-platform-fundamentals/)

## 出題分野とポイント（2026年12月時点カットオフ）

### Power Platform のビジネス価値と Dataverse・コネクタ (25%) {#domain-0}
- **`PL-900-Q001`**: Microsoft Dataverse は、Power Platform 全体で利用できるマネージドデータプラットフォームであり、標準テーブルやカスタムテーブル、リレーションシップ、ロールベースのアクセス制御（RBAC）、ビジネスルールによるデータ検証を統合的に提供します。
- **`PL-900-Q002`**: オンプレミス データ ゲートウェイは、クラウド上の Power Platform サービス（Power Apps、Power Automate、Power BI など）とオンプレミス環境のデータソース（SQL Server、SharePoint Server、ファイルシステムなど）の間を安全に中継するブリッジとして機能します。
- **`PL-900-Q003`**: Power Platform のデータ損失防止（DLP）ポリシーでは、コネクタを「ビジネス」「非ビジネス」「ブロック済み」の 3 つのグループに分類できます。
- **`PL-900-Q004`**: カスタムコネクタ（Custom connector）は、REST API をラップして Power Apps や Power Automate から標準・プレミアムコネクタと同じ操作感で呼び出せるようにする仕組みです。

### Power Apps（キャンバスアプリ/モデル駆動型アプリ）(25%) {#domain-1}
- **`PL-900-Q005`**: キャンバスアプリは、白紙のキャンバスにコントロールを自由に配置してピクセル単位で UI を設計できるため、スマートフォン向けの現場アプリやブランドデザインに沿った画面構築に適しています。
- **`PL-900-Q006`**: モデル駆動型アプリ（Model-driven app）は、Microsoft Dataverse のテーブルやリレーションシップなどのデータモデルを起点として、フォーム・ビュー・グラフ・ダッシュボード・ビジネスプロセスフローといったコンポーネントからレスポンシブな UI を自動生成します。
- **`PL-900-Q007`**: Power Fx は、Microsoft Excel の数式に着想を得た Power Platform のローコードプログラミング言語であり、キャンバスアプリでのロジック記述（データ操作、ナビゲーション、条件付き表示制御など）や Dataverse の数式列などで広く使われます。
- **`PL-900-Q008`**: Dataverse のビジネスルールを使用すると、コードを記述することなく条件分岐を定義し、列の必須設定・表示/非表示・既定値の設定・値クリア・エラーメッセージ表示などのロジックをテーブルレベルまたはフォームレベルで適用できます。

### Power Automate（クラウドフロー/デスクトップフロー RPA）(25%) {#domain-2}
- **`PL-900-Q009`**: スケジュール済みクラウドフローは、「毎週月曜日の午前 9 時」や「毎日深夜 0 時」など、指定した日時・間隔で定期的に自動実行されるフローです。
- **`PL-900-Q010`**: ファイルの作成やアップロードといったイベントを起点とする処理には「自動化したクラウドフロー」が適しています。
- **`PL-900-Q011`**: Power Automate for desktop を用いたデスクトップフロー（RPA：ロボティック・プロセス・オートメーション）は、API やコネクタを持たないレガシーなデスクトップアプリや Web アプリに対して、マウスクリックやキーボード入力などの UI 操作を記録・再現して自動化します。
- **`PL-900-Q012`**: ビジネスプロセスフロー（Business Process Flow）は、モデル駆動型アプリなどの画面上部にステージとステップを表示し、ユーザーが定義された手順に沿ってデータを入力・確認しながら業務を進められるようガイドする機能です。

### Power BI・Power Pages・Copilot Studio の基礎 (25%) {#domain-3}
- **`PL-900-Q013`**: Power BI Desktop は、ローカル PC（Windows）上で複数データソースへの接続、Power Query を用いたデータ変換・クレンジング、データモデリング、およびビジュアルレポートの作成を行うための無償オーサリングツールです。
- **`PL-900-Q014`**: Microsoft Power Pages は、顧客・パートナー・住民などの外部ユーザー向けに、セキュリティで保護されたローコードのビジネス Web サイトを構築・公開するためのサービスです。
- **`PL-900-Q015`**: Microsoft Copilot Studio は、グラフィカルなローコード環境で対話型 AI エージェント（チャットボット）を作成・管理できるサービスです。
