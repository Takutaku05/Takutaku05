# GitHub Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Generator 風 README ＋ 毎日更新のヘビアニメーションでプロフィールを作り直す。

**Architecture:** `README.md` は外部画像サービス（capsule-render / readme-typing-svg / skillicons / github-readme-stats / shields.io）を参照する静的 Markdown＋HTML。ヘビは GitHub Actions（Platane/snk）が `output` ブランチに SVG を書き出し、README は raw URL で参照する。

**Tech Stack:** GitHub Flavored Markdown, GitHub Actions, Platane/snk v3

**Spec:** `docs/superpowers/specs/2026-11-28-profile-readme-design.md`

## Global Constraints

- ユーザー名 `Takutaku05`、バナー文字 `Takutaku`、説明 `Backend Engineer | Kindai Univ.`
- テーマ: stats 系は `theme=tokyonight&hide_border=true`、バナーは `color=0:7aa2f7,100:bb9af7`
- 内容は takutakus.com 公開済み情報のみ（成績・就活の軸・インターン件数・研究題材は書かない）
- `git push` と GitHub 上の変更（リポジトリ説明文）は、ユーザーの最終確認後に行う

## Review Focus

- ライトテーマで見る人: ヘビは `<picture>` で dark/light を出し分ける（Task 1 の出力名と Task 2 の参照名が一致すること）
- ワークフロー初回実行前: `output` ブランチが無くヘビ画像が 404 → 初回は手動実行（Task 4）
- 日本語を含むタイピング SVG: URL エンコード漏れで文字化け → Task 2 のプレビューで確認
- 外部サービスのエラー: 画像 URL が 200 でもエラー SVG を返す場合がある → Task 2 で本文に `Something went wrong` が無いことを確認
- スマホ幅: 2×2 のカードが縦積みになっても崩れない（`width` 指定のみで固定高さを使わない）

---

### Task 1: ヘビ生成ワークフロー

**Files:**
- Create: `.github/workflows/snake.yml`

**Interfaces:**
- Produces: `output` ブランチの `github-snake.svg`（ライト）と `github-snake-dark.svg`（ダーク）

- [ ] **Step 1: ワークフロー作成** — トリガーは `schedule: cron "0 0 * * *"`（毎日 09:00 JST）、`workflow_dispatch`、`push` to `main`。`permissions: contents: write`。手順は `Platane/snk/svg-only@v3`（`github_user_name: ${{ github.repository_owner }}`、`outputs:` に `dist/github-snake.svg` と `dist/github-snake-dark.svg?palette=github-dark`）→ `crazy-max/ghaction-github-pages@v4`（`target_branch: output`、`build_dir: dist`、`GITHUB_TOKEN`）。
- [ ] **Step 2: 構文確認** — Run: `ruby -ryaml -e 'y=YAML.load_file(".github/workflows/snake.yml"); p y["jobs"].keys'` Expected: ジョブ名の配列が出てエラーなし。
- [ ] **Step 3: Commit** — `git add .github && git commit -m "Add snake contribution workflow"`

### Task 2: README 書き換え

**Files:**
- Modify: `README.md`（全置換）

**Interfaces:**
- Consumes: Task 1 の `https://raw.githubusercontent.com/Takutaku05/Takutaku05/output/github-snake{,-dark}.svg`

- [ ] **Step 1: README 作成** — セクション順と文言は spec「決定した構成」1〜8 の通り。Featured の順番は quiz-studio, ドパ民.com（`username=gmo-internship-2026-teamb&repo=dopamin-com`）, fund-tracker, smbc-card-recorder。pin は `description_lines_count=2`、`width="400"`、各カードはリポジトリへのリンクで包む。stats 系は `disable_animations` なし（本番は動いてよい）。
- [ ] **Step 2: 外部画像の確認** — README 内の全 `src=` URL（ヘビ以外）を curl し、全部 200 かつ本文に `Something went wrong` が無いこと。
- [ ] **Step 3: 見た目の確認** — scratchpad に github-markdown-css（dark/light 両方）で包んだ HTML を作り、Chrome headless でスクショ。崩れ・文字化けが無いこと。ユーザーに Chrome で開いて見せる。
- [ ] **Step 4: Commit** — `git add README.md && git commit -m "Rewrite profile README"`

### Task 3: fund-tracker の説明文設定（ユーザー確認後）

- [ ] **Step 1:** `gh repo edit Takutaku05/fund-tracker --description "NISA で保有する投資信託の基準価額を取得し、推移や下落率を確認できる個人向けツール"`
- [ ] **Step 2:** `gh repo view Takutaku05/fund-tracker --json description` Expected: 上の文言

### Task 4: 公開と初回実行（ユーザー確認後）

- [ ] **Step 1:** `git push origin main`
- [ ] **Step 2:** `gh run list --workflow snake.yml -L 1` で push トリガーの実行が `success` になるまで待つ（失敗時は `gh run view --log-failed`）
- [ ] **Step 3:** `curl -s -o /dev/null -w "%{http_code}" https://raw.githubusercontent.com/Takutaku05/Takutaku05/output/github-snake-dark.svg` Expected: `200`
- [ ] **Step 4:** https://github.com/Takutaku05 を開いて表示確認をユーザーに依頼
