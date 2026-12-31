# Google Play ストア公開 TODO（PWABuilder / TWA）

## リポジトリ側の事前準備（完了済み）
- [x] `icons/icon-192.png`（192×192）および `icons/icon-512.png`（512×512）の生成
- [x] `manifest.webmanifest` への PNG アイコン登録
- [x] `sw.js`（Service Worker）の設置
- [x] `.nojekyll` の設置（`.well-known/` が GitHub Pages で無視されないようにするため）
- [x] `privacy.html`（プライバシーポリシーページ）の作成
  - URL: `https://jtakasuryuji.github.io/test-first-study-hub/privacy.html`

---

## ユーザー側で実施する手順
1. **PWABuilder でパッケージ化（約10分）**
   - [PWABuilder](https://www.pwabuilder.com/) で `https://jtakasuryuji.github.io/test-first-study-hub/` を診断
   - 「Package for stores」→「Android」→ パッケージID（例: `io.github.jtakasuryuji.testfirststudyhub`）を設定して ZIP をダウンロード
   - `app-release-bundle.aab` と `signing.keystore`（パスワード含む）を確認し、`signing.keystore` は安全な場所へバックアップ
2. **Digital Asset Links の配置（約5分）**
   - ZIP 内の `assetlinks.json` を本リポジトリの `.well-known/assetlinks.json` に配置して `git push`
   - `https://jtakasuryuji.github.io/test-first-study-hub/.well-known/assetlinks.json` で JSON が表示されることを確認
3. **Google Play Console でアプリ作成・ストア情報登録・提出**
   - デベロッパー登録（初回 $25）→ アプリ作成
   - アプリアイコン（`icons/icon-512.png` をそのまま使用可）、フィーチャーグラフィック（1024×500）、スクリーンショット（2枚以上）、プライバシーポリシー URL（`https://jtakasuryuji.github.io/test-first-study-hub/privacy.html`）を登録
   - `app-release-bundle.aab` をアップロードして審査に提出
   - ※個人アカウントの場合は「12人以上のテスターによる14日間のクローズドテスト」要件に注意
