# 岩崎葉子 ポートフォリオ

名刺のQRコードのリンク先として使う、実績が分かる1ページの静的サイトです。右上のボタンで日本語と英語を切り替えられます。

## 構成

- 本文は `index.html`（CSSはインライン、表示切り替え用のJavaScriptあり）
- ファビコンは `icon.svg`
- ホーム画面用アイコンは `api/apple-touch-icon.js` がPNGを返します
- アクセス計測は `index.html` 末尾の Vercel Web Analytics スクリプト（`/_vercel/insights/script.js`）で行います。Vercel のプロジェクトで Web Analytics を有効にしておく必要があります
- ビルド不要。Vercelでは Framework Preset を「Other」にして公開できます
- 内容の更新は `index.html` を直接編集してください。日本語を変えたら、同じファイル内の英訳（`EN`）も合わせて更新します
- 選んだ言語はブラウザに保存され、次回も同じ言語で開きます

## 経緯

以前は Next.js 13 + Mantine + microCMS 構成でしたが、ライブラリの更新が追いつかず停止していたため、2026年12月に静的ページへ作り直しました。ブログ機能とmicroCMS連携は外しています。
