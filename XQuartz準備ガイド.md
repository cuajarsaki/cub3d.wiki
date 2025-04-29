1. MacにXQuartzをインストールする<br>
dockerコンテナがウィンドウを持たないため、MacのXサーバーを通してウィンドウ出力を行う。<br>
[https://www.xquartz.org/](https://www.xquartz.org/)<br>
インストール後にMac再起動が必要。<br>

2.  XQuartzを設定する<br>
XQuartzのアプリを起動＞設定＞セキュリティ＞「Allow connections from network clients」にチェックを入れる。<br>
設定後にアプリ再起動が必要。<br>
<img width="567" alt="スクリーンショット 2025-04-29 23 26 47" src="https://github.com/user-attachments/assets/54c62f87-d681-413b-837a-019aef6ce3ff" /><br>

3. ターミナルでxhost設定する<br>
Macのターミナルで下記コマンド実行。<br>
`xhost +localhost
`<br>
4. 通常通りdocker起動<br>