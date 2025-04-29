1. MacにXQuartzをインストールする
dockerコンテナがウィンドウを持たないため、MacのXサーバーを通してウィンドウ出力を行う。
[https://www.xquartz.org/](https://www.xquartz.org/)
インストール後にMac再起動が必要。

2.  XQuartzを設定する
XQuartzのアプリを起動＞設定＞セキュリティ＞「Allow connections from network clients」にチェックを入れる。
設定後にアプリ再起動が必要。
<img width="567" alt="スクリーンショット 2025-04-29 23 26 47" src="https://github.com/user-attachments/assets/54c62f87-d681-413b-837a-019aef6ce3ff" />

3. ターミナルでxhost設定する
Macのターミナルで下記コマンド実行。
`xhost +localhost
`
4. 通常通りdocker起動