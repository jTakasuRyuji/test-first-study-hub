# Microsoft 365 Copilot & Agent Administration Fundamentals (AB-900) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/azure/ab-900/practice-exam.html)  
> 📘 **公式試験ページ**: [Microsoft 365 Copilot & Agent Administration Fundamentals (AB-900)](https://learn.microsoft.com/ja-jp/credentials/certifications/exams/ab-900/)

## 出題分野とポイント（2026年12月時点カットオフ）

### Microsoft 365 コアサービス・管理センター・ID/ライセンス基礎 (35%) {#domain-0}
- **`AB-900-Q001`**: 共有メールボックス、ユーザー メールボックス、配布グループ、メールフロー ルールなどのメール関連オブジェクトを詳細に構成・管理する場所は Exchange 管理センターです。
- **`AB-900-Q002`**: Microsoft Entra 条件付きアクセス（Conditional Access）は、ユーザー・場所・デバイス準拠状態・サインイン リスクなどのシグナルを評価し、MFA の要求やアクセスブロックといった制御を自動適用する機能です。
- **`AB-900-Q003`**: Microsoft Entra Privileged Identity Management（PIM）は、特権ロールを常時有効にせず「資格あり（Eligible）」として管理し、必要時のみ MFA や承認を経て時間限定（Just-In-Time）で有効化することで最小特権の原則を実現します。
- **`AB-900-Q004`**: SharePoint の既定グループでは、サイト メンバー（Members）に編集権限が付与され、ドキュメント ライブラリやリストのアイテム追加・編集・削除を行えますが、サイト自体の権限や全体設定の変更はできません。
- **`AB-900-Q005`**: Microsoft Entra ID のグループベースのライセンス割り当てを使用すると、セキュリティ グループや Microsoft 365 グループにライセンスを紐づけるだけで、メンバーシップの変更に応じて自動的にライセンスの付与・削除が行われます。

### Microsoft 365 & Copilot のデータ保護・Purview ガバナンス・過剰共有対策 (35%) {#domain-1}
- **`AB-900-Q006`**: Microsoft 365 Copilot は Microsoft Graph を通じて、質問したユーザー自身が既にアクセス権を持つメール・チャット・ファイル・サイトのみをリアルタイムに参照して回答を生成します（既存権限を尊重します）。
- **`AB-900-Q007`**: Microsoft Purview 秘密度ラベルは、ドキュメントやメールに分類・暗号化・ウォーターマーク・アクセス制限を適用でき、Copilot は抽出権限（EXTRACT）のない暗号化ファイルの内容を参照せず、参照したファイルの中で最も高い秘密度ラベルを出力に継承します。
- **`AB-900-Q008`**: SharePoint のデータ アクセス ガバナンス（DAG）レポートを使うと、全社共有（EEEU）や共有リンクが多い過剰共有サイトを一覧で特定できます。
- **`AB-900-Q009`**: Microsoft Purview DSPM for AI（Data Security Posture Management for AI）は、Copilot や各種 AI アプリにおけるデータ利用・プロンプトの機密情報リスクを可視化し、過剰共有の評価や推奨保護ポリシーの適用を一元管理するための専用機能です。
- **`AB-900-Q010`**: Microsoft Purview データ損失防止（DLP）は、機密情報の種類や秘密度ラベルに基づき、不適切な共有・送信・AI プロンプトへの入力などをリアルタイムに検出してブロックや警告・アラート通知を行う機能です。

### Microsoft 365 Copilot とエージェントの基本管理・展開・利用状況監視 (30%) {#domain-2}
- **`AB-900-Q011`**: Microsoft 365 Copilot の月額ライセンスは、Word・Excel・PowerPoint・Outlook・Teams など Microsoft 365 アプリ全体で日常的に高頻度利用するユーザーに適しています。
- **`AB-900-Q012`**: Researcher（リサーチャー）は、社内データ（メール・会議・ファイルなど）と Web 情報を組み合わせ、複雑な多段階の推論を行って出典付きのリサーチレポートを作成する組み込みエージェントです。
- **`AB-900-Q013`**: Microsoft 365 管理センターの Copilot レポートおよび Copilot Analytics（Viva Insights 連携を含む）を使用すると、Copilot の準備状況、アプリ別のアクティブ利用状況、定着率、業務へのインパクトを包括的に監視・分析できます。
- **`AB-900-Q014`**: Microsoft 365 管理センターの「統合アプリ（エージェント）」セクションでは、組織向けに提出されたエージェントの審査・承認、展開可否の制御、および利用を許可する特定のユーザーやグループのアクセス範囲設定を一元的に管理できます。
- **`AB-900-Q015`**: Copilot およびエージェントの利用状況・展開管理・インベントリ・基本設定は Microsoft 365 管理センターで行い、Copilot Studio で作成されたカスタム エージェントの環境ガバナンス、キャパシティ・メッセージ消費、運用インサイト、ライフサイクル管理は Microsoft Power Platform 管理センターと連携して監視・管理します。
