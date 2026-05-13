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


「将来ほぼ間違いなく増やすことになる強力な関数候補」
------------------------------
## 🚀 将来的に「確実に増える」SDL/Wrapper関数候補## 1. ジェネレーターの完成に必須となる関数（画像出力）

* sdl.save_png(surface_ptr, path)
* 理由: 画面で数値をいじってメモリ上のサーフェス（キャンバス）に文字を焼き付けた後、最終的にそれを新アトラス画像として「保存」しなければジェネレーターとして完結しません。
   * C++内容: IMG_SavePNG を叩くだけ。
* sdl_wrap.get_font_line_height(font_path, size)
* 理由: フォントごとの「推奨される行間（ラインハイト）」をC++（FreeType/SDL_ttf）側から自動取得するラッパーです。これが無いと、Lua側で文字が上下にはみ出さないための縦幅調整が手探りになります。

## 2. 高級なエフェクト・確認機能（デザイナー向け）

* sdl.set_surface_alpha(surface_ptr, alpha) / sdl.set_surface_color_mod(surface_ptr, r, g, b)
* 理由: アトラスのプレビュー時に、文字の「透明度」や「色合い」をスライダーでリアルタイムに変えて、暗い看板や明るい看板での見え方をシミュレーションするのに絶対欲しくなります。
* sdl.create_outline_surface(...)
* 理由: 文字の周りに「1pxの黒い縁取り（アウトライン）」を自動生成してアトラスに焼き付ける機能です。視認性の高いプロ仕様の看板アトラスを作るために、あなたが「欲しくなる」機能の筆頭です。

------------------------------
## 🛠️ 増えることを見据えた「賢い設計（おもてなし）」
関数が増えること自体は、先ほど設計した sdl_methods[] や sdl_wrap_methods[] の配列の末尾に、「新しい関数名を追加していくだけ」なのでC++の構造的には全く問題ありません。
ただし、テーブルが肥大化してLua側の名前空間が散らかるのを防ぐために、以下の「機能別の入れ子構造」を最初から頭の片隅に置いておくと、将来関数が30個に増えても美しいAPIを維持できます。

minetest.utf8sign  
 ├── set_config() / get_config()  
 ├── sdl  (生ポインタ系：生成、合成、色塗り、[新設] 保存、回転など)  
 └── sdl_wrap  
　　      ├── image (画像解析系：[現在] size、[将来] format、pixelなど)  
　　      └── ttf   (フォント解析系：[現在] width、[将来] line_height、ascentなど)  
  
