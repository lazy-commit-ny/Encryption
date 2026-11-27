# Encryption (KAGEROU-256)

既製の暗号ライブラリや Web Crypto API を使わず、JavaScript のビット演算のみで一から実装したブラウザ完結型の暗号化・復号ツールです。

## 🔗 リンク
- **公開サイト（デモ）**: https://lazy-commit-ny.github.io/Encryption/
- **GitHub リポジトリ**: https://github.com/lazy-commit-ny/Encryption
- **運営ブログ**: https://iphoneapple.hatenablog.com/

## 特徴
- ブラウザ上ですべて処理が完結（入力内容は外部に送信されません）
- 独自の24ラウンド ARX + 非線形乗算パーミュテーション
- 改ざん検知用の 256-bit 認証タグ（MAC）付き

## 注意事項
- 本ツールは学習・実験目的で作成された独自暗号アルゴリズムを使用しています。
- 開発の一部には生成AIを活用しています。
