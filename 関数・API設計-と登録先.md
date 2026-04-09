2026/04/09

API 名 | サーバー側 | クライアント側 | 用途
-- | -- | -- | --
unicode_utf8_to_codepoints | ✔ | ✔ | UTF‑8 → CP
unicode_codepoints_to_utf8 | ✔ | ✔ | CP → UTF‑8
unicode_length | ✔ | ✔ | 文字数
unicode_iter | ✔ | ✔ | イテレーション
unicode_is_valid_utf8 | ✔ | ✔ | 妥当性チェック
unicode_normalize | ✔ | ✔ | 正規化
unicode_category | ✔ | ✔ | Unicode カテゴリ
unicode_cp_to_atlasglyph | ✔（デバッグ） | ✔（本番） | グリフ生成
unicode_text_to_atlasglyphs | ✖ | ✔ | テキスト描画
unicode_glyph_name | ✔ | ✔ | グリフ名生成
unicode_cache_glyph | ✖ | ✔ | キャッシュ
unicode_ttf_render | ✖ | ✔ | TrueType 描画
unicode_ttf_to_atlasglyph | ✖ | ✔ | TrueType → Atlas
unicode_load_font | ✖ | ✔ | フォントロード
unicode_ttf_metrics | ✖ | ✔ | メトリクス

