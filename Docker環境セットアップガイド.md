
## 環境の概要

この開発環境は以下のコンポーネントで構成されています：

- **Dockerfile**: Ubuntu 22.04ベースのC言語開発環境を定義
- **docker-compose.yml**: コンテナの実行設定を管理
- **devcontainer.json**: VS Code Remote Containersでの開発をサポート

## 必要条件

以下のソフトウェアをインストールしておく必要があります：

- Docker
- Docker Compose
- Remote - Containers拡張機能 (VS Codeでする場合)

## 環境のセットアップ
### 方法1: コマンドラインから起動
1. Docker環境をビルドして起動
     ```bash
    docker-compose build
    docker-compose up -d
    ```
2. コンテナにアクセス
    ```bash
    docker exec -it linux-dev bash
    ```
3. 作業完了後、環境を停止
    ```bash
    docker-compose down
    ```
![image](https://github.com/user-attachments/assets/f0ff5f64-2811-4bf6-bafb-c0c730ba767b)

### 方法2: VS Codeを使用
1. リポジトリをクローン
    ```bash
   git clone [リポジトリURL]
   cd [リポジトリ名]
   ```
2. VS Codeでフォルダを開く
   ```bash
   code .
   ```

3. コマンドパレットを開く (`F1`キー または `Ctrl+Shift+P`)
4. `Remote-Containers: Reopen in Container`を選択
5. VS Codeが自動的にコンテナをビルドして接続します

## インストール済みのC言語開発ツール

この環境には以下のC言語開発ツールがプリインストールされています：

- **gcc**: C言語コンパイラ
- **gdb**: デバッガー
- **make**: ビルドツール
- **valgrind**: メモリリーク検出ツール
- **clang-format**: コードフォーマッター
- **man-db**: マニュアルページ
- **libc6-dev**: 標準Cライブラリの開発ファイル

## よくある質問

### Q: Docker環境は毎回ビルドする必要がありますか？

A: いいえ。`docker-compose build`は初回、または`Dockerfile`を変更した場合のみ必要です。通常は`docker-compose up -d`のみで十分です。

### Q: ホストマシンとコンテナでファイルはどのように共有されますか？

A: プロジェクトディレクトリ全体がコンテナの`/workspace`ディレクトリにマウントされます。ホスト側で行った変更はすぐにコンテナ内に反映され、その逆も同様です。

### Q: 環境をカスタマイズするにはどうすれば良いですか？

A: 追加のパッケージが必要な場合は、`Dockerfile`を編集し、再度`docker-compose build`を実行してください。

## トラブルシューティング

### コンテナが起動しない場合

```bash
# ログを確認
docker-compose logs

# コンテナを再ビルド
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```