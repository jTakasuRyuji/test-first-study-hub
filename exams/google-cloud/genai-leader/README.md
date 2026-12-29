# Google Cloud Generative AI Leader 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/google-cloud/genai-leader/practice-exam.html)  
> 📘 **公式試験ページ**: [Google Cloud Generative AI Leader](https://cloud.google.com/learn/certification/generative-ai-leader)

## 出題分野とポイント（2026年12月時点カットオフ）

### 生成 AI の基礎とビジネス価値 {#domain-0}
- **`GC-GAI-Q001`**: 生成 AI はテキスト・画像・音声などの新しいコンテンツを生み出すタスクに強みを持ち、顧客属性に応じたメール文面の自動作成に最適です。
- **`GC-GAI-Q002`**: マルチモーダル機能を備えた基盤モデル（Gemini など）は、動画・音声・画像・PDF 文書といった異なるモダリティの情報を同時に処理して関連付け、統合的な回答を生成できます。
- **`GC-GAI-Q003`**: コンテキストウィンドウとは、LLM が 1 回のプロンプトで同時に保持・参照できるトークン数の上限であり、長大な契約書群を丸ごと読み込んで横断分析するには大容量のコンテキストウィンドウが不可欠です。
- **`GC-GAI-Q004`**: ハルシネーションとは、生成 AI が事実に基づかない誤った情報をもっともらしく生成してしまう現象で、LLM が事実確認ではなく学習パターンから確率的に次トークンを予測する仕組みに起因します。
- **`GC-GAI-Q005`**: 生成 AI 導入では、明確な業務課題と測定可能な KPI（時間短縮、品質向上など）を持つユースケースから小さく検証（PoC / クイックウィン）し、価値を実証しながら段階的に展開するのが定石です。

### Google Cloud の生成 AI 製品群（Vertex AI / Gemini / NotebookLM / Agentspace） {#domain-1}
- **`GC-GAI-Q006`**: Vertex AI は Google Cloud の統合 AI 開発・運用プラットフォームであり、Model Garden を通じて Google 製モデル（Gemini 等）、パートナー製モデル（Claude 等）、オープンモデルを一元的に検索・評価・調整・デプロイできます。
- **`GC-GAI-Q007`**: Gemini for Google Workspace は、Gmail、Google ドキュメント、スプレッドシート、スライド、Meet などの業務アプリにネイティブ統合された生成 AI アシスタントであり、コード不要で日々の文書作成や会議要約を即座に効率化できます。
- **`GC-GAI-Q008`**: NotebookLM（法人向けの NotebookLM Enterprise を含む）は、ユーザーが指定したドキュメントや音声などのソースに厳密にグラウンディングして、引用付きの回答生成やブリーフィング作成、音声概要（Audio Overview）の生成を行えるリサーチ・知識活用ツールです。
- **`GC-GAI-Q009`**: Google Agentspace は、Google Drive やサードパーティ製 SaaS に分散した社内データを横断するエンタープライズ検索と、部門別の業務タスクを自律的に支援するカスタム AI エージェントを統合提供するプラットフォームです。
- **`GC-GAI-Q010`**: Vertex AI Agent Builder は、自社データと連携した顧客向けチャットボット（会話型エージェント）や高精度な AI 検索アプリケーションをローコード・ノーコードで構築・デプロイできるサービスです。

### 生成 AI 導入戦略・プロンプト・RAG・グラウンディング {#domain-2}
- **`GC-GAI-Q011`**: 生成 AI の精度改善では、まずプロンプトエンジニアリング（明確な役割指示、出力形式指定、Few-shot の具体例提示など）から着手するのが最も低コストかつ迅速です。
- **`GC-GAI-Q012`**: RAG（Retrieval-Augmented Generation：検索拡張生成）は、ユーザーの質問に関連する最新の外部・社内文書をリアルタイムに検索し、コンテキストとして LLM に渡すことで、モデルを再学習せずに最新情報に基づく正確な回答を実現します。
- **`GC-GAI-Q013`**: Google 検索によるグラウンディング（Grounding with Google Search）を Vertex AI で有効にすると、モデルが最新の Web 検索結果を根拠として回答を生成し、参照元（引用リンク）を提示できるため、最新性の確保とハルシネーション低減に効果的です。

### 責任ある AI・セキュリティ・ガバナンス {#domain-3}
- **`GC-GAI-Q014`**: Google Cloud のエンタープライズ向けデータガバナンス規約では、顧客のデータは顧客に帰属し、Vertex AI や Google Workspace のエンタープライズ契約下において、顧客の許可なくプロンプトや出力データを Google の基盤モデルのトレーニングに使用することはありません。
- **`GC-GAI-Q015`**: 採用など個人の権利や機会に大きな影響を与える領域では、AI をあくまで意思決定の補助にとどめ、人間が最終確認・承認を行う Human-in-the-Loop（HITL）体制と継続的なバイアス・公平性評価を設けることが責任ある AI の基本原則です。
