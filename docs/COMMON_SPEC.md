# Xcode Common Specs - macOS 業務アプリケーション運用規約

## 位置付け `{@common_spec:s-h001}`

* 汎用の Swift / SwiftUI 開発規約の正本は [`SPECS.md`](./SPECS.md) です。
* 本ドキュメントは、**macOS 向け業務アプリケーション** (複数プロセス、共有ストア、メニュー付きデスクトップ UI) について、S2J ファミリーで共通化する契約を定めます。
* 個別リポジトリの `SPEC.md` と衝突する場合は **個別 `SPEC.md` が優先** します。本書は CozyBrew、CLI Manager など横断デフォルトです。

---

## 1. App Group を付与する場合 `{@common_spec:s1}`

### 1.1. いつ App Group が必要か `{@common_spec:s1-1}`

次の **いずれか** に該当するとき、Entitlements の `com.apple.security.application-groups` を検討し、**通常は必須** とします。

| 条件 | 例 (S2J) |
| --- | --- |
| **複数アプリケーションが同一の永続データを読み書きする** | CozyBrew と CLI Manager が `maintenance-snapshot.json` / `user-state.json` を共有 (`group.com.s2j.maintenance`) |
| **コンテナ外の単一ユーザーディレクトリでは、製品横断のパスが保証できない** | App Group 未設定時の `Application Support/<bundleId>/` フォールバックは **製品ごとにパスが分かれる** |
| **同時実行される複数 UI が、同じファイルに merge / acknowledge する** | Maintenance Store の軸スライス更新 |

App Group **だけ** では重複プロセスは防げません。§2と **セット** で設計してください。

### 1.2. 不要になりやすいケース `{@common_spec:s1-2}`

* 単体アプリケーションで、データがサンドボックス内の **自 bundleId 専用** コンテナだけで完結する。
* 共有は **読取専用の配布物** (バンドル内 JSON) のみで、実行時 merge がない。
* CLI / ダイアログのみのユーティリティで、メニューアプリケーションとして常駐しない。

### 1.3. 実装チェックリスト `{@common_spec:s1-3}`

* Apple Developer で App Group ID を作成し、**各 App ID** の Capability で有効化する。
* **正本:** `project.yml` の `entitlements.properties` (または同等) → `xcodegen generate` で `*.entitlements` に同期。
* XcodeGen の Build Settings 全体・推奨設定ダイアログ対策: [`PROJECT_YML.md`](./PROJECT_YML.md)。
* ランタイムで App Group 未使用時は **UI 警告** (フォールバックパスを明示) とする。
* 検証スクリプト例: 各リポジトリの `scripts/verify-maintenance-app-group.sh`。

---

## 2. 重複起動の抑制 (単一プロセス) `{@common_spec:s2}`

業務アプリケーションでは、共有ストア、長時間操作、グローバル状態の競合を避けるため **プロセスは1つ** を原則とします。

### 2.1. 二段構え (推奨) `{@common_spec:s2-1}`

1. **`Info.plist`:** `LSMultipleInstancesProhibited` = `true`  
   2回目の起動要求は、多くの場合 **既存インスタンスの前面化** に委譲されます。
2. **`AppDelegate.applicationWillFinishLaunching`:** `NSRunningApplication.runningApplications(withBundleIdentifier:)` で **自分以外** がいれば、そのインスタンスを `activate` して `NSApp.terminate(nil)` する (`open -n` 等の保険)。

参照実装: 各 App ターゲットの `SingleInstanceLaunchGuard.swift`。

### 2.2. ソース契約の自動検証 `{@common_spec:s2-2}`

* 各リポジトリに `scripts/verify-single-instance-policy.sh` を置き、`npm run lint:single-instance-policy` (または `lint:swift` に統合) で次を確認する。
  * `Info.plist` / `project.yml` の `LSMultipleInstancesProhibited`
  * `applicationWillFinishLaunching` とガード呼び出し
  * メインシーンが `WindowGroup` ではなく単一 `Window`
  * `CommandGroup(replacing: .newItem)` で新規ウィンドウメニューを無効化

