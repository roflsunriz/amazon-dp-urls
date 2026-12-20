# 検証手順

## 2026-12-20: TypeScript 7.1・Bun 1.5への移行

- Bun 1.5.0とTypeScript 7.1.2でnative lint／format、web-ext lint、型検査、57件unit test、build、依存監査を実行して成功した。web-ext 10.10.0と限定overrideで脆弱性0件を確認した。監査回帰は`web-ext`内のESLintが実際に使うminimatch 3.1.5を解決して非増幅を確認し、node-forge 1.4.4固定も照合した。
- Firefox実機E2E、AMOへの提出・署名・公開は実施していない。

## 2026-11-04: PR #8 の依存更新

- npm registry の node-forge 1.4.3 と上流の差分を確認した。1.4.1以降は RSA DigestInfo を正規DERと照合し、1.4.3では Ed25519 署名や証明書の制約検証なども修正している。[上流の変更履歴](https://github.com/digitalbazaar/forge/blob/v1.4.3/CHANGELOG.md) を参照。
- mainに取り込まれた 1.4.2 と監査対策を引き継ぎ、1.4.3 と web-ext 10.8.0 を固定インストールした。正常な署名と不正な入れ子要素の回帰、依存監査の限定判定、単体テスト57件が成功した。
- 書式・型検査、web-ext lint（エラー・警告0件）、拡張機能ビルド、AMO用ZIPとソースアーカイブの生成に成功し、両アーカイブの内容を確認した。Firefoxのクリップボード操作は隔離されたWindows CIで確認する。
- `bun audit` は既存の deepmerge 4.3.1 と minimatch 3.1.5 の2件を報告する。`bun run audit:patched` は前者のパッチ・両マージ経路、後者のソース・非増幅を検証し、他の警告を拒否する。
- 旧PRで記録した2026-10-05時点の監査失敗は node-forge 1.4.0 に修正版がなかったためだった。修正版のない間も web-ext の lint・XPI生成・Mozilla署名の経路は維持した。

## 2026-10-31: Dependabot 更新と依存監査

- node-forge 1.4.2 で正常な署名構造の受理と不正な要素の拒否を確認した。fast-uri 3.1.9 と undici 7.30.1 を固定し、deepmerge 4.3.1 の両マージ経路の限定パッチ・攻撃回帰と、minimatch 3.1.5 のソース・非増幅を確認した。
- raw監査には deepmerge と minimatch の2件が残る。`bun run audit:patched` は版・パッチ・実ファイルのハッシュと回帰を検証し、対象2件以外や監査自体の失敗を拒否する。
- lockfile内のdeepmerge全配置を確認し、未検証の追加コピー、版の違い、欠落を監査で拒否する回帰を追加した。
- 整形、型検査、web-ext lint、単体56件、AMOソースアーカイブ内のパッチ・監査ファイルを確認した。隔離したheadless Firefoxで拡張を一時インストールして有効化を確認した。クリップボードを使う実操作はWindows CIで確認する。

## 2026-10-19: CI高速化

- 変更したGitHub Actionsをactionlint 1.7.12で検査し、エラー0件を確認した。
- GitHub上の未解決Dependabot更新PRと依存脆弱性アラートがともに0件であることを確認した。

## 依存更新の再確認（2026-10-02）

PR #5のweb-ext 10.7.0とPR #6のPrettier 3.9.9は、既存の開発依存にある16件の脆弱性でCIの監査が失敗していた。fast-uri 3.1.8、undici 7.29.1への依存範囲内更新と、brace-expansion overrideの5.0.12への更新後、Bun 1.4.0の固定インストール・監査で脆弱性0件を確認した。Selenium 4.50.0とFirefox API型定義143.0.1も更新対象とした。

adm-zipは上流の依存範囲内で0.6.1が選ばれ、image-sizeは上流が2.0.4を固定しているため、両者のoverrideは削除した。shell-quoteは上流の固定をoverrideで1.11.0へ更新した。

固定インストール、監査、書式、型チェック、lint（エラー・警告0件）、単体テスト47件、AMO用拡張ZIPとソースアーカイブ生成が成功した。検証には `bun install --frozen-lockfile`、`bun audit`、`bun run format:check`、`bun run type-check`、`bun run lint`、`bun run test`、`bun run build:amo` を使う。Firefox E2EはユーザーのローカルFirefoxを操作せず、隔離したWindows CIの同じhead SHAで成功した結果を確認してからマージする。

PR #5のhead `64e70a2ccefacf1e658482ccd691889456d0871c` では、[CI](https://github.com/roflsunriz/amazon-dp-urls/actions/runs/36943741389) のverifyとFirefox E2Eが両方成功し、mainへ取り込まれた。PR #6へmainを通常マージし、既存の安全な依存更新とPrettier 3.9.9を保持してロックファイルの競合を再生成で解消した。

その後の再監査では、[GHSA-86w9-cpqp-85rv](https://github.com/advisories/GHSA-86w9-cpqp-85rv) がnode-forge 1.4.0についてHighとして検出された。npm公開最新版1.4.0も影響範囲にあり、公開修正版はない（2026-10-02確認）。`bun audit fix` は0件と表示したが、直後の `bun audit` はこの1件で失敗したため、fixの表示だけでは解消と判断しない。上流の[修正PR #1152](https://github.com/digitalbazaar/forge/pull/1152) は未マージ。PR #6は監査失敗を理由にマージを保留している。

mainの実コミット `0840244bef0bb4680ccec71a9d5bc565c9fbf4d7` で[CIを再実行](https://github.com/roflsunriz/amazon-dp-urls/actions/runs/36944626558)し、Firefox E2E成功・依存監査失敗を確認した。失敗は上記node-forgeの1件であり、PR #5マージ時の監査成功を現在の安全性の根拠にはしない。

### node-forgeの影響と上流修正の評価

依存経路はweb-ext → @devicefarmer/adbkit → node-forge。ADBKitのTCP/USBブリッジでは `dist/src/adb/tcpusb/socket.js` の署名検証がnode-forgeを呼び、`auth.js` は公開指数3も許容する。web-extはAndroid用ADBクライアントとしてADBKitを使用するが、このプロジェクトからTCP/USBブリッジのサーバーを起動する経路は確認できなかった。配布拡張はbackground.js・manifest・icons・localesのみで、node-forgeとADBKitを含まない。ただし開発依存のHighとして監査を通過させない。

上流PR #1152のhead `ceba34402e329f0365134f23fe19898756527d65` は、DigestInfoの外側の要素数に加えて、内側DigestAlgorithmをOIDと任意NULLだけに制限する小さな修正だった。差分をレビュー後、インストール済みnode-forgeの隔離コピーにこの条件だけを適用した。公開指数3の鍵で、NULLあり・なしの正常署名は両方受理し、不正な要素をNULL後・NULLなし・NULL前に置く3ケースは現行版で受理、修正コピーではすべて拒否することを確認した。異なるダイジェストは双方で拒否した。

この限定検証は上流ライブラリ全体の互換性を保証しない。また、Bunの監査はパッケージバージョンを照合するため、1.4.0へローカルパッチを当てても、このアドバイザリの失敗は解消しない。2026-10-02時点では監査抑制・版番号の偽装・未マージコードの本番採用は行わず、公開修正版または検証可能な上流依存の置き換えが必要なブロッカーとして扱った。

## PR #6 の依存修正（2026-10-11）

node-forgeの公開最新版は1.4.0で、[GHSA-86w9-cpqp-85rv](https://github.com/advisories/GHSA-86w9-cpqp-85rv)に修正版は登録されていない。上流[PR #1152](https://github.com/digitalbazaar/forge/pull/1152)は未マージである。PR #6には、この上流差分を `bun patch` で `patches/node-forge@1.4.0.patch` に保存した。`tests/unit/node-forge-security.test.ts` は公開指数3の鍵で、正常なDigestInfoのNULLあり・なしを受理し、DigestAlgorithm内に余分な要素がある3ケースを拒否することを検証する。

`bun audit` はパッチ適用後も版番号だけで上記1件を報告する。CIの `bun run audit:patched` は回帰テストが成功した後に限り、このIDだけを除外して他の依存を監査する。別途検出された[source-map-jsのGHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q)は公開修正版1.2.2へ更新し、除外しない。Prettier 3.9.10とSelenium 4.51.0も公開最新版として取り込んだ。上流修正版の公開後はパッチと監査例外を外し、全監査を再実行する。

提出用ソースアーカイブからも同じパッチ済み依存を再現できるよう、`scripts/build-source.ts` の収集対象へ `patches/**/*` を追加した。`bun run build:amo` が成功し、ソースアーカイブにはパッチ、配布ZIPには依存が含まれないことを確認した。

## Dependabot 自動処理（2026-09-23）

`.github/workflows/dependabot-automation.yml` を actionlint で検査し、PR 用 workflow 名（CI）と一致することを確認する。Dependabot の patch／minor／major かつ全 PR チェック成功の場合だけ取り込み、古い SHA・再失敗は取り込まない。

実際の Dependabot PR がまだない場合、動作経路は未検証として扱う。実 PR 発生後に自動化ジョブ、CI の再試行、マージ結果を確認する。

## 依存脆弱性の確認（2026-09-23）

監査では adm-zip、brace-expansion、image-size を含む推移依存の旧版が検出された。Bun 1.4.0 で lockfile の固定インストールと再監査を行い、既知脆弱性 0 件を確認した。書式・型・lint・単体テスト成功。Firefox E2E は隔離した Windows CI で確認する。

初回の Windows CI では Firefox E2E が10秒待機で失敗した。失敗点を特定するため段階ログと各待機のエラー理由を追加した。ローカル実行では OS クリップボードを検証後に復元する。再実行で成功するまでは E2E を確認済みとしない。

再実行では Amazon のページ読込とコンテキストメニュー表示まで成功したが、元のクリップボードが空の Windows runner で復元時の `Set-Clipboard -Value ''` が例外になり、本来の待機エラーを隠した。CI の使い捨て runner では復元を不要とし、ローカル実行の空クリップボードは Windows Forms で消去するように変更した。コピー成功と対象外ページの確認は引き続き CI で検証する。

空の復元を除いた再実行では、Amazon メニューの表示後に OS クリップボードへのコピーが10秒以内に観測されなかった。headless Firefox の UI クリックと Windows クリップボードが同じデスクトップ経路を使っていない可能性があるため、隔離された Windows runner で `MOZ_HEADLESS` を外し、実デスクトップ経路を再確認する。ローカルの利用者プロファイルは操作しない。

大量の Dependabot PR により CI 完了より分類が遅れる場合でも、分類後の `workflow_dispatch` が現在の PR 番号と head SHA を照合して再評価する。別の作成者、古い SHA、未完了の CI はマージしない。

## 2026-10-05: GitHub受付・READMEの整備（公開前）

- 比較元: `0840244bef0bb4680ccec71a9d5bc565c9fbf4d7`（`main`）。
- 受付フォーム 2 件のYAML構造、重複キー・ID、入力型、選択肢、予約ファイル名を一括検査し、エラー0件。
- 既存の固有質問・入力例・必須条件を原文と照合。READMEのリンク・画像・コマンド・条件を確認し、裏付けがある誤記だけを訂正した。
- 既存のCI、Dependabot、labeler、ライセンスのファイル内容は比較元から変更していない。
- 製品のビルド・インストール・実機操作、GitHub上のフォーム表示、公開後CIは今回の静的検証に含めない。公開後に実際の受付表示と必要ラベルの適用を確認する。

## 2026-10-16: findings.md への知見分離

- 対象: AGENTS.md、README.md。固有の環境・構成・実行手段・調査知見を [findings.md](findings.md) に分離し、AGENTSには純粋な指示と説明、目的、禁止事項を残した。利用者向けの操作・導入手順、更新・復旧手順、既存の実測証跡は保持した。
- 実測: 移動した5節について、書式上の空白・Markdown表の区切り幅を正規化して移動前本文との一致を確認した。変更文書の相対リンク・参照アンカーはすべて解決し、コードフェンスと見出し構造、文書以外の無関係な差分がないこと、`git diff --check` 成功を確認した。
- GitHub既存のDependabot警告を読み取り、未解決警告0件を確認した。既存Open PRは #8（監査文書の修正）。今回の移行とは別の作業として保持した。これはGitHubで既に算出された結果の参照であり、新たなローカル監査の成功を示すものではない。
- ローカル脆弱性監査とレジストリへの最新版照会は、自動承認審査が依存情報のOSV・npm・PyPI等への送信を拒否したため未実行。依存名・版と送信先を承認できる環境で監査・更新確認を再開する。GitHub既存警告の0件だけでは、全依存の現時点の安全性や最新版であることを保証しない。
- アプリコード・依存定義・lockfileを変更しない文書移動のため、製品のビルド・GUI操作・ブラウザ操作・実機書込みは実行していない。製品挙動を新たに検証したとは扱わない。
- 既存ローカルPrettierで変更文書の書式を確認した。

### 配布経路と文書テストの追従

- AMOソースアーカイブの明示rootFilesへfindings.mdを追加し、実際に生成したTAR.GZにREADMEと移動先文書が含まれることを確認した。
- 追加差分も本文・参照・`git diff --check` を確認し、依存定義の変更や新たな外部監査送信は行っていない。
