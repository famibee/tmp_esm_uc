# Changelog
	⚠️ここはSKYNovelテンプレとしてのChangelogです⚠️
	⚠️ゲーム開発者は触らないでください⚠️


## v2.24.9
- fix(lang): 簡体字中国語の表示を直す

簡体字の欄にあった繁体字と、意味の違う訳を修正する。
BGM音量乗数の訳を、抜けていた各言語に追加する。
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.8, electron 45.8.1)

## v2.24.8
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.6, electron 45.7.0)
## v2.24.7
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.5, electron 45.7.0)
## v2.24.6
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.4)、electron 45.6.2・vite 8.4.2
- fix(frames): 右クリックメニューに書いてあるS／Lキー（クイックセーブ／クイックロード）が効かない件を修正

メニューの操作説明には「Sキー／Lキー」とあるが、_archive.sn に
[event key=s]／[event key=l] が無く、画面のボタンからしか使えなかった。
_archive.sn に2行を追加（既存プロジェクトへは同じ2行を足す）：
	[event global=true call=true key=s label=*quick_save]
	[event global=true call=true key=l label=*quick_load]

## v2.24.5
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.3)
## v2.24.4
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.2)
## v2.24.3
- upd: ライブラリ更新 (@famibee/skynovel_esm@2.5.1)
- docs(frames): 操作説明の履歴表示のホイール方向を上回転に修正

履歴表示は [event key=upwheel] で予約しているが、
操作説明では下回転になっていた。

## v2.24.2
- fix: ライブラリ更新
## v2.24.1
- fix: ライブラリ更新
## v2.24.0
- feat: [resume]/タイトルへ戻る確認に「次から確認しない」を追加
	tmp_bluesで先行実装済みの[ask_ync remember_key=]機能を移植。
	チェック＋了解でsys:sn.dontAsk.<キー名>に記憶し、以降そのダイアログを
	スキップする。resume確認・タイトルへ戻る確認の2箇所に適用。
## v2.23.0
- fix: vite.electron.config.ts参照修正・依存整理、sysmenu_draw_hの表示不具合対策

- package.json の app/app_bld が旧ファイル名 electron.vite.config.ts を
  参照していた不整合を修正し、bun run app が起動できるようにした
- rimraf依存除去、@famibee/skynovel_esm の file: 参照を通常バージョンへ復帰
- sysmenu_draw_h: [trans]反映前の古い値を参照してしまうボタン位置ズレを修正
- タイトル画面: サブ画面から戻った際にボタンが無反応になる不具合の対策として、
  再描画の度に enable_event を有効化するようにした

## v2.22.0
- refactor: electron-vite を廃止し Vite + vite-plugin-electron 構成に移行
	- add(vite.electron.config.ts): main/preload/renderer を vite-plugin-electron/simple でビルド
	- remove(electron.vite.config.ts): 廃止
	- fix(src/main/main.ts): ESM main 向けに __dirname/require を自前用意、`?url&asset` インポートを Node 実パス解決に変更、ELECTRON_RENDERER_URL → VITE_DEV_SERVER_URL
	- fix(package.json): scripts app/app_bld を vite CLI 直接呼び出しに変更、devDependencies を入れ替え
	- fix(src/tsconfig.node.json, src/tsconfig.web.json): electron-vite/node 型参照を削除、config 参照パス修正

- fix: vite-plugin-electron の external/entryFileNames 未反映を修正

	Vite 8 + vite-plugin-electron(現行版)は build.rolldownOptions を読み、
	build.rollupOptions は無視する実装だった。vite.electron.config.ts の
	external 関数化と main 側 entryFileNames: 'index.js' 指定が実質無効化
	されており、main プロセスの出力ファイル名が package.json の
	"main": "out/main/index.js" と食い違い(main.js で出力)、Electron起動時に
	"Unable to find Electron app" となっていた。

	- vite.electron.config.ts: rollupOptions → rolldownOptions に統一
	(main/preload 両entry)
	- main.ts: dev起動時の Electron Security Warning
	(CSP unsafe-eval)を is.dev 限定で抑制


## v2.21.1
- update: ライブラリ更新
	- @famibee/skynovel_esm@2.0.1
	- vite@8.0.0-beta.3
- build(vite.config.ts): vite v8 対応に
- fix: その他ビルド設定手直し
- remove(doc/prj/frames/_album.sn): [stopfadese] 使用箇所削除
## v2.21.0
- fix: フレーム画面でメモリリーク修正
	- doc/prj/frames/_album.htm
	- doc/prj/frames/_archive.htm
	- doc/prj/frames/_config.htm
	- doc/prj/frames/_log.htm
	- doc/prj/frames/_submenu.htm
	- doc/prj/frames/_yesno.htm
