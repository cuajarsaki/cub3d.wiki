# 今回のプロジェクトにおいての運用

## 初期化と基本設定

```c
void *mlx_ptr = mlx_init();  // X-Serverとの接続を確立
void *win_ptr = mlx_new_window(mlx_ptr, width, height, "cub3D");  // ウィンドウ作成
```

## 描画関連機能

### 基本描画（低速）
```c
mlx_pixel_put(mlx_ptr, win_ptr, x, y, color);  // 1ピクセル描画
mlx_string_put(mlx_ptr, win_ptr, x, y, color, "text");  // テキスト描画
```

### イメージ操作（高速・推奨）
```c
// イメージ作成
void *img_ptr = mlx_new_image(mlx_ptr, width, height);
char *img_data = mlx_get_data_addr(img_ptr, &bpp, &size_line, &endian);

// 直接メモリに書き込み (ピクセル設定の例)
*(unsigned int*)(img_data + (y * size_line + x * (bpp / 8))) = color;

// 描画
mlx_put_image_to_window(mlx_ptr, win_ptr, img_ptr, 0, 0);

// 後処理
mlx_destroy_image(mlx_ptr, img_ptr);
```

### テクスチャ処理
```c
// XPMファイルからテクスチャ読み込み
void *texture = mlx_xpm_file_to_image(mlx_ptr, "texture.xpm", &width, &height);
char *texture_data = mlx_get_data_addr(texture, &bpp, &size_line, &endian);

// 使用後のクリーンアップ
mlx_destroy_image(mlx_ptr, texture);
```

## イベント処理

### キーボード操作
```c
// キー入力検出（キーを離した時）
mlx_key_hook(win_ptr, key_handler, param);

// キー入力検出（より詳細な制御）
mlx_hook(win_ptr, KeyPress, KeyPressMask, key_press_handler, param);
mlx_hook(win_ptr, KeyRelease, KeyReleaseMask, key_release_handler, param);
```

### マウス操作
```c
// マウスクリック検出
mlx_mouse_hook(win_ptr, mouse_handler, param);

// マウス移動検出（ボーナス機能用）
mlx_hook(win_ptr, MotionNotify, PointerMotionMask, mouse_move_handler, param);
```

### ウィンドウ管理
```c
// ウィンドウ再表示イベント
mlx_expose_hook(win_ptr, expose_handler, param);

// ウィンドウ閉じるボタン（×）検出
mlx_hook(win_ptr, DestroyNotify, StructureNotifyMask, close_handler, param);
```

### メインループ
```c
// ゲームループの開始
mlx_loop_hook(mlx_ptr, game_loop, param);  // フレーム間処理
mlx_loop(mlx_ptr);  // イベント処理の無限ループ
```

## レイキャスティング実装のヒント

1. **ダブルバッファリング**：一度にフレーム全体を描画し、完成したらウィンドウに表示

2. **効率的なレンダリング**：
   - `mlx_pixel_put` の代わりにイメージバッファを直接操作
   - 壁の垂直ラインごとに1回のレイキャスト計算

3. **テクスチャマッピング**：
   - 方角に応じて適切なテクスチャを選択（北・南・東・西）
   - レイの衝突点からテクスチャのX座標を計算
   - 壁の高さに合わせてテクスチャをスケーリング

4. **イベント処理**：
   - WASD：プレイヤー移動
   - 矢印キー：視点回転
   - ESC：終了

5. **クリーンアップ**：
   - 適切なタイミングでリソース解放
   - `mlx_destroy_image` と `mlx_destroy_window` の使用

## コールバック関数の基本形

```c
// キー入力ハンドラ
int key_handler(int keycode, void *param)
{
    t_data *data = (t_data *)param;
    
    if (keycode == ESC)
        exit_game(data);
    else if (keycode == W)
        move_forward(data);
    // 他のキー処理...
    
    // 画面再描画
    render_frame(data);
    return (0);
}

// メインループ処理
int game_loop(void *param)
{
    t_data *data = (t_data *)param;
    
    // ゲーム状態更新
    update_game_state(data);
    
    // 画面描画
    render_frame(data);
    
    return (0);
}
```
---------------
## ⭐機能一覧⭐

