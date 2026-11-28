# GitHub Profile README 設計（小規模変更）

## 目的
開発仲間向けの名刺。何を作っている人か一目でわかり、見ていて少し楽しいプロフィールにする。

- やること: GitHub Profile README Generator 風の構成 ＋ 自動更新の動くパーツ
- やらないこと: 経歴・職歴の羅列、情報の詰め込み
- 失敗の条件: 表示が崩れる／非公開情報が載る

## 制約
- 内容はポートフォリオ（takutakus.com）で公開済みの情報のみ。就活フォルダの非公開情報（成績、就活の軸、インターンの件数・社内詳細、研究題材）は載せない。
- Stats カード・バナー・タイピング SVG は外部の無料サービス依存。落ちても README 自体は壊れない。

## Approaches
- A. Generator 定番構成（静的 Markdown のみ）: 手間ゼロだがありがち。
- **B. A ＋ 自動更新パーツ（採用）**: ヘビ（Platane/snk）を GitHub Actions で毎日生成。遊びがあり、手間はほぼ増えない。
- C. ターミナル風の自作 SVG: 個性は最大だが手間が大きく、Generator 風から外れる。

## 決定した構成（上から）
1. 波形バナー（capsule-render）: `Takutaku` / `Backend Engineer | Kindai Univ.`、tokyonight 系グラデーション
2. タイピング SVG: 「使う人の手間を、信頼できる仕組みで減らす。」/ "Reduce friction with dependable systems." / "Backend / Web Engineering / AI-assisted Dev"
3. About（箇条書き）: 近大 情報学部（電子商取引研究室）・大阪/名古屋、スマレジ長期インターン（決済サービスのバックエンド）、GMO Internet Internship in kitaQ 2026 優勝（ドパ民.com バックエンド担当）、ローカル LLM・マルチエージェント AI を探究中、自分の手間を減らすツール作りが好き
4. Tech Stack（skillicons）: ts, php, python, react, nextjs, fastapi / mysql, postgres, docker, vitest, githubactions, vercel, cloudflare
5. Featured（pin カード、`description_lines_count=2` で高さ統一、2×2）: quiz-studio, ドパ民.com（gmo-internship-2026-teamb/dopamin-com）, fund-tracker, smbc-card-recorder
6. GitHub Stats ＋ Top Languages（tokyonight）
7. Contributions のヘビ（自分の草から生成、`<picture>` でダーク/ライト切り替え）
8. Links: Portfolio（takutakus.com）、X（@tktk_05_it）

## ファイル
- `README.md`（全面書き換え）
- `.github/workflows/snake.yml`: Platane/snk で毎日1回＋手動実行、`output` ブランチへ出力

## その他
- fund-tracker のリポジトリ説明文をポートフォリオの文言で設定する（本人了承済み）。

## 実装者に任せる点
- 細かい文言・絵文字、バッジの色、配置の微調整