- fix: ライブラリ更新
## v2.20.0
- feat(doc/prj/theme/trial.sn): 「体験版はここまで」スクリプト追加
- feat(doc/prj/script/ss_000.sn): 【設定画面】-【テンプレ】で「体験版か」チェックを入れた場合、trial.sn に飛ぶ処理追加
- fix(setting.sn): 場所移動 doc/prj/script/ -> doc/prj/theme/
- fix: cjs テンプレ v2.20.0 相当
## v2.19.2
-fix(doc/prj/script/setting.sn): 体験版では初期タイトルを【タイトル + ' 体験版'】にするように
## v2.19.1
- fix: ESM化における修正
- fix: cjs テンプレ v2.19.0 相当
## v2.19.0
- feat(electron.vite.config.ts): アプリも自動リロード対応
- feat(src/CustomHmr.ts): json もファイル変更監視対象に
- fix(src/renderer/renderer.ts): 型名変更対応

- cjs テンプレ v2.19.0 相当
- feat(src/main/about-window.css): 「このアプリは……」ウインドウのデザインを調整できる css 追加
	- 「このアプリは……」でアイコンが出るか
		- アプリ起動
		- パッケージ版
	- 「このアプリは……」で css が使えるか
		- アプリ起動
		- パッケージ版
- fix(src/main/main.ts): 「このアプリは……」ウインドウを出し->閉じ->出しで内部エラーになる件
- fix(package.json): homepage 削除
	- 「このアプリは……」ウインドウに表示されるので
- fix(src/renderer/index.html): Content-Security-Policy に「data: blob:」追記
- fix(src/tsconfig.node.json): "types": ["electron-vite/node"] 追加
- fix(src/tsconfig.web.json): "types": ["electron-vite/node"] 追加
- fix: ライブラリ更新
	- doc/prj/frames/lib/bootstrap.min.css
	- doc/prj/frames/lib/bootstrap.min.js
## v2.18.8
- cjs テンプレ v2.18.8 相当
- fix(src/main/main.ts): 「このアプリは……」でアイコンが出ない件
- fix(src/main/main.ts): package.json から publisher を読み込むように
- fix(package.json): publisher 項目追加
## v2.18.3
- feat: .sn ファイル保存で自動リロードするように
## v2.18.2
- cjs テンプレ v2.18.6 相当
- fix(src/main/main.ts): システムメニュー名をアプリ名になど修正
- fix(doc/prj/script/sub.sn)
	- [grp se=] がファイル存在エラーにならない件修正
		- テンプレ修正（新旧）効果音ファイル名→音声ファイル名
	- [page key]指定を追加
- fix(doc/prj/frames/_submenu.sn): 不要な[page key]指定を削除
- fix(doc/prj/theme/ext_lang.sn): 多言語対応データ、ボタンの「強制スキップ」「自動読み進み」について追記
- fix: ライブラリ更新
	- Bootstrap v5.3.3 -> v5.3.8 に更新
	- fix(package.json): electron-builder を <26.0.15 指定し固定
		- 最新 electron-builder@26.0.20(beta) だとエラーになるため
		- ✅ v26.0.15 ok
		- ❌ v26.0.16 GH_TOKEN err
		- ❌ v26.0.17 nor using env "GH_TOKEN"
		- ❌ v26.0.18 Command failed: which python
		- ❌ v26.0.19 Command failed: which python
		- ❌ v26.0.20 Command failed: which python
-fix: 【 chk_exist_tw=true】削除
## v2.18.1 相当に更新（2025-05-11）
- fix: humane でエラーが出ていたのを修正
## v2.18.0
### 2025-01-10
- vite 6 系だと electron-vite によりバッチファイル系でエラーがわかりにくいのでしばし 5.4.11 で
### 2024-12-25
- electron-vite がサポートするまで、vite は 5 で
	- Vite 6 support · Issue #673 · alex8088/electron-vite https://github.com/alex8088/electron-vite/issues/673
### 2024-12-24
- vite の public フォルダではなく、既存の doc フォルダ名に合わせる
	- （既知の問題）ロード画面で画像ロード失敗する
### 2024-11-25
- web版でタイトル画面表示まで
### 2024-11-23
- Initial commit (ESM版として)
