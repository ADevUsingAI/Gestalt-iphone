# MobileGestalt Studio

Windows向けMobileGestalt plist編集・検証ツールです。

## 実装済みのソース機能

- XML / Binary plistの読み込み・保存
- Dictionary / Arrayのツリー編集
- String / Integer / Real / Boolean / Data / Date / UIDの型付き編集
- キー・値検索、追加、削除、辞書キー名変更
- 読み込み時点との変更差分表示
- 上書き前バックアップと一時ファイル経由の検証付き保存
- pymobiledevice3によるiPhone基本情報の読み取り（読み取り専用）
- plistサービスの自動テスト
- GitHub ActionsによるWindows EXEビルド

## 安全上の制限

このアプリはPC上のplistファイルを編集します。iPhone本体のMobileGestaltへ直接注入・適用する機能は実装していません。USB機能も端末情報の読み取り専用です。iOS 27.3で未検証の復元処理や保護機構回避を実行しません。

## 検証状況

- plistサービスのテスト: 7 tests passed（追加subtests 2件）
- Python compile check: 成功
- Windows EXE: Windows環境での実ビルド・実機動作確認は未実施。Actionsワークフローで検証・生成します。
- iPhone本体への書き込み: 未実装

## ソースコード

全ソースコード、テスト、ビルド設定を含む配布パッケージです。

- [MobileGestalt Studio source archive](./MobileGestalt-Studio-source.tar.xz)
- [実装・検証状況](./IMPLEMENTATION_STATUS.md)

## Windows版EXEの取得

1. GitHubの **Actions** タブを開きます。
2. **Build MobileGestalt Studio for Windows** を実行します（またはソース更新時の自動実行を待ちます）。
3. 成功した実行の **Artifacts** から `MobileGestalt-Studio-Windows` をダウンロードします。

## ライセンス

MIT License。
