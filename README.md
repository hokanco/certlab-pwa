# CertLab — 認定資格 学習ダッシュボード（PWA）

Google Cloud 認定資格（全14資格・Credly公式バッジ・Professionalゴールド特別デザイン）の座学・一問一答・模試・フラッシュカードをオフラインで学べるPWAです。

## 公開URL（GitHub Pages）
- https://hokanco.github.io/certlab-pwa/

## 主な機能
- **全14 Google Cloud 認定資格** を収録（Professional Agentic Architect は全7章の座学ガイド＋公式サンプル模試20問を含む36問）
- **オフライン対応 PWA**: `manifest.webmanifest` / `sw.js` / PNGアイコン一式を同梱
- **ローカル保存**: 回答履歴・正答率・ブックマーク・座学読了・模試履歴は `localStorage`、GeminiNOTE マンガPDFは `IndexedDB` に自動保存
- **JSONインポート / エクスポート**: 問題データの追加・更新・バックアップに対応