### 2.3. 手動受け入れ `{@common_spec:s2-3}`

| 手順 | 期待結果 |
| --- | --- |
| アプリケーション起動中に Finder から再度 `.app` を開く | プロセス数が増えず、既存ウィンドウが前面に出る |
| `open -n -a "<AppName>.app"` (強制新規) | 2プロセス目は即終了するか、前面化のみで増えない |

---

## 3. 単一メインウィンドウ `{@common_spec:s3}`

* SwiftUI の **メインシーン** は `WindowGroup` ではなく **`Window(..., id: "main-window")`** とし、メイン UI を1枚に限定する。
* **About**、**Settings**、`openWindow(id:)` 用の補助 `Window` は別シーンとしてよい。
* メニューバーの **New / 新規ウィンドウ** は `CommandGroup(replacing: .newItem) {}` で無効化する (macOS v15以降向け業務アプリケーションの一般的パターン)。

---

## 4. メイン Workspace shell (二段ナビ) `{@common_spec:s4}`

S2J CLI Manager (npm / Composer Workspace) と S2J Cozy Brew は、**同じコーディング上のフレームワーク** でメインウィンドウを組み立てます。製品固有の Pane やツールバー差分は各リポジトリに置き、**ファイル名と責務分割** をそろえます。

| 層 | 責務 | CLI Manager | Cozy Brew |
| --- | --- | --- | --- |
| ルート | 製品全体のシート、アラート、初回起動 | `RootShellView` (エコシステムタブ) | `MainWindowView` |
| シェル | `NavigationSplitView` + 詳細ペイン枠 | `MainWorkspaceShell` | `MainWorkspaceShell` |
| 契約 | サイドバー選択 → Pane 切替 | `EcosystemWorkspaceProviding` / `GlobalEcosystemWorkspaceProvider` | `BrewWorkspaceProvider` |
| 詳細 | 検索バー + Pane 領域 | `workspaceDetail` (`MainWorkspaceShell` 内) | `BrewWorkspaceDetail` |
| 共有 UI | 検索バー・カタログページバー | `WorkspaceSharedUI` | `WorkspaceSharedUI` |
| サイドバー | S2J Source List 橋渡し | `CLIManagerSourceListSidebar` | `CozyBrewSourceListSidebar` |

* **設計ガイド (導入判断、プロトコル、ペイン種別):** [`WORKSPACE_SHELL.md`](./WORKSPACE_SHELL.md)。
* **製品固有 (セクション一覧、Adapter、ロードマップ):** CLI Manager [workspace_shell_spec.md](https://github.com/stein2nd/s2j-cli-manager/blob/main/docs/workspace_shell_spec.md)、Cozy Brew [workspace_shell_spec.md](https://github.com/stein2nd/s2j-cozy-brew/blob/main/docs/workspace_shell_spec.md)。
* 検索文字列の Pane 伝播は `EnvironmentValues.workspaceSearchText` (`WorkspaceSearchEnvironment.swift`) を両製品で同名にそろえます。

---

## 5. 関連ドキュメント `{@common_spec:s5}`

| ドキュメント | 内容 |
| --- | --- |
| [`WORKSPACE_SHELL.md`](./WORKSPACE_SHELL.md) | メイン Workspace shell (二段ナビ、Provider、ペイン種別) |
| [`SPECS.md`](./SPECS.md) | FOP、MVU、技術スタック、CI |
| [`CICD.md`](./CICD.md) | ワークフロー |
| 各アプリケーション `docs/apple-developer-app-group-setup.md` | App Group の Team / Portal 手順 (製品固有) |

---

## 改訂履歴 `{@common_spec:s-h013}`

| 日付 | 内容 |
| --- | --- |
| 2026-12-05 | §4–§5: `WORKSPACE_SHELL.md` へのリンク |
| 2026-12-04 | §4: メイン Workspace shell (CLI Manager / Cozy Brew 構造そろえ) |
| 2026-12-04 | 初版: App Group 要否、シングル・プロセス、単一メインウィンドウ (CozyBrew / CLI Manager 横断) |