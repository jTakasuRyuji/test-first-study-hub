# GitHub Copilot (GH-300) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/github/gh-300/practice-exam.html)  
> 📘 **公式試験ページ**: [GitHub Copilot (GH-300)](https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/gh-300)

## 出題分野とポイント（2026年12月時点カットオフ）

### 責任ある AI と Copilot の仕組み・データ処理 {#domain-0}
- **`GH-300-Q001`**: GitHub Copilot は確率的な生成 AI であり、存在しない API の生成（ハルシネーション）、古いパターンの提案、セキュリティ脆弱性やバイアスの混入が起こり得るため、開発者が最終責任を持ってレビュー・テストを行う「Human-in-the-loop」が不可欠です。
- **`GH-300-Q002`**: GitHub Copilot Business / Enterprise では、IDE から送信されたプロンプトと生成された提案は HTTPS で暗号化転送されて推論にのみ利用され、応答返却後にサーバー側へ保持されない設計（Zero Data Retention）となっており、基盤モデルのトレーニングにも使用されません。
- **`GH-300-Q003`**: GitHub の知的財産補償（IP Indemnity）は Copilot Business / Enterprise などの商用プランに付帯し、パブリックコード一致フィルタ（約 150 文字以上の公開コード一致を検出してブロックする機能）などの必要な保護機能を有効にした状態で利用することが適用条件となります。
- **`GH-300-Q004`**: GitHub Copilot のコード補完は、まず IDE 拡張機能がカーソル前後や開いている関連タブからコンテキストを収集してプロンプトを構築し、プロキシサービスへ送信します。

### GitHub Copilot プランと管理（Individual/Business/Enterprise・コンテンツ除外） {#domain-1}
- **`GH-300-Q005`**: Copilot Enterprise は Copilot Business の全機能（シート管理、コンテンツ除外、監査ログ、IP Indemnity 等）に加え、組織固有のドキュメント群を索引化して Chat から参照できる Copilot Knowledge Bases や、GitHub.com 上での Pull Request 要約・リポジトリ横断の対話機能など、GitHub.com に統合された高度なエンタープライズ機能を提供します。
- **`GH-300-Q006`**: コンテンツ除外（Content Exclusions）は fnmatch 形式のパス指定により、対象ファイルをコード補完や IDE 内 Copilot Chat のコンテキスト参照から除外する機能です。
- **`GH-300-Q007`**: GitHub Enterprise の Copilot ポリシーでは、「Enabled（全 Organization で強制有効）」「Disabled（全 Organization で強制無効）」「No policy（ポリシー未指定）」の 3 段階から選択できます。
- **`GH-300-Q008`**: GitHub Copilot の利用状況（アクティブユーザー数、言語別・エディタ別の提案数と受諾率、Chat 利用回数など）は GitHub Copilot Metrics API（および管理画面の利用統計）で定量取得でき、シートの付与・剥奪やポリシー設定の変更履歴は Organization / Enterprise の Audit Log で追跡・監査できます。

### IDE / CLI / Chat・プロンプト＆コンテキスト設計 {#domain-2}
- **`GH-300-Q009`**: Copilot Chat の `@workspace` パーティシパント（または `#codebase` コンテキスト参照）は、ワークスペース全体の構造や複数ファイルの内容を横断的に検索・把握したうえで回答を生成するために使用します。
- **`GH-300-Q010`**: GitHub Copilot は開いている隣接タブ（Neighboring Tabs）をコンテキストとして活用するため、関連する型定義やインターフェースを開いておくと精度が大きく向上します。
- **`GH-300-Q011`**: リポジトリに `.github/copilot-instructions.md` を配置すると、そのリポジトリでの Copilot Chat やコード生成時にチーム共通のカスタム指示が自動的にコンテキストへ注入されます。
- **`GH-300-Q012`**: GitHub Copilot in the CLI では、`gh copilot suggest` により自然言語からシェル・git・gh コマンドの候補を生成でき、`gh copilot explain` により既存コマンドのオプションやパイプラインの意味を分かりやすく解説してもらえます。

### テスト・リファクタ・セキュリティ＆エージェント開発 {#domain-3}
- **`GH-300-Q013`**: Copilot で高品質なユニットテストを作成するには、対象コードを選択した上で `/tests` コマンドやチャットプロンプトにより、使用するテストフレームワーク（Jest / pytest / JUnit 等）と網羅したい境界値・異常系条件を明示し、生成されたテストのアサーション内容とテスト実行結果を開発者が検証することがベストプラクティスです。
- **`GH-300-Q014`**: GitHub Copilot Autofix は、Code Scanning（CodeQL）によって Pull Request 上で検出されたセキュリティ脆弱性（SQL インジェクション、XSS、パストラバーサル等）に対し、原因の解説と修正パッチ案を自動生成する機能です。
- **`GH-300-Q015`**: GitHub Copilot Coding Agent は、GitHub Issue にアサインされると隔離された一時的な GitHub Actions 開発環境上でコード編集・ビルド・テスト実行を行い、専用ブランチ上にドラフト Pull Request を作成します。
