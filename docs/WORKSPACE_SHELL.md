# Xcode Common Specs - macOS メイン Workspace shell

## 位置付け `{@workspace_shell:s-h001}`

* 本ドキュメントは、**macOS 向け SwiftUI 業務アプリケーション** で使う **二段ナビゲーション + 詳細ペイン** の設計ガイドです。
* 運用上の必須チェックリスト (単一ウィンドウ等) は [`COMMON_SPEC.md`](./COMMON_SPEC.md) §3–4。本書は **なぜ・いつ・どう抽象化するか** の正本です。
* 参照実装: [S2J CLI Manager](https://github.com/stein2nd/s2j-cli-manager) (複数エコシステムタブ)、[S2J Cozy Brew](https://github.com/stein2nd/s2j-cozy-brew) (単一 Homebrew 軸)。製品固有のセクション名、Adapter、ロードマップは各リポの `docs/workspace_shell_spec.md` を正本とします。
* 汎用 Swift 規約 ([`SPECS.md`](./SPECS.md) の FOP / GoF) と併読してください。**クラス継承で画面階層を作るパターンは採用しません。**

---

## 1. 二層モデル `{@workspace_shell:s1}`

| 層 | 責務 | エコシステム依存 |
| --- | --- | --- |
| **(1) ナビゲーションの状態機械** | どの軸 (タブ / モード) か、左サイドバーのどの項目か | シェル側は **非依存** (選択状態だけ持つ) |
| **(2) コンテンツ供給** | Warnings / Environment / Installed … の **中身** | **依存** — Provider が差し替える |

* **View:** `struct`。共通骨格は `MainWorkspaceShell` など **1ヵ所**。差分は Provider の `pane(for:)` が返す。
* **状態の正本:** 横断 (Maintenance バナー、Workspace ログ、busy) は `AppModel` 相当。画面契約には **`WorkspaceContext`** (読取 + コマンド入口) を渡す。
* **副作用:** 子プロセス、CLUI、ネットワークは **Adapter / UseCase** に閉じる。Provider は「選択時 refresh」「Pane 用データ」を orchestrate するだけにとどめる。

---

## 2. 導入を検討すべきケース `{@workspace_shell:s2}`

### 2.1. 採用を推奨 `{@workspace_shell:s2-1}`

次の **複数** に当てはまるとき、Workspace shell の導入を検討しましょう。

| 条件 | 説明 |
| --- | --- |
| **複数ドメイン軸** | npm / Composer / 将来の Global Setup、または Cozy Brew の brew 軸など、**同じ左サイドバー + 右詳細** で切り替える |
| **セクション集合が似ている** | Warnings、Environment、一覧、Catalog など **項目名と順序が製品間で共通化** できる |
| **複数アプリケーションで UX をそろえたい** | S2J Source List、検索バー、Catalog ページバー、バッジ規則を **ファイル名・責務** まで合わせる |
| **固定手順の UI** | 「サイドバー選択 → (必要なら) 遅延 refresh → Pane 表示」。Adapter が **画面遷移を勝手にしない** 契約が欲しい |
| **macOS 業務アプリケーション** | [`COMMON_SPEC.md`](./COMMON_SPEC.md) §2–3 (シングル・プロセス、単一メイン `Window`) と組み合わせる |

### 2.2. 部分導入でよい `{@workspace_shell:s2-2}`

| 状況 | 方針 |
| --- | --- |
| ドメイン軸が1つだけ (Cozy Brew) | ルートのエコシステムタブは **省略**。`MainWorkspaceShell` + **1Provider** で十分 |
| 一部セクションだけ、別アプリケーションに委譲 | ルート分岐のみ (例: Homebrew タブ → 別 `.app` 起動)。**Workspace 内に再実装しない** |
| Pane がまだ少ない | `EcosystemWorkspaceProviding` のみ先に導入し、Pane 用の小プロトコルは **肥大化してから** 分割 |

### 2.3. 別パターンの方がよい `{@workspace_shell:s2-3}`

| 状況 | 理由 |
| --- | --- |
| 画面が少なく一本道 (ウィザード、単一フォーム) | シェルのボイラープレートが過剰 |
| タブごとにレイアウトが根本的に異なる | 無理に1つの `NavigationSplitView` に押し込むと Provider が肥大化 |
| **抽象クラスで画面を継承** する設計を正とするチーム | [`SPECS.md`](./SPECS.md) FOP / GoF 節と衝突。採用前に方針合意が必要 |
| iOS / Android で同一の Workspace shell を共通仕様で縛る | 本パターンは **macOS SwiftUI** 向け。移植は [`KMP_PORTABILITY.md`](./KMP_PORTABILITY.md) を別途 |

---

## 3. プロトコル、プロトコル拡張と抽象クラス `{@workspace_shell:s3}`

### 3.1. 用語の対応 `{@workspace_shell:s3-1}`

GoF の **Template Method** に *似た振る舞い* (手順は固定、ステップだけ差し替え) を実現しますが、**実装は継承ではなく、プロトコル + 合成** です。

| 観点 | 一般的な抽象クラス (Java / C# / Kotlin 等) | Swift (本パターン) |
| --- | --- | --- |
| UI の載せ方 | 親クラスに UI やフックメソッド | **`View` は struct** — 継承不可。骨格はシェル View が1つ |
| 差し替え単位 | サブクラス `override` | **Provider 型** がプロトコルに適合 (`BrewWorkspaceProvider` 等) |
| デフォルト実装 | 親の concrete メソッド | **プロトコル拡張** (共通デフォルトは **控えめ** に。あいまいな要件はシェルに明示) |
| 共有状態 | 基底クラスのフィールド | **`AppModel` / `WorkspaceContext`**。プロトコルに mutable 状態を置かない |
| テスト | サブクラス or フレームワークモック | **Fake Provider** (プロトコル準拠のテストダブル) |
| 多重の「is-a」 | 単一継承の木 | **プロトコル合成** + (必要なら) Pane 単位の小プロトコル |

### 3.2. SwiftUI 固有の注意 `{@workspace_shell:s3-2}`

* **`@ViewBuilder func pane(...) -> some View`** は「抽象メソッド」の SwiftUI 版です。戻りは存在型のため、**Pane ごとに型 / ファイルを分け**、巨大な `switch` を1View に集約しない。
* **プロトコル拡張のデフォルト** で UI を返すと、差分が見えにくくなる。デフォルトは **空 Pane、共通ラベル** 程度にし、製品差分は明示的な型に書く。
* **Observable / @MainActor:** Provider の `onSelect` は async でよいが、UI 更新の正本は引き続き `AppModel` 側に集約する。

### 3.3. 契約の例 (名前は製品でそろえる) `{@workspace_shell:s3-3}`

CLI Manager で採用している **エコシステム単位** の契約例です (Cozy Brew は `BrewWorkspaceProvider` で同責務)。

```swift
/// ルートナビの1エントリ (npm / Composer / 将来の Global Setup 等)
protocol EcosystemWorkspaceProviding {
    var ecosystem: Ecosystem { get }
    var rootTabTitle: String { get }

    func makeSidebarSections() -> [WorkspaceSidebarSection]
    func badges(for section: WorkspaceSidebarSection) -> SidebarBadge?
    func onSelect(section: WorkspaceSidebarSection) async
    @ViewBuilder func pane(for section: WorkspaceSidebarSection, context: WorkspaceContext) -> some View
}
```

Pane が大きくなったら **画面単位の小プロトコル** (`CatalogPaneProviding` 等) に分割し、**Ecosystem 実装の内部** から呼びます。小プロトコルを View 継承の代わりに使います。

---

## 4. シェル手順 (固定順序) `{@workspace_shell:s4}`

`MainWorkspaceShell` (または同等) が **常に** 踏む順序です。**Adapter / Coordinator がこの順を飛ばして画面を切り替えない** ことをコードレビューで確認します。

1. (任意) ルートタブ変更 — 委譲先アプリケーション起動など **シェル外** の分岐
2. Workspace 軸の Provider を選択
3. サイドバー描画 ← `makeSidebarSections()` (+ バッジ)
4. ユーザーがセクション選択
5. `await onSelect(section)` — **遅延 refresh** (Security / Catalog 等)
6. `pane(for: section, context:)` で詳細ペイン構築
7. 操作完了時 — ログ、共有 Store 更新は **AppModel / UseCase** 経由

---

## 5. ペインの種類と上部 UI `{@workspace_shell:s5}`

詳細ペイン (右) の **パターン分類** です。製品が持つセクション名は `workspace_shell_spec.md` で定義し、ここでは **UI 付属品の付け方** を共通化します。

### 5.1. ペイン種別一覧 `{@workspace_shell:s5-1}`

| 種別 | 典型セクション | 詳細ペイン上部 | データ・操作 |
| --- | --- | --- | --- |
| **警告・診断** | Warnings | フィルターなし (Refresh のみ可) | `check` 由来。再取得は `onSelect` |
| **環境ブロック** | Environment | **フィルターなし**。GroupBox 等の積み上げ | 検出、バージョン、パス、ショートカット |
| **監査** | Security | なし or 軽い Refresh | 読取中心。別アプリケーション正本の軸は **再実装しない** |
| **操作付き一覧** | Installed / Outdated | **`workspaceSearchText` 用検索バー** | 行アクション (Upgrade / Uninstall)。クライアント側フィルター |
| **履歴** | History | 検索は任意 (v1は省略可) | ローカルストア、追記 |
| **カタログ** | Catalog | **ページ範囲バー** (アルファベット / 数字チップ) + 必要なら **検索フォーム** | `onSelect` で遅延 refresh。サイドバーバッジは **ページ件数合計** と一致 |
| **ダッシュボード** | Overview / TOP | ルートタブで **シェルと分離** | 横断行。エコシステム間で **勝手に合算しない** |

### 5.2. フィルター・検索の置き場所 `{@workspace_shell:s5-2}`

| ルール | 内容 |
| --- | --- |
| **一覧フィルタ** | `EnvironmentValues.workspaceSearchText` を **`MainWorkspaceShell` / 詳細ラッパ** が供給。Pane は Environment を **読むだけ** |
| **表示条件** | Installed / Outdated 系だけ検索バーを出す等、**セクション → 上部 UI** の対応を製品 spec の表で固定 |
| **Catalog 検索** | レジストリ API 検索フォームは Pane 上部または専用サブビュー。グローバル検索バーと **役割を混ぜない** |
| **ページバー** | `CatalogPageRangeBar` 相当を `WorkspaceSharedUI` に共有。`LazyVGrid` + adaptive で折り返し (CLI Manager、Cozy Brew では、同名実装) |

### 5.3. サイドバー (左) `{@workspace_shell:s5-3}`

* コンポーネント: [S2J Source List](https://github.com/stein2nd/s2j-source-list) — **幅リサイズ可能**。
* **バッジ:** 件数。10,000未満はロケール付き整数、10,000以上はコンパクト表記 (`478K` 等) を製品間で共有する。
* **遅延取得:** Security / Catalog など、選択時に `onSelect` で refresh するセクションを spec に明記。

### 5.4. Workspace ログ (下) `{@workspace_shell:s5-4}`

* 詳細ペイン **下** にエコシステム別ログを置く場合、タブ切替で **他方のログを表示しない** (保持は別キー)。
* 行頭に出自ヘッダー (`global-npm` / `global-composer` 等) を付与する製品ルールは各 `ux_flows_spec` 参照。

---

## 6. 製品とのファイル対応 `{@workspace_shell:s6}`

[`COMMON_SPEC.md`](./COMMON_SPEC.md) §4の表を維持します。要約:

| 層 | CLI Manager | Cozy Brew |
| --- | --- | --- |
| ルート | `RootShellView` | `MainWindowView` |
| シェル | `MainWorkspaceShell` | `MainWorkspaceShell` |
| 契約 | `EcosystemWorkspaceProviding` | `BrewWorkspaceProvider` |
| 詳細枠 | `workspaceDetail` | `BrewWorkspaceDetail` |
| 共有 UI | `WorkspaceSharedUI` | `WorkspaceSharedUI` |

**製品固有の正本:**

| リポジトリ | ドキュメント |
| --- | --- |
| s2j-cli-manager | [workspace_shell_spec.md](https://github.com/stein2nd/s2j-cli-manager/blob/main/docs/workspace_shell_spec.md) |
| s2j-cozy-brew | [workspace_shell_spec.md](https://github.com/stein2nd/s2j-cozy-brew/blob/main/docs/workspace_shell_spec.md) |

---

## 7. 関連ドキュメント `{@workspace_shell:s7}`

| ドキュメント | 内容 |
| --- | --- |
| [`COMMON_SPEC.md`](./COMMON_SPEC.md) | 単一ウィンドウ、§4 (チェックリスト) |
| [`SPECS.md`](./SPECS.md) | FOP、継承を避ける方針 |
| [`UX_VOCABULARY.md`](./UX_VOCABULARY.md) | 分割 (`NavigationSplitView`)、検索、状態名 |
| [`UI_VIEWPORT.md`](./UI_VIEWPORT.md) | 到達性・安定 (Catalog 横スクロール等) |

---

## 改訂履歴 `{@workspace_shell:s-h019}`

| 日付 | 内容 |
| --- | --- |
| 2026-12-05 | 初版: 導入判断、プロトコルと抽象クラスの対比、ペイン種別とフィルター規則 (CLI Manager / Cozy Brew 横断) |