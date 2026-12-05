# Xcode Common Specs - XcodeGen と「Update to recommended settings」

## 位置付け `{@project_yml:s-h001}`

* 本ドキュメントは、`project.yml` から **`プロジェクト名.xcodeproj`** を [XcodeGen](https://github.com/yonaskolb/XcodeGen) で生成する S2J macOS アプリケーション向けの **Build Settings 正本** です。
* 目的のひとつは、Xcode の **Project → Info → Configurations** で **Release ⇄ Debug** を切り替えたあと、再度 Release に戻したときなどに、**Issues → Update to recommended settings** (以下「推奨設定ダイアログ」) が **出続けない** ことです。
* 正本は常に **`project.yml`** です。`*.xcodeproj/project.pbxproj` を Xcode GUI で直してコミットする運用は **避け**、差分は `project.yml` に戻してください。
* 参照実装: [s2j-cli-manager/project.yml](https://github.com/stein2nd/s2j-cli-manager/blob/main/project.yml)、[s2j-cozy-brew/project.yml](https://github.com/stein2nd/s2j-cozy-brew/blob/main/project.yml) (2026-12時点でプロジェクト共通設定をそろえています)。
* CI での `xcodegen generate` 手順は [`CICD.md`](./CICD.md) §4.2.4。本書は **何を yml に書くか** に集中します。

---

## 1. 症状と原因 `{@project_yml:s1}`

### 1.1. 症状 `{@project_yml:s1-1}`

Configurations の **Debug / Release という名前** 自体は XcodeGen のデフォルトで、Cozy Brew と CLI Manager で構造差はありません。ダイアログの差は主に **プロジェクト / ターゲットの Build Settings が Xcode の「推奨」キー集合と一致していない** ことから来ます。

| 操作 | 期待 | よくある実際 |
| --- | --- | --- |
| Info の **Configurations** を Release → Debug → Release と切り替える | 設定名の切替だけ。Issues に推奨が残らない | **Update to recommended settings** がプロジェクトまたはターゲットに対して表示される |
| 推奨ダイアログで **Perform Changes** を押す | — | 一時的に消えるが、次回 `xcodegen generate` で上書きされるか、**製品間で内容がずれる** |

### 1.2. 原因の整理 `{@project_yml:s1-2}`

| 原因 | 対処 |
| --- | --- |
| `project.yml` の **`settings.base`** に、Xcode v26前後が推奨する **プロジェクト共通キー** がない | 本章 §3の表を `settings.base` に追加 |
| **埋め込み framework** に `Module Verifier` 関連がない | `settingGroups.embeddedFramework` を §4どおり |
| **UI Test バンドル** に `Module Verifier` が有効のまま | UITests ターゲットで `ENABLE_MODULE_VERIFIER: NO` |
| `pbxproj` だけ手編集 (`LastUpgradeCheck` だけ新しい、等) | `attributes.LastUpgradeCheck` と `npm run xcode:generate` で再生成 |
| Xcode で推奨を適用したが **yml に未反映** | ダイアログに出たキーを調査し `project.yml` に移植してから generate |

**注意:** アプリケーションターゲットが **リンクする SPM 製品の数や付け方** (アプリケーション直リンク vs 中間 framework 経由) が異なると、Xcode が提案する項目はまだ少し変わり得ます。§6を参照してください。

---

## 2. `project.yml` の骨格 `{@project_yml:s2}`

S2J macOS アプリケーションで共通化する **トップレベル構造** です。

```yaml
name: プロジェクト名
attributes:
  LastUpgradeCheck: 2630   # 使用 Xcode のチェック番号に合わせる (§5)
options:
  bundleIdPrefix: com.s2j
  deploymentTarget:
    macOS: "15.0"
  developmentLanguage: en
  xcodeVersion: "26.3"
  projectFormat: xcode16_3
  usesTabs: false
  indentWidth: 4
  tabWidth: 4

settings:
  base: { ... }              # プロジェクト全体 (§3)
  configs:
    Debug: { ... }
    Release: { ... }

settingGroups:
  embeddedFramework: { ... } # 埋め込み framework ターゲット (§4)

packages: { ... }
targets: { ... }
schemes: { ... }
```

| ブロック | 役割 |
| --- | --- |
| `options` | デプロイ、**projectFormat**、Xcode バージョン宣言 |
| `settings.base` | **PBXProject** に載る共通 Build Settings (推奨ダイアログの大半はここ) |
| `settings.configs` | Debug / Release の差分 (ローカライズ解析など **両方** に同じキーを入れる) |
| `settingGroups` | App / UITests 以外の **framework** ターゲットが `groups:` で参照 |
| `targets.*.settings` | App 固有 (`MARKETING_VERSION`、`CODE_SIGN_ENTITLEMENTS` 等) |

---

## 3. プロジェクト共通 `settings.base` `{@project_yml:s3}`

**Release / Debug のどちらを選んでも** プロジェクトレベルで同じになっているべきキーです。S2J 参照実装では次を **`settings.base`** に置きます。

| Build Setting | 値 (例) | 推奨ダイアログでの典型メッセージ |
| --- | --- | --- |
| `SWIFT_VERSION` | `"6.0"` | Swift 言語バージョン |
| `MACOSX_DEPLOYMENT_TARGET` | `"15.0"` | デプロイターゲット |
| `LOCALIZATION_PREFERS_STRING_CATALOGS` | `YES` | String Catalog を優先 |
| `ENABLE_USER_SCRIPT_SANDBOXING` | `YES` | User Script Sandboxing |
| `STRING_CATALOG_GENERATE_SYMBOLS` | `YES` | String Catalog シンボル生成 |
| `ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS` | `YES` | Asset シンボル拡張 |
| `DEAD_CODE_STRIPPING` | `YES` | Dead Code Stripping |
| `CODE_SIGN_STYLE` | `Automatic` | 署名 (App / テスト用。framework は §4) |
| `DEVELOPMENT_TEAM` | Team ID | チーム |

`settings.configs` の **Debug と Release の両方** に、少なくとも次を入れます。

| Build Setting | 値 |
| --- | --- |
| `CLANG_ANALYZER_LOCALIZABILITY_NONLOCALIZED` | `YES` |

Strings Catalog (`.xcstrings`) をまだ使わず `Localizable.strings` のみでも、上記 `LOCALIZATION_PREFERS_STRING_CATALOGS` 等は **Xcode の推奨とそろえる** ため yml に含めます (Cozy Brew / CLI Manager 同型)。

---

## 4. 埋め込み framework — `settingGroups.embeddedFramework` `{@project_yml:s4}`

アプリケーションに Embed する自前 framework ターゲットは、ターゲットごとに `settings.groups: [embeddedFramework]` を指定します。

| Build Setting | 値 | 理由 |
| --- | --- | --- |
| `CODE_SIGNING_ALLOWED` | `NO` | 埋め込み framework はビルド時署名しない (Embed の CodeSignOnCopy で App に合わせる) |
| `CODE_SIGN_IDENTITY` | `"-"` | 同上 |
| `DEFINES_MODULE` | `true` | framework として公開 |
| `GENERATE_INFOPLIST_FILE` | `YES` | 生成 Info.plist |
| `ENABLE_MODULE_VERIFIER` | `YES` | `Module Verifier` |
| `MODULE_VERIFIER_SUPPORTED_LANGUAGE_STANDARDS` | `"gnu11 gnu++14"` | **`Enable Module Verifier Supported Languages`** 推奨 |

`MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` の正本は **App ターゲット** (および `package.json` → `version:sync`) とし、埋め込み framework の `settingGroups` にバージョン番号を置かない構成を推奨します (CLI Manager 型)。

---

## 5. UI Test ターゲット `{@project_yml:s5}`

| Build Setting | 値 |
| --- | --- |
| `TEST_TARGET_NAME` | メイン App ターゲット名 |
| `GENERATE_INFOPLIST_FILE` | `YES` |
| `ENABLE_MODULE_VERIFIER` | `NO` | XCTest バンドルで `Module Verifier` / `abi.json` を要求させない |

Scheme の `test.targets` に UITests を登録し、Build では `UITests: [test]` のみビルドする構成は Cozy Brew / CLI Manager 共通です。

---

## 6. アプリケーションと SPM — 推奨がまだ出る場合 `{@project_yml:s6}`

| 観点 | Cozy Brew (例) | CLI Manager (例) |
| --- | --- | --- |
| SPM を App が直接リンク | `S2JMaintenanceStore` 等を **App ターゲット** からも依存 | 多くを **中間 framework** 経由、App は一部のみ |

パッケージ埋め込み、Runpath の提案は **リンクグラフ** に依存します。プロジェクト共通 §3をそろえたうえで差が残る場合は、

1. 推奨ダイアログの **キー名** をメモする  
2. **意図的に採用する** なら `project.yml` の該当ターゲット `settings` に明記する  
3. **採用しない** なら無視するか、Xcode の「Don't Ask Again」ではなく **チームで方針を docs に書く**

無理に製品間で SPM グラフを同一にする必要はありません。§3–§5をそろえることが **Configurations 切替時のノイズ低減** の主目的です。

---

## 7. `LastUpgradeCheck` と Xcode バージョン `{@project_yml:s7}`

```yaml
attributes:
  LastUpgradeCheck: 2630
options:
  xcodeVersion: "26.3"
  projectFormat: xcode16_3
```

* **`LastUpgradeCheck`** は `project.yml` の `attributes` を正本にし、`xcodegen generate` 後の `PBXProject` と一致させます。
* Xcode をメジャーアップしたあと推奨が増えたら、**先に** 本章のキーを yml に足し、それでも不足なら `LastUpgradeCheck` を新 Xcode に合わせて更新します。
* `pbxproj` だけ `2720` 等に上げ、yml が `2630` のままだと、再 generate で戻るか、Issues が不整合になります。

---

## 8. 運用フロー `{@project_yml:s8}`

| 手順 | コマンド / 作業 |
| --- | --- |
| 1. 正本を編集 | `project.yml` |
| 2. 再生成 | `xcodegen generate` (各リポの `npm run xcode:generate`) |
| 3. ビルド確認 | `npm run lint:build` または `release:after-spm-update` |
| 4. コミット | **`project.yml` + 生成された `*.xcodeproj`** をセットでコミット |
| 5. Xcode で確認 | Configurations を Release ⇄ Debug と往復し、Issues を確認 |

**やってはいけないこと**

* 推奨ダイアログだけ **Perform Changes** して `pbxproj` だけコミット (次回 generate で失われる、または drift)
* Build Settings を Xcode GUI で変更して **`project.yml` に反映しない**

**推奨を一度適用してしまった場合:** Xcode が書き換えたキーを `project.pbxproj` の diff から読み取り、同等のキーを `project.yml` の適切な階層 (`base` / `configs` / ターゲット / `settingGroups`) に移してから再 generate します。

---

## 9. 新規 macOS プロジェクトのチェックリスト `{@project_yml:s9}`

- [ ] §2の骨格 (`options` / `settings` / `settingGroups`)
- [ ] §3の `settings.base` と Debug / Release の `CLANG_ANALYZER_LOCALIZABILITY_NONLOCALIZED`
- [ ] 自前 framework に `embeddedFramework` グループ
- [ ] UITests があれば §5 (`ENABLE_MODULE_VERIFIER: NO`)
- [ ] `attributes.LastUpgradeCheck` と `options.projectFormat`
- [ ] CI / ローカルで `xcodegen generate` を lint 前に実行
- [ ] 参照: 既存 [s2j-cli-manager](https://github.com/stein2nd/s2j-cli-manager) / [s2j-cozy-brew](https://github.com/stein2nd/s2j-cozy-brew) の `diff` で不足キーを確認

---

## 10. 関連ドキュメント `{@project_yml:s10}`

| ドキュメント | 内容 |
| --- | --- |
| [`COMMON_SPEC.md`](./COMMON_SPEC.md) | `project.yml` entitlements 正本、単一インスタンス検証 |
| [`CICD.md`](./CICD.md) | CI 上の XcodeGen |
| [`WORKSPACE_SHELL.md`](./WORKSPACE_SHELL.md) | メイン UI のファイル対応 (Build Settings とは別軸) |

---

## 改訂履歴 `{@project_yml:s-h014}`

| 日付 | 内容 |
| --- | --- |
| 2026-12-05 | 初版: XcodeGen 正本、推奨設定ダイアログ対策、S2J CLI Manager / Cozy Brew 共通 `project.yml` 構造 |