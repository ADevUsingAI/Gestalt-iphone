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
- pytestによるplistサービスの自動テスト

## 安全上の制限

このアプリはPC上のplistファイルを編集します。iPhone本体のMobileGestaltへ直接注入・適用する機能は実装していません。USB機能も端末情報の読み取り専用です。iOS 27.3で未検証の復元処理や保護機構回避を実行しません。

## 現在の検証状況

- plistサービスのテスト: 7 tests passed（追加のsubtests 2件）
- Windows EXE: Windows環境での実ビルド・実機動作確認は未実施
- GitHub Actions: Windowsビルドワークフローを同梱したソース配布パッケージを作成済み

## ソース構成

配布パッケージにはGUI、plistサービス、USB端末情報読み取り、テスト、Windowsビルドスクリプト、GitHub Actions設定が含まれます。

- [全ソースコード・設定・テスト（tar.xz）](./MobileGestalt-Studio-source.tar.xz)

## ライセンス

MIT
