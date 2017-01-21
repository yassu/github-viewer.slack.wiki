=============================
Development
=============================

`github-viewer.slack` はslackでgithubのリポジトリのコミット状態を見るための
プロジェクトである.

このプロジェクトは主に二つのプログラムから成っている:
* slackのレスポンスを元に出力したgithubのリポジトリの状態を管理するjsonファイルslackbotを扱うslackbot
* cronの設定によって定期的にgithubのリポジトリをチェックし, 更新があればつぶやき, jsonファイルに変更を書き込むプログラム

ただし, 一つ目のプログラムについてはslackbotモジュールのPluginのみを提供し, 実際にそのPluginを読み込むことにより動作するようにする.

* [slackbotのメモ](/development/slackbot.md)
* [slackにポストするプログラム](/development/post.md)
