# Microsoft Certified: Azure Data Fundamentals (DP-900) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/azure/dp-900/practice-exam.html)  
> 📘 **公式試験ページ**: [Microsoft Certified: Azure Data Fundamentals (DP-900)](https://learn.microsoft.com/ja-jp/credentials/certifications/azure-data-fundamentals/)

## 出題分野とポイント（2026年12月時点カットオフ）

### コアデータ概念（正規化・OLTP vs OLAP・バッチ vs ストリーミング） (25%) {#domain-0}
- **`DP-900-Q001`**: JSONやXMLのように、リレーショナルテーブルの厳格な固定スキーマには従わないものの、キーやタグによって属性と値の階層構造を表現できるデータは「半構造化データ（Semi-structured data）」に分類されます。
- **`DP-900-Q002`**: 正規化は、テーブルを論理的なエンティティごとに分割してデータの冗長性（重複）を削減し、挿入・更新・削除時に発生するデータ不整合（更新異常など）を防ぐことが主な目的です。
- **`DP-900-Q003`**: OLTP（オンライントランザクション処理）は、決済や在庫更新など多数の同時ユーザーによる小規模かつ高頻度の読み書きをACID特性で確実に処理するワークロードで、通常は正規化テーブルを使用します。
- **`DP-900-Q004`**: ストリーミング処理（リアルタイム処理）は、IoTセンサーやクリックストリームなど継続的に発生するデータストリームをリアルタイムまたはニアリアルタイムで取り込み、時間ウィンドウ集計や異常検知を即座に実行する方式です。

### Azure リレーショナルデータ（Azure SQL DB・MI・PostgreSQL） (25%) {#domain-1}
- **`DP-900-Q005`**: Azure SQL Managed Instance は、最新のオンプレミス SQL Server データベースエンジンとほぼ100%の互換性を持つフルマネージドPaaSであり、SQL Server Agentやクロスデータベースクエリ、データベースメールなどのインスタンスレベル機能をサポートします。
- **`DP-900-Q006`**: Azure SQL Database はクラウドネイティブアプリ向けのフルマネージドPaaSであり、サーバーレスコンピューティング層を選択するとワークロードに応じてコンピューティングを自動スケーリングし、非アクティブ期間中は自動一時停止してストレージ料金のみに抑えられます。
- **`DP-900-Q007`**: Azure Database for PostgreSQL – Flexible Server は、PostgreSQL向けのフルマネージドPaaSデプロイオプションであり、カスタムメンテナンスウィンドウ、ゾーン冗長または同一ゾーンの高可用性構成、サーバーの停止/起動やバースト可能SKUによるコスト最適化をサポートします。
- **`DP-900-Q008`**: DML（Data Manipulation Language）はテーブル内のデータ行を取得・追加・更新・削除するための命令群であり、SELECT、INSERT、UPDATE、DELETEが該当します。

### Azure 非リレーショナルデータ（Cosmos DB・Blob・ADLS Gen2） (25%) {#domain-2}
- **`DP-900-Q009`**: Azure Cosmos DB for Apache Gremlin は、頂点（エンティティ）とエッジ（関係性）で構成されるグラフデータベース向けAPIであり、SNSのフォロー関係やレコメンデーション、不正検知など複雑な関係性の探索に適しています。
- **`DP-900-Q010`**: Azure Blob Storage のアーカイブ（Archive）層は、長期保存が前提でほとんどアクセスされないデータ向けに最も低いストレージ単価を提供するオフライン層です。
- **`DP-900-Q011`**: ADLS Gen2 は Azure Blob Storage を基盤としつつ「階層型名前空間（Hierarchical Namespace）」を有効化することで、ディレクトリ単位のアトミックな名前変更・削除や、ファイルおよびディレクトリ単位のPOSIX準拠ACLによるきめ細かいアクセス制御を実現します。
- **`DP-900-Q012`**: Azure Files は業界標準のSMBおよびNFSプロトコルでアクセスできるフルマネージドなクラウドファイル共有サービスであり、既存のオンプレミスファイルサーバーからのリフト＆シフト移行や複数VM間での共有ストレージとして最適です。

### Azure 分析ワークロード（Microsoft Fabric・Synapse・Power BI） (25%) {#domain-3}
- **`DP-900-Q013`**: Microsoft Fabric は、データ移動（Data Factory）、データエンジニアリング（Spark）、データウェアハウス、リアルタイムインテリジェンス、Power BIなどを一体化したオールインワンSaaS分析プラットフォームです。
- **`DP-900-Q014`**: ELT（Extract, Load, Transform）は、ソースから抽出した生データをまずデータレイクやクラウドデータウェアハウスへそのまま格納（Load）し、クラウド側の分散処理エンジン（SparkやSQLプールなど）で変換（Transform）を行うモダンなデータ統合手法です。
- **`DP-900-Q015`**: スタースキーマでは、中心に配置される「ファクトテーブル（Fact Table）」に売上金額や数量などの計測値（メジャー）と各ディメンションへのキーを格納し、周囲の「ディメンションテーブル（Dimension Table）」に日付・顧客・商品・店舗などの説明的属性（フィルタやグループ化の軸）を格納します。
