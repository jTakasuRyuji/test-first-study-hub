# Claude Certified Associate - Foundations (CCAO-F) 学習ガイド（2026年12月7日改定対応）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/ai/claude-ccao/practice-exam.html)  
> 📘 **公式試験ページ**: [Claude Certification Program by Anthropic (Pearson VUE)](https://www.pearsonvue.com/us/en/anthropic.html)  
> 🎓 **推奨無料コース**: [Anthropic Academy](https://www.anthropic.com/)（*AI Fluency: Framework & Foundations* / *Claude 101*）

---

## 1. 試験概要（2026年12月7日発効 v1.1 最新版）

2026年12月7日より、CCAO-F はシラバスが改定されました（ガイド表記: *"For exams from Dec 7"*）。

| 項目 | 2026年12月6日まで | **2026年12月7日以降（現行）** |
|---|---|---|
| **問題数** | 60問 | **70問**（採点対象 60問 ＋ 未採点 10問） |
| **試験時間** | 120分（約2分/問） | **120分**（約1分43秒/問） |
| **合格ライン** | 720 / 1,000（スケールスコア） | **720 / 1,000**（変更なし） |
| **受験料** | US$99 | **US$99** |
| **出題形式** | 選択式（単一・複数） | **実務シナリオベース選択式**（単一・複数） |
| **有効期限** | 12ヶ月 | **12ヶ月** |

> [!IMPORTANT]
> **スピードとシナリオ読解がカギ**: 時間は120分のまま問題数が70問に増えたため、1問あたり **1分43秒** ペースで処理する必要があります。未採点問題（10問）は区別できないため、全問に全力で解答します。

---

## 2. 出題ドメインと配分比率（7ドメイン → 6ドメインへ統合）

旧「Troubleshooting and Optimization (10%)」が独立ドメインから外れ、ドメイン1（プロンプト診断・改善）やドメイン5（設定のライフサイクル・劣化対策）へ統合されました。

| 新ドメイン（12月7日〜） | 配分 | 主な重点テーマ・新出トピック |
|---|---:|---|
| **1. Task Definition and Prompting** | **15%** | XMLタグ構造化、Few-shot、プロンプトチェーン、プロンプト診断と反復改善 |
| **2. Output Evaluation and Quality Control** | **20%** | **最大配分**。数値・引用・出典のファクトチェック、ハルシネーション検出・抑制 |
| **3. Capability, Model, and Context Selection** | **15%** | モデルティア（Haiku/Sonnet/Opus）＋ **Model Effort Levels**、**Analysis（コード実行計算）**、コンテキスト管理 |
| **4. Workflow Design and Integration** | **18%** | **Connectors**（Drive/Gmail/Calendar連携）、**Skills**（再利用可能な手順）、MCP、Human-in-the-Loop |
| **5. Configuration and Knowledge Management** | **15%** | Projects（指示・ナレッジの鮮度管理・顧客分離）、**Memory 管理 & Incognito チャット** |
| **6. Responsible Use, Data Protection, and Governance** | **17%** | アップロード前の PII 削除・マスキング、**AI Fluency Framework（4つのD）**、間接プロンプトインジェクション防御 |

---

## 3. 12月7日改定で新たに押さえるべき重要アップデート

最新の試験ガイドで明示的に名前が挙がっているトピックです。

1. **Skills（スキル）**
   - タスクに応じて Claude が読み込む「再利用可能な指示・手順・規約パッケージ」。Project やチーム内で品質を標準化する際に選択します。
2. **Connectors（コネクタ）**
   - Google Drive、Gmail、Google カレンダー等の外部ワークプレイスデータソースと Claude を直接連携させる機能。
3. **Analysis（コード実行による正確な計算）**
   - LLM の暗算に頼らず、ファイルに対してコードを実行して正確な集計・数値計算を行う機能。「正確な数値算出」が求められるシナリオで選びます。
4. **Memory（メモリ）と Incognito（シークレット）チャット**
   - Claude が記憶しているユーザー情報の**確認・編集・削除**ができる点、および記憶に保存したくない機密相談や一時作業には **Incognito チャット** を使う判断が問われます。
5. **Model Effort Levels（モデル推論レベル）**
   - モデルサイズ（Haiku / Sonnet / Opus）だけでなく、「回答前にどれだけ深く推論するか（Effort level / Extended Thinking）」を調整する考え方。
6. **AI Fluency Framework（4つのD）**
   - Anthropic が提唱する AI 協働の4原則：**Delegation**（委任の設計）・**Description**（明確な指示）・**Discernment**（出力の目利き・検証）・**Diligence**（責任ある運用・ガバナンス）。
7. **実務トラブルシューティング（新サンプル問題の傾向）**
   - 「顧客向けブリーフの数値・引用・出典をどう検証するか」「古い価格表や別顧客の規約が混ざった Project をどう直すか」「HRデータセットをアップロードする前に個人情報をどう除去するか」といった**現場の障害・制約への対処**が問われます。

---

## 4. 試験直前ハンズオン・チェックリスト

新ガイドの推奨実践項目です。受験前に一度手を動かしておくとシナリオ問題が一気に解きやすくなります。

- [ ] **Project ＋ Skill の構築**: Project Instructions とナレッジファイルを設定し、再利用可能な Skill を組み合わせる（古い資料・別顧客データの混入を防ぐ運用も確認）。
- [ ] **Connector の接続**: Drive / Gmail / Calendar などのデータソースを1つ接続し、権限と参照範囲を確認する。
- [ ] **ファクトチェック演習**: 出力内のすべての数値・引用元・引用文を一次ソースと突合する。
- [ ] **Memory の管理**: 設定画面から保存済み Memory を確認・削除し、Incognito チャットとの使い分けを把握する。

---

## 5. CBT収録問題（`CL-CCAO-Q001`〜`Q015`）との対応ポイント

### ドメイン1〜3: モデル・プロンプト・コンテキスト管理 {#domain-0} {#domain-1}
- **`CL-CCAO-Q001`**: 大量の定型分類・抽出を低レイテンシ・低コストで処理する用途には **Claude Haiku** が最適。
- **`CL-CCAO-Q002`**: 会話が長大化してコンテキストウィンドウが圧迫されたら、新しいチャットへ切り替えて要約と必要情報のみを引き継ぐ。
- **`CL-CCAO-Q003`**: コンテキストウィンドウは「入力トークン（指示・履歴・添付）＋出力トークン」の合計領域。
- **`CL-CCAO-Q004`**: Extended Thinking（高 Effort）は、複数制約やトレードオフを整理する複雑な分析・計画検証で効果を発揮。
- **`CL-CCAO-Q005`**: `<instructions>` や `<contract>` 等の **XMLタグ** で指示と参照データの境界を明確化する。
- **`CL-CCAO-Q006`**: 書式・文体の安定再現には **Few-shot プロンプティング**（`<example>` タグ併用）が有効。
- **`CL-CCAO-Q007`**: **Claude Projects** は専用指示とナレッジファイルを一元管理し、配下の複数チャットで共有する機能（顧客・案件ごとの分離と鮮度管理が重要）。
- **`CL-CCAO-Q008`**: **Artifacts** はドキュメント・コード・Mermaid図・HTML/React を専用パネルでリアルタイムプレビュー＆バージョン管理する機能。

### ドメイン4〜5: ワークフロー・Connectors・Skills・協働 {#domain-2}
- **`CL-CCAO-Q009`**: 複雑な業務は論理的ステップに分割し、各段階を検証して次へ渡す**プロンプトチェーン**で品質を高める。
- **`CL-CCAO-Q010`**: **MCP（Model Context Protocol）** と公式 **Connectors** で外部ツール・データソースと標準接続する。
- **`CL-CCAO-Q011`**: **Claude Skills** で再現性の高い業務手順・スタイル規約をパッケージ化し、チームで一貫した品質を保つ。
- **`CL-CCAO-Q012`**: 金額提示や対外発信など高リスク操作は、最終実行前に人間が承認する **Human-in-the-Loop** 設計が必須。

### ドメイン6: 品質検証・安全性・ガバナンス {#domain-3}
- **`CL-CCAO-Q013`**: ハルシネーション対策の基本は「根拠箇所の引用」＋「記載がない場合は『不明』と答える許可」。
- **`CL-CCAO-Q014`**: 商用プラン（Claude for Work / API）はデフォルトで学習に使われないが、アップロード前の **PII（個人情報）削除・マスキング** が重要。
- **`CL-CCAO-Q015`**: 外部テキストの**間接的プロンプトインジェクション**対策には、XMLタグでのデータ隔離・最小権限・重要操作の人間承認の多層防御が不可欠。
