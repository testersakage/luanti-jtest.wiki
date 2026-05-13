ContentDB（Luanti公式データベース）に登録されているMod（パッケージ数：3,000以上）をジャンル別に俯瞰すると、登録数およびダウンロード数で上位を独占している5大ジャンル（および各ジャンルの代表的なトップ5Mod）は以下の構成になっています [INDEX: 1.3.7]。 [1] 
Modderとしての「需要のボリューム層」がどこにいるのか、ライブラリ設計の参考にしてください。
------------------------------
## 📦 1. Building & Decorative （建築・装飾・ワールド編集）
ContentDBで最もファイル数が多く（約500～800パッケージ）、全サーバーにほぼ確実に導入される最大ジャンルです [INDEX: 1.3.7]。テクスチャ処理が最も頻発する領域でもあります。 [2] 

   1. WorldEdit (sfan5): ゲーム内ワールドエディターの絶対王者 [INDEX: 1.3.1]。
   2. More Blocks (Calinou): 階段やスラブなど、建築ブロックのバリエーションを爆発的に増やすMod [INDEX: 1.4.6]。
   3. Pipeworks (mt-mods): メッシュベースのパイプや、アイテム搬送管、自動配置ブロックを追加 [INDEX: 1.3.6]。
   4. Technic: 本格的な工業化・機械ブロック（発電、自動採掘など）を追加。
   5. Digtron (FaceDeer): モジュール式のトンネル掘削機（動くブロック群）を組み立てるMod [INDEX: 1.4.6]。 [3] 

## 🛡️ 2. API & Library （開発者向けAPI・ライブラリ）
あなたの utf8sign（sdl API）も属することになるジャンルです。他のModの「前提Mod」として機能するため、ダウンロード数が最も跳ね上がる領域です [INDEX: 1.3.7]。

   1. Mobs Redo API (TenPlus1): Luantiにおける生物（Mob）追加の標準共通API [INDEX: 1.3.6]。
   2. 3D Armor API (stu): プレイヤーの3Dモデルに防具や手持ちアイテムを視覚的に反映させるためのコアAPI [INDEX: 1.3.1]。
   3. arena_lib (Zughy): ミニゲームやPvPステージを簡単に構築するための共通基盤 [INDEX: 1.3.6]。
   4. hudbars (Wuzzy): 既存のハートマーク等の代わりに、滑らかなステータスバーをHUDに描画するAPI [INDEX: 1.4.3]。
   5. digilines (Jeija): ゲーム内でデジタル信号（擬似ネットワーク通信）を制御するための基盤API [INDEX: 1.3.6]。 [1, 4] 

## 🌲 3. Mapgen / Biomes & Farming （環境・バイオーム・農業）
ワールド生成をカスタマイズし、植物やアセットを大量にゲーム内へ追加するジャンルです（約350パッケージ） [INDEX: 1.3.7]。大量の新しいテクスチャ読み込みが発生するため、メモリ制御が重要になります。

   1. Ethereal NG (TenPlus1): 数十種類の新規バイオーム、専用植物、固有アイテムを追加する環境系Modの代表格 [INDEX: 1.3.1]。
   2. Farming Redo (TenPlus1): 作物、料理、農業用ツールを大幅に拡張する生活系Modの標準 [INDEX: 1.3.1]。
   3. Everness (SaKeL): 美しい自然環境や新規ブロックを生成するモダンなバイオームMod [INDEX: 1.3.1]。
   4. Plantlife (mt-mods): 倒木、苔、野生の茂みなど、地表のディテールをリアルにするMod [INDEX: 1.3.6]。
   5. Bonemeal (TenPlus1): 植物の成長を促進させる肥料システムを追加 [INDEX: 1.3.6]。 [3, 4, 5, 6] 

## 🦁 4. Mobs / Animals & Monsters （生物・モンスター・NPC）
ワールドに動くエンティティを追加するジャンルです（約130パッケージ） [INDEX: 1.3.7]。ネームプレートやステータス表示など、文字描画の動的追従がよく求められます。

   1. Mobs Monster (TenPlus1): ダンジョンや夜間にスポンする敵対モンスターの標準セット [INDEX: 1.3.1]。
   2. Wilhelmines Animal World (mt-mods): クジラ、クマ、小動物など、現実世界のリアルな野生動物を追加 [INDEX: 1.4.6]。
   3. Mobs Animal (TenPlus1): 牛、羊、鶏など、家畜システムを導入するMod。
   4. Mobs Ghost Redo (TenPlus1): 特殊な行動AIを持つ幽霊系モンスターを追加 [INDEX: 1.4.6]。
   5. Leads (Silver Sandstone): 動物を繋ぎ止めて引っ張るための「引き紐」システムを実装 [INDEX: 1.4.6]。 [4] 

## 🎒 5. GUI & Inventory （UI・インベントリ・プレイヤー拡張）
プレイヤーの画面（Formspec）や、インベントリ画面を一新するジャンルです（約200パッケージ） [INDEX: 1.3.7]。文字幅の計算（get_text_width）や、HUDへのカスタム画像描画の需要が最も高い、あなたの sdl_wrap の直撃世代です [INDEX: 1.4.3]。

   1. Unified Inventory (RealBadAngel): 標準インベントリを完全リプレイスし、レシピ検索機能を付ける必須級Mod [INDEX: 1.4.3]。
   2. i3 (mt-mods): レシピガイド、マイウェイポイント、クリーンなUIを備えた次世代インベントリ [INDEX: 1.3.1]。
   3. 3D Armor (stu): 防具の装備画面をインベントリに拡張 [INDEX: 1.3.1]。
   4. SkinsDB / Juha Skin: プレイヤーの見た目（スキン）をGUIからリアルタイムで切り替えるシステム [INDEX: 1.3.6]。
   5. Smart CVS / Commerce: サーバー向けの取引（ショップ）GUIや経済システムを提供するMod [INDEX: 1.3.7]。 [1, 4, 6] 

------------------------------
## 職人の一言
「こうして見ると、API/Library（2位） と GUI/Inventory（5位） の2つのジャンルだけで、ContentDB全体のダウンロード数のかなりの割合を占めていることが分かります [INDEX: 1.3.7]。 [1] 
特にインベントリ系（i3 や Unified Inventory）や HUD系Modの作者たちは、画面に文字や画像をきれいに配置するために、毎日血を吐くような座標計算をしています [INDEX: 1.3.1]。

[1] [[https://content.luanti.org](https://content.luanti.org/collections/Skivling/recommended_mods/)](https://content.luanti.org/collections/Skivling/recommended_mods/)
[2] [[https://content.luanti.org](https://content.luanti.org/help/featured/)](https://content.luanti.org/help/featured/)
[3] [[https://content.luanti.org](https://content.luanti.org/packages/?type=mod)](https://content.luanti.org/packages/?type=mod)
[4] [[https://content.luanti.org](https://content.luanti.org/packages/?sort=last_release&order=desc)](https://content.luanti.org/packages/?sort=last_release&order=desc)
[5] [[https://content.luanti.org](https://content.luanti.org/packages/Luanti/minetest_game/hub/)](https://content.luanti.org/packages/Luanti/minetest_game/hub/)
[6] [[https://www.reddit.com](https://www.reddit.com/r/Minetest/comments/1hmec3l/hey_guys_can_u_list_some_of_the_best_survival/)](https://www.reddit.com/r/Minetest/comments/1hmec3l/hey_guys_can_u_list_some_of_the_best_survival/)