### 初期化・設定
- `void *mlx_init(void)`: ライブラリを初期化し、X-Serverとの接続を確立
- `int mlx_get_screen_size(void *mlx_ptr, int *sizex, int *sizey)`: スクリーンのサイズを取得

### ウィンドウ管理
- `void *mlx_new_window(void *mlx_ptr, int size_x, int size_y, char *title)`: 新しいウィンドウを作成
- `int mlx_clear_window(void *mlx_ptr, void *win_ptr)`: ウィンドウをクリア
- `int mlx_destroy_window(void *mlx_ptr, void *win_ptr)`: ウィンドウを破棄

### 基本描画
- `int mlx_pixel_put(void *mlx_ptr, void *win_ptr, int x, int y, int color)`: 1ピクセルを描画
- `int mlx_string_put(void *mlx_ptr, void *win_ptr, int x, int y, int color, char *string)`: 文字列を描画
- `void mlx_set_font(void *mlx_ptr, void *win_ptr, char *name)`: フォントを設定

### イメージ操作
- `void *mlx_new_image(void *mlx_ptr, int width, int height)`: 新しいイメージを作成
- `char *mlx_get_data_addr(void *img_ptr, int *bits_per_pixel, int *size_line, int *endian)`: イメージデータのアドレスを取得
- `int mlx_put_image_to_window(void *mlx_ptr, void *win_ptr, void *img_ptr, int x, int y)`: イメージをウィンドウに表示
- `int mlx_destroy_image(void *mlx_ptr, void *img_ptr)`: イメージを破棄
- `unsigned int mlx_get_color_value(void *mlx_ptr, int color)`: RGB色をX11フォーマットに変換

### テクスチャ
- `void *mlx_xpm_to_image(void *mlx_ptr, char **xpm_data, int *width, int *height)`: XPMデータをイメージに変換
- `void *mlx_xpm_file_to_image(void *mlx_ptr, char *filename, int *width, int *height)`: XPMファイルをイメージに変換

### イベント処理
- `int mlx_loop(void *mlx_ptr)`: イベント待機ループを開始
- `int mlx_loop_end(void *mlx_ptr)`: ループを終了する
- `int mlx_loop_hook(void *mlx_ptr, int (*funct_ptr)(), void *param)`: ループごとに呼び出す関数を設定
- `int mlx_key_hook(void *win_ptr, int (*funct_ptr)(), void *param)`: キーボードイベントハンドラを設定
- `int mlx_mouse_hook(void *win_ptr, int (*funct_ptr)(), void *param)`: マウスボタンイベントハンドラを設定
- `int mlx_expose_hook(void *win_ptr, int (*funct_ptr)(), void *param)`: 再描画イベントハンドラを設定

### 高度なイベント処理
- `int mlx_hook(void *win_ptr, int x_event, int x_mask, int (*funct)(), void *param)`: X11イベントに対する汎用ハンドラを設定
- `int mlx_do_key_autorepeatoff(void *mlx_ptr)`: キーの自動リピートを無効化
- `int mlx_do_key_autorepeaton(void *mlx_ptr)`: キーの自動リピートを有効化
- `int mlx_do_sync(void *mlx_ptr)`: X-Serverと同期

### マウス操作
- `int mlx_mouse_get_pos(void *mlx_ptr, void *win_ptr, int *x, int *y)`: マウス位置を取得
- `int mlx_mouse_move(void *mlx_ptr, void *win_ptr, int x, int y)`: マウスカーソルを移動
- `int mlx_mouse_hide(void *mlx_ptr, void *win_ptr)`: マウスカーソルを非表示
- `int mlx_mouse_show(void *mlx_ptr, void *win_ptr)`: マウスカーソルを表示

### メモリ管理
- `int mlx_destroy_display(void *mlx_ptr)`: ディスプレイ接続を破棄（リソースを解放）

### カラー操作
- 色は通常0xRRGGBB形式の整数値で表現（例: 0xFF0000は赤色）
