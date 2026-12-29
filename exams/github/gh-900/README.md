# GitHub Foundations (GH-900) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/github/gh-900/practice-exam.html)  
> 📘 **公式試験ページ**: [GitHub Foundations (GH-900)](https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/gh-900)

## 出題分野とポイント（2026年12月時点カットオフ）

### Git と GitHub の基本 {#domain-0}
- **`GH-900-Q001`**: Git は各開発者のローカル環境にリポジトリの完全な履歴の複製を保持する分散型バージョン管理システム（DVCS）であるため、オフライン環境でもコミットやブランチ作成・切り替えが可能です。
- **`GH-900-Q002`**: GitHub Codespaces はクラウド上に事前構成済みのコンテナベースの開発環境を提供し、ブラウザや VS Code からローカル環境のセットアップ不要ですぐに開発・テストを開始できます。
- **`GH-900-Q003`**: Organization（組織アカウント）は複数のメンバーが共有してリポジトリを所有・管理するためのアカウントであり、Team 単位での細かな権限設定やセキュリティポリシーの適用が可能です。
- **`GH-900-Q004`**: GitHub Flow では、常にデプロイ可能な状態を保つ main ブランチから作業用ブランチを作成し、コミット後に Pull Request を開いてレビューとテスト・デプロイ確認を行ったうえで main へマージします。

### リポジトリ・ブランチ・PR操作 {#domain-1}
- **`GH-900-Q005`**: 書き込み権限のないリポジトリへ貢献する場合は、まずリポジトリを自分のアカウントへ Fork（複製）し、Fork 先でブランチ作成とコミットを行ったうえで元のリポジトリ（upstream）に向けて Pull Request を作成します。
- **`GH-900-Q006`**: Squash and merge を使用すると、Pull Request に含まれる複数のコミットを 1 つのコミットに集約してベースブランチへ追加できるため、main ブランチの履歴をすっきり保つことができます。
- **`GH-900-Q007`**: Draft Pull Request（ドラフト PR）として作成すると、コードの閲覧やコメントによる早期フィードバックを受けながら、Ready for review に変更するまでマージをブロックできます。
- **`GH-900-Q008`**: CODEOWNERS ファイルにディレクトリやファイルパターンと担当のユーザー・チームを定義しておくと、該当パスを変更する Pull Request が開かれた際に自動でレビューがリクエストされます。

### コラボレーション（Issues/Projects/Discussions） {#domain-2}
- **`GH-900-Q009`**: GitHub Discussions は、具体的な作業アイテム（Issue）として切り出す前のアイデア議論、コミュニティ Q&A、アナウンスメントなどを行うための対話専用スペースです。
- **`GH-900-Q010`**: Pull Request の説明文やコミットメッセージに `Fixes #42`、`Closes #42`、`Resolves #42` などのクロージングキーワードを記載すると、PR がデフォルトブランチへマージされた際に該当 Issue が自動的にクローズされます。
- **`GH-900-Q011`**: GitHub Projects は複数リポジトリの Issue や Pull Request を横断的に取り込み、カスタムフィールドの追加やテーブル・ボード・ロードマップ形式の複数ビュー、組み込み自動化ワークフローによって計画と進捗を管理できます。

### GitHub Actions・セキュリティ・管理基礎 {#domain-3}
- **`GH-900-Q012`**: GitHub Actions のワークフロー定義 YAML ファイルはリポジトリ内の `.github/workflows/` ディレクトリに配置し、`on:` キーで `pull_request` や `push` などの実行トリガーを指定します。
- **`GH-900-Q013`**: Secret scanning の Push protection を有効にすると、サポート対象のトークンや API キーが含まれたコミットがプッシュされた際にリポジトリへ保存される前に自動ブロックし、漏洩を未然に防ぎます。
- **`GH-900-Q014`**: Dependabot alerts は依存関係に既知の脆弱性が発見された際に警告を発し、Dependabot security updates を併せて有効化することで脆弱性を解消するバージョンへの更新 Pull Request を自動生成できます。
- **`GH-900-Q015`**: Triage ロールは、ソースコードへの書き込み（プッシュやマージ）権限を持たないまま、Issue や Pull Request のラベル管理・クローズ・再オープン・アサインなどのトリアージ業務を行えるロールです。
