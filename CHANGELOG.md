# Xcode Common Specs - CHANGELOG

## unreleased

## 2.0.10 - 2026-12-05

### Added

* `docs/COMMON_SPEC.md` — macOS 業務アプリケーション運用規約 (App Group、シングルプロセス、単一メイン `Window`、Workspace shell §4の参照)
* `docs/PROJECT_YML.md` — XcodeGen 正本 (`project.yml` 構造、Configurations 切替時の「Update to recommended settings」対策)
* `docs/WORKSPACE_SHELL.md` — メイン Workspace shell 設計ガイド (導入判断、プロトコルと抽象クラスの対比、ペイン種別・フィルター規則)
* `scripts/apply-heading-tags.py` と `package.json` の `docs:heading-tags` (公開正本 Markdown の見出しに `{@<doc>:s...}` タグを付与)

### Changed

* `docs/SPECS.md` に上記別紙へのリンクを追加し、見出しタグと表記 (`iOS/iPadOS` など) を整備
* `docs/CICD.md` / `KMP_PORTABILITY.md` / `UX_VOCABULARY.md` / `UI_VIEWPORT.md` / `TEST_RESULTS.md` に見出しタグと用語の微修正
* `.textlintrc.json` を `base` プリセットと `preset-wp-docs-ja` に切り替え (Swift 用 prh は維持)
* `@s2j/docs-linter` を ^1.0.32から ^1.0.38に更新
* `package.json` のバージョンを v2.0.10に更新

## 2.0.9 - 2026-11-06

### Changed

* `docs/CICD.md` で GitHub Actions の Node.js v20非推奨 Annotations の原因 (アクション runtime と `node-version` の区別) を整理し、`actions/checkout` / `actions/setup-node` を `@v5`、Linux ジョブの `runs-on` を `ubuntu-24.04` 固定とする方針を追記
* `.github/workflows/docs-lint.yml` の `runs-on` を `ubuntu-24.04` に固定し、`actions/checkout` / `actions/setup-node` を `@v5` に更新

## 2.0.8 - 2026-11-06

### Changed

* `docs/CICD.md` の推奨ワークフロー例でドキュメント lint 用 Node.js を v24に指定し、非推奨 Annotations を避ける旨を追記
* `.github/workflows/docs-lint.yml` の `node-version` を `v20` から `v24` に更新

## 2.0.7 - 2026-11-05

### Changed

* `@s2j/docs-linter` を ^1.0.26から ^1.0.32に更新

## 2.0.6 - 2026-10-02

### Changed

* 非推奨の `npm.enableScriptExplorer` を削除し、`json.schemaDownload.enable` を有効にする
* `@s2j/docs-linter` を ^1.0.25から ^1.0.26に更新

## 2.0.5 - 2026-09-29

### Changed

* `@s2j/docs-linter` を ^1.0.23から ^1.0.25に更新
* `package.json` のバージョンを v2.0.5に更新

## 2.0.4 - 2026-08-31

### Changed

* `docs/SPECS.md` の適用範囲表の表記を整える (「1対1」「Windows 11互換」)
* `@s2j/docs-linter` を ^1.0.22から ^1.0.23に更新
* `package.json` のバージョンを v2.0.4に更新

## 2.0.3 - 2026-08-17

### Added

* `docs/KMP_PORTABILITY.md` — iOS/iPadOS の KMP 移植層 (許可 / 禁止)
* `docs/UX_VOCABULARY.md` — iOS 基準の UI 語彙
* `docs/UI_VIEWPORT.md` — Viewport Integrity (到達性・安定)
* `docs/TEST_RESULTS.md` — テスト結果のひな型
* `docs_mod/` — 仕様草案用ディレクトリ (`.gitkeep`)
* `README.md` に License / macOS / iOS/iPadOS / SwiftUI / Android / Jetpack Compose のバッジを追加

### Changed

* 共通仕様を FOP / MVU / Viewport Integrity に合わせて書き直し、公開正本を `docs/SPECS.md` と `docs/CICD.md` に改名
* 旧正本 `docs/COMMON_SPEC.md` と `docs/COMMON_SPEC_CICD.md` を `docs/archive/fop-mvu-viewport/` に freeze
* `README.md` の技術スタックと開発ルールを、公開正本に合わせて更新 (MVVM → MVU、プロトコル DI は I/O 境界に限定、ユニットテストは Swift Testing)
* `package.json` の `files` を `docs/SPECS.md` に変更し、`lint:docs` の対象を公開正本 `docs/*.md` と草案 `docs_mod/**/*.md` に分離 (archive を除外)
* `package.json` のバージョンを v2.0.3に更新

## 2.0.2 - 2026-08-13

### Added

* `package.json` に `allowScripts` を追加し、`@s2j/docs-linter` の install スクリプトを許可
* `.npmignore` を追加し、npm の gitignore-fallback 警告を回避

### Changed

* `@s2j/docs-linter` を v1.0.22に更新

## 2.0.1 - 2026-07-23

### Added

* `.npmrc` を追加
    * npm v12+ のデフォルト値 `allow-git=none` に対応するため `allow-git=all` を設定 (`@s2j/docs-linter` の GitHub 依存取得用)
    * `legacy-peer-deps=true` を設定

### Changed

* `@s2j/docs-linter` を ^1.0.18から ^1.0.21に更新

## 2.0.0 - 2026-06-11

### Changed

* ライセンスを GPL-2.0-or-later から GPL-3.0-or-later に更新 (破壊的変更)
    * `LICENSE` を GNU GPL v3の全文に差し替え
    * `README.md` のライセンス表記を GPL v3以降に更新
* `package.json` のバージョンを v2.0.0に更新
