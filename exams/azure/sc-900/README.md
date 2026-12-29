# Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/azure/sc-900/practice-exam.html)  
> 📘 **公式試験ページ**: [Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900)](https://learn.microsoft.com/ja-jp/credentials/certifications/security-compliance-and-identity-fundamentals/)

## 出題分野とポイント（2026年12月時点カットオフ）

### セキュリティ・コンプライアンス・ID の概念（ゼロトラスト/責任共有） (20%) {#domain-0}
- **`SC-900-Q001`**: ゼロトラストの3つの基本原則は「明示的に検証する」「最小特権アクセスを使用する」「侵害を想定する」です。
- **`SC-900-Q002`**: 責任共有モデルでは、クラウドモデル（IaaS/PaaS/SaaS）に関わらず「情報とデータ」「デバイス（エンドポイント）」「アカウントと ID」は常に顧客の責任範囲です。
- **`SC-900-Q003`**: 多層防御（Defense in Depth）は、物理・ID とアクセス・境界・ネットワーク・コンピューティング・アプリケーション・データという複数の独立した層にセキュリティ対策を重ねて配置する戦略です。

### Microsoft Entra の機能（Entra ID/MFA/条件付きアクセス/PIM） (25%) {#domain-1}
- **`SC-900-Q004`**: Microsoft Entra の条件付きアクセス（Conditional Access）は、ユーザー・場所・デバイス準拠状態・アプリケーション・リスクレベルなどのシグナルを集約し、設定した条件（If）に応じて「許可」「MFA を要求」「ブロック」などの決定（Then）をリアルタイムで強制するゼロトラストの中核ポリシーエンジンです。
- **`SC-900-Q005`**: Microsoft Entra Privileged Identity Management（PIM）は、特権ロールに対する Just-In-Time（JIT）および時間制限付きアクセス、承認ワークフロー、昇格時の MFA 要求、監査履歴の記録を提供する機能です。
- **`SC-900-Q006`**: Microsoft Entra ID がサポートする代表的なパスワードレス認証方式には、Windows Hello for Business、FIDO2 セキュリティキー、および Microsoft Authenticator のパスキー（または電話サインイン）があります。
- **`SC-900-Q007`**: Microsoft Entra ID Protection は、Microsoft の脅威インテリジェンスと機械学習を活用して「ユーザーリスク」と「サインインリスク」（匿名 IP、不可能な移動、漏洩資格情報など）を自動検出・分類し、リスクベースの条件付きアクセスと連携して MFA 要求やパスワード変更による自動修復を実行する機能です。

### Microsoft セキュリティソリューション（Defender XDR/Sentinel/Defender for Cloud） (30%) {#domain-2}
- **`SC-900-Q008`**: Microsoft Sentinel は、クラウドネイティブの SIEM（セキュリティ情報イベント管理）および SOAR（セキュリティオーケストレーション・自動応答）ソリューションです。
- **`SC-900-Q009`**: Microsoft Defender for Cloud は、Azure・AWS・Google Cloud およびオンプレミス（Azure Arc 経由）を対象に、CSPM（クラウドセキュリティ態勢管理：セキュアスコア、セキュリティ推奨事項、規制コンプライアンス評価）と CWPP（クラウドワークロード保護プラットフォーム：サーバー、コンテナ、SQL、ストレージ等の脅威保護）を提供する統合ソリューションです。
- **`SC-900-Q010`**: Microsoft Defender XDR は、Microsoft Defender for Endpoint、Defender for Office 365、Defender for Identity、Defender for Cloud Apps などのシグナルを統合し、複数ドメインにまたがる複雑な攻撃チェーンを単一のインシデントとして自動相関・可視化し、自動調査・修復（攻撃の中断を含む）を行う統合 XDR スイートです。
- **`SC-900-Q011`**: Azure DDoS Protection は、Azure 仮想ネットワーク上のパブリック IP リソースを大規模な分散型サービス拒否（DDoS）攻撃から保護するマネージドサービスです。

### Microsoft Purview コンプライアンスソリューション（秘密度ラベル/DLP/内部リスク管理） (25%) {#domain-3}
- **`SC-900-Q012`**: Microsoft Purview Information Protection の秘密度ラベル（Sensitivity labels）を使用すると、ドキュメントやメールに分類ラベルを付与し、暗号化・アクセス権限制御・透かし・ヘッダー/フッターなどの保護を適用できます。
- **`SC-900-Q013`**: Microsoft Purview データ損失防止（DLP）は、Exchange Online、SharePoint Online、OneDrive、Teams、さらにはエンドポイントデバイス上の機密情報（クレジットカード番号や個人情報など）を検出し、意図しない共有や外部持ち出しをブロックしたり、ユーザーにポリシーヒント（警告）を表示して教育したりする機能です。
- **`SC-900-Q014`**: Microsoft Purview 内部リスク管理（Insider Risk Management）は、人事システムからの退職予定シグナルや Microsoft 365／エンドポイント上のファイル操作シグナルを機械学習で相関分析し、退職者によるデータ持ち出しや機密データ漏洩などの内部脅威を早期に検出・調査できるソリューションです。
- **`SC-900-Q015`**: Microsoft Purview コンプライアンスマネージャー（Compliance Manager）は、GDPR や ISO 27001 などの規制・標準テンプレートに基づいて組織のコンプライアンス態勢を評価し、「コンプライアンススコア」として数値化する機能です。
