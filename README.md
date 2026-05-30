# Kikan | Minecraft Server Status CLI/TUI Tool

Kikan は、Minecraftサーバーの状態をターミナルから素早く、そして詳細に確認するための CLI/TUI ツールです。

## インストール

[Releases](https://github.com/KoHaRxnP/kikan/releases) から対応するOSのバイナリをダウンロードしてパスの通った場所に配置、もしくは記載されたコマンドを実行してください。

## コマンド一覧

### kikan author

Kikanの作者情報を取得します。

### kikan <players|pl>

現在サーバーに接続しているプレイヤーのMCIDを取得してリストします。

### kikan pq

現在サーバーに接続しているプレイヤーの人数を取得します。

### kikan pall

```kikan players```と```kikan pq```の操作を一度で行えます。

### kikan <is-online|isonline>

サーバーが現在オンラインかどうかを取得します。

### kikan <is-offline|isoffline>

サーバーが現在オフラインかどうかを取得します。

### kikan version

Kikanのバージョンを取得します。

### kikan <server-version|sver>

サーバーのMinecraftバージョンを取得します。

### kikan ip

サーバーのIPを取得します。

### kikan host

サーバーのホストを取得します。

### kikan <protocol|proto>

サーバーのプロトコルを取得します。

### kikan port

サーバーのポート番号を取得します。

### kikan motd <-raw|-clean|-html>

サーバーのMOTDを取得します。引数にraw/clean/html以外を指定した場合もしくは何も指定しなかった場合はデフォルトでcleanなMOTDを取得します。

### kikan mode <cli|tui|toggle>

Kikanのモードを切り替えます。CLIモードのときはこのREADMEにあるコマンドを受け付けて実行し、TUIモードのときは```kikan```を実行するとTUIが起動します。TUIは``Q```キーで終了します。

### kikan update

Kikanを最新のバージョンにアップデートします。

### kikan ping

サーバーのPingを疑似的に取得します。

### kikan help

Kikanのコマンドヘルプを表示します。

## コマンドオプション一覧

### -w, --watch [&lt;SECONDS&gt;]

秒数が指定されている場合その秒数ごとにこのオプションをつけたコマンドを実行します。秒数が指定されていない場合デフォルトで5秒ごとに実行します。CLIモードで継続的に任意のデータを取得し続けることができます。`Q`キーで終了します。

### -h, --help

このオプションをつけたコマンドのヘルプを表示します。

### -v, --version

バージョン情報を表示します。
