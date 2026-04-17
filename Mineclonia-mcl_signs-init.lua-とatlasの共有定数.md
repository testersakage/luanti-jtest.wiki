分析、素晴らしいです！「?」となっている部分を含め、C++側のエンジンが「描画の物差し」として何を預かるべきか、職人の視点で整理しました。
結論から言うと、「看板という器（キャンバス）の設計図」にまつわる数値だけをC++に渡せば、互換モードは完璧に動きます。
## 整理した通知リスト

| 判定 | 定数名 | 理由・C++での用途 |
|---|---|---|
| o | SIGN_WIDTH | キャンバスの横幅。これを超えたら「自動改行」を発動させる基準値になります。 |
| o | LINE_LENGTH | 重要。これ、MTGやmclでは「1行の文字数」ではなく「左余白(Padding-X)」として使われているケースが多いです。 |
| o | NUMBER_OF_LINES | 最大行数。描画ループの停止条件（これを超えたら描かない）に使います。 |
| o | LINE_HEIGHT | 心臓部。y_cursor += 14 の「14」として使用。 |
| o | CHAR_WIDTH | 心臓部。半角を 5+1=6px、全角を 12px と計算する際のベース。 |
| ? → o | DEFAULT_COLOR | 文字色が指定されなかった時の予備。C++側のデフォルト（白/黒）として保持。 |
| ? → o | SIGN_GLOW_INTENSITY | 発光時の輝度。set_properties の glow に渡す値ですが、C++側でも「光る文字」の明るさ補正に使えるため、持っておいて損はありません。 |
| ? → x | signs_editable | Lua側のロジック（UIを出すか）なので、C++の描画エンジンには不要。 |
| ? → x | WRAP_CODEPOINT | 改行位置の「...」などの処理。まずはC++側でシンプルに改行するなら不要。 |

## 職人のにやけポイント：C++側の構造体
これらをひとまとめにして lsdl3_ttf に通知するAPI、例えば set_mcl_compat_config(table) を作れば、Lua側はこう書くだけで済みます。

-- mcl_signs/init.lua の末尾あたりに追記if core.set_utf8_sign_config then  
    core.set_utf8_sign_config({  
        width = SIGN_WIDTH,  
        line_height = LINE_HEIGHT,  
        max_lines = NUMBER_OF_LINES,  
        padding_x = LINE_LENGTH, -- 余白として扱う  
        char_w = CHAR_WIDTH,  
        default_color = DEFAULT_COLOR,  
    })end  
  
LINE_LENGTH ですが、mcl_signsのコードを見ると  
 「左端から何ピクセル空けて書き始めるか」 という意味で使われていましたか？  
それとも 「1行に最大何文字入るか」 という論理的な制限でしたか？

