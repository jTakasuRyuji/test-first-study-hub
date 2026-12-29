# CompTIA A+ (220-1201 / 220-1202 Core 1+2) 学習ガイド（Test-First Starter）

> 🌐 **CBT模擬試験を開始する**: [practice-exam.html](https://jtakasuryuji.github.io/test-first-study-hub/exams/comptia/a-plus/practice-exam.html)  
> 📘 **公式試験ページ**: [CompTIA A+ (220-1201 / 220-1202 Core 1+2)](https://www.comptia.org/ja-jp/certifications/a/)

## 出題分野とポイント（2026年12月時点カットオフ）

### モバイル・ハードウェア＆ネットワーク基礎 (Core 1) {#domain-0}
- **`CT-AP-Q001`**: USB-C（Thunderbolt 4 を含む）は、USB Power Delivery（USB-PD）による高出力給電と DisplayPort Alt Mode による高解像度映像出力、さらに高速データ通信（有線 LAN アダプタ経由など）を 1 本のケーブルで同時に実現できます。
- **`CT-AP-Q002`**: SSH（Secure Shell）は TCP 22 番ポートを使用し、Linux サーバーなどへのコマンドライン操作を暗号化して安全に行うプロトコルです。
- **`CT-AP-Q003`**: PoE（Power over Ethernet：IEEE 802.3af / 802.3at / 802.3bt）は、ツイストペア LAN ケーブルを介してネットワーク通信と直流電力供給を同時に行う標準規格です。
- **`CT-AP-Q004`**: RAID 1（ミラーリング）は最小 2 台のドライブで構成でき、同じデータを 2 台に同時書き込みするため、1 台が故障しても業務を継続できます。

### 仮想化・クラウド＆ハードウェアトラブルシュート (Core 1) {#domain-1}
- **`CT-AP-Q005`**: Type 2（ホスト型）ハイパーバイザは、Windows や macOS などの既存ホスト OS 上にアプリケーションとしてインストールし、その上でゲスト VM を実行する仕組みです（例：VirtualBox、VMware Workstation など）。
- **`CT-AP-Q006`**: SaaS（Software as a Service）は、クラウド事業者がインフラ・OS・ミドルウェア・アプリケーションまでを一貫して管理し、利用者がブラウザ等から完成したソフトウェアを利用するモデルです（例：Microsoft 365、Google Workspace）。
- **`CT-AP-Q007`**: POST（Power-On Self-Test）時に画面出力がなくビープ音（ビープコード）が鳴る場合、ハードウェア初期化段階での異常を示します。
- **`CT-AP-Q008`**: `169.254.0.0/16`（`169.254.0.1`〜`169.254.255.254`）は APIPA（Automatic Private IP Addressing）のアドレス範囲です。

### OS管理（Windows/Linux/macOS）＆ソフトウェアトラブルシュート (Core 2) {#domain-2}
- **`CT-AP-Q009`**: `sfc /scannow`（System File Checker）は、Windows の保護されたシステムファイルの整合性をスキャンし、破損したファイルをキャッシュされた正常なコピーで修復する標準コマンドです。
- **`CT-AP-Q010`**: Linux でファイルやディレクトリのパーミッションを変更するコマンドは `chmod` です。
- **`CT-AP-Q011`**: FileVault は macOS に標準搭載されたフルディスク暗号化機能で、端末の紛失・盗難時に起動ディスク内のデータへ不正アクセスされるリスクを防ぎます（Windows の BitLocker に相当）。
- **`CT-AP-Q012`**: セーフモード（Safe Mode）は、Windows を起動するために最低限必要な基本ファイルと標準ドライバのみを読み込んで起動する診断用モードです。

### セキュリティ基礎＆運用手順 (Core 2) {#domain-3}
- **`CT-AP-Q013`**: マルウェア（特にランサムウェアやワーム）感染が疑われる場合、他の PC や共有ファイルサーバーへ被害が拡大（ラテラルムーブメント）するのを防ぐため、最優先で感染端末をネットワークから隔離（quarantine）します。
- **`CT-AP-Q014`**: スピアフィッシング（Spear Phishing）は、不特定多数ではなく特定の個人・部署・企業（特に役員や経理担当など）を事前に調査し、本物そっくりの文面で騙す標的型フィッシング攻撃です。
- **`CT-AP-Q015`**: ESD（Electrostatic Discharge：静電気放電）対策の基本は、静電気防止リストストラップや ESD マットを使用し、作業者と PC の未塗装金属シャーシ（または接地箇所）の電位を等しく保つことです。
