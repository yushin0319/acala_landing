# Acala Landing Page

サバイバルゲームフィールド「Acala」（奥能登）のランディングページ。ビルドツール無しの静的サイト。GitHub description: 「それっぽいLP」。

> 公開はしていない（GitHub Pages 無効）。ローカルで `index.html` を開いて確認する。

## スタック

- HTML / CSS / JavaScript（Vanilla、ビルドステップなし）
- jQuery / Slick Carousel（CDN から読み込み、SRI 付き）

## 既知の制約

- **お問い合わせフォームは動作しない**。`<form>` 要素が無く `action` も未設定で、`<input type="submit">` を押しても送信先が無い。表示のみのモックアップ

## 開発

ビルド不要。

```bash
start index.html          # Windows でそのまま開く

# もしくは簡易サーバー経由（CDN 読み込みがあるため要ネットワーク）
python -m http.server 8000
```

## CI

- PR レビュー: `.github/workflows/gemini-review.yml`
- CodeQL: `.github/workflows/codeql.yml`
- Dependabot patch/minor は `dependabot-automerge.yml` で auto-merge
