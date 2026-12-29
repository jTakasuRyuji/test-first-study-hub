# Microsoft Certified: Azure AI Fundamentals (AI-901) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/azure/ai-901/practice-exam.html)  
> 📘 **公式試験ページ**: [Microsoft Certified: Azure AI Fundamentals (AI-901)](https://learn.microsoft.com/ja-jp/credentials/certifications/exams/ai-901/)

## 出題分野とポイント（2026年12月時点カットオフ）

### AI の概念・ワークロード・責任ある AI (40–45%) {#domain-0}
- **`AI-901-Q001`**: 公平性（Fairness）は、AIシステムが性別・年齢・居住地域などの属性によって特定の個人やグループを不当に差別せず、すべての人を公平に扱うことを求める原則です。
- **`AI-901-Q002`**: 透明性（Transparency）は、AIシステムの仕組み・目的・限界をユーザーに分かりやすく開示し、人間がAIと対話していることや出力の根拠・制約を理解できるようにする原則です。
- **`AI-901-Q003`**: Temperature は生成時のランダム性を制御するパラメータであり、0 に近い低い値を設定すると最も確率の高いトークンが選ばれやすく、再現性と一貫性の高い出力が得られます。
- **`AI-901-Q004`**: 小規模言語モデル（SLM：例 Phi シリーズなど）はパラメータ数が少なく計算コストが低いため、テキスト分類や簡易抽出のような定型タスクを低遅延かつ低コストで処理する要件に最適です。
- **`AI-901-Q005`**: 感情分析（Sentiment analysis）は、テキストに含まれる意見や感情の極性（肯定的・否定的・中立的）と信頼度スコアを判定するNLP手法であり、顧客レビューの傾向把握に適しています。
- **`AI-901-Q006`**: 検索拡張生成（RAG）は、外部の検索インデックスやナレッジベースから質問に関連する最新情報を検索し、モデルのプロンプトに付与してグラウンディングすることで、モデル自体を再学習せずに正確で最新の回答を得る手法です。

### Microsoft Foundry を使用した生成 AI・エージェント・NLP/Vision 実装 (55–60%) {#domain-1}
- **`AI-901-Q007`**: システムプロンプト（System prompt）は、生成AIモデルのペルソナ、応答トーン、厳守すべきルールや制約条件を定義するために使用され、後続のユーザープロンプト全体にわたって一貫した振る舞いを制御できます。
- **`AI-901-Q008`**: Microsoft Foundry SDK では、`azure.identity` の `DefaultAzureCredential` と Microsoft Entra ID（RBAC）認証を組み合わせて `AIProjectClient` を初期化するのが推奨されます。
- **`AI-901-Q009`**: Microsoft Foundry のエージェントは、基盤モデルと指示（Instructions）に加えて、ファイル検索（File Search / ナレッジ取得）やコードインタープリター（Code Interpreter）などのツールを統合することで、外部情報の参照や自律的なタスク実行を実現します。
- **`AI-901-Q010`**: Foundry のエージェントクライアントでは、会話の状態を保持するスレッド（Thread / 会話セッション）を作成し、そこへユーザーメッセージを追加してエージェントの実行（Run）を呼び出すことで、複数ターンの文脈を維持した応答を取得できます。
- **`AI-901-Q011`**: Azure Language の PII（Personally Identifiable Information）検出機能は、非構造化テキストから氏名・電話番号・メールアドレス・口座番号などの機密情報を自動識別し、アスタリスク等で墨消し（Redaction）したテキストを返却できます。
- **`AI-901-Q012`**: 音声合成（Text-to-Speech）は、テキスト入力から自然で流暢なニューラル音声を生成する Azure Speech の機能であり、案内アナウンスや読み上げアプリに最適です。
- **`AI-901-Q013`**: Microsoft Foundry にデプロイしたマルチモーダルモデル（ビジョン対応の生成AIモデル）は、画像（URLやBase64データ）とテキストプロンプトを組み合わせて入力することで、画像内容の視覚的な理解と自然言語での詳細なレポート生成を一度に行えます。
- **`AI-901-Q014`**: 物体検出（Object Detection）は、画像内に含まれる複数のオブジェクトの分類だけでなく、それぞれの位置（バウンディングボックス座標）と個数を特定できるコンピュータービジョン機能です。
- **`AI-901-Q015`**: Azure Content Understanding（Foundry Tools）は、ドキュメント・フォーム・画像・音声・動画といった多様なマルチモーダルコンテンツから、定義したアナライザースキーマに基づいて構造化データ（JSONフィールドなど）を一貫して抽出できるサービスです。
