sdl および sdl_wrap APIの簡易仕様（設計図）です。
------------------------------
## 📦 1. sdl Namespace （生関数マッピング）
メモリの生ポインタ（Light User Data）を直接やり取りする、ドット絵・動的テクスチャ生成Modder向けの超強力・自己責任APIです。
※安全のため、呼び出しには特権（secure.trusted_mods への登録）を必須とします [INDEX: 11.2]。
## sdl.create_rgb_surface(w, h)

* 概要: メモリ上に指定サイズの真っ新な透明キャンバス（サーフェス）を1から生成します。
* 引数: w (number: 横幅), h (number: 縦横)
* 戻り値: surface_ptr (lightuserdata: サーフェスポインタ) または失敗時 nil

## sdl.blit_surface(src_ptr, dst_ptr)

* 概要: ソース画像のピクセルデータを、ターゲット画像へ超高速に丸ごと貼り付けます。
* 引数: src_ptr (lightuserdata), dst_ptr (lightuserdata)
* 戻り値: なし

## sdl.fill_rect(surface_ptr, x, y, w, h, color_string)

* 概要: キャンバスの指定した四角い範囲を、RGBA色で塗りつぶします（背景や枠線用）。
* 引数: surface_ptr (lightuserdata), x, y, w, h (number), color_string (string: "#RRGGBBAA")
* 戻り値: なし

------------------------------
## 🏷️ 2. sdl_wrap Namespace （Mod制作用カスタムラッパー）
生ポインタを隠蔽し、C++側で安全装置（自動メモリ解放など）を効かせた、全Modderの救世主となる親切ユーティリティです。
## sdl_wrap.get_image_size(path)

* 概要: 指定された画像の縦横ピクセルサイズを一瞬で取得します。
* 引数: path (string: テクスチャファイルへの絶対・相対パス)
* 戻り値: w (number), h (number) の2つの値。読めない場合は nil
* 職人の優しさ: 内部で IMG_Load 後に即座に SDL_FreeSurface を呼ぶため、Lua側はメモリリークを気にする必要がありません。

## sdl_wrap.get_text_width(font_path, size, text)

* 概要: 指定したフォントとサイズで、文字列が最終的に何ピクセルになるかを事前計算します。
* 引数: font_path (string), size (number: フォントサイズ), text (string: 計測したい文字列)
* 戻り値: width (number: ピクセル幅)。エラー時は nil
* 職人の優しさ: 自動改行や文字数縮小などの画面レイアウトを、Lua側から完璧に予測・制御できるようになります。

------------------------------
