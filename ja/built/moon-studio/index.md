# KKAEMOON-STUDIO（깨문스튜디오）

> AIとゲームを制作し、実機の証拠で確認して公開するための運用手順。

- Rendered page: https://aitryed.com/ja/built/moon-studio/
- Other language: https://aitryed.com/ko/built/moon-studio/index.md
- Site guide for agents: https://aitryed.com/en/llms.txt

---

KKAEMOON-STUDIOは、人がゲームの方向を決め、AIエージェントが制作と検証を担当する仕組みです。自分のゲームに導入できるよう、運用手順、ボードとカードのひな形、実行ツール、最初のカードのサンプルを公開しています。 [GitHubで始める](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO)

## 機能を一つずつ作る

ゲームごとに一人のディレクターが依頼をカードに分けます。カードには開始コミット、変更範囲、ゲームで確認する合格条件を書きます。一人の担当が設計・実装・テストを進め、統合したビルドは別の検証セッションで動かします。

Claude Code Opusはディレクターと画面の検証、Codexは実装と別セッションでの画面不要のテストを担当します。公開資料と動画の調査にはGeminiを使います。同じPCでの予約、受領、変更範囲、テスト資源の使用はローカルのツールで記録します。

## 確認した証拠を次の作業へ

「セーブを読み込むと最後のチェックポイントに戻る」のように、観察できる条件を先に書きます。検証役は統合版を動かし、ログや画面を条件ごとに残します。ツールでコミットと証拠を照合し、画面の差分やプレイ中の繰り返しを確認します。再現した不具合は次のカードで回帰テストに使います。

## 公開までの流れ

Devで制作し、Stgで固定した版を検証します。実際のビルドで必須の基本動作チェックをすべて通過してから、回帰・インストール・更新を確認します。隔離したLive Mirrorで公開候補を確認し、人が公開を決めます。Liveでは利用者が受け取る版の動作や報告を確認します。

## 自分のゲームで始める

GitとPythonを用意し、リポジトリのサンプルを実行します。一時プロジェクトで担当の予約、提出、検証契約、証拠の照合まで試せます。そのあとボードとカードを自分のゲームにコピーし、小さな機能から始めます。 [英語の導入ガイド](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO/blob/main/README.en.md)

## Pixlingの制作事例

[制作の流れとスタジオ運用の検証結果を見る（英語）](/en/built/moon-studio/system-review/)
