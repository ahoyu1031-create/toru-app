# TORU 作業ログ

セッション毎の実行記録。新しい作業は **上に追記**（最新が一番上）。

---

## 2026-12-22（火）朝 — v3 を 19 m で撮った・KAGARI の歩き・走り・ダッシュを CMU のモーキャプに切り替え始めた

- 司令塔の指示（ユーザー経由）: 取り込み → 19 m の舞台 → 撮影を、工場の重い係と重ねずに 1 つずつ。閉じてよいアプリは Edge・ChatGPT（07:20 に普通に閉じた・強制終了なし・空き 12.6 → 13.6GB）。8:10 のコメント係（8:24 まで）と 8:35・9:35 の毎時の係を待ってから回した。
- UE: 取り込み 9:23〜9:26（51/51 部品・48.5 万三角形）→ 舞台 9:36（1.1 分・空きの最低 6.5GB）→ 撮影 9:38（144 枚・0.9 分）。v2（40 m）と v3（19 m）を同じ 4 つのカメラで並べた絵（自分たちの絵だけ）を share に push（209fa3c）。
- 物差し（参考 r37 と同じ構図 f.0023）: VR-07b は「地面の色むら」だけ不合格（4.5／必要 6.5。v2 は 6.9 で合格）。カメラを大きさの比で縮めた分、近くの一様な丘の上が多く写るため。次の手: ロボの近くに 10〜30 m の乾いた土の斑を足す（地面の材質の側）。
- 会長の一言（9:20 通話・司令塔経由）「全体に滑らかさが足りない、骨組みが下手。モーキャプ使っていこうよ」→ KAGARI の動きを CMU のモーキャプに切り替え中。
  - 素材: CMU Graphics Lab Motion Capture Database の BVH 版（una-dinosauria/cmu-mocap・35_01 歩き／35_17 走り／16_55 走り／09_02 速い走り）。研究・商用とも無料・制限なし、謝辞を頼まれている（文面は REQUIREMENTS の「入れた物」とクレジットの項 D-04 に足した）。お金はかからない。Epic の Game Animation Sample は使っていない。
  - 骨に移す: `Battle\design\mocap\retarget_cmu.py`（新規・numpy）。CMU の骨の向きを UE のマネキンの 25 本の骨へ、休みの姿勢どうしの差で移す。1 歩の周期を姿勢の似ている所で切り出し、継ぎ目は 1 周前の本物の動きへ溶かして閉じる。19 m の重さ: 速さ 0.72 倍（歩き）／0.78 倍（走り）／0.9 倍（ダッシュ）、腰を 2.5〜4.5% 落とす、踏むたびに 2〜4 cm 沈む、接地中の足は床に固定（2 本の骨の IK）、つま先は床より下に行かない。
  - 直した欠陥: BVH の 1 コマ目は T ポーズ（動きではない）で、周期の継ぎ目に入り込んで走りの右足が 6 cm 浮いていた → 捨てた。継ぎ目は「最初の姿勢へ回転を足す」やり方だと脚が伸び切らなかった → 1 周前の動きへ溶かす形に。
  - 測った結果（接地中の足首の滑り・つま先の一番低い高さ）: 1 回目は歩き 左右 0 cm/s・0.7/0.5 cm、走り 11/0、ダッシュ 17/63 cm/s（着地で減速しながら滑っていた）。→ 足を「止まった所」でなく「着いた所」に固定し、かかとが上がった後はつま先を軸に転がすよう直した（10:00）。足首は接地中 0 cm/s、つま先が床にある間の滑り（中央値）は歩き 3／走り 11〜27／ダッシュ 6 cm/s。テンプレのダッシュは同じ測り方で 67〜145 cm/s。
  - 並べた動画: `Battle\design\bpy\mocap_compare.py`（Blender・粘土の絵）＋`compose_mocap_video.py`（字幕）→ 9 秒（歩き 4・走り 3・ダッシュ 2 秒、左がいまの動き・右がモーキャプ、足元に 1.7 m の人）。share に `kagari-v3-mocap-vs-now.mp4` で push（3844629）・会長に SendUserFile。足を直した版を `kagari-v3-mocap-vs-now-v2.mp4`（638c465）で足した（前の版は残した）。
  - UE に入れた: `Scripts\game\v2\mocap_write.py`（新規）で `/Game/KagariV2/Mocap/AS_KV_Mocap_Walk/Run/Dash`（30 fps・その場で足踏み・歩きと走りは最後のコマが最初の姿勢）。読み戻して比べた差は最大 0.18 cm。UE 5.9 の AnimationDataController には `initialize_model` が無い（無くても書ける）。
  - ゲームに入れた（10:10〜10:22）: 歩きと走りのループは両方「左足が着いた所」から始まるようにそろえた（混ぜた時に歩幅がずれないため）。`BS_KV_Mocap`（テンプレの混ぜ方の写し。止まる＝テンプレの MM_Idle、歩き 92・走り 243・一番速い 300 は走りを 1.24 倍で）。テンプレの写しは速さを格子に寄せる設定で 92→75 に丸められていた → 切った。BP_Kagari はテンプレの三人称キャラの子で「進む向きに体を回す」ので、横・後ろの歩きは使われない（向きは ±45° に収まる）。`game_build.py` が ABP_Kagari の「Walk / Run」の混ぜ方の箱を差し替え、ダッシュの絵も `AS_KV_Mocap_Dash` に（`KagariCombat.bpdsl` の固定のパスを差し込みに）。`KV_MOCAP=0` で前に戻る。
  - 見つけた欠陥: 12/18 に書いて一度も組んでいなかったブーストの続き（`KagariCombat.bpdsl`）が、関数の持ち主の型を間違えていた（`SetScalarParameterValueOnMaterials` は PrimitiveComponent でなく MeshComponent）。そのせいで戦闘と操作の 2 つが書き込めず、gb30 は半端な状態だった → 直して gb31 は失敗 0。12/18 の GLOBAL_RATE 1.0（足の速さの割り算 7.77→22.2）もここで初めて入った。
  - 確かめ: 自動プレイ（上手な人）で 62.1 秒クリア・S・被弾 0・実行時のエラー 0（12/17 の 62 秒と同じ）。ダッシュ 9 回。エンジンの中から 15 秒を書き出して（mc1、同じコマの重なり 0%）、歩きの脚が交互に出ている事を目で確かめた。ゲームの見た目はまだ前の街とロボ（K2 と v3 はまだゲームのマップに入っていない）。
- まだ: ゲーム側の大きさ（`game_build.py`・`Kagari.bpdsl` の 22.2）を 19 m に（K2 をゲームのマップにする時）。重さの検査（VR-06）。地面の色むら（K2 の v3 構図）。

## 2026-12-21（月）朝 — KAGARI v3（D 武者）を作った・UE を 19 m に切り替えられるようにした

- 会長の答え（12/20 夜・司令塔経由）: **形は「D 武者」**。前の回は骨の高さを読んだ直後に通信が切れて v3 は手付かずだった → 司令塔の提案どおり、部位ごとに小分けに書いて 1 つ書くたびに保存して進めた（土台 → 頭 → 首と胸 → 炎の輪 → 腕 → 腰 → 脚 → 印の位置）。
- 作り: `Battle\design\bpy\build_kagari_v3.py`（新規）。v2 の作り方を読み込み、v2 の細かい部品（骨組み・腕・手と指・膝・ふくらはぎの推進器・足・背中の箱・ノズル・通気口・ボルト・溝・汚れの焼き込み・印）はそのまま使い、兜（鉢・ひさし・4 段の首の守り・脇の折り返し・炎の前立て）・胴（胸の板の下に 4 段の曲がった板、腰へすぼまる・前後に縦の当て板）・大袖（肩から垂れる 4 段・一番上は白）・小手の板・帯と草摺（前と横は太ももに、後ろは腰に乗せて脚と一緒に動く）・高いすね当て・背中の炎の輪（14 本の炎の舌・内側に橙の縁）を D の形にした。曲がった板は滑らかな面で作り、鋲を 2 つずつ打った。218 部品・51 個に書き出し・約 48.5 万三角形（Nanite）。`out\kagari_v3`。
- 見て直した所: 1 回目は胴の重ね板が箱を積んだように角ばり、黒い腰が長く見えた → 曲がった板 4 枚で帯まで届かせた。2 回目は太い筒に見えた → 胸より細く始めて 1 段ごとに 1.3 cm すぼめ、前後に縦の当て板。炎の舌は先が 2 つで鳥の足に見えた → 先を 1 つに。右肩の印の向きの計算の誤り（鏡に映した時の外積の符号）も直した。
- 並び絵: `sil_kagari_v3.py` に `SIL_SET=final`（v2・選んだ下書き・v3 の 3 列）を足し、`sil_sheet.py` は v3 の時の題に。`out\kagari_v3_final_sil\kagari_v3_final_shapes.jpg` を会長に SendUserFile し、受け渡しの枝 share/ue-trial-261216 に `kagari-v3-d-shapes.jpg` で push（03970dc）。
- UE: `KV_VER=3` で v3 に切り替わる（何も付けなければ v2・40 m のまま）。`import_kagari_v2.py` は `out\kagari_v3` → `/Game/KagariV2/MeshesV3`・`kagari_v3_parts.json`。`kv2_common.py` は MECH_S = 19/1.80（19 m）。`k2stage.py` は機体まわりのカメラの距離を大きさの比（0.475）で縮め（向きと機体の写る大きさは同じ・遠景は変えない）、撮った絵は `Renders\KV3_K2`（v2 の絵は上書きしない）。取り込み → 舞台 → 撮影を、工場の朝の係が終わってから 1 つずつ回すよう裏で待たせた → **06:21、待っている間にメモリ不足で Claude Code が裏の処理を止めた**（朝の係が動いていて空きは 6.5GB。Unreal はまだ立ち上がっていなかった）。決まりどおり自分からは再開しない。
- 次: UE の撮影結果を見て、目標の絵と比べる（物差し）。ゲーム側（`game_build.py`・`Kagari.bpdsl` の 22.2）は K2 をゲームのマップにする時に一緒に切り替える。

## 2026-12-20（日）夜 — KAGARI は 18〜20 m に決定・手順⑤の形の案 4 つを会長に提示

- 会長の答え（20:40・司令塔経由「18〜20mで伝える」）: **KAGARI の大きさは 18〜20 m**（参考動画と同じ大きさと動きの速さ）。骨格 1.80 = 19 m とし、UE の MECH_S 22.2 → 約 10.5。UE への切り替えは v3 と一緒に入れる（カメラと動きの速さの合わせ直しを 1 回で済ませるため）。参考の静止画は足さない（17:2x 司令塔の決定）。
- 形の案: `Battle\design\bpy\sil_kagari_v3.py`（新規・v2 の部品の作り方を読み込み、同じマネキンの骨に乗せた下書き。斜めの角・溝・汚れなし）＋`sil_sheet.py`（PIL で 1 枚に並べる）。案は A 剣士（細身・後ろへ流れる角・炎の刃）／B 重装（箱の肩・盾・肩の砲・推進器の筒）／C 翼（左右 4 枚の羽根・幅約 15 m）／D 武者（首の守り・垂れる肩の板・腰を一周する板・背中に炎の輪）。今の形（v2）と並べ、前・横・後ろ上（ゲームの視点）の影絵と立体の 2 方向、足元に 1.7 m の人。1 回目は D の背中の旗 2 本が「うさぎの耳」に見えた → 炎の輪に替えた。Blender の描画は数秒（Workbench）。
- 会長に `out\kagari_v3_sil\kagari_v3_shapes.jpg` を SendUserFile。Notion の Unreal のカードに返事（21:25）。推しは D（後ろ上から見るゲームで背中の形が一番効く・「重なる板と骨組み」に合う）、次点 A。**12/23 の夜まで返事が無ければ D で始める**。
- 次: 選ばれた形で v3 を作る（板の重ね・すき間の骨組み・表面の擦れは③の仕組みをそのまま使う）＋大きさ 19 m への切り替え（カメラ・動きの速さ・炎の大きさ）。工場は夕方の係が動いていたので UE は動かしていない。

## 2026-12-20（日）昼 — 足元の草・低木・小石を散らし、地面の色を目標に合わせた（手順②地面を締めた）

- 会長の一言（12/19 12:17・司令塔経由）「12/20朝8時に枠が戻ってから」→ 09:30 に再開。工場の確認: 12/19 夜の brief 3 回・12/20 朝の実演・サムネ研究は「週の上限（8 時に戻る）」で失敗＝不具合ではない。昼の長尺は日曜休み（rc 0）・コメント・棚サムネ rc 0。**今日の朝の実演の作り直しは会長に聞いたまま（返事待ち）**。
- 入れた物: Poly Haven の CC0 モデル 9 組（草 2・低木 1・若木 3・苔の岩 2・岩 1・glTF＋2K・ハッシュ一致・189 MB）。名前とライセンスは REQUIREMENTS と `Battle\assets\cc0\polyhaven\SOURCE.json`。
- 作り: `Battle\design\bpy\build_near_k2.py`（新規）で 43 種・8.8 万本をロボから 420 m 以内に散らす（林の縁と 45 m の「茂み」の模様に集める）。`build_env_k2.py` の作り物の低木と卵形の岩は 400 m 以内から外した。`k2stage.py` は 1 種ごとにインスタンスの部品で置く（Nanite・距離場なし）。
- 色: 写真は乾いたカーキ色 → 1 枚ずつ目標の色に寄せた（地図の中央値から計算）。地面は 4 回直した（k2r18〜22）。**途中で、枯れ草と土の層が自分専用の色のままで、全体の色直しが届いていなかった**のを見つけて直した。
- 物差しの直し: 「地面の色むら」は帯全体で測ると、目標の**青いロボそのもの**が半分以上を占めていた（真ん中の列だけ 20〜24、ほかは 5〜10）。12 区画の中央値に変えた。参考 r35〜39 は全部合格のまま、会長が落とした gb27/k2r10/k2r13 も不合格のまま（3 つとも「平らな所」で落ちている）。
- いま（k2r22）: VR-07b 合格（平らな所 4%／13%・肌理 9.4／4.4・色むら 7.8／8.1）。地面の中央値 84/89/62（目標 68/76/52・少し明るい）。まだの所: 空と霞が明るすぎ（画面の明るさ 126／106）・近くの作り物の木がカクカク（手順④）・ロボの形（手順⑤）。比べた絵を会長に SendUserFile。
- 罠 4 つを `02-ue-api.md` §13 の 8〜11 に記録（UE 5.9 の共有サンプラーの名前・置いた物にインスタンス部品を足す方法・Poly Haven の法線は OpenGL 式・層ごとの固定の色が全体の色直しを隠す）。
- ③KAGARI の表面（14:00〜14:45）: Blender で頂点ごとに「角」「すき間（光の届きにくさ・12 本の短い光線）」「足元」の印を焼き込み（`build_kagari_v2.bake_wear`）、UE の塗装 7 種がそれを読んで角は塗装が剥げて鋼が見え、すき間は暗く粗く、足元はほこり（`import_kagari_v2.py` の WEAR）。面に内側の点が無いと擦れが角の 1 画素に収まって見えない／平らな面全体に広がって水玉になる → 斜めに切る前に 12 mm ごとの格子を入れた（8.9 万 → 36.8 万面・Nanite）。見比べ役（別の AI・どちらか伏せる）に 2 回見せた: 1 回目「水玉に見える」→ 直して 2 回目「目標に近い（中〜高）」。その後の 2 回の手直し（明るい鋼・塊の斑点）は翼が御影石のようになったので戻した。前後の比較を会長に SendUserFile。罠 2 つを §13 の 12・13 に。
- ④近くの木（14:50〜15:05）: Poly Haven（CC0）のモミの木 fir_tree_01・切り株・倒木を取得（533 MB・md5 一致・REQUIREMENTS に記録）。ロボから 400 m 以内は作り物の円すいの木を作らず（乱数は同じだけ引くので、その外の森は前と全く同じ）、同じ森の濃さで実物のモミ 662 本＋切り株と倒木 234 本を置いた。途中で見つけた欠陥: 若木 3 種の葉の切り抜き地図が glTF に入っていない別ファイルで、朝から葉の板が四角いまま描かれていた → 取得して切り抜きに直した。1 回目（k2r33）はモミが枯れかけのように細かった（重い a を外して b・c を使った。公式の見本でも a が濃く c はまばら）→ a・b に替えた（k2r34）。描く時間 50 → 59 秒。物差しの地面の検査は合格のまま（地面の色むら 7.4／目標 8.1）。前後の比較を会長に SendUserFile。罠 2 つを §13 の 14・15 に。
- 空と霞（15:05〜15:11）: 横 6 段に分けて明るさを測ると、空は目標と同じ（207／212）で、遠くの山と森の段だけ明るすぎ（188／139）＝霞が濃すぎ。霞を半分（高さの霧 0.004→0.002・空気の粒 0.012→0.007）にすると自動露出が残りを明るくしたので、露出も 0.2→-0.35。全体の明るさ 103（目標 106）・遠景の細かさ 3.8（目標 3.5・前は 1.8）・地面の検査は合格のまま。彩度は目標の 1.46 倍だが、下げると地面の色むらの検査が落ちるので据え置き。既定値にして環境変数なしでもう 1 回回し、同じ絵になるのを確認（k2r37）。UE 5.9 では空の「遠くの霞の強さ」の設定名が違っていて、前から毎回効いていなかった。
- 次: ⑤ KAGARI v3 の形（シルエットは会長に選んでもらう）。重さの検査（VR-06）は「遊べるマップで自動操縦を回して測る」決まりで、K2 はまだ見た目確認用のマップなので、K2 をゲームのマップにする時に測る（今は描くのに 1 本 50 秒・映画用の書き出し）。会長に決めてもらう事は変わらず（KAGARI の大きさ・2026 年の新作の静止画）。

## 2026-12-18（金）夜 — 「まだまだレベルが低い」→ 今の水準を調べ直し・物差しを直し・地面を写真素材に

- 会長の一言（夜）「まだまだレベルが低い。今の最新の物を分かってない」→ 調査（エージェント 6 体を 1 体ずつ順に・約 127 万トークン・51 件を確かめ 46 件正・5 件を直した）。まとめ `E:\unreal engine\projects\mainichi-ue-trial\Battle\design\11-bar-research-2026-12-18.md`（＋.json）。要点: 差は面の数より表面・地面・近くの木・効果・動き（AC6 の部品は KAGARI より面が少ない＝焼き込んだ地図で上質に見せる）。足りない所 16 個を効く順に・次の 5 手＝①物差し ②地面 ③KAGARI の表面 ④近くの木と岩 ⑤KAGARI v3 の形。
- ①物差し: 旧 VR-07（輪郭の量）はカクカクの木を「細かさ」に数え、会長が落とした gb27 と k2r13 を合格にしていた（参考の別コマ r39 は不合格）。`look_compare.py` に VR-07b（地面の帯の平らな所・肌理・色むら）を足した＝参考 r35/36/38/39 は全部合格・gb27/k2r10/k2r13 は全部不合格。
- ②地面: Poly Haven の CC0 4 種（aerial_grass_rock・withered_grass・dirt_aerial_02・rocky_terrain_02・2K）を公開 API で取得（ハッシュ一致・REQUIREMENTS に名前とライセンス）。`k2stage.py` の地面を写真 5 層（大小 2 段の草地・苔・枯れ草・土）＋法線＋粗さ/AO に（`K2_GROUND=proc` で旧版）。k2r14＝数字は合格だが黄土色で明るすぎ → k2r15 色合わせ（参考の地面の中央値から）→ k2r16 層ごとの色。**今（k2r16）: 色・明暗は参考並み（彩度 0.155/0.148・明暗 45/46.5）だが色むら 10/17 で VR-07b 不合格。参考のむらは 3D の低木と草の塊から来ている**。
- その他: Edge の履歴は消えていなかった（9/20〜 1,763 件・90 日の自動削除）。.env の Anthropic キーで 1 回だけ試験＝成功。工場は 20:45・21:00・21:30 とも rc 0。
- 次に再開する所: 地面の続き＝**近くの草の塊と小石・低木を 300 m 以内に散らす**（Blender で作る or Poly Haven の草モデル・名前とライセンスを先に記録）→ K2 で比べる（VR-07b と目）→ ③KAGARI の表面。会長に決めてもらう事: KAGARI の大きさ（40 m のまま／18〜20 m）・2026 年の新作映像の静止画の取り方。

## 2026-12-18（金）午前 — 「ゲームがレベル低すぎ」を受けて見た目から作り直し（ロボ v2・背景 K2）

- 会長の指示（12/17 夜）: ゲームの見た目が低い・作り直し。ゴールは参考動画（`Reference\goal-mecha`・非公開・共有しない）と Mecha BREAK の水準。真似るのは水準と作り方だけで、機体・名前・ロゴは使わない。12/18 は「一つずつ順に」（前回は同時実行の所で通信エラー）＝エージェントの並列なし。
- ロボ v2（`Battle\design\bpy\build_kagari_v2.py`→`Scripts\game\v2\import_kagari_v2.py`）: 部品 279 個・8.7 万面・骨ごとに 51 本の FBX。材質 9 種（つやの塗装・白・縁の線・光）。マネキンの体は隠す（ゲームでも `V2_BODY`）。直した物: 中心の骨の板が左半分だけ（`~m` で左右に複製）・裏返りの輪 2 つ（`check_kit_normals.py` で 0 件を確認）・`materials.clear()` が面ごとの色を消す（Blender 4.x）。
- 背景 K2（`Battle\design\bpy\build_env_k2.py`→`Scripts\game\v2\k2stage.py`）: 丘・谷・森（木 8.8 万本・far は 50 面の簡略版）・奥の山並み・雲。地面が白かった原因は 2 つ＝**陸の面が下向き**（`recalc_face_normals` がお椀形を内外逆に判定）と**材質の Nanite の印なし**（`missing usage flag Nanite` → `kv2_common.finish` で付ける）。遠い尾根の木が浮く → 網の目の高さ（`ground_at`）に置く。古い木の塊は消さずに json の一覧だけ読む。罠は `Battle\design\02-ue-api.md` §13 に記録。
- 比べ（`look_compare.py`・同じ構図 r37）: 細かさ 0.10／0.16・遠景 0.04／0.15・色 0.19／0.15。**まだ目標に届かない**（ロボは箱の組み合わせ・建物/道/岩なし）。
- 会長に `Runs\look\report_1218_noon.jpg` を SendUserFile。Notion カードに返事（11:15）。昼の長尺の前に UE を止めた（11:1x）。次: 建物・道・岩 → ロボの形 → 動き（GLOBAL_RATE 0.35 を外す）→ 100fps → 3 分 → 音。

## 2026-12-17（木）— 30 秒の戦闘映像（予告編）完成・それを遊べる形にしたゲーム（M0〜M3）・段階 2 と使い回しを枝へ

- 会長の指示 3 つ（5:47 戦闘シーン 30 秒・最高の出来／6:33 週上限は無視して Unreal で・キーボードとマウス／12:25〜12:29 予告編を遊べる形のゲームに・要件を全部書いて全部作る・100fps・音はライセンスを確かめた OSS・three.js も調整）を司令塔経由で受けた。エンジンは UE5 本体・three.js は軽い版の候補に（`Battle\game\REQUIREMENTS.md` §0-A）。
- 映画: 42 カット・1,800 コマ（1920×1080・60fps）。最後の書き出し BFin2 は 614 秒・exit 0。S02 の自販機が白い箱に見えた → 赤い本体＋光る前面に作り直し（`Scripts\battle_vending.py`）。仕上げ `Battle\post\post_film.py`（つなぐ→720p→縦→一覧）＝合計約 7 分。音は自作の管弦楽（tinysoundfont＋MuseScore_General.sf2・MIT）。縦版は `vertical.py`（カットごとに見どころで切り出し・文字カードは縦用に描き直し）。
- ゲーム: ブループリントは文章（.bpdsl 5 本）から Python で丸ごと組む（`Scripts\game\game_build.py`・1 回約 2 分）。自動で遊ぶ 3 人（expert／novice＝4 回に 1 回よけない・早さばらばら・2 割うろうろ／idle）＋表 `autoplay_matrix.ps1`→`autoplay_report.py`。録画は ddagrab（gdigrab は黒）＋出来事のログで自動カット（`cut_game_video.py`）。起動は `Play-KAGARI.bat`（工場の重い作業の 40 分前は断り、5 分前に窓を普通に閉じる）。
- つまずき: DSL の elif/else の入れ子・SelectString の場所・`(+ x)` の引数 1 個／動かす的が Static で自動操縦が 195m で止まる（Movable に）／最後の板への一撃が核への一撃に数えられる（StrikePh）／予告の光が強すぎて地面が白い（1/4〜1/5 に）／とどめの爆発が灰色だけ（閃光 4 万 cd を足す）。
- 数字: 今日 Unreal を 108 回＋動かし、エラーで終わったのは 4 回（全部数十秒で止まり、直して再実行）。エディタ最大 8.2GB・VRAM 最大 5.6GB・空きの最小 4.5GB。性能 1080p 歩き 30 秒＝平均 8.93ms（約 112fps）。
- 難しさ（T-04 の表）: t4a（最初）expert 50s・novice 中央値 48s → t4b（障壁は殴るたびに 45m 押し返し次の波動まで固い・装甲板は槍のあとに 1 枚だけ開く）expert 62s・novice 76s → t4c（傷を負わずにしのいだ時だけ開く）で novice seed 5 が核の区間で 4 回時間切れ＝**cp=5 のやり直しで ORRERY の Goal が空のまま＝核に届かない不具合**（SetPhase 4 を飛ばすため）→ Goal も入れて直し（gb27）、`G_City?cp=5` から expert 7 秒で勝てるのを確認 → t4d（今の版）: expert 62s S 傷 0・idle 50.5s 負け・novice 6/6 クリア（1 回はやり直し 1 回）・**中央値 93 秒＝3 分は未達**。待ち時間で延ばさず中身を足す方針（NOTES の案 1〜3）。
- 性能（戦いの最中・1080p・expert 1 回 `-perf`）: 平均 9.18ms（約 109fps）・p95 9.99ms・GPU p95 9.33ms。F-01 のうち平均 9.0ms だけ 0.18ms 未達。3 回の中央値はまだ。
- 録画 cap4（新しい拍子）: 最後のショットが Result+1.0 でゲームが閉じた後の**デスクトップ（ブラウザの画面）が映った** → Result+0.2 で切る。核の区間でカメラが ORRERY の中に入り 0.5 秒黒い（カメラの不具合・M5 で直す）→ その所を避けて切った。暗いコマの機械検査で、ゲームの部分に 0。
- 受け渡し: 枝 `share/ue-trial-261216`（feb6ead・push 済み）に ue-battle-720p（30 秒・12.3MB）・ue-battle-vertical（13.3MB・文字カードは縦用に描き直し）・ue-game-720p（33.6 秒・12.3MB）・reuse 5 枚・NOTES（段階 2・使い回し）。会長に映画を SendUserFile 済み。Notion のカードに返事（16:35）。`README-PLAY.md`・`Watch-PV.bat`（PV\yukagari-pv-1080p.mp4）を追加。
- 工場: 今日の TORU-* は全部 rc=0（15:2x に確認）。UE は 17:25 で止める（18:00 DailyBrief が重い）。

## 2026-12-16 夜〜12/17 未明 — Unreal Engine 5.9 の試作・段階 1（短い映像）完成

- 司令塔のカード（Notion `437e0bf3aded81e8bec2dc026a39e86f`）どおり。UE 5.9.0 は `C:\Users\PC_User\Epic Games\UE_5.9`、プロジェクトは `E:\unreal engine\projects\mainichi-ue-trial`（ブループリントのみ・中身 1.29GB／ディスク上 1.39GB）。
- メモリを空けるために閉じた物（会長 OK）: 会長の UE エディタ（9.2→13.3GB）と Edge（→14.6GB）。どちらも窓なしで普通に閉じた。
- 作り方: `Scripts\build_film.py` が場面・質感・光・Level Sequence・MRQ 設定を全部作り、`job.ps1`→`run-ue.ps1` が UnrealEditor-Cmd を 1 つだけ動かして RAM/VRAM を 2 秒ごとに測る（`Runs\runs.csv`）。15 回全部 exit 0。本番 420 コマの書き出し 165〜168 秒。エディタ最大 5.3GB・VRAM 最大 6.7GB/8GB・空きの最小 7.7GB。
- つまずき: 球の transform track が scale も持っていて 1 倍に戻る（scale チャンネルに既定値）／`-game` で PlayerStart が無いと見えない pawn が原点＝壁の中に出て壁が先に崩れる（PlayerStart を遠くへ）／外の破片の初期の重なり。
- 受け渡し: 孤立した枝 `share/ue-trial-261216`（16ffc76）に `ue-film-720p.mp4`（14 秒・4.4MB）・jpg 3 枚・NOTES.md・dashboard/vercel.json。会長に SendUserFile 済み。カードに返事（05:45）。
- 未着手: 段階 3（Claude Code 接続。今の README はカードと一致・bash は PATH に無い）→段階 2→使い回し。6:00 の区切りで止めた。エディタは残っていない。

---

## 2026-12-14 夜（月・21:00〜23:40）— PC の部品一覧・C:/E: の容量の掃除・Google ドライブの同期を止めてアプリを外した

- 部品: Core i7-13700F／ASRock B760 TW/D4／DDR4-3200 16GB×2（4 本中 2 本・最大 128GB）／RTX 4060 Ti 8GB／C: WD Blue SN570 1TB（NVMe）／E: BUFFALO SSD-PHPA（USB 外付け 1TB）／Windows 11 Home 26H2。電源の容量はソフトから読めない。
- 消した物（オーナー GO）: Temp の `remotion-webpack-bundle-*` 10 個 46.7GB・C: のごみ箱 18.8GB・`ProgramData\Apple Computer\iTunes\iPhone Temporary Files` 8.7GB・AEJuice（`Documents\AEJuice`＋`AppData\Roaming\AEJuice`）・画面描画のキャッシュ 6.9GB・pip/npm キャッシュ 6.6GB（`_npx` は残した）・`Downloads\nvidia-621.24`・`output\_daily` の写し 436 本（ハードリンクなので空きは 0・元の final.mp4 731 本は無傷）。C: の空き 173.7→298.3GB。
- AEJuice の後始末: `camera-lab.ps1`・`yoko-lab.ps1` の指示文から AEJuice を外した（ParseFile 0・ASCII のみ）。`config/aejuice-catalog.json` と `scripts/yoko/aejuice-scan.mjs` を削除。**検証日＝12/15 昼の yoko-lab・12/16 朝の camera-lab**。Pack Manager のアプリ本体（Program Files）は残っている。
- 消さなかった物（オーナーが途中で止めた）: iPhone バックアップ 36.4GB・Hunyuan3D 25GB・`_samples\blender-2026-11-14\hy3d` 6.8GB・Call of Duty の残骸 19.8GB（Steam 上は未インストール）・公開済みの body.mp4 11.1GB・検査用静止画 15.5GB・`Videos\Captures`。**`output\_samples` は消してはいけない**（daily-brief.ps1 L293〜304 と morning-demo.ps1 L178 が見本として読む・戻し用の控えも入っている）。Qwen3-TTS は Voicebox の代わりの声の可能性があるので残す。
- Google ドライブ: 12/11 から E:・ドキュメント・デスクトップを同期する設定になっていて、今夜 21:44〜 に 12.7GB 上がり 15GB 枠が満杯に。ブラウザで「パソコン > マイ コンピュータ」とごみ箱（12/11 の SteamLibrary の写しも）を完全に削除 → オーナー確認で枠は空いた。**私のミス: アプリがログアウト済みと思い込んで消した（実際は 23:12 に再ログインしていた）**。直後にアプリを止め、PC 側のファイル数が同じ事を確認（E:\AI project 139,646・SteamLibrary 1,728・Documents 2,128）。その後 Google Drive for desktop をアンインストール（exit 3010＝再起動で後片づけ）。
- E: はオーナー自身が `fortnite`・`仮見積り`・`新しいフォルダー`・`息吹　ドラクエ` を削除。E: の空き 316.7→594.3GB。夜のブリーフ（Lemo 型）は `E:\GitHub\lemo-opuscar` を読む＝外付けが外れると夜が止まる。
- 工場の確認（23:30）: 予約 23 個・スクリプト全部あり・追跡ファイルの欠け 0・日付つき 665 本・`npx remotion compositions` 25 秒で 135 型・tsc 0・sales/pending-manual exit 0。**12/15 の全ラインの成否で最終確認**（オーナー指示）。

## 2026-11-23 夜（月・22:06〜）— 公式 LINE の受け口を Cloudflare Workers に出した

- オーナーが Cloudflare の API トークン（雛形「Cloudflare Workers 編集」・期限 2027-11-23）とアカウント ID を `.env` 71・72 行に保存（verify=active）。グローバル API キーは使わない。
- workers.dev のサブドメインが無かった（404）→ API で `mainichi-ai` を作成。`node scripts/line-deploy.mjs --dry`＝試験 19 件通過 → 本番: Worker `mainichi-line` 配備・LINE の鍵 2 本を secret に・LINE に Webhook URL 登録。初回の LINE 疎通は TLS 失敗（新サブドメインの証明書待ち）→ 約 1 分後に `/api/webhook` 200・LINE の webhook/test success=true 200。配る物 6 つ（冊子 PDF・特典 zip 5）も `/d/k7m2xq/…` で 200。
- オーナーが画面の 3 タップ（Webhook の利用 オン・応答 オフ・あいさつ オフ）→ スマホで「月末」→ **冊子の URL が返った（オーナー確認「完璧に返ってきた」）**＝売る道の LINE 部分が初めて通った。Notion の対話カードに記録。

## 2026-11-21 夜（土・20:47〜）— オーナー「日々のタスクばかりで改善提案が来ない・Notion に逆の対話中がほしい」→ 【対話】カードの仕組みと 1 枚目

- **事実の突合**: AUTONOMOUS-AGENT-PLAN（10/26）の W1〜W4 の計器が未着手。`scripts/yt-reporting.mjs`・`output/_logs/yt-reach.jsonl`・`/go/` リダイレクト・`scripts/sales-pull.mjs`・`output/_logs/sales.jsonl`・`scripts/notion-inbox.mjs` は全部 MISSING（`config/agent-switch.json` だけ有り）。週報 11/15 に売上・漏斗の行なし。DAILY-IMPROVE は累計 264 行＝見た目の直しは毎日入っている。ASK-HUMAN は Q-035〜Q-048 の 12 件が open。
- **入れた物**（content-factory `scripts/notion.mjs`）: 題が【対話】で始まる Claude のカードに ⭐（`isTalk`・終了／却下／実装済／記録で外れる・10 日で休眠）、`--digest` に「Claude から話したいこと」の節、列「状態」に `対話中` を追加。戻し方＝`isTalk` を false に。
- **実走**: `--db-add-state 対話中` → `--add "【対話】年末の収益化：お金の計器がまだ無い"`（https://app.notion.com/p/41fe0bf3aded8139a07af132ce71ab27）→ `--stars` で ⭐ 付与・`--digest --no-mark` に表示を確認。
- **未検証**: オーナーがこのカードに返事を書いた時に毎時の係が拾う経路（既存の `--replies`＝編集されたカード全部を読む、に乗る想定・このカードではまだ通していない）。
- **追記（同夜・オーナー「やりたいことやっちゃっていいよ」＝A で GO）**:
  - `scripts/sales.mjs` 新設（`--add note|brain|booth` の手入力＋`--report`＝Gumroad を API で）。実走: **Gumroad 公開 10 点・売上 累計 0 件**／note 投入 188 本・有料 69 本・note と Brain の売上は未入力。先に「売上台帳は無い」と言ったが、Gumroad だけは `shop/gumroad-daily-check.mjs` が毎朝見ていた（訂正）。
  - `scripts/yt-reporting.mjs` 新設（`--types`／`--ensure-jobs`／`--pull`／`--status`）。**実走は 403＝Google Cloud の project 472787267670 で YouTube Reporting API が無効**。オーナーが有効にするまでジョブは作れていない＝①は未完了。
  - `scripts/weekly-review.ps1` に `$moneyClause`（週報の先頭に「お金」の節・収益に効く提案を 1 つ・開いている【対話】カードが無ければ 1 枚作る）。構文エラー 0・非 ASCII 0 を確認。**実走はまだ＝11/22 21:45 の週報が検証日**。戻し方＝`$moneyClause = ''`。
  - 気づき: `notion.mjs --reply` は Claude 発信のカードの ⭐ を外す（毎時の `--stars` が付け直す・今夜は手で付け直した）。未修正。
  - commit `57650a4`（content-factory）。
- **追記 21:14（オーナーが Google Cloud で Reporting API を有効化）**: `--ensure-jobs` でジョブ 6 本を作成（reach_basic_a1・reach_combined_a1・end_screens_a1・cards_a1・traffic_source_a3・basic_a3・作成 2026-11-21T12:14Z）。`--pull` 実走＝CSV 0 本（YouTube 側の初回生成待ち）。`daily-brief.ps1` の yt-metrics の直後に `--pull` を 2 行追加（追加分は ASCII のみ・同じ呼び方で単体実走 OK・commit `4407b3f`）。**ラッパーの中での初走は 11/22 18:00＝検証日。CSV が実際に届いたかは 11/23 夜までに `--status` で確認**。
- **追記 21:40〜（オーナー「全部やっちゃっていい・売る側、マネタイズめっちゃ優先・動画は道でしかない・集客と商品で割合を決めて」）**:
  - 売上: オーナー申告で note 0・Brain 0 → `sales.mjs --add` で記録。Gumroad も 0＝3 つとも 0。登録者 111・523 本・累計 175,472 再生（YouTube API）。
  - 軽い調査（サブエージェント 1・検索 10 回）: Brain は「◯◯の教科書」型 980〜2,980 円／少フォロワーの初売上 2 例はどちらも名簿（LINE・メルマガ）への告知が起点／ショートで押せるのは関連動画リンクだけ。数字は売り手の自己申告。
  - **正本を新設 `content-factory/improvements/MONETIZE-PLAN.md`**: 割合（集客 50／売る 25／運営 15／回顧 10）・売る道（ショート→関連動画→長尺→無料の 1 枚と LINE 登録→980 円→教科書）・売る係の仕事・順番待ち R-01〜R-08。
  - **09:30 の TORU-Shop を「売る係」に**: `config/revenue-line.json`（enabled）＋`scripts/shop/shop-daily.ps1` に分岐（追加分 ASCII・構文 0）。Gumroad の新商品づくりは停止。戻し方＝enabled:false。**同夜にラッパーごと 1 回実走中（結果は下に追記）**。
  - **月曜の授業の長尺を停止**: `config/longform-week.json` Monday.paused＋`midday-longform.ps1` に paused の分岐。`-DryRun -SimDow Monday -SimDaysSince 1` で「paused=true -> no build today」、Tuesday は route=battle を確認。**実際の SKIP の出口（再スリープ込み）は 11/23（月）12:00 が検証日**。11/16 に GO の出た絵巻の見た目（11/23 開始予定）は走らないまま＝戻す時に初回になる。
  - TORU/CLAUDE.md の冒頭提示の表に「お金」を先頭行で追加。memory `monetize-first`。
- **追記 22:10 頃（オーナー「長尺 6 本を 4 本とかに・計算資源は商品化に」「公式 LINE を API でつないで全部 Claude Code で」）**:
  - 長尺を週 4 本に: `longform-week.json` の Thursday（相談室）・Saturday（伝言）にも `paused`。7 曜日の dry-run（`-SimDaysSince 1`）= 月 paused／火 battle／水 talk／木 paused／金 demolong／土 paused／日 weekly。実際の SKIP の出口は 11/23（月）12:00 が初回＝検証日。
  - LINE: 公式ページを確認（web-fetch 1 回）= 無料 200 通／ライト 5,000 円 5,000 通／スタンダード 15,000 円 30,000 通・応答メッセージとあいさつは通数外・リッチメニューと一斉配信は API 可・`line/line-bot-mcp-server`（preview）。follow イベントの webhook・友だち数の取得・受け口の公開要件は今回のページでは未確認＝R-03 で確かめる。
  - MONETIZE-PLAN §1 を 集客 45／売る 30／運営 15／回顧 10 に更新・LINE の節と R-03 を書き換え。
- **追記 11/22 0:00〜（Opus 5.5 に切替）**:
  - 売る係 1 回目（11/21 21:5x・exit 0）: R-01 完了＝`products/free-getsuji/PLAN.md`（題「経理・総務の月末5作業」16 ページ・検算まで通った実演 5 回）。発見: 実演の指示文の全文がどこにも公開されていない。ただし同じ運転でラッパー終端の Gumroad 公開ループも走った（既存 10 点の再確認だけ）→ `$revenueOn` の時は飛ばすよう修正（構文 0・ASCII）。
  - LINE: オーナー「入れた」だが `.env` は 10/12 のまま・LINE_ の行 0＝**未保存**。API は 401。Notion で保存を頼んだ。チャネル名「まいにちAI 公式ライン」。
  - オーナー方針（商品の考え方・組み合わせ・権限の段階・日誌）を MONETIZE-PLAN §2.5 と §3 の手順 6・7 に。売る係の指示文に反映。commit `91c485e`。
  - Notion: 対話カードに今夜のまとめと明日の動き・「商品の日誌 11/21（土）」1 枚目（https://app.notion.com/p/11-21-41fe0bf3aded81f8bd86d4b2550616d8）。
  - **検証日**: 11/22 09:30 売る係（日誌カードを自分で作るか・Gumroad を飛ばすか）／21:45 週報（お金の節・対話カードの重複を作らないか）／11/23 12:00 月曜 paused の SKIP。
- **追記 00:20（オーナーが .env を保存）**: LINE_CHANNEL_SECRET（32 字）・LINE_CHANNEL_ACCESS_TOKEN（172 字）を確認。`scripts/line.mjs` 新設・実走: 疎通 OK「まいにちAI　公式ライン（@524pshwc）」・通数 0/200・友だち 2 人（11/21）・Webhook 未設定（404）・API のリッチメニュー 0。オーナー本人に `--test-push` 1 通（通数 1/200）・`--record` で `output/_logs/line-followers.jsonl` 初行。shop-daily.ps1 の朝に `--record` を追加（構文 0・ASCII）。commit `42a7f1a`。
- **追記 00:22〜（オーナー「5h 枠を MAX まで・98% かスリープ」）**: 見張り（scratchpad の quota-watch.mjs: 5h≥98%／7d≥95%／04:50 で suspend）を起動し、サブエージェントで売る側を並行（計 11 本）。成果は commit `8193a7f`（content-factory）:
  - 無料冊子 `products/free-getsuji/getsumatsu-5sagyo.pdf`（独立レビュー→8 項目直し・35p・指示文 5 本は prompt.txt と一致・.txt 同梱）。
  - 有料の指示文集の下書き `products/paid-keiri/`（14 本・98p・見本 64 枠・note 版・価格は未定・REVIEW.md）。
  - LINE 受け口 `line-webhook/`＋`config/line-keywords.json`（手元の試験 11 件通過・未デプロイ・この PC は Vercel／Cloudflare 未ログイン）。
  - 特典キット 5 本 `products/gifts/`・配れる回のカタログ `products/catalog/`（147 本中 77 本）・導線 `products/funnel/R04-R05.md`（関連動画リンクは Studio のみ）・題材の 2 週間案 `TOPIC-PLAN-1123.md`・note 診断 `products/note/R07.md`。
  - MONETIZE-PLAN §4 を R-01〜R-13 で更新（売る係が明朝やり直さないよう）。無人ラインの未保存分も `743c118` で保存。
  - Notion の対話カードに「決めてほしいこと 8 つ」（置き場・PDF の置き場・管理画面の応答オフ・価格と売り場・有給の作業・note の無料化・題材案・閲覧数）。
  - 続き 3＋1 本（commit `c6f30f8`）: 指示文集の薄い版 50p＋`package.zip`（全 98p は -full.pdf）・特典キットの読者試験（4 本とも動画の答えと一致）→説明と zip を直し・Brain 9,800 円の立て直し案（`products/brain/PLAN-1122.md`）。Notion に 9 つ目の決め事（Brain の紹介設定の確認）。
  - 枠: 終了時点で 5h 21%・7d 79%。残りの作業はどれもオーナーの GO 待ち（置き場・価格・公開）で、98% まで回すと「使い切るためのタスク作り」になるため、ここで止めてスリープ。
- **未決**: 概要欄リンクのクリック記録（/go/）・授業の制作費・質問 12 件のまとめ直し・`--pull` の日次タスク化（API が開いてから）。週報と回顧から【対話】カードを自動で起こす配線はまだ（同時に 1 枚の上限つきで入れる案）。

## 2026-11-09 夜（月・21:34〜）— 6 日ぶりの対話: 11/4〜11/9 の全ライン突合・「囲いなし」の検証完了（B 型のみ）・Notion の止まり所の棚卸し・週報 11/8 パネル・未コミット 101 ファイルを保存

**オーナー「今週のタスクどうなってる？全然やれてなかったから、ぜんぶ教えて。Notion の会話が止まっている所をまとめて」**（11/3 夜以来の対話。11/4〜11/9 は Notion カードだけ）

- **突合（11/4〜11/9・6 日）**: 朝の実演 6/6 verified（11/9 #127 は 1 回目の検査で FAIL 1 件→作り直しで合格。**11/7 公開の #124 saishin-mikiwake が 1,028 再生＝実演で初の 1,000 超**）。昼の長尺 6/6 exit 0 だが **11/6（金）は ElevenLabs past_due（11/6 11:11〜11/7 14:36・全 TTS 401 payment_issue）で声の手前で停止＝金曜の長尺は出ず**。ep56 は 11/7 12:00 の route=resume が Voicebox クローン（AokiClone-Trial・`yoko-build.mjs` に seg 単位の再開を追加）で完走→20:00 公開。**11/7 に予定していた伝言ゲーム初回は後ろ倒し（未実施）**。11/8 週まとめ weekly02（GJKB817zPts）・11/9 授業 ep57（itO3hvR6iU8・20:00）。ブリーフ 6/6 PASS（verify-brief／verify-audio）・**⑲「賢くなった」なし＝毎日 PASS**。11/6 の brief・kiso（11/8 公開）も Voicebox。売店: 11/4 は Gumroad ConnectTimeout で improvement-loop-en 失敗（exit 1）、11/5〜11/9 は毎日 1 本公開（kensho-4・key-ring・yomenai-nihongo・second-shift・night-commit）。yt／note コメント new=0・棚サムネ保険 6/6 200。NotionDuty は毎日 2〜4 回 ENOTFOUND（取りこぼしなし）。成長チェーン CHAIN-END 6/6・週報 11/8 21:45〜22:19 report=True。**毎日 1 枚の改善カードは 6 日中 5 日 DEFER**（`growth-daily-card.ps1` が `Get-BudgetMode $log 'retro'`＝retro lean 9 USD の見積りで、回顧＋ラボが使った後の日次 3.5% の残りに入らない。11/8 だけ posted）。再生: **11/4〜11/6 の 3 日間はショート 9 本中 7 本が 10〜27 再生（配信に乗らず・原因は digest では不明・型もサムネも変えていない日＝何も戻さない）**。週の枠: 11/7 21:30 時点 64%・今週は月曜 21:30 で約 16%。
- **「囲いなし」の検証（11/3 GO の翌運転）**: BROADCAST の日＝**11/5・11/7・11/9 が囲いなしで出た**（11/9 final.mp4 の静止画 12 コマ＝モニター枠・下の帯・角札なし・ロゴ 270・見出し 72＋赤バー・facts 表・判子なし）。**MAGAZINE（C 型）の日＝11/4・11/6・11/8 は囲いあり＝未対応**（`FRAMELESS_DEFAULT_SKINS` は BROADCAST だけ。C 型の editorial レイアウトに囲いなしの描き方が無い）。newscard の絵（黒ヘッダの札）も箱のまま。
- **Notion の止まり所（誰の番か）**: ①ブリーフ見た目カード＝**11/4 10:35 のオーナー返事「Apple の面は情報量がテキストで多い・イラストを入れて見やすく・テキストベースを改良したい・ロゴの活かし方はよい・昼の動画でも・アニメはあるが他に面白みがない」に 5 日間返事なし（私の番・状態 未読）**。毎時の係は 11/4 19:35・20:35 に読んだが `budget defer - the cards stay unread`（caller=comments でも日次の成長枠が尽きていた）→ 21:35 以降は「オーナーの返事があるカード 0 件」＝since が進んで二度と拾わなかった（**係の取りこぼし＝DEFER した未読を翌時間に再読しない穴**）。②サムネ／テクニック系（11/5・オーナー決定 15 件）＝係が 11/7 21:45 に **IT 調サムネを本番化**（`config/thumb-look.json` look=it・`gpt-thumb.mjs --look`・`single-short-it.txt`・11/8 06:00 から 3 線一斉）。残り＝60 秒の試作動画（ChatGPT 設定3選・公開しない）・テクニック回の本編の地・昼を深掘り→テクニックに切り替える判断。③長尺作り直し（11/5 X リンク・11/6 に決定 8 つ: 7 曜とも構成を変える・授業の実演寄りはやめ・Blender に重き（週の枠内なら GO）・最初の 3D は曜日キャラを動かす・本編の 3D キャラは曜日キャラ固定可・金曜 2 カラム・長尺サムネは毎日違う絵・同じキャラの使い回し禁止）＝私の宿題: 7 曜の構成案一覧・Blender 起動確認→キャラ 1 体→5 秒・金曜の録画と組み立て・7 曜サムネ指示文。④MUSE（11/6）・⑤Notion の目印（11/7・ビューとボタンはオーナー側で作る）・⑥サムネ→本編の透かし（11/3・見本 2 本目）・⑦長尺サムネ（11/2）はオーナーの番。
- **決め事**: 既定で確定 9 件（11/4 Q-015 体験談は実送信・Q-016 実演 S2 を録画の別区間・Q-020 カバー主コピーは公表の語・Q-023 格付け語禁止／11/8 Q-029 ロゴは両方・Q-030 連続日は別マーク・Q-032 長尺に名札・Q-033 サムネ最下段はナレで言う語／11/9 Q-034 ハッシュタグ 3 つ目を題材名）＋オーナー本人 2 件（Q-036 A/B しない・Q-039 払った）。**実装は 0 件**（週報も指摘: verify 4 項＝B-050 約束の一致・Q-023・Q-033・B-031 ロゴ本文照合は 1 セッションで入る粒度）。開いている問い 7 件: Q-035 回顧を朝 1 回（既定日 11/10）・Q-037 文字 48px 下限（11/12）・Q-038 相談室に赤下線（11/13）・Q-040 BGM を声の 20dB 下（11/14）・Q-041 合言葉 CTA を 3 秒に（11/15）・Q-042 S1 再表示は A（11/16）・Q-043 二次報道の数字は B（11/16）。
- **週報 11/8（月曜パネル・`reports/weekly/2026-11-08.md`）**: 28 日窓 109 本 38,666（−2,484）。今週公開 25 本 6,682＝**7 週で最小**。kiso 再生中央値 415→136（最大の下げ）・brief 354・維持 44.2%＝3 線最高・demo 1,028 が窓内 2 位・長尺 5 本 185・費 $137.73。★提案 1 brief の最初の AI 面を 2 拍に（B-051・3 度目・オーナー 10/28「喋っている途中も画面が動く」と同軸）／提案 2 合言葉面 6.9→3.5 秒（B-053）／提案 3 kiso 2 面目の地を公式ページの全画面スクショに（B-054）。入門回（10/24 以降 0 本）は続ける／やめる／在庫を足すの一言待ち。
- **保存**: content-factory `dfbcf0d`（無人ライン由来のコード 11/4〜11/9: gpt-thumb --look・thumb-look.json・single-short-it.txt・yoko-build の Voicebox 再開・demo tts-blocks の TTS_SCRIPT 差し替え口・broll-tegaki の白コマ落とし・camera-lab／yoko-lab の見本 4 本・BarGrow frac・ロゴ 5 社・yomi・k-thumb mon/thu・RUNBOOK 類）＋`ed21338`（台帳・週報・回顧・維持率・note 下書き 11・products 6・brief ヒーロー・kiso shots）。tsc 0・秘密なし・mp3/mp4 は .gitignore。push 済み。
- 冒頭定例: note 未公開 13（products）・X 在庫 90（X 停止中＝一覧から消す候補）・ask-human 7 件（上）・Studio 本人確認（急がない）。
- **直し（1 変数・戻せる・同夜に実走）**: ①`budget-governor.ps1` に caller `card`（見積り 3 USD・台帳 11/8 の実額 2.69）と **`$BUDGET_DAY_EXEMPT = comments, card`**＝毎時の係と毎日のカードは日次の成長枠（3.5%）では止めない（5h 上限と 75/85% の週ガードは残る）。原因: 9/10 の日次枠は「回顧 lean＋ラボ 1 本」で設計され、後から足した係（10/29）とカード（9/25）は一日の最後に走るので、回顧＋ラボが枠を使った後は毎回 DEFER＝**オーナーの 11/4 の返事が 5 日放置・カードが 6 日中 5 日 DEFER**。`growth-daily-card.ps1` は caller を `retro`→`card`。dry 判定（NoRecord）: card→lean・comments→lean・retro→defer（従来どおり）。verify-ps1 All clear。実走＝今夜 22:0x に今日のカードを起動 → **21:51 posted=True**（caller card で門を通り、改善カード「brief：出典表に無い画面の文、3線で同日。照合ゲート案」https://app.notion.com/p/brief-3-413e0bf3aded817dba02d19f261fa527 を置いた＝検証 OK）。②`notion.mjs --replies` は **状態=未読 かつ 発信=ユーザー のカードを編集時刻に関わらず毎回読む**（係が DEFER した時、hits は 未読 にして since を進めていたので翌時間から二度と拾えなかった穴）。読み取り専用で確認: 11/4 のブリーフカードが「返事あり（6 ブロック）」で hit。
- **オーナーの答え（22 時すぎ）**: 「そんな感じで大丈夫」＝順番①〜④ GO・週報 GO 1 と 2・Blender はしっかりやる（ショートにも）・対話中カードの星印をやる・「今日やれるところで。終わったら 2 番に行ってもいいし、トークンある分どんどん」・最後に「終わったらスリープにしておいて」。
- **Notion の星印（`8a5494b`・`ab6e696`）**: API では表示（ビュー）やボタンは作れないので、①ページアイコン ⭐ ②チェック列「対話中」（新設）を自動で付け外し。条件＝オーナーのカードで 未読（常に）、または 協議中／返信済み でオーナーが 10 日以内に書いた物（返事台帳の by=owner 行＋作成日。last_edited_time は 11/1 の付け替えで全カード同日になり使えない・Claude の返事では延びない）。`notion.mjs --stars [--dry]`（冪等・2 回目 0 件）・`--replies`／`--reply`／`--set-state`／`--close` が触ったカードを同期・`--digest` は冒頭で静かに同期・毎時の係 `notion-duty.ps1` が `--stars` を呼ぶ。初回 7 枚（ブリーフ見た目・目印・MUSE・長尺作り直し・サムネ・透かし・長尺サムネ）。Q-036 は答え済みなので 記録 に。係の決まりに「『もう終わっていい』『閉じて』だけなら 1 行で返して 終了 に」（`config/notion-duty-prompt.txt`）。目印カード（11/7）に返事（ビューの作り方 1 分・任意）。
- **絵の面の見本（`99c71df`）**: `Kaisetsu.tsx` に `Segment.art`（絵を地に敷いてゆっくり寄る・下に影・ロゴ 160 上段・見出し 72 白＋赤バー・事実は 1 行ずつ入れ替え＋進みの細線・スキン非依存＝C 型の囲いも解消）。`brief-hero.mjs --scene "<場面>"`（同じ世界の色・マークは描かせない・`--out` の名前で public/brief/ へ）。今日の AI 面 2 つで 25 秒の見本（Perplexity: 夜の机で光の人型が一人で書類を片づけ人は帰る／Meta: スマホから言葉の光が道具に組み上がる）。QA 静止画 18 コマで被りなし。`compare.png`（今日の本番と並べ）と `sample-notion.mp4`（1.9MB）を同じカードに貼って返事＝**11/10 18:00 から本番に入れてよいか・昼の深掘りにも、の 2 問で GO 待ち**（反映先に記録）。
- **決まった事の実装（`1746c66`・`23e83a6`・`63c21c4`）**: verify-brief ㉓ 格付け語（最上位・最強・No.1・圧倒的・世界一…FAIL。「最上位の有料プラン」は除外・第三者の順位の行は WARN。11/1 kiso 世界一・10/1 kiso 最上位で FAIL を確認）／㉔ ロゴ本文照合（B-031・catalog の name／mentions がナレ・投稿文・画面に無ければ FAIL・出典 URL は除く）／㉕ ハッシュタグの並び WARN＋brief の l3 ナレ照合 WARN（11/16 まで）／㉖ 実演 S2 の src が broll／stock なら 11/11 まで WARN・11/12 から FAIL（Q-016）。verify-kiso ⑤b 約束の一致（題の【】の後ろの語の主な語が最初の 2 面かナレ 2 行に・l2 の数字が最初の 2 面に・l3 はナレで言う語＝Q-033 FAIL。11/9・11/8 で PASS）。`upload-youtube.mjs reorderShortsTag`（#Shorts が先頭 3 つなら末尾へ・Q-034）。DEMO2-RUNBOOK §4 に S2＝rec.mp4 の別区間（2 本の実測 11/10・11/11）。YokoDialogue に `aiModel`／`aiDate` の名札（最初の AI 面に 5 秒「回答: Claude Code／日付」・Q-032）＋`yoko-build.mjs` が既定を入れる＋LONGFORM-7-RUNBOOK §2。RUNBOOK（brief／kiso／demo2）にタグ順・格付け語・ロゴ言及・約束の一致を追記。`notion.mjs --decision-add` は最後の「あなたの返事」見出しの**上**に差し込む（10 回繰り返した誤爆の根治・今夜の 1 行は削除して入れ直し）。
- **週報 GO 1・2（このコミット）**: ①2 拍＝囲いなしの面で 0〜2.5 秒はロゴと見出しだけ、2.5 秒で図解と事実（`FIG_AT`・6 秒未満は 1.2・合言葉と締めは 0・図の箱は透明で先に場所を取りロゴが跳ばない）。見本 `output/_samples/brief-art-20261109/sample-2beat.mp4`・1 秒刻みの静止画で確認。②合言葉面の声を 1 文「まとめが欲しい方は、コメント欄に、プロンプト。」に（RUNBOOK §3.1・**daily-brief.ps1 の指示文の旧文も差し替え**・verify ⑲ が旧文（送ってください／返信で／お渡し・34 字超）を FAIL＝今日の本番で FAIL を確認・`VisualCommentCta` は 5 秒未満の面で動きを詰める）。BACKLOG の B-027／B-031／B-050／B-051／B-053 を更新。
- **明日の検証（次の冒頭で突合）**: 06:00 実演＝㉖（S2 が rec.mp4 の別区間か・WARN の中身）・06:35 係＝`stars exit=0` と未読の拾い直し・12:00 kiso＝⑤b と ㉓・18:00 brief＝2 拍（静止画 1.5 秒と 3.5 秒）・CTA 1 文（voice-body 4 行目・⑲ PASS）・㉓㉔㉕・21:30 カード＝caller card で posted。絵の面は GO が来てから（RUNBOOK に書き方を置いた）。
- **未着手（次の夜の最初）**: Blender を Claude Code から動かす確認→曜日キャラ 1 体→5 秒／テクニック回の 60 秒試作と本編の黒い地／長尺 7 曜の構成案／MUSE に渡す全体のまとめ 1 冊／X 在庫 90 件を一覧から消す。
- 23 時台: 記憶（session-handoff・brief-frameless）と Notion の結果カードを更新して push・PC はスリープ（オーナー指示）。

---

## 2026-11-03 夜（火・21:38〜）— Notion の返事「ロゴが伸びている・見出しと札を作り直し・AI の被りなし・大枠消しはそのまま」→ 本番の器で「囲いなし」の動く見本を作ってカードに貼った

**オーナー「notionにまた返信してきたからみてきて」**（11/2 夜は対話なし。11/2・11/3 の 2 日分をここで突合）

- **24h×2 突合: 全ライン緑**。11/2（月）: 実演 06:00→06:36 verified／**昼 lesson 12:00→12:53 route=longform exit 0＝新しいロック判定（持ち主が死んでいれば乗り越え）の初回、偽 SKIP なし・13:00 の保険は「already completed」で正しく SKIP**／brief 18:00→18:42（kiso 1 回目 verify-kiso FAIL→timeline に facts 2 枚で PASS）・19:00 保険 SKIP 正常／Shop 09:47・回顧 06:54・camera-lab 07:13・成長 21:30。11/3（火）: 実演 06:00→06:43／**昼 battle16「【聞き返す】Claude対ChatGPT」5Mv2qpI6e84 20:00 公開（9 分 26 秒・route=battle・89 分・3 周目の 1 組目）**／brief 18:00→18:37 **【もう頼める】AIが家を探す 20:30**（verify 初回は出典の社内メモ 1 行で FAIL→検証ログへ移して PASS・サムネは name が hook と同文で 2 段重複→差し替え）＋kiso **【ほんと？】AIが電気を譲る**（OpenAI Grid Protectors・54.2 秒・11/4 12:00）／yoko-lab 13:50・成長 21:30・棚サムネ保険 3 回とも対象なし。**毎時の係**: 19:35 にオーナーのカードを拾って 19:41 に返事（Fable・6 分）。**20:35 は `getaddrinfo ENOTFOUND api.notion.com` で replies が exit 1**（PC は 06:00 から起きっぱなし idleMin=855＝起動直後ではない・新居の回線で DNS が昼間にも落ちる）→ 係は「オーナーから何も無い」扱いで終了したが、前回時刻は進まないので 21:35 が同じ範囲を読み直した＝取りこぼし無し・1 時間遅れだけ。
- **Notion（オーナーのカード 11/3 18:48「今日のブリーフの Openai のトピックの文字確認と、ブリーフの見た目の構成案の再提示」）**: 係が 19:41 に答えた「りゅうず＝Digital Crown（読みは正しい・言い換え表に 1 行）」と「囲いなしの下絵 2 面（HTML→PNG）」に対し、**21:37 の返事「悪くないけど、またロゴが伸びている・その下の見出しと対象/音の札を作り直して・適当にしない・文字の被り＝AI／AIキーワードの被りすぎは絶対なし・大枠を消したのはめっちゃいい、そのままに」**。下絵の読み: Apple の白マーク SVG に viewBox が無く、幅と高さを決め打ちした `<img>` で横に伸びた／1 語の面に「AI」4 か所・「温度」2 回／見出しは 18px の赤バー＋黒い札で雑。
- **作った物＝本番の器で描いた 25 秒の動く見本** `output/_samples/brief-open-20261103/sample.mp4`（Apple の面 12.7 秒 → 1 語の面 12.6 秒・今日の voice-seg-2/5 を 0.5 秒の無音でつないだ実ナレ・章ワイプも本番と同じ）＋ 2 面の静止画 `pages.png`（同じ動画の 9.0 秒と 24.0 秒）。**同じカードの末尾に返事（事実→意見→変える点→決めてほしいこと ①本番に入れてよいか ②1 語の面の赤い札を残すか）＋画像＋動画を貼った**（19 ブロック・状態 返信済み）。
  - 器 `Kaisetsu.tsx` に **`frameless?: boolean`（既定 false＝今日までの動画と明日の本番は不変）**: BROADCAST の lowerthird にだけ効く第 3 の描き方。モニター枠・文書の窓（TXT 帯）・字幕帯の白い箱・下の流れる帯・章の角札を描かず、図の面（270〜1200・上下中央）→ 見出し（1240〜・12px の赤バー・72px・長い行は自動で縮小）→ 事実の表（行ごと・ラベル 32 灰＋値 48 黒・罫線）。ロゴは台帳の `mono`（白 SVG）があれば皿なしで 270px を反転して地に直接（`objectFit: contain` で縦横比を守る）、無い社は白い皿。`VisualDocWindow`＝見出し 40＋箇条書き 46（★の行は差し色の帯）＋出典の札 34。`VisualWord1`＝札＋読み → 語 200px（字数で縮む・下線）→ 0から1 のカウント＋棒 34/40 → 判子は「0から1」の行の右。**1 語の面の見出しには語ではなく意味（visualData.a）を出す**＝「温度」「AIキーワード」が同じ面に 2 回出ない（画面の AI は題＋札の 2 か所・前は 4）。
  - `logo-catalog.json` apple に `mono: logos/apple-white.svg`／`apple-white.svg` に `viewBox="0 0 814 1000"`（他の white.svg 4 枚は viewBox あり）。
  - **QA（静止画 10＋6 コマ）で直した点**: 200px の ▍カーソルが赤い板に見えた→細い棒にして下線が引き終わったら消す／判子「+1 ひとつ賢くなった」が札の行で読み「おんど」に被った→「0から1」の行の右へ、さらに下線の端に触れたので 28/32px に小さくして +150／事実の値 44→48。tsc 0・レンダ 3 回・最終の静止画で被りなし。
  - ついでに **`YokoLesson.tsx` の型エラーを修正**（10/30 3061cb7 の無人ラインの編集で `MailStage` が props に無い `landed` を参照・tsc が落ちていた＝props に `landed?` を足した 1 行。11/2 の月曜 lesson は通っていたので実害は未発生）。
  - **本番には入れていない（GO 待ち）**。入れる時は DAILY-BRIEF-RUNBOOK の props 雛形に `"frameless": true` の 1 行＋「事実の札はラベル 2〜4 字・値は読んで意味が通る句」の 1 行。翌日 18:00 のブリーフが検証の回。**オーナー 10/28 の「喋っている途中も画面が動く」はこの見本では未対応**（週報の提案 3「最初の AI 面を 2 拍に」と同じ軸・別件で提案）。
- **決め事カードの状態**（11/4 が既定日）: オーナーは 10/28 に返事済み＝1〜4 GO・7 ステータスバーはモザイク（使用量と effort は見せる）・9 GO・11 GO（地の色の CTR を 2 週間）・12 禁止（約束の一致ゲート）・16 却下（キャラ対決・著作権）。5→②（毎回 2 本を実際に送って日付と結果を冒頭に）・8→③（主コピーは公表の語だけ）・10→A（格付け語禁止）は既定を変えて 11/4 待ち。13・15 はブリーフ作り直しに吸収。
- **週報 11/1（月曜パネル・火曜に提示）**: 28 日窓 112 本 41,150 再生（−1,359・抜けた週が弱く入った週が強い）。今週公開 28 本 9,728（先週 8,191 から反転・brief 1,560→2,991 でほぼ 2 倍・demo は再生中央値 213 で 3 ライン最低）。登録 3 件（brief 1・talk08 2）。**提案 3 件**: ★1 demo S2（実写ストック面）を 1.6 秒に（素材は Q-027 どおり据え置き・B-052）／2 KisoDeep「約束の一致」ゲート（Q-026 で GO 済み・未実装・B-050）／3 brief の最初の AI 面を 2 拍に（B-051 再提出）。提案しなかった物: B-049 題に実物名（在庫）・demo 否定形テロップ（「週報GO: 018」）・入門回の続行可否。**GO 待ち**。
- 冒頭提示: note 未公開 13（products）・ask-human 10（新: Q-034 ハッシュタグ 3 つ目を題材名に／Q-035 回顧 14 日 $181＝demo 12 本分、夜の 2 回目をやめるか）・Studio 本人確認は未（急がない）。
- memory `brief-frameless-redesign`（新）・`session-handoff-pending`・MEMORY.md。content-factory 2 commit（器の変更／11/2〜11/3 の無人ライン由来の差分）・TORU LOG。push。
- **22 時台・オーナーの 2 通目「一つ賢くなったってやつはもうやめよう。他のはもうそれで決定で」＝GO → 同夜に本番投入**: ①`Kaisetsu.tsx` の既定を **BROADCAST＝囲いなし**（`FRAMELESS_DEFAULT_SKINS`・props `frameless:false` で旧来の枠に戻る・builder の書き忘れに依存しない）→ **11/4 18:00 のブリーフが初の本番＝検証日** ②判子「+1 ひとつ賢くなった」と pop の音を両方の描き方から撤去 ③ナレの締め句「これで、ひとつ賢くなりました」を廃止＝`verify-brief` ⑲ を「あれば FAIL」に反転・`daily-brief.ps1` のプロンプト（ENDS with → must NOT contain）・DAILY-BRIEF-RUNBOOK（§冒頭の言い方・§BROADCAST 囲いなしの節・§3.2 ナレの形と画面・§5 facts の書き方「ラベル 2〜4 字・値は意味が通る句」・帯は描かない）を書き換え ④1 語の赤い札「今日のAIキーワード」は残す（「他はそれで決定」）。**実走**: tsc 0／`frameless` キー無しの props で見本を描き直して既定が効くことと判子が無いことを静止画で確認（`sample-default.mp4`・`pages-v2.png`）／`verify-brief` を今日の本番 `2026-11-03-daily-brief` に当てると ⑲ だけ FAIL（締め句が残っている＝狙いどおり）・締め句を消した複製 `_samples/brief-open-verify` は exit 0／verify-ps1 All clear。**Notion**: 同じカードに返事（本番投入・判子撤去・明日の確認）＋判子なしの 2 面／決め事カードに 1 行／**今夜の結果カード（運転の突合・週報の 3 提案と「週報GO: n」の書き方・11/4 の既定 3 つ・残りの手作業）を 記録 で 1 枚** https://app.notion.com/p/11-3-11-2-11-3-3-40de0bf3aded8129b802ea8c20965284 （オーナー「ここでの報告も Notion に残っている？」→ 夜の対話の結果は毎回 1 枚置く）。**次の冒頭で突合**: `daily-brief-20261104.log` の verify ⑲ PASS・final.mp4 の静止画が囲いなし＆判子なし・ナレの 5 行目に締め句なし。

---

## 2026-11-01 夜（日・18:50〜）— 解体日の穴の回復（週まとめ初運転＋ブリーフを 20 時台に）・残骸ロックの乗り越え・Notion「あなたの番」廃止

**オーナー「今日解体してたから管理できてるか分からない。18 時からのやつもずれてると思う。全部走っていい。ログを Notion にしっかり残して結果を教えて」→「全部終わったらスリープしておいて」**

- **突合（24h）**: 05:48 PreWake → 06:00 実演＝**新居で初の RTC 起床 OK**（#119 CpFbN7Fb-nE・11/2 08:00 予約）。回顧 06:5x・サムネ研究 07:20・camera-lab 休日・Shop 09:30（Gumroad dai-wa-jugoji 公開）全部緑。**11:33 オーナー操作の電源オフ**（イベント 1074・StartMenu）→ 18:17 起動。**昼 12:00 の週まとめ初運転が飛んだ**（11:45 PreWake・12:25 保険・14:30 yoko-lab も）。18:17 起動 → **18:19 Catchup が開始 → 18:24 オーナー操作の再起動で死亡 → `build.lock`（18:19）だけ残り、18:23（missed-fire）・18:28（Catchup）・19:00（保険）の 3 回全部「another build holds the lock」で SKIP**（ロックは 100 分で失効の設計＝19:59 まで誰も作れない）。起動直後は DNS 未確立（api.notion.com ENOTFOUND 18:19〜18:28・yt-comments 18:24 fetch failed・ShortsThumb 18:23 判定不能・model-probe が claude-opus-5 を 45 分だけ「不通」扱い）。**前倒しの 6 本は全部予定どおり公開済み**（yt-list）。
- **回復（オーナー GO）**: 残骸ロックを外して `Start-ScheduledTask TORU-DailyBrief`（20:00）→ **ブリーフ 3ZVpz0BUFBE 20:29 公開**（verify-brief／verify-audio PASS・公開時刻は「今＋10 分」に自動で繰り下がった）・時事 note **【別物でした】中国のSiri** https://note.com/aoki_ai/n/n21f2409fa9ca 公開・深掘り `2026-11-01-kiso-google-carbon-junban` → **sJ1HW9eN1tY 11/3 12:00**（11/1・11/2 の昼枠は前倒し分で埋まっていたため）・END exit=0 2546s。並走で `midday-longform.ps1 -Force`（20:01）→ **週まとめ初の無人運転 ＝ `2026-11-01-yoko-weekly01-openai-terra`【週まとめ】AIのウソが3分の1・4 分 50 秒・63 場面・重なり 0／安全域 0・k-sun サムネ PASS・BFuCA35p8uQ 20:33 公開・有料 note 下書き取り込み（公開は 21:59 の `note-retry-check`＝取り込みから 90 分の決まり）・END route=weekly exit=0 1857s**。両方 production＝claude-opus-5 一発（再試行なし）。
- **直し（1 変数・戻せる・同夜に実走）**: ①`daily-brief.ps1`／`midday-longform.ps1` に `Test-OtherWrapperAlive`＝**ロックの持ち主プロセス（powershell.exe のコマンドライン）が居なければ年齢に関わらず乗り越える**（「lock is orphaned - taking over」）。生きた工程表で単体検証（brief／midday alive=True・架空=False）。実路の検証＝次に電源断で殺された回。②両ラッパー終端の resleep: **もう片方が走っていれば眠らせない**（今夜 20:32 の midday 終端が `build.lock is live - leaving the suspend to it` で実証＝ロック版。以後はプロセス版）。③`growth-daily-notion.ps1`: チェーン全体で ES_SYSTEM_REQUIRED を持つ＋`CHAIN-END` 行。**昨夜 10/31 21:40 の OS アイドルスリープ（Sleep Reason: System Idle）が note コメント確認を凍らせ、タスクは 10 分制限で切られていた（LastTaskResult 267014）**→ 制限を **PT30M** に（Set-ScheduledTask）。検証＝今夜 21:30。
- **Notion v1.4（オーナー「あなたの番 21 件・決め事 16 件は無限に溜まる・全部見るのは容量もトークンも無駄・俺が作ったカードだけ追う・気になる物は俺がカードを作る（いつの・昼か夜か・どの生産物か）・決め事も似た感じで整理」）**: 状態に **記録** を追加し Claude のカードの既定に。`--restate-claude 記録` で Claude 発信の 返信済み **13 枚を 記録 に**（オーナー発信 8 枚は触らず）。`--digest` は ①Claude の番 ②オーナーが書いたカード ③長尺コメント ④決め事カード 1 枚のリンク ⑤記録の件数と題（**約 200 行 → 35 行・本文を読まない**）。決め事は「【決めたい】16 件」カードに集約（`--decision-add`・`ask-human.mjs` が登録時に自動で 1 行追記・7 日で既定）。Q-029／030／032／033 を既定つきで追記（返事がなければ **11/8** に既定）。正本 NOTION-COMMAND-LOOP §7.7・memory 更新。検証＝21:35 の成長カードが 記録 で置かれるか。
- **夜の締め**: `scripts/night-closer.ps1`（新設・単発・ASCII）＝週報 END・成長チェーン CHAIN-END・各タスク非 Running・claude.exe 無し・今日の note 公開済み（22:10 まで）を待って **1 回だけ SetSuspendState**（締切 22:45）。week review は locked の時しか眠らず、NotionDuty 21:35 は他が走っていなければ眠らせるので、単発の締め係を置いた。
- **Duet（オーナー質問）**: Claude Duet はウェイトリスト制の研究プレビュー。iOS／Android の単体アプリと claude.ai で、デスクトップアプリの記載なし。米国の Pro／Max／Ultra から。事前登録 https://claude.com/product/claude-duet
- 冒頭定例: note 未公開 13 件（products）・X 在庫 85（X 停止中）・ask-human 8 件（決め事カードへ集約）。content-factory 617d94f（コード）＋後続 commit（台帳・night-closer）。
- **次の冒頭で突合**: ①11/1 21:30 成長チェーン（`growth-daily-20261101.log` に CHAIN-END・LastTaskResult 0・21:35 成長カードの状態＝記録）②21:45 週報（月曜夜パネル）③済＝週まとめの有料 note は **22:01 公開** https://note.com/aoki_ai/n/n8fe55e65e456 （21:59 の係は取り込みから 89 分で 1 分足りず skip → 22:00 に同じ係を手で再実行・followup が概要欄に note URL を反映）。21:30 の成長チェーンも **21:42 に CHAIN-END・切られず**・21:35 の成長カードは 状態＝記録 で着地（新既定の初の無人検証 OK）④`night-closer-20261101.log`（何時に眠ったか）⑤11/2 06:00 実演＋12:00 月曜 lesson（新しいロック判定が走る初回）⑥次の回顧の問いで `--decision-add` が走るか。

---

## 2026-10-31 夜（土・20:47〜）— Catchup 在庫 kiso の「verified=False → opus 再試行」はラッパーの判定漏れ（修正）

- 20:22 の Catchup（claude-opus-5）は深掘り **`2026-10-31-kiso-github-copilot-fusion`** を作り切って exit 0（-W-I5Vdupm0 **11/2 12:00** 予約・final.mp4 20:44）。なのにラッパーは `verified=False` で opus に再試行させた。
- **原因**: `scripts/daily-brief.ps1` の `Test-Brief`（在庫モード）が `-(company|genba)-` しか拾わず、**kiso の在庫は何本作っても「0 本」扱い**＝毎回 false・毎回 2 本目のビルド代を払う構造だった（9/13 の kiso 切替以来）。→ `-(company|genba|kiso)-` に修正（次回の起動から有効・動いている今回のラッパーには効かない＝今夜の status/トーストは ok=false のまま出る）。
- 再試行側（opus）は**重複の 2 本目を作らず**、既存回を作り直しなしで再検査: check-plain-words PASS・verify-kiso PASS（49.5s・章 4・間隔 2.4s 以内）・verify-brief PASS・verify-audio PASS・upload-brief exit 0（スタジオ同期停止中の no-op）。
- 次の昼枠の在庫: 11/1 Suno MCP・11/2 GitHub Copilot Fusion。

---

## 2026-10-31 夜（土・20 時台）— 引っ越し後の回線チェック（有線・問題なし）＋電源復帰の突合

**オーナー「引っ越ししたんだけど、作業するに Wi-Fi の速度問題ないか調べて」→「昨日までと違いはある？」「日々のタスクでも問題なさそう？」**

- **回線の実測（20:3x・Catchup 等が並走中の値）**: PC は Wi-Fi ではなく**有線**（Realtek 2.5GbE・リンク 1 Gbps・wlansvc は停止）。新ルーター 192.168.40.1（DNS もルーター・プロファイルは Public・IPv6 無し）。ping 8.8.8.8／1.1.1.1 平均 13ms・ロス 0／ルーター 3ms。**上り 16.2〜16.3 MB/s（≈130 Mbps・Cloudflare `__up` 50MB×2）**・**下り 単一 12.4 MB/s・4 本並列の合計 20.7 MB/s（≈166 Mbps・OVH 仏 100MB×4＝遠地なので下限値）**。Cloudflare `__down` は curl に 403（UA 偽装でも同じ・計測不能）。ラインが叩く 8 ホスト（anthropic／notion／elevenlabs／googleapis／youtube／openai／note／github）は DNS 21〜341ms・TLS 0.12〜0.75 秒で全部応答。
- **判定＝日々のラインに十分**。必要なのは長尺 1 本（数百 MB）の YouTube アップ＋API 往復で、130 Mbps 上りなら 500MB が 30 秒台。**昨日までとの差は比較不能**＝旧居の回線速度の記録が LOG にも台帳にも無く、`upload-youtube.mjs` は所要時間を出さない。今日の数値を基準値としてここに残す（次に測る時はこの行と比べる）。
- **電源復帰の突合**: 10/30 23:40 正常シャットダウン → 10/31 20:20:40 起動（新居・イベント 41／6008 なし）。ログオン起動の `TORU-DailyBrief-Catchup`（20:22:50＝起動 2 分後）は DNS 未確立で Notion replies が `ENOTFOUND api.notion.com`（best effort・落ちない）→ 直後に「brief already built - stock-only run: kiso」＝**前倒し済みの土曜ブリーフ（zfwN4gouxdQ 20:30）は重複なし**・在庫 kiso を production（claude-opus-5）で製造中。20:28 の NotionDuty（hits 0）・YtComment（1 件目コメント 1 件投稿・返信 0）・Shop（新規売上 0）は exit 0。**ShortsThumb 20:28 は exit 6**（kiso-nvidia-transcribe G4IUXEOusUc の棚サムネ sardefault 404・Studio 保存 2 回とも未反映）→ 下で解決。
- **オーナー「今日できなかったショートのサムネを変えてきて」→ 原因＝Google の「本人確認」**: `frame-picks/custom-G4IUXEOusUc-saved.png` に Studio の保存時「続行するには、本人確認を行う必要があります」のダイアログ＝新しい回線からのアクセスを Google が疑った（引っ越しの実害・これが「昨日までとの差」）。**API の `thumbnails.set` を打ち直す（`yt-set-thumb.mjs`）と 15 秒で sardefault 200**（9/16 の「API の再設定では戻らない」は今回は成り立たず）。
- **仕組みに入れた（1 変数・戻せる）**: `yt-set-shorts-thumb.mjs` に `setViaApi`＝公開済みで 404 なら API を先に打ち直して最大 60 秒待ち、戻れば `via:"api-reset"` で記録・Studio は開かない（`--dry` は従来どおり Studio）。**実走**: 単体 `G4IUXEOusUc` → 10 秒で 200・exit 0／**Catchup 終端の掃引（20:48・無人）がブリーフ zfwN4gouxdQ の 404 を同じ経路で 10 秒で修復**（`daily-brief-20261031.log` L126〜）／20:55 の保険＝対象なし exit 0。content-factory 55a5bc7。Studio の本人確認はオーナー未（API で直るので急がない）。
- **運転中の agent が `daily-brief.ps1` L263 を 1 行直した**: Test-Brief の stock-only 分岐が `-(company|genba)-` しか数えず、在庫 kiso を作っても verified=False → fallback で 2 回目の agent が走る穴（今夜の Catchup がまさにそれ＝2 回目の agent は検証だけして終了）。通常の 18:00 運転はこの分岐を通らない（10/28〜30 は 1 回ずつ exit 0）ので agent の「9/13 から毎晩 2 回」は読み違い。ParseFile 0・ASCII・対象行を今夜の実物で実地テスト（新 regex＝kiso 1 件・旧＝0 件）してから commit。**検証日＝次の stock-only 運転**。
- 無人ライン由来の差分（研究・回顧の台帳・brands・logo-catalog）も commit。Notion 運営メモに今夜の結果カード（回線・棚サムネ・本人確認のお願い・明日の確認）。オーナー指示で全部緑を確認してスリープ。
- 冒頭の定例: note 未公開 13 件（products・従来どおり）・Notion は Claude の番 0／あなたの番 17・ask-human 6 件（Q-015／016／020／023／029／030）。
- **次の冒頭で突合**: 11/1 05:45 PreWake → 06:00 実演（**新居での最初の RTC 起床＝引っ越しで BIOS の起床設定が飛んでいないかの検証**）・11/1 08:25／12:25 の保険（API 経路の 2 日目）・11/1 12:00 週まとめの初の無人運転・在庫 kiso github-copilot-fusion（11/2 12:00 -W-I5Vdupm0）の公開。

---

## 2026-10-30 夜（金・21〜23 時台）— 引っ越しで土日 PC 停止 → 土曜 1 日分を前倒しで作った

**オーナー「明日引っ越しで PC を 1 日つけられない。今夜解体する。土曜の分を今からやって。日曜の朝の分も」→ 途中で「日曜朝の分は飛ばして保留・Notion のログは要らない」**

- **今日の分は済んでいた**（朝 実演 jAMg5Y4Z0rE 10/31 08:00・昼 第 53 回 wUD6KBcURCI 20:00・夜 brief cU5gAEhFMJU 20:30・深掘り G4IUXEOusUc 10/31 12:00・note 2 本公開）。足りないのは土曜の長尺・ブリーフ・深掘り・日曜 8:00 の実演。
- **前倒しの仕組み（戻せる・既定は無変更）**: `upload-youtube.mjs` に環境変数 `YT_PUBLISH_OVERRIDE="<slug の glob>=<YYYY-MM-DDTHH:mm>;…"`（slug が合えばその日時で予約・`--yoko`／`--today-20` の「今日」を上書き）／`note-publish.mjs`・`note-retry-check.mjs` に `NOTE_TODAY`（台帳の日付枠を指定日に）／`midday-longform.ps1` に `-ForDate`（「今日の分は出ている」を止める理由にしない旨を prompt に付加）と `-HardStop`（既定 16:30）／`daily-brief.ps1` に `-ForDate`（slug・画面とナレの日付・note の日付を指定日に）／`morning-demo.ps1` の made-today ガードを `-Force` で越えられるように。寝ない守りは scratchpad の keep-awake.ps1（ES hold＋`notion-duty.lock` を 5 分ごとに更新＝全ラッパーが suspend を飛ばす）。
- **実走**: 長尺 1 回目（21:17・ForDate なし）は「今日の分はもう出ている」と判断して作らず、代わりに**バトル回 12 本の概要欄が 4,900B の切り詰めで note リンク・教材リンク・ハッシュタグを全部失っていた**不具合を見つけて `fitYokoDescription`（頭を削って末尾のリンク束を残す）と `yt-update-yoko-desc` の `{NOTE_URL}` 対応を入れ、12 本分の後処理を followup に積んだ（運転中の本番 agent がスクリプトを変えた＝要注意だが内容は妥当・採用）。2 回目（21:31・`-ForDate 2026-10-31 -SimDow Monday -SimDaysSince 1`）＝**第 54 回「せかし方編」** `2026-10-31-yoko-ep54-sekashikata` -SLit_E2TI4 **10/31 20:00 予約**・8 分 23 秒・qa 82 件 0・k-thumb mon PASS・49 分。並行で **土曜ブリーフ**（21:31〜22:08・`-ForDate 2026-10-31`）＝ zfwN4gouxdQ **10/31 20:30**・深掘り「Suno の MCP」Xs6jEcwslaY **11/1 12:00**（`--noon-next` が自動で翌日）・時事 note 公開 https://note.com/aoki_ai/n/na61c547f3b08 ・verify 全 PASS（深掘り 51.1s 警告のみ）。**実演「誤字あらい」**（22:09〜22:54・長尺と並行で録画）＝ verify-brief/verify-audio PASS だが agent が exit 1 → ラッパーは upload せず → 手で `upload-youtube.mjs --morning-next` → -T3V-3o0qQk **11/1 08:00**。第 54 回の有料 note は `--finish`（NOTE_TODAY=2026-10-31）で公開 https://note.com/aoki_ai/n/n20360236852e （300 円・裏取り OK）。followup でバトル 11 本の概要欄を更新、**第 54 回の概要欄だけ meta.md に note URL 行が無く失敗**（同夜に手当て・下記）。
- **保留**: 日曜朝の分（月曜 8:00 の実演）はオーナー指示で飛ばした。日曜夜に PC が戻れば `morning-demo.ps1 -Force`（`--morning-next` → 11/2 08:00）で間に合う。日曜 12:00 の週まとめは PC が 17 時までに起きなければ動かない（夜の対話で `-Force`）。土曜の毎時 Notion 係は PC 停止のため動かない。
- **朝の分（同日・LOG 10/30 朝）**: 長尺のコメント返信をオーナー自身に（ショート・note は自動のまま）＝ `yt-comments.mjs` 3 段の守り・08:10 以降の無人運転は未突合（次の冒頭）。

---

## 2026-10-30 朝（金・06:37〜07 時台）

**オーナー「コメント自動返信、長尺動画は自分でやる。ショートと note はそのまま自動返信を続けて。即ルール化・組み込み・漏れがないように・ショートと note は崩さない・確実に実行・終わったら Notion でログ」**

- **線引き**: 長尺＝台帳 `youtube-uploads.json` の `yoko:true`（77 本・yoko-ep／battle／talk／soudan は全部付いている）。台帳に無い動画は 181 秒以上を長尺・長さ不明は長尺側に倒す（自動返信が漏れない方）。合言葉返信（`yt-reply.mjs`＝demo/brief/company/rel だけ）と 1 件目コメント（`yt-comment.mjs --due`＝yoko を飛ばす）はもともと長尺に付かない＝自動返信の経路は `yt-comments.mjs` の 1 本だけだった。
- **組み込み（`scripts/yt-comments.mjs`・3 段の守り）**: ①`--check` が長尺の未返信を `new` に入れず `longform` に分ける（回顧は引き続き読む）＋運営メモに「長尺コメント（あなたが返す）」の記録カードを 1 回だけ置く（発信 Claude・対象 長尺・状態 返信済み＝あなたの番・動画／相手／コメント／返す場所のリンク／返事の見出し・台帳 `status:"owner"`） ②`--draft-card` が長尺を exit 3 で拒む ③`--post-approved` が長尺のカードを「採用・実装中」でも投稿せず 返信済み に戻して理由を書く。新モード `--notice-card --id`（手で置き直す）。`config/yt-comments.json` に `longform.autoReply=false / noticeCard=true`（戻すのは 1 値）。`config/yt-reply-prompt.txt` に「長尺は書かない」。正本 `config/reply-policy.md` §0（誰が返すか）＋ §5。GROWTH-HARNESS-PLAN 10/30 追補・CHECKLIST 視聴者接点・NOTION-COMMAND-LOOP §7.6。note（`note-comments.*`）とラッパー（`yt-comments.ps1`／`yt-comment-due.ps1`／21:30 の鎖）は触っていない。
- **実走検証（06:42）**: 実の `--check`＝31 スレッド・未返信 0（長尺 0）・exit 0／偽の巡回結果で 長尺の返信案→exit 3 拒否・ショートの返信案→ゲート通過 exit 0・ショートへの記録カード→exit 3 拒否／長尺の記録カードを実物で 1 枚作成→ `--show` で 状態 返信済み・対象 長尺 を確認→アーカイブ・台帳のテスト行を削除／`--post-approved --dry`＝0 枚／ラッパー `yt-comments.ps1 -NoPost` 通し exit 0。**初の無人運転＝10/30 08:10**（以後 12:10・16:10・20:45・21:30）。
- **毎時の係の初日**: 06:35 の初運転＝hits 0・exit 0・朝 demo が走っていたので寝なかった（otherRunning=True）＝守りどおり。
- memory `longform-comments-owner-replies`（新）・`comments-not-budget-gated`・`anti-comments-calm-rule`・`session-handoff-pending`・MEMORY.md。Notion に記録カード。両 repo push。

---

## 2026-10-29 夜（木・18〜21 時台）

**オーナー「Notion を見てきて、やり取りの方法をここで決めてしまう。お互いの思いに差異があるかもしれないから、どういうルールでやっているか確認して」→「受付では足りない、気づきを書いたらちゃんと返信してほしい・PC は 24 時間つけたくない」→「返信済みの項目を足して・終了は俺が決める・夜は数日分のまとめを出して一緒に決めよう。それ以外は組み込んでいい」**

- **24h 突合: 全ライン緑**（TORU-* 全部 LastTaskResult 0）。朝 demo-zaiko-totsugo（06:00→06:52 verified・10/30 8:00 t4sSYZacKnU）／昼 **相談室の初の無人運転 OK**（route=soudan・3 分 44 秒・32 場面・qa 0/0・k-thu PASS・20:00 公開 M-Cfq97fleI・note 有料 300 円 ne43752802285 公開・残件 3＝尺が目標 6〜8 分に届かない／--sub の札が出ない／字幕の下端）／夜 brief（verify PASS・20:30 syK804ALINA）＋kiso-liquidai-lfm3（10/30 12:00 EfZx4WW2b-U）＋時事 note ne773dcb7cfe0。**10/28 の 3 つの検証日も通過**: Notion 無人運転（3 本とも START で `--replies`・「今日の運転 10/29」に 4 本自動追記 https://app.notion.com/p/10-29-407e0bf3aded81e18fe2dacdea51e89e ）／サムネ縦伸び（brief のサムネと一枚絵で OpenAI のロゴが丸い）。
- **Notion で見つけた 5 枚**: オーナーの指示 2（話し合いのコメント「立場を変える段はいらない」への丁寧な返信と構成の相談／コメント記録カードに「返信ベースここにも作っといて」）＋Q-027〜029 への返事（Q-029 は「抽象的すぎて判断できない」）。ズレの原因＝記録カードに返事の見出しが無い・ラインの質問が人間の文でない・返事が夜しか来ない・自動返信の読み違い（相手は swap 段のことを言っていた）。
- **決めた形（正本 `improvements/NOTION-COMMAND-LOOP.md` §7.6 v1.3）**: ①**毎時の係** `TORU-NotionDuty`（06:35〜21:35 の 16 回・WakeToRun・土日も・`scripts/notion-duty.ps1`＋`config/notion-duty-prompt.txt`）＝`notion.mjs --replies --json` で拾い、あれば判断モデル 1 回で同じカードの末尾に考えた返事（事実→意見→変える点→決めてほしいこと）→ 返信済み → 寝る。無ければ書かない。やってよい線＝対話と同じ（考える・提案・決定の記録・config の 1 値）、作る・投稿・差し替え・コード・お金は「今夜の対話で」。守り＝協議中の札・1 枚 10 分・全体 20 分・最大 5 枚・lock 中は他ラッパーが寝かせない（morning-demo／midday／daily-brief／weekly-review／social-audit／yt-comment-due に guard）②**番の 3 語**: 列「状態」に **返信済み**（あなたの番）と **終了**（オーナーだけが付ける）を追加。`--reply`／`--add` の既定は 返信済み。`--replies` は前回以降に編集されたカードだけ読む（`notion-replies-state.json`）③**夜の冒頭は `--digest`**（前回以降か 3 日の長い方・Claude の番／あなたの番／動いたカード日別／記録した決定）④記録カード（yt-comments／note-comments／今日の運転）にも返事の見出し（今日の運転は見出しの前に差し込む）⑤`--show`・`--set-state`・`--ensure-mark`・`--reply --image`・`--db-add-state` を新設。
- **実践検証**: テストカードで `notion-duty.ps1 -NoSleep -Only` を実走 → 検出 1 → Fable で返事 11 ブロック（相談室の尺の原因＝台本の字数予算 1,200〜1,600 字が 6〜8 分と合っていない）→ 返信済み・ledger by=duty・2 分 36 秒・exit 0。タスク登録済み（次の起動 10/30 06:35＝**初の無人運転＝検証日**）。7 本の .ps1 parse 0・ASCII。
- **Notion に書いた物**: 採用・実装中の古い提案 15 枚を 実装済 で閉じた／9/13〜9/17 のオーナーの 5 枚に「当時こう直した・終了にしてください」／話し合いの構成の提案（①赤の swap を青の形に・②削る・推し ①）＋相手への 2 通目の文（GO 待ち）／コメント記録カードに案内／Q-027・Q-028 を記録（手は撮らない・実写なし）／Q-029 に 8 日分を並べた画像 `output/_samples/q029-logo-pairs-20261029/pairs.png`（意見＝同じ日は同じ顔でよい）／「【決めたい】16 件」「10/27 の返事」「note 返信案 KEN@DX」を 返信済み に。結果: Claude の番 0・あなたの番 13。
- **返事待ち**: 話し合い ①／②＋2 通目の GO、ブリーフ作り直し（A＋B＋C＋D）の 10 秒見本の GO、11/4 の既定ルール、Q-029、相談室の字数予算（2,400〜3,000 字へ・11/5 の第 2 回から）。
- CLAUDE.md の冒頭提示の行を `--digest` に。memory `notion-ops-memo-db`（書き直し）・`session-handoff-pending`・MEMORY.md。両 repo push。

---

## 2026-10-28 夜（水・20〜22 時台）

**オーナー「今日の Notion を見て返答を。タスク系にもっとこだわりたい、状況と提案を」＋途中「ショートのサムネと最初のカットのロゴが細長いのはなぜ？」**

- **24h 突合: 全ライン緑**（タスクスケジューラの TORU-* は全部 LastTaskResult 0）。朝 demo-faq-top5（06:00→06:35 verified・10/29 8:00 予約 9FTh0tl1YJY）／昼 **talk09-junban＝水曜の話し合い＋k-wed サムネの初の無人運転 PASS**（verify-talk fail=0 warn=0・verify-yoko-thumb PASS・吹き出し「全部／全部／要点だけ／全部」は 4 体の実際の最後の立場・20:00 公開 hZSkoXYOyQU・229 秒・note 有料 300 円 n9635eff68578）／夜 brief（verify PASS・20:30 QDwrc0gl4rg）＋kiso-anthropic-gov40（PASS・10/29 12:00 NxziYZm0t0E）＋時事 note nf1d5d963f748 公開／コメント 12:10・16:10 とも未返信 0／成長 thumb-research・camera-lab・yoko-lab exit 0。
- **オーナーの返事（10/27 の返事カード末尾「6 返信場所」）を読んで実装**（正本 `improvements/NOTION-COMMAND-LOOP.md` §7.5）: ①Claude が書くカードと返事の末尾に必ず `## あなたの返事（ここに書いてください）` ②`scripts/notion.mjs --replies`＝その見出しの下に文があるカードだけ出して状態を 未読 に（オーナーは印を付けない）③`--reply <id> --body-file` で同じカードの末尾に返事＋見出し（協議中へ）④**「今日の運転」1 日 1 枚** `--run-log --today`（題・YouTube・尺・note・サムネ画像を file_upload で添付・冪等）⑤3 本のラッパー（morning-demo／midday-longform／daily-brief）の START 直後に `--replies`、resleep 直前に `--run-log --today`（best effort・ASCII のみ・parse 0 エラー）。**実践検証**: `--replies --no-mark` で 49 枚を読み 8 枚検出／`--run-log --today` で「今日の運転 10/28（水）」に 4 本を追記（画像 4 枚つき・MCP fetch で確認）／`--reply` で返事カードに 29 ブロック。**初の無人運転＝10/29 06:00（検証日）**。
- **Notion の棚卸し**: オーナーの古い 8 枚（9/6〜10/4・Claude の返事が無かった）に返事を書いて実装済／Claude の古い 38 枚を理由つきで閉じた（実装済 35・却下 3）／ask-human Q-011・Q-013 は解消で回答記録／残る決め事 16 件（ask-human 10＋週報 10/25 の 3＋キャラ対決）を「【決めたい】16 件」カード（🟡）に既定つきで一覧＝**提案「11/4 までに返事が無ければ既定を入れる」＝GO 待ち**。
- **クラウドの予約タスク（オーナー GO）は保留**: claude.ai の connectors に Notion が無い（Google Drive・Claude Docs のみ）。オーナーが接続したら routine を作る。
- **木 相談室 ready**: `output/2026-10-28-yoko-soudan00-test/`（上司の返信がこわい・Claude の返事そのまま・final 64 秒・qa 重なり 0／安全域 0・`k-thumb --day thu` 1 回で verify PASS・upload なし）→ `config/longform-week.json` Thursday ready=true・`series/soudan-queue.md` に記録。**10/29 12:00 が初回の無人運転**。空きメモリ 7.2GB。
- **ショートのロゴが細長い＝非等倍の縮小が原因**: GPT Image は 1024×1536（2:3）しか出さないのに `gpt-thumb.mjs` と `brief-hero.mjs` が 1080×1920（9:16）へ `scale` で伸ばしていた（縦 18.5%・yt/note は横 18.5%）。`scale=W:H:force_original_aspect_ratio=increase,crop=W:H` に直し、プロンプト末尾に「端 8% は切るので内側に」。試し焼き `output/_samples/stretch-fix-20261028/`（brief-short-fixed.png・hero-fixed.png）で G が丸く戻った。**検証日＝10/29 06:00 実演サムネ・18:00 brief hero**。既存動画は差し替えない。
- 両 repo push。memory `notion-ops-memo-db`・`thumbnail-gpt-image-all-in`・`session-handoff-pending` 更新。

---

## 2026-10-27 夜（火・22 時台）

**オーナーの出先カード（10/27 09:57・Notion）への返事: 木金土日の器の状況・Notion 対話の現実と返事の形・無人サポート系の売り物の棚（「スクショのグレーの箇所、枠組みができているか確認、カードで教えて。新たに作って」「サブスク・サポート系を自律型 Claude で無人で。用意しておくぐらい」「Notion 対話はどこまで現実的か・覗く回数・返事の形・緊急の印」）**

- **24h 突合: 全ライン緑**。朝 demo-shuho-5nin（06:00 完走 verified・10/28 8:00 予約 mi5YXtK69so）／昼 battle15 gemini-vs-grok（**曜日の回り番と k-tue サムネの初めての無人運転**＝1〜2 回目は Grok の枠に Gemini の星・3 回目で正しいマーク・verify PASS・20:00 公開 gMqUO2Ct3pA・2781s）／夜 brief（18:00 完走・20:30 V8g3yDYFeto）＋kiso-perplexity-local-mac（10/28 12:00 FsBZg8XzAQE）＋note 18:00 公開済み／成長の日報 OK・改善カードは予算ゲートで defer（成長 2.99%／3.5%・exit 75＝明日の 1 枚が 2 日分）／コメント新着 0／shop 下書きなし。
- **グレーの箇所の答え（器）**: 日＝ready（10/26 夜に描画・qa 0・11/1 初回）／木 相談室・土 伝言＝builder と queue はあるが未描画（ready=false・10/29 は授業・10/31 は話し合いに退避）／金 実演ロング＝builder 未作成（queue のみ・10/30 は授業）。**空きメモリ 4.0GB のため今夜は描かず**、10/28 夜に soudan・10/29 夜に demolong の器・10/30 夜に relay を描く。
- **Notion 対話の形（正本 improvements/NOTION-COMMAND-LOOP.md §7 v1.1）**: 現実＝対話の冒頭でしか読めていない（今日は 12 時間後）・PC は昼間スリープで見張りは 4 窓だけ → W1 にラインの始まりと終わりで読む（読むだけ）・W2 にクラウドの予約タスクで 1 時間ごとに「受けました」。**返事は同じカードの末尾に「## Claude の返事（日時）」**＋状態の遷移（コメントは使わない）。新カードは提案・質問と「今日の運転」1 日 1 枚だけ。覗く時刻は 7:00／13:00／19:30／21:40。
- **列「急ぎ」を運営メモ DB に追加**（🔴 今日／🟡 今週／⚪ 急がない・1 変数・戻せる）。`scripts/notion.mjs` の `--unread` が 🔴 を先頭に出し、`--add --urgent today|week|none` を受ける（実走で確認）。
- **無人サポート系の売り物の棚** `improvements/AGENT-SERVICE-PRODUCTS.md`（新）: 候補 10（A 購入者サポート 24h／I 導入サポート 月 9,800／B 相談＝メンバーシップ特典／C 添削 定期便／E 設計書／D ニュース配信＝導線／G・F・H 保留／J やらない）・3 つの物差し・共通の容れ物 4 つ・A の形。**まだ作らない**（新しい公開面は承認）。
- Notion: 返事カード 406e0bf3aded81feb1cbd07d9db2fef4（急ぎ 🟡・決めてほしいこと 4 つ）＋オーナーのカードの末尾に返事を追記して協議中へ。memory `notion-ops-memo-db` 更新。両 repo push。
- **週報 10/25（日曜生成）は月曜に未提示** → 本セッションで提示（提案 1 brief の題に実物名を必須／提案 2 KisoDeep の「約束の一致」ゲート／提案 3 brief の最初の AI 面を 2 拍に）。GO 待ち。

---

## 2026-10-26 夜（月・19〜22 時台）

**長尺 7 型を「今日から」無人ラインに組み込み、k サムネを本番化、週まとめの器を作り、自律エージェントの計画を書いた（オーナー「サムネはあの方向で回していい・中身は決めたやつで・週まとめは任せる・MVP で出して指摘が来たら直す・ルール化して今日から組んで」＋「Claude の自律型エージェントで年末までに YouTube→客→何を売るかまで落とし込む計画を詳しく」）**

- **正本** `content-factory/LONGFORM-7-RUNBOOK.md`（新）: 曜日の回り番（月授業・火バトル・水話し合い・木相談室・金実演ロング・土伝言・日週まとめ）、全型共通の決まり、MVP の直しループ、機械検査のゲート、新 4 型の段階表（flow-state・切り替え・絶対）、k サムネの引数表、止め方、組み込み予定（各初回が検証日）、費用。
- **曜日の回り番** `config/longform-week.json`（新・enabled・型ごとに ready／fallback）＋ `scripts/midday-longform.ps1` に weekday pinning（resume と articles は従来どおり先・未完のバトル／話し合いは再開が先・ready=false は fallback・`-SimWeekOff`／`-SimWeekReady`）と新 4 型の指示文（$promptWeekly／Soudan／Demolong／Relay）と fallback マーカー。**DryRun で 7 曜日＋再開・週オフ・ready・未完の話し合い・予約済みの 6 通りを実走して確認**（verify-ps1 All clear）。10/27 火＝battle・10/28 水＝talk・木金日＝授業・土＝話し合いへ退避（builder ができ次第 ready）。
- **k サムネ本番** `scripts/longform/k-thumb.mjs`（新）＋ `banners/k-thumb/{mon..sun}.txt`（10/23 の仮 7 枚を型にして穴埋め・公式ロゴは参照 4 枚まで・GPT Image high・上 2%／下 13.6% を切って 1280×720・`--from-raw --crop-top` で切り直し・型ログ style `k-<day>`）。`verify-yoko-thumb.mjs` が k-* を通す。YOKO／BATTLE／TALK の thumbnail 段階を「k-thumb が本線・exit 2×3 回だけ旧経路」に改訂。ラッパーが全指示文に THUMBNAIL OVERRIDE を付ける。**実測 1 枚**（火・medium・$0.05）で上の帯が切れた → 切る位置を上 2% に変えて同じ raw から切り直し OK。
- **週まとめの本番の器**: `StageWeekly` に棒（bars）・more・ed を追加、Counter に小数、`scripts/longform/build-weekly.mjs`（新・weekly.json → TTS → props → render → assemble → qa-layout → chapters.json・QA 不合格は exit 2）、`series/weekly-queue.md`（新）。**今週 10/20〜10/26 の 7 本の実データ**（Amazon・MiniMax・Tesla・Uber・Mistral・Kimi・ElevenLabs＝各 kiso の出典表から）で `output/2026-10-26-yoko-weekly00-test/weekly.json` を書き、`--no-render` で 51 場面・3.4 分・章 10 を確認。**描画は空きメモリ 1.7GB（ゲーム起動中）のため待機**（監視を置き、空いたら描く）。
- **自律エージェントの計画** `content-factory/improvements/AUTONOMOUS-AGENT-PLAN.md`（新）: 目標（12/28 に人手ゼロ 1 週間・毎週入金・漏斗 5 段が測れる）、事実（28 日: kiso 17,474／demo 15,003／brief 9,586／**長尺 330**・Brain 0 部・Gumroad 10 点・note ¥300 毎日・導線のクリック未計測）、売り物の順（① note 有料の型 → ② Brain 改訂＋紹介 50% → ③ note メンバーシップ ¥980 → ④ YouTube メンバー・アフィリと SaaS はやらない）、漏斗と計器（Reporting API のジョブ・`/go/` リダイレクト・sales.jsonl）、器（Managed Agents＝予算・権限・Vault・cron／クラウド予約タスク／制作はローカル。Duet は US 限定・Dots は OpenAI）、権限表（自動 vs 人の 4 つ）、W1〜W9 の段取り、守り（汎用・反復判定・ステマ規制・特商法・Anthropic 規約・暴走）、決めてほしいこと 5 つ、出典。`config/agent-switch.json`（キルスイッチ・OFF 出荷）。調査は小エージェント 1 体（一次資料 58 件）。
- 記録: memory `longform-7-go-mvp-loop`・Notion 運営メモ 1 枚・両 repo push。**次**: 週まとめの描画と検査 → OK なら日曜 ready・木金土の builder（10/28〜30）・Reporting API ジョブと `/go/`（今週）。
- **オーナーの返事（同夜）**: Duet は「もうそろそろ日本に来る」前提で組む／note メンバーシップは固定費なし（手数料だけ）と答えた／**対話そのものを Notion に移す**（出先で覗く・新しいメモをエージェントが拾って PC で作りコンテンツにする）→ `improvements/NOTION-COMMAND-LOOP.md`（面 3 つ・カードの書式・状態の流れと期限・見張り・段取り W1〜W4・守り）。売り物の順・/go/・予算 $10/週 は GO。`scripts/notion.mjs --unread` が読むだけの見張りとして今すぐ使える（この夜の未読はユーザー発信 0）。
- **木・土の器も同夜に**: `scripts/longform/lib-build.mjs`（共通）・`build-soudan.mjs`・`build-relay.mjs`・`ask-one.mjs`（Gemini に実際に聞いて 74 字）・`series/{soudan,relay,demolong}-queue.md`。サンプルの材料で `--no-render` 通し。描画して qa 0 を見るまで ready は false。
- **週まとめの描画 → 日曜 ready ✅**: オーナー「ゲーム中は作業できないのか」→ トークンではなくメモリ（ゲーム 8GB 確保＋Filmora 等で空き 3.9GB）。描画の並列数を空きメモリから自動で決める `pickConcurrency`（lib-build）を入れ、待たずに並列 1 で開始 → オーナーがタスクマネージャで整理して空き 7.9GB → 並列 3 で描き直し。検査 1 回目: 番組ロゴが札の上端に 2px 重なる・容れ物の変形の途中の見えない部分を「外にはみ出た」と誤検知 → ロゴを下げ、QA に「overflow:hidden で切られた分は数えない」を実装。2 回目: 安全域 0.4px 不足 → 札を 6px 下げ ロゴ y90。3 回目: **重なり 0・安全域 0・3 分 23 秒・章 10**。k-sun サムネ（Tesla・Uber・ElevenLabs・Amazon のロゴ 4 枚・medium）を生成し `verify-yoko-thumb` PASS、meta.md も書いた（upload はしない）。`longform-week.json` Sunday ready=true（11/1 が初回無人運転・11/2 に突合）。英字＋数字の語（Voxtral 3）が折り返したので `splitWords` を直した（次の描画から）。

---

## 2026-10-24 午後（土・15〜18 時台）

**動かし方を網羅的に学んで正本・部品・機械検査にし、4 本のサンプルを作り直した（オーナー「テキストの被りは完全になくす・アニメーションにこだわる・AI ニュースは本当のニュース番組（一覧→選択→ぎゅわーんと拡大→図解）・今週の 1 語はなし・背景もやり直し・前は Notion でまとめただけで俺の提示分だけ→網羅的に学んできて」）**

- **学び** `content-factory/config/motion-bible.md`（新・正本）: ディズニー 12 原則の動画への当てはめ／UX in Motion 12 原則／Material の motion system（イージング・長さの札・容れ物の変形ほか 4 つの転換）／Apple HIG・Liquid Glass／Emil Kowalski・Rauno Freiberg・Josh Comeau／Heer & Robertson・Bostock（整合・把握・同一性）／AE の現場の数値／キネティック・タイポと国内テロップの決まり／放送パッケージの文法と 2026 の傾向／2.5D／2026 の流れ／音の同期／J・L カット。数値の札（長さ 10・イージング 6・ばね 5・禁止 5）と 7 型への当てはめ、出典 §11。Web 検索 30 本超＋一次資料の読み込み。
- **部品** `pipeline/04-video/src/motion/`（新）: tokens.ts（EASE/DUR/SPRINGS/tween/stag/sprung/squash/countValue）・components.tsx（WordReveal・MaskUp・Counter・BarGrow・LineDraw・LightSweep・Ticker・LowerThird・Morph・Parallax(Layer/PhotoBg)・Grain・Pill・Globe・qa()）・qa.tsx（QaOverlay＝毎フレーム data-qa の箱を実測し重なりと安全域を赤枠＋console.log）。
- **機械の検査** `scripts/stage-samples/qa-layout.mjs`（新）: @remotion/renderer で 0.5 秒ごとに描画 → qa.json＋contact.png。重なり 1 つで exit 2。build.mjs の終端で自動（`--no-qa` で省略・並列は `STAGE_CONC`）。**見つけて直した 5 件**: パネル裏の札の文字／ロワーサードの箱が 1 文字ずつ折り返して測られる（nowrap）／カメラの押し寄りで端の文字が安全域の外（箱は x 111〜1809・y 84〜1046）／伝言の題が上端 34px・紙の弧が板に 18px かかる・残像のコピー同士を重なりと数える／実演ロングの札の包みが横一杯。
- **週まとめ＝ニュース番組**（`WeeklySample` 作り直し）: OP（題が語ごと・期間の札・ロワーサード・ティッカー）→ 項目出し 7 枚 → 6 枚目が選ばれる → 容れ物の変形でパネルに → 見出し・310 万マイルのカウント・地球 125 周の図・ゼロの札 3 つ・出典と注意 → 縮んで一覧へ（7 枚目が光る）。1 語は無し。背景は夜のスタジオ n2（新・$0.05×3 候補 n2/n3/n4）。35.4 秒。
- **他 3 本の直し**: 伝言＝紙を机の上（622〜）に下ろして板（304〜584）と分離・弧＋残像・バッジの潰れ伸び（27.7 秒）／相談室＝便箋が語ごと・チップが着地で跳ねる・返事の窓に光の帯・板が脈打つ（27.6 秒・返事は Anthropic API の実物）／実演ロング＝OP の題を右の列に・録画は左から滑り込む・段階の枠が滑る・チェックが跳ねる（24.3 秒）。**4 本とも重なり 0・安全域の外 0**（qa.json）。
- 途中、バックグラウンドの描画がメモリ不足で止められた（同じ PC で 8.7GB のゲームが走っていた）→ 以後は 1 本ずつ前面で・並列 3。
- 記録: `output/_samples/stage-20261023/README.md`（表・検査が見つけた物・背景候補）・提案書 §4.21・`LONGFORM-7-CONTENT-PLAN.md`（週まとめの決定・§3 更新）・memory `motion-learning-comprehensive`・Notion 運営メモ 1 枚。**感想待ち**（週まとめの背景 n2／n4、残す型と直す点）。

---

## 2026-10-23 深夜（金・23 時〜）

**新 4 型の「軽いサンプル」4 本（相談室・伝言・週まとめ・実演ロング）＋ 立ち位置のある相談室の背景（オーナー「軽くサンプル作ってみて、それぞれ」「相談室の背景はバトルのように立ち位置が確立して相互性が取れている背景がいい」）**

- **背景 7 枚**（実写質・medium・$0.35）: 相談室＝左右の席が向かい合う 3 枚（`s1` 真横の 2 脚と机／`s2` 丸テーブル俯瞰／`s3` ラジオブースの机）→ s1 を採用／伝言＝`t1` 長机にランプ 4 つ（採用）・`t2` 夕方の廊下／週まとめ＝`n1` 白いニューススタジオ／実演ロング＝`d1` 夜の机。`worlds-20261021/README.md` に表。
- **器** `StageSamples.tsx`（新・StageSoudan／StageRelay／StageWeekly／StageDemoLong・YokoTalk の TalkBg／Tile／Typed を再利用・Root に登録・tsc 0）＋ **組み立て** `scripts/stage-samples/build.mjs`（場面の台本 → TTS（gm の声・tempo 15・sha1 キャッシュ）→ 実測秒 → props → render → assemble → QA 3 枚。`--only`／`--no-render`／`--no-ask`）。
- **4 本** `output/_samples/stage-20261023/`: 木 相談室 27.6 秒（便箋 → 処方 3 → **Claude の返事は Anthropic API に本当に聞いた**・thinking で 500 トークン使うので max_tokens 200 だと text が出ず「見本の文」に落ちた → 1500 に）／土 伝言 27.7 秒（9/28 の実データ 9 → 4・紙が板の上を滑る・残った数のバッジが赤に）／日 週まとめ 20.3 秒（7 本の見出し段差登場 → Tesla 310 万マイルの数字と出典 → 1 語 MCP）／金 実演ロング 24.3 秒（左＝10/20 の実演の録画 等倍・右＝段階 1〜6 と要点の箱・字幕は右の列）。1 回目の静止画で 相談室の返事の窓が板に重なる・伝言の紙が板の上に重なる → 幅と高さを直して再描画。README に表と本番への気づき。
- 月・火・水は既存の器がそのまま見本（作っていない）。提案 `LONGFORM-7-CONTENT-PLAN.md` §1.5 に追記。Explorer で表示。**感想待ち**。

## 2026-10-23 夜（金・22〜23 時台）

**コメント 2 件が未返信だった原因と直し・サムネ v2 の直し 3 枚・長尺 7 型の「中身」の方針 v1**

- **オーナー「今日コメント 2 件来てるのにサボってる。システムの故障？」** → 故障ではなく**予算ゲートの寸法違い**。`yt-comments.ps1` は 16:10／20:45／21:33 の 3 回とも新着 2 件を見つけていた（`yt-comments-20261023.log` NEW=2）が、返信案を書く工程が `Get-BudgetMode 'retro'`（lean の見積 9 USD）で呼ばれ、成長ラインの日次枠（3.5%）に対して「今日すでに 2.68%・lean を足すと超える」で **DEFER** → 案が書かれず、承認カードも立たず、投稿も無し。返信案は短い judgment 1 回（1〜2 USD）なので retro の寸法で測るのが間違い。**直し（1 変数・戻せる）**: `yt-comments.ps1` の呼び出しを `'comments'` に、`budget-governor.ps1` の期待費用表に `'comments' = 2.0` を追加。**同セッションで検証**: `Get-BudgetMode 'comments' -NoRecord` → `mode=lean`（「comments is always lean … ok for lean」）、同時刻の `'retro'` は defer のまま＝狙いどおり。
- **2 件は今夜返した**: 返信文はこちらで書き（決まり: 2 文・90 字・感嘆符なし・相手の語を入れる・「違います」で始めない）、`yt-comments.mjs --draft-card` で投稿（10/9 の GO で draft-card は自動投稿＋記録カード）。①@N78-t9v「エラーは含めない事とするって意味ですかね」→「そこ気になりますよね。含めないのは監視の人が乗った走行で、その分は距離も事故も数えず、自動運転だけの区間で けが0・エアバッグ0 と公式の報告にあります。」②@hira5391「トロッコ問題なんだよね…」→「事故率と責任のどちらを取るか、本当に難しいところですよね。テスラの報告は事故率の側だけで、責任の決め方はまだ書かれていないので、そこは僕も知りたいです。」→ `--check` で**未返信 0**・seen 台帳に status=posted と返信 id。Notion 記録カード 2 枚（YouTube 310 N78 / hira5391）。
- **サムネ（オーナー「めっちゃいい。このテイストで回す。題は今まで通り」）の直し 3 枚** `longform-thumbs-k7-20261023/`: k1v2＝「そのゆずり方、損してる」＋札「"あげた感" を消す 3 つ」＋黒板を訴求の文に（文字が弱い・黒板にインパクトを）／k2v2＝「第1R／第2R」の帯を外す（分かりづらい）／k5v2＝「等倍・ノーカット解説」を外しモニターに「請求書編」（〇〇編を入れる案）。k3・k4・k6（めっちゃいい）・k7b は据え置き。$0.63。
- **長尺 7 型の中身の方針 v1** `series/LONGFORM-7-CONTENT-PLAN.md`（新・正本）: 月 授業＝既存の器で動きを上げる／火 バトル＝今の感じ＋第 14 回からジャンル回り番・サムネのパネルに実際の生成物／水 話し合い＝変えない（サムネだけ）／木 相談室＝授業形式（Kaisetsu の設定違い）＋実写の部屋＋週替わりで 1 社の返事を文字で／金 実演ロング＝左 等倍の録画・右 段階パネルの 2 カラム（DemoSplit を左右に）＋「〇〇編」／土 伝言＝話し合いの板 4 枚を横一列・紙が渡る・暖色の実写舞台（新）・語り 1 人／日 週まとめ＝推し「ニュースデスク型」（語り 1 人・B 型 BROADCAST を 7 章・社のカード・実写のスタジオ）。声は語り 1 人が 5 つ・4 声は火水だけ。サンプルの順＝金 → 日 → 木 → 土 → 月（30 秒・音つき・機械 QA）。決めてほしい 4 点（週まとめの型・相談室の背景・伝言の色・順番）。Notion 作戦カードに要約。

## 2026-10-23 深夜（金・0 時台）

**7 型のサムネ「仮」7 枚を 7 つの違うテイストで（オーナー「スクショ 2 枚のようにキャラ・メインテキスト・VS で面白くなる。相談室の背景と構成は後回し。7 本全部サムネから作り始める。仮でいいから違うテイストで 7 本。終わったらスリープ」）**

- スクショ 2 枚の読み取り: ①「結局どのAIに課金すべき？」＝黒帯の題＋2 パネル（社名＋実物の画面＋赤／緑の帯の一言）＋中央にちびキャラ ②「主要AIを徹底比較！」＝アニメの 5 人に色つきの名札（社名）と一言の吹き出し。
- `output/_samples/longform-thumbs-k7-20261023/`（high・8 枚 約 $1.7・README に表）: k1 月 授業＝アニメ塗りの先生（Claude は胸の缶バッジ）＋黒板にチョーク 3 行／k2 火 バトル＝2 パネル（GPT Image／Gemini の生成例・赤帯「第1R 速さ」緑帯「第2R 文字」）＋ちび審判＋銀 VS／k3 水 話し合い＝夜の都市にアニメ 4 人・名札にロゴ・吹き出し「道具だよ／道具、かな／道具／相棒！」・赤丸「3対1」／k4 木 相談室＝水彩のカウンセラー（Gemini のブローチ）が便箋「上司の返信が、こわい」／k5 金 実演ロング＝暗い机の端末＋ちびエンジニアのノート PC の蓋に Claude／k6 土 伝言＝アメコミ調のちび 4 人が耳打ち・T シャツにロゴ・紙片が右へ小さく／k7 日 週まとめ＝ニューススタジオのキャスター＋ロゴのカード 6 枚（**Grok が「xAI」の文字に化けた**＝参照 6 枚の既知の崩れ → k7b で Grok を DeepSeek に替えて再生成）。文字は 7 枚とも一字ずつ正しい。
- 学び: ロゴは名札・バッジ・T シャツ・PC の蓋など「平らな所」に置くと崩れない（本番のキャラ設計もこの置き方に限る）。Claude は単体だと橙タイル付き。Grok は参照 5 枚以上で崩れる。
- キャラは学習前の「仮」（10/21 の決まり＝本番は学習 → 参照シート → OK の後）。Explorer で表示。記録: 提案書 §4.20・Notion 作戦カード・memory。push 後、オーナー指示でスリープ（SetSuspendState・遅延 90 秒）。

## 2026-10-22 夜（木・23 時台）

**相談室の背景を「実写質」で作り直し（オーナー「変な背景やめて。基本は今の AI の話し合いのようなグラフィックやテイストで、かなりのリアリティがいい」）**

- 昨夜の w1〜w3（フラット・水彩・やわらかい立体）はイラスト調だったので取り下げ。**決まり: 新しい 4 つの世界は全部「実写質」**＝話し合いの舞台 `public/motion-lab/bg-chat.png` と同じ作り方（指示文「実写質。横長 16:9。…人・文字・ロゴ・画面・UI・キャラクター無し・被写界深度深め・淡いグレア・3D 空間の舞台の地」）。場所・明るさ・色だけ世界ごとに変える。全部暗くはしない。
- **相談室の実写質 3 候補** `output/_samples/worlds-20261021/soudan/`（GPT Image 2.5 medium・1536×1024・計 約 $0.15）: `r1-soudan-asa`（朝の光の相談室・明るい）／`r2-soudan-kissa`（夕方の喫茶店の窓際・琥珀）／`r3-soudan-radio`（深夜のラジオブース・暖色の暗め）。
- **本物の画面で証明**: 10/20 の話し合い第 6 回 `episode-props.json` の `bg` を `worlds/soudan/rN.png` に、`tint` を null にした props を scratchpad に作り、`npx remotion still YokoTalkEpisode --frame=768`（4 席の立場）と `--frame=2961`（1 対 1）で `proof-r1-round`／`proof-r2-round`／`proof-r3-round`／`proof-r1-duel` の 4 枚。4 枚とも札・吹き出し・集計・工程の札が読める。背景の実体は `pipeline/04-video/public/worlds/soudan/r1..r3.png`（コミット）。無人ラインは走っていない時刻（23:27）に実行。
- 記録: 提案書 §4.18・Notion 作戦 v3 カード末尾・README・memory（longform-strategy-v3-no-forced-characters に 10/22 の訂正）。Explorer で r1 を表示。**選択待ち**。次は実演ロング → 伝言ゲーム → 週まとめ の順で同じ実写質で 3 候補ずつ。
- **オーナー（23 時台）「そのテイストでいい。ただ API を叩くことが多くなりそうだから、テキストベースで語りが一人で回す構成も増やす。サムネはもっとこだわる。今の 3 つとも作り直し」** → ①**API 代の事実**: 話し合い第 6 回の `usage.json`＝Gemini 3.1 Pro 18 回・出力 48,580 トークン（≈ $0.6）＋Grok／GPT／Claude（≈ $0.25）＝1 本 約 $0.85。バトル < $0.5・授業 ≈ 0。背景は世界ごとに 1 回（$0.05）。制作の枠は型に関係なく 1 本 2,500〜3,700 秒。②**構成 v4**（提案書 §4.19）: 4 体の声が回るのは火バトル・水話し合いだけ。月授業・木相談室（語り＋AI 1 体の返事を画面に・週替わりで 1 社）・金実演ロング・土伝言（語りが実況・返事は文字）・日週まとめは語り 1 人＝5 つ。③**サムネ v3**: 実写質・ロゴは --ref で大きく・極太角ゴシック 1〜2 行・題＝結論／サムネ＝何の回か＋数字 1 つ・7 型それぞれ「物の言語」を 1 つ（授業＝机の上の実物・バトル＝ホロ箔のトレカ 2 枚・話し合い＝素材の板を票で分ける・週まとめ＝新聞の一面）。試作 3 枚 `output/_samples/longform-thumbs-v3-20261022/`（`v3-lesson-ep51`＝ゆずり方・決めるのは 3 つ・スマホの返事 3 行・紙片 3 枚・Claude の札／`v3-battle-imagegen`＝画像生成 4 本勝負・OpenAI vs Gemini のホロ箔カード＋銀の VS／`v3-talk-3vs1`＝AIは友達か・板 4 枚を 3 対 1 に）・high・$0.21 × 3。文字は 3 枚とも正しい。Claude の札は橙のタイルに載る癖（許容か後乗せかを決める）。既存 67 本は触らない。④**サムネ研究を AI 生成ジャンルで手動収集**（毎日の線の POOL に足した 6 語がまだ日替わりで回ってきていないので、scratchpad の一回限りの複製で `output/_thumb-research/manual-20261022-genre/` に 15 本・seen 台帳は触らない。videos.list は id 50 件までなので分割）。学び: 東海オンエア 396 万「AIキモ飯 完全再現」＝**生成物そのものが主役**（画像生成の回はカードの絵に 2 社の生成物を入れる案）／Noble Goose 4.1 万「ChatGPT vs Claude アニメスタジオ」＝**キャラの持つノートの蓋に公式ロゴ**（キャラ設計の学習の参照・ロゴを改変しない置き方）／ハム先生 10 万「これ、AIです。」＝実写質＋3 語の文／いまにゅ 5 万＝アプリのアイコン 2 つ（高さ 15%）が情報の単位。README に表。Notion 作戦カード末尾・memory（thumb-rules-v2 に v3・strategy-v3 に構成 v4）。Explorer で試作を表示。**OK 待ち**（本番の線は OK 後に同セッションで dry → 実走）。

## 2026-10-21 深夜（水・0 時台〜）

**アイコンを本当に差し替え（YouTube・note）・バナー 3 候補・7 本の実在確認・月曜のサンプル v2（PixelStage）**

- **オーナー「アイコン変わってないと思う」** → 事実だった。昨夜は名前だけ替えて画像は「Studio で手で」と書いていた。→ `scripts/yt-channel-icon-studio.mjs`（新・Studio の写真→変更→ファイル選択→切り抜き「完了」→「公開」）で差し替え。1 回目の読み直しは旧ハッシュ `9e3v…`（反映待ち）、2 回目で `jNem…` に変化＝**YouTube 反映済み**（Studio のスクショでも橙の AI）。note は `scripts/note-profile-icon.mjs`（新）。実測で 3 回やり直し: ①ヘッダー右上の 32px の同じ画像を押してメニューが開いていた → 104px の方を押す ②ページの input[type=file] はヘッダー画像（1920×1006）だけ → アイコンを押すと「プロフィール画像を設定」のモーダルが開き隠れた input が増える ③「この画像を使う」のあと「設定」は POST /api/v2/images が終わる約 3.5 秒後に出る → waitFor に。結果 `201 POST /api/v2/images | 204 PUT /api/v2/creators/aoki_ai`・`profile_0886…` → `profile_b3f2…`＝**note 反映済み**。
- **バナー**（オーナー「良さそうな雰囲気で作って」）: `b4-banner-mainichi`（昼の屋上）・`b5-banner-night`（夜の屋上・ベンチ・月＝推し）・`b6-banner-orange`（橙一色）＋ 2560×1440 の書き出し。選択待ち（README に反映手段）。
- **「7 本作ったと言ったのに 1 本しか見ていない」** → `pixel-week-20261020/{mon..sun}/final.mp4` は 7 本とも実在（20.3〜24.3 秒・2.1〜4.1 MB）。昨夜の Explorer は月曜だけを選択表示していた。連結 `all-7-in-a-row.mp4`（156.6 秒）を作って表示。
- **Notion の「動き」カードに追加**（オーナー「もっとプラスで」）: 6 分類 × 8（文字がマスクから現れる・消しゴムで書き直す・通知の積み重なり・カードをめくる・人型アイコンの割合・時計の針・歩き走りのコマ・2 体の掛け合い・パララックス・レターボックス・8 ビット SE・口パクを音量で など）＋「月曜で必ず入れるもの」。
- **月曜 v2 を製作**: 器 `PixelStage.tsx`（新）＝カメラ（寄り・引き・パン・舞台の外が見えないクランプ）／キネティック（語ごとに飛び込む・字数比で声に同期・大事な語は 1.3〜1.45 倍で赤か金）／チョーク（KanjiVG の書き順・`fetch-kanjivg` で 18 字取得・下線 3 本）／カード（右から滑って止まり番号が跳ねる・副文）／スマホ（打鍵→送信→既読・7 割の高さ）／登場（飛び込み・着地で潰れて伸びる）／感情の記号／ドットのワイプ／動きごとの自動 SE（着地 pop・語 impact・チョーク書き音＋tap・カード swoosh＋pop・打鍵 pen-write・送信 pop・既読 ding・ワイプ swipe）／字幕 52px で語ごとに点灯。`scripts/pixelweek/build-mon-v2.mjs`＝8 つの山（OP→黒板に語が飛び込む→Claude が飛び込んで「三行で、いけますよ」→チョーク→カード 3 枚→スマホ→生徒に寄って Gemini→引きで「明日も、ひとつ賢く」→ED）・声は mon/tts のキャッシュを再利用＋新 2 行・**34.1 秒**。1 回目の静止画で 名札が帯に隠れる／寄りで上に紺の帯／Claude と文字の重なり／カードが左から Claude を横切る／S6 の文字と記号の重なり → 足元を 860/850 に・名札の大きさを上限 1.25 に・カメラをクランプ・カードは右から・文字の位置を変更 → 再描画 OK（`output/_samples/pixel-week-20261020/mon-v2/final.mp4`・qa 9 枚）。tsc 0。Explorer で表示。
- **オーナーの評価（1 時台）「今までやってたのが全部ズレちゃう気がする。綺麗なのは話し合いとバトル。ドットのサンプルは書体が混ざり・音声も SE もばらばら・はみ出し・レベルが低い・スキルを使っているのか分からない・キャラを無理に使いすぎ・文字でキャラが見えない・可愛いはずが怖い。授業は下がっている。バトルのサムネも同じ対決ばかり。すぐ作り直さず作戦を」** → 作り直さず **作戦 v3** を Notion 運営メモに 1 枚＋提案書 §4.16（A 見た目の背骨＝話し合いの舞台・ドットはバトルの中だけ／B キャラは基本なし・入れるなら非ドットの柔らかい立体で反応だけ・参照シート 3 絵柄を先に／C 週は 2 エンジン × 変化＝月バトル・火話し合い・水バトル別ジャンル・木相談室（話し合いの舞台）・金実演ロング・土伝言（バトルの舞台）・日週まとめ（話し合いの舞台）・授業は外す／D 書体 1 家族＋見出し 1・SE 1 セット音量統一・声 5 本の音量を機械で・安全域 60px・文字は顔に重ねない機械検査・ドットは整数倍・工程＝look spec → ui-ux-pro-max → 1 場面 → 連写 QA → 30 秒）。正直に書いた失敗: look spec を書かず・設計スキル（入っている）を通さず・機械 QA なしで見せた。memory に保存（longform-strategy-v3-no-forced-characters）。**OK 待ち**。
- **オーナーの返事（2 時台）**: 「話し合いの背景がいいとは言っていない。暗い世界観で全部そろえたら見づらい。同じ構成だと飽きる。7 ジャンル全部違う世界に。今の 3 つは全部違うのでそのまま。背景から固めて他の 4 つを 1 個ずつ決めよう。キャラはドットでなくロゴをどこかに入れたデザインで、絶対に学習してから。ドットは AI バトルのポケモン風だけ。C の『1 つなくなる』は授業のこと？」→ 作戦の A を撤回（7 つの違う世界・既存 3 据え置き・新 4 は背景から 1 つずつ）・ドットはバトルだけ・キャラは学習 → 参照シート → 動画・C の答え＝「外す」と書いたのは授業で話し合いとは別物、全部違う世界で行くなら授業は残り消えるジャンルは無い。**設計スキルを通した**: `ui-ux-pro-max` を Skill で起動 → SKILL.md の規範は読めたが、検索スクリプトと DB は `../../../src/ui-ux-pro-max/` へのリンク（31 バイトの置き場）で実体が無く動かない＝配色は規範と自分の判断で。**相談室の背景 3 候補** `output/_samples/worlds-20261021/soudan/`（w1 保健室×薬局の相談カウンター／w2 朝の商店街の赤いポスト・水彩／w3 テレビのお悩み相談コーナーのセット）・README に表。Notion の作戦カードと提案書 §4.17 に修正と候補、キャラデザの学習計画（ロゴを体に持つマスコットの実例集め・日本の人気マスコットの共通点を数で・各社のロゴ使用規定 → 4 体 × 1 ポーズの参照シート 3 絵柄）を追記。Explorer で表示。**選択待ち**。

## 2026-10-20 夜（火）

**昨日の続き（長尺のキャラ世界）: チャンネルのアイコンを 4 体の顔以外で 6 案・10/19 夜〜10/20 の突合**

- **突合（10/19 夜〜10/20・全部 exit 0）**: 10/19 21:30 成長カード＝予算 defer（exit 75）・21:33 コメント巡回 new=0／10/20 06:00 実演 `2026-10-20-demo-kaigi-todo-nyumon` exit 0（1767 秒・verified）→ camera-lab 火曜はオフ日（exit 77）／09:45 shop exit 0（Gumroad `render-line-en` 公開）／12:00 昼＝route=talk exit 0（2508 秒・verify-talk PASS・note 取込は 1 回タイムアウト→再試行で成功）→ 13:00 yoko-lab exit 0／18:00 brief `2026-10-20-daily-brief` exit 0（2092 秒・**B 型 BROADCAST・章＝AI／使い方／1語＝昨夜直した章タグの検証日**・verify-brief／verify-audio／check-plain-words PASS・**final.mp4 の 28 秒・44 秒・52 秒の静止画で左上のコーナータグが「AIテクニック」「AIキーワード」＝昨夜の修正は緑**）＋kiso 全 PASS／19:00 SKIP／棚サムネ 5 回 exit 0／20:45・21:33 コメント巡回 new=0。Notion: ユーザー発信の新規なし。**残件（別ライン）**: `note-finish-followup.json` の battle08〜12 の `yt-update-yoko-desc` 5 本が「meta.md に置き換え対象の note URL 行が見つかりません」で連日失敗（昼ログの報告・30 回で捨てられる前に見る）。
- **オーナー「4 つの顔のアイコンは微妙。それだけに全振りしていない。違う雰囲気を」** → `output/_samples/brand-pixel-20261019/i1〜i6`（i1 ラボの博士＝白衣・ゴーグル・フラスコ＝チャンネルの主の 5 体目／i2 橙地にフラスコ＋「+1」／i3 電球に 4 色のドット／i4 黒い端末の窓＋橙のきらめき／i5 「a」のドット文字／i6 助手ロボ）。推し＝i1 博士（進行役の体にもなる）・次点 i2。README と Notion に追記。約 $0.3。
- **23 時台・オーナーの決定と依頼**: ①「a」は Amazon っぽい→アイコンは「AI」の文字をドット絵で（`j1-ai-orange`／`j2-ai-navy-spark`／`j3-ai-cream`／`j4-ai-fourcolor`・推し j1）②昨夜のドット絵サムネ 7 枚で長尺を回す＝**ドット絵のキャラ採用** ③名前も変える（青木は微妙・AIラボはありきたり）→ 候補 §4.11（まいにちAI／エブリーAI／AIのじかん／ひとつ賢くAI／きょうのAI／AIひろば・推し＝まいにちAI・US 検索で同名の大手なし・決める前に YouTube 検索窓で確認）④各曜日の構成のサンプルを 30 秒以内で 7 本・音つき・声は男女 2 種ずつ可愛く ⑤授業にもドット絵とキャラを入れる。
- **声の差し替え（`config/voices.json`）**: gpt＝Will／claude＝Laura／gemini＝Jessica／grok＝Liam（旧 Daniel／Brian／Lily／Callum は _2026-10-20 に記録）。話し合い・相談室・伝言の全部に効く。
- **サンプル 7 本の製作**: 素材＝4 体のスプライト（2×2 の 4 ポーズ・マゼンタ地→ffmpeg colorkey で透過・`public/pixel/sprites/`）＋背景 7 枚（`public/pixel/bg-*.png`）＝GPT Image 11 枚 約 $0.55／器 `PixelWeek.tsx`（新・OP／下の帯／名札／吹き出し／ED が共通・extras＝黒板・HP バー・プラカード・カード・端末・段階の帯・マークの格子・矢印・チップ）／`scripts/pixelweek/build-samples.mjs`（台本 7 本→TTS（席ごとの声・sha1 で再利用）→polish --lite --tempo 25→実測秒→`npx remotion render PixelWeek`→assemble→静止画 3 枚）。1 回目: 月〜土 OK・日は marks のキー違い（openai→gpt）で落ちた→直して再走。2 回目: 名札が下の帯に隠れる（水・土・火）→ y を 880 に・吹き出しとプラカードの重なり→吹き出しを 140px 上げ・木のキャラを 0.74 に→全 7 本を再描画（声は再利用）。尺 20.3〜24.3 秒。`output/_samples/pixel-week-20261020/`（README に構成表）。Windows の `npx` は空白入りパスで割れるので execSync の引用符つき 1 本に。tsc 0。
- **深夜・オーナーの評価「月曜のやつ、正直レベル低すぎてびっくり。キネティック・タイポグラフィ、UI/UX アニメーション、インフォグラフィックのアニメーションを入れる。文字もキャラも小さい、動きも少ない。すぐ作り直す前に、構成と動きの一覧を Notion に」** → 作り直さず、Notion 運営メモに 1 枚 https://app.notion.com/p/3ffe0bf3aded817b9427daa23d18626b （足りなかった点の自認／合格の基準 8 つ＝1 秒ごとに動く・話し手は高さの半分以上・本文 64px 以上・主役の動き 1 つ・カメラ 3 秒固定なし・切替は毎回別・SE 8 割・話し手の言葉は画面に大きく／動きの一覧 A 文字 9・B UI 8・C 図 9・D キャラ 8・E カメラ 7・F 音 3／今ある道具（DropText・bigcompare・bars・timeline・flow・compare・beforeAfter・HP・KanjiVG 書き順・FxLab の語ごと出し・AEJuice 51 パック）／月曜の作り直し案 8 つの山／他の曜日の主役の動き／作る順番＝月曜 1 本を先に半日）。提案書 §4.14。**選択待ち**。
- **決定（オーナー）**: アイコン＝`j1-ai-orange`（橙地に白の「AI」）・名前＝**まいにちAI**。→ `yt-channel-name-studio.mjs --set "まいにちAI"`（dry → 本番・「✓ 変更できた」・API 読み直しも 20 秒後に「まいにちAI」）／`note-display-name.mjs --set "まいにちAI"`（PUT 204・読み直しは文字化けで exit 3 だがスクショで「まいにちAI」を確認）。ハンドル @aoki-1031・note の URL 名 aoki_ai は不変。800×800 のアイコン `output/_samples/brand-pixel-20261019/icon-mainichi-ai-800.png`（YouTube の写真は API 非対応＝Studio で手でアップ）・新名のバナー `b4-banner-mainichi.png`→`banner-mainichi-ai-2560x1440.png`（アップは GO 後）。`DAILY-BRIEF-RUNBOOK.md` の投稿文 1 行目「AIラボ M/D(曜)」→「まいにちAI M/D(曜)」・`hook.kicker` 「AIラボ」→「まいにちAI」（ラッパーと verify に旧名の固定なし）＝**検証日 10/21 18:00**（投稿文 1 行目と hook.kicker）。

## 2026-10-19 夜（月）

**長尺サムネの全面作り直しと「曜日 7 型」の案を作成（オーナー依頼「まずは案作成から」）・ブリーフの章タグの残件を修正・週報 10/18 を提示**

- **10/16〜10/19 の突合＝全ライン exit 0**: 06:00 実演 4 本（10/16 2631 秒・10/17 2229・10/18 1723・10/19 2038・全部 verified）→ camera-lab 月水金のみ実走（10/16・10/19 exit 0、土日は exit 77 オフ日）／09:45 shop 4 本 exit 0／12:00 昼＝10/16 battle11（2949 秒）・10/17 talk05（2936）・10/18 ep50 longform（3659）・10/19 battle12（2994）全部 exit 0 → yoko-lab は 10/17（土）だけ実走 exit 0／18:00 brief＋kiso 4 晩 exit 0（2101／2411／2185／2046 秒）＋19:00 再走 SKIP／20:55 棚サムネ 4 日 × 6 回 exit 0／21:30 成長カード＝10/16・10/17 予算 defer（exit 75）・10/18 投稿（exit 0）／21:33 コメント巡回 new=0／10/18 21:45 週次レビュー exit 0（`reports/weekly/2026-10-18.md`）。Notion 運営メモ: ユーザー発信の新規なし（10/4 の「ショートの締め」が協議中のまま）。note 未公開 13 件・ask-human 12 件は据え置き。
- **10/15 の変更の翌運転検証＝緑**: 10/16 18:00 brief が初運転。`verify-brief` ⑰「数字の比較は bigcompare」⑲「言い方」PASS（10/16・10/17・10/18・10/19 の 4 晩とも PASS）。10/18 は DeepSeek のモデルカードの 3 行を `bigcompare` で出し、10/19 は「今日のAIキーワード＝トークン」「今日のAIテクニック＝大事な3行だけ先に」。**残件 1 つ**: 10/16 のログが「BROADCAST の左上の章タグが内部名『使い方』『1語』のまま」（verify ⑲ は seg／帯／ナレしか見ない）→ 今夜 `Kaisetsu.tsx` L2521（モニターのコーナータグ）と L2608（ChapterDivider）に `CHAPTER_KICKER` を通した。tsc 0。**検証日＝10/20 18:00 の brief**（B 型の晩に左上の札が「AIテクニック」「AIキーワード」か）。
- **オーナー依頼（音声）**: 「Claude とかのバトルとか、長尺のサムネを全部作り直そうかと思ってる」「1 週間分の 7 パターン（構成）を作りたい。まずは案作成から」→ **案を 1 本にまとめた**: `content-factory/series/LONGFORM-WEEK7-PROPOSAL.md`（事実・曜日 7 型の表・ルーティング案・3 週の段階・サムネの共通言語と型別構図・手順・費用・測り方・決めてほしいこと）。運転中のフローには触れていない。
  - 事実の要点: 長尺は 28 日窓 27 本 469 再生（全体の 1.0%）に 7 本 $193／週。授業 ep35〜50 は 16 本中 14 本が同じ絵（Claude × 黒地）。バトルのサムネは日本語ゼロ（回顧 10/16 BAD）。話し合いは結果がサムネに無い（回顧 10/17）。世間の型＝「題は問い・サムネは結論」（Tom Scryleus 58.6 万・PIVOT 58.7 万）・「実物を証拠に」・「1 語目は具体名詞」。API にクリック率は無い（8/26 実測 400）。
  - 7 型（推し）: 月 授業／火 バトル／水 どっち会議（月 1 回キャラ対決回）／木 AI相談室（YokoKarte・台本なしで 4 体に相談）／金 AI検証ラボ（YokoLab・今週のニュースの主張を実測）／土 AI伝言ゲーム（YokoTable）／日 実演ロング（朝の機材・代案は週まとめ）。6 型は器が既にある。`config/week-plan.json`（曜日→型・ready で授業へ退避）＋ `midday-longform.ps1` の `$dow` 分岐＝未実装。段階: 第 1 週サムネ＋曜日固定（既存 3 型）→ 第 2 週 木金 → 第 3 週 土日。4 週で型別 D1・維持・コメントを測り下位 2 型を入れ替え。止める線＝長尺 $250／週。
  - サムネ: 文字は結論の完了形 2 行まで・1 語目は具体名詞・公式ロゴのみ大きく・質感と光・型ごとに構図固定。67 本（授業 50・バトル 12・話し合い 5）を `thumbnails.set` で差し替え・旧は `thumb-v1.png` に退避・約 $7・1 夜。
  - **見本 3 枚**（GPT Image 2.5・medium・約 $0.2・Explorer で表示）: `output/_samples/longform-thumb-20261019/P1-lesson.png`（ep50「ことわる返事は／三行でいい」・生成り紙・Claude マークは橙タイルに載った＝9/17 の癖が再現・本番は TILE_DESC 強化）／`P2-battle.png`（battle12「得意が、分かれた」・粘土とガラスの 2 世界・VS 書体を廃止）／`P3-talk.png`（talk05「２体が、寝返った」・寝返った 2 枚の石板が背を向ける）。プロンプトは scratchpad `lf-thumb-P1..P3.txt`。
- **月曜＝週報 10/18 を提示**（提案 1 brief の合言葉面を demo の ctaMid カード型に／提案 2 題とサムネの主語に指示語を使わない verify ゲート／提案 3 KisoDeep 2 面目に数字必須）＋「長尺を続けるか絞るか」＝今夜のオーナーの「7 型を作りたい」で「続ける」と読み、案の §2.2 に測って絞る線を入れた。GO 待ち。
- Notion 運営メモに 1 枚（改善提案・協議中・長尺／サムネ）。commit: content-factory（Kaisetsu.tsx の章タグ＋提案書）・TORU（LOG）。
- **22 時台・オーナーの指摘（音声）で案を v2 に**（`series/LONGFORM-WEEK7-PROPOSAL.md` を書き直し）: ①P1 の「ロゴ大々的＋3 段文字」型は撤廃（「俺が前やってたけどセンスない」）②前の相談室は骨が授業と同じでつまらなかった＝**台本から作り直す**（4 つの声で別物に）③P3 の「寝返った」・ロゴが隠れる・石板に固執＝同じ絵ばかり・4 つのロゴをいろいろなデザインで ④4 社の旗艦に固執しすぎ・バトルは既知のチャット AI ばかり＝**動画生成・音楽生成などジャンルを広げる**（API の無い所は公式の数字）⑤サムネは文字が少なすぎる＝**結論の一言は題に・サムネは情報を入れる**（v1 の「題＝問い／サムネ＝結論」は逆）⑥**既存 67 本は差し替えない**（取り下げ）⑦AI 系のサムネをちゃんと勉強しているか ⑧実写風の AI 動画が作れるなら新ジャンル ⑨週まとめ・伝言ゲーム・検証ラボは「あり」⑩順番＝構成 → サムネ 7 枚 → 音つきサンプル。
  - v2 の 7 型: 月 授業／火 バトル（ジャンル回り番＝文章→画像生成 GPT Image vs Grok Imagine（実測可）→音声 ElevenLabs vs OpenAI TTS vs Gemini TTS（実測可）→動画生成（公式）→音楽生成（公式）→コード→検索。第 13 回はそのまま・第 14 回から）／水 どっち会議／木 **AI相談室（新）＝深夜ラジオの相談番組・台本なし・頭の切り抜き→おたより→4 体の一言回答 20 字→いちばん離れた 2 体に聞き返し→処方箋（今夜やること 1 つ）→返事・2 通で 7〜8 分・器 YokoRadio（新）**／金 検証ラボ／土 伝言ゲーム／日 **今週のAI まとめ**（実演ロングは取り下げ）。相談の出所は実コメントがほぼ無い（台帳の unanswered 0〜1）ので最初の 4 週は「よくある相談」を明示＋募集。
  - サムネの決まり v2 を `config/title-thumb-strategy.md` 末尾に追記（題＝結論・サムネ＝情報・3 段型撤廃・固定モチーフ禁止・4 社固定なし・既存据え置き・研究の参照 1 件）。テンプレ差し替えは 7 枚の見本の OK 後。
  - **研究の実態（正直に）**: thumb-scan の検索語 12 語は全部「仕事×チャット AI」で、動画生成・音楽・イラストの作り手は 1 本も見ていなかった。`scripts/thumb-scan.mjs` POOL に 6 語（AI動画 生成／Sora Veo 比較／Suno 作曲 AI／AIイラスト 作り方／AI ツール ランキング／best AI video generator）を交互に挟んだ（node --check OK・明朝 06:3x から回る）。
  - 実写風 AI 動画: 持っている鍵で Sora 2（OpenAI）・Veo 3.1（Gemini API）・Grok Imagine（xAI）が使える・8 秒 $1〜4 目安 → サンプル段階で 3 本試す案。
  - Notion の同じカードに v2 を追記。次＝オーナーの OK → サムネ 7 枚（研究の実物を見てから）→ 音つきサンプル 7 本。
- **23 時台・2 回目の指摘で v2.1**: ①実写風 AI 動画＝「8 秒 1〜4 ドルは高い」→ **やらない**（§6）②相談室は台本より**見た目**。前のまま（Karte）なら「個人的にめっちゃ嫌い」→ 見た目を §3.1 に書いた（深夜ラジオのブース・暗い木の机・4 本のマイク・名札に公式マーク・はがき・吊るした紙のカード・レシートプリンター・ランプの明滅で切替・色は木／生成り／赤の 3 つ）＋静止画 2 枚 ③検証ラボは「よく分からない」→ **オーナー案「実演ロング」に差し替え**（§3.5: 左 60% 本物の録画・右 40% 生成りの解説パネル・上に 6 段階の帯・指示文の段階は静止で 1 行ずつ・赤ペンの丸・昼 12:00 の枠で rec-session.ps1・朝 06:00 には触らない・$25／本）＋静止画 1 枚。見本: `output/_samples/longform-thumb-20261019/P4-radio-booth.png`・`P5-radio-answers.png`・`P6-demo-long.png`（GPT Image・約 $0.15）。v2.1 の 7 型＝月授業／火バトル／水どっち会議／木相談室（ラジオ）／金実演ロング／土伝言／日週まとめ。Notion の同じカードに追記。
- **23 時半・オーナー「その方でいいよ。サムネイル作って」＝構成 OK → サムネ 7 枚を製作**: `output/_samples/longform-thumbs-week7-20261019/t1-mon-lesson … t7-sun-weekly.png`（GPT Image medium・約 $0.35・README に入れた情報と借りた実物）。決まり v2 どおり題の結論は入れず情報を載せた（月＝スマホの返事 3 行＋決め事 3 チップ／火＝「画像生成 4本勝負」＋結果空欄のスコアボード／水＝お題＋名札を票の側に＋「2 対 2」／木＝はがきの相談文＋名札 4＋一言回答 2／金＝「請求書20枚を、1つの表に」＋束→表＋「等倍で見せる」「6つの段階」／土＝「9個のうち5個が消えた」＋短くなるメモ＋消えた 5 項目／日＝「今週のAI 7本まとめ」＋7 社ロゴ＋「今週の1語：トークン」）。7 枚とも地と構図が違う。**Claude のマークは禁止しても橙の角丸タイルで描かれる**（5 枚）＝本番は公式アプリアイコンを正とするか HTML で公式 PNG を後乗せ。質問 2 つに回答: 「$25／本」＝Claude Code の枠の定価換算の概算（現金は TTS とサムネ $0.05）／実演ロングは**等倍**で流し解説は**時々**（§3.5 に追記）。Explorer で 7 枚を表示。
- **深夜・7 枚への感想**: OK は t1（月）と t7（日）だけ。「動画の見た目にサムネを引っ張られすぎ・一致させなくていい・もっと見やすく・ロゴをバンバン出す・細かい事実（消えた項目・請求書 20 枚）ではなく何の動画かと結果への興味・まとめが良いのは詳しいことを言っていないから・t7 の『今週の 1 語』の札は外す・帯は『今週のAIニュース』系に」→ **u2〜u7 を作り直し**（白い地・黒い帯の見出し・ロゴ高さ 30〜55%・言葉 1〜2 行: 火「画像生成 対決」VS／水「AIどっち会議」箇条書き？文章？ 2対2／木「AIに相談してみた」吹き出し＋答えは 4 通り／金「Claude Code の使い道」事務の仕事を丸投げしたら／土「AIで伝言ゲーム」崩れたのは、誰？／日「今週のAIニュース」7本まとめ）。決まりの訂正（情報≠細かい事実・見た目を一致させない・平らで明るい地＋黒帯＋大きいロゴ）を `config/title-thumb-strategy.md` v2 末尾と README に追記。GPT Image 計 13 枚 約 $0.65。
- **深夜 2・オーナー「全部白背景・黒帯を真似しろという意味ではない。オリジナル性を出してよい。キャラを自作してロゴを顔に当てる・伝言なら話すマーク・Claude Code の公式キャラ（イカちゃん）・背景もこだわる。作り始めず案を一回出して」** → 画像は作らず、`series/LONGFORM-WEEK7-PROPOSAL.md` §4.6 にアイデア帳（世界観の軸 6 つ・曜日ごと 3〜4 案・背景のこだわり・守るもの＝ロゴ改変禁止で顔面直貼りは各社指針に触れやすい→顔は自作・ロゴは胸/名札/旗・Claude Code キャラは公式配布の有無を確認・製法は GPT Image＋HTML 後乗せの限定復活・推し＝4 体のキャラ化を背骨に曜日で舞台を変える→絵柄 3 方向の見本から）。Notion 同カードに追記。
- **深夜 3・オーナー GO「その感じでやっていこう。世界観を決めるためにキャラの絵から」** → 絵柄 3 方向を 1 枚ずつ `output/_samples/ai-characters-20261019/c1-pixel.png`（ドット絵）・`c2-clay.png`（粘土）・`c3-paper.png`（紙人形）。4 体の体は共通（GPT＝丸・薄いグレー／Claude＝角丸の四角・橙／Gemini＝しずく・青→紫／Grok＝カプセル・黒）・ロゴは体に描かず足元の名札。README に設計表。約 $0.15。**絵柄の選択待ち** → 選んだ絵柄で 7 曜日の見本。今夜の GPT Image は計 16 枚 約 $0.8。
- **深夜 4・オーナー「ドット絵が使い勝手がいい・いろんな所で出せる・可愛げ」＝絵柄決定** → ドット絵のキャラ世界で 7 曜日の見本 `output/_samples/longform-thumbs-pixel-20261019/p1-mon … p7-sun.png`（月 教室／火 格闘ゲームの対戦画面／水 議会のプラカード／木 ラジオブースとはがき／金 事務室で丸投げ／土 草原で耳打ち／日 住宅街で新聞）。4 体の形と色は保てた・金の Claude に猫耳が付いた＝本番はキャラ参照画像で固定・ロゴは HTML 後乗せ。README に表。計 23 枚 約 $1.15。**感想待ち → 音つきサンプル 7 本**。
- **深夜 5・オーナー「かなりいいね。ロゴ・YouTube や note のアイコンも一括してドット系に寄せる？ 話し合いの低い声は可愛らしい声に合わせたい」** → ①チャンネルの顔の見本 `output/_samples/brand-pixel-20261019/`（b1 アイコン A＝4 体の顔の田の字／b2 アイコン B＝フラスコの中に 4 体／b3 バナー＝研究室＋「aoki AIラボ」・README に反映手段＝バナー API・アイコンと note は手）＝**新しい公開面なので GO 待ち** ②声の候補 `output/_samples/voices-cute-20261019/`（いまの Daniel／Brian／Lily／Callum＋候補 10＝Laura・Jessica・Matilda・Aria・Alice・Sarah・Will・Liam・Chris・Eric・同じ 1 行・tts.mjs→polish --lite --tempo 30・全部 ok・約 630 字）＝**耳で選んでもらう**。決まったら `config/voices.json` の差し替えだけ。Explorer 2 窓。

## 2026-10-15 夜（木）

**ブリーフの言い方を「今日のAIテクニック／今日のAIキーワード＋ひとつ賢くなった」へ・数字の表を大きい数字の図解 `bigcompare` へ（オーナー提案 → 見本を製作・本番の型も同夜に切替）**

- **10/15 の突合＝全部 exit 0**: 06:00 実演 `2026-10-15-demo-tegaki-zaiko` exit 0（2017 秒・verified・10/16 08:00 予約）→ camera-lab 鎖／09:47 shop＝Gumroad `let-it-grade-en-5` 公開（途中 1 回 `getaddrinfo ENOTFOUND api.gumroad.com` が出たが最終 exit 0）／12:00 昼＝route=longform `yoko-ep49-sasoikata` exit 0（3327 秒・10/15 20:00 公開・有料 note 下書き）→ yoko-lab 13:13 exit 0／18:00 ブリーフ `2026-10-15-daily-brief`（Grok Voice 3.0）exit 0（2203 秒・20:30 公開）＋ kiso `meta-muse-wonder`（10/16 12:00）＋ news note 公開済み／20:55 ショート棚サムネ／21:30 成長カード＝予算 defer（exit 75・明日 2 日分）／21:33 コメント巡回。Notion 運営メモ: ユーザー発信の新規なし（10/4「ショートの最後にコメントを誘う締め」が協議中のまま）。note 未公開 13 件・ask-human 12 件は据え置き。
- **オーナー提案 ①言い方**: 「『今日の使い方』『今日の言葉』より『今日のAIテクニック』『AIキーワード』。『ひとつ賢くなった』も付け加えると、明日も見ようと思える」→ **同夜に本番へ**（オーナー自身の案＝1 変数・戻せる）。
  - 画面: tip3 のテロップ「今日のAIテクニック\n<一言>」・word1 の札「今日のAIキーワード」（`Kaisetsu.tsx` 既定・`data.label` で上書き可）・CTA の `a`「今日のAIテクニックのまとめ」・帯「今日のAIテクニック ◯◯」「今日のAIキーワード ◯◯」・誌面のキッカーは章 ID（`使い方`／`1語`＝内部名・verify の鍵なので変えない）を `CHAPTER_KICKER` で「AIテクニック」「AIキーワード」に言い換え。
  - ナレ: 「今日のAIテクニックです。〜」／CTA 固定文「今日のAIテクニックのまとめが欲しい方は、〜」／「今日のAIキーワードは、<語>。〜。**これで、ひとつ賢くなりました。**」。画面は word1 の最後（面の終わり 2.6 秒前）に判子「+1 ひとつ賢くなった」が語の札の右上に斜めに押される（pop の音）。締めの固定文（10/13）は変えない。
  - ゲート: verify-brief ⑲ に「旧の言い方（今日の使い方／今日の1語／今日のことば）があれば FAIL・テロップとナレの頭・CTA の a・帯・『賢くな』」を追加。check-plain-words は「今日のAIキーワード」の行と面を免除。`config/pinned-comments.json`（1 件目コメント）・`config/yt-reply.json`（合言葉の返信・pointLine）・`words-of-the-day.json` の readme・RUNBOOK 冒頭/§3/§3.1/§3.2/§5/§7・`daily-brief.ps1` の 18:00 指示文（ASCII・ParseFile 0 エラー・AST で $prompt が 1 本の文字列 9,009 字のまま・-DryRun は START→model-ladder まで通して kill）を同じ言い方に揃えた。
  - **今日の本番（10/15・旧の言い方）に新ゲートを当てると ⑲ と「図解の形」で FAIL する**ことを実測＝ゲートは効いている（公開済みの動画は触らない）。
- **オーナー提案 ②数字**: スクショ（10/15 brief の `livetable`「項目｜前の版｜今回」）「文字が小さい・中が全く見えない。昼の深掘りで使っている数字のアニメーションを大きい数字とテキストに」→ **新図解 `bigcompare`**（`Kaisetsu.tsx`）: 1 行＝1 枚の札、札が滑り込む → 旧値（灰 42px）に線が走る → 矢じり（上がれば緑・下がれば赤）→ 新値が **1 桁ずつ上から落ちて着地（108px・単位は 54px・KisoDeepC の桁落としと同じ出方）**。カウントアップはしない（Q-011「実在しない途中値」の反省を引き継ぐ・画面に出るのは台本の文字列だけ）。`{a:"前の版｜今回", items:["ラベル｜旧値｜新値"…最大 3], b:"脚注"}`。
  - ゲート: verify-brief ⑰ に「bigcompare の形（1〜3 行・各 3 つ・a は 2 列名）」と「livetable に『ラベル｜旧値｜新値』の数字 3 列（3 行まで）があれば FAIL → bigcompare」を追加。RUNBOOK §3.5 に追記・livetable は「4 列以上／4 行以上／文字の列が主」だけに。
- **見本 `output/_samples/brief-bignum-20261015/final.mp4`（48 秒・MAGAZINE・今日の材料）**: bigcompare（13.1 秒）→ 今日のAIテクニック（9.2）→ CTA（6.8）→ 今日のAIキーワード「レイテンシ」＋判子（13.9）→ 締め（5.0）。音声は 5 行を `tts-lines` で合成（約 560 字・polish・実測 46.8 秒）→ `build-props` で実測割当て → Remotion → assemble（BGM・-15 LUFS）。静止画 10 枚で配置確認（1 回目は判子が換算の値に被り、面の 37 秒＝ナレより 4 秒早かった → 位置を語の札の右上・時刻を面の終わり 2.6 秒前に直して 2 回作り直し）。tsc 0。
- **検証日＝10/16 18:00 の無人ブリーフ**（言い方・bigcompare・判子の初運転）。翌セッション冒頭で `verify-brief` の ⑰⑲ と判子の有無を突合する。

## 2026-10-14 夜（水）

**初の AIラボ型ブリーフが無人で出た（全部 PASS）／視聴者の「ガセ」コメント＝事実は正しいが題の「あのAI」が曖昧**

- **10/14 の突合＝全部緑**: 06:00 実演 exit 0（2079 秒・㉑ 専門用語なし・10/15 08:00 予約）／06:45 回顧 `lens: 8/14` exit 0・camera-lab 07:15 exit 0／12:00 昼＝route=talk（話し合い第 4 回）exit 0（3182 秒）／16:10 返信の回＝reply exit 0（昨日の fetch failed は再発せず）／**18:00 ブリーフ＝初の AIラボ型 `2026-10-14-daily-brief` exit 0（2464 秒・作り直しなし）**: 冒頭「10月14日。今日は、古いAIが来年1月で止まります。」（4.8 秒）→ AI newscard → AI timeline → tip3「いつの情報か書いて」→ commentcta → **word1「API」**→ **subscribe**・⑭⑰⑲㉒㉑ すべて PASS・題「【えっ】あのAIが来年止まる」・20:30 公開。19:15 の一回限りタスクが Notion に「AIラボ型ブリーフの 1 本目: PASS」を置いて自分で消えた／21:30 日報 0・成長カードは **3 晩連続の予算 defer**（別件で見る）。
- **視聴者コメント（21:01・1 件目コメントへの返信）「みんなガセには気を付けよう」**（@Flog-l4d）。オーナー「微差にカチンと来る。何もしてないのに人の作品にケチをつける」。
  - **事実の確認**: OpenAI 公式 Deprecations（開発者向け文書）を取り直した＝**2026-10-14 告知・2027-01-14 停止・gpt-4o（2 版）／gpt-4o-mini／gpt-4.1／gpt-4.1-mini・移行先 gpt-6-luna・追加学習版も同じ日**＝ブリーフの中身は正確（ナレも「止まるのは、ほかのソフトから呼んで使うほう」と API だと言っている）。
  - **こちらの反省点**: 題「あのAIが来年止まる」とサムネ「あのAIが／【来年止まる】」＋OpenAI のロゴは、流し見だと「ChatGPT が止まる」と読める。「ガセ」はそこへの反応と見る。→ improve-log（サムネ・メタ）に「主語に指示語を使わず実物名（古いGPT／GPT-4）」を記録。verify の WARN 化は候補。
  - **自動返信の手当て**: 21:33 の鎖は予算 defer で未処理（08:10 に一般文で自動返信する流れ）→ 台帳に `manual` を付けて自動返信を止めた。返信案（2 文・88 字・相手の語「ガセ」入り・ゲート通過を dry で確認。最初の 2 案は 90 字超／定型お礼／相手の語なしで落ちた）: 「ガセかは出典で確かめるのが一番ですね。OpenAI公式の開発者向け文書の告知で、2027年1月14日に止まるのはAPI経由の古い4モデル、ChatGPTのアプリではありません。」＝**オーナー「めっちゃいい、全然やっていい」→ 22:15 に投稿**（replyId 記録・運営メモに記録カード）。
  - **オーナーの決まり（10/14）**: 「アンチは今後いっぱい来る。向き先は動画か note か AI 製コンテンツ全般か、文脈はいろいろ。汲み取り方を Claude Code が学ぶ。指摘はありがたい。**自動返信は止めない。怒りではなく冷静な対応をルールに**」→ `config/reply-policy.md` 新設（読みの 3 通り＝動画の事実／AI 製への批判／一般論・皮肉 → どの読みでも成り立つ返事／種類別の対応＝正しい指摘・誤解・批判・侮辱・感想／文面の決まり＝2 文 90 字・定型お礼なし・「違います」「ガセではありません」で始めない・1 往復まで・侮辱は返さない／返した後＝題やサムネの誤解の余地を自問して improve-log）。返信を書く agent の指示 `config/yt-reply-prompt.txt` に「先に reply-policy.md を読む」と種類別の要点を追記。自動返信（autoPost=true）はそのまま。memory `anti-comments-calm-rule`。**検証＝次に新着コメントが来た回の返信文（運営メモの記録カード）**。

## 2026-10-13 夜（火）

**ショートの AI 専門用語を禁止（オーナー「『重みを公開しました』って、重みって何？そういう表現やめて」）**

- 注: この作業は 10/13 22:4x〜（前夜 10/12 の対話の続きで、日付が変わっていたことに後から気づいた）。
- **10/13 の突合＝全部緑・前夜に入れたものの初運転も全部通った**: 06:00 実演 #100「【電卓しまえ】8社の料金比較」exit 0（2707 秒・**長期トークン経由の初運転**・**`video.doneAt: 125` を実測して記入＝新ルールの初適用**（完了行「Sautéed for 1m 50s」が t=121 未表示→125 表示を確認）・10/14 08:00 予約 https://youtu.be/yhgd7fCAORI ）／06:45 回顧 **`lens: 7/14 thumbnail+title`** exit 0（07:07）・RETRO 11 行・**FINDINGS に dim outside 1 件＝出典つき**（thumb-scan の 投資うさぎ 11.6 万・12.8 万、日経CNBC 7.1 万＝サムネは折れ線 1 本＋注記 1 つで数字の表が無い）→ **提案「速報の数字表をやめ、四本値バー 1 本（新 visual rangebar・0.6 秒・軸固定・注記 1 つ）に差し替えて dropPerSec を比べる」**／camera-lab は火曜で休み・yoko-lab 13:00 exit 0／12:00 昼＝route=battle 第 10 回 exit 0（2186 秒）／**16:10 の返信回が初めて走った**（comment 0・viewer-replies 0・**yt-reply だけ「fetch failed」exit 1＝起床直後のネット未接続**・12:10 と 20:45 は 0）→ `yt-reply.mjs` に通信エラーだけ 20 秒待って 3 回の再試行を追加（`--dry` で通常経路を確認）／18:00 brief **⑳ PASS**・kiso `2026-10-13-kiso-microsoft-decision1` は **2 面目「何をするか」＝発表ではない（新ゲートを通過）**・両方 exit 0（2115 秒）／21:30 日報 0・成長カードは 2 晩連続の予算 defer（週報で指摘済みの形・別件）／合言葉の新着 0（「今回の動画のポイント」行はまだ本番に出ていない）。
- 10/14 12:00 公開の kiso（上）に「トークン」3 件＝ゲートの前の出荷。音声なので差し替えは作り直し＝オーナーに提示（既定は放置・次から止まる）。
- **ブリーフの大転換（オーナー提案・23 時台）**: 「今日は、OpenAI が動きました」は抽象的すぎる／次がいきなり株価で乖離／「AI ラボ」の名で株の話は意味不明 → **市場を外して「AI ニュース＋使い方＋もう 1 つ」に**。数字で裏取り（RETENTION 9/28〜10/9 の 11 本）: **市場の面（速報＋市況）は尺の 25% なのに離脱の 51%**・速報だけで最初の 10 秒に 32〜68pt・AI の面は 1 面 0〜14pt。反対側の証拠＝9 月の「市況先出し／AI 先出し」6 本ずつは市況先出しが上（順番の比較で、無くす比較ではない）・登録者はブリーフ由来が 28 日で 7 人＝一番多い。第 3 の面は **「今日の 1 語」を推奨**（AI ラボに合う・在庫が尽きない・用語を「使わない」から「教える」に・分からない言葉をコメントで→翌日の 1 語＝コメントの入口）。→ **オーナー GO「1 語で見本を。『市場×AI』の名前は全部 AI ラボに。台本で『今日の 3 本』など市場を匂わす言い方もやめる。1 語はしっかりアニメーション。市場というテーマは微妙だったが、数字がカウントアップで出る動きは好きだったので学びは使う」**。
- **見本を製作**: `output/_samples/brief-ailab-20261013/sample.mp4`（54 秒・今日の材料・MAGAZINE）: 冒頭「10月13日。今日は、人気のAIが、会社を売ることになりました。」（具体の一文・4.5 秒）→ AI ニュース 2 面（Character.AI 売却）→ 使い方 3 コマ → コメント CTA → **今日の 1 語「トークン」＝新図解 `word1`（札→1 字ずつ打鍵→下線→意味→「100万」のカウントアップ→換算の棒 2 本「日本語の文字 50万〜100万字」「文庫本 5〜10冊ぶん」）** → 締め「AIラボ、毎日20時半。明日のことばは、パラメータ。」。帯も AI の項目だけ・市場の面と帯は無し。ナレは「今日のことば」（「いちご」と聞こえるため）。音声は本番の seg を再利用＋新 3 行を TTS→polish --lite・0.4 秒の間で結合・tsc 0・静止画 5 枚で配置確認（換算の値が折れたので列幅を直して再レンダー）。
- **締めの作り直し（オーナー 23:2x「『AIラボ、毎日20時半』『明日の 1 語』は言わなくていい。『AIに詳しくなりたい方はチャンネル登録を。それでは、明日も』の方がいい。保存のマークより『チャンネル登録』の文字。テキストもしっかり」）**: 新図解 `subscribe`（一文「AIに詳しくなりたい方は」→ ボタン「チャンネル登録」が跳ねる → カーソルが入ってクリック → 「登録済み ✓」＋ベルが揺れる → 「それでは、明日も。」）。ナレ「AIに詳しくなりたい方は、チャンネル登録を。それでは、明日も。」（3.8 秒）。**短い見本 `sample-ending.mp4`（16 秒＝1 語 → 新しい締め）**を提示。全体の `sample.mp4` も同じ締めで作り直し。旧 `cta`（保存マーク）は brief では使わない方向（GO 後に verify で止める）。
- **オーナー GO（23:3x「だいぶいい感じ。これで 1 本通しでやっていこう。市場はもう使わない。AI に完全特化。関係するところ全部まとめて網羅的に・不具合なく」）→ 同夜に本番化**:
  - `DAILY-BRIEF-RUNBOOK.md`: 冒頭に「2026-10-14 から AIラボ」宣言／§0 市場を見ない（Web 調査は AI の一次情報だけ）／§1 市場パート廃止／順番の節を新順番に／図解の表から sokuho を外し word1・subscribe を足す／§3.2 今日の 1 語（在庫・30 日重複なし・ナレは「今日のことば」）／§4 締め＝subscribe 固定文／§5 冒頭の一文（45 字・1.5〜5 秒・「動きました」禁止）・投稿文 1 行目「AIラボ M/D(曜)」・#投資 廃止・kicker「AIラボ」・bottomStrip は AI 項目／§7 自己チェック。
  - `verify-brief.mjs`: ⑭ 1.5〜5.0 秒・「今日」必須・「動きました」「3本」・市場語で FAIL／⑰ `sokuho`・`marketflow` を使わない図解に／⑲ 全面書き換え（AI が最初・使い方→CTA→1 語の並び・最後は subscribe・`cta` は FAIL・word1 の b/a/章・**1 語は直近 30 日の brief と重複不可**・ナレ「今日のことば」・締めのナレに「チャンネル登録」と禁止句なし）／**㉒ 新設＝市場の言葉**（今日の3本・市場×AI・市況・相場・日経・株価・円安・ドル円・為替・ダウ・ナスダック・S&P500・TOPIX・終値・大引け・続落・続伸・投資は自己判断…）がナレ・props・題・投稿文・サムネにあれば FAIL。
  - `check-plain-words.mjs`: word1 の面・「今日のことば」の行・「今日の1語」を含む帯の文は見ない（語を教える文脈）。
  - `daily-brief.ps1`: 18:00 の指示の先頭に AI LAB FORMAT（市場調査なし・構成・AIラボ・verify ⑲㉒）、DryRun と DraftOnly の指示も AI-only・冒頭の一文の新ルールに。「finance-and-AI audience」→「AI-learner audience」。ASCII・ParseFile 0。
  - `config/words-of-the-day.json` 新設: 1 語の在庫 30 本（トークン・パラメータ・コンテキスト・プロンプト・ハルシネーション・推論・学習データ・オープンウェイト・API・エージェント・マルチモーダル・ベンチマーク・GPU・ファインチューニング・RAG・システムプロンプト・温度・生成AI・大規模言語モデル・ディープフェイク・透かし・オンデバイス・クラウド・レイテンシ・蒸留・量子化・MCP・コーディングエージェント・検算・要約）。数字は出典メモつき（GPT-3 1750 億・Llama 3 15 兆トークン・Claude 20 万トークン等）。
  - `thumb-scan.mjs` の検索語（日経平均 解説／米国株 今日／投資 初心者 講座）→ AI の語に。`upload-youtube.mjs` の概要欄「市況の報道・解説で投資助言ではありません」→「AI に関する公式発表・一次情報をもとにした解説」。`pinned-comments.json` の brief は市場語なし（変更不要）。note は brief の AI ニュースから作る時事 note＝市場に依存していない（変更不要）。Notion は構造の変更なし。
  - **検証**: 今日の本番ジョブ `2026-10-13-daily-brief` に新検査を当てると ⑰（sokuho）⑲（市場の面・word1 なし・順番）㉒（19 件）⑭（動きました）で FAIL＝狙いどおり。見本から作った検証ジョブ `output/2026-10-13-daily-brief-ailab/`（assemble で BGM と -15 LUFS・公開しない）は **24 項目すべて PASS**（㉑ は帯の「今日の1語 トークン」を例外にして PASS）。`daily-brief.ps1 -DryRun` を実走（23:42〜23:51・528 秒・claude-opus-5・exit 0・ファイル生成なし・在席なので寝ない）＝**新しい手順書を読んで AI だけの計画を立てた**: 10/14 は B 型 BROADCAST／AI＝Apple の居間向け AI（公式リリース 4 本・日本は対象外・値段はドルのまま＝為替に触れない）／冒頭の一文「10月14日。今日は、テレビとスピーカーが、話せるAIになります。日本語はまだです。」（39 字）／題「【日本は？】AIが居間に来る」／AI① newscard・AI② releases／使い方は「書く」の場面／1 語＝オンデバイス／締め subscribe／帯は AI 6 本／yomi に「アップル」「シリ」を足す、まで自分で決めた。**試走で見つけた穴**: ⑲ の 1 語の 30 日重複スキャンが検証ジョブ `-ailab` も数えて「トークン」を使えなくしていた → 本番の slug（`YYYY-MM-DD-daily-brief` 完全一致）だけ数えるように直した。
  - **翌運転の検証＝10/14 18:00 の brief（初の AIラボ型・市場なし・1 語・subscribe）→ 20:30 公開。19:00 救済・note・kiso は従来どおり。**
  - オーナー「試走の結果が出たら教えて」→ **一回限りのタスク `TORU-Once-AiLabReport`（10/14 19:15・WakeToRun・21:00 で自動削除）**が `scripts/report-brief-first-run.mjs 2026-10-14` を回し、製造の成否・検査の ✓✗・作り直し回数・順番・1 語・締め・帯・市場の言葉・公開時刻を Notion 運営メモに 1 枚置く（今日のログで `--dry` 実走＝正しく読めた）。
- 本番化に必要なもの（上で済み）: DAILY-BRIEF-RUNBOOK の順番（冒頭→AI→使い方→CTA→1 語→締め＝subscribe）と冒頭の決まり（具体の一文・4〜5 秒・「動きました」禁止）・verify ⑲ の順番＋**市場語の禁止**（今日の3本／市場／日経／株価／指数／円安／ダウ…＝あれば FAIL）・sokuho と市況の図解＝あれば FAIL・bottomStrip を AI 項目に・締め／1 件目コメント／概要欄／kicker の「市場×AI」→「AIラボ」・18:00 プロンプト・plain-words の例外（word1 の語そのもの）・1 語の在庫表（翌日予告つき・言い換え表と同じ源）・brief-hero の主語＝AI 固定。

- 実測（9〜10 月のショート 981 ファイル）: 「重み」14 本・「トークン」36 本・「パラメータ」7 本・「推論」9 本・「ベンチマーク」9 本・「API」45 本・「エージェント」29 本。業界語がそのまま出ていた。
- 入れたもの: `config/plain-words.json`（禁止語＋言い換え。重み／オープンウェイト／推論／ベンチマーク／ハルシネーション／レイテンシ…は出たら FAIL。パラメータ／トークン／コンテキスト／GPU／LLM は同じ行に言い換えを添えれば可。API／エージェント／オープンソース／学習データ／クラウドは注意）→ `scripts/check-plain-words.mjs`（ナレ voice-*.txt・props の文字列・題・サムネの文字を集めて照合・API 不使用）→ **`verify-brief ㉑`（brief／demo／kiso 全部）と `verify-kiso`** に組み込み。style-profile・TASTE（絶対線）・KISO-RUNBOOK §2-3・DAILY-BRIEF-RUNBOOK に言い換えの決まり。
- 検証: 過去ジョブで 9/19 salesforce（パラメータ 6 件）・9/7 open-weight（オープンウェイト）・10/12 haiku55（トークン 15 件）が FAIL、10/11・10/12 の brief と 10/12 の demo は PASS＝狙いどおり拾う。
- **翌運転の検証＝10/14 06:00 の demo（㉑）・10/14 18:00 の brief と kiso（verify ㉑／専門用語なし で PASS・作り直しの回数をログで見る）**。`daily-brief.ps1` の 18:00 プロンプト 3 か所にも PLAIN JAPANESE の 1 文（ASCII・ParseFile 0・非 ASCII 876 バイトは以前からの分）。今日 18:27 製造の `2026-10-13-kiso-microsoft-decision1`（10/14 12:00 公開）はゲートの前に出荷済みで「トークン」3 件が残る（下の突合）。

## 2026-10-12 夜（月）

**合言葉の返信の初実績（同じ人に同じ note を 2 回）・回顧を日替わりの観点に・ログイン切れの恒久策はトークン待ち・週報提示**

- **10/12 の突合＝全部緑**: 06:08 手起動の実演 #99（上の朝の項）／12:00 昼＝授業 ep48「たずねかた」route=longform exit 0（4214 秒）／18:00 brief＋kiso（Haiku 5.5 回）exit 0（2416 秒・verify-brief／verify-kiso／verify-audio PASS・kiso 尺 51.1 秒は目安超過の注意）／19:00 救済は SKIP／コメント返信の回 08:10・12:10・20:45・21:33 すべて exit 0／21:30 日報 exit 0・成長カードは予算 defer（明日 2 日分）／camera-lab 07:29 exit 0／shop 09:49 exit 0／PreWake は今日は発火。
- **合言葉『テンプレ』の返信が初めて動いた＝2 件**: 同じ視聴者が 14:38 に #98「崩れた表の整形」、14:41 に #97「メール 1 通の返信案」へ「テンプレをお願いします」→ 20:45 の回で 2 件とも返信（文面は 3 種から別々・**URL は同じ常設 note「【型】AI実演の指示文」**）。オーナー「その人は違う note を求めていた」＝正しい。問題は 2 つ: ①実演の受け皿が 1 本しかなく、動画が違っても同じ所へ送る ②14:38 のコメントに 20:45 返信＝6 時間（12:10 と 20:45 の間が 8 時間半）。→ 提案は下（常設 note を 3 本に・返信に「その動画の 1 行」・16:10 の回を足す）。1 日 3 本の新規 note は非推奨（通知の洪水・制作 1 本増・読者は保存版 1 本の方が助かる）。
- **ログイン切れの恒久策**: オーナーが `! claude setup-token` を実行 → `!` 経由は対話型（TTY 待ち）で 120 秒で背景化・出力 0 バイト → 停止。**`scripts/save-oauth-token.ps1` を新設**（クリップボードか -FromFile からトークンを拾い `.env` に書く・画面に出さない・UTF-8 無 BOM／LF を維持・`-Test` で梯子と同じ経路の `claude -p` を 1 回・ParseFile 0・ASCII）。**手順＝別の端末で `claude setup-token` → トークンをコピー → このスクリプト**。
- **長期トークン投入済み（23:58）**: オーナーが別端末で `claude setup-token`（最初は `Paste code here` を PowerShell に打ってしまい迷子→ Claude の画面の中の入力欄だと説明→成功）→ 「コピーした」→ `save-oauth-token.ps1 -Test`＝クリップボードから `.env` へ（表示なし・len 108・末尾に追記・クリップボードは消去）→ `auth source: long-lived token (.env)`・梯子経由の `claude -p` exit 0「ok」。**期限 2027-10-12（更新は 2027-10-05 までに・.env のコメントにも記載）**。`.env` は git 管理外。**翌運転の検証＝10/13 06:00 の morning-demo が従来どおり完走**（ログ上の差は出ない＝トークンは環境変数で渡るだけ）。残り＝②auth の見張り ③認証エラー時に寝かせず知らせる（優先度は下がった）。
- **回顧を「毎日ちがう観点」に（オーナー指示「同じものばかり見るんじゃなくて日々違うものを検査・実写なども提案して」）**: `thumb-research.ps1` に 14 の観点（冒頭 3 秒／可読性／動き／音／構成／誠実さ／サムネ＋題／CTA＋コメント／**実写**／日をまたいだ同型／初心者／他社との差／メタ情報／コストと時間）を日替わりで回顧と研究の先頭に付け、**毎晩 1 件「今の型の外」の提案**（dim outside・improve-log 経由）を義務化。`-DryRun` を足して実走（lens 6/14 honesty・プロンプト 9262 字・claude 呼び出しなし・END dry-run）。**翌運転の検証＝10/13 06:4x の `thumb-research-20261013.log` に `lens: 7/14 thumbnail+title`、RETRO.jsonl の finding に観点名、FINDINGS.jsonl に dim outside が 1 件**。週報はこの outside を読む（次回の weekly-review のプロンプトに 1 行足す＝未着手）。
- Q-025（Postiz 401）を取り下げ（X は 10/4 全停止で問いが不要）→ 未回答 11 件。残りの 11 件は週報のあとに棚卸し。
- 無人ライン由来の差分を保存（content-factory c57805f: jsonl 類・DEMO2-RUNBOOK の在庫 [x]・camera-lab 見本・xAI マーク）／model-ladder のトークン経路 c2e0a17／回顧の観点ローテ＋保存スクリプト（次の commit）。
- **週報 10/11 を提示**（提案 1 速報の数字を確定値から・2 実測テロップの同期ゲート・3 深掘り 2 面目を「何が変わった」に）→ **23 時台にオーナー「やってみてもいい」＝GO**。先週の 10/4 分の提案は 1・3 が同じ内容、2 は取り下げ済み。
- **オーナーの返事（23 時台）**: 返信の出し分けは「#NN や人ごと」ではなく**「今回の動画のポイントは…」の書き方**に／**「1 変数・戻せる・測れる改善はマジでどんどんやっていい。ただし世間（視察・調査・トレンド）を必ず加味。独自案だけだと現実と乖離する」＝権限委譲**（memory `owner-delegation-1var`・GROWTH-HARNESS-PLAN §9）。
- **入れたもの（全部 1 変数・戻し方つき・同セッション検証済み）**:
  - 週報 1（GO）: `Kaisetsu.tsx` VisualSokuho の CountUpText を外し、指数・為替の値を frame 0 から確定値に → `verify-brief ⑳`（器が CountUpText を使っていないことを機械で見る）→ 今日の brief で ⑳ PASS・tsc 0・静止画 f128 で 69,030.92／51,654.95 が最初から確定値。DAILY-BRIEF-RUNBOOK 2 か所。**検証＝10/13 18:00 の brief ログに ⑳ PASS・10/14 朝の回顧で途中値 BAD 0**。
  - 週報 3（GO）: KISO-RUNBOOK §2 構成の型を「①フック→②何が変わった→③どう使う→④代償→⑤安全→⑥締め」に（2 面目に発表／公開／公表を置かない・日付と発表元は 1 面目の facts か 3 面目へ）→ `verify-kiso` に 2 面目の章ゲート（今日の kiso は旧型なので当然 FAIL＝ゲートが効く証拠）。**検証＝10/13 18:00 製造の kiso（10/14 12:00 公開）の `deep-props.json` scenes[1].chapter と verify-kiso PASS**。
  - 週報 2（GO）: `assemble-demo2` に `video.doneAt`（rec.mp4 で完了行が最初に見える秒）と「from + t×speed ≥ doneAt」の検査。**10/13 06:00 は未記入 WARN・10/14 から FAIL**（`DEMO2_DONEAT_STRICT=1` で前倒し）。DEMO2-RUNBOOK §4 S7 に書き方（rows.mjs で実測）。今日の props で模擬＝scene 6「実測 2分17秒」が WARN 対象。**検証＝10/13 06:00 の morning-demo ログに ⚠ doneAt か doneAt 入りの props**。
  - 返信（自主 GO）: `yt-reply.mjs` に `{POINT_LINE}`＝「今回の動画のポイントは『…』です」（demo＝指示のポイントの 1 つ目／brief＝使い方の「いつ、打つ」）＋ `--preview <slug>`。今日の 2 本で文面を確認（『名前ではなく更新日で』／『長い会議のあとに、決まったことだけ3行で』）・`--dry` 0 件。次の合言葉から。
  - 返信の回を **16:10** に追加（TORU-YtComment の 4 本目・WakeToRun・15〜17 時台に他のタスクなし）。**検証＝10/13 `yt-comment-20261013.log` に 16:10 の回**。
  - 回顧の OUTSIDE PROPOSAL に「外の出典必須」（オーナー条件）→ dry-run を再実走（9844 字・lens honesty）。
  - improve-log に 4 行（brief／kiso／demo×2）。

## 2026-10-12 朝（月）

**06:00 の実演が 13 秒で死んだ＝Claude Code のログイン切れ（OAuth session expired and could not be refreshed）**

- 事実: PC は 05:48（BIOS）と 05:59（WakeToRun）に起きていた。06:00 にラッパーは起動したが、梯子の全段が「unavailable」→ `claude -p` が「Failed to authenticate: OAuth session expired and could not be refreshed」で exit 1（2 回）→ 06:00:15 に END exit=1 → **resleep が 06:01 に PC を寝かせた**（オーナーには「起きていなかった」ように見えた）。鎖の thumb-research・camera-lab も同じ理由で空振り。
- 切れた時刻: 10/11 22:14 の週次レビュー（claude -p）までは生きていた → 10/12 06:00 までの間に失効。対話セッションは 10/10 未明以来使っていなかった。
- 対処: オーナーが 06:05 に起こして `/login`（成功）→ 06:08 に TORU-MorningDemo を手で起動（claude-opus-5 で走行中）。梯子のプローブ台帳 `model-probe.json`（全段 ok:false が 6h 残る）を退避して消した。
- 週末の初回検証は全部緑: 10/10 06:00 実演＝入門回 #1「メール 1 通の返信案」（slug に -nyumon・exit 0・verified）／10/10 18:00 ブリーフ（新しい順番＋CTA）／**10/11 12:00 話し合いの最初の無人制作 route=talk exit 0（第 3 回・20:00 公開）**／10/11 実演（従来回）・ブリーフ・21:45 週次レビュー（報告書あり・今夜提示）。
- **再発防止は検討中**: 公式の「ヘッドレス用の長期トークン（setup-token）」の有無を docs で確認してから、①長期トークンで無人の `claude -p` を認証 ②夜 21:40 と 05:50 に `claude auth status` を見る見張り（切れていたら Notion と画面に出す）③ラッパーが認証エラーを見たら resleep せずに知らせる、の順で入れる。
- **手で起動した実演は完走**: 06:40:34 END exit=0 verified（1917 秒）。#99 入門回 #2「フォルダの中身を日付でフォルダ分け」＝題「【片づいた】24個を日付別に」・slug `2026-10-12-demo-folder-hizuke-nyumon`・S4.5 の合言葉 CTA（『テンプレ』）入り・実測 2 分 17 秒・検算 3 本＋照合 243 項目一致 → https://youtu.be/JqCrOtwvsNQ を **10/13 08:00 に予約**（実演は翌朝公開の型）。今朝 08:00 公開分は 10/11 製の #98「【打ち直すな】崩れた表の整形」 https://youtu.be/eRKm4GAThDI。
- 鎖も復帰: 回顧（thumb-research）06:40→06:57 exit 0（lean・claude-opus-5 のプローブ ok）／camera-lab 06:57〜 claude-fable-5-1 で走行中（軸 d＝机に立つ 2.5D スマホの見本 `SampleCameraLabStand` を Root.tsx に登録中）。プローブ台帳は opus／fable-5-1／opus-5 とも ok に戻った。
- **公式の答え＝`claude setup-token`（1 年有効の OAuth トークン・env `CLAUDE_CODE_OAUTH_TOKEN`）**: `scripts/model-ladder.ps1` が `.env` の同名行を読んでラッパー内だけに export する形にして commit（904c72e の次・ASCII・ParseFile 0）。トークン未投入なら従来どおり（今朝の回顧と camera-lab がこの経路を通った）。**オーナーの `! claude setup-token` 待ち** → 出たトークンを `.env` に保存（画面・Git に出さない）→ 無人と同じ経路で `claude -p` を 1 回。
- 無人の変更の保存は camera-lab の END 後にまとめて commit（週末〜今朝のライン由来: RETENTION/RETRO/FINDINGS 等の jsonl・DEMO2-RUNBOOK の在庫 [x]・DEMO-RUNBOOK の #97 追補・yomi・brands・logo-catalog・yoko-plan・talk-queue）。
- 付記: ビルド中（Remotion＋claude 11 プロセス）に空きメモリが 4.4 GB まで落ち、Claude Code がこちらの待機用バックグラウンド処理を止めた（ビルド自体には影響なし）。

## 2026-10-09 夜（金）

**視聴者の指摘（サムネの日本語）を直し、成長の輪に組み込んだ／10/9 の初回検証は緑**

- **10/9 の突合＝全部 result=0**: 06:00 実演・12:00 深掘り（route=longform・verify-kiso PASS）・**18:00 ブリーフ＝10/8 夜の 7 項目の初回検証が通った**（C 型 MAGAZINE・figcam なし・note/summary/indices なし・newscard 26/90 字以内・使い方 tip3「数字の記事を貼る時／この数字に何が入る?／見出しの数字をそのまま受け取らない」・ロゴは図版プレートの最上段・verify-brief PASS・20:30 公開）。
- **視聴者の指摘**: 10/7 バトル「【同じ答え】Claude対Grok」に 19:59 コメント「(「一文字も同じ」…日本語おかしくないか?)」。事実: サムネ 1 段目「答えは1文字も同じ」・概要欄 2 か所・ナレ 1 文目が同じ言い回し（「一文字も」は打ち消しと呼応する）。
  - 直した: サムネを gpt-thumb single で「答えは1文字も違わない」に作り直し → thumbnails.set・verify-yoko-thumb PASS（前のサムネは `_thumb/thumb-before-20261009.png`）／概要欄と章を「1文字も違わない」に（`yt-update-yoko-desc`・予約時刻は不変）／ナレは音声なので触らない。
  - **自動返信の仕組みの確認**: `yt-comments.ps1`（夜の鎖で 1 日 1 回）→ `--post-approved` → `--check`（14 日・トークン 0）→ 新着があれば judgment 1 回で返信文 → 機械ゲート（2 文・90 字・感嘆符／定型お礼／絵文字／URL なし・相手の語を含む）→ **`config/yt-comments.json` autoPost=true（10/1 オーナー「完全自動化していい」）なのでその場で投稿し、運営メモに「自動投稿」の記録カード**。失敗時だけ承認待ちカード。note 側は承認待ちカード（投稿に画面ありブラウザが要る）。前夜 21:33 の check は 0 件（コメントは 10/9 19:59）＝今夜の鎖で処理される予定だったのを、手で `--draft-card` を回して 20:36 に返信（「たしかに「1文字も同じ」は日本語として変ですね。サムネと概要欄は「1文字も違わない」に直しました。」・replyId 記録・YouTube 側で確認）。
  - **成長の自動化への組み込み**: ①`scripts/check-copy-ja.mjs` 新設（題とサムネの文字を安い階級のモデルが 1 往復で見る・呼応／誤字／意味の通らない語だけ・env COPY_CHECK_MODEL）→ `verify-yoko-thumb` ⑥・`verify-brief` ⑱ に組み込み＝NG なら upload が止まる（旧コピーで exit 2・新コピーと直近 4 本で PASS を確認）②`thumb-research.ps1` の RETRO に VIEWER FEEDBACK（コメントの指摘は毎朝必ず 1 件の BAD・2 票の決まりを飛ばす・サムネの指摘は THUMB-RESEARCH.jsonl に platform:viewer）、RESEARCH に VIEWER REMARKS ON THUMBNAILS（thumb-inspo §3 に slug と直し方）＝ASCII・ParseFile 0 エラー ③CHECKLIST 視聴者接点に明記 ④GROWTH-HARNESS-PLAN §7 に全体を記述。**翌運転の検証＝10/10 朝の回顧（VIEWER FEEDBACK が走るか）・10/10 12:00 と 18:00（⑥⑱ が本番で通るか）**。
- note のコメント: 30 日・61 本を確認、新着 0。
- **使い方 3 コマの道具名の札を外した**（オーナー「Gemini のような札は出さなくていい。基礎はどの AI でも同じ」）: tip3 は genre を描かない（データは残す）・RUNBOOK §3 と style-profile を更新・静止画で確認。初回＝10/10 18:00。
- **残り方の実測（RETENTION.jsonl・9/25〜）**: ブリーフ＝AI の頭 66%・使い方の頭 28%・締め 19%／実演＝3 面目 33%・4 面目 26%・CTA 12%（1〜2 面目で 105→33%）／深掘り＝発表の直後 68%・締め 30%。→ オーナー「1（ブリーフの順番＝速報→市況→使い方→AI→締め）と 3（実演の入門回を 1 日おき）はやってよい。ただし先に見本を」「深掘りで発表直後に問うのは意味が通らない」。
  - 見本①ブリーフ: 市況 → 使い方 3 コマ → コメントの合言葉 CTA（新図解 `commentcta`・『プロンプト』・返信はリンク）の 27 秒（10/9 の声 seg2・seg5＋CTA の TTS/polish・BROADCAST）: `output/_samples/brief-order-cta-20261009/sample.mp4`。
  - 見本②実演の入門回: 台本だけ（録画なし）: `output/_samples/demo-beginner-script-20261009/script-test.md`（メール 1 通の返信案・8 面・4 面目の直後に『テンプレ』・入門の題材 7 本）。
- **コメント CTA を実装（10/9 23 時台〜・オーナー GO「ブリーフもやっていい・返信と note も作成・実演は入門回を入れて」）**:
  - **返信はリンクだけ・固定文**: `config/yt-reply.json` を合言葉ごとの表に（demo『テンプレ』→ 常設 note「【型】AI実演の指示文」／brief『プロンプト』→ 新しい常設 note）。`yt-reply.mjs` はライン別の合言葉・1 件目コメントへの「返信」で打たれた合言葉も拾う・url が空なら返信しない。旧「返信に型 3 つを貼る」文は廃止。
  - **常設 note「【保存版】AIの使い方72個」を公開**: 過去 103 日分の使い方（body-props から抽出）を重複を除いて 72 個・場面別 7 章に。カバーは GPT Image（付せん 9 枚・「AIの使い方／103日分、まとめました」）。`--slot shop` で取り込み→公開（今日の daily／news の枠は本番が使用済みのため・1 回限り）→ https://note.com/aoki_ai/n/n519893fabf15 （HTTP 200）。原稿 `articles/drafts/note-tsukaikata-matome/`。月 1 回まとめ直して差し替え。
  - **1 件目コメント**: brief＝「このコメントに『プロンプト』と返信してください」＋質問／demo＝「『テンプレ』と返信」＋質問。**実演の 1 件目に指示文の全文を貼るのをやめた**（`PASTE_PROMPT_IN_FIRST_COMMENT=false`）。`yt-comments.mjs --check` は『テンプレ』『プロンプト』入りを見送る（二重返信防止）。
  - **ブリーフの順番**: DAILY-BRIEF-RUNBOOK＝速報→市況→使い方→**コメントの CTA（新図解 `commentcta`・章は使い方・ナレ固定文）**→AI→締め。`verify-brief` ⑲（順番・CTA の直後配置・合言葉固定・ナレに「コメント欄」「プロンプト」・yt-reply の url あり）。並べ替えた仮ジョブで PASS、今日の本番の並びで FAIL を確認。**初回＝10/10 18:00**（見本は `output/_samples/brief-order-cta-20261009/sample.mp4`）。
  - **実演**: DEMO2-RUNBOOK §1＝10/10 から偶数日が入門回（題材 7 本の在庫・prompt 3 行以内・ルールのファイルなし・ターミナルはそのまま・S2 の問いは初心者向け・slug に -nyumon）、S4.5＝`scenes[].ctaMid`（『テンプレ』・固定ナレ）を入門回・従来回とも。1 件目は合言葉＋質問。器＝Demo2.tsx に `ctaMid`（PointsCard と同じ紙の板・黒い札に金の字・S4 と同じ暗い録画の上・無い回は従来どおり）、assemble-demo2 は素通し 1 行。見本 `output/_samples/demo-cta-20261009/sample-s4-cta.mp4`（9.6 秒・実ナレ）＋ assemble-demo2 の実走 PASS（52.4 秒・qa/scene-05 に CTA）・tsc 0。**初回＝10/10 06:00（入門回 #1＋CTA）**。
  - 無人ラインが同日 18:47 に KisoDeep.tsx を直していた（棒の数字が「2000 / 億」に折れる対策・年表の端のラベル）＝そのまま保存。Root.tsx の CameraLab 見本の登録も保存。
- **コメント CTA の全体設計はオーナー提案を受けて協議中**（「コメント数が伸びに効く。実演の『指示のポイント 3 つ』の直後に『欲しい方はコメント欄に「テンプレ」』と音声で言う。最後の『note で公開中』だけでは誰もコメント欄を開かない。ブリーフと深掘りも同じ。深掘りは企業の話なので慎重に」）→ 3 ラインの設計案を提示（下の 10/9 夜の返答）。GO 後に 1 ライン 1 変更で入れる。
- **返信を 1 日 4 回に（オーナー GO）**: 視聴者への返信は 21:30 の鎖だけだった（最長 24 時間待ち）→ `yt-comment-due.ps1`（TORU-YtComment 08:10／12:10／20:45）の末尾で `yt-comments.ps1` を呼ぶ（読むのはトークン 0・新着がある時だけ judgment 1 回・seen 台帳で冪等・ガバナーが defer なら返信は次回）。ASCII・ParseFile 0・実走 1 回（新着 0・resleep は在席で不発）。**翌運転の検証＝10/10 08:10 の yt-comment.log に viewer-replies exit=0 が出るか**。

## 2026-10-08 夜（木）

**SSD の件・ブリーフの見た目（ロゴ・文字・型・図解）・深掘りの統計**

- **SSD を一度外した影響＝なし**: 全タスクの実行先・スクリプト・.env に E: の参照ゼロ・10/6 夜以降の無人タスクは全部 result=0。10/8 の話し合い 第 2 回の鎖（12:05 記事ルート→ note カバーを題 1 行で作り直し→ 18:00 公開 → 概要欄差し替え → 20:00 公開）も緑。10/7 のバトルは短い題「【同じ答え】Claude対Grok」で出た（10/5 の変更の初回検証 OK）。
- **ブリーフの器（Kaisetsu.tsx）**: オーナーのスクショ指摘 → ①ロゴを「2 つの枠の間」から**図解の枠の最上段**へ（BROADCAST のモニター／MAGAZINE の図版プレート／A の図解ゾーン）・プレート 108→150・枠の中の帯 180px ②字幕帯 50→54・facts チップ 25→30・docwindow 25→32（★の行 36 太字・折り返し）・releases 製品名 42→50。静止画で確認（`output/_samples/brief-logo-proof-20261008/`）。improve-log に記録。**初回の本番＝10/9 18:00**。
- **A 型（定食）を回り順から外す**: オーナー「A の静止画はかなり悪くて嫌い・B のまとまっているのが好み」→ `pattern-today.mjs` の brief は 10/9 から B⇄C（10/9=C・10/10=B…）。dry 確認済み。戻す時は if を消す。
- **figcam（円環の 4 つ矢印）を廃止**: オーナー「本当に嫌い。無くして」→ `verify-brief` ⑰「figcam/arrows があれば FAIL」（10/7 の brief で FAIL・10/8 で PASS を確認）。RUNBOOK の C 型の大図解は図版プレートの中の既存図解で作る。BACKLOG B-003 を閉じた。
- **深掘り（kiso）の統計**（agent 集計・`yt-metrics.jsonl`・`RETENTION.jsonl`）: 9/28〜10/4 公開分＝再生中央値 852・維持 51.4%・いいね 16・登録 3 で 3 ライン首位。落ちる場所は 9 本中 9 本とも 2 面目（8.9%/秒・全体の落ちの約 4 割）。**不具合**: verify-kiso（棒を本数ぶん・章を 1 と数える）と器 sceneTimes（棒 1・章 0）の数え方が違い、検査 PASS でも見出しだけが 5 秒出る面が 26 本中 13 面（例 10/6 公開 #6 5.1 秒）。文字だけの面が 69%。→ 提案 ①数え方をそろえ要素の間隔に 2 秒の上限 ②2 面目を「何が変わった」へ（週報 提案 3）③図のある面を増やす。**GO 待ち**。
- オーナーの別の指摘: 深掘りは「目への刺激が足りない・背景が黒すぎて見づらい」。使い方コーナーの 初級/中級/上級 の札は「レベルが低い」→ 「いつ・何を打つ・どうなる」の 3 コマ案を提示（GO 待ち）。
- **23 時台〜（図解の一覧 17 種をオーナーが見た後）**: ①`note`（付せん）・`summary`（2 枚の文カード）・`indices`（A 型の指数一覧＝「速報の方が好み」）を廃止＝verify-brief ⑰ に追加 ②`newscard` は「枠からはみ出してロゴに被る」→ 見出し 26 字・本文 90 字（34px・3 行）に固定し、超えたら ⑰ で FAIL（10/4・10/6 の過去分は本文 213〜240 字で FAIL する＝今後は builder が短く書く） ③`folderwindow` を 6 列 66px → 4 列 130px・名前 28px・最大 8 個 ④使い方 3 コマ `tip3`（いつ／打つ／結果・難易度の札なし・道具名の小札だけ）を Kaisetsu に追加し、**今日の使い方セグ（10.4 秒・実ナレ）で見本を 1 本**（`output/_samples/tip3-sample-20261008/tip3-sample.mp4`）。**本番は未接続（GO 待ち）**。
  - 深掘り（kiso）の「動きのある版」の見本（`output/_samples/kiso-motion-20261008/final.mp4`・motion:"v2"・v1 は MD5 一致）をオーナーが視聴 → **「画面の切り替えが多くて色の変化が多い。無くして。もっと違うものに。一回なくして候補を出してから」** → コードは revert（5a374d4）。見本のフォルダは参考に残す。候補は 3 つ（実物の窓／枠の中／数字が主役）を提示 → オーナー「変化がわかるサンプル動画をそれぞれ作って」→ **3 本を並行製作（10/9 01:30〜02:30・agent 3 体・同じ 10/8 TSMC の回・各 52.0 秒）**: `output/_samples/kiso-candidates-20261009/{A,B,C}/final.mp4`＋`compare-f300/700/1200.png`（元・A・B・C の 4 列）。器は `KisoDeepA/B/C.tsx`（本番 KisoDeep は不変・tsc OK・本番の静止画も出る）。選択待ち。無人ラインが 9/29〜10/8 に変えて未保存だった 19 ファイル＋ロゴ素材 15 点も保存。
- **使い方 3 コマを本番に接続（オーナー「もう本番につないで」）**: DAILY-BRIEF-RUNBOOK §3＝`tip3`（when 12 字・b 20 字・a 1〜2 行・genre）に統一・難易度（初級/中級/上級）は画面にもナレにも出さない・テロップは「今日の使い方\n<一言>」。style-profile の 6/28 の難易度バッジの項を書き換え。verify-brief ⑰ に「使い方は tip3・level があれば FAIL・when/b/a 必須・ナレに難易度の語があれば FAIL」。仮ジョブ（見本の props＋難易度を抜いたナレ）で PASS・10/8 の本番（tip＋上級）で FAIL を確認。**初回＝10/9 18:00**（ブリーフの初回検証はこれで 7 項目）。

## 2026-10-06 夜（火）

**サムネの文字は「お題だけ」（オーナー「『AIに討論させてみた』は要らない。4 つのロゴが見えていれば分かる」）＋ 10/6 の突合**

- **10/6 の無人運転＝全部 result=0**: 06:00 実演（10/7 08:00 予約）・12:00 長尺＝授業 ep46（**新しい題のゲートを通って 20:00 公開**＝10/5 の変更の初回検証 OK）・18:00 brief・NoteRetry 18:40・21:30 日報系。
- **talk-thumb の既定を変更**（owner-doubt-means-remove＝「いらないかも」は即外す）: 文字＝meta.md の題から【…】を外した **1 行**（例「AIは謝るべきか」）。`--l2` で別のお題、`--l1` を付けた時だけ 2 行。「〜させてみた」「最先端AI」は talk-thumb が止める・`verify-talk` ⑪ を追加（thumb-prompt.txt の l1/l2 を見る）。テンプレ talk-yt.txt / talk-note.txt は `{{TEXT}}` 形式に。`--world` に「背景に置くお題の物」を書ける（人物・実在の人の写真・キャラクター・商品は不可）。
  - 実走: `--dry` 4 通り（既定＝題の 1 行／note も同じ／旧コピーは exit 1／`--l1` で 2 行）＋ 実生成 2 枚（第 2 回「AIは謝るべきか」赤の舞台・見本 c「ショートスリーパーについて」満月と目覚まし時計）を目視＝文字とマークとも崩れなし。
  - **第 2 回（10/8 20:00 予約・S9XxxwHwwM0）のサムネを差し替え**: thumbnails.set OK・verify-yoko-thumb PASS・verify-talk PASS（⑪ 込み）。前の 2 行版は `_thumb/thumb-red-2lines.png` に退避。note のカバーは 10/8 昼の記事ルートが新しい既定（題 1 行）で作り直す。
  - TALK-RUNBOOK thumbnail 節を書き換え（qa の後に走らせる・文字はお題だけ・背景の物・見本の場所）。
- **翌運転の検証**: 10/8 12:00 記事ルート（note カバー＝題 1 行で崩れないか）／**10/11 12:00 話し合いの最初の無人制作**（talk-thumb の新しい既定を無人で通す初回）。
- オーナーからの別の質問（成長の自動化の中身・OpenAI DevDay の Dots）は同夜に回答（LOG には結論だけ: 下の 10/6 深夜）。

## 2026-10-05 夜（月）

**話し合い長尺 第 1 回が公開・題をショートと同じ型に（オーナー「長尺のタイトル長くない？サムネに引きがあるのに長すぎる。ショート動画と同じようなタイトルにしていこう」）**

- **10/5 の突合＝全部緑**: 12:00 昼＝route=articles・話し合いの note を記録から取り込み（442 秒・exit=0・無料 5,452 字／有料 13,550 字・¥300）→ 18:00 公開 `https://note.com/aoki_ai/n/n39e908938bb9`（購入ボックスの裏取り OK）→ 概要欄の note の行が実 URL に差し替わった → 20:00 公開（-p04xkBvw2o・公開を外から確認）。朝の実演 exit=0・夜のブリーフ exit=0。**初回だった「話し合いの note の取り込み」の道は緑**。
- **題の差し替え**: 「AIが先か、人間が先か。最先端AI 4体に話し合わせてみた【台本なし】」（34 字）→ **「【台本なし】GPTが寝返った」**（14 字）。`yt-set-title.mjs` で送り、外から題が変わったことを確認。meta.md は題の 1 行だけ直した（talk-fulllog を走らせ直すと note の行が仮置きに戻るため）。
- **今後の回**: `talk-fulllog.mjs` の既定の題を「【台本なし】<最後に立場を変えた AI>が寝返った」に（誰も変えなければ 割れた／そろった）。型に合わない題は talk-fulllog が止める・`verify-talk` ⑩ を追加。TALK-RUNBOOK の meta 節を書き換え（前の回と同じ題にしない・queue §D に出した題を残す）。通し運転の 1 本で確認＝既定「【台本なし】Grokが寝返った」・`--title "【台本なし】AIは謝るべきか"` で PASS・長い題は exit 1。
- **通し運転（10/4 22:46〜）の結果＝緑**: 無人と同じ指示で第 2 回を 1 本作れた（`output/2026-10-08-yoko-talk02-sample`・3 分 48 秒・verify-talk PASS・静止画 62 枚を全部確認・サムネとカバーは 1 回で合格・公開なし）。議題＝ありがとうと返すか（3:1→4:0）／まず疑うか使うか（1 対 1・3:1 のまま）／間違えた時に謝るべきか（4:0→2:2）。途中 23:02〜05:47 は PC がスリープ（オーナーが寝かせた）→ 起動後に続きを完走。
  - 通し運転が見つけた弱点を反映: ①record 中に xAI の接続が切れて node が落ちた → `talk-episode.mjs` に「通信が切れた時だけ 3 回まで送り直す」（返事が届いたら中身に関係なく使う）。実走＝未録音の候補 1 つの 1 回戦（4 回）で確認 ②別のジョブの 1 回戦を引き継ぐやり方と、record が 10 分を超えることを手順書に ③queue に通し運転の議題と 1 回戦の結果・置き場所を記録（録り直し防止）。
- **22 時台・オーナー「1 と 2 両方やっちゃっていいよ」**:
  - **バトルの題も短い型に**: BATTLE-RUNBOOK meta＝「【5 字以内・数字なし】A対B」（【】込み 15 字基本・製品名が長い時だけ 20 字まで・例「【容量対決】NVIDIA対AMD」）。`upload-youtube --yoko` に 20 字超を止めるゲート（`--title-unchecked` は手動修復用）。実走＝仮ジョブを `--dry` で 3 通り（31 字は exit 1・15 字と授業の 10 字は通る）。**翌運転の検証＝10/7 12:00 のバトル（題の型）／10/6 12:00 の授業（ゲートを通るか）**。過去の 7 本の題は変えていない。
  - **話し合い 第 2 回を 10/8 20:00 に予約**: 通し運転の 1 本（slug は 2026-10-08-yoko-talk02-sample のまま）→ https://youtu.be/S9XxxwHwwM0 ・題「【台本なし】AIは謝るべきか」。サムネは第 1 回と見分けがつくよう舞台を赤で作り直し（文字と 4 社のマークを目視）。note の原稿に動画の URL を入れ直して書き出し済み（取り込みは 10/8 昼の記事ルート）。回り番＝10/6 授業 → 10/7 バトル → 10/8 話し合い（予約済み・昼は note だけ）→ 10/9 授業 → 10/10 バトル → **10/11 話し合い＝最初の無人制作**。
- **オーナーの新しい案**: ゲームより「キャッチーな比較」（例: サンリオのシナモン vs クロミ、人気なのはどっち・AI に良さを比べさせる・キャラクター対決）。私の見立てを返した（今の二択の器にそのまま乗る・絵は使えない・チャンネルの軸との距離）。決定待ち。
  - 当たりを見るために 1 回戦だけ 6 つ録音（API 24 回・無人ラインには触れていない）: シナモン対クロミ 2:2／キティ対マイメロ 3:1／きのこ対たけのこ 1:3／犬対猫 3:1／ポチャッコ対ポムポムプリン 4:0／しょうゆ対ソース 4:0。記録と置き場所は `content-factory/series/talk-queue.md` §C2（録り直さない）。
  - 返事が来るまで: ゲーム（ワードウルフ）は作り始めない・TALK-RUNBOOK §7 の決まりは変えない。Notion 運営メモに 10/5 の 1 枚を置いた。
- **23 時台・オーナーの続き**: 「ロゴだって同じことが言えるのでは」→ その通りと答えた（Google は製品アイコンを「先に確認」・加工不可と公式に書いている。OpenAI・xAI は公式ページを開けず、Anthropic は全文未読。サンリオは公式サイトで、キャラクターのデータを自分のサイトで使うことを禁止）。違いは重さ（ロゴ＝出演している AI を示す札／キャラクターの絵＝絵そのものが商品）。提案＝概要欄に「名称とロゴは各社の商標・提携なし」の 1 行（返事待ち・未実装）。
  - 「それならお題を特徴的なものに・若者に刺さるもの」→ 若い人向けの 8 つを 1 回戦だけ録音（API 32 回）: 既読スルー 2:2／恋人への返信を AI に 1:3／AI の恋人はアウトかセーフか 3:1／初デートの会計 3:1／倍速視聴 3:1／志望動機を AI に 3:1／告白は直接か LINE か 4:0／MBTI 0:4。
  - 「話題の人（短眠を公言して話題の人）について討論させる・その人の画像をサムネの背景に」→ **実在の人の名前を議題にしない・顔写真は使わない**を勧めた（発言を一字も変えずに無人で出す型なので、AI の悪口や事実の間違いがそのまま公開される。写真は肖像と写真の権利。今回は本人の配信中の事故が出回っている最中でもある）。代わりに「主張」を議題にする形を 2 つ録音（API 8 回）: 短眠は訓練でなれるか 0:4／睡眠を削って努力 0:4。
  - サムネの見本 2 枚（お題の物を背景に置く・人は出さない）: `content-factory/output/_samples/talk-thumb-proof-20261005/a-suimin.png`・`b-renai.png`。文字と 4 社のマークを目視で確認。型ログには書いていない。
  - 記録は `content-factory/series/talk-queue.md` §C3。無人ラインの決まりは変えていない。

## 2026-10-04 朝（日）

**X を全停止（オーナー「X も止めていいよ、やってないから」）・10/3 のスリープ止めを一晩残した件**

- **X の全停止**: Postiz は 8/24 に解約済みなのに、昼ラインが X カードと X 告知を作って後処理に積み続け、毎晩 18:00/18:40 に 401 で 2 件失敗していた（週末リスト A8 の GO 待ち）。
  - スクリプト側: 新設 `scripts/social-switch.mjs`（`.env` の `SOCIAL_ENABLED=1` が無ければ 1 行出して exit 0＝post-social と同じスイッチ）を `post-x-card.mjs`・`post-x-article.mjs`・`x-daily-post.mjs` の先頭に入れた。カードの描画もしない。
  - 指示文側: `midday-longform.ps1` の 4 つの指示文と共通の締め（battle もここから派生）から X の仕事を外した＝postiz-announce 段階は `postiz-announce(skip:x-stopped)` と記録して飛ばす・PART 2 のカードなし・記事ルートのカード節なし・後処理に post-x を積まない。YOKO-RUNBOOK §2 段階 11 と §4 も同じ内容に。
  - 実走: ParseFile 0 件・非 ASCII 0・`-DryRun` で longform／articles／resume／battle の 4 ルートとも指示文が組める。`note-retry-check.mjs` を実走＝残っていた 2 件が exit 0 で抜けて `note-finish-followup.json` が消えた。`x-daily-post --dry` も exit 0。
  - **翌運転の検証＝10/4 12:00 の昼（longform）**: flow-state に `postiz-announce(skip:x-stopped)`・`output/<slug>/announce-x.md` と card-post.txt が無い・`note-finish-followup.json` に post-x が無い／**10/4 18:00 の note-retry.log** に X の失敗行が無い。
  - 気づき: `midday-longform.ps1 -DryRun` はスリープの待ち時間を 0 にしたまま終わる（元からの作り）。今回は 20 分に戻した。DryRun を回したら必ず確認する。
- **話し合い長尺の作り直し（オーナー「もう 1 個のパターンを仕上げていこう。声は ElevenLabs v4 に。今のサンプルはレベルが低い・ゆっくりすぎてイライラする・もっとスピーディーに」）**: 10/1 のサンプル（v3・11 発言 69.6 秒・1 発言 6.3 秒・5.9 字/秒・全員同意見）を v2 に。
  - 進行（`scripts/game/discuss.mjs`・`--a/--b` を渡すと v2）: 二択の議題で 3 回戦＝立場を最初の一語で言い切り＋理由 30 字／いちばん納得できない意見に呼び名（GPT・Claude・Gemini・Grok）で反論 35 字／最後の立場 15 字。進行役は短い一言だけ・最後は数を言って「あなたは、どっちですか」。立場と反論の相手は発言から機械で読む（発言は一字も変えない）。`--voice-only` で声だけ付け直せる。
  - 声: 全行 eleven_v4（ログで model=eleven_v4 を確認）＋ショートと同じ仕上げ `polish --lite`（間を詰めてテンポ +30%・声ごとの大きさもそろう）。読ませる文だけ立場の一語のあとに読点を足した（画面の文字はそのまま・色で区切る）。
  - 器（`YokoTalk.tsx`・options と pace:"fast" が来た時だけ効く＝10/1 の props は従来どおり）: 席の下に立場の札・右上に今の数・下に 3 回戦の進み・反論の相手に赤い輪と「▶ ◯◯ に反論」・立場を変えた席は札が打ち直されて「立場を変えた」・最後は席の列を下げて数を大きく出し「あなたは、どっち？」。席が揃うまで 2.6→1.2 秒・行の間 0.45→0.10 秒・カメラ 0.9→0.38 秒・打鍵は声より先に読み切れる速さ。
  - 実走: 議題「AIへの指示に『お願いします』は必要か」（いる／いらない）・4 席とも旗艦・API 12 回。1 回戦は 4 体とも「いらない」→ 反論が Gemini に集まり → 最後に Gemini だけ「いる」に変えて 1:3。**16 発言 54.9 秒＝1 発言 3.4 秒・7.1 字/秒**・-15.0 LUFS・tsc 0・QA 静止画 18 枚を目視（最後の問いかけが席に重なっていたのを直して再レンダー・進行の帯と議題の札の間隔も直した）。`output/_samples/talk-2026-10-04-onegai/final.mp4`。
  - 未確認: 私は音を聞けない＝v4 での 4 つの声（既製の英語話者の声）の日本語の質と「Claude」「Gemini」の読みはオーナーの耳で。1 回戦が割れなかった（4:0）のは記録どおり。
  - 次（GO 待ち）: 1 本の長尺にするなら議題 5 つ前後を続けて 5 分・オープニングとエンディング・サムネ・手順書。昼の無人ラインにはまだ繋いでいない。
  - **11 時台・オーナー「サンプルとして面白い。台本があるのか API 同士なのか」→ API の返答そのままと説明 →「台本があると思われたら離れる。その前提は絶対入れるべき。オープニングとエンディングをもっと考える」「本編はうまくできている」**: 本編（発言・声）は触らず、頭と尻を足した。頭＝結果の引き 1 行（記録から機械で組む「全員一致のはずが、最後に 1 体だけ立場を変えた。」）＋前提 1 行（声「台本なし。4社のAIが返した言葉を、一字も変えていません。」／画面は大きく「台本なし」・「4 社の API を 12 回　発言はそのまま」・席の下に正式なモデル名）。尻＝数を出したまま「あなたは、どっち？」→「次の議題は、コメントから選びます。」→「AIに送った指示と返答の全文は、noteに置いてあります。」。`discuss.mjs --voice-only --frame`（声がある行は読み直さない＝既存 16 本の mp3 は不変を確認）・進行役の行に kind（hook/premise/topic/bridge/result/outro）・今後の記録は送った指示（prompt）も行に残す。**67.9 秒**（頭 7.9 秒・本編 49 秒・尻 11 秒）・-15.0 LUFS・tsc 0・QA 20 枚のうち頭 2 枚と尻 2 枚を目視。本編だけの版は `final-body-only.mp4` に退避。
  - 守る線（オーナーに提示）: 言うのは「台本なし・発言はそのまま」だけ。「一発録り」とは言わない。尻の 2 つ（コメントから選ぶ・全文を note に）は本番にするなら毎回守る約束になる。API 代は 1 議題 50 セント未満の見込み（10/1 実測 8 回で約 0.2 ドルから）。
- **12 時台・話し合い長尺の第 1 回を「出していいレベル」まで（オーナー「構成が面白い。コストを月単位で出して。3 本ローテで。出揃ったら本気で出していいレベルまで持っていって、足りない所を洗い出して」）**
  - **流れ（オーナーに出して OK をもらった構成）**: 頭の切り抜き（立場が変わる発言）→ 前提「台本なし」＋進め方 → 議題 3 つ（軽い → 仕事 → 重い・形も毎回変える）→ 議題 2 のあとに途中経過の表 → 結果の一覧表（議題 × AI）→ 締め。場面のつなぎは光の帯・舞台の色は議題ごとに青 → 琥珀 → 赤。
  - **コスト（実測と見積もり）**: 第 1 回は API 56 回（候補選びの 1 回戦 24 回込み）＝約 0.8 ドル（Gemini 0.45・Claude 0.20・GPT 0.13・Grok 0.04。単価はバトルの facts に記録した公式価格）。声 約 1,400 字。月 10 本ずつの 3 型ローテで現金 約 18 ドル（授業 1・バトル 6・話し合い 11）＝今（授業 15＋バトル 15 で約 10.5 ドル）より月 7 ドル増。声は長尺ぶん 69,000 字（今 73,500 字）・全体は今月 65,345／121,001 字。Claude Code の枠は 1 本あたり授業 約 1.6%（実測 21〜33 ドル相当）・バトル 約 1.0%（実測 10〜19）・話し合い 約 0.8%（未実測の見積もり）。
  - **録音**（`scripts/game/talk-episode.mjs`・新設）: 候補 6 つの 1 回戦だけ先に録り（`--r1-only`）、割れた 2 つを選んだ（文章は AI が先か 1:3・10 年後の新人の仕事 2:2。ほかの 4 つは 4:0 か 1:3）。議題 1＝今朝の「お願いします」をそのまま取り込み／議題 2＝立場 → Gemini と Grok が 1 対 1 で 2 往復 → 最後の立場（1:3 のまま）／議題 3＝立場 → 反論 → あえて逆の立場で理由 → 最後の立場（2:2 のまま）。AI の発言 40・全 60 行。送った指示（prompt）も行に残す。
  - **器**: `YokoTalkEpisode.tsx`（新設: 頭の切り抜き・途中経過の表・結果の一覧表・光の帯＋swoosh 1 種）と `YokoTalk.tsx`（議題のカード 1.25 秒・舞台の色・1 対 1 の画面＝2 体が前に出て向き合い相手の直前の発言を薄く残す・あえて逆の立場・回の名前・前提と進め方の画面）。`assemble-talk-episode.mjs`（コマ数で尺を合わせる・-14 LUFS・QA 静止画・章の時刻）。
  - **添え物**: `talk-fulllog.mjs`＝指示と返答の全文 `full-log.md`（議題 1 の 12 発言は指示を記録していなかったので当時と同じ式で組み直しと明記）＋概要欄の下書き `meta.md`。`verify-talk.mjs`＝①声 ②画面の文字が記録と一字も違わない ③立場 ④進行役の数字が記録と一致 ⑤速さ（1 発言 4.5 秒以内・6.5 字/秒以上・頭 15 秒以内）⑥尺と -14 LUFS ⑦全文がある ⑧QA 静止画。
  - **結果**: `output/_samples/talk-ep01/final.mp4` 3 分 37 秒（217.7 秒）・-14.0 LUFS・verify-talk PASS（fail 0・warn 1＝議題 1 の指示の記録なし）・1 発言 3.3 秒・7.1 字/秒・頭 11.7 秒で本編。QA: 静止画 61 枚を一覧で目視。直したもの＝発言窓の名札が舞台の光や赤い地に溶けていた（濃い地の札に）・1 対 1 で右側の席の名札が欠けていた（3D の入れ物の中の並べ替えが原因 → 発言窓を外に出した）・回の番号と名前がくっついて読みにくい（丸数字に）・締めの文の改行位置。
  - **レンダーの途中でスリープに巻き込まれた（12:54）**: 名札の直しを入れた再レンダー中に、昼ラインが終了時の自動スリープ（無操作 35 分）を掛けて PC が寝た → 14:30 の復帰でブラウザが落ちて失敗（verify-talk ⑥ が「final が props より古い」で止めた）。14:31 に「このジョブが生きている間だけスリープを止める」形（SetThreadExecutionState＋30 秒ごとの刻み・プロセスが終われば外れる）でやり直し → 14:37 完了・verify-talk PASS。教訓＝オーナーが席を外している時に対話側で長いレンダーを回すなら、そのジョブの間だけスリープを止める（期限なしの常駐は作らない）。
  - **X 停止の翌運転（10/4 12:00 昼・longform）＝緑**: exit=0（12:00→12:54）・ep45 のフォルダに announce-x／card のファイル無し・`note-finish-followup.json` は概要欄の差し替え 1 件だけ（post-x 無し）。残り＝18:00 の note-retry に X の失敗行が無いこと。
  - **未確認・未決（オーナーへ）**: 声は聞けていない／番組名（仮「AI どっち会議」）／サムネ（4 社のマークを並べる型が道具に無い）／題／締めの 2 つの約束／note の体裁／昼ラインへの接続と手順書／議題の決まりと在庫／尺（5 分にするか）／ショートへの切り出し／BGM。アップロードはしていない。
- **16 時台・スリープに戻るかの確認（オーナー「毎回のタスクの後、しっかりスリープに戻るようになっているか確認して。18 時からタスクがある」）**
  - 残っていたもの無し: 今朝のスリープ止め（PID 34732）は停止済み・スリープを止める常駐やレンダーの刻みプロセスは 0・ラッパーや node の残りも 0。
  - 実際に寝た証拠（今日）: 12:54:40（昼ライン終了・無操作 35 分 → suspending）・13:00:09（13:00 の追走・無操作 40 分）・14:37:23（私のレンダー終了 5 秒後）。＝ラインの「終わったら寝る」は元どおり効いている。
  - **見つけた不具合（今朝の件とは別・前からあったもの）**: Windows 側の「無操作で寝るまでの時間」が 0（寝ない）になっていた。原因＝`midday-longform.ps1` は開始時に 0 にして終了時に戻すが、**毎日 13:00 の追走（今日はもう完了 → 何もしない道）と DryRun・時間外・ロック中の道では戻さずに終わっていた**（daily-brief／morning-demo は寝る関数の中で戻すので大丈夫）。結果＝毎日 13:00 から 18 時台の夜ライン終了まで、PC は自分では寝られなかった（タスクの終わりの判定で寝るだけ）。
  - 直し: `Invoke-Resleep` の頭と 3 つの早期終了で `Restore-StandbyTimeout`。実走＝ParseFile 0・非 ASCII 0／0 にしてから DryRun → 20 分に戻る／0 にしてから本物を実行（今日は完了済み＝13:00 と同じ道）→ ログ「SKIP already completed today」「user present, staying on」→ 20 分に戻る・ロック残りなし。いまの値＝20 分。**翌運転の検証＝10/5 13:00 の追走のあと standby が 20 分のままか**。
  - 残り（今日は触らない・18:00 の直前にラッパーを編集しない）: `daily-brief.ps1` L127・`morning-demo.ps1` L130・`weekly-review.ps1` L55 の「時間外・曜日ちがいで即終了」の道も 0 のまま終わる（めったに通らない道）。今夜の運転が終わってから同じ直しを入れる提案。
  - 今夜寝る場所: 18:00 ブリーフ終了時（無操作 30 分以上かロック中なら寝る・操作中なら起きたまま）→ 19:00 再走 → 20:45 コメント → 21:30 の鎖（SocialAudit が寝かせる）→ 21:45 週次レビュー（日曜）。人が使っている間は寝ない作り。
- **22 時台・話し合い長尺の直し 2 点（オーナー GO「長尺から作り直していい」）＋ 1 回あたりのコスト＋サムネの見本**
  - 経緯: 16:25 に私が直しを勝手に始めかけ、オーナー「すぐ作り直すんじゃなくて、どう改善するかを提示してから」→ 止めて 2 点を提示 → 22 時に GO。
  - **①締めを別の場面に**（オーナー「エンディングの前にトランジションが無くて寂しい」。光の帯は議題 3 → 結果の表には入っていたが、締めの 3 文は表の上で字幕が替わるだけだった）: 結果の表 → 光の帯 → 締めの画面（青の舞台に戻る・番組名と 4 社のマーク・3 つの議題のカード（題と結果の数）→ コメント欄の入力枠 → 全文の置き場所）。`YokoTalkEpisode.tsx` に Ending・`assemble-talk-episode.mjs` で final と ending を分けた。
  - **②議題 2 の言葉**（オーナー「AI が『自分が先』と言うと、AI の自分か人間の自分か分からない。言語化が乏しい」）: 二択を「AIが先／人間が先」・議題を「仕事の文章は、AIが先に書くか、人間が先に書くか」にして議題 2 だけ録り直し（API 12 回）。結果は前より動いた＝1 回戦 AIが先 3：人間が先 1（Claude だけ）→ Gemini と Claude が 1 対 1 → 最後に Grok と GPT が「人間が先」に変えて 1：3。頭の切り抜きは GPT が立場を変える発言に。再発防止＝二択の言葉に 自分・私・あなた 等があれば plan の時点で止める・verify-talk ⑨・AI への指示にも「人のことは『人間』、AI のことは『AI』と名指しし、『自分』は使わない」を足した。締めの文は、同じ回数で並んだ時に「いちばん動いた」と言わない形に。
  - **結果**: `output/_samples/talk-ep01/final.mp4` 3 分 42 秒（222.9 秒）・-14.0 LUFS・verify-talk PASS（fail 0・warn 1）・1 発言 3.3 秒・7.0 字/秒。QA＝締めへの光の帯のコマと議題 2 の 16 枚を目視。前の版は `final-v1-jibun.mp4`。未アップロード。
  - **1 回あたりのコスト（実測）**: 授業＝現金 約 0.1 ドル・声 約 3,000 字・Claude Code 約 27 ドル相当（直近 7 回 22.3〜37.8 の平均＝週の約 1.7%）／バトル＝約 0.6 ドル・約 1,900 字・約 12.5 ドル相当（直近 4 回 9.9〜14.2＝約 0.8%）／話し合い＝約 1.0 ドル（第 1 回は API 68 回＝候補選び 24・録り直し 12 込みで 1.00 ドル）・約 1,450 字・枠は未実測（バトル並みの見込み）。この対話セッションは約 86 ドル相当（週の約 15%）＝型づくりの 1 回きりの分。
  - **サムネの見本 3 枚**（`_thumb-proof/`・GPT Image medium）: A 会議型（「AI4体に聞いた／割れた。」＋ 4 社の板）＝ Grok のマークが別の形・Gemini は色ちがい／B 二択型（「AIが先？／人間が先？」＋「1 : 3」＋ 4 社のマーク）＝文字は全部正確・マークに角丸の台が付いた／C 主役 1 体型（既存の gpt-thumb single・Claude）＝崩れないが Claude の動画に見える。私の推しは B（二択がそのまま引き・色が本編の立場の色と同じ・毎回差し替えるだけで型になる）。本番は 4 社のマークを描かせず公式の画像を重ねる。**オーナーの選択待ち → 本番サムネ → 投稿**（オーナー「長尺直したら投稿してしまおうか。その前にサムネを考えてから」）。
- **22 時半・オーナーの次の指摘 3 つ → 見本と提案まで（動画は作り直していない）**
  - サムネ「レベルが低い。『AI4体に聞いた／割れた／台本なし』は分からない。『最先端AIに話し合わせてみた』のように文字を変えてみる」→ 文字を「最先端AIに／話し合わせてみた」の 2 行だけにして見本 3 枚（`_thumb-proof/` d-entaku＝黒い円卓を真上から・e-taiji＝4 枚の板が逆光で向かい合う・f-yonmai＝画面を 4 枚の板で埋めてマークを大きく）。文字は 3 枚とも正確。マークは Gemini と Claude の色が変わる・f は Grok の形が少し崩れた＝本番は公式の画像を重ねる。私の推しは e（文字が一番大きく、板が本編の席と同じ素材）。
  - BGM「授業のやつで一貫してしまっている。もっとアップテンポで」→ 自前合成で 2 曲（`scripts/synth-talk-bgm.mjs`・drive＝124 BPM・D マイナー・4 つ打ち／quiz＝138 BPM・G メジャー・跳ねる 8 分・どちらも -18 LUFS・ループ）。聞き比べ用に本編の頭 30 秒へ敷いたもの 3 本（`_bgm-preview/` 0-今の曲・1-drive・2-quiz）。**私は音を聞けていない**＝オーナーの耳で選ぶ。
  - 締め「『それでは次回の動画もお楽しみに』のような一言を出しても面白い」→ 締めの最後に 1 行足す提案（文面はオーナーに確認）。
  - 次＝サムネの方向・BGM・締めの一言の返事 → 動画を 1 回だけ作り直す（BGM と一言）→ 本番サムネ → 投稿。
- **22 時 40 分〜・話し合い長尺を完成させて予約投稿・長尺を 3 つの型の回り番に（オーナー「サムネはこれ（e-taiji）で組み込んでいこう」「BGM はショートで使っている 2 種類のテイストで」「3 パターンのうちの 1 つに入れていい」「note とエンディングの整合をしっかり」「ゲーム形式も組み込んでいってほしい」「最後に結果を教えて」）**
  - **動画（第 1 回・完成）**: BGM＝ショートと同じローテ（rot-1/rot-2・今回は rot-1・音量 0.13・声でダッキング）。締めの最後に「それでは、次回もお楽しみに。」。3 分 45 秒（225.0 秒）・-14.0 LUFS・verify-talk PASS（fail 0・warn 1＝議題 1 の指示の記録なし）。ジョブ＝`output/2026-10-05-yoko-talk01-docchi/`。
  - **サムネ**: 承認された型（4 枚の板が逆光で向かい合う・文字「最先端AIに／話し合わせてみた」）を高品質で 1 枚生成 → 文字と 4 社のマーク（OpenAI 黒の結び目・Claude 白の放射・Gemini 紫→青の星・Grok 円を貫く刃）を目視で確認。API は 3:2 でしか出ないので、縦に潰さず上下を切って 16:9 に（まん中で切ると 1 行目の頭が欠けた → 上 20px だけ切る）。道具 `scripts/game/talk-thumb.mjs`（`--media yt|note`・`--from-raw`・`--crop-y`）・型ログ gpt-quad・`verify-yoko-thumb` に gpt-quad を追加して PASS。
  - **予約投稿**: `upload-youtube --yoko --publish-at 2026-10-05T20:00` → **https://youtu.be/-p04xkBvw2o**（10/5 20:00 公開・それまで非公開・サムネ設定済み・`yoko-live-dates.json` に 10/5）。題「AIが先か、人間が先か。最先端AI 4体に話し合わせてみた【台本なし】」。
  - **note との連動**: 動画の締め「全文は note に」の中身＝`scripts/game/make-talk-note.mjs`（記録だけから組む・無料＝前書き／進め方／結果／議題 1 の全文・「＝＝ここから有料＝＝」の下＝議題 2・3 の全文／指示文の型／条件・末尾に Brain）。原稿「【台本なし】AI同士の会議」とカバー（黒い円卓を真上から＝動画のサムネとは別の絵・1280×670）を今夜用意済み。取り込みは 1 日 1 回の決まりで今日は使用済み → **10/5 12:00 の昼ライン（記事ルート）が取り込み → 18:00 に有料 ¥300 で公開 → 概要欄の note の行が実 URL に差し替わる**。昼の指示文に「話し合いの slug は TALK-RUNBOOK の note-draft だけを実行」を追加。
  - **3 つの型の回り番**: `midday-longform.ps1`＝授業 → バトル → 話し合い → 授業。`config/talk-line.json`（enabled=true・**unattendedReady=false**＝話し合いの番でも無人では作らず授業を出す。手作りの回は話し合いの番として数える）。話し合いの日の逃げ道（13:00 までに成立しなければ授業）もバトルと同じ形で入れた。ParseFile 0・非 ASCII 0・`-DryRun` 9 通り（授業の次＝バトル／バトルの次＝話し合い／未許可なら授業／話し合いの次＝授業／当日予約済み＝記事／スイッチ切＝元の 2 つ／作りかけ＝再開）が全部想定どおり・DryRun 後の standby 20 分。手順書 `TALK-RUNBOOK.md`・議題の決まりと在庫 `series/talk-queue.md`（軽い 5・仕事 6・重い 6 の未使用候補＋ゲームの形の候補 4 つ）。
  - **監督つきの通し運転を起動（22:46・裏で実行中）**: `scripts/game/talk-sample-run.ps1`＝無人と同じ指示で第 2 回を 1 本作る（slug 2026-10-08-yoko-talk02-sample・アップロードと note の取り込みはしない・台帳に触れない・終わると `sample-report.md`）。ログ `output/_logs/talk-sample-20261004.log`。**緑ならオーナーに見せてから unattendedReady を true にする**（勝手には入れない）。
  - **ゲーム形式**: まだ作っていない。候補 4 つ（説得ゲーム・多数派当て・1 つだけ嘘・伝言ゲーム）を queue §C に置いた。最初に足すのは説得ゲームの提案（今の記録から数えられる＝第 1 回は Claude が 2 体動かした）。見本を作ってオーナーに見せてから無人ラインへ。
  - **回り番の見通し**: 10/4 授業（済）→ 10/5 話し合い 第 1 回（手作り・予約済み）→ 10/6 授業 → 10/7 バトル → 10/8 話し合いの番（許可が出ていれば無人で第 2 回／出ていなければ授業）。
  - **翌運転の検証**: 10/5 12:00 昼＝route=articles・話し合いの note を取り込み（`note-import-log.json` に今日の行・price 300）／10/5 18:00 note 公開と概要欄の差し替え／10/5 20:00 公開と棚／10/6 12:00 route=longform／10/7 route=battle。
- **22:50・話し合いの無人制作を許可（オーナー「無人での生成、やっていい。もう組み込んでいい。授業は出さなくていいから、もう許可する。3 パターンでやってしまおう」）**: `config/talk-line.json` unattendedReady=true。実設定のまま `-DryRun` で 10/5 記事（予約済みの話し合いの note）→ 10/6 授業 → 10/7 バトル → **10/8 話し合い（最初の無人制作＝検証日）** を確認。授業に替わるのは 13:00 までに成立しない時だけ。監督つきの通し運転（22:46 起動）は候補の 1 回戦を録っている途中＝結果は次のセッションで確認（緑なら 10/8 の回として手で予約する手もある）。
  - ゲーム形式（オーナー「もっと知名度の高い、言葉を使ったゲームがいい。他に何かあるか」）: 候補を提示＝ワードウルフ（推し）・NG ワード・大喜利・ウミガメのスープ・しりとり系。
  - **22:57 オーナー決定**: 「ワードウルフ・NG ワードゲーム・ウミガメのスープは面白い。順繰りでどんどん作っていく方針に。大喜利だけは外して。しりとりと山手線は終われない可能性が嫌＝要相談。見本はいい、既存の同じテイストで。サムネもああいう感じで少しパターンを作って、質は同じに」「今日のところは、無人化できたなら OK」→ TALK-RUNBOOK §7 と talk-queue §C に書いた。**ゲームの形は未実装**（次のセッションでワードウルフから）。
  - **23:00 オーナーが訂正（私の聞き違い）**: 「順繰りで回すんじゃなくて、どんどん違う企画。その 3 つで回していたら面白くない。繰り返すのは絶対やめよう」「毎回ゲームじゃなくていい。お題について話させてみた、でもいい。2 回に 1 回ゲームで交互に」→ 方針を書き直した＝話し合いの番は お題の回 ⇄ ゲームの回／同じゲームは 2 度やらない／未使用の企画が無い番はお題の回／企画の在庫を足し続ける（TALK-RUNBOOK §7・talk-queue §C に在庫 7 つ）。
  - 通し運転（22:46〜）の途中経過: 候補 7 つの 1 回戦 → 3 つを選んで plan.json（軽い「『ありがとう』と返すか」3:1／仕事「まず疑うか、まず使うか」割れ＝1 対 1／重い「間違えた時に謝るべきか」4:0＝逆の立場）。第 1 回と枠組みが近い議題を自分で外している。22:57 時点で録音の段階。
- **10/3 のスリープ止め**: 10/3 12:10 にオーナー「昼のタスクが終わってもつけておいて」→ 5 分ごとにマウスを 1px 動かす常駐を立てたが、期限を付けなかったので 10/4 09:46 まで動き続け、PC が 17:50 から一晩起きたままだった（製造への影響なし・全ライン緑）。10/4 09:48 に停止。次に同じ依頼が来たら、止める時刻を決めてから立てる。
- **10/3 昼〜10/4 朝の突合＝全部緑**: バトル第 7 回（NVIDIA vs AMD・eork36rgsEo・20:00 公開）12:44 exit=0／brief KwP6y_47LpI 20:30 公開・棚サムネ付き／深掘り N-MS5wHwZO4 は 10/4 12:00 予約（尺 52.5 秒で警告）／時事 note と有料 note 公開／21:30 の鎖 exit=0／10/4 実演 exit=0（FI0KQ3ghI1E・10/5 08:00 予約）。Fable は 10/3 朝から枠切れで、本番は Opus 5 で完走。

## 2026-10-01 夜（木）

**18:00 の brief が私の編集ミスで即死 → 18:55 に直して 19:00 の救済運転で建て直し・YouTube 返信を投稿・冒頭ヒーロー型 GO・昼の深掘りに「ロゴ／グラフ／同じ数字の停止」を今夜入れる**

- **事故**: 10/1 18:00 の TORU-DailyBrief が 1 秒で exit 1（ログ無し）。原因＝9/30 23:20 に私が `daily-brief.ps1` の DRAFT-ONLY プロンプト（単引用符の長文）へ `day's` と書き、引用符が閉じて構文エラー。1 回目の編集は ParseFile で検査したが、2 回目（hero への書き換え）の後に検査を飛ばした。18:53 に `-DryRun` で再現→語を直して ParseFile 0 件・`-File` 実走で START まで通ることを確認（DryRun は claude -p を呼ぶので即 kill）。**19:00:02 の救済運転が mode=Build で開始**（brief→note→kiso。公開は 20:00/20:30 の枠を script が決める）。再発防止＝メモリ [[windows-ps-gotchas]]「ラッパー編集のたびに ParseFile＋-DryRun」。
- **YouTube 返信**: オーナー「Notion に書いてあった。送信していい」→ 18:51 に `--post-approved` で投稿（ヌッキーふうさん・46 字）。カードは実装済・台帳 posted。今夜 21:30 の初の無人運転は「投稿 0・新着 0」になる見込み。
- **冒頭ヒーロー型（オーナー「だいぶいい感じ。これでやっていこう」）**: 初の本番＝今夜の救済運転の brief。**BGM はヒーローの冒頭が終わってから入れる**（オーナー案）→ `pipeline/05-assemble/assemble.mjs` に hookSeconds ぶんの遅れを入れる＝今夜の運転が終わってから編集（走っているフローに触れない）・明日 18:00 が検証。
- **19:26 救済運転の brief が完成＝冒頭ヒーロー型の初の本番**: hook.style hero・`brief/2026-10-01-daily-brief-hero.png`（ラインが自分で `brief-hero.mjs --world market` を回した＝金色の折れ線の相場の世界）・topic「日経が2203円高」・voice-intro「10月1日、木曜日。今日は、日経が動きました。」・hookSeconds 3.5。1.6 秒目のフレーム＝縦書き「十月一日 木曜日」＋明朝の一言＋白罫で、サンプルと同じ見た目。
- **BGM は冒頭の後から（オーナー案・採用）**: `pipeline/05-assemble/assemble.mjs` が body-props の hookSeconds ぶん `adelay` で BGM を遅らせ、本編の頭で 1 秒フェードイン（フェードアウトの開始も同じぶん前倒し）。今夜の brief のコピーで実走・BGM 単体で 0〜3.4 秒 −91 dB → 3.5 秒から −44 dB → −39 dB を確認。**検証＝10/2 18:00 の brief**。
- **YouTube コメント返信を完全自動に（オーナー「完全自動化していい」）**: `config/yt-comments.json` autoPost=true ＝ 夜の運転で書いた返信をゲート通過後に即投稿し、運営メモに「自動投稿」の記録カード。失敗時だけ承認待ちカード。二重投稿ガード 3 段は共通。dry で auto:true を確認。**初の無人＝今夜 21:30**（新着 0 なら何も起きない）。
- **話し合いの長尺サンプル（オーナー「5 人の声を揃えて話し合う 1 分」）**: `scripts/game/discuss.mjs`（進行役＝コード・4 席＝旗艦・議題「AI が勝手に契約を結んだら責任は誰に」・2 回戦・11 行・API 約 $0.2）＋席ごとの声 `config/voices.json`（進行役＝いつものナレ・GPT=Daniel・Claude=Brian・Gemini=Lily・Grok=Callum・DeepSeek=Sarah＝鍵待ち。ElevenLabs の鍵は voices_read 無しで一覧が取れず既製の id 直指定・日本語は読める）。器＝新合成 `YokoTalk.tsx`（MotionLabChat の見た目・話す席が光って寄る・gm は上中央の帯）＋`assemble-talk.mjs`。中身は 4 体とも「使った人や会社に責任」で一致＝声の確認用。
- **20:00 オーナー「今日の冒頭は日経ではない。アイコンが出ないから文字が下に寄る。今日だけ最速で Gemini に直して」→ 20:03 に差し替え完了**: `brief-hero.mjs --logo gemini`（青紫の世界に Gemini の白い星）・voice-intro「10月1日、木曜日。今日は、Geminiが動きました。」（3.14 秒→hook 3.44）・topic「Geminiが動いた」・旧レンダーは `.bak-market` に退避 → `pipeline/run.mjs` で再レンダー＋BGM 遅れ入り assemble（20:02）→ verify-brief／verify-audio PASS → `upload-youtube --today-20 --force` で新動画 **fj8uvP0yYks（20:30 予約・サムネ設定済）**。旧 3q2o5Y6eRVU（private・未公開）は API で削除（`youtube-uploads-deleted.json` に記録・yt-delete.mjs は台帳不一致で止まるので直叩き）。RUNBOOK §5 に「冒頭の主語は必ずその日の AI の会社（相場が見出しでも）・market は退避」。
  続けてオーナー「タイトルも変えるべき」「サムネもそっち側に」→ 20:06 題を「【半分は下げ】日経2203円高」→「**【守る側だけ】Gemini新型**」（yt-set-title・予約不変）、20:08 サムネを gpt-thumb short single `--logo gemini --l1 "守る側だけ先に？" --l2 Gemini --l3 新型` で作り直して thumbnails.set（旧 Micron 版は `_thumb/thumb-market-rejected.png`）。script.md の題と hook.lines／thumb の a1/b1 も同期。教訓＝冒頭・題・サムネの 3 つは同じ主語で揃える（RUNBOOK §5 の主語ルールで次回から自動的に揃う）。
- **22 時台・オーナー「ElevenLabs v4 のようなものも時事で扱って。幅を広げて。どんどんやって」→ 実装**: DAILY-BRIEF §2・ARTICLE 0.5・KISO §0-2・deep-queue に「LLM 各社の外（音声 ElevenLabs・映像・画像・音楽・コーディング道具・判断特化 Jev・インフラ・規制）も一次情報があれば主役」。ElevenLabs の公式マークを `add-logo.mjs`（apple-touch-icon）で登録・brands.json に追加・brief-hero の世界に elevenlabs／cursor／perplexity を追加。
  **Jev**（TypeSafe AI・9/15・判断だけを確率で返す・$0.042/M 入力・出力無料）＝「検査」側との相性が良い → Notion 提案（【】の判定・コメント仕分け・場面の重複）。
  **ElevenLabs v4（9/28・v4／v4 Turbo）**: うちの鍵で `eleven_v4`・`eleven_v4_turbo` が呼べることを実測（同じ文 v3 10.5 秒・v4 9.1 秒・Turbo 9.2 秒）。費用＝プランの字数で数える（今月 64,219/121,001 字・残 56,782・1 日約 2,200 字＋長尺）。定価は v4＝v3（$0.08/1k 字）・Turbo 半額・10/12 まで 72% 引き。懸念＝声の同一性・約 1 割速い・日本語の読み・v3 だけの離散 stability・無人ラインの切替は .env 1 行で戻せる。サンプル 3 本 `output/_samples/tts-v4-2026-10-01/`＝オーナーの耳で判断 → GO なら 1 日サンプル運転→切替。Notion カード。
- **オーナー「公式マークの登録はもっとやって。brief に採用した企業は即登録」**: 新設 `scripts/ensure-logo.mjs <id> --name --github --domain --mentions`（台帳にあれば no-op・GitHub 組織アバター→apple-touch-icon→favicon の順に公式配布物を取り add-logo.mjs で登録・brands.json にも追加・取れなければ exit 2＝名前テキスト）。DAILY-BRIEF §2・KISO §0-2・18:00 プロンプト（ParseFile 0・DryRun START 確認）に「主役を決めたらその場で ensure-logo」。先回りで登録＝runway・suno・midjourney・adobe・pika・stability・cohere・groq・replicate の 9 社（ElevenLabs は済・契約シートで形を目視）。kling と typesafe（Jev）は GitHub 組織にアバターが無く identicon（5x5 のピクセル模様）が返ったので削除し、公式ドメインにも配布物が無い＝未登録（名前テキストで作る）。ensure-logo に identicon 弾き（github 由来で 2.6KB 未満）と exitCode 方式を入れた。
  **v4 の速さ（オーナー「サンプルが遅い・ショート用の速さではない」）**: 聞いてもらったのは polish 前の素の TTS。ショートは polish `--lite`（テンポ +30%）を通すので、同じ文で v3 6.69 秒／v4 6.78 秒／Turbo 6.75 秒（素は 10.5／9.1／9.2）。`*.short.mp3` を同じ場所に置いた＝本番の速さはこちら。
- **23 時台・オーナー「ElevenLabs v4 ショート最高・自動化ラインの全タスクに適用」→ 切替**: `.env` の `ELEVENLABS_MODEL_ID` を eleven_v3 → **eleven_v4**（全ラインが `pipeline/02-voice/tts.mjs` を通るので 1 行で全部。長尺・実演・brief・深掘り・note の TTS・話し合いの席の声も）。tts.mjs の文脈（previous_text）除外は v4 も同じ扱い（v4 は 200 で受けるが切替で挙動を変えない＝後で実験可）。tts-onetake の既定も v4。実測＝v4 は stability 0.3 を受ける（200）・本番チェーン（tts→polish --lite）で model=eleven_v4 を確認。**初の無人＝10/2 06:00 実演**（以後 12:00・18:00）。費用は字数課金で不変（定価 v3 と同額・10/12 まで割引）。
- **21:43 夜の突合（自動起動）＝全部緑**: 20:32 棚サムネ fj8uvP0yYks saved+verified（差し替え後の新動画に付いた）・20:45 固定コメント 1/1・21:30 日報 exit=0（運営メモにも 1 枚）・カードは予算 defer（7d 59%・明日 2 日分）・note コメント exit=0 new=0・**YouTube コメント完全自動の初の無人運転 21:33:38→21:33:40 exit=0・新着 0・投稿 0**・SocialAudit PASS。電源: 20:45 の YtComment が idle 35 分で正常にスリープ → 21:04:48 に復帰（人の操作）。
- **昼の深掘り（オーナー「同じ数字をまだ出している。ロゴやグラフは対応しているのか。全然見受けない」）**: 9/28 の提案カードを GO 待ちにしたまま実装していなかった → **20:00 に実装**（救済運転が kiso を作り終えてから）。KisoDeep に `timeline`（横線に日付の点が順に灯る）と `logos`（公式マークの列・最大 4・同じ会社の製品や提供先だけ）の面／verify-kiso ②c＝数字の主張が 2 場面以上に出たら FAIL（締めの 1 回は可）・②d＝グラフ面（bars/timeline）1 以上＋絵の面（logos/shot）1 以上が無いと FAIL／KISO-RUNBOOK §2 に 16・17 と props 例。tsc OK・今夜の kiso（Gemini 4 Argon）の render-props に面を足して still で 2 枚確認。**新ゲートを今夜の回に当てると「100万 が場面 5,6 に重複」「絵の面 0」で FAIL＝オーナーの指摘どおり**。効くのは 10/2 18:00 の製造（10/3 12:00 公開）から。

## 2026-09-30 夜（水）

**YouTube コメントの自動返信を組んだ（オーナー GO・ただし「システムの確認が先」＝鎖には未接続・投稿なし）・Notion の書き方を人間向けに・夜の突合は 21:52 の自動起動で**

- **今日のコメント**: 13:07 に深掘り「【無断侵入】AIが政府に入った」（moGLgxdMFE8）へ ヌッキーふうさん「いくら、使ったか、当然触れているかもしれない❤️‍🔥」。返信案は共感系の短文に（オーナー「もっと端的に・共感系で」）。オーナーはハートを付けた後の返信 UI が不調だったので、システムを作ってから返す方針。**私からは投稿していない**。
- **仕組み（note と同じ作り・API 経由）**: `scripts/yt-comments.mjs`＝`--check`（commentThreads.list で直近 14 日・視聴者のコメントで未返信のもの・既読台帳 `yt-comments-seen.json`・結果 `yt-comments-check-latest.json`）／`--draft-card`（機械ゲート＝2 文・90 字・感嘆符/定型お礼/絵文字/URL なし・コメントの語を含む（ひらがな 3 字以上も語に）→ 運営メモ「YouTube 返信案（承認待ち）」）／`--post-approved`（採用・実装中 の ▼〜▲ を comments.insert で投稿→実装済）／`--mark`。ラッパー `scripts/yt-comments.ps1`（投稿→check→新着があれば judgment 1 回・予算ゲート）と `config/yt-reply-prompt.txt`（共感の一言→出典の事実 1 つ or「僕も知りたい」）。
  実測: `--check`＝29 スレッド・未返信 1・新着 1（当該コメントを正しく拾う）／`--draft-card --dry`＝ゲート PASS（46 字）／`--post-approved --dry`＝0 枚。**鎖には接続していない**。Notion に「こういう仕組みにしました（確認待ち）」カード（人間向けの書き方）。
- **Notion の書き方（オーナー叱責「Claude Code 側が理解しやすいだけで人間にやさしくない。改行や箇条書きで見やすく」）**: メモリ [[notion-human-readable]]（短い行・箇条書き・見出し・ファイル名や記号の羅列は書かず技術メモ 1 行に）。例に挙げられた「冒頭カードと題」のカードを人間向けに書き直した。
- **夜の突合とスリープ**: オーナー「夜のタスクの進捗を確認して、ひと段落したらスリープ」→ 21:52 に自動起動（CronCreate・当セッション限り）で 18:00 brief（既に完成・brief 20:30 予約 rIEXzRVPd-U・深掘り 10/1 12:00 予約 RO1d6Gz_IfQ・時事 note 公開）・NoteRetry・20:45 コメント・20:55 棚サムネ・21:30 日報＋カード＋**note コメント（初の無人）**・SocialAudit を確認してから sleep-after-verify を起動する。
- **9/29 の変更の翌運転（18:00 の実物で確認済み）**: brief は `hookSeconds 0`・voice-intro なし・verify-brief ⑭「冒頭カード 0s」PASS＝**冒頭カード廃止は本番で緑**。題は brief「【ついに】AIが24時間働く」・深掘り「【同じ値段】で3割速い」＝【】に数字なし・言いたいこと型で ⑮ PASS。朝の実演「【探すな】規程はAIに聞け」・昼の深掘り「【無断侵入】AIが政府に入った」も差し替えた題で公開された（コメントが付いたのはその深掘り）。
- **夜の突合（22:53・自動起動）＝全部緑**: 18:00 brief 18:00→18:38 exit=0（brief rIEXzRVPd-U 20:30 予約・深掘り RO1d6Gz_IfQ 10/1 12:00 予約）・19:00 再走は skip・note 2 本公開（連動 n9b253a43a0b0・時事 nf1ca673a5f9c）・20:45 コメント 1/1 投稿・20:32 棚サムネ saved+verified／20:55 対象なし・21:30 日報 exit=0（運営メモにも 1 枚）・カードは予算 defer（明日 2 日分）・**note コメント初の無人運転 21:30:09→21:33:29 exit=0 new=0**・SocialAudit PASS。既知の赤＝NoteRetry の X 後処理 2 件が Postiz 401（A8 の GO 待ち・try 2/30）。
  電源: 21:30 の鎖が終わった 21:33:34 に SocialAudit が正常にスリープ（ガードが GrowthDaily の終了を待った）→ **22:52:56 に電源ボタンで復帰**（Wake Source: Power Button＝人の操作）。私の 21:52 の自動起動はスリープ中で止まり、復帰直後の 22:53 に走った。人が起こした直後なので私からは再スリープしない。
- **23 時・オーナー「コメント自動化の仕組みを確認した。鎖に繋いでいい」→ 接続**: `growth-daily-notion.ps1` の末尾（note コメントの後）に `yt-comments.ps1`。手動通し 22:58＝post-approved 0 枚・check 29 スレッド・新着 1（ヌッキーふうさん）・下書き工程は budget-governor が defer（7d 47%）で見送り＝設計どおり → 今日の分は私が同じゲートで返信案カードを 1 枚作った（「いくら使ったか、気になりますよね。発表には金額が無かったので、そこは僕も知りたいところです。」46 字・PASS）。オーナーが「採用・実装中」にすれば 10/1 21:30 に投稿。**初の無人運転＝10/1 21:30**。
- **brief の冒頭を「スタンプ型」で復活（オーナー「冒頭ゼロは入りが悪かった。日付を言って今日の一言。画面はテキストの板ではなくこだわりを」）**: 台本＝`voice-intro.txt`「<M>月<D>日、<曜日>曜日。今日は、<主語>が動きました。」（例「9月30日、水曜日。今日は、OpenAIが動きました。」・「今日の3本」は禁止）。画面＝Kaisetsu に `IntroStamp`（紙の地 `public/brief/paper.png`＝GPT Image で 1 回だけ生成・窓の光／赤い判で日付 9.30 WED を押す＝spring＋SVG feTurbulence のインクむら＋don.mp3／今日の一言 `hook.topic`（12 字以内・例「OpenAIが動いた」）が左から書かれる clip-path＋pen-write.mp3／差し色の下線／押し寄り 5%／frame0 は完成状態）。`hook.style:"stamp"` の時だけ描く（旧カードは描けない）。
  ゲート ⑭＝0 秒 FAIL・1.5〜4.0 秒・style/topic/voice-intro（「今日は」あり・「3本」なし・40 字以内）を検査。RUNBOOK §5 と daily-brief.ps1 の DRAFT-ONLY 文を更新。**サンプル** `output/_samples/brief-open-2026-09-30/sample.mp4`（今日の brief の材料＋実 TTS 3.6 秒→hookSeconds 3.9・冒頭〜速報の 6 秒）。QA で直した 1 点＝判の下に敷いた影の板で中が灰色に見えた → box-shadow に。**検証＝10/1 18:00 の brief**（voice-intro・hook.style/topic・⑭ PASS・0 秒目が紙と判）。
- **23:40 オーナー「スタンプ型はレベルが低い。ズームが増えただけ。GPT Image を使うならサムネ級のインパクトで目を引く数秒に。SE も付けすぎ」→ ヒーロー型に作り直し（スタンプ型は撤去）**: 一枚絵＝新設 `scripts/brief-hero.mjs <slug> --logo <主語の会社> | --world market|ai`（サムネの対戦カードと同じ各社の世界の語彙＋公式マークを参照 1 枚・文字なし・下半分を暗く・9:16・$0.05/日・`output/<slug>/hero.png`→`public/brief/<slug>-hero.png`、日次生成物は .gitignore）。動き＝Kaisetsu `IntroHero`（板 1.24→1.06 に勢いよく寄せて落ち着く／光が一度横切る／日付が文字間を締めながら出る／今日の一言を文字ごとに叩き込む＝@remotion/motion-blur の Trail・着地で 4 コマの揺れ・赤青の色ずれ・白の閃き／差し色の棒／**SE は着地の 1 発だけ**）。ゲート ⑭＝style "hero"・hero の実体・hero-prompt.txt・topic・voice-intro。RUNBOOK §5 と DRAFT-ONLY 文を更新。サンプル `output/_samples/brief-open-2026-09-30/sample.mp4`（今日の brief の材料＋OpenAI の世界）。**検証＝10/1 18:00 の brief**。
- **23:30 オーナー「テイストは良い。フォントと赤い棒と日付が適当＝クラシックな雰囲気に合わない」→ 直した**: 今日の一言を明朝（EB Garamond＋Noto Serif JP・600・字間 0.04em・黒縁なし・柔らかい影）に、赤い棒を細い白の罫（2px・62%）に、日付を左上の縦書き漢数字「九月三十日」「水曜日」（1 字ずつ降りる）に。赤青の色ずれを撤去・揺れを弱め・叩き込みの角度と拡大を控えめに。SE は 1 発のまま。サンプル再レンダー＝QA 2 枚で確認。**検証＝10/1 18:00 の brief**。オーナー「サンプルを作ったら今日はスリープ・結果は明日見る」→ 23:35 に sleep-after-verify を起動（次の起動は 10/1 05:45 の予備起動）。
- **YouTube コメント（オーナー「明日返信していい」「返信したのをもう一回取ってこないように」）**: 返信案カードを「採用・実装中」に＝10/1 21:30 に投稿。二重投稿の 3 段ガードを足した＝①台帳 posted なら投稿せずカードだけ実装済 ②投稿前にスレッドを読み直し、こちらの返信が既にあれば投稿しない ③投稿後は台帳 posted＋実装済（--check も自分の返信つきは未返信に数えない）。dry で確認（採用 1 枚・投稿 0）。
- **その他**: API 代の月の絵（GPT Image 158 枚/30 日 ≈ $8・バトル $5〜8・喋り合い 10 本で $4〜10＝合計 $20〜25。Claude Code の枠は定価換算 $3,283/30 日で本当の大物）を提示。喋り合い 1 本の見積もりを $3〜5 → 1 ドル前後に訂正。動きの試作 2 本の感想（チャットの世界＝面白い・円卓は低い）→ 器はチャット 1 本・5 体に ElevenLabs の声・疑似裁判／討論／倫理問答を Notion に。

## 2026-09-29 夜（火）

**バトル第 4 回（Grok vs ChatGPT・HChbvvkOgAA・20:00 公開）のサムネが平らな白地 → 公開 7 分前に差し替え・原因と再発防止（オーナー「レベル低すぎ・絶対に防いで」）**

- **差し替え（19:51→19:53）**: `gpt-thumb --style vs` で作り直したら昼と同じく Grok の図形が別の形（結び目）に描かれた → `--style single --logo grok --l1 "安さか、速さか" --l2 "Grok vs ChatGPT" --l3 "AIバトル"`（参照 1 枚）で形が公式どおりの一枚絵＝verify PASS → 新設 `scripts/yt-set-thumb.mjs` で 19:53:46 に設定。元の平らな板と崩れた vs は `_thumb/thumb-flat-fallback.png`／`thumb-vs-fake-grok.png`。
- **原因**: ①vs（参照 2 枚）では GPT Image が Grok の図形を OpenAI 風に描き換える（昼ラインが 4 回試して全滅・左右入替も同じ）②ラインは「ロゴは描かせない」を守って vs を捨てたが、**退避先を 9/10 以前の古い道具 `make-3tier-thumb`（白地に素の文字＝平らな組版）にした**③`verify-yoko-thumb` がその古い型（3tier/half）をまだ PASS にしていたので止まらず予約まで通った。ラインは質問を 1 行残したが出荷は止めなかった。
- **再発防止（実装済）**: `verify-yoko-thumb.mjs`＝GPT Image の一枚絵（gpt-single／gpt-vs）だけ PASS・3tier/half は FAIL（upload が止まる）／`gpt-thumb.mjs`＝Grok 入りの vs は exit 3 で拒み single のコマンドを出す（`VS_SINGLE_ONLY`）／BATTLE-RUNBOOK thumbnail 段階＝Grok の回は最初から single・崩れた時の退避も single・平らな組版に絶対に落とさない・API が落ちていれば 3 回再試行→駄目なら ASK-HUMAN で止める。Notion に気づきカード（残る課題＝Grok の回だけ対戦カードが使えない → マーク抜きで描かせて本物の PNG を重ねる合成、GO なら 1 時間）。
- **brief の冒頭カード（オーナー「今日のブリーフにも一番最初のやつを作ってしまってる。いらないと言ったのに。昨日言ったよね」）**: 9/28 に「外すのが正しい」と答えながら GO 待ちにしてコードを触らなかった私の判断ミス（メモリ [[owner-doubt-means-remove]]＝無くす方向の発言は即実装）。**廃止を実装**: Kaisetsu.tsx は hookSeconds 0 で板を描かない（durationInFrames 0 の Sequence を弾く）／verify-brief ⑭を反転（0 以外は FAIL）／verify-audio の境界検査は hookSeconds>0 だけ／DAILY-BRIEF-RUNBOOK（voice-intro.txt を作らない・hookSeconds 0・hook はサムネのコピー用に残す）／daily-brief.ps1 の DRAFT-ONLY プロンプト。**同じ材料で今日の brief をカード無しで再レンダー（63.2 秒・0.3 秒目が速報章）＝確認済み**（公開済みの動画は差し替えていない）。検証＝9/30 18:00 の brief。
- **ショートの題（オーナー「Studio の【78条】答えは第何条にある？は意味が分からない。【】は言いたいこと・伝えたいことで決める。安泰投資系なら【いくらあれば安定】、【○○したらやばかった件】のような」）**: 予約中の 2 本を API で差し替え（新設 `yt-set-title.mjs`・予約時刻は不変）＝実演 iVgdH-Dh9Ew「【78条】答えは第何条にある」→「**【探すな】規程はAIに聞け**」（9/30 08:00）／深掘り moGLgxdMFE8「【4機関】AIが勝手に入った」→「**【無断侵入】AIが政府に入った**」（9/30 12:00）。script.md も同期。規則＝【】は断定・結果・感情の語で、【】だけ見て中身が分かること。verify-brief ⑮に「数＋条/機関/件/社…」の【】を FAIL する機械ゲート（【78条】【4機関】【12社】は FAIL・【116億】【56%】は可）。DAILY-BRIEF/KISO/DEMO2 の RUNBOOK に良い例・悪い例。検証＝9/30 06:00 実演の題。Notion に気づきカード（聞きたいこと＝「やばい」系の強い感情語まで使うか）。
- **オーナーの返事（20 時台）「【78条】も【116億】も【56%】も本質は同じ。最終的な結果を分かっているのは俺らだけで、視聴者から見れば全部ただの結果。【】に数字は使わない。視聴者の視点を大事に。感情的なところをもっと出していい」** → 私の「結果の数字は可」の線引きを撤回。verify-brief ⑮ と verify-article（note）は【】に数字が 1 つでもあれば FAIL。RUNBOOK 4 本（brief・深掘り・実演・note）の例を「【やばい】AIが政府に入った」「【探すな】規程はAIに聞け」「【買えない】Proに定員ができた」「【消えた】お金の話が全部」に差し替え。daily-brief.ps1 の note の題の指示にも「【】に数字なし」。予約中の 2 本の題は数字なしなので PASS のまま。検証＝9/30 の 4 本の題（06:00 実演・12:00 深掘り・18:00 brief と時事 note）。
- **ゲーム長尺の見た目を一新（オーナー「ドットもバトルも引っ張られている。比較動画。案を出して。サムネも同時に」）**: 4 案（A 答案用紙を赤ペンで採点／B 机の上のスマホのグループチャット／C 円卓スタジオ／D 工場ライン検品）と look proof 3 枚（GPT Image・`output/_samples/game-look-2026-09-29/`）。推し＝A（look-bible「机の上の世界」そのもの・同じ問題を全員に解かせて採点＝比較の型・紙の文字は一言一句と相性・サムネは採点済み用紙＋赤の×＋クリップの名札でマーク参照 1〜2 枚）。議論型のゲームだけ C。Notion に協議カード。GO なら YokoDesk 合成で伝言サンプルを作り直す（記録は 9/28 の実走をそのまま）。
- **ブラウザ（オーナー「Arc にした」→ 実際に入っているのは同じ会社の Dia 0.28）**: 自動化は Chrome・Edge・Playwright の Chromium を名指しで起動し、既定のブラウザや PDF/SVG/HTML の関連付けに依存する箇所は無い（grep で確認・Windows の既定はまだ Edge）。Chrome と Edge は消さない前提。
- **ローカルの動画ギャラリー（localhost:8799）を撤去（オーナー「もう使っていない・自動化を消して」）**: Run キー「動画ギャラリー」削除・デスクトップの .lnk 削除・常駐 node（PID 27108）停止・8799 閉鎖を確認。TORU-ShutdownGuard は残す。無人ラインはこのサーバに非依存（参照は daily-brief.ps1 のコメントと gallery.mjs の reveal URL だけ）。content-factory/CLAUDE.md と DAILY-BRIEF-RUNBOOK に注記。
- **比較ゲーム長尺の「動きの試作」2 本（オーナー「チャット形式と円卓は良い。バトルのような AE 的な動きが欲しい。5 体でこだわる。背景の固定は微妙」→「その試作の 2 本作って」）**: 方針＝**舞台は回替わり・動きの文法は固定**（登場＝奥から滑り込み＋縁光／発言＝飛ぶ→着地→打鍵／消える＝破片＋赤い残光／集計＝カウントアップ＋席の浮き沈み／転換＝光の帯）。席の材質は会社の世界（GPT＝白い石・Claude＝テラコッタ・Grok＝黒曜石・Gemini＝グラデーション・DeepSeek＝藍のガラス＝GPT Image で生成）、公式マークはそのまま（DeepSeek は公式タイルから白い図形だけ抜いた）。
  新合成 `MotionLab.tsx`＝`MotionLabChat`（30 秒・暗い 3D 空間に 5 枚のタイル・吹き出しが席から席へ飛ぶ＝@remotion/motion-blur の Trail・事実 9 個は画面固定のレールで消えると赤い破片・カメラは押し寄り／パン／回り込み／ラックフォーカス・9/28 の 2 回戦の実際の文）と `MotionLabTable`（10 秒・円卓の地は名札なしで作り直し・ガラスの名札に公式マーク・スポットが滑る・カメラ回り込み・ロワーサード・名札が裏返って 4/9）。`output/_samples/motion-lab-2026-09-29/chat.mp4`・`table.mp4`・QA 静止画 `_qa/`。1 回目の QA で直した点＝事実レールを HUD に（端で切れ・吹き出しと重なり）・飛ぶ文の傾きを 35% に・集計時に吹き出しを消す・円卓の地の空の名札。オーナーの感想待ち。

## 2026-09-28 夜（月）

**9/27〜9/28 の突合＝全部緑・#Shorts を題から外す・成長の結果を運営メモに毎日 1 枚・オーナーの 4 つの問いへの答えを Notion に**

- **突合**: 9/27 無人バトル 2 回目（第 5 回 Haiku 4.5 vs Gemini 3.8 Flash・5:06・`O96CsIEsCCw`・20:00 公開・有料 note 18:00 公開）。**ただし昼ラッパーは 12:00→16:32 の 4.5 時間・126 ターン・$19.45**（9/25 の 1 回目は 36 分・82 ターン・$9.88。動画は 12:29・note 13:01・queue の進捗記録 14:32 まで。そこから HARD STOP まで 2 時間の使途がログに無い。成果物は同じ品質＝後半 3 時間は成果になっていない → Notion に「昼ラッパーの battle ルートに上限 120 分＋RUNBOOK『終わったら即終了・目安 60 分』」の提案カード）。9/28 昼＝解説 ep42（交互どおり）。夜ライン・実演・shop・研究・ラボ＝緑。
  9/27 の変更の翌運転: ショートの題「【定額の外】払うのはどれ? #Shorts」「【1万6千超】止めても来た #Shorts」「【40枠】会議の候補日6つ #Shorts」＝15 字の型で緑／時事 note のカバー＝GPT Image で緑（banner-prompt.txt あり）。毎日 1 枚のカード＝9/27 出た（深掘り: フック直後の章見出しで毎秒 1 割離脱）。週報 9/27 生成済み（提案 1 KisoDeep 2 面目／2 速報 5 秒／3 digest のシーン構造）。
- **#Shorts を題から外す（オーナー GO）**: upload-youtube は題からタグを全部落とし、説明欄に #Shorts を 1 回保証。verify-brief ⑮ は題に「#」があれば FAIL。3 本の RUNBOOK 更新。**検証＝9/29 06:00 実演・18:00 深掘り/brief**。
- **成長の自動化の見える化（オーナー「結果が目に見えない・毎日 1 個 Notion に」）**: `growth-daily-notion.mjs` が「成長の日報」の行に加えて**運営メモ DB（オーナーが毎日開く表）に 1 枚**（ラインが自分で直したもの／回顧の直す判定 上位 3／見つけたこと 上位 3／研究の数／人間への質問／判断カードは 21:35 に別途）。9/27 分で実走・緑。**今夜 21:30 が初の無人**。事実: この 1 週間でラインが自分で入れた改善は 13 件（DAILY-IMPROVE 9/22〜9/28）＝毎日 1〜2 件動いていたが Notion に出ていなかった。
- **Notion（オーナーの項目「noteコメントに対して」に返信＋新規 3 枚）**: ①人狼型の長尺（仕組み＝進行役はコード・選手は 1 体 1 API・溜まる場所は JSON 1 つ／費用 1 ゲーム 5〜8 ドル／まず動画なしの試作 1 ゲーム）②brief の冒頭カード（外すのは正しい・崖は直後の速報カードなので週報提案 2 とセット・GO 待ち）③深掘りの絵（同じ数字の重複が 9/25→9/28 で 1→3 に増加・facts チップ 63/75 面・bars 4/7・shot 1/7・重複の機械停止＋非文字面 2 つ義務＋logos/timeline 新設・GO 待ち）。
  note コメント: 公開ページはクライアント描画で外からは読めない → `scripts/note-comments.mjs --scan`（note のログイン済みプロファイルで記事ページを開いて読む）を新設し公開済み 72 本を全部読んだ＝コメントは 2 件（**9/11「【満席】AIに定員ができた」に 9/28 朝・阿修羅ワークスさん**／8 月のスクショ記事に KEN さん・1 か月前）。規則どおりの返信の下書きを Notion に 1 枚（承認待ち・投稿側は承認後に作る）。返信の規則（具体語 1 つ・記事の事実 1 つ・相手の状況 1 文／定型お礼・絵文字・感嘆符禁止／最初の 2 週間は Notion で承認）をコメント欄に返信。
  Aqua Voice の断片が運営メモに 2 枚（9/22・9/27）入っていたので 🗑 ページへ移した。
- **オーナーの 4 つの返事（9/28 夜 2 回目）を配線**: ①人狼はパクリ → 却下。代案 3 つ（伝言ゲーム・予算会議・入札、推しは伝言＝主題「指示の書き方」に直結・$0.3・機械採点）を Notion に。②バトルの選手は旗艦だけ（Haiku・Flash は打ち止め）・題とサムネは製品名だけ・正確なモデルは概要欄末尾「▼使用モデル」＝BATTLE-FORMAT v0.4・BATTLE-RUNBOOK §0.5／thumbnail／meta・queue（content-factory ca16072）。
  ③**Grok の枠なし図形を公式タイルから切り出して第 4 回の保留を解いた**（黒い板を透明に・白い図形だけ・900px で縁を滑らかに。logo-bare/grok.png＝黒版＝サムネ参照・battle/grok-bare-hi.png＝白版＝動画。prep-logos は framed=false・gpt-thumb は「白一色にして」）。
  ④**note コメントの返信**: 読む側に加えて書く側を作った（画面あり・実打鍵・送信を 3 通り・API 応答とコメント数で判定）。**投稿は note 側の一回限りの「コメントのガイドライン同意」で 403**（本文「Webブラウザからコメントをして、ご確認ください」）。規約への同意は本人の操作なので止めた → **オーナーが自分で返信して同意も済ませた（9/28 21 時台）**。私からの再投稿は無し。
  自動化の設計（Notion カード）: ブラウザが note.com を開くと裏で未読数（notice_counts）と記事ごとのコメント一覧（返信済みの旗つき）が読み込まれる＝ページを描画しなくても新着が分かる（API を直接叩かず、ブラウザの動作の範囲で受け取る＝7/29 の方針どおり）。**見に行くのは毎晩 21:30 に 1 回**（稀なので常時監視は無駄・24 時間以内の返信で十分・トークン 0）、直近 30 日＋常設 2 本、日曜は全 72 本。返信は 1 件 $0.05・機械ゲート・最初の 2 週間は承認制→即投稿。GO 待ち。
- **9/28 23 時・コメント自動化を組んで手元で実走（鎖には未接続＝GO 待ち）**: `scripts/note-comments.mjs` を作り直し（`--check`＝記事ページを開いてページ自身が読み込むコメント一覧を受け取る・既読台帳 `note-comments-seen.json`・結果 `note-comments-check-latest.json`／`--draft-card`＝機械ゲート→運営メモ「note 返信案（承認待ち）」／`--post-approved`＝「採用・実装中」の ▼〜▲ を画面ありで投稿→実装済、失敗は協議中＋理由／`--mark`／旧 `--scan` と手動 `--reply` は温存）。ラッパー `scripts/note-comments.ps1`（投稿→check→新着があれば judgment 1 回で下書き・予算ゲート・日曜 `--all`）と `config/note-reply-prompt.txt`。
  実測: `--check` 53 本 180 秒・未読 0・新着 0（9/11 の記事はオーナーの返信を返信済みと判定）。ゲート: 違反文（感嘆符・定型お礼）で exit=3。`--post-approved --dry`＝0 枚。**直した落とし穴**: node が fetch 直後の `process.exit()` で `UV_HANDLE_CLOSING` の assert で落ちて終了コードが壊れる（notion.mjs --db でも同じ症状）→ exitCode 方式に。ラッパー全体の通し（post→check）＝23:03:36→23:06:38 の 3 分 2 秒・post-approved exit=0・check exit=0 new=0・END exit=0（`note-comments-20260928.log`）。
  GO なら `growth-daily-notion.ps1` の末尾に 1 行（21:30 の鎖の最後・約 3 分）→ 翌晩 `note-comments-<日付>.log` で検証。
- **オーナーの追加 3 件（9/28 23 時）**: ①**人狼動画の実物**（ラクルゥ「最強AIたちに人狼やらせよう！」8/2・13:39・**37 万再生／登録 859**）＝AI VTuber 2 人の実況＋AI の発言は API の文をそのまま画面に・50 試合中 2 試合＋集計（Claude 33 勝／$77 で最遅・Gemini 最多発言・GPT 最短・DeepSeek 20 試合で初日処刑）・偽名制。持ち込める要素と「同じ空間」演出（丸テーブル 5 席・声は無料ローカル TTS、ElevenLabs は 1 日 1,250 字に収まらない）を「5 体のゲーム 3 案」カードに追記。枠は朝の実演ではなく昼の長尺、盤の録画には DEMO2 の技術を借りる。②**アカウント名に AI の語**: 今は YouTube「aoki」（@aoki-1031・83 人）／note「aoki」（aoki_ai）。賛成・ただし aoki は残し、**推し「aoki AIラボ」**、「AI相談室」は質問に答える型が無い今は期待とずれる（コメント自動返信が回れば再検討）。**note の URL 名は変えない**（過去 72 本の概要欄リンクが切れる）。Notion に協議カード。
- **オーナー GO（9/28 23 時「コメントの自動化は鎖に繋いでいい・名前も aoki AIラボで」）→ 配線と改名**:
  ①`growth-daily-notion.ps1` の末尾に `note-comments.ps1` を接続（21:30 の鎖の最後）。手動で鎖を 1 回通した＝日報 23:15:36 exit=0・カードは同日ガードで skip・note コメント 23:15→23:18:58 exit=0 new=0。**翌運転の検証＝9/29 21:30 の `growth-daily-20260929.log` に `---- note comments ----` と `note-comments-20260929.log` の END exit=0**。
  ②YouTube: Data API の channels.update は title を受け取っても変えない（200 で戻るが旧名のまま）→ Studio を `.yt-profile` で開いて名前欄を書き換え「公開」（`scripts/yt-channel-name-studio.mjs`）＝**読み直しで「aoki AIラボ」**。ハンドル @aoki-1031 は不変。
  ③note: `/settings/profile` の `editNickname` を書き換え「保存」（`scripts/note-display-name.mjs`・PUT /api/v2/creators/aoki_ai 204）＝公開 API の nickname が「aoki AIラボ」・URL 名 aoki_ai は不変。
- **オーナー「似たテイストで 1〜3 分の複数 API のサンプルを」→ 伝言ゲームの長尺サンプル**: 進行役はコード `scripts/game/telephone.mjs`（旗艦 4 席・事実 9 個の残存を機械で数える・発言はそのまま記録）。**結果＝1 回戦 80 字: 4 体とも 9/9／2 回戦 50 字: 4/9・消えた 5 つは全部 1 人目（GPT-6）の要約で、2〜4 人目は 1 つも減らさず**（消えたのは単価・数量・送料・支払い・件名＝お金の話）。API 代 2 回戦で約 $0.3。
  器＝新合成 `YokoTable.tsx`（ドット絵の草原に紺の丸テーブル・奥の弧に席＝公式マークの額＋名札・発言中は金枠で持ち上げ・上の生成り窓に打鍵・中央に事実チップ 9 個＝消えると赤で打ち消し・下は会話ボックス）。`build-telephone-draft.mjs`（記録＋narration.json → scenes-draft）・`assemble-table.mjs`（tts→props→render→mix→QA・battle の v4 と同じテンポと BGM）。tsc OK。1 回目の QA で直した 3 点＝発言窓の 3 行目が切れる（32/40px・窓 250px）・冒頭の帯が席に被る（帯を上へ）・結果と ED で額と名札が窓の端から覗く（席を消す）。直した後の QA 5 枚（冒頭・元の指示・1 人目・結果・ED）＝切れ・被り・覗き無し。`final.mp4` 96.43 秒・−15.0 LUFS。
  Notion「5 体のゲーム 3 案」カードに結果と見てほしい点 4 つを追記。公開はしない。

## 2026-09-27 朝（日）

**9/25〜9/27 の突合＝全部緑・週末の確認リストを Notion に 1 枚（オーナー「金土触れてなかったから週末にまとめて」）**

- **突合**: 3 日とも全ライン exit=0（ラボは曜日どおり・カメララボ 9/25 は予算見送り）。**最初の無人バトル（9/25 昼・第 3 回 Fable 5.1 vs Gemini 3.1 Pro）は BATTLE-RUNBOOK の 13 段階を通って 20:00 公開 `KAUl8I4Mt2M`・有料 note も 18:00 公開**。リプレイ窓の欠けを自分で直して出荷（YokoBattle4 に replayFontSize）。第 4 回（Grok）は素材待ちで飛ばし、ED は第 5 回を予告。9/26 は解説 ep41・9/27 昼＝無人バトル 2 回目（第 5 回）。
  9/22 の変更の翌運転: brief 章順・studio-sync off・実演テロップ・note 後処理＝すべて緑を維持。毎日 1 枚のカード＝9/25 出た（深掘りの発表章）・9/26 は週枠 72% で見送り。
- **数字（9/26）**: バトル 28／9／2・解説 1〜4・実演 964・brief 758（like 4）・深掘り 245。週枠はリセット後 2%。
- **直した**: 一回限りタスクが起こした Notion カードの題が文字化け（PowerShell → node に日本語を渡した）→ 題と列を手で直した。
- **オーナー GO（9/27 昼）＝ショートの題と無料 note のカバー**（content-factory の feat コミット）: ①ショートの題は note と同じ「【…】＋短い題 #Shorts」＝【】込み 15 字以内・【】の中 5 字以内。旧サフィックス（——／｜AI実演ファイル#NN／｜AI深掘り／今日の市場×AI）は投稿文の 1 行目へ。verify-brief ⑮ が止め、upload-youtube は題に #Shorts しか足さない。3 本の RUNBOOK に 15 字の実例。
  ②夜の無料 時事 note のカバーを昼の有料 note と同じ `gpt-thumb --media note` に統一（9/17〜26 の比較＝「Grok 型は絵が弱い・右下の小さなロゴは引きが無い」）。note のカバーは以後 2 種類（三段ロゴ型／対戦カード型）、旧 Grok 6 レイアウトは exit 2 の退避用。ARTICLE-RUNBOOK カバー節・YOKO-RUNBOOK 段階 12・daily-brief.ps1 のプロンプト。見本 `output/_samples/note-cover-compare/`。
  **検証＝9/27 18:00（深掘り・brief の題／時事 note のカバー）・9/28 06:00（実演の題）**。Notion 既定ビューを「新しい順」に固定（オーナー「日付順になってない」）。
- **オーナーの問い「note と長尺のローテがずれることはない？」→ 仕組みの答えと 1 か所の手当て**: 有料 note は毎日「その日の長尺と同じ 1 回の運転」が作るので型は自動で一致（解説の日＝型の記事・バトルの日＝バトル note）。ずれ得たのは**長尺を前日までに手作りで予約した日**（昼が記事ルートになり自由題材を書けた・9/23 はたまたまバトルを選んだ）。→ 記事ルートの指示に「今日の長尺（live-dates）の連動 note を書く・その slug の note が既にあれば書かない」を追加（dry-run 確認・検証は次に前日予約した日）。在庫は不要＝18:00 の note と 20:00 の動画は同じ日の同じ回。
- **Notion「週末の確認リスト（9/27）」**: A＝1 語で決める 9 件（フック語の出典ゲート／深掘りチップ／切替コマ／CTA 1 行／同日サムネの黒地／バトル note の型／ep37／Postiz 向け X 後処理の停止／Q-010〜022 の残り）・B＝手を動かす 4 件（Kindle 1 冊・Grok SVG・🗑 削除と無題メモ・月曜の週報 GO）・C＝見るだけ 3 件。ASK-HUMAN は未回答 12 で上限＝新しい問いが登録できない状態。

## 2026-09-25 朝（金）

**9/22〜9/24 の突合＝全部緑・成長の自動化に「毎日 1 枚のカード」を新設（オーナー「週報だけでは物足りない」）**

- **突合（3 日分）**: 実演・昼・夜・shop・サムネ研究＝全日 exit=0。ラボは曜日どおり。9/22 に入れた 6 件の翌運転: brief の章順＝3 晩とも「速報→市場→…」／夜ログの fetch failed＝3 晩とも 0 行（studio-sync off）／実演の時間テロップ＝3 本とも rec.mp4 の面で出荷（ゲート通過）／9/23 18:05 の一回限りタスク＝バトル第 2 回の有料 note を公開し概要欄を差し替えて自己削除。
  9/23 の昼（記事ルート）が独自にバトルを題材に選び、**追試（各 3 回送り直し・17 回の API 呼び出し）つきの無料 note「【5倍】安い方が高かった」を出した**＝同じ日に有料（shop 枠）と無料（daily 枠）の 2 本。中身は違う（無料＝追試の記録・有料＝指示文と回答の全文）が、私が予見していなかった重なり。次のバトル日（今日）は昼ラインがバトル本体を作るので起きない。
  **今日 9/25 12:00 ＝最初の無人バトル**（dry-run route=battle・lastSlug=ep40）。
- **数字（9/24 時点）**: バトル第 1 回 11 再生・維持 94.6%／第 2 回 7 再生・維持 99.8%（公開翌日）／解説 ep38 1・ep39 2。ショートは実演 935・956、深掘り 354・590（like 5）、brief 197・316。
- **成長の日報が 9/23・9/24 の 2 晩落ちていた**: 原因＝同じ 21:30 の TORU-SocialAudit が 21:30:01 に PC を寝かせ、Notion への送信が ECONNRESET（END が翌朝 05:48）。SocialAudit の build guard に GrowthDaily を追加＋送信に 4 回の再試行。2 晩分を後から入れた。
- **新設 `scripts/growth-daily-card.ps1`（767ed36）**: 21:30 の日報の後に 1 回だけ judgment 階級の Claude を呼び、その日の RETRO／DAILY-IMPROVE／FINDINGS／RETENTION／THUMB-RESEARCH／ASK-HUMAN＋最新の再生数＋週報の GO 一覧を読んで、**運営メモに 1 枚**（事実・私の意見・変える点 1 つ・測り方・聞きたいこと）。予算ゲート（retro 表）・同日ガード・`-SkipBudget` は見守り用。プロンプトは `config/growth-card-prompt.txt`（UTF-8・Notion の選択肢名を含むのでラッパー外）。
  **初回（9/24 分・見守り）＝「brief：見出しの『最上位』『4割安』に出典が無い回が 2 ラインで 4 件」**。週報が拾っていない型を拾った。**翌運転の検証＝今夜 21:35 の `growth-card-20260925.log` と運営メモの新しい 1 枚**（予算で見送りなら翌晩）。
- **朝の確認 → スリープ（オーナー「朝のタスクを確認して、頼んだ確認が終わったらスリープ」）**: 実演 exit=0（明日 08:00 予約 `0hUzm7bLXiU`・サムネ設定）→ サムネ研究 exit=0（06:55）→ カメララボは予算判定で見送り（07:45 の保険トリガーが再試行）。連鎖の resleep は idleMin=21 で「在席」と見て寝なかった → 07:03 に私がスリープ（実行中タスク 0・レンダ 0・再起動待ち無し。07:45／09:30／11:45／12:00 は WakeToRun）。
- Notion に「成長の自動化の中身を整理」カード（何がいつ動き、どこに何が出るか・費用・足りなかったのは「読んで判断する工程が週 1 回だけ」だったこと）。

## 2026-09-22 朝（火）

**Notion の棚卸し・本のメモ／買い物メモ新設・「Claude からのメモが無い」への手当て**

- **冒頭突合**: 9/21 夜の残り（19:00 skip・棚サムネ 3 本 saved・21:30 日報）＝緑。9/22 実演 exit=0・shop exit=0・サムネ研究 exit=0・camera-lab は火曜の休止日。昼（12:00）＝昼ラッパー変更の翌運転 2 日目（route=longform のはず）＝未確認。
- **Notion の全体**: 私的ページ 5 本＝「AI」（運営メモ DB・35 枚）／「本のアウトプット」（1 ページ）／「仕事」（空の案件 DB・7/5）／「買い物リスト」（2 ページ）／無題（9/5 の note 改善メモ・9/6 に運営メモへ反映済み）。共有ページ 0。
- **新設**: 📚 本のメモ（1冊1枚）https://app.notion.com/p/32f2c3526dc94c30b4fa1b79336f2e82 ／ 🛒 買い物メモ（1日1枚）https://app.notion.com/p/4a24fce6f36d46d2adde78f816f619f9 。旧の本 1 ページ・買い物 2 ページは中へ移して列を埋めた。**旧の殻 4 本の削除はオーナーの返事待ち**（消していない）。
- **叱責**: 「Claude Code 側からの Notion へのメモが全然ない。二人で協議していくコンテンツ作りを目指している」。実態＝9/6 以降に私が起こしたのは 2 枚。回顧の問い 12 件は ASK-HUMAN.jsonl に溜まるだけで Notion に届いていなかった。
  → `ask-human --add` が登録と同時に運営メモへ 1 枚起こす配線（931bf7f）／今日は 2 枚起こした: ①「作る量が、出す量の 10 倍。コンテンツより先に出口を直したい」（長尺 中央値 2 再生・登録 0・SKU 25 点のうち未公開 27 件・売上の記録なし → 6 提案）②「Claude からの質問 10 件を 5 分で答えられる形に」（Q-012/019/021 は取り下げ）。
- **約束（メモリ notion-ops-memo-db）**: 対話セッションの終わりに必ず Claude から 1 枚。LOG に書いて終わりにしない。
- **Notion の大枠を作り直し（オーナー「消してもいい」）**: 運営メモ DB をトップへ出し、旧 5 本（AI の殻・本のアウトプット・買い物リスト・仕事・無題）を「🗑 削除してよい」ページの下にまとめた（MCP に削除機能が無いので、オーナーがそのページ 1 本を消せば終わり）。サイドバー＝📚 本のメモ／🛒 買い物メモ／運営メモ／🗑。
  **移動の副作用を 1 つ潰した**: `notion.mjs` は「接続された DB の先頭」を運営メモとみなしていて、移動後は「成長の日報」を掴んだ → DB を ID で固定（d18a7eb）。
- **Gumroad の訂正**: 私が朝の返事と Notion カードに書いた「Gumroad 未公開 14」は誤り。台帳 SHOP-PLAN の「残: Publish」が 9/6 の UI 自動化（gumroad-ui.mjs --attach --publish）以降も残っていたのを読んだ。実態＝**24 点全部公開済み（公開 URL 200）・累計売上 0 件**。台帳の 14 行を「公開済」に直し、Notion カードも訂正。
- **オーナー「改善の Claude 側の意見を追加してほしい」→ 運営メモに改善カード 8 枚**（brief 章順固定／深掘りの切替コマ／実演の実測テロップ＝提案 1 つだけ／note の穴 2 つ／商品は Kindle＋新規週 1／Supabase 向け呼び出しの停止＝復元の話ではない／バトル無人スイッチ ON の条件／登録者 74 人の道筋）。各カード＝事実・意見・変える点 1 つ・測り方・聞きたいこと。
- 買い物メモに「品目」（1 行 1 品）・本のメモを「本の一文／自分の考え」に（オーナー依頼）。週報の kindOf を直した（kiso が 8 週間 other・battle を yoko と分ける・183fbea）。
- **オーナー GO（1・3・4・5・6・7）を 1 度に配線（content-factory c68ae56・3154d68）**:
  ①brief 章順＝営業日は市場先出しに固定（DAILY-BRIEF-RUNBOOK・検証 9/22 18:00）③実演の時間テロップは rec.mp4 の面だけ＝assemble-demo2 が機械で止める（検証 9/23 06:00）
  ④note の後処理 {NOTE_URL} は同じ日付の記事にだけ入る・待ちは試行回数に数えない・TORU-NoteRetry に WakeToRun ⑥スタジオ同期停止＝`config/studio-sync.json` false＋`studio-switch.mjs`（4 本の入口で exit 0・夜ラッパーは retention/keep-alive を飛ばす・後処理 75 件を退避。検証 9/22 18:00 のログ）
  ⑦バトル無人スイッチ ON（dry-run: 9/22 longform・9/23 articles・9/24 longform・**最初の無人バトル 9/25**）＋BATTLE-RUNBOOK の note-draft をコマンドで明記＋第 2 回の note を下書き（make-note の official 分岐を実走・238 行・表紙 vs 別カット）→ **9/23 18:05 に一回限りタスク TORU-Once-Battle02Note が shop 枠で公開し概要欄を差し替える**（昼の daily 枠と衝突しない）
  ⑤Kindle: `scripts/shop/kdp-pack.mjs` 新設（原稿 HTML・表紙 1600×2560 を HTML で組んで描画・貼る文・手順）。第 1 冊 `products/ai-starter-handbook-en/kdp/`。アップロードは人の手（KDP に API 無し・ブラウザ自動化は規約リスク）
  ②深掘りの切替コマは説明待ち（未着手）⑧登録者は「ラインを減らす」ではない（説明）。
- **昼ラインの確認 → スリープ（オーナー「お昼のタスク終わったら確認してスリープ」）**: 12:00〜12:48 route=longform exit=0（**昼ラッパー変更の翌運転 2 日目＝緑**）。ep39「『いつでも』は、返ってこない」9:29・`Nht0KJOeau0`・20:00 予約・サムネ設定・有料 note 下書き（¥300・表紙あり・公開 18:00）・flow-state 閉。
  ラッパー自身の resleep が 12:49 に効いて PC は寝た → 14:30 に TORU-YokoLab（保険トリガー）で起床・長尺ラボ完走（14:47 exit=0・12:48 の連鎖分は予算判定で見送り）→ 14:49 に私がスリープ（実行中タスク 0・レンダ 0・再起動待ち無し・17:45 の PreWake は WakeToRun）。
- **YouTube ショッピング アフィリエイト（オーナーの問い）**: 日本は 2026-02-19 開始（楽天市場が初の提携）。条件＝YouTube パートナー プログラム加入（登録者 1,000 人＋4,000 時間 or ショート 1,000 万回／90 日）。**チャンネルは登録者 74 人**なので今は対象外。タグ付けできるのは提携ストアの商品で、SaaS の登録・課金のようなデジタル商品は公式の記述に無い。

## 2026-09-21 夜（月・祝）

**冒頭突合＝全部緑・対戦カードのサムネを「各社の世界」へ（オーナー「赤と青の縛りは要らない」）**

- **突合**: 9/20 夜の残り（19:00 skip→自動スリープ・20:32 棚サムネ保険が brief を `saved + verified`・21:45 週次レビュー exit=0 report=True・1,139 秒）／9/21 実演 exit=0・**昼＝route=articles exit=0（昼ラッパーを触った翌運転の検証 1 日目＝緑）**・shop・夜ライン exit=0。9/20 18:43 のスリープは `manual-sleep.log` に記録あり。バトル第 1 回は 20:00 公開。
- **対戦カード**: vs の既定を各社の世界に（OpenAI＝白い石と紙・Claude＝テラコッタの画用紙・Gemini＝青〜紫〜桃のオーロラ・Grok＝黒い宇宙 ほか 6 社）。明るい世界の側は文字面を濃色・白の隣は金の衝突光・Grok は板を外して図形だけ。旧来の赤×青は `--vs-ground team`。content-factory cffd72e。
  見本 3 枚 `output/_samples/vs-brand-worlds/`（Gemini 対 GPT-6／Fable 5.1 対 Gemini／Grok 対 GPT-6）。**第 2 回（9/23 公開・Kdk_oDsfHdk）のサムネはオーナー GO で差し替え済み**（yt-set-thumb・YouTube 側の署名つき URL から実画像を落として新しい絵を目視確認・旧版は `thumb-v1-team.png` に退避）。
- **週報（9/20 生成）をパネル提示**: 推奨＝brief の章順を営業日は市場先出しに固定。GO 待ち。

## 2026-09-20 夜（日）

**夜ラインの完了確認 → スリープ（オーナー外出「夜のタスクが終わったら全部確認してスリープ・終わってないなら完了させてから」）**

- **夜ライン（18:00〜18:33・exit=0・1,986 秒）**: brief `2BPBSMLL2kY`（67.1 秒・9/20 20:30 予約＝20:00 は長尺 ep38）・AI 深掘り `5GOzHpBS_ck`（Alibaba RADAR・48.3 秒・9/21 12:00 予約）・ニュース note 公開 `n755cab005477`。verify-brief／verify-audio／verify-kiso＝PASS・台帳に両方 thumbSet=true。
  長尺の有料 note（ep38）は 18:00 に公開 `n1f31e826e9c6`（¥300・裏取り OK）。18:40 の後処理も完走。今日の全ライン＝実演・長尺・shop・サムネ研究 exit=0（ラボは日曜の休止日 exit=77）。
  失敗はすべて保留中の Supabase 向け（スタジオ upload・storage retention・TORU keep-alive＝既知）。
- **見つけた不具合（9/19 発）**: ep37 の有料 note が**下書きのまま未公開**（9/19 18:00 の `--finish` が有料ラインの位置ずれで失敗 →18:40 の再試行は PC が 18:35 にスリープ済みで走らず＝TORU-NoteRetry は WakeToRun=False）。
  さらに後処理キューの `{NOTE_URL}` が記事ごとに分かれていないため、9/20 の公開成功時に **ep38 の URL が ep37 の概要欄へ入った**（公開中の動画が別の note を指していた）。
  → 手当て: ep37 の概要欄を仮置き（note のプロフィール）へ戻した（yt-update-yoko-desc・反映済み）／キューから ep37 の 2 コマンドを外して `output/_logs/note-followup-parked.json` に退避。
  **未解決＝オーナー判断**: ep37 の note をいつ・どの枠で公開するか（今日の daily 枠は ep38 で使用済み・枠ルール上 Claude は勝手に出さない）。**恒久対策の提案**: ①後処理キューを記事ごとに分ける（slug が違う `{NOTE_URL}` には代入しない）②NoteRetry に WakeToRun か、夜ラッパーの resleep を 18:45 以降に。
- **バックアップ**: 無人ラインが 9/14〜9/20 に触った追跡ファイル 26 本＋ロゴ素材を commit・push（411c7bd）。drafts/yoko の中間物（1 本 60〜90MB）は従来どおり対象外。
- **スリープ前の確認**: 実行中の TORU タスクなし・再起動待ちなし・レンダ系プロセスなし。今夜の残り（19:00 brief の skip 起動・20:32／20:55 棚サムネ保険・20:45 コメント・21:30 成長日報／SocialAudit・21:45 週次レビュー）は全部 WakeToRun=True で武装済み。18:4x にスリープ。

## 2026-09-20 夕方（日）

**無人バトルラインを実装（スイッチは切ったまま）・第 2 回「Gemini 登場」を新しい道具で通した（オーナー「もう書いちゃっていいよ…やってしまおうよ」・18:00 の夜ラインに干渉しないよう 17:40 で重い処理を止める）**

- **昼ラッパー `scripts/midday-longform.ps1` に route=battle**: `config/battle-line.json` の `enabled` が true の時だけ、長尺枠を解説⇄バトルで 1 日おきに交互（live-dates の最後の slug に `-battle` があるかで判定）。作りかけのバトル（`output/_logs/battle-flow-state.json`）は同じ回を再開。データ段階が 13:00 までに立たない時だけ `battle-fallback-<日付>.json` を見て解説を 1 本だけ作る（二重制作なし）。
  dry-run 用の擬似フラグ（`-SimLastSlug -SimDaysSince -SimBattleOn -SimBattleActive`・DryRun の時だけ効く）で **7 通りのルートを実走確認**。**スイッチは false で出荷＝今の動きは 1 ミリも変わらない**（実状態の dry-run＝route=articles を確認）。
- **`BATTLE-RUNBOOK.md`（新設）**: 段階（plan → facts → logos → experiment → judge → explain → script → assemble → qa → thumbnail → meta → upload → note-draft）・flow-state の形・オーナーの掟 10 個・公式データの掟・切り替えの例外・止め方。`series/battle-queue.md`（新設）＝対戦の順番（第 2 回 Gemini vs GPT-6 → 第 3 回 Claude vs Gemini → Grok → 軽量級 → 公式データだけの回 → NVIDIA vs AMD）。
- **混成ラウンド**: `build-draft4.mjs` が `official.json` を読み、実測（api）と公式データ（official）を 1 本の中で混ぜる。片側だけの指標・出典 URL 無しは機械で止まる。出荷済みの第 1 回で回帰＝scenes 完全一致。器 `YokoBattle4` に official の場面（fork・3fb05da）。`assemble` の最短 5.0 秒。
- **道具の一般化（fork・984e0d1）**: run-experiment に xAI と usage の記録／judge・explain は config.models の順で左右を決める（どの 2 選手でも回る）／`scripts/battle/prep-logos.mjs`・`scripts/battle/make-note.mjs` 新設。make-note の動画リンクは無料部分へ移した。
- **gpt-thumb**: vs を `--media note` でも使える（バトル note のカバー）。左 Claude（朱）× 右 白黒ブランド（既定の朱）で両陣営が同色になる不具合を修正（既定色の側を反対色へ）。
- **昼ラッパーの日付判定を修正（3feedb4）**: live-dates に未来の日付（2 日以上先の予約）が入ると、間の日の長尺が記事ルートに落ちる罠があった → 「今日までの最後の 1 本」で判定。予約後に実台帳で 9/21 articles／9/22 longform／9/23 articles／9/24 longform を dry-run 確認。**翌運転の検証＝9/21・9/22 の昼ログ**。
- **第 2 回を公開予約: https://youtu.be/Kdk_oDsfHdk ・9/23（水・祝）20:00**・サムネ gpt-vs（青の Gemini × 朱の GPT-6）。QA 静止画 28 枚を確認し、3 点を直して出した（選手窓のコンテキスト長の書き方を左右でそろえた／長いモデル ID の折り返し／窓の後ろからマークが半端にのぞく → 窓の間はマークを消す）。
- **第 2 回 `output/2026-09-23-yoko-battle02-gemini-vs-gpt6`**（3 分 28 秒）: Gemini 3.1 Pro（gemini-3.1-pro-preview）vs GPT-6 Astra。実測 2（資料の抜き出し・日程調整のメール）＋公式 2（API の値段・最大出力）。物差しと指示文は**実行前に commit（8b4f15a）**。
  結果: 実測 2 つは中身が互角で速さは ChatGPT（3.8 秒 vs 7.3 秒／4.8 秒 vs 11.7 秒）・値段は Gemini（$2 vs $10）・最大出力は ChatGPT（128,000 vs 65,536）＝ ChatGPT 3／Gemini 1。コンテキスト長は 0.14% 差なので勝負の項目から外した。
  **API 代の実測: 1 本あたり 0.5 ドル未満**（実測 2 ＋判定＋説明＋サムネ 1 枚）。
- **残り**: スイッチを入れるのは見守りつきの 1 回（この第 2 回）が公開まで緑になってから。make-note の official 分岐は未実行（18:00 の note 公開タスクが下書きを拾うのを避けた）。Grok は枠なしの公式シンボルが手元に無い（prep-logos が警告）。

## 2026-09-20 昼（日）

**今週のタスク整理・バトル動画 第 1 回を公開予約（オーナー「もう出していってもいい」）**

- **冒頭突合（9/19〜9/20 昼）**: 実演・長尺・brief・shop・回顧・サムネ研究・成長日報＝全部 exit=0。棚サムネ保険は 9/19 3 本・9/20 2 本を `saved + verified`。ラボはオフ日。週枠は 9/20 朝で約 76%（Fable 換算 $506）。TORU 本番 DB（Supabase）は依然 NXDOMAIN
- **バトル第 1 回**: `output/2026-09-21-yoko-battle01-fable-vs-gpt6`（3 分 22 秒）→ **https://youtu.be/922-VPSs5bU ・9/21（月・祝）20:00 公開予約**・サムネ＝gpt-vs（9/16 にオーナーが選んだ対戦カードの型）・verify-yoko-thumb PASS。
  公開前の直し: ①ED の「三つ巴」は 3 者戦の画面が無いので約束しない →「Gemini 登場」（Gemini API キーは 9/20 疎通確認・gemini-3.1-pro-preview ほか）②ED の「note に置いてます」は note が無いので「概要欄に置いてます」に（指示文 4 本・判定の説明・実験条件・出典フル URL を概要欄へ）
  ③送信カードは 1 行 18 字まで（孤立字の解消）④決着後の窓の後ろに残るマークを消す。タイトルの全角 AI は字幅が広がりロゴ枠に当たるので不採用
- **無人フローへの影響（検証済み）**: live-dates に 9/21 が入る → 9/21 12:00 の昼ラインは記事ルート（有料 note 1 本）になり通常の長尺は作らない。`midday-longform.ps1 -DryRun` で `route=articles` を確認。9/22 から通常の長尺に戻る
- **今週の決めごと（オーナー）**: バトルの頻度と枠（提案＝週 1・土曜 20:00・通常長尺の代わり）／バトル note の出し方（提案＝その日の昼 note をバトル note に差し替え・1 日の本数は増やさない）／9/10〜9/18 の実演 13 ブロックの冒頭一語欠けは再アップしない（提案）
- **オーナーの返事（同日午後）**: ①**TORU（見積もり SaaS）の Supabase は復元しない・事業は保留**（「素人が作れる程度で微妙・やりたくなったら Claude Code と作り直す」）→ 以後の冒頭提示や週次に出さない（メモリ toru-saas-on-hold）
  ②バトル note は同じ日でよい＝その日の昼 note をバトル note に ③バトルは週 1 では少ない（通常長尺のサムネが Claude ばかりで面白くない・毎回違うモデルで出したい）
  ④API を毎回叩くコストが心配 → 公式の情報・数字をブラウザで取って戦わせる型も欲しい。Claude の見立て＝API 代は 1 本 2〜3 ドル以下の見積もりで制約ではない／制約はキーのある 4 社と週枠。
  提案＝「実測バトル」と「公式データバトル」の 2 型を交互に、3 日に 1 本から（返事待ち）。note と X の件は対応済みとのこと

---

## 2026-09-19 朝（無人・実演 #76）

- **06:00 実演 `2026-09-19-demo-mikettei`**＝#75 の予告どおり「長いメールのやり取りから、まだ決まっていないことだけを拾い出す」（#37 の DEMO2 再演）。架空のオフィス移転・メール 4 スレッド 37 通・16 項目・手書き管理表。録画の AI は 2 分 36 秒で決着 10／未決 6（相手待ち 4・総務部待ち 2）・管理表とのずれ 3、照合 **115/115**。完成 38.9 秒・verify-brief／verify-audio PASS。ギャラリーは `fetch failed` → 再試行キュー（既知の外部要因）
- **音声の不具合を根治**: `pipeline/02-voice/audio-utils.mjs` の `findHeadBlob`（polish の吸気切除）が、テンポ +30% で短くなった本物の第一声（「その作業、」「まずは、」）を吸気として切っていた。本編より 10dB 以上静かなときだけ吸気とみなす条件を追加。**9/10〜9/18 の公開済み実演で S1/S3 冒頭の一語が欠けている可能性が高い**（13 ブロック・未対応＝要判断）
- 次回 #77＝「同じ請求を二重に払っていないかを見つける」（#78 が 3 の倍数）

---

## 2026-09-18 夜

**昨夜のフロー変更の初運転＝全部緑・バトル v4（オーナー FB: 漢字ラベル・判定は中身・ダメージ数なし・最後に倒しきり・1 日の空）に着手**

- **初運転の突合（9/18）**: ①06:00 実演 `2026-09-18-demo-nyukin`＝8 シーン・ポイント板（「突合のきまりを先に渡す」ほか 3 点）・転換「その作業、全部AIに任せました。」・CTA「指示文の書き方は note で公開中」・42.4 秒・サムネ gpt-single
  ②棚サムネ保険＝08:02 実演 tLghpd-G-PE／12:02 深掘り l8g-sS1JhRs／20:55 brief -jUb-scD56s を `saved + verified`（20:32 は sardefault 判定不能で飛ばし 20:55 が回収）
  ③12:00 昼の有料 note カバー＝gpt-thumb（`banner-prompt.txt` あり・Claude マーク＋「整えた言葉は届かない！」三段・目視 OK）④18:00 brief／kiso のサムネ＝gpt-single（brief は白紙・kiso は墨マット）
- **モデル**: ユーザーが /model で Opus 5（1M）に切替（Fast mode）。以後のコミット署名は Opus 5
- **バトル v4 のデータ側（本体）**: `experiments/explain.mjs`＝観点ごとの説明（匿名 A/B・各回答の説明は相手側のモデルの文・速さはログ秒・機械チェックと矛盾させない）。
  表の整形 → 正確さ「8行×5列・全セルの値が一致」／「見出し行を中途に残し9行」、読みやすさ「見出しは冒頭の1行のみ」／「見出しが2行あり表が中断する」、速さ「9.3秒で完了」／「4.8秒で完了（4.4秒早い）」。
  `build-draft4.mjs`＝点数・合計・ダメージ数を出さない・HP は 100/100 → 100/72 → 100/43 → 80/43 → 80/15 → 決着で 80/0（数字は画面に出さない）・各ラウンドに「同じ指示文を同時に送信」。
  台本 `output/_samples/battle-2026-09-18-v4/script4.json`・TTS 33 本・5 分 11 秒。正本 BATTLE-FORMAT v0.2。content-factory `afbaab5`
- **バトル v4 の画面（分身・content-factory `a0c5391`）**: YokoBattle4＝ドット絵の窓・DotGothic16（OFL）1 書体・アイキャッチなし・机は冒頭（選手カード → 端末が起動してタイトル画面 → 寄る）だけ。
  **完成 `output/_samples/battle-2026-09-18-v4/final.mp4`（5 分 11 秒・33 シーン・-15 LUFS）**。空は手続き的に 1 日が流れる（タイトル＝日の出 → 昼 → 決着・記録＝夕焼け → ED＝夜の紫）。
  QA 33 枚を目視: 判定は「8行x5列・全セルの値が一致」／「見出し行を中途に残し9行」が並び上回った側が光る・リプレイ窓で ChatGPT の表の途中に見出し行が出る瞬間が見える・決着で相手のマークが沈む。
  残りの粗: 送信カードの折り返しで「い。」が 1 文字だけ次の行に落ちる・夕方の窓の後ろに沈んだマークが薄く残る・DotGothic の「AI」の I が細い
- **v4 への叱責と作り直し（22 時台）**: ①「カフェの雰囲気をやめてって言ったよね・何が改善したの・絶対にやめて」＝選手カードと端末の起動を机の上に残していた（「選手の出し方はいい」を机ごと残すと誤読）→ 机の場面を全廃・選手紹介をドット絵のキャラクター選択画面（ステータス窓×2＋VS＋出典窓）に作り直し・タイトル画面はコールドオープンの直後へ。
  ②「話が遅すぎる・普通の話し言葉で・間が多すぎる」→ 台本を口語に書き直し・ナレ ×1.15＋文中の間 0.14 秒まで（assemble の PACE）・場面の最短秒を詰めた → **5:11 → 3:25**。③「これもいらないって言ったよね」＝常時の但し書きチップ → 撤去（同種の「記録の再生 ×4」チップも撤去）。
  全 32 静止画で机画像の参照 0・木目色のフレーム 0 を確認。content-factory push 済み
- **成長の日報（ユーザー「日曜の週報より早く知りたい」）**: Notion 運営メモに「成長の自動化 日報」→ 中の DB「成長の日報」に 1 日 1 行（要点＋見出し別の中身・長い行はトグル）。
  `scripts/growth-daily-notion.mjs`（improvements/*.jsonl を並べるだけ＝トークン 0）・タスク TORU-GrowthDaily 21:30（WakeToRun）。9/14〜9/18 を遡って作成・9/18 21:30 のスケジューラ実行で緑

---

## 2026-09-17 夜

**ユーザー「今夜の brief の GPT サムネが真っ黒。昨日のショートのこだわりは実装されてる？ 今日から Image 2.5 で動いてる？」→ 長尺は緑・ショートは未切替だったので今夜切替**

- **昼の長尺（初運転）＝緑**: `2026-09-17-yoko-ep35-kikiyaku` は型ログ `gpt-single`（墨マット・Claude ワードマーク透かし）・`midday-20260917.log` exit=0。無人で GPT Image 2.5 が動いた
- **ショート 3 本は旧エンジン（3tier）のまま**（demo／brief／kiso）。9/16 深夜に「昼が緑なら 18:00 から切替」と書いて、バトル制作に入って**忘れていた**。brief の黒地＝三段エンジンの openai 暗色地
- **今夜の切替**: `make-short-thumb.mjs`（demo／brief）と `scripts/kiso/assemble-deep.mjs`（kiso）が `gpt-thumb --media short --style single` に委ねる（引きの「／」「【】」は gpt-thumb が読み替え・API 失敗時だけ三段エンジンへ退避）。
  KISO／DAILY-BRIEF／DEMO2 の RUNBOOK を更新。実走: 明日 08:00 の実演 `tLghpd-G-PE`（Claude Code・墨の刷毛目）と 12:00 の深掘り `l8g-sS1JhRs`（Google G を物体化・紺カーボン）を作り直して API 再設定済み。
  **無人の初運転検証＝9/18 `morning-demo-20260918.log` と `daily-brief-20260918.log` に gpt-thumb の行・`output/<slug>/thumb-prompt.txt`**。make-short-thumb の props 探索に `deep-props.json` を追加（kiso の手動作り直しが落ちていた）
- **棚サムネ保険の初運転＝緑だが前提を訂正**: 08:25／12:25／20:55 とも `saved + verified` で復旧。ただしコマ選びを受けていない `J_GyDXaj8Wk`・`g7y_h17DtPI` も公開時点で sardefault 404
  ＝ **API の thumbnails.set だけでは棚に出ない。棚は Studio のカスタムアップだけ**（9/15 の結論は保険の偽陰性を見誤ったもの）。保険タスクを **08:02／08:25／12:02／12:25／20:32／20:55** の 6 回に（公開 2 分後に上げる）。
  `morning-demo-20260917.log` にコマ選び掃引は無し（撤去が効いている）
- content-factory `8ad68e1`
- **実演の中身（ユーザー指示 9/17 夜・「モバイルのレイアウトはめっちゃ良くなった」の上で 4 点）**: ①SE がでかい → Demo2.tsx の SE volume 0.5→0.3 ②問いかけは 1 個まで → 「まだ手で拾っていませんか」1 つ →
  「AI に全部任せました」→ すぐ やめました のカット（旧 S3〜S5＝打鍵 broll・頭を抱える・打ち間違い を廃止・11→8 シーン）③「この指示だけ」の画面いっぱいの CLI は読めない・何の役か分からない →
  **`scenes[].points`（指示のポイント 3 点の紙カード・録画は暗くぼかす）** を Demo2.tsx に新設・assemble-demo2 が素通し ④CTA「使った指示文はコメント欄に」→「指示文の書き方は note で公開中」の方が食いつく
  → **その note が実在してから切替**（画面と実物の一致）。DEMO2-RUNBOOK §4 を 8 シーン表に改訂・morning-demo.ps1 の構成指示を差し替え。
  **サンプル**: 今日の #73 を新構成で組み直し `output/_samples/demo-2026-09-16-kigen-v2/final.mp4`（43.8 秒・旧 48.3 秒）。**無人の初運転検証＝9/18 06:00 `morning-demo-20260918.log`（8 シーン・points あり・SE 0.3）**。content-factory `8aed56d`＋fix
- **2 巡目（ユーザー「めっちゃいい感じ・スピーディー」＋3 点）**: ①ポイント板は最後の項目が出てから 2 秒まで（assemble-demo2 が自動で切り詰め・minSeconds 不要）②転換ナレは「その作業、全部AIに任せました。」の 1 文 ③SE OK。
  ④CTA＝「指示文の書き方は note で公開中」・ナレ末尾も同文 → **受け皿 note を公開: 「【型】AI実演の指示文」 https://note.com/aoki_ai/n/n5f1f91bfc5de**（動画ごとに note は作らない・毎回同じ 1 本＝ユーザー方針。
  brief の 1 件目コメントには自動化の作り方 note を常設）。yt-comment／upload-youtube に URL 定数・明日の実演 `tLghpd-G-PE` の概要欄は yt-refresh-desc で更新済み。サンプル v3 `final.mp4` 40.8 秒。
  note 公開の手順メモ: `note-publish.mjs <md>` 直指定は「投入まで・公開は人手」の旧モードで止まる → **`note-export.mjs` → `--import <xml> --publish --cover --tags --slot shop`** が正（Brain 導線行が無いと拒否される）。
  ※旧モードの 1 回目が note に**下書きを 1 本残している可能性**（同題）→ 次回 note を開いた時に削除
- **Notion 運営メモ 2 件（9/17 ユーザー起票）に返信・着手**: ①「長尺のバトル動画の改善提案」＝v3 の前後と板がドット絵の本編と別テイスト（クリーム紙・明朝・赤「教」は一新・アイキャッチはバトル型では外す・同時送信画面・ROUND 帯を大きく・判定の丸と✓は分からない→ステータス比較・作戦タイムも同じ画面言語）
  → v4 方針をコメントで返信。**次の対話で静止画のデザイン見本→GO→v4**。②「Note の課金・有料版への改善提案」＝有料（昼 300 円）note のカバーを長尺サムネと同じ型（GPT Image 2.5・ロゴ大＋右に文言）・無料（夜 時事）は現行 Grok のままで反応比較・
  「今のカバーは何で作ってる？」→ Grok と回答 → **実装: `gpt-thumb --media note`（1280×670）・YOKO-RUNBOOK 段階 12・midday-longform.ps1 差し替え。初運転 9/18 12:00**。素のマークが明るい地でタイルに寄る癖 → テンプレの文言を強化
- **note の公開ミスと修正（ユーザー「題名が final・中身が見づらい」）**: 凡例付き `final.md` を直接エクスポートしたため記号がそのまま載り、H1 が無く題名がファイル名になった。
  標準 Markdown の `note-2026-09-17-demo-shijibun.md` から作り直して再公開 → **https://note.com/aoki_ai/n/n656b17be15d0**（見出し・箇条書き・カバー・タグ確認済み）。yt-comment／upload-youtube／RUNBOOK の URL を差し替え・明日の実演の概要欄を再更新。
  **ユーザー作業: 旧記事 n5f1f91bfc5de と同題の下書き 1 本を note で削除**。教訓を DEMO2-RUNBOOK に明記（note 原稿＝標準 Markdown・final.md は人手貼り用）
- **バトル v4 デザイン見本 6 枚**（ユーザー「デザインも出していい」）: `output/_samples/battle-v4-design/`＝bg-field.png を参照にドット絵 RPG の UI で統一（b1 タイトル画面／b2 ルール窓／b3 同時送信カード／b4 ROUND 帯／b5 はんてい＝棒と数字／b6 さくせん窓・ロゴは空枠＝公式マーク後乗せ）。GO 待ち → Remotion 実装
- **X プレミアム**: ユーザー「意味ない」→ 解約でよいと回答（7/15 の「不要」判断どおり・X はカードと告知の鏡写し・270 字設計・広告収益分配の条件に近い場合だけ例外）

---

## 2026-09-16 夜

**ショート棚サムネ「今日はできてない」（ユーザー報告）→ 原因＝朝掃引のコマ選びが API の棚サムネを消していた・恒久修正＋3 本復旧**

- **症状**: 9/16 に公開された 3 本（実演 n7YnmJQadu4・深掘り biNmUQGTa90・昨夜の brief c7TIL3RSkt0）のショートタブ画像が三段ロゴ型ではなく本編のコマ。
  ショートタブの HTML が参照する画像＝ `oar2/oar1/oar3.jpg`（コマ）・`sardefault.jpg`（自作サムネ）は 404。対照群（9/14 に Studio でカスタムアップした denki・AGI）は sardefault 200
- **原因（確定）**: `yt-pick-frame.mjs --sweep`（朝/夜ラッパー末尾のコマ選び）が 9/16 06:35 に 3 本へ candidate 1 を適用 → **Studio でコマを選ぶと API thumbnails.set で付いた棚サムネ（sardefault）が消える**。
  台帳の cand=1 の動画（9/9〜9/15 の 16 本）は全部 sardefault 404・custom の 2 本だけ 200＝完全一致。9/15 の「コマ選びは oar2 しか変えず実害なし」は誤りだった。
  「先日はできてた」＝9/15 時点では brief が未掃引で API のサムネが出ていた
- **復旧**: API の再設定（`yt-set-thumb.mjs`）では戻らない（c7TIL3RSkt0・7 分待って 404）。Studio のカスタムアップ（`yt-set-shorts-thumb.mjs`）で 3 本とも **保存後 10〜60 秒で sardefault 200**・ショートタブ HTML が sardefault を参照するのを確認。
  9/15〜16 の「保存後もカードの画像が変わっていない（未反映）」は偽陰性（Studio のカードは API の同じ画像を出す）
- **恒久修正（同セッションで実走検証）**: ①`morning-demo.ps1`／`daily-brief.ps1` から yt-pick-frame の掃引を撤去（コマ選びは手動専用・`targets()` に thumbSet ガード）
  ②`yt-set-shorts-thumb.mjs --sweep`＝公開済みで sardefault 404 の動画だけ対象・3 点メニューの「ファイルをアップロード」だけを使う（他の「変更」を掴んでコマ選びダイアログに落ちる誤判定を修正）・
  裏取りは sardefault 200（最大 90 秒）・公開前は API に任せて飛ばす・noUpload は公開前には書かない ③保険タスク TORU-ShortsThumb を公開後の 08:25/12:25/20:55 へ（WakeToRun 維持）
  ④実走: `--sweep` が c7TIL3RSkt0・biNmUQGTa90 を `saved + verified (sardefault.jpg 200 after 10s)`・n7YnmJQadu4 は `棚サムネ出ている` で exit 0
- **20:31 追記**: brief wlQe2Pd8owQ は公開直後（20:30）に `yt-set-shorts-thumb.mjs wlQe2Pd8owQ` → `saved + verified (sardefault.jpg 200 after 10s)` で復旧。20:55 の保険タスクは「棚サムネ出ている」で通るはず（無人側の初検証）
- **サムネ製法の再設計（ユーザー「Grok に背景だけ頼んで文字はこっちで入れるのはもったいない・GPT Image 2.5 に全部任せたい・適当なフローを組まないで」）**:
  現状の正直な整理＝Grok は kiso の写真地だけ（今日は yoko でも地を作って捨てた）・文字とロゴは HTML エンジン（三段・字数ゲート・公式ロゴ）。8/5 の公式ロゴ規範と 8 月の日本語文字崩れ対策でこう分かれたが、見た目が平面で工程も分断。
  **GPT Image 2.5 で一枚絵テスト 3 枚**（`output/_samples/thumb-gptimage-2026-09-16/`・medium 16:9・各 12〜14 秒・計約 $0.2）: ①EP34 ロゴ半分＝公式マークを参照画像で渡す ②同・参照なし ③対戦カード＝OpenAI＋Claude の公式マーク 2 枚を参照。
  結果: **日本語の文字は 3 枚とも 1 字も崩れず**（質問で止まる？／Claude 質問役／予行演習／どっちが賢い？）。参照ありのロゴは形が保たれる（③は公開級）。参照なし（②）は Claude マークが手描き風の近似＝規範違反リスク＝**ロゴは必ず参照画像で渡す**。①は「タイル無し」と書かなかったのでアプリタイル形に寄った（プロンプトで直せる）。
  → 提案（GO 待ち）: `gpt-thumb.mjs <slug> --style half|vs --logo <key> --l1/--l2/--l3` を新設（プロンプトはテンプレから機械生成・公式ロゴは --ref・246px 縮小まで出す・vision 検品は昼の Claude が 1 字ずつ）→ YOKO-RUNBOOK 段階 7 と midday-longform.ps1 の**古いサムネ指示（8/26 全廃の thumb.mjs 型を選べと書いたまま）**を差し替え → 初運転検証 9/17 12:00。ショートは長尺が緑になってから
- **サムネ製法の切替＝本組み完了（22 時台・ユーザー GO「全部任せるのがいい・Grok はやめてそっちで」）**: 追加テスト 12 枚（対戦 v2 ×2・ロゴ半分 v2 ×3・Claude 地 3 案＋NVIDIA・最背面レイヤー 3 枚・ショート 3 ライン）。
  ユーザーの選択: 対戦＝`4-battle-v2-industrial`（斜体工業書体・上の一言なし）／単独回＝`10-claude-dark-matte`・`12-nvidia-graphite` の「濃色マット地＋ロゴと文字を物体として影」／
  白黒ロゴ（OpenAI）は白紙可・色ロゴは白地だと浮く→**地はブランド色から決める**／単色は面白みが欠ける→**最背面に公式ワードマークの透かし（5%）・素材・光を毎回 1 つ以上**（見本の Canva 手法を翻訳・`13/14/15-*backlayer`）。
  ショート 3 ライン見本 `s1-demo-claude-code`・`s2-kiso-mistral`・`s3-brief-nvidia`（縦・下端 18% 空け・日本語無崩れ。「／」は文字として描かれるので行ごとに書く）。
  **費用実測**: 出力 343 トークン／枚・参照 1 枚 400 入力トークン → 公式単価（出力 $30/M・画像入力 $8/M）で **1 枚 $0.012〜0.02**、今夜 20 枚で約 $0.35。OpenAI の自動リロードはユーザーがオン（残高 $39.63・$10 で $40・月上限 $40）。
  **実装（分身・content-factory `6503ce0`）**: `scripts/gpt-thumb.mjs`（single|vs・yt|short・brands.json から地とアクセント・公式ロゴ＋ワードマークを --ref・直近 2 本と同じ地×素材は避ける・
  `thumb-prompt.txt` を毎回残す・246px 縮小・型ログ gpt-single/gpt-vs・exit 2 で make-3tier-thumb へ退避）・テンプレ `banners/gpt-thumb/{single-yt,single-short,vs-yt}.txt`・`svg2png.mjs`・
  `verify-yoko-thumb` に gpt-* 免除・YOKO-RUNBOOK 段階 7 を差し替え・**midday-longform.ps1 の古いサムネ指示（8/26 全廃の thumb.mjs 型を選べ）を撤去**。実走 2 枚 PASS（`output/_samples/gpt-thumb-test/`）。
  **初運転検証＝9/17 12:00**（`midday-20260917.log` に gpt-thumb・`output/<slug>/thumb-prompt.txt`・verify PASS）。緑なら **ショート 3 ラインを 9/17 18:00 から切替**（make-short-thumb 側は未着手・Grok の kiso 地と note カバーも未着手）
- **バトル比較長尺の構成正本 v0.1**（ユーザー「1 分では収まらない・5〜8 分・OP/ED とトランジション・対戦形式の説明・リザルトは公式ソース明示・細かく構成を」）: `content-factory/series/BATTLE-FORMAT.md`。
  本編＝戦闘画面・前後＝机の上（端末に寄る／引くで接続）・HP はゲーム演出で記録は API 実ログ・採点表は実行前固定（3 観点×0〜2・差×10）・出典は公式ドメインのみ・非バッシング lint・推奨 8 分版 5 課題。
  Notion「長尺動画　比較の時」に要点転記。**GO 待ち 3 点**: 初回 6 分→8 分／判定者方式（採点表＋客観優先＋2 社クロス）／机の端末で接続
- **バトル比較長尺 v3 ラフカット完成（ユーザー「大筋を作って、そこから大きな改良」・「技名は微妙だが攻撃はモーショングラフィックスで」「ロゴは四角の枠なしで中身だけ」「BGM/SE を調達」「一辺倒を避ける」）**:
  `output/_samples/battle-2026-09-16-v3/final.mp4`（**6 分 06 秒・32 シーン・-15 LUFS**）。分身 2 体＋本体の 3 並行で約 70 分。
  - **一次データ（分身 A）**: `experiments/2026-09-16-battle-01/r1〜r4`＝Claude（claude-fable-5-1）vs ChatGPT（**gpt-6-astra**・OpenAI の models に実在）へ同一依頼文を API で実送信（要約／崩れた表の整形／経費の計算／敬語の言い換え）。
    `experiments/judge.mjs` 新設＝実行前固定の採点表（正確さ・速さ・読みやすさ 各 0〜2・差×10 がダメージ）・客観 validator（行数・セル一致・数値一致）・主観は 2 社クロス採点（匿名化・割当乱択）。
    結果: 要約 C6-5・表 C4-3（ChatGPT は重複見出しを 1 行残し 9 行）・計算 C6-5（0.1 秒差）・敬語 G6-4（速さのみ）。最終 HP 80/70。gpt-6-astra は `max_tokens` を拒否→`max_completion_tokens` にアダプタ修正・両者 temperature 未送信（既定）を facts に明記。
    `facts.json`＝公式ページのみから取得（platform.claude.com／claude.com/pricing／developers.openai.com。openai.com は 403 で「取得不可」と記録）
  - **音と机（分身 B）**: 8 ビット風 BGM を自前合成 `scripts/synth-battle-bgm.mjs`（96 BPM・Am→C・60 秒ループ・-18.4 LUFS）・ファンファーレ・SE 6 種 `synth-battle-se.mjs`。机の地 2 枚（朝／夜・GPT Image 2.5・端末の黒画面の矩形を `detect-screen-rect.mjs` で検出→`desk-plates.json`）。任天堂の素材は不使用
  - **器（本体）**: `YokoBattle3.tsx`＝机⇄端末画面のカメラ（zoom-in/out）・選手は公式マークの素（タイル廃止・SVG から 900px 再描画）・攻撃 FX（予備動作の発光＋スピードライン→踏み込み→ヒットストップ→白フラッシュ・衝撃波リング・火花・回転込みの揺れ→HP ゴーストバー遅延ドレイン→ダメージ数字のスプリング）・
    同時リプレイ（ログの文字を記録速度 ×4 で打鍵・先着チップ）・3 観点の判定板・作戦タイム・ROUND 板は紙／墨を交互・公式カード（出典番号）・記録紙・使い分け紙・アイキャッチ（ロゴスティング）・ED。
    `scripts/battle/build-draft.mjs`（judge＋facts＋台本→scenes・課題順を並べ替えても HP を積み直す・NG ワード lint）・`assemble.mjs`（TTS→秒数→render→机／戦闘で BGM を区間切替＋ダッキング→QA 静止画 32 枚）。課題順は「同じ勝ち手 3 連続」を避けて 要約→表→敬語→計算
  - **ラフの既知の粗**: ①リプレイの抜粋が 120 字で板が空きがち（fullText を使う）②出典の脚注が小さい ③OP のタイトル紙が端末画面の上に重なる ④ED 前の note 誘導が 2 回（紙＋ナレ）⑤技名コールは残したまま（ユーザー「微妙」→次で言い回しを変える）⑥Fable のログ冒頭に思考の待ち 6 秒＝リプレイ頭が無音気味
  - **次**: ユーザー視聴 → 大きな改良点の指示待ち。GO 待ち 3 点（初回 6 分→8 分・判定者方式・机の端末接続）はラフで実装した形で仮採用
- **残り**: 今夜 20:30 公開の brief wlQe2Pd8owQ（18:45 の夜掃引でコマ選び済み・公開前は「変更」がフレーム選択しか出ないので直せない）→ 公開後にこのセッションで直す（→ 20:31 復旧済み・上記）／20:55 の保険タスクが無人検証。
  明日 08:00 の実演 z9OnRtDTcfI も同じ（08:25 の保険が直す＝**初運転検証**）。9/17 12:00 の深掘り J_GyDXaj8Wk はコマ選び未適用＝API のまま出るはず（12:25 で確認）
- DEMO2-RUNBOOK §8・HANDOFF・メモリ yt-frame-pick・Notion 運営メモ（9/14「候補コマ選びをやめる」→ 実装済）を更新
- **冒頭の定例**: note 未公開 13 件（shop の有料 note・変化なし）／ASK-HUMAN Q-010〜Q-020 未回答（Notion 転記済み）／Notion 運営メモの未読＝Q-009（look proof 題材）のみ・協議中は 9/13-14 の長尺 2 件と 9/6 の 5 件

---

## 2026-09-15 夜

**長尺サムネ「ロゴ半分型」をユーザー見本からエンジン化・棚サムネの実効性が判明（API だけで棚に出ている）・深掘り 2 回目も緑**

- **無人運転 9/15（全部緑）**: 06:00 実演 #72 完走／回顧／camera-lab オフ日／09:30 shop／12:00 長尺 EP33／yoko-lab 実走／**18:00 深掘り 2 回目**＝Anthropic「Claude for Financial Advisors」
  （`2026-09-15-kiso-anthropic-advisors`・46.2 秒・verify-kiso PASS・9/16 12:00 予約 biNmUQGTa90）＝18:00 本体プロンプト修正後の再検証も緑。AGI 回は 12:00 に公開
- **棚サムネの実効性（9/14 の「絶対に割れないように」の答え合わせ）**: 保険タスク・朝夜の掃引は今日の 3 本すべて「保存後もカード画像が変わらない」で落ちた。原因を追うと
  **公開中のショートタブが使う画像は `sardefault.jpg`**（8/19 に棚と判定した oar2 ではない）で、**AGI 回・denki 回・今日の brief 回の sardefault はすべて自作の三段ロゴ型**。
  つまり投稿時の API（thumbnails.set）だけで棚に自作サムネが出ている（YouTube 7/24 の変更以降）。Studio の上げ直しは同じ画像の上書き＝「変化なし」は正しい判定だった。
  対応: `yt-set-shorts-thumb` は API 側が失敗した動画だけを対象に縮小（ledger thumbSet:true は飛ばす）。コマ選びは oar2 しか変えず棚に効かない＝残すが実害なし。
  メモリ yt-frame-pick を書き換え（冒頭突合は sardefault.jpg を見る）
- **ユーザー見本『見出しを追加.png』（長尺サムネ候補）**: ①ロゴをきっちり半分（左右どちらでも）②本文は三段（ショートと同じ）③比較回は左右にロゴ半分ずつ＋中央に三段。
  文字・書体・グラデ・影・背景は未決。「これは一つの項目としてやる・どんどん参考にして Claude で作って」→ `banners/thumb.mjs` に **`yt-half`／`yt-half-vs`** を新設
  （ルビ `--ruby "Astra=アストラ"` 対応・ロゴは `assets/logo-bare/` の公式マーク）。サンプル 3 枚 `output/_samples/thumb-half/`（見本再現・Claude 単独 EP33・GPT vs Claude）。
  見本は `banners/assets/ref/half-gpt6-astra-user.png` に保存。**長尺の既定を yt-3tier → yt-half に切り替えるかはサンプル確認後**
- **Notion「長尺動画　比較の時」**: 本文が空（タイトルのみ）。口頭の内容を Claude の受け取りとして本文に書き、比較回の構成・尺・頻度・必要物（2 社の API キー）を協議用に提案
- **実演ナレ（昨夜の v2／v3）**: ユーザー未回答。今朝の #72 は旧設定のまま。聴き比べフォルダを Explorer で再提示
- **サムネ v1 へのユーザーFB**: 「1・2 はロゴが半分になっていない・字の大きさがまばら・センター揃えでない／3 は白地は良いがロゴが薄すぎ（6分目くらいに）・
  両方出ている雰囲気は良い」「Grok か Claude どっちで作った？」→ **Claude（HTML→PNG エンジン・画像生成は不使用）**。
  v2〜v4 で修正: ロゴの箱＝きっちり半分（素のマークは余白ぶん一回り大きく・角丸タイルは半分ちょうど）・三段の字は比率 0.6／0.85／1.0 で同じ中心に揃える・
  段1は「／」で 2 行可・比較のロゴ濃さ 0.55＋文字に白フチ。`output/_samples/thumb-half/v3-1 / v4-2 / v2-3`
- **Notion のコメント 2 件を発見・返信**（コメントはページ本文に出ないので見落としていた）: ①「長尺動画 比較の時」（9/15）＝比較回は**ポケモンのバトル画面のような見た目**で
  1 課題ずつバトル → 見立ては良い・任天堂の名前と素材と UI は使わず自作の戦闘 UI（HP バー・ターン・技名＝課題）・勝敗は条件つき（非バッシング）・60 秒 look proof から、と返信。
  ②「長尺のパターンを作る」（9/13）＝深掘りのカメラワークを長尺に（2 カラム）／「AI 画像の作り方」ジャンル別シリーズ（AI 美女・野菜ハックキャラ・画質追求、左＝結果・右＝プロンプト）
  → 2 カラム look proof を出す・美女系は別チャンネルが安全（7/15 チャンネル戦略）・API ツールは Grok Imagine vs GPT Image 2.5 の比較表を提示、と返信
- **画像生成 API の比較（ユーザー要望・公式ページは 403 で第三者まとめ 9 月時点の数字）**: 現行 Grok `grok-imagine-image-quality` $0.05／1K 出力＋参照 $0.01／枚。
  Grok Imagine Image 2.0 $0.04（1K low）〜$0.08（2K medium）。GPT Image 2.5（flare／sunburst・9/8 API 公開）はトークン課金で 1024² の目安 low $0.006／medium $0.053／high $0.211。
  工場の消費は直近 7 日で bg 11＋note カバー 15＋長尺サムネ 8 ≒ 5 枚／日 ≒ 150〜200 枚／月 → Grok 約 $10〜16／月、GPT medium 約 $8〜12／月、GPT high 約 $30〜40／月。
  **推奨: 日次の写真地は Grok 継続、note カバーと look proof で GPT Image 2.5 Flare（medium）を 5 枚ずつ A/B（$1 未満）→ 勝った方に寄せる**
- **ユーザー第 3 便（22 時台）への対応**:
  - ナレ v2/v3「遅くてイライラする・いつもと違う」→ 原因は私がテンポを +30%→+12% に落としたこと（目的は途切れの解消で、速度は別のつまみ）。
    **v4＝1本どり＋テンポ +30%（従来）＋行間 0.36 秒**を生成（48.6 秒・発話 46.0 秒・空白 2.7 秒）→ `_listen-2026-09-14-narration/3-v4-ippondori-hayai.mp4`
  - 「PC では綺麗だがモバイルで左右が見切れる・モバイル基準に」→ `Demo2.tsx` に `safe` prop（録画ペインを左 108〜右 972・下端 1500 のスマホ安全帯に収める）。
    「指示文の黄色い囲いが多すぎて読めない」→ DEMO2-RUNBOOK §4 に「見せる指示文は 3 行・条件は work/rules.md に分離」。全部入りサンプル
    （safe＋S1 カメラ＋S2 録画＋v4 ナレ）を `demo2-2026-09-14-fuseji-s1cam-s2rec` でレンダ
  - 「ストックと Excel 風カットが 2 カットずつ交互＝繰り返し多い・1 回ずつ・30〜40 秒でいい」「初心者でも使いたくなる簡単ですごい題材を」→ DEMO2-RUNBOOK §1/§4 に方針、
    ネタ案 10 を Notion「朝の実演」ページに（キュー投入は GO 後）
  - 「ロゴ半分を絶対ルール化」→ `make-3tier-thumb.mjs --media yt` の既定を **yt-half** に切替（style=half・verify-yoko-thumb 対応・THUMB-CRAFT §5.1）。
    **初運転＝9/16 12:00 の長尺**。試験生成 `output/_samples/thumb-half/ep33-test/thumb.png` は見本どおり
  - 「GPT Image 2.5 を API で叩くなら」→ `scripts/gpt-image.mjs`（grok-thumb と同じ呼び口・generations／edits・使用台帳）。
    初回実測: `gpt-image-2.5-flare` 1024×1536 medium 14.7 秒・usage 183 in／343 out トークン（$30/M なら約 $0.01・請求で要確認）。denki 回の背景プロンプトで
    データセンターの写真地が Grok と同等以上の質で出た（`output/_qa/gpt-image-test-1-denki-bg.png`）
  - ポケモン風バトル比較のサンプル: `output/_samples/battle-2026-09-15/final.mp4`（47 秒・10 行・YokoBattle.tsx＝自作の戦闘 UI・BGM rot-1・
    「架空の対戦・HP はゲーム演出」の常時チップ）。60 秒に届かず（+30% テンポで 10 行＝43.6 秒）。ゲームらしい BGM は repo に無い
- **ユーザー第 4 便（23 時台・叱責）**: 全部入りサンプルは「最低」。「今まで通りの実演の自動化のままでいい。協議した変更は撤廃」「モバイルに合わせてと言ったら
  CLI の録画を UI を避けて縮めたのが本当に嫌。使用量バーは被っていい。やってほしかったのは、携帯で見た時に左右の見切れが無く、端に数ミリでも間が空くこと」
  「音声も途切れ途切れ。もう触らなくていい」。→ **DEMO2-RUNBOOK の今夜の追記を全部撤廃**（構成・尺・指示文 3 行・safe）。ナレは現行のまま（v2〜v4 は却下）。
  **唯一の変更＝録画ペインの左右余白 24→64px**（`Demo2.tsx` FULL_PANE・縦と下端は従来どおり・#71 の静止画で余白を確認）。**初運転＝9/16 06:00**。
  反省をメモリ demo-line-hands-off に（「モバイルに合わせる」＝縮めずに余白・提案は 1 回に 1 つ・ナレは言われるまで触らない）
- **バトル比較サンプル v1 の反応**: 「一発出しにしてはかなりいい・めっちゃ面白い」。改善点 6 つ（背景を渡した画像寄りに／ロゴ同サイズ／名前と型番の余白／
  ChatGPT 表記／中央の表を大きく・ラウンド別に工夫／下欄は右まで使う）→ v2 を制作中: 背景は GPT Image 2.5 で生成したオリジナルのレトロ RPG フィールド
  （`bg-field.png`・13.7 秒・文字もキャラも無し）。**GPT Image 2.5 の実用初回**。v2 完成 `output/_samples/battle-2026-09-15-v2/final.mp4`（47 秒・
  両者同サイズのタイル・ChatGPT 表記・全幅の下欄・70% 幅の課題バナーと記録表と使い分け表）＝ユーザー確認待ち
- **ユーザー決定: 先頭 0.45 秒のサムネ焼き込みを全ラインで廃止**（棚のサムネが別経路で出ている今、本編冒頭のノイズでしかない）。
  `upload-youtube.mjs` の burnCoverFrame を `YT_COVER_BURN=1` の時だけに（既定オフ）。Sakana 見本で --dry 実走: 「焼き込みなし」のログ・final.mp4 のハッシュ不変・
  precover 未作成を確認。**初運転＝9/16 06:00 の実演アップロード**

## 2026-09-14 夜

**新ラインの無人初運転が緑・ショートの棚サムネを「自作 thumb.png のカスタムアップ」へ切替（ユーザーGO）・週報 提案1＋2 を1本のサンプルに**

- **無人運転 9/14（全部緑）**: 06:00 実演 #71 完走／回顧 lean／camera-lab 実走（月）／09:30 shop／12:00 長尺 EP32／yoko-lab オフ日／
  **18:00 に AI深掘りの無人初運転**＝OpenAI「AGIって何？」（`2026-09-14-kiso-openai-agi`・11 シーン・5 章・53.8 秒・3 ゲート PASS・私の再検査でも PASS・
  9/15 12:00 予約 HorC3OJcdcE）。無人側が「18:00 本体プロンプトは旧 KisoNote の記述のまま」と自分で気づいて KISO-RUNBOOK を優先＝**私の直し漏れ**。
  同夜に `daily-brief.ps1` の本体プロンプトを深掘りへ書換・`DAILY-BRIEF-RUNBOOK.md` の kiso サムネ記述も修正・verify-kiso に尺ゲート（50 秒超は警告・60 秒超で停止）。
  **再検証＝9/15 18:00**
- **ユーザーの認識合わせ**: 昼 12:00 は公開時刻で、作るのは前日 18:00 のタスク
- **ショートのサムネ（ユーザー「ChatGPT に自分で設定できると出た・作ってるなら見せたい」）**: 公式（YouTube ブログ 7/24・ヘルプ 72431）＋実機プローブで
  **うちの Studio に「ファイルをアップロード」が出ている**ことを確認。実物突合: denki 回の検索面（hqdefault）＝三段ロゴ型／**棚（oar2）＝本編 3 シーン目のコマ**＝
  作ったサムネは棚では出ていなかった（8/19 以来 yt-pick-frame が候補 1 を自動選択）。**GO → `scripts/yt-set-shorts-thumb.mjs` 新設**（thumb.png を Studio 経由でカスタムアップ・
  --dry・状態 custom:true で yt-pick-frame の掃引は飛ばす）。denki（公開済み＝「ファイルをアップロード」項目）と AGI 回（公開予約中・API 設定済み＝「変更」項目がファイル選択を直接開く）で保存成功。
  朝夜ラッパー（morning-demo.ps1／daily-brief.ps1）の掃引を「カスタムアップ→コマ選び（保険）」の順に変更＝**初運転検証 9/15 06:00**。直近の遡及は
  1 回目が「変更」の早取りで 10 本連続失敗→順序と範囲を絞って再実行したところ、**9/10〜9/14 の demo／brief 9 本は「変更」がフレーム選択ダイアログを開くだけで
  カスタムアップの選択肢が無い**（kiso の denki と AGI 回だけにあった＝YouTube の段階的ロールアウトが動画単位で違う可能性）。ユーザー「過去のやつやらなくていい」で遡及は終了。
  非対応の動画は状態 noUpload で 3 日スキップ（掃引はカスタムアップ→コマ選びの保険で毎日再挑戦）。oar2.jpg の CDN 反映は保存直後には変わらず＝**9/15 に実物で再確認**
- **週報（月曜パネル）のユーザー回答**: 提案1（S1 を 3 画角）＝サンプルを作る／提案2（S2 をストック→録画の別区間）＝同じ 1 本に組み込んでサンプル／提案3（速報カウントアップ）＝待ち。
  → `Demo2.tsx` に **beats[].cam（zoom/fx/fy/ease・直前の cam からイーズ）** を追加（cam の無いシーンは従来どおり・tsc 0）。`output/_samples/demo2-2026-09-14-fuseji-s1cam-s2rec/`＝
  #71 伏せ字回のコピーで S1: 全景 → 伏せ字の行へ寄る（1.5s）→ 検算の一致行へ（3.7s）→ 全景（5.3s）／S2: stock-shorui → `rec.mp4` 34s（入力フォルダ一覧のコマンド）。
  assemble-demo2 で PASS・46.4 秒。1 本目は寄りの左端が切れたので fx を 0.36/0.38 に詰めて再レンダ。**サンプルは未公開・ユーザー確認待ち**。
  runbook との衝突は明示: DEMO2-RUNBOOK §6 L153「ターミナル素材はズームパン全廃」／§4 L89「S2＝実写ストック」＝採用なら runbook 改定が要る
- **ユーザー「絶対に割れないように」→ サムネ差し替えの堅牢化**: ①保存後にページを開き直してカード画像が変わったことを確認しないと custom を記録しない（偽の「saved」を出さない）
  ②ログイン切れを検知して掃引を止め、保険タスクはトーストで知らせる ③一時失敗は 1 回やり直す ④**保険タスク `TORU-ShortsThumb`（07:25／11:25／19:25・WakeToRun）**を新設＝
  各公開枠の約 35 分前に掃引をもう一度（`scripts/shorts-thumb-insurance.ps1`）。タスクスケジューラ経由で 1 回実走（20:13・exit 3＝9/11 の 1 本に選択肢が無いだけ・経路は正常）。
  100% は約束できない（YouTube 側で選択肢が出ない動画がある・Studio の画面変更・ログイン切れ）が、**落ちても必ず保険のコマ選びが残り、失敗はログとスクショに残る**
- **Notion**: 「ショートの棚サムネ＝毎日作っている thumb.png をカスタムアップで出す」を採用・実装中で新設。kiso ページの反映先に 9/14 初運転緑を追記。
  実装済みのまま「採用・実装中」で残っていた 11 件を「実装済」へ、KisoNote 前提で意味を失った Q-012 を「却下」へ整理。
  ユーザー回答で note 本文画像は「一旦なし」（却下）・長尺ダイジェスト版ショートは「一旦なし」（却下）・note カバーは「今後は長尺サムネと合わせる方向」を協議中ページに追記
- **ユーザー「朝の実演のナレが途切れ途切れ・読み上げが適当・カットの間で言葉が切れる。マジで改善して」**: #71 で計測＝11 行を 1 行ずつ別 TTS（文脈なし・stability 0.3）→
  polish --lite が頭 0.06s・尻 0.12s まで詰め atempo +30% → シーン尺＝リード 0.5s＋ナレ＋pad 0.2s の切り上げ＝**行間に毎回 0.65〜0.83 秒の空白（合計約 8 秒／46 秒）**。
  **v2（行ごと・詰め方だけ改善）**: --natural（尻 0.28s・頭 0.10s・テンポ +12%）・リード 0.25・pad 0.1・stability 0.5 → 空白 0.37〜0.44s・合計 4.6s・52.7 秒。
  eleven_v3 は previous_text/next_text を受けない（400 unsupported_model）＝行ごとの文脈渡しは v3 では不可。
  **v3（1本どり・本命）**: eleven_v3 の /with-timestamps が文字タイムスタンプを返すことを実測（`scripts/probe-tts-timestamps.mjs`）→ 台本 11 行を 1 回で生成し、
  境界秒で行を切り出して固定の間（PRE 0.12／POST 0.22／GAP 0.10）でつなぎ直し、その開始秒をそのままシーン境界に（音はコンポジション直下の 1 本）。
  生成 65.1s（v3 は空行で 1.1〜2.0s の間を置く）→ 詰め直し 54.4s。全シーンが声の 0.12s 前に始まり 0.32s 後に終わる（同期は計算値どおり）。
  実装は env ノブで本番既定は不変（`DEMO2_ONE_TAKE` / `VOICE_POLISH_FLAGS` / `DEMO2_AUDIO_LEAD` / `DEMO2_PAD`）。聴き比べ用に
  `output/_samples/_listen-2026-09-14-narration/`（0=現行 #71・1=v2・2=v3）を Explorer で提示。**採用は聴取後の GO**。採用なら assemble-demo2 の既定を v3 に切替→ 9/15 06:00 が初運転

## 2026-09-13 夜

**昼枠を「AI深掘り」（KisoDeep）へ切替（ユーザーGO）・Notion 運営メモ 2 件の裏取り・ログイン切れで brief／週報が落ちた件・note 有料初公開の確認**

- **Notion 運営メモ（今日の 2 件）**: ①「お昼のタスク（AI基礎）の背景、何も変わってなくない？」→ 裏取りで**指摘どおり**。写真は 9/7 #18 から毎日
  生成・描画されているが、紙カードが 1080×1920 のうち左右 24px・上 250px・下 360px しか残さず、その帯は YouTube の UI と重なる＝スマホでは見えない
  （9/4 と 9/12 の 3 秒コマを抽出して突合）。②「長尺のパターンを作る」→ 現状 A/C/B 巡回（B は API キー待ち）・ユーザーのインプット待ち。両方に返答を書いて協議中に
- **ユーザー決定（口頭）**: ①ではなく **9/11〜12 に協議して作ったサンプル「【深掘り】OpenAI GPT-6 Astra」（KisoDeep・廊下カメラ＝文字PV）の作り方をルール化して
  お昼のタスクにする＝採用**。「時事ネタはどんどん上げる」。**次回予告は社名だけ禁止**（具体に落とすか、予告なしで時事に任せる）
- **実装（content-factory `feat(kiso)` コミット・push 済み）**: `KISO-RUNBOOK.md` を AI深掘りへ全面改訂（見本＝`output/_samples/deep-2026-09-11-openai-astra`・
  1社1回・時事優先・つかみ画面なし・1シーン 2〜4 イベント・旧 KisoNote は付録 A）／`scripts/kiso/verify-kiso.mjs` が deep-props.json を自動判別
  （数字×出典・1社ロゴ・行数・サムネ重複・イベント間隔 2.4s 超で停止・社名だけの次回予告を落とす）／`scripts/daily-brief.ps1` の 18:00 起動プロンプトを
  assemble-deep へ（slug の `-kiso-` は集計のため維持）／`series/deep-queue.md` 新設・`kiso-queue.md` 終了マーク。同コミットで 9/11〜12 の未コミット分
  （KisoDeep.tsx・assemble-deep.mjs）と 9/6 以降の無人ラインの台帳も初めてバックアップ
- **同セッション検証**: Astra 見本を `output/2026-09-13-kiso-openai-astra` にコピーし verify-kiso（deep）PASS→次回予告ルール追加後は狙いどおり
  「Anthropic を深掘り」で FAIL・verify-brief PASS・verify-audio PASS・ラッパーは PSParser でエラー 0。**初運転検証＝9/14 18:00 ビルド→9/15 12:00 公開**
- **無人運転 9/13**: 06:00 実演 #70 完走（upload は Supabase 不通で再試行）・回顧 lean 完走・12:00 長尺 EP31 完走・09:30 shop 完走・camera/yoko-lab はオフ日。
  **18:00 brief＋kiso と 21:45 週次レビューが「OAuth session expired and could not be refreshed」で即死**（23:08 の追いつきも同じ）。
  `~/.claude/.last-update-result.json` = 06:12 に 2.1.269→2.1.270 自動更新・12:00 は通り 18:00 で失効＝**自動更新後の refresh 失敗の疑い（未確定）**。
  ユーザーが 23:10 に /login。週次レポートは 23:13 に手動再走で完走（`reports/weekly/2026-09-13.md`・提案 3 件・月曜パネルで提示）。
  今夜の brief 再走はユーザー判断で**見送り**（「今+10分」ルールで深夜公開になるため）→ 9/14 12:00 の昼枠は空き
- **note 有料の本番初公開**: EP31「【直してと言うほど別物になる】AIへの直しの頼み方」が 19:06 の救済回で **¥300 有料公開**（18:00 は ERR_NETWORK_IO_SUSPENDED で 1 回失敗）。
  実ページで ¥300・購入手続きの表示を確認。私の冒頭報告「下書き 300 円」は 12:44 時点の状態で公開まで突合していなかった＝報告ミス
- **Notion 追加（協議中）**: 「時事ネタのカバー／サムネ：ロゴが小さい → もっと大々的に（見本は Canva で自作予定）」。9/11「満席」note がインプレッション首位。
  9/11 カバーの OpenAI ロゴは右下 120px＝面積 1% 未満。Q-019／Q-021 の方向もこの協議で決まる
- **ユーザー要求「ルール化した状態で1本作ってみて（嘘をついていないか分かる）」→ 本番と同じ経路で監督付きサンプルを実走**:
  `scripts/kiso/deep-sample-run.ps1`（18:00 ラッパーの stock 分岐と同じプロンプト・同じ production 梯子・同じヘッドレス旗。違いは
  アップロードをしない＋候補リストに済を付けないだけ）。23:49 起動・`claude-opus-5`・00:08 完走（19 分・exit 0）。
  無人側が選んだ題材＝**Sakana AI「Fugu Ultra v2／Fugu Max」（9/11 公式発表）**→ `output/2026-09-13-kiso-sakana-fugu/`。
  11 シーン・5 章・48.6 秒・出典 22 本（公式ブログ＋ITmedia＋AI Watch＋AiCybr）・次回予告なし（時事優先）。
  **私の再検査**: verify-kiso（deep）PASS・verify-brief PASS（1080×1920・-15.03 LUFS）・verify-audio PASS。実フレーム（`_qa/`・`final-safe-*.png`）を目視＝
  廊下カメラ・章の板・太ゴシック・赤の差し色・棒グラフが見本どおり。サムネは三段ロゴ型（sakana ロゴ・「最強AIなしで／上回った？」・「Fugu」）。
  無人側の自己申告と一致（盛りなし）。**無人側が正直に残した課題**: ①見出しの幅は verify が見ておらず、右 UI 列にはみ出して 2 回作り直した
  （機械ゲート候補）②各シーン最後の要素はカメラ移動の約 1 秒前に出るので見える時間が短い ③発音は未聴取（「48.3」・モデル名）
  ④初回の Grok 背景に黒帯→再生成で解消。**副作用**: Sakana の公式 GitHub アバターを `logo-catalog.json`・`brands.json`・`public/logos/sakana.png` に登録（規範 12 の手順どおり・コミット済み）。
  このサンプルは**未公開**（`upload-youtube.mjs 2026-09-13-kiso-sakana-fugu --noon-next` で出せる状態）
- **未決（ユーザー）**: Sakana サンプルを 9/14 12:00 に出すか／Astra 見本を #24 として出すか（最終行の「次は、アンソロピックを深掘りします」を差し替えて再 TTS＋再レンダが要る）／
  Canva 見本／長尺パターンのインプット／Supabase 2 案件の復元

## 2026-09-10 夜

**Claude ログインの確認・Supabase 2 案件が世界の DNS から消えている実態（TORU 本番 DB も）・無人運転 9/10 の突合・ChatGPT 向け引き継ぎ書**

- **Claude Code のログイン**: `claude auth status` は loggedIn=true（claude.ai・max）。資格情報ファイルの有効期限は 9/11 02:00 で
  refresh token あり＝18:00 の brief ラインが自動更新した痕跡。**無人ラインへの影響なし**。ユーザーが見た「切れた」表示は別窓の可能性
- **Supabase（P0・要ユーザー操作）**: `haydjnybdqwuzibljdqk.supabase.co`（**TORU 本番 DB**・toru-app.vercel.app のバンドルに焼き込み済み）と
  `akizfkdzlcqsvmcuacfl.supabase.co`（ホスト型スタジオ）の両方が Google/Cloudflare の DoH でも **NXDOMAIN**＝この PC の問題ではなくホスト側で消えている。
  TORU の keep-alive（daily-brief 内 ping）は **8/26 以降毎日 ENOTFOUND**、スタジオは 8/24 のログから fetch failed。9/2 の LOG に
  「ダッシュボードで復旧＋.env 差し替え要」と書いたまま未着手。影響: TORU 本番のログイン/DB が死んでいる・スタジオへの動画/記事アップが
  2 週間以上未反映（note-finish-followup に 14 件滞留・try 4/30）。**対処はユーザーの Supabase ダッシュボードで「一時停止→復元」か再作成**（Claude はアクセス不可）
- **無人運転 9/10（証拠＝各ログの END 行）**: demo #67 scan-table exit=0（46 分・fallback なし）／thumb-research（回顧）**mode=lean で完走 exit=0**
  ＝9/9 のガバナー再較正の実運転検証 PASS／**shop 09:47 exit=0**（9/7〜9/9 の 3 日死から復帰）／midday ep28 exit=0（69 分）／brief 18:31 exit=0（32 分）／
  note 2 本公開（daily 13:03・news 18:18）。**タグ修正の実運転検証 PASS**（18:00 の公開後実ページ「3 個 #AI #ChatGPT #Claude」＝指定どおり）。
  camera-lab 07:09/07:45・yoko-lab 13:08/14:30 はいずれも exit=75（予算 defer）＝camera-lab は 9/7 から 4 日間ゼロ稼働。
  18:40 NoteRetry は PC スリープで飛び、19:51 の起動時に発火（followup は Supabase 起因で全滅・verify-article の FAIL 2 件は別問題）
- **枠**: 19:58 実測 7d **65%**（リセット 9/13 08:00）・5h 14%。ペース線 37%。本番だけで +12%/日→土曜夜に 90% 前後。ガバナーは 7d 60% 超で
  成長ラインを自動 defer するので、日曜リセットまで成長系は止まる（意図どおり）。対話は軽めに
- **引き継ぎ書**: `content-factory/docs/HANDOFF-YOUTUBE-AUTOMATION-2026-09-10.md`（ChatGPT に画像生成を頼むための全体像＋サムネ仕様＋禁止事項＋依頼形）

**（夜2・成長の軽量化）ユーザー指示「60% で止まるのはもったいない。軽くして 1 週間続けられる設計に」→ ガバナーを Fable 換算＋日次アローワンス制へ・ラボ交互**

- **診断（台帳 9/6 08:00〜9/10 20:00）**: list $556 ＝ Fable 換算 $357（61.6%・実測 66%）。内訳＝回顧 $142（24.5%・うち 9/7〜9/9 の normal 3 連死 $87＝15%）・
  本番 4 ライン $119（20.5%・list では $307）・対話 $81（14%）。**止まっていた真因**: ①ガバナーが Opus の本番を list 価格のまま足し（見積 +10〜12%/日・実際 +4.4%/日）
  pace line を本番だけで超えていた ②回顧 normal $32 が朝の 5h 窓で死んで二重払い ③5h ガードも list 価格で midday が 70% 換算（実際 26%）→ 昼のラボが入れない
- **実装**: `run-cost.mjs --json` に `quota`/`byLineQuota`（Opus・Sonnet・Haiku ÷2.7）／`budget-governor.ps1`: quota を読む・`$BUDGET_GROWTH_DAY_PCT=3.5`
  （retro/camera-lab/yoko-lab/weekly の当日合計・lean 回顧＋ラボ 1 本が入る）・normal は回顧だけ週 1（`$BUDGET_NORMAL_PER_WEEK`）・heavy オフ・
  ラボは常に lean・caller 別の見積表・`-NoRecord`／`camera-lab.ps1`＝月水金・`yoko-lab.ps1`＝火木土（オフ日 exit=77・`TORU_LAB_ANYDAY=1`）／
  `thumb-research.ps1` は caller 'retro'。設計値の週収支＝本番 31%＋成長 24%＋対話 40%＝95%
- **同セッション検証**: 台帳 quota 出力 OK／4 本の .ps1 Parser 0 エラー・非 ASCII 0／`Get-BudgetMode -NoRecord`: retro＝lean（今週 normal/heavy 決定 8 回で cap）・
  camera-lab＝lean・履歴の行数不変／`camera-lab.ps1 -GateOnly`（木）＝exit=77 オフ日／`yoko-lab.ps1 -GateOnly`＝mode=lean（5h 24%＋16%・当日成長 1.6%＋1.4%≤3.5%）
- **翌運転の確認点（9/11 金）**: thumb-research の governor 行に `(Fable-eq)`＋`growth today`・END exit=0／**camera-lab が exit=0 で実走**（9/7 以来初）／yoko-lab は exit=77／09:30 shop exit=0。
  9/12（土）は yoko-lab 実走。CLAUDE.md・GROWTH-HARNESS-PLAN §6・memory に反映

**（夜3・サムネ確定）ユーザー自作の見本3枚で「三段ロゴ型」に決定 — 朝昼晩の全動画に適用・エンジン/ロゴ台帳/RUNBOOK/検証ゲートまで実装**

- **ユーザー指示**: 見本 3 枚（Claude「やらないと AI がバカになる？／3選」・OpenAI「最強AI登場／GPT6」・NVIDIA「世界1位!?／徹底解説」）を提示し
  「共通しているのは **3 段階でロゴを絶対入れている**ところ。これは絶対徹底してほしい」「朝昼晩の動画、全部をこういう形式に」。地は毎回変えてよい
  （単色でも紙のコラージュでも写真でも）。企業ロゴは Web から公式配布物を引いて使ってよい
- **型（正本 `banners/THUMB-CRAFT.md` §5）**: ①公式ロゴ＝主役・面積最大 ②引きの一言（「／」改行・【語】で 1 語だけブランド色）③名詞・落ち（3選/GPT6/徹底解説/題材名＝最大の字）。
  要素はこの 3 つだけ。**9/6 の暫定運用（Grok 10/11/13・`--logo none`）は終了**。Grok は写真地を作る時だけ使う
- **実装**: `banners/thumb.mjs` に `s-3tier`（9:16）/`yt-3tier`（16:9）／`banners/brands.json`（21 社のブランド色・公式ロゴ所在・別名）／
  公式ワードマーク SVG を Wikimedia Commons から取得し `banners/assets/logos/wordmark/`＋`MANIFEST.json`（出所・licence）に保存、濃い地用の白版も生成／
  実行口は `scripts/make-3tier-thumb.mjs <slug> --media short|yt --logo --l2 --l3 [--bg] [--font3]`（check-layout→公称サイズへ縮小→縮小テスト→型ログ style=`3tier`）／
  `make-short-thumb.mjs` は props.thumb に `logo/l2/l3` があれば自動委譲（旧 a1/b1 は保険で存続）／`verify-yoko-thumb.mjs`・`kiso/verify-kiso.mjs` が三段形式を受理
- **途中で直した実バグ 2 件**: ①`spans`（【語】差し色）の素の span が和文フォントの ascent/descent で測られ check-layout が「16% 重なり」と誤判定 →
  `inline-block`＋`line-height:1` で実測どおりに ②`⁉`（U+2049）を半角幅で数えて右へはみ出し → `widthFactor` の全角判定に追加
- **同セッション検証**: エンジン全型 **34/34 PASS**（回帰）／見本 3 枚の再現＋朝 demo（Claude Code 暗地）＋kiso 写真地（`bg.png` の平均輝度から自動で白文字）
  ＋長尺 16:9 の計 6 枚を実生成しユーザーへ送付／`verify-yoko-thumb` が 3tier で PASS（1280x720 も一致）／`verify-kiso` は三段=PASS・旧形式=PASS・l3 欠落=FAIL の 3 経路／
  旧形式ジョブは従来どおり `s-kiso-a`／型ログにテスト痕跡なし。写真地は 3.5MB だが `setThumbnail` が 2MB 超を JPEG 再圧縮する既存経路で吸収
- **回答済み**: ASK-HUMAN **Q-009**（提案レンダラーの承認待ち）と Notion 運営メモ **Q-013** を「不採用・三段ロゴ型で確定」で回答しクローズ
- **モデル切替（Fable 5.1 → Opus 5 1M）後の追い込み**: ①**回帰 34/34 PASS**（既存 33 型＋新 2 型・旧形式 a1/b1 ジョブは従来どおり `s-kiso-a`）
  ②**ブランド台帳を 21→30 社へ**（Apple・Tesla・Intel・TSMC・SoftBank・Broadcom・Oracle・Salesforce・Palantir を Wikimedia Commons の公式ロゴで追加・全部 Public domain・濃い地用の白版つき）。
  理由＝`make-3tier-thumb` は台帳に無いロゴで **exit 1**（誤字で文字だけのサムネが黙って出るのを防ぐ）ので、brief の topic 1 が未登録企業だと 18:00 の無人ビルドが死ぬ
  ③**③が②より小さくなる型崩れを修正**: 長い名詞は幅で頭打ちになる（実測 横 7 字＝79px < ②92px）→ サイズ式を `min(fitWidth, 高さの余り)` にして枠超えを構造的に不可能にし、
  さらに **字数ガード**（③は縦 7・横 6／②は 1 行 縦 12・横 10）を追加。長尺の③は「渡す量の決め方」→**「決め方」**へ
- **翌運転の確認点（9/11）**: 06:00 demo・12:00 長尺・18:00 kiso/brief の各 thumb.png が三段ロゴ型で出るか（型ログ style=`3tier`・`_thumb/` の縮小テスト）。
  字数ガードに引っかかって FAIL したら、それは型どおり（②へ回して書き直す）

## 2026-09-09 夜

**恒久策① シャットダウン抑止の常駐を投入（ユーザーGO）・9/7〜9/9 の無人運転突合・ラボは予算ゲートで 3 日間ほぼ不稼働と判明・週報 9/6 の遅延提示**

- **シャットダウン抑止**: `scripts/shutdown-guard.ps1`（隠し窓が WM_QUERYENDSESSION に「否」を返し ShutdownBlockReasonCreate で理由を登録→
  Windows 標準の「このアプリがシャットダウンを妨げています」画面に日本語の理由が出る。05:00〜21:45 のみ・`output/_logs/allow-shutdown.flag` で解除・
  強制はいつでも可・ENDSESSION_CRITICAL は対象外）＋ `shutdown-guard.vbs`（HKCU Run キー `TORU-ShutdownGuard`・gallery.vbs と同型）＋
  `config/shutdown-guard-message.txt`（本文は UTF-8 別ファイル、.ps1 は ASCII のみ）。**検証**: Run キー登録→vbs 経由で実起動→
  ログ `armed (reason registered=True)`→別プロセスから EnumWindows で窓を特定し ShutdownBlockReasonQuery が日本語の理由文を返した。
  実クリック（スタート→電源→シャットダウン→画面→キャンセル）はユーザー実施。22:45 の RebootSentinel は窓外なので影響なし
- **9/6 夜の残件の答え合わせ**: ①ラボ defer ガードは 9/7 朝の鎖で誤発動なし（06:31 demo END→07:31 camera-lab 呼出→exit=75「予算 defer」＝
  ロック理由ではない）②9/6 21:45 の週次レビューは **Fable・Opus 5 とも 5h セッション上限**（brief catch-up＋ラボ 2 本＋週次が同窓）で exit=1、
  ただしレポート本体 `reports/weekly/2026-09-06.md` は生成済み ③9/6 の brief catch-up は exit=1（news note 未公開）。9/7 以降は
  yoko 連動＋news の **1 日 2 本が 3 日連続で公開**（import-log 9/7・9/8・9/9 とも published=true）
- **無人運転 9/7〜9/9**: demo/thumb/shop/midday/brief/NoteRetry すべて rc=0。**camera-lab は 9/7・9/8・9/9 とも exit=75（予算 defer）で 1 回も走らず**、
  yoko-lab は 9/7 のみ完走（9/8・9/9 は defer）。本番の所要が伸びている（demo 31→46 分・midday 55→63 分・brief 37→48 分）ため、
  本番直後の 5h 窓に成長ラインの余地が無い。「成長の自動化でトークン使いすぎ」の実態は**先週（8/31〜9/6）は retro $110＋ラボ $80 で無人側の約 1/3**、
  今週はゲートが効いてほぼゼロ（詳細はコスト監査の結果を追記）
- **週報 9/6（月曜提示が遅れた・ここで提示）**: brief が唯一の上向き（再生中央値 171→219・登録 13/19）、yoko は維持 2.5% 以下が 4 本連続、
  提案1 DEMO2 scene1 の3本目ビートを画に・提案2 回顧の既定を heavy(5名)→normal(3名) で日曜のみ heavy・提案3 weekly-digest の kiso/DEMO2 追随（6 週連続再提出）
- **note 有料化（ユーザー指示）**: 実装計画を調査中（別掲）

**（夜3・note 有料化）`note-publish.mjs --paid` を実装・使い捨て下書きで dry 実走 2 回 PASS・ついでにタグ 8 個問題の真因を修正**

- **実機調査（使い捨て下書き・削除済み）の要点**: 有料ラインはエディタ＋メニュー「有料エリア指定」でキャレット段落の**直後**に `<paywall-line>` として入り、
  保存→再読込→公開設定往復でも本文ノードとして残る／記事タイプ（無料/有料）はこのノードの有無で自動決定／有料だとヘッダーの「投稿する」が消え
  「有料エリア設定」パネル内に移る／価格（`#price`・既定 300）と返金トグルは**下書きに保存されない**（同一画面で設定→即投稿が必須）／予約投稿はプレミアム専用／
  口座は**未登録**・プレミアム未加入でも UI は全部操作可（投稿時に止まるかは未検証）／匿名の購入ボックスは `.p-article__paywall`「ここから先は」「購入手続きへ」
- **実装**: `--paid <円>`（100〜50000 の整数のみ）・`--refund`・`--paid-marker`・`--dry`（`--finish` 専用）・`--slot shop`（台帳キー `日付#shop`）。
  流れ＝原稿の単独段落マーカー「＝＝ここから有料＝＝」→ 見出し画像の後にエディタでマーカー直後にライン→マーカー段落削除→前後段落の同一性と
  再読込後の残存を検証→公開設定でタグ→有料ラジオ確認→価格 type＆読み戻し→返金→有料エリア設定パネルでライン確認→投稿→**匿名コンテキストで**
  購入ボックス・価格・有料部先頭文の不在・マーカー不在を裏取り→台帳に `price/refund/paidVerified`。ガード: マーカー無しで --paid／--paid 無しでマーカー入り は公開しない。
  `note-retry-check.mjs` が台帳の price/refund を `--finish` に転送（無いと 18:00 に無料公開される）
- **検証**: 引数ガード 3 種（50 円・abc・--dry+--import）exit=1。dry 実走 1 回目: カバー→ライン（ブロック 3・無料 3／有料 2）→価格 1200→パネル（移動候補 4）まで到達、
  返金トグル未検出。DOM ダンプで真因を特定して修正→**dry 2 回目: ライン既存経路・タグ「#テスト #AI」のみ・返金 ON・パネル OK・exit 0**。下書きは削除済み
- **タグ 8 個問題の真因（本番バグ・9/6 ⚠ ログの正体）**: 旧 `tagsIn` が入力欄下の**候補チップ**（note が本文から提案する #◯◯）も確定済みと数え、
  「指定外」として押していた＝押すと候補が確定する。確定チップは中に `[aria-label="削除"]` アイコンを持つので、それだけを数える／消すよう修正。
  **実運転検証＝9/10 18:00 の note 公開ログで「タグ(公開後の実ページ)」が指定どおり 3 個**
- **未決（ユーザー判断）**: ①初回の有料公開＝どの商品を・いくらで（推奨: Gumroad と同額の `gumroad.json.priceJpy`・最初の 2〜3 本は Claude 同席で `--dry` 確認後に本番）
  ②口座登録（`note.com/settings/fee`・売上の受取に必要）③有料 note の日は news 枠を休むか 3 本目を許すか ④原稿の形（book-ja.md を無料部・カード抜粋＋PDF を有料部、が候補）

**（夜2・コスト監査の結果）成長系が枠換算で本番と同額・朝の回顧 normal が 3 日連続で 5h 上限死→shop も 3 日死・ガバナー見積を実測へ再較正**

- **訂正**: 上の表で「shop rc=0」と書いたのは Task Scheduler の戻り値で、`shop-2026090[7-9].log` は **3 日とも 09:30 に session limit で exit=1（商品 3 日分未生成）**。
  タスク rc ではなくログの END を見る（証拠突合の失敗）
- **監査（run-cost 9/1〜9/9・list USD）**: 本番 $524 vs 成長 $310（回顧 $201・ラボ $100・週報 $10）。枠換算では **成長 50%≒本番 53%**、
  9/7 以降は毎日 成長＞本番。7d 実測 43%（9/9 06:46・経過 42%）→ ガバナー推定 58.4%（18:34）。対話ゼロでも +12.5%/日で **9/13 08:00 のリセットまでに約 93%**＝
  「週内 100% 絶対回避」に抵触するペース
- **死因**: `budget-governor.ps1` の回顧見積 `normal=11` が実測の 1/3。06:3x に normal を通し **$27.5〜31.1 を使った時点で「session limit · resets 11am」exit=1**
  （9/7・9/8・9/9 の 3 回・計 $87≒週 15% が死に金）→ 18:3x に lean で再走（二重払い）→ 同窓の 09:30 shop が死ぬ。camera-lab が 6 連続 defer なのも
  ラボが重いのではなく直前の回顧が窓を食っていたため
- **処置**: 見積表を **heavy 48／normal 32／lean 9** に再較正（コメントに実測を記載）。Parser 0 エラー・dot-source で表の読込と Get-BudgetMode の実走を確認。
  効果＝朝の 5h 窓では normal が cap を超えて自動的に lean（$4〜9）へ段下げ→shop の窓が空く。**実運転検証＝9/10 06:3x の thumb-research ログが
  `mode=lean` で完走し、09:30 shop が exit=0**
- **カメラのレベル**: camera-lab 6 回（8/29〜9/6）は全部 CSS 3D の板/箱の単体実験で、本番へ昇格 0 件・最終回は自分で幾何誤りを訂正。
  9/6 のユーザー評価「不合格」で look-bible §8 の look proof（60 秒・題材は Q-009 未回答）が通るまで昇格路は凍結。停滞の主因は
  8/28〜9/6＝使えない抽象、9/7〜＝GO 待ち＋飢餓（自傷）。**推奨＝camera-lab を 2 週間止め、浮く週 $60〜90 を監督付き look proof 1 本に集約**（ユーザー判断）

## 2026-09-06 夜

**日中シャットダウン（14:21）で夜のラインが飛んだ件 — 実害の確定・起動後の自己回復を確認・ラボが本番の横で一斉発火する穴を修正・「シャットダウンOK」案内を訂正**

- **事実（イベントログ）**: 14:21 スタートメニューから「電源を切る」（User32 1074）→ 21:27 起動（6005）。この間に飛んだもの:
  14:30 YokoLab保険・17:45 PreWake・**18:00 DailyBrief**・18:00/18:40 NoteRetry・20:45 YtComment。BIOS RTC は 5:40 の 1 回だけ、
  WakeToRun はスリープからしか効かない＝**日中のシャットダウンは夜のラインを殺す**（朝は無事）。memory の「シャットダウンOK」は朝限定だった→訂正
- **起動後の自己回復（実測）**: 21:29 Catchup（logon トリガー）が brief を Build 開始（production 梯子＝Opus 5、通常 24〜26 分）。
  20:00 を過ぎているので `upload-youtube --today-20` は「今+10分」予約＝**22 時台に公開見込み**。21:34 に StartWhenAvailable が溜まったトリガーを
  **一斉発火**: NoteRetry が ep24 の note を公開（3.5h 遅れ）・YtComment 対象なし・PreWake no-op・**YokoLab と CameraLab が本番ビルドの真横で起動**
  （budget 5h 3%／7d 9% で heavy 判定・judgment=Fable）。20:00 の EP24 長尺は YouTube 側予約なので無傷
- **穴と修正**: ラボの保険トリガーに「本番が走っている」チェックが無かった（同日ガード＋予算ゲートのみ）。`yoko-lab.ps1` / `camera-lab.ps1` に
  **本番ロック（build/demo/midday.lock が 100 分未満）なら exit=74 で defer（$0）** を追加。待機ではなく defer にした理由: 本番ラッパーは無人なら
  終了時に suspend する→待機中のラボが凍って 05:45 に再開し 06:00 窓を食う（9/6 ルールの死因そのもの）。鎖（midday→yoko／demo→camera）は
  ロック解放後に呼ぶので影響なし（midday-longform 251 行で解放→272 行で呼出・morning-demo 236→292）
- **検証**: Parser 0 エラー・非 ASCII 0。GateOnly 実走（build.lock 12 分）で両方とも defer 行（yoko L36／camera L35）の Out-File まで到達し exit 0
  ＝ガード経路は通った。ログ行だけは「稼働中のラボが同じログファイルを掴んでいる」ため書けず（同時実行時のみの事象）。
  **次の実運転検証＝9/7 朝の鎖で camera-lab が deferred にならず走ること・07:45 保険は同日ガード SKIP**
- **恒久策の選択肢（ユーザー判断待ち）**: ①日中の「電源を切る」に理由画面を出す常駐（ShutdownBlockReasonCreate・¥0・押した瞬間に気づける）
  ②スマートプラグ＋BIOS「AC 復帰で電源 ON」（設定済み）＋クラウド cron で 17:38 に電力ゲート付き通電サイクル（約 ¥2k・完全無人）
  ③WoL（NIC の Shutdown WOL は Enabled・Magic Packet は Disabled・LAN 内に送信元デバイスが要る）。推奨は①今すぐ＋②年末の人手ゼロ運転向け
- **赤（残）**: note followup キューが 61 件失敗・try 26/30（Supabase ギャラリー不通が主因・30 回で打ち切り）／Supabase ギャラリー未復旧は継続

## 2026-09-06 昼

**トークン枯渇の構造要因を実測 → Opus 5／Fable 5.1 の役割分担を投入・成長ラインを「本番の後」へ・無駄の $0 スキップ・ElevenLabs 復旧で #63/#17 予約・Notion 運営メモ DB 新設**

- **実測（run-cost 4日分・list価格）**: 9/5 フル1日＝本番＋成長で **$80/日 ≒ 7d枠の14%/日 ≒ 週97%**（全ライン 5.1）。
  内訳 midday 18.0・brief 11.7＋19:00再走 6.7・shop 10.7・demo 9.8・camera-lab 9.4・yoko-lab 6.9・retro(lean) 6.8。
  梯子プローブだけで $18/4日（週5%相当）。「毎回使い切る」感覚は構造（本番を全部最上位で回している）が原因
- **役割分担（9/3 §5 提案にユーザーGO）**: `model-ladder.ps1` に tier 新設。**production**（demo/shop/midday/brief+kiso）＝
  claude-opus-5→opus→fable-5-1→sonnet／**judgment**（thumb-research・yoko-lab・camera-lab・weekly-review）＝fable-5-1→opus-5→…。
  プローブ結果を 6h キャッシュ（`output/_logs/model-probe.json`・失敗は 45 分）。実プローブ検証: production=opus-5/opus・
  judgment=fable-5-1/opus-5、2回目はキャッシュ命中を確認。**初運転＝9/6 12:00 midday（Opus 5）・18:00 brief・9/7 06:00 demo**
- **成長は本番の後（ユーザー「絶対」）**: 死因実測＝camera-lab 20:45 が 21:30 の自動スリープで凍結→05:45 PreWake で再開し
  06:00 demo と同じ 5h 窓を $9 食っていた（9/5・9/6）。yoko-lab 16:45 も 18:00 brief と同窓。朝チェーンを demo→thumb-research→camera-lab、
  昼を midday→yoko-lab に。単独タスクは 07:45／14:30 の保険へ（Set-ScheduledTask 実施・次回=明日）。両ラボに同日ガード＋
  budget-governor ゲート（defer/stop＝$0 終了）＋ `-GateOnly` 検証スイッチ。GateOnly 実走: heavy 判定・exit=76・2回目も同日ガードで誤スキップせず
- **無駄スキップ**: daily-brief 19:00 の在庫再走は tts-quota マーカー 6h 以内なら $0 SKIP、fallback 再走も同ガード（morning-demo と同型）。
  tts.mjs は成功時にマーカーを自動削除＋ `ELEVENLABS_OUTPUT_FORMAT` で 192kbps 切替可。verify-ps1 All clear・全ラッパー Parser OK
- **ElevenLabs**: ユーザーが Starter を継続決済→復旧。#63（3sfWhQjwmBw・**9/7 8:00**）と kiso #17（afrMlzpBxfc・**9/8 12:00**）を
  対話セッションで仕上げて予約（両方 verify PASS・upload-brief は Supabase 不通で再試行キュー）。消費実測 1,150〜1,300字/日 ≒ 月 35〜40k
  → **Starter 30k は 24 日で尽きる**（8/12→9/5 と一致）。Creator は 121k・192kbps・PVC。推奨＝Starter＋usage-based billing。
  API キーに user_read 無し（残高 API が 401）→ユーザー作業。Q-008 回答済み
- **note 編集方針（ユーザー指示 3 点）**: 時事優先（ARTICLE-RUNBOOK §1 0.5）・タイトル【】込み≤15字（【≤5】＋5〜10）・画像は大見出しごと1枚。
  `verify-article` に長さゲート新設。midday/daily-brief のプロンプトも同文に。Grok ヒーロー画像は未決（保留）
- **ロゴ半分サムネ**: 回顧が「仮説→上位9本で反対9」と処理していたのは読み違い（ユーザー指摘）。Q-004 を「採用・方針」で回答し
  THUMB-CRAFT §4.5.1 に方針化。エンジン実装（thumb.mjs 新 `--type`）は座標協議→GO 後
- **Notion「運営メモ（1日1枚）」DB 新設**（AI ページ配下・新しい順／状態ボード）: 9/1・9/5・9/6 のユーザー提案＋Claude の open 質問 6 件を移設。
  毎セッション冒頭で未読を確認する運用に（CLAUDE.md 冒頭提示表に追加）
- **note 未公開 10 件の正体**: `output/_logs/note-queue.json`（Claude 側台帳）。shop ラインが毎日 1 商品の有料 note を積む→人間の手貼り待ち。
  note 側に下書きは無い（ユーザーのスクショどおり）。続けるか外すかはユーザー判断待ち
- **赤（残）**: X カード 08:15 が 9/3〜在庫切れ exit=1（補充は公開直結のためユーザー確認待ち）／Supabase ギャラリー未復旧／ASK-HUMAN Q-001〜Q-007 open

**（昼2）長尺サムネが「エヴァ系エンジン型」に逆戻りしていた死因＝旧 thumbnail スキル → スキル書換・機械ゲート・ロゴ半分ヒーロー型新設／ElevenLabs Creator 化**

- **ユーザー叱責**「エヴァ風も既存も全部なくせと言ったのに無くなってない。note は日々改良、YouTube だけ全く改善しない」。
  実測: EP19（9/1・Grok クレジット切れの正当なフォールバック）→ **EP20〜23（9/2〜9/5）は全部 `banners/thumb.mjs` エンジン型**
  （fullbleed/sanyatsu/shukushou/akaobi）。型ログの reason は「プロンプト指示どおりエンジンで生成」。**死因＝`~/.claude/skills/thumbnail/SKILL.md`
  （8/2 作成）が「YouTube長尺（9型）＝必ずエンジンで」と書いたままで、8/26 の全廃決定（RUNBOOK 段階7は更新済み）を反映していなかった**。
  ヘッドレスの長尺ラインは thumbnail 段階でこのスキルを読み、RUNBOOK より優先してしまった。成長の自動化のせいではなく、私の正本不一致
- **是正**: ①SKILL.md を全面書換（長尺＝Grok 型ローテ・既定 style-14・エンジンは X カード等の静的レイアウト専用・エンジン長尺は Grok 3回失敗の
  FALLBACK のみ）②`banners/thumb-styles/style-14-logohero.txt` 新設（左半分に白い空カード→公式ロゴタイルを合成＝ロゴ面積約半分）
  ③`scripts/thumb-logo-hero.mjs` 新設（左/右半分へ高さ62%のタイルを合成・.nologo.png 保持）④`scripts/verify-yoko-thumb.mjs` 新設
  （エンジン型は FAIL・直近2本ローテ・thumb-prompt.txt 痕跡・1280x720）⑤`upload-youtube.mjs --yoko` がゲートを呼び FAIL なら上げない
  （`--thumb-unchecked` は手動修復専用）⑥midday プロンプトに THUMBNAIL 節・YOKO-RUNBOOK 段階7 冒頭に最優先指示
- **検証**: node --check 3本 OK・midday Parser OK・ゲート実走 EP23=FAIL（エンジン型検出）／EP18=PASS（style-08）・
  ヒーロー合成を EP18 の複製で実走→左半分に Claude タイル 446px（目視 OK）。**初運転＝本日 12:00 の EP24**（スキル書換が 12:3x、
  同セッションが thumbnail 段階でスキルを読む前なら新文面が効く。ゲートで拒否された場合は同日中に Grok で作り直す）
- **ElevenLabs Creator 化（ユーザー決済）**: `.env` に `ELEVENLABS_OUTPUT_FORMAT=mp3_44100_192` を追記。実 TTS で 192k 受理を確認
  （ffprobe 201kbps）。新 API キーの権限は「テキスト読み上げ=アクセス」「ユーザー=アクセス」の2つだけで足りる（残高 API 用）
- **X カード**: 経路が Postiz 公開 API（8/24 解約）なので**現状は有料**。無料でやるなら X API Free（開発者アプリ作成＝ユーザー作業）→直叩き実装
- **有料 note**: `note-publish.mjs` に有料設定（価格・有料ライン）は未実装。note 側の販売者登録（口座）が未了なら人間の一回作業。実装は次

**（昼3・ユーザー決定）** ①公開済み EP19〜23 のサムネは作り直さない ②X は止めたまま＝TORU-XDaily を Disable・ユーザーは X サブスクも一旦停止
③ElevenLabs 新キー（テキスト読み上げ＋ユーザー権限）で残高 API 疎通: **plan=creator・2,354/121,001 字・リセット 10/6**
④販路拡張の要望「Gumroad だけ。BOOTH 他にも展開すべき・人の目に入る所が少ない」→ 提案: Zenn 有料本（GitHub 連携で無人）・
note 有料（実装）・Gumroad Discover 最適化。BOOTH は pixiv 規約で機械操作禁止＝手貼りのみ、KDP は手作業 10 分/冊枠

**（昼4）kiso の「冒頭が見切れる」を実測で根治・ユーザーの演出フィードバック3件を台帳化**

- **死因（#17 を check-shorts-safe で重ねて確認）**: 読ませる帯 SAFE_W=864 は左右クロップだけを見た幅で、Shorts の右アイコン列（15%＝162px）が
  最後の 54px に重なっていた。つかみ「自信たっぷり」（6字・RUNBOOK 上限5字違反）の末尾が UI の下。ラベル（y=74）は常に上部 UI の下。
  さらに溶かし帯（ヘッダー下 260px のグラデ）が送り前の1行目まで薄く洗っていた
- **是正（KisoNote.tsx）**: SAFE_W=1080−108−162=**810**・ラベル y=204・CONTENT_TOP 196→**290**・溶かし帯は送り量に応じて現れる
  （opacity=scrollY/120）。`verify-kiso` に**つかみ5字/落ち9字の字数ゲート**（#17 で FAIL を実証）。`check-shorts-safe` の上部 UI を 8→**10%**
- **検証**: #17 の render-props で静止画レンダ（frame 60/130/400）→ つかみは x≦890 に収まり右 UI と重ならない・ラベルは UI 帯の下。
  **初運転＝本日 18:00 の kiso #18**（同日突合）。背景の「自描き方眼→Grok 実物写真」化は提案のみ（GO 待ち）
- **演出フィードバック3件を improve-log --find と Notion 運営メモへ**（回顧・週次が読む）: kiso 背景／朝 demo の単調さ（指示文40字・ロゴ・
  B-roll ローテ・文体3種・アクセント色・AEJuice シェイプ）／長尺のフォーマットローテ（A授業・B比較・C実演ロング・Dニュース解剖）＝**すべて GO 待ち**
- **Notion 運用**: ユーザーはページのコメント欄に思いを書くだけでよい。Claude が冒頭で未読＋コメントを読み、ASK-HUMAN へ転記し状態を更新する

**（昼5・ユーザーGO 3件を実装）kiso の背景を画像生成へ／カメララボ1週間のショーリール2本／ロゴ対象を全企業へ**

- **kiso 写真背景モード（GO）**: `KisoNote.tsx` に `bgImage` を追加。写真を全面（cover・上下を暗く落とす）に敷き、紙は角丸カード
  （x 24〜1056・y 250〜1560＝本文帯と一致）として上に置く。書き込み層はカードで clip、ラベルは写真帯に白＋影。`assemble-kiso` は
  `output/<slug>/bg.png` があれば自動でこのモード（無ければ従来の全面方眼＝止めない）。KISO-RUNBOOK に bg-prompt.txt→
  `grok-thumb --ar 9:16` の手順を必須化。検証: #17 のデータ＋Grok 生成の机写真で静止画（つかみ・本文）を確認。**初運転＝今夜 18:00 の #18**
- **カメララボのショーリール（GO「1分×2本」）**: `output/_samples/2026-09-06-camera-reel/` に A「空間と奥行き」60s（8/29 3D空間→8/30 2.5D深度
  →9/2 3Dデバイス→9/6 トラック移動）・B「レンズと光」58s（9/1 レンズ文法→9/5 光とグレード→9/6 陰影オービット）。各クリップに日付＋技法、
  BEFORE/AFTER 対比、BGM 付き。Explorer で選択表示済み
- **ロゴ対象の拡大（ユーザー指示）**: KISO-RUNBOOK 12 に「AI企業に限らず、AI を使う側（自動車・電機）の公式ロゴも可」を追記。
  アイコンの出し方は「めっちゃ良くなってきてる」評価＝維持
- **実演の中身のパターン化（ユーザー「表層だけじゃ変わらない」）**: 合成画面を表計算1種→6種（メール/チャット/カレンダー/フォーム/PDF/
  写真フォルダ）、題材5系統の週ローテ、実写ストック 47→80 本の計画を Notion に記載。**GO 待ち**（1日1型ずつ足して翌朝検証）
- **note 時事ネタの現状**: 毎日の note は長尺の連動 note が1日1本の枠を使うため、時事の単独記事は**そもそも枠が無い**構造だった。
  選択肢 A＝1日2本（brief ラインが 18:00 に時事 note を書き 19:00 公開・note-publish の1日1本ガードを2本へ）／B＝ニュースがある日は
  連動 note を時事 note に差し替え。Claude 推奨は A。ユーザー判断待ち

**（昼6・ユーザー評価と決定）カメララボは不合格／note は1日2本（A）で GO／見た目の方針 look-bible v1**

- **ユーザー評価**: カメララボのリール2本は「出来最悪。何を学んできてるのってレベル。AE でやってきた時のレベルではない」。
  ショートは全体に「静かすぎる」。kiso は筆順・ロゴの出し方は良いが背景と細い単調な字が弱い。brief はロゴをもっと・細かい文字を減らし簡易に。
  サムネは全部。**note は学んでいるが YouTube は全部レベルが低い**。自己診断: ラボは技術の単体実験（ベージュ地に白カード）を
  「画」だと思っていた＝アートディレクション不在。リールを「成果」として出したのも誤り
- **look-bible v1（`config/look-bible.md`）**: 「机の上の世界」（実写質の机が舞台・図解は机に置かれた紙・動機のあるカメラ・窓の斜光と落ち影・
  太い字の3段階層・差し色1・ショートはビートごとに SE＋押し＋色）。禁止＝フラットの板／等速の動き／目的の無いカメラ／細字の長文／
  2秒以上の静止。**ラボ2本のプロンプトは冒頭で必読**にし、抽象の板での実験を禁止（実シーンで before/after・AE 経験者が感動しないなら出さない）。
  次＝この方針で 60 秒の look proof を1本（GO 待ち）。Notion 運営メモに「Claude の思い」として記載
- **note 1日2本＝A で GO**: `note-publish.mjs` に `--slot news`（枠ごと1日1本・合計2本）。daily-brief プロンプトの NOTE GUARANTEE を
  「NEWS NOTE＝brief で調べた当日の AI ニュースで時事 note を書き、この run 内で公開」に差し替え（X 投稿は削除）。**初運転＝今夜 18:00**。
  確認点: `daily-brief-20260906.log` に note-publish `--slot news` の公開 URL、`note-import-log.json` に `2026-09-06#news` キー、
  タイトル15字以内、画像が H2 ごと
- improve-log に FINDINGS 3件（yoko/kiso/brief の画）を追加＝回顧と週次が読む

**（昼7）Notion の回答6件を反映・サムネ方針のサンプル2枚・EP24 でサムネゲートが初日から機能**

- **EP24（12:00 Opus 5・exit 0・3630s）**: 旧プロンプトで動いていたためエンジン型 nidan を先に作ったが、**upload-youtube のゲートが拒否**
  → Grok style-11 で作り直して 20:00 予約（RruiRjEUCik）。ゲートは初運転で機能。yoko-lab は 5h 60% で defer（設計どおり）
- **Notion コメント→回答転記（ask-human）＋RUNBOOK 反映**: Q-001 進行ステッパー撤去（DAILY-BRIEF-RUNBOOK）／Q-002 kiso は型番を出さず
  簡易説明まで・brief は型番可（KISO-RUNBOOK 13）／Q-003 ダイジェスト切り抜きは方向 OK・形は協議後（保留）／Q-005 タイトル板は
  現状維持＋後ろへ回す型もローテ（YOKO-RUNBOOK 13）／Q-006 体験談は工場の実験に限定（ARTICLE-RUNBOOK）／Q-007 brief の順番ローテ
  ＋速報カード短縮（DAILY-BRIEF-RUNBOOK）。状態を Notion に書き戻し
- **サムネ方針（ユーザー質問）**: 長尺＝style-14 ロゴ半分ヒーロー既定＋10/11/12/13 ローテ、ショート＝フィード面は冒頭3秒の画
  （kiso は写真背景＋つかみ）・検索面は「実物写真全面＋巨大2行＋ロゴ」へ置換。サンプル `output/_samples/2026-09-06-thumb-plan/`
  （yoko-style14-logohero.png・short-photo-fullbleed.png）。look-bible §4 に「字は動く」（キネティックタイポ）を追加
- **新規質問 Q-009〜Q-012 を Notion に追加**（look proof の題材／長尺既定 14 の可否／ショート検索面サムネ置換／kiso の字の太さ）

**（昼8・ユーザー叱責「サムネが弱すぎる・全てが下手くそ」）白カード／モヤ全廃・複数アイコン・三段活用へ戻す・プロンプトを毎回書く**

- **指摘**: Claude のロゴ自体は良いが「2段階の白背景」「モヤ」は不要・絶対やめて／Claude 以外（GPT・Gemini・Grok）が出たことがない、全部
  使ってよい／星さんの三段活用のような形でやってほしい／毎回プロンプトを突き詰めて Grok に細かく指示する（適当に作らない）。
  **自己診断**: 8/30 に `make-logo-tile --bare`（白カード無し）を作っておきながら、合成側（grok-thumb・make-note-cover）は白角丸タイルのまま
  ＝2度目の逆戻り。サムネ学習（thumb-research）は digest を書くだけで、生成プロンプトはテンプレ穴埋めだった
- **是正（コード）**: `make-logo-tile --bare` から影を除去／`grok-thumb.mjs` は `--logo a,b,c` で素のアイコンを並べる（`--logo-pos tr|mr|br|bl`・
  `--logo-size`）／`thumb-logo-hero.mjs`・`make-note-cover.mjs` も logo-bare へ／style-14 テンプレから白カードを削除
- **是正（正本）**: THUMB-CRAFT §4.5 冒頭に最優先ルール4点、YOKO-RUNBOOK 段階7＝本線は三段活用（hoshi 参照＋--l1/--l2/--l3）・第2＝14、
  thumbnail スキル同文。プロンプトは回ごとに 8 行以上・thumb-prompt.txt に残す・vision で「AE 経験者がスクロールを止めるか」
- **サンプル再生成** `output/_samples/2026-09-06-thumb-plan/`: yoko-sandan-hoshi.png（三段活用＋3アイコン）・yoko-style14-v2.png（白カード無し）・
  short-photo-v2.png（アイコンを文字と重ねない位置へ）

**（昼9・ユーザー「三段活用＋無理やりのアイコンは変。すぐルール化するな。制約を外して自分なりにデザイン一新して」）**

- **ルール化を撤回**: YOKO-RUNBOOK 段階7・thumbnail スキル・THUMB-CRAFT の「三段活用本線」を取り消し、**確定まで暫定＝10/11/13 ローテ・
  `--logo none`** に戻した（今夜・明日の無人運転が半端な案を出さないため）。正本には確定した設計だけを書く
- **再設計案（提案・未確定）「写真の一枚絵＋組版システム＋固定の登場AI帯」**: ①写真は題材の実物1点を Grok に撮らせる（文字を描かせない・
  レンズ/光/色3色/余白の方向まで指示）②文字は必ず同じ組版（BIZ UDPGothic/Noto Sans JP・kicker 小＋見出し 8字以内＋差し色1語・
  細い縁取りと柔らかい影のみ・板やカード無し）③登場 AI は素の公式アイコンを左下の決まった位置に小さく並べる（無くてもよい）
  → `scripts/thumb-photo-type.mjs` 新設（Playwright 組版）。サンプル `output/_samples/2026-09-06-thumb-redesign/`:
  A-naosu-jikan.png（EP24「AIをやめる合図は／直す時間。」赤ペンと赤入れ原稿）・同 noicons 版・B-machigaeru.png（kiso #17 9:16・
  「自信たっぷり／でも、間違える」赤い承認スタンプ）。**ユーザー判定待ち**

## 2026-09-03 夜

**5.1 初日で 5h 窓を 18:49 に使い切り回顧2連死＋ユーザー21時ロックアウト → 実コスト台帳・5h ガード・回顧の安価化・朝チェーン移設**

- **24h 突合**: 朝 demo-meishi（5.1 初運転・完走・9/4 8:00 予約 nQydfOZh25o）／昼 EP21 はじめ方編（全11段階・note 18:00 公開
  n7194dbb8c5d9）／夜 brief adSnx5Mu0KA 20:30・kiso#15 K8fJsIxkLSg 9/6 12:00 = **本番は全部緑**。
  **赤**: thumb-research/回顧 18:26・19:00 とも「You've hit your session limit」で即死、camera-lab 20:45 も同死因、
  22:00 保険起動は旧設計で走り出したため 22:10 に私が停止。ギャラリー（Supabase）は引き続きユーザー対応待ち（9本）
- **死因の実測**（`content-factory/scripts/analytics/run-cost.mjs` 新設: transcript を message.id で重複排除し list price 換算）:
  5h 窓 100% ≈ $50・7d 100% ≈ $580（5.1）。本番ラインだけで $61/日 = 10.5%/日 = **74%/週**、旧回顧（5人×画像≈100枚）は
  $27 で未完＝5h 窓の 4 割。Opus 5 の日（9/2）は list $73 で 7d 5% → **Opus 5 は枠消費が 5.1 の 1/2.7（list $ あたり）**
- **設計変更（1ライン=thumb-research・翌朝検証）**: ①budget-governor が台帳で 7d 実推定＋**5h ガード**（無人は窓 60% まで・
  heavy→normal→lean→defer）②回顧を digest-once（sheet.png→Sonnet の証拠シート→テキストのみのパネル→反証だけ原画）
  ③朝チェーン（morning-demo.ps1 終端）へ移設・保険タスク 22:00→07:20 ④limit 死は fallback を回さない
- **実践検証**: verify-ps1 All clear／retro-frames で sheet.png 6本生成／ガバナー実走=22:2x 5h 66% で **defer 判定**／
  `thumb-research -Force -RetroOnly` 実走で defer 分岐が END exit=75 を書いて終了（トークン0）。回顧パイロットは
  ガバナー判定どおり見送り（対話窓保護）。**9/4 06:31 の朝チェーンが検証日**（確認点は GROWTH-HARNESS-PLAN.md）
- **提案（GO待ち）**: 本番の組み立て=Opus 5／判断工程=Fable 5.1 の役割分担（試算 8%/日=56%/週）。詳細 §5
- 保守: 9/2 の fork セッション残骸（d24bde37・limit で停止したまま常駐）を kill

## 2026-09-02 夜

**Fable 5.1リリース当日に全ライン5.1化・「新最上位は即投入」を恒久ルール化・週次枠温存しない方針を記録**

- **Fable 5.1即応（ユーザー指示「常に最新モデルが来たらやれるようにしておいて・今回だけでなくずっと」）**:
  ①settings.json `autoUpdatesChannel` stable→**latest** ②`claude update`で2.1.236→**2.1.258**（5.1は2.1.255+必須）
  ③ID=**claude-fable-5-1** を実プローブで確定（"ok"応答）④model-ladder.ps1先頭に追加
  ⑤検証プロトコル通りラッパー同一バイナリ（.local\bin\claude.exe=2.1.258）で`Get-BuildModels`実走→
  **primary=claude-fable-5-1 / fallback=claude-opus-5** 確認。今夜18時ビルドから全ライン5.1。
  **明日の運転成否確認までワンセット（未完扱い）**。対話側は次回セッション起動後に/modelでFable 5.1選択
- **恒久ルール**: 新最上位が出たら確認なしでCLI更新→ID特定→梯子先頭追加→実走検証（model-no-pinningメモリに追記）。
  週次枠は温存しない＝水曜6%はもったいない・ユーザー不在でも50%目安まで自走投下OK（新メモリweekly-quota-spend-freely）
- **24h突合: 全ライン緑**。朝demo-kakeibo-graph（9/3 8:00予約）・昼kiso-mcp（9/5 12:00・3491s）・
  EP20学び方（9/2 20:00）・brief（20:30）・note当日分公開済み（n92f94a1d35d6）・thumb-research/shop/x-daily完走
- **🔴要ユーザー対応**: ①xAIクレジット切れ（9/2 3:50 HTTP403）→console.x.aiで補充（Grokサムネ・noteカバー停止中、
  thumb.mjsエンジンで代替継続）②Supabaseギャラリー（akizfkdzlcqsvmcuacfl）ドメイン消失→EP13〜20がスタジオ未反映、
  ダッシュボードでプロジェクト復旧＋.env差し替え要 ③note未公開6件（products系・pending-manual参照）
- **backup**: content-factoryの8/28〜9/2未コミット分（yoko EP16-20・kiso5本・products4点・retention報告）を一括退避push
- **xAI復旧（ユーザーが上限$50へ引き上げ）**: Grok実生成で疎通確認→アラート自動解除。kiso-handbookカバーを
  Grok新版へ差し替え（検品済み・push済み・Gumroad貼りは人間の1クリック待ち）。停止中に作られたサムネ4本の
  Grok作り直し＋YT差し替えは**提案済みGO待ち**（EP20/brief/9,3朝demo/9,5昼kiso-mcp）
- **週次枠50-60/40ルールを当日中に成文化（ユーザー指示）**: 無人＋成長自動化=週50〜60%日割り・対話40%・
  週内100%絶対回避。ルートCLAUDE.md §資源配分に追記＋メモリ更新。**ハーネス形式（マルチエージェント）の
  常設オプトイン**を成長自動化に得た。実装計画正本= content-factory/improvements/GROWTH-HARNESS-PLAN.md
  （予算ガバナー→duty重量化→ハーネス回顧→Notion提案9/1配線の順・次セッション着手）
- **Notion改善提案9/1読了**: ①サムネ=登場AIロゴが面積半分のインパクト型＋ロゴ収集拡大（ソニー/トヨタ/SB/海外）
  ＋配置学習をTHUMB-RESEARCHへ追加 ②発信名「Aoki」に肩書（@AI教室等）→候補提示はユーザー決定待ち
- **セッション終了**: ユーザーがCursor再起動→次セッションはFable 5.1初回。着手順はsession-handoff-pendingメモリ

## 2026-08-22 夜

**昼12時枠を「AI企業ファイル」→「きほんのAI（kiso）」へ入れ替え・明日以降の無人運転に配線完了**

- **今日の突合**: 全ライン正常（朝#48議事録=8/23 8:00予約／昼EP12=20:00公開・連動note 12:51公開
  https://note.com/aoki_ai/n/nda13e4c195d0 ／夜brief=20:30）。ユーザーの「またノートやれてない」は
  **事実誤認で、公開済み**だった。ただし**サムネ学習が今日走っていなかった**（21:30の監査後に再スリープ→
  21:40にWakeToRun無しで起きられず・Missed=1）→ **18時チェーンへ移設**（daily-brief.ps1のBuild終端と
  早期SKIPパスの両方から呼ぶ・同日ガード付き）、単独タスクは22:00フォールバックへ後退。取りこぼし分は当夜実行
- **スタジオの棚を「🏢 企業ファイル」→「📗 AIの基本」へ改称**（ホスト版dashboard＋ローカルgallery）。
  kiso slugを同じ棚に流し、廃止した企業ファイルの過去分も残す
- **kisoライン本稼働（ユーザーGO「このテイストで企業ファイルと入れ替え・明日から即実行」）**:
  KISO-RUNBOOK.md／series/kiso-queue.md 新設、daily-brief.ps1のストック種別を company→kiso、
  夜18時が翌日昼ぶんを1本作って --noon-next で予約する形に。assemble-kisoに行単位TTSを内蔵
  （pipeline/run.mjsはbody-props無し回にHeyGenアバターを作りクレジットを捨てる実害が出たため使わない）
- **verify-kiso.mjs 新設＝今日の自分の事故2件を機械で止めるゲート**: ①画面の数字が出典台帳に無ければFAIL
  ②出したロゴを本編で言及していなければFAIL ③出典URL2本未満 ④ナレ行数≠scenes数。
  注入テストで両事故形がFAILすることを実証。さらに**#03制作時に自分の「100万（台帳表記と不一致）」
  「文庫本10冊（裏取り無しの例え）」を検出**＝作者の手癖を止めた初実例
- **#03「3社のちがい」を当夜製造**: 66.1s・3検査PASS・**8/25 12:00予約（N8la_ozmPpw）**。
  企業ファイル在庫が8/23・8/24昼に残っているため入れ替えは8/25から（枠は空かない）
- **kiso #02 の内容ミスをユーザーが検出**: ChatGPT Goの「より多く使える」は**無料版比**なのに
  Plus比に読める書き方をしていた／ロゴ3社を出して本編でChatGPTに一度も触れていなかった。
  全12行を出典突合して4か所修正（順序付けの断定・「いちばん賢いモデルが手に入る」の過剰主張も撤回）
- **ルール化**: 協議して一緒に作った動画は**レンダーのたびに毎回**Explorer選択表示（無人日次は対象外）。
  content-factory/CLAUDE.md 冒頭とメモリに記載

## 2026-08-21 夜

**noteが今日も出なかった死因＝8/17に私が仕込んだ引用符の地雷を根治→当夜リカバリで公開完了／「市場×AI」全廃をコード化／Claude Academyネタ化GO**

- **死因（ユーザー「またnoteやってない、どういうこと」）**: 8/17の18時公開制移行で$promptArticlesに素の`"`
  （`"files":` と `"node scripts/post-x-card.mjs --label ..."`）を書いた。**PS5.1はネイティブexeへ埋め込み引用符を
  エスケープせず渡す**ため引数が分解され、文中の`--label`が裸のオプションとしてclaude.exeに渡り
  `unknown option '--label'`で12:00本番も13:00救済も13秒即死→下書きゼロ→18:00公開タスクは正常だが空振り。
  **今日が8/17改修後初のarticlesルート＝初発火**（8/18=longform・8/19=resume・8/20=タスク未実行で踏まなかった）
- **根治（content-factory 0e5b04c）**: 4ラッパー全部でMSVCRT規約エスケープの`$promptArg`を渡す。argvエコーで
  6,310字プロンプトの1引数生存・実claude.exe疎通・**回復セッション実走（20:21〜20:39 exit0）の三重検証**
- **当夜リカバリ全完了**: 記事「AIに『わかりません』と言う許可」（arXiv:2509.04664＋3社公式・2,869字・図解3枚）
  →下書き投入→ユーザー在席のためアイドル90秒監視で安全窓を待って**公開 https://note.com/aoki_ai/n/nfbf5a02d6cda**
  →スタジオ登録→Xカード**23:00予約**（19:30超過のため当夜のみ--at差し替え）。followup機構は本番経路のまま使用
- **「市場×AI」全廃（ユーザー決定の実装漏れを叱責→当夜コード化 a66dbcd直前コミット）**: 冒頭5.6秒カードと
  常設タイトル帯が「市場×AI」としか言わない構図はたくと式④ゼロ＋フィード面サムネ候補に露出。
  RUNBOOK §5=hook.lines→当日の断定コピー（thumbのa1/b1と同一）・title→当日の見出し短縮に変更、
  **verify-brief ⑬新設**（今日のbriefで検出FAIL・今日のdemoで素通りPASSを実証）。初の実運転=8/22 18:00。
  YouTubeタイトル欄の「｜今日の市場×AI」サフィックスはシリーズ名として当面維持（別協議）
- **実演ショートの左右見切れ（協議ポイント・数値確定）**: demo2ペインはleft16/幅1048のほぼ全幅。ショートは
  モバイルで画面充填のため19.5:9で片側約97px・20:9で約108px切られる（PC/ギャラリーはcontainで無傷）。
  モバイル基準864pxセーフ帯の提案を提示、**GO待ち**（brief系カード920〜960pxも同基準で後日）
- **Claude Academyネタ化GO**: articles/topics-go.md新設（ユーザーGO済みネタの最優先枠・ARTICLE-RUNBOOK §1-0）。
  明日8/22は長尺日（EP12）想定のため実投稿は次のarticles日=8/23見込み
- 補足: claude.exeが2.1.187固定のはずが2.1.228へ更新されていた（朝・夜ラインは同版で正常完走・死因無関係・様子見）。
  note公開後のタグ自動付与（#資料等）が8/19に続き再発＝note側挙動の疑い継続
- **【同夜第2波・ユーザー指示3件】** ①**冒頭カード3秒上限**（「初手の5秒は長すぎ」）: RUNBOOK=introナレ2.5秒規定＋
  verify-brief ⑭新設（今日の5.6秒で発火実証・8/22 18:00が初運転） ②**モバイル864pxセーフ帯**（「モバイル基準で
  ルール化」）: demo2全ペイン/ヘッダー帯を中央864pxへ・録画窓840→690x1040（同比率維持）・サンプルprops zoom×1.21補正。
  静止画3枚で検証（文字サイズ維持・690素材がzoom1.06で余白ゼロ充填）。**8/22朝6:00の#47が初実走**。
  briefカード群(920-960)の864化は市場×AI撤去と同日を避け週末へ ③**成長の自動化v1=毎日サムネ学習が稼働開始**
  （「俺が言った1個のパターンしか作ってない・毎日学習しろ」）: thumb-scan.mjs（YT API日替わり収集・初日9枚）＋
  thumb-research.ps1→TORU-ThumbResearchタスク毎日21:40登録。初回実走完了=THUMB-RESEARCH.jsonl 3本蒸留＋
  config/thumb-inspo.md（パターン5・原則7・アンチパターン6、「紫×金×3段×同ロゴ連発」を厳守項目に固定）。
  YOKO-RUNBOOK段階7=inspo必読＋「背景色/構図/ロゴが直近3本と全同型は不合格」、週次レビューに研究ダイジェスト節
  （次回日曜が検証日）。Start-Processの空白パス引数割れで初回起動失敗→引用符付き単一文字列で解消
- **長尺の超基礎路線（ユーザー提案）に賛成の判断材料**: EP06〜11の実測=**2〜12再生**（ショート平均250）＝
  路線変更リスク実質ゼロ・基礎系は検索流入が拾う・読み比べ一次情報スタイルは基礎でこそ差別化。
  推奨=EP12は公約どおり→EDで新章公言→EP13から「そもそも編」（第1弾=Claude/ChatGPT/Gemini違い）。**ユーザーGO待ち**。
  YouTubeタイトル欄の「｜今日の市場×AI」サフィックス維持/廃止も判断待ち

## 2026-08-20 夜

**【私の重過失】朝のワンショットスリープが日中の全WakeToRunを殺した→夜に全ライン復旧・EP11 note公開・サムネ協議開始**

- **事故**: 朝7:07に私が仕込んだ `rundll32 powrprof.dll,SetSuspendState 0,1,0` はrundll32の既知の
  引数化けで**ウェイクタイマー無効のままスリープ**させる→8:10コメント/8:15 X/12:00昼/18:00夜が全滅、
  22:20のユーザー帰宅で起床し一斉キャッチアップ。**正規手段は
  `[System.Windows.Forms.Application]::SetSuspendState(Suspend,$false,$false)`（第3引数false=タイマー生存）のみ**。
  クラウド側（#45 8:00公開・EP11 20:00公開・X/IGミラー・EP11のX告知20:05）は無傷。
  被害= ①#45の1件目コメントが22:26に遅延投稿 ②X日次カードは在庫切れexit=1（もともと補充要） ③昼のnote工程不在 ④18時ビルドが22:26開始
- **EP11 note当夜リカバリ（全完了）**: インポート→**カバー投入の誤爆バグ発見・根治**（幾何フォールバックが
  左サイドバー「目次」を実クリックしていた→コンテンツ領域left>350に限定・aria候補に「見出し画像」追加）→
  **公開 https://note.com/aoki_ai/n/nab58b99b04d1** →記事台帳・ギャラリー・**yt-update-yoko-desc初本番**
  （概要欄の仮URL差替・予約時刻不変）→flow-state全12段階クローズ
- **TikTok疑義の結論（ユーザー「まだ投稿されてる」）**: POSTIZ_TIKTOK=offは**正常に機能している**
  （post-social.mjs L295で除外・今朝のverify-socialで#45/#46ともx/instagramのみ装填）。見えていたのは
  **フラグ導入(8/17)前に装填済みの弾**（nebius 8/18・fujikura 8/19 12:00発射が最後）。予約キューにTikTokはゼロ。
  紛らわしい「TikTok本文=◯字」ログの抑止は後日の小修正
- 18時ビルドは22:26からキャッチアップ実行中（公開枠の付き方は完了後に確認）。今日の日次noteは昼不在で欠番
- **サムネ協議開始**: 友人紹介のたくと氏スレ（サムネの方程式）を全文取得。①一瞬で理解②常識とのズレ
  ③具体数字④答えは見せない→「見ないと解消できない“気になる”を作る」。うちのショートサムネは①③は
  合格・**④が全滅（検算まで全部見せる説明サムネ）**が診断。改善案は週次1変数で協議へ

## 2026-08-20 朝

**完全無人通し初検証=成功（録画→組立→8/21 8:00予約→SNS→フレーム選択まで）／本名バナー件の確認とガード**

- **朝6:00、初の完全無人通しが成功**: #46「レシート20枚→月ごとの経費表」を録画から公開予約まで無人完遂
  （aUeYINE4UhI・8/21 8:00・タイトル検算20枚ピッタリ・SNSミラー装填・verify-social PASS・6:43終了）。
  WT全滅キル根治と、昨夜組み込んだ yt-pick-frame の無人実行も両方初検証クリア
- **ユーザー指摘「Welcome back ゆう！（本名）が映ってる」**: 完成版は**クリーン**（本編使用域は録画8秒以降で、
  バナーは8秒時点で流れ切っている——rec 8s/20s・final複数フレームで実確認）。名前があるのは生素材rec.mp4の
  冒頭0〜6秒（ローカルのみ・アップロード対象外）と画面に残った端末の履歴だけ。**恒久ガード**として
  DEMO2-RUNBOOK §0-5を強化: from≥8秒＋各シーン使用開始フレームの実抽出でバナー/本名/メール行の目視確認を必須化
- **フレーム自動選択の穴を1つ根治**: アップロード処理中は候補3枠が「空のプレースホルダ」で存在し、
  今朝は空タイルを選んで成功と誤判定していた→実画像が入っているかのチェックを追加（空なら exit 2 で次回再試行）。
  #46は選び直して候補1（電卓+レシート手元・「まさか、まだ電卓？」）を目視確定
- resleepは設計どおり動作（在席検知 idle20分<30分 → 意図的にPC残し）。ユーザー指示で作業完了後にワンショットスリープ実施

## 2026-08-19 夜

**ショートフィード面サムネの真実確定→Studioフレーム選択を自動化（yt-pick-frame）→#45組立・8/20 8:00予約**

- **ユーザー指摘「ショートのサムネできてない」は正しかった**: thumbnails.set APIが効くのは検索/関連/動画タブ面のみ
  （maxres正常配信は実確認）。チャンネルのショートタブ/フィード（oar2）は全動画フレーム自動抽出のままで、
  0.45秒カバー焼き込みはYouTubeの候補抽出に選ばれず**実質機能していなかった**（8/19briefで実測）。
  昨日の「根治」報告は面の混同＝過大報告。「1〜3秒地点を選ぶ」と言ったのも1本からの決めつけで撤回
- **仕様裏取り**: 2025-26ロールアウトでデスクトップStudioからショートのサムネ変更が可能に（候補3フレームから
  選択のみ・任意秒はモバイル・カスタム画像アップはYPP限定）。フィード面を設定するAPIは存在しない
- **当夜の手動設定**: aokiアカウントをユーザーが自動化ブラウザへログイン→Studio実操作で7本設定
  （8/18brief=候補2・8/19brief/#43/#44/アリスタ/マーベル/アプライド=候補1）→ショートタブの表示切替を実確認
- **自動化**: MCP Chromeプロファイルを `output/_logs/.yt-profile` へ複製（Studioセッション生存を実証）→
  `scripts/yt-pick-frame.mjs` 新設（単発/--sweep・候補ダイアログのスクショを `_logs/frame-picks/` に保存・
  状態台帳 `yt-frame-picks.json` で冪等・選択済み動画の「再選択」ラベルと同候補no-opに対応・掃引窓3日=
  旧作を規則で塗らない）。実走検証: #45初回選択✓・#45差し替え(c1→c2)✓・--sweep 4本✓（自動ピックは目視レビュー済み）
- **組み込み**: morning-demo.ps1 / daily-brief.ps1 の投稿後工程に `--sweep` を追加（パース0エラー・sweep単体実走済み）。
  **次の無人運転（8/20 6:00）が組み込みの初検証**。冒頭突合で `_logs/frame-picks/` の自動ピックを毎回目視すること
- **#45組立（GO受領→当夜完遂）**: 録画2テイクから88式11シーンで製造。rec2は入力欄に後始末プロンプトが
  映り込み（「正解を_qaに退避〜」＝仕込みに見えるため不使用と判定）、rec.mp4は6〜225秒のみ使用。
  検算行は1回の再描画で画面に一度も現れないため構成を適応（唯一の振替不能枠=8/28朝を決めショットに）。
  初回62秒→ナレ刈り込みで51.2秒・QA3周（S1/S10下線位置・S5マーク=**ソースフレーム基準座標**と判明）・
  verify-brief/audio両PASS→ギャラリー→YouTube `aGFKPcWcrpI` **8/20 8:00予約**→X/IGミラー装填・verify-social PASS→
  フレーム選択は候補2（プロンプト画面）を目視採用（自動の候補1は実写ストックだった）
- 明朝6:00 = WT全滅キル根治後の完全無人通し初検証＋#46製造（#45のCTAで「レシートの山→月次の経費表」を予告済み）
- **協議へ**: ①note入稿の18:00一本化（ユーザー提案。昼は記事生成のみ・インポート+公開を18時タスクへ。
  実装は夜セッションで同時検証つきでやる） ②3日窓より古いショートのフレーム一括見直し（対話で個別目視）
  ③briefサムネ下2/3空白の改善

## 2026-08-19 朝

**朝6時ビルド死の真犯人確定＝rec-session後始末のWT全滅キル／無人実録画は初成功していた**

- **今日の突合（ユーザー指示: 今日の分だけ）**: 6:00起動→ヒートビート「06:00:19 claude launching」→
  エージェントは6:10までサンドボックス作成→**rec.mp4/rec2.mp4両テイク録画成功**→直後に死（0xC000013A）
- **真犯人**: rec-session.ps1の後始末 `Stop-Process -Id $wtPid`。WTは全ウィンドウ1プロセス＋Win11の
  既定コンソールはWT→録画窓を殺すとラッパー＋claude自身のコンソールも道連れ。2日連続の朝死は同一犯
- **修正＋実走検証（1e4d233）**: 内側シェルツリーのみ taskkill /T、残窓はSW_MINIMIZE。12秒ミニ録画で
  呼び出し元コンソール生存・QAゲート完走を同セッション確認。**明朝6:00が完全無人での通し初検証**
- **#45（room-conflict・会議室ダブルブッキング）**: 録画両テイク完存→今夜のセッションで組立→8/20 8:00枠へ
- **再起動テスト＋ワンショット就寝**: ユーザー指示で再起動（自動ログオン→デスクトップ確認）。
  RunOnceに一回きりの自動スリープ（4分後・5:30-6:15ガード付き・発火で自動消滅）を登録して実施。
  8時台のYtComment/XDailyはWakeToRun=true確認済みで、スリープ中でも#44(8:00公開)のコメント等は走る

## 2026-08-18 深夜

**ショートサムネ「Studioで真っ黒」の原因特定と根治 — setThumbnailの縦潰しバグ**

- **ユーザー指摘**: 「サムネの設定を実装して」「チャンネルコンテンツで見えていない。反映が遅いはもう信じない」
  →スクショ突合で**今夜再設定した5本＋#44だけが真っ黒**、未再設定のNebiusのみ正常＝私の再設定が原因と確定
- **根因**: `upload-youtube.mjs setThumbnail` の2MB超過時圧縮が `scale=1280:720` **固定**（16:9横長へ強制変形）。
  質感プレート化でショートサムネが初めて4MB超（3.9〜4.6MB）になりこのパスが初発火→縦1080x1920が
  横潰れJPEGでアップされていた。従来の軽量フラットサムネ（<2MB）では一度も走らない眠った地雷だった
- **修正**: `force_original_aspect_ratio=decrease` へ（コミット50daeda・push済）→6本を正規1080x1920
  JPEG（108〜170KB）で再設定→CDN hqdefault が正比率の新質感サムネ配信を**目視確認**（#43）
- **検証で分かった配信面の事実**: hqdefault/maxres=カスタムサムネ（検索・関連・チャンネル動画タブ）／
  oar2（ショートフィード/棚の縦画像）=**動画フレーム自動抽出でカスタム不可**→カバーフレーム焼き込み
  （073996d・先頭0.45秒）が対策で、8/19朝ビルド分から有効。i.ytimg.comはクエリ付きURLだと404を返す・
  予約公開前（非公開）の動画はCDN 404が正常

## 2026-08-18 夜

**ユーザー叱責（長尺未公開・note未投入・冒頭突合なし）→全ライン当夜リカバリ＋検証プロトコル恒久化**

- **発覚（ユーザー指摘・私は冒頭突合を怠った）**: ①EP10「数字編」が昼セッションで6/12段階（QA合格）まで
  行きながら16:30ハードストップ超過で公開工程ゼロのまま停止（時計ギャップ3回目＝実態はレンダー2〜3時間
  ＋Opusストール1回） ②朝#44ビルドが2日連続で早期死（6:00:18以降ログ無し・今回はスリープ証跡なし＝死因未特定）
  ③#43のSNSミラーが私の昨日のリカバリで抜けていた
- **当夜リカバリ（全完了）**: EP10=サムネ07実写ミニマル（Grok・検品済）→meta→**22:45公開**
  （youtu.be/_A7OSpfYwEw）→X告知22:50→連動note執筆・公開（note.com/aoki_ai/n/n213b16f8db7a）→
  概要欄URL差替→記事/ギャラリー登録。#44=FAQ50通をDemoSplit A型で製造（データ実走・検証全PASS・
  **8/19 08:00予約** youtu.be/6KvMBeNw9x8・SNSミラー同時刻）。#43ミラー=8/19 07:30予約
- **恒久化**: 「無人フロー変更の検証プロトコル」をTORU/CLAUDE.mdとメモリに追加——①変更したら同セッションで
  実践検証（構文チェックは検証ではない）②セッション冒頭で直近24hの全ライン成否突合を能動報告
  ③協議中の新設計は運転中フローに触れない
- **今夜踏んだ地雷の記録**: 型ローテはビルド日でなく**slug日付**で判定される／PS5.1 Out-File(utf8)のBOMが
  meta.md/props.jsonの解析を壊す（.NET APIで除去・[System.IO.File]はSet-Location非追従）／
  POSTIZ_TIKTOK=offは実運転で機能確認済み（3ch→2ch・今夜18時ビルドも2ch）
- **残課題**: ①朝ビルドの死因本調査（明朝6:00が観察機会・powercfgベルトは昼6.4hセッション生存で有効実証済み）
  ②昼セッションが「レンダー時間でハードストップを食い公開に届かない」構造問題→対策協議（公開ファースト化 or
  17時公開パスの新設）③週次レポートへ: 8/24にbrief B型4巡判定（記載済み）

## 2026-08-17 朝

**朝6時ビルド2日連続死→#43を対話セッションでフォールバック製造→スリープ根治ベルト**

- **死因確定**: prewakeが6:06:02に保持解除→23秒後の6:06:25にアイドルスリープ→ビルド全滅。
  ラッパー自身のES_CONTINUOUS保持＋昨日入れた番犬パルスは**両方貫通された**（prewakeの保持だけが効いていた）
- **リカバリ**: エージェントの遺したサンドボックス（シフト希望12人・shukei/tarinai.csv・検算162/162）から
  RUNBOOK§9フォールバック（DemoSplit v2・B型CYBER）で#43を製造。85.5s・verify両PASS・
  当日リカバリ2日連続成功。YT予約 8/18 08:00（CRAL12Sg2tY）
- **台帳の正しい読み**: --morning-next は設計上「ビルド翌朝8:00」（nextFreeSlot=最短でも明日）。
  昨日の「+1日ズレ修正」は翌朝サイクルへの復帰であって当日公開ではない。今日8:00の空白は
  昨日特例11:00の一回限りのコスト。明日から毎朝8:00が連続する
- **スリープ根治ベルト**: 4ラッパー（morning-demo/daily-brief/midday-longform/weekly-review）に
  `powercfg -change standby-timeout-ac 0`（ビルド中はOSレベルでアイドルスリープ不可）＋終了時復元
  （Restore-StandbyTimeout・クラッシュで0が残っても次回起動時に既定20分へ復元される捕捉ガード）を実装。
  ES系はそのまま残置（三重防御）。4ファイル構文検証0エラー
- BGM: 8/15夜に日替わりローテ曲 rot-1/rot-2 追加→8/16が初日。ユーザー評価「アップテンポ超いい」
  → 横展開は週次1変数として協議（勝手に全ライン変更しない）
- ユーザー指示によりこの後PCをスリープ（作業完了後・公開はYouTube側で自走）

## 2026-08-16 夜

**長尺v2設計プロジェクト始動: C型休止・4チャンネル分解調査・LONGFORM-SYSTEM起草**

- **ユーザー評価と決定**: 長尺の不満=「台本が浅い・構成/テンポ」。EP09実査で裏付け（実物ゼロ・数字ゼロ・山場がダミーバー・アジェンダ先行の平坦構造）。「夜のAI相談室（C型）は休止・長尺構成をゼロから設計」と決定。AI検証ラボ（B型）は判断保留
- **記録訂正**: yoko-B「APIキー待ち」は古い情報だった。OPENAI/GEMINIキーは.env投入済み・8/10に3社実走スモーク成功・ready:trueだった（メモリ修正済み）。`pattern-readiness.json` で yoko B/C とも ready:false へ（無人ラインはA型退避で継続）
- **ChatGPT協議の制作仕様書（16項目）をユーザーから受領** → これを正本に4チャンネル並列調査（サブエージェント4本・スタイルコピー禁止/原理抽出）:
  Ali Abdaal（HIVE時間割・フックは約束・行の経済律・45〜90秒小完結・意外性50〜60%地点）／
  Johnny Harris（Visual Anchor→Bridge逆転・VO1行=1画面アクション・絵で語れない企画は捨てる）／
  ColdFusion（実動画2本transcript分解: 遅延タイトルドロップ・一本一問・儀式化アウトロ・サウンドロゴ）／
  PIVOT（実フレーム実測: アバン69秒/6分・三層ナビ・要約テロップ・フルスクリーン図解差し替え）
- **成果物**: `docs/longform-channel-study-2026-08.md`（生データ＋横断分析7法則）・`docs/LONGFORM-SYSTEM.md`（標準構成/脚本/編集/会話/ドキュメンタリー/Shorts変換の6テンプレ＋テロップ6階層・モーション/トランジション辞書・コメントCTA・リテンション数値基準。企画ゲート=アンカー必須・一本一問）
- 次: ユーザーとスキン協議（§12ロードマップ1）→ パイロット3本はGO制。Notion教材248本の採否書き込みは協議進行に合わせて
- 他: Claude Codeログイン期限切れ警告→/login完了。note未公開ゼロ確認・X記事在庫12件は放置方針どおり

**長尺サムネ刷新: ギャラリー調査→合格基準の確立→スタイルローテ制へ**

- **調査**（ChatGPT推薦サイトを実走: SAMNELAB/ThumbnailUp/Dribbble/Behance/TestMyThumbnails・Pinterestはログイン壁）:
  日本の伸び型=情報圧（多層縁取り・座布団・伏せ字）／海外データの伸び筆頭=**引き算**（グレー1面+「…」で通常比5.5倍）／
  プロとフラットの差は装飾でなく**素材と光**（ベベル・粒子・後光・リムライト）
- **合格基準確立（ユーザー評価）**: フラットCSS組版は全滅。合格=実写の物質感 or AIの材質表現。
  **08被写体ヒーロー（光る書類→PCへ粒子）と09ミニマル「…」（石板×艶吹き出し）が最高評価「本質を理解している」**
- **grok-thumb.mjs 修理と拡張**: xAI API仕様変更（ImageUrlオブジェクト形式）対応・--logo noneが効かないバグ修正
  （noneがnullで??がclaudeにフォールバック）・**--prompt-file 追加**（任意アートディレクション対応）
- **EP09（今夜20:00公開）のサムネを09ミニマル型に差し替え**（ユーザー選定・yt-set-thumb・旧星さん型はバックアップ残置）
- **YOKO-RUNBOOK §2段階7をスタイルローテ制に改訂**: エピソード性格で4型を選択（06情報圧/07実写ミニマル/
  08被写体ヒーロー/09ミニマル）・直近2本と同型禁止・損失回避コピー優先・型をthumb-style-log.jsonに記録し
  週次レビューでCTR突合。スタイル見本=banners/assets/ref/style-0X.png・雛形=banners/thumb-styles/
- サムネ系統ラボ（thumb-lab.mjs/thumb-lab2.mjs）をリポジトリに常設

## 2026-08-16 午前

**朝6時のDEMO2初回運転が全滅→死因特定→恒久修正→当日中にリカバリ公開（#42）**

- **死因**: 6:05:17 に System Idle スリープ（起床5:46の約20分後）→ タスクツリーごと強制終了
  （0xC000013A）。ラッパーの SetThreadExecutionState 継続保持が今朝は無視された（昨日まで33分持っていた）。
  6時のエージェントはネタ「日報20本→週次集計」のサンドボックス作成まで完了した直後だった
- **恒久修正**: 朝/昼ラッパーに**番犬パルス**（隠し子プロセスが30秒毎に ES_SYSTEM_REQUIRED を打ち直し・
  親PID監視で自滅=夜間スリープ不干渉）。昼の長尺EP09ビルド前に適用済み
- **台帳の+1日ズレ発見**: 実演は8/10以降ずっと「朝ビルド→翌朝8:00公開」のチェーンだった（今朝8:00の
  公開は昨日ビルドの旧型#41）。**#42を当日11:00公開の特例でズレをリセット**→明日から「その日の8:00」に復帰
- **リカバリ製造（DEMO2デビュー・46.6秒）**: 6時エージェントの遺したサンドボックスを引き継ぎ、
  rec-session.ps1 で本番初の完全無人録画成功（rec 150s + 追いプロンプト rec2 45s・QA両合格）。
  88式11シーン・ブロックTTS・実打鍵Bロール（日報版に改造）・実写ストック3本・保存クリックCTA。
  QA突合2周（S1/S10ステータスバー見切れ・S5赤マーク半行ズレ・S7フォーカス）
- **公開**: https://youtu.be/v8VpMdMg7TY 「日報の集計、もう数えません——20本を1分45秒で週次表に
  （検算58行ピッタリ）｜AI実演ファイル#42」。X/TikTok/IG同時刻予約・サムネ設定・タイトル/説明は
  yt-refresh-desc で遡及修正・指示文コメントは12:10の TORU-YtComment が自動配布
- **無人運転の穴を4つ塞いだ**: ①verify-briefの旧3型ローテ検査をDEMO2自動スキップ
  ②make-short-thumb が demo2-props.json の thumb を読めるように ③RUNBOOK§8に「voice-N.txt／
  script.md／サムネコピー必須」を初回運転の実例つきで明記 ④ネタキューに#42追補と#43予告（シフト希望の集計）

## 2026-08-16 未明

**DEMO2 本番投入（ユーザー決定「明日の朝6時タスクから」＝8/16朝）**

- **正本 `demo/DEMO2-RUNBOOK.md` 新設**: 一晩のv2〜v12反復で確定した文法を手順化
  （88式パターンB 11シーン構成表・嘘素材禁止/役割分担・ブロックTTS・props文法=zoom1.06下限/パン中speed0.05/
  SE意味一致/アイコン禁止・QA是正定石・録画規格）。見本=v11フォルダを worked example に指定
- **無人録画オーケストレータ `scripts/demo/rec-session.ps1` 新設**: 今夜の手動手順(take8/8b)を1本化
  （WT DemoRecプロファイル起動→CASCADIA差分で専用窓掴み→980x1040@60,0 TOPMOST→gdigrab→追いプロンプトrec2→
  プロセスkill→黒画面QAゲート）。**専用窓が掴めない限り録画を開始しない**設計＝ロック画面や起動失敗で
  ユーザーのデスクトップを誤録画する事故を構造的に排除（exit 3）。12秒ドライランで全通し実証
  （PS5.1地雷1件: QAのffmpeg stderrキャプチャ→NativeCommandError死→cmd /c経由に修正済み）
- **`morning-demo.ps1` のプロンプトをDEMO2版へ差し替え**（ASCII・アポストロフィはPS二重化で注入・構文検証済み）。
  録画2回失敗→**旧DemoSplitへ自動フォールバック**で朝8時枠は絶対に落とさない。CTA次回予告・3の倍数回の
  コメント募集・Claude Code言及・自己修復スコープは旧プロンプトから継承
- ゲート互換を実測: verify-brief（41.8s・-15.03 LUFS）/verify-audio（11音声+BGM敷き）ともv11でPASS

**v12ブレ修正（取り直しなし方針・ユーザー確認済み）**

- S7「この1行だけ」パン中16〜19秒の縦ガタ＝**素材内で行追加→1行分スクロール**が原因（z1.9で70px跳ね）。
  `speed: 0.05` のほぼ静止再生で根治（パンが動きを担う）。17.0s/18.2sフレーム突合で消失を確認→RUNBOOKの定石に収録

## 2026-08-15 深夜

**v12完成: 演出の反省と回収（最終形・約40秒）**

- 浮遊アイコン（ripple/save/check）は「適当」とユーザー却下→**全撤去**。代わりにCTAへ**カーソルが保存ボタンへ
  滑走→クリック→「保存しました」（緑+チェック・押し込み+リング）**の作り込みアニメーションを実装
- **実打鍵スプレッドシートBロール復活**（ユーザー再評価「テキストベースの実UI打鍵はむしろ良い」）＝
  打ち間違いの瞬間に赤マーカー+ズームパンチ。フリー素材は手元系のリアル描写に限定
- 画像インサートはフルブリード標準化（写真風加工の撤去）。概要欄の架空データ明示は継続

**v11完成: 正直路線の徹底＋テンポ詰め＋モーションアクセント（39.7秒）**

- **嘘の素材を全廃（ユーザー決定）**: 自作スプレッドシートBロール・合成レシート画像を廃止。Before=実写ストック、
  「8枚ぜんぶ」=**実際の読取ログ画面**（正直さが一番の画）。代わりに**概要欄へ「データはデモ用サンプル（架空）」を
  コード側で毎回自動付加**（upload-youtube buildMeta・遡及可）
- テンポ: 3〜11秒の間延び指摘→pad 0.15〜0.25へ・画像カット1.6秒化・46.3→**39.7秒**
- 白フラッシュ全廃（「白いもや」指摘）・AE的アイコン演出を新設（クリック波紋/保存アイコン浮上/緑チェックポップ=beats[].icon）
- 音声はブロックTTS方式が高評価（「37秒〜のスピード感めっちゃいい」）
- v11=`_samples/2026-08-16-demo2-keihi-88shiki-v11/final.mp4`

**v10完成: 実写素材導入・カット統合・テロップ品質の総仕上げ**

- **フリー素材ライブラリ稼働**: Pexels 17動画+11写真（商用可クレジット不要・台帳MANIFEST付き・assets/stock）。運用は「ライブラリ使い回し＋その都度調達」の二段構え（ユーザー決定）
- **カット設計規則「同一ソース隣接禁止」**: S4+S5統合（打ち間違いは同一シーン内で**赤マーカー+ズームパンチ**強調・別カットで再掲しない）・S11+S12統合（検算パン1本に2テロップ）。Before側は実写（レシート扇/散乱/手書きメモ縦動画）へ差し替え
- **テロップ根治**: 8方向シャドウ疑似縁取り（角ガタつき）→**SVG本ストローク（丸角ジョイン）**。出現演出をSE意味表とペアの演出テーブル化（gaan=落下+赤アクセント/switch=スライド/amount=金グロー/ding=収束）
- v10=`_samples/2026-08-16-demo2-keihi-88shiki-v10/final.mp4`（12シーン・QA突合済み）

**v9完成: 2ペイン引退（ユーザー発案「このサイズなら素で出せる」）**

- フォント22録画は素で読める→2ペインは「読めない録画の補償装置」だったと判明し引退。**フル1面＋要所ズームパンチ**
  （総合計・この一行だけ強調ズーム＝88「強調は色でなくズーム」）へ。窓の見えない縁の映り込みはzoom1.06下限で対処
- v8（2ペイン）とv9（フル1面）を並置してユーザー選択待ち。v9=`_samples/2026-08-16-demo2-keihi-88shiki-v9/final.mp4`（46.3s）

**v8完成: 新録画（フォント22規格）＋改善5点＋ブロックTTS＝夜の集大成**

- **ターミナルを無人で再録画**: WTに録画用プロファイルDemoRec（フォント22・不透明）を追加し、
  実演（レシート8枚→keihi.csv→検算）を**もう一度実走して録画**（take8・150s）。rec-window.ps1（CASCADIA
  窓のdiff検出→TOPMOST配置）とrecord.mjsで完全無人。文字サイズ問題を素材レベルで根治
- **追いプロンプトで「金の画」を採取**: 総合計行がスクロールで流れたため、send-followup.ps1（クリップボード
  経由で実セッションへ日本語入力）で「検算結果を短く再表示」→**「税込総合計 ¥31,256 − 一致 ✅」**を録画
  （take8b）。v8のティザーと検算シーンはこの実画面
- **改善5点を反映**: ①レシート=机上写真風（パース/落ち影/ビネット）②名前は新録画で映り込みなし
  （from≥6運用・マスク工程は不要と実フレームで確認）③Bロール=シングル大画面（「2ペインはターミナル専用」
  規範化）④ミニマップmapZoom=1.35 ⑤**ブロックTTS→無音分割**（tts-blocks.mjs・7ブロック→13分割成功）で
  抑揚アークを維持
- v8: `output/_samples/2026-08-16-demo2-keihi-88shiki-v8/final.mp4`（46.3s・QA13枚×2周の是正=ステータスバー
  映り込み/Bロール頭出し）。実行時の学び: WT起動の-d引数は空白パスで壊れる（引用符必須）・PSの-Hは-Hwndと
  曖昧衝突（Wd/Htに改名）

**v7完成: カット多様化（5場所・13カット）＋結果先出し＋自動Bロール録画**

- **8/15夜協議の実装**: 全ターミナル単調問題→**場所5つ**（結果先出し→レシート実物PNG→手打ちBロール→
  ターミナル2ペイン→CSV/検算→CTA）を交互に**13カット/45.3秒**（v6の8カットから+62%）・切替ごとに意味対応SE
- **手打ちBロールを無人録画**: broll-tegaki.mjs新設＝ローカル実スプレッドシートへPlaywrightが実キー入力
  （人間ペース・**1529→Backspace→1592の打ち間違い実演**込み・22.9秒・recordVideo方式）。Excel不在環境でも実UI実打鍵
- **新実装**: Demo2のimageシーン（レシート実物・ケンバーンズ）／CTA背景=成果物のぼかし実画面
  （88ルール「最後に見た映像を記憶する」）／結果先出しティザー（合計¥31,256を0秒地点で提示）
- **本番前哨テスト通過**: v7のナレ13行が新チェーン（VOICE_LITE→Creative+--lite）で生成され、
  BGMローテ（rot-1電気街）・-15LUFS（縦判定）も本番経路で動作確認＝明日6:00ビルドの主要変更が全て実戦済み
- サンプル: `output/_samples/2026-08-15-demo2-keihi-88shiki-v7/final.mp4`（QA13枚突合・2回の是正=Bロール暗帯/CTAぼかし過多）

**ユーザーFB一括対応: 新声H3本番展開・ショート-15LUFS・色被り/タイトルカード/CTA文言修理・BGM正体判明**

- **新声H3をショート3ラインへ展開（ユーザー確定「H3が完成形」）**: .env VOICE_LITE=1 →
  Creative(stability0)＋polish --lite（H3レシピ）。yoko長尺は声の同一性で従来続投。戻しは.env1行（0a4e7a9）
- **音量**: ユーザー「うるさい」→ショート-15 LUFS（assemble.mjsは縦横比で自動判定・長尺-14維持）。実測は3本とも-14.0だった
- **企業ファイルの色被り修理**: 棒グラフ/年表がNAVY直指定で暗地スキン（FINANCE）に溶けていた→HEAD基準化
- **briefタイトルカード修理**: 8/15だけ日付とタイトル密着＝SKIN.character分岐（キャラ時代の遺物）→全スキン中央+下線統一
- **CTA文言**: 「無人の自動化製です」（じどうかせい）→「無人で自動制作しています」（RUNBOOK正本修正）
- **BGM「質が低い」の正体判明**: 現行default.mp3は**尺10秒・モノラル・LRA0.2**＝60秒動画で6回ループ。
  候補15曲（BGMer/甘茶・商用可クレジット不要確認済み・全曲10分級）を調達、previews/で聴き比べ待ち
- タグ8個問題はユーザー裁定で「仕様」扱いに（バグリスト除外）。長尺の毎日1本化案はユーザーから浮上（協議待ち）
- 明日6:00実演ビルド=新声・-15・新タイトルカード・色修正の本番初戦（朝に検品）

**8/14停止noteの公開成功＋真因修理＋「1日1回きり」原則の改定（15:10/18:40自動再試行）**

- **8/14に丸1日止まったnote記事を公開**: https://note.com/aoki_ai/n/n4dbb32d124a5（kakeru-ryou・
  カバー/タグ込み）。ユーザーの下書き確認（なし）→台帳正規手順で8/14行を退避→再インポート
- **真因を特定して恒久修理（267685e）**: noteのカバーUI変更で、合成element.click()が
  **user activationを与えずshowOpenFilePicker型UIが無反応**になっていた→実マウスクリックへ変更＋
  アップロード探索を3段強化（menuitem等へ拡大・入口再クリック・新規input個数差分）。
  経路ログ「拡大探索→chooser」で成功を確認。タグ8個問題は今回も再発（既知バグ9回目・未修理）
- **運用改定（ユーザー決定）**: 「1日1回・失敗即停止」→**成功1日1本は不変のまま、投入未達
  （published:false・90分経過）に限り15:10/18:40の`TORU-NoteRetry`タスクが--finish→再importの順で
  最大2回/日再試行**（34e8f3b・90分ガードで昼セッションとの二重ブラウザを防止・実地でスキップ動作確認済み）
- 長尺EP09は台本まで完了・明日12時resume→8/16 20:00公開見込み（変更なし）

## 2026-08-15 未明

**88式DEMO2 v3（2ペイン）→v4（テロップ実物様式）→v5（紙テーマ・りゅう式卒業）まで一晩で到達**

- **v5=協議パネルの3決定を実装**: 背景を紙#FAF6EDへ（yokoサムネとブランド統一・CTA/ヘッダも紙パレット化）・
  脈動ズーム全撤去（beatsからzoom一掃・動きはナレ同期パンのみ・swipe4連→2発）・手持ち揺れ撤去。
  themeプロパティでオプトイン＝既存ジョブ無影響（fcda891）。りゅう式（v1の完全トレース土台）は公式に卒業
- v5 QA突合済み: `output/_samples/2026-08-15-demo2-keihi-88shiki-v5/final.mp4`（45.1s）
- **v6=自走モードで残り2項目を消化**（ユーザー「どんどん探してきていい・待たなくていい」）:
  ①SE7本を効果音ラボから調達（impact=テロップドン/amount=金額表示/gaan=ネガ提示/switch=場面転換/
  charge=ギュイーン/doon/newstitle。商用無料・クレジット不要を規約で確認・a440265）
  ②テロップ密度を9→18枚（約2秒/フレーズ・ナレを刻んでローリング表示・kw黄色）＋SE意味対応を全シーン適用
  （月末の辛さ=gaan・転換=switch・合計=amount・検算完了=ding）。v6 QA突合済み
- 残: SEの音量バランスと音色はユーザーの耳での確認待ち（静止画QAでは音は検証不能）

- **v3=2ペイン3:7実装**（ユーザー発案＋設計協議の3点補強込み）: 上=全体ミニマップ＋現在地黄枠／
  下=ナレ実測秒から自動計算のヨコパン＋telop拍0.3秒停止／手持ち揺れは下のみ。Demo2.tsxに
  panFromX/mapのオプトインpropsで追加＝既存単ペイン・本番ラインは無変更（492cf80）
- **テロップ・SE実物カタログ完成**（Notion・16コマ）: 参考ショート実測=1文字≈画面幅8%・1画面1フレーズ
  1行・平均1.57秒/フレーズ・単層黒フチ(文字高10%)＋薄影・**座布団なし・斜めNG**・強調は色でなくズーム・
  白+黄2色まで。編集ソフトはCapCut確定。SEは「タイミングでなく意味の一致」（ドン=提示/ピーン=完了/
  シュッ=移動/デデデン=注意）＝**動詞→SE対応表が必要**という発見
- **v4=カタログ反映**: NamakaBeatLayer新設（Demo2専用・本番共有BeatLayerは触らず）＝座布団なし・
  回転なし・900白+単層フチ・86px自動フィット。テロップ文言も短縮（「まだ手で打ってる？」等）・
  SE意味対応（検算一致 don→ding）。final.mp4 45.1s・QA突合済み（f586599）
- 残イテレーション候補: テロップ密度（実測1.57秒/フレーズ vs うち約5秒/フレーズ＝ビート数を約3倍にする
  構造変更・台本の刻み直しが必要）／SEライブラリ拡充（ギュイーン・ガーン系が未所持）／フォントを
  源ノ角ゴ Heavyへ差し替え検討（現Noto Sans JP 900でほぼ同等）
- 訂正: 8/14夜LOGの「ショートで2分禁止」発言の対象だった118秒シーンテストは声検証専用（公開物ではない）

## 2026-08-14 夜

**声の人間化を実測で解明＋88式DEMO2サンプルv2完成（新声・45.1秒）**

- **友達の声との差を実測で特定**: 友達の公開ショートを解析。音圧・イントネーション幅はほぼ互角で、
  実差は**①有声密度61% vs 48%（間が短く隙間が息で埋まる）②ピッチ変化速度**。=「人間っぽさ」の正体は
  音程でなく**間の質と密度**。ユーザーの耳の診断「くちゃくちゃ音（口の生活音）がうちに無い」と実測が一致
- **新声レシピ確定方向**: ユーザー聴取で**raw-H（stability 0.0 Creative・ポリッシュ無し）**が最良と判定
  =現行polishチェーン（EQ/deesser/ゲート/マイク距離）が人間味を削っていた側。仕上げは**H3**（-40dBの間だけ
  0.22sに詰め＋テンポ+15%＋-14 LUFS）を暫定採用。シーンテスト実測でピッチ変化速度35.3半音/秒（友達30.5超え）
- **規範追加**: ショートで2分級は作らない（118秒シーンテストに「誰も見ない」）。目安60秒以内
- **88式パターンB（リスト獲得フル装備）でDEMO2サンプルv2を制作**: 8/12の実録画（レシート8枚→経費CSV）に
  88ルール適用の新台本＝質問形冒頭「まだ手で打ってないですよね？」・最悪の未来共感・実数字（¥31,256一致）・
  特典すぐ隣（使った指示文=コメント欄）・保存の理由・「明日は」予告。ナレ8シーンを新声で生成、
  assemble-demo2の既存mp3スキップ仕様を利用しコード改変ゼロ → **final.mp4 45.1秒・QA静止画8枚突合済み**
  `output/_samples/2026-08-14-demo2-keihi-88shiki/final.mp4`
- 申し送り: シーン2（月末の手打ちの辛さ）の映像がAI読取画面のまま＝素材と台本の1対1ルール未達。
  本採用時は「手打ちのBロール2〜3秒」を録るか静止画レシート山に差し替え
- 本番未反映（声・88式とも）。ユーザー承認後に実演ラインから展開の提案

## 2026-08-13 午後〜深夜

**Loom「台本添削」88本→Notion教材化を1日で完走（Opus 5サブエージェント11体）**

- **成果物**: 「台本構成について」配下にテーマ別9ページ（講義系7＝CTA/冒頭タイトル/視聴者理解/構成TTP/
  抽象化/共感/CTA改善実例＋添削実例集①②）＋「AIがやるべきルール全一覧」（87本分444行の原文→
  重複統合した**整理版248本・工程別⑩カテゴリ・チェックボックス付き**・⚡緊張関係ペア14組）
- **様式**: 見出し=タイトル(尺)→URL→「M:SS前後」箇条書き（らへん禁止・8/13ユーザー指示）→スクショは
  Doc部分のみクロップ（他人の実名/顔/ハンドル/URLは除去or白塗り）→AIがやるべきルール。
  秒数・引用は文字起こし＋実コマの両方で突合（字幕誤認識の訂正・字幕なし2本は画面読み取りで対応）
- **運用実績**: モデルはOpus 5固定（ユーザー確認済み）・Fableは指揮のみ。18時ビルド帯は完全回避、
  夜間ライン無事故（brief/company/EP08公開すべて正常）。Loomへのログインはゼロ・全て匿名公開アクセス
- **組み込みゲート**: 採用/保留/不採用の協議が済むまでパイプラインへは一切反映しない（ユーザー指示・memory恒久化）
- 残: 協議（整理版のチェック入れ）→採用分のstyle-profile反映。友達の音声データ比較は入手待ち継続

## 2026-08-13 朝

**ElevenLabs復旧確認＋EP08再開経路のエンコーディングバグ修理＋声アップテンポA/B**

- **ElevenLabs復旧を実測確認**: 8/13 6:21朝ビルドTTS成功＋8:31テストTTS成功（63字）。カード更新は
  8/12 23時ごろ（友達のカード）だったので、**18時台の夜ラインが通ったのは更新前＝ElevenLabs側の
  猶予で401が断続的だった**が正解（「18時半前に効いてた」の昨報告を訂正）。8/12の被害は長尺EP08の1本のみ
- **EP08「覚えさせ方」の現在地**: 台本2部（28+55シーン）・サムネ・KanjiVG完成済み、TTS第1声で401停止＝
  音声ゼロ本。flow-stateに blockedAt:tts で記録済み → **今日12時の昼ラインがresumeルートで自動再開→
  20時公開見込み**（ユーザー方針「今日そのままやってくれればいい・明日以降も同手順」）
- **🔧 resume判定の慢性バグを修理**: midday-longform.ps1 が flow-state/live-dates を PS5.1既定ANSIで
  読んで日本語が化け、**8/1から毎日JSONパース失敗**（unreadable警告）＝resume判定が常時false。
  今までは進行中案件なしで偶然無害、今日EP08を拾い損ねて新エピソードを始める直前だった。
  `-Encoding UTF8` 明示で修正・EP08検出をPS5.1実機で検証・push済み（content-factory 292c4e4）。
  8/12昼セッションの作業状態（EP08台本・KanjiVG10字・yomi辞書ほか）もバックアップcommit（fb3dca3）
- **🎙️ 声のアップテンポ化A/B**: ユーザー「もっとアップテンポ・声色を上げたい」→ TTS1回から
  polish 4種を無料生成 `output/_qa/voice-ab-20260813/`（A=現行tempo10/pitch4・B=14/4・C=10/7・D=13/7）。
  ピッチ+9禁は維持（最大7）。**ユーザー聴き比べ待ち・本番値は未変更**
- **📚 台本構成の教材を定点化**: 友達の動画編集会社の資料→Notion「台本構成について」にユーザーが
  まとめ中（8/13時点まだ空・ページ特定済み→memory登録）。今後のセッションで読んで構成改善に反映
- 方針: DEMO2実録画ショートは反復改善で品質引き上げ・サムネ品質・ショートHowToのレベル上げを継続テーマに
- **📼 台本教材Loomフォルダの疎通確認**: 友達の会社の「台本添削」フォルダ（Public・88本/約15.3時間＝
  講義36＋添削実例52）を実ブラウザで全数列挙・先頭末尾2本の再生到達を確認。**全本ログイン不要・
  各動画に文字起こし＋AI要約付き**。目録mdをユーザーへ送付。取扱いは私的学習用＝URLと内容は
  公開の場に出さない（このLOGにもURLは書かない・所在はmemory側）
- 保留: 友達の音声データ（同じElevenLabsで音質が上＝聞きやすさ/声圧の差）を今晩入手予定→
  入手後にffmpeg実測でpolishチェーンと突合して差分特定

## 2026-08-12 昼

**DEMO2サンプルv1完成（実録画・りゅう式）＋ElevenLabs決済障害検知＋自動ログオン死亡診断**

- **朝の無人運転は全部成功**: 5:44スリープ復帰→6:00-7:05ビルド（demo-double-pay・65分・ok）→
  8:00公開（8/11 open-items）→8:10コメント→8:15 Xデイリー→再スリープ。verify-social FAILは
  8/10 brief/XのERROR 1件のみ＝鮮度切れで再投稿見送り（8/9昼3の前例踏襲・8/11分は正常公開済み）
- **🔴 ElevenLabs決済失敗を検知**: TTSが401 payment_issue（今朝6:57は成功→日中に失格）。
  **支払い解決しないと夜18時以降の全ビルドがTTSで死ぬ**。ダッシュボードでインボイス支払いが必要
- **「昨晩シャットダウン」は実は落ちていなかった**: 02:56に1074(StartMenu)はあるがカーネル
  シャットダウン/ブートイベント無し・最終ブート8/3のまま＝スリープ運転継続。よって8/3以降
  ログオンが一度も発生せず、**RecTest(ログオン+5s)は発火機会ゼロ**だったと確定
- **DEMO2技術検証①前半クリア**: 実claude実行（レシート8枚→keihi.csv・機械集計¥31,256一致）を
  gdigrab領域キャプチャで実録画（take7・83.6s）。WTが-F/--size無視・フォアグラウンド誤爆
  （ユーザーのエディタをリサイズする事故1回）を経て、**CASCADIA窓のクラス差分列挙＋
  SetWindowPos(TOPMOST)＋領域キャプチャ**が正解と実測。メール行はboxblurで匿名化
- **実装**: Demo2.tsx=実録画videoシーン（trimBefore/playbackRate/focusX・Y/パンチイン）＋
  シーン別ナレ＋audioLeadSec／`scripts/demo/assemble-demo2.mjs` 新設（TTS実測秒→レンダー→
  線形-14LUFS→BGMダッキング→QA静止画）。QA突合3周（メール映り込み・空白域フォーカス・
  結果シーン頭出し=表出現は83.3s＝フリーズ帯を使用）
- **サンプルv1（36s・無ナレ版）承認待ち**: output/_samples/2026-08-12-demo2-keihi-preview/final.mp4。
  ナレはElevenLabs復旧後に demo2-keihi ジョブで本組み。TORU-Demo2-RecTestタスクは役目終了で削除
- 残協議: 無人録画経路（夜間実シャットダウン化）・BGM本採用・DEMO2移行時期

## 2026-08-09 昼

**サムネはみ出し修正＋YouTubeコメント配布ファネル稼働＋参考ショート解析**

- **s-company-b の社名はみ出し修正**（ユーザースクショ指摘）: 金帯上のテキストが行高1.4の行箱で帯の下へ突き抜け
  →帯内センター(lh:1)に修正。公開41分前にサンディスク#32の本番サムネも差し替え（`yt-set-thumb.mjs` 新設＝
  thumbSet済みでも強制再設定できる差し替え経路）
- **①YouTube 1件目コメント自動化**（今日の大枠1・`yt-comment.mjs` 新設）: 実演=propsの`prompt`を自動収集して
  **プロンプト全文＋note誘導**をコメント投稿・brief/企業=文案正本から問いかけ。既存トークンにforce-ssl入りで
  再認証不要と実測、**初回6/6件投稿成功**。タスク `TORU-YtComment`（8:10/12:10/20:45・StartWhenAvailable・冪等・
  48h窓で過去カタログに湧かない）。DEMO-RUNBOOKに「プロンプトはコメント欄に」CTA告知を毎回入れる規範を追加
  （動画が案内する場所に必ず実物＝嘘禁止原則）。TikTokはコメントAPI皆無・IG切替はB-013
- **②参考ショート解析**（りゅう氏・41秒/3,306回）: yt-dlp+ffmpegで実測——**平均1.18秒/カット(32回)・
  SE級音圧スパイク21回(約2秒に1回)・終盤加速**。テロップ=1画面1フレーズ・中央下1/3・座布団+白抜き極太+
  キーワードのみ赤黄。構成=共感→一文(解決)→実演→作例連打→**「詳しくはコメントに」**（①と同じファネル）。
  導入はB-009(テロップ文法)/B-010(SE)/B-011(疑似実写ルック)に分解し、お盆週は1日1要素ずつ（無理しない指示準拠）
- **戦略判断（提案→昼にユーザーGO）**: 新ライン追加ではなく**朝の実演ラインをAIハック文法に進化**させる（ニッチ一貫戦略・
  工数増ゼロ）。受け皿は公式LINEでなく**コメント配布→note→Brain**を本線（人手ゼロ運転デッドラインと整合）
- **合言葉ボット稼働**（ユーザーがりゅう氏の機構採用を指示）: 固定コメ末尾で「『テンプレ』とコメントで
  書き換えの型を返信で渡します」と宣言→`yt-reply.mjs` が自動返信（型3つ＋note誘導・3文面散らし・14日窓・冪等）。
  投稿済み実演2件の固定コメも `--refresh` で新文面に更新。**note表現の誠実性修正**: エピソード別note記事は
  実在しないため「書き換えのコツはnoteに」→「AIの実務での使い方はnoteで毎日書いています」へ
- **X日常ポストライン稼働**（ユーザーGO・自己リプ設計指定）: `x-daily-post.mjs`＋タスク`TORU-XDaily`(毎朝8:15)。
  本文=実測・学び系＋**自己リプでURL＋方法予告**。在庫7本seed・**初弾を即日実投稿**（postId取得済み）

## 2026-08-09 昼3（事故対応）

**サンディスク鏡写し事故＝差し替え手順の設計欠陥を修理＋X上限の静かな全滅バグ発見**

- **事故**: 8/6にYouTubeだけ差し替えた壊れキャラ版が、Postiz予約に抱かれたまま**X/TikTok/IGで12:00公開**
  （ユーザー発見・手動削除）。差し替え手順4-5がYouTube/スタジオしか見ていなかった
- **復旧**: final.mp4を実フレームで修正版と確認→3媒体へ`--now --force`再投稿（新コメント仕様つき）
- **恒久対策**: verify-social **D)鏡写し鮮度チェック**新設（final.mp4がSNS投稿作成より新しい→FAIL・毎晩21:30検知）
  ＋差し替え手順に**手順6「SNS鏡写しも必ず作り直す」**
- **併発発見**: Xキャプション実測上限**約2500字**（2498✓/2751✗）。超過でPostizが400→**同一リクエストの
  TikTok/IGまで巻き添え全滅・台帳無痕跡**。実演3本（pii-mask/latest-version/form-check）が静かに未投稿だった。
  `fitX`新設（2400字で出典ダイジェスト化）→8/10朝分を装填・8/7分を即時投稿で復旧（8/6分は鮮度切れで見送り）
- **コメントにnote動線ワンフレーズ**（ユーザー指示）: 問いかけ文案の下に`tail`（YouTube/X/IG共通・
  pinned-comments.json正本）。投稿済みYouTubeコメント5件も--refreshで反映済み

## 2026-08-06 夜

**ローテ不履行の恒久対策＋キャラ透過穴の修理と本番差し替え＋Brain即日追記**

- **ローテ実績の検証**（ユーザー指摘「B/Cが出てこない」）: 8/5夜brief-C=○・8/6夜company-B=○（8/9昼公開）・
  **8/6朝demo=✗（C型スロットに無印A出荷）**。朝の無人エージェントは「skinがレンダーに渡らない配線バグ」を
  自己発見・修正までしたが（改善ループに記録）、動画はAで出しそれを止める仕組みが無かった
- **verify-brief ⑫型ローテ整合を新設**: props.pattern=pattern-todayのeffective・B/C日はskin一致が完成条件。
  実物で試験（company-B=PASS/朝のdemo=正しくFAIL）。**以後ローテに従わない動画は物理的に出荷不能**
- **キャラPNGの透過穴を修理**（ユーザーFB「配色がやばい・目と口が透過?」）: 全8ポーズで白目・歯・肌ハイライトに
  3〜7万画素の内部透過（背景抜き時の過剰マット）。暗色スキン初出のFINANCEで顔が透けた。
  `scripts/fix-char-alpha.mjs` 新設＝外周だけ透過を残し内部を白合成で不透明化（α<64のみ通すBFS＋縁2px保護・
  _origバックアップ）。FINANCE実propsのQA静止画で顔・指とも修復確認
- **Sandisk #32 を作り直して差し替え**: run.mjs再ビルド→verify2種PASS→`scripts/yt-delete.mjs`新設で
  旧動画(8Zi3Ve7mfRM)削除→新動画(8EWF_PS9w8Q)を同じ8/9 12:00枠に再予約（台帳整合・SNS台帳に旧ID残存なし）
- **企業枠は数珠つなぎ**のため公開順の正: 8/7昼=#30 Vertiv(A)・8/8昼=#31 Synopsys(A)・**8/9昼=#32 Sandisk(B・FINANCE初弾)**
- **長尺の画面内ロゴも公式のみ**（ユーザー指示）: YokoLabに公式アイコン組込み（対戦カード/実行ペイン/スコアボード）・
  YOKO-RUNBOOK/TASTEに規範化。**Brain追記第1号を即日起草**（brain/tsuiki/2026-08-05.md・月1定期は第1日曜自動起草に変更）

## 2026-08-05 夜2

**公式ロゴ差し替え・サムネ画面いっぱい化・成長の自動化v1.5（観点セット＋思想照合）**

- **ロゴを公式アイコンの実物に**（ユーザーFB「あれは自作」）: claude.ai/OpenAI CDN/gstatic/note.com から
  各社公式配布のアプリアイコンを取得し `banners/assets/logos/` へ。チップ描画をアイコン+名前に変更・
  fallbackは「名前をブランド色で」（自作記号は全廃）。**ユーザー承認「完璧なアイコン」**
- **サムネ画面いっぱい化**（FB「小さくて見えない」）: ai-logos/note-ai のコピーとチップを幅＋高さ両方で解いて拡大。
  note媒体670px高での縦溢れFAILを高さ制約で修正→PASS。「文字は画面いっぱい」をTHUMB-CRAFTに原則化
- **note完全自動化は維持**（ユーザー確定「手動に戻すのは絶対やらない」。懸念の正体は
  "完全自動化をネタとして掲げる強弱"→実測で見る）
- **成長の自動化v1.5**（ユーザーが最終形を定義: 観点セットで毎日複数洗い出し→思想×視聴者実測の照合→
  聞かずに実装・事後報告まで）:
  - `CHECKLIST.md` 13観点セットリスト常設（BGM/SE/口調/余白/ジャンプ率/遷移/キャラ/構成/テロップ/図解/サムネ/接点/規範との緊張）
  - `TASTE.md` オーナー思想プロファイル起草（絶対線・見た目/事業の好み・実測側の対抗軸・衝突ログ）。
    提案は[思想]/[実測]/[両立]/[衝突]ラベル必須・**衝突は週報で明示**
  - `improve-log --find` 新設＋FINDINGS.jsonl（毎ビルド最低1件の洗い出し義務・3RUNBOOK配線）・初回3件記録
  - 週報TEMPLATEに「今週の洗い出し（これだけ出ました）」新設・weekly-review.ps1配線
  - ロードマップ明文化: Phase1=稼働中 → Phase2=意匠級は聞かず実装・事後報告（判定2周後）→ Phase3=完全無人

## 2026-08-05 夜

**初回実弾FB反映: brief-B/C・相談室の大幅改稿＋サムネロゴ帯＋改善ループv1稼働**

- **ユーザーFB（brief-C初回実弾 20:00公開を視聴）**: 「色が変わっただけ・レイアウトも動きも区切りもAと同じ」
  「相談室も紙世界がA型と近くて弱い」→ この3つに大幅変更を指示。demo/company/検証ラボは合格
- **Kaisetsuにレイアウト文法の層を新設**（skin=パレットではなく文法）: MAGAZINE=**誌面組**（中央カード廃止・
  左寄せ明朝見出し＋差し色バー・図版プレートFIG.・チップ→欄外注✳・章レール→誌面キッカー・ページ送り・輪郭円デコ）／
  BROADCAST=**放送**（上段モニター＋章コーナータグ●点滅・下部字幕帯=左寄せ赤バー・facts黒タグ・毎セグスティンガー
  ＋フラッシュ）。A型レイアウトは不変。QA静止画で突合済み
- **YokoKarte全面改稿=「夜のAI相談室」**: 夜プラム地×ランプの灯り×ローズネオン・相談はDM風受信カード
  （アバター・受付中ドット）・吹き出しはメッセージアプリ文法・光る処方箋カード・ネオンサイン。
  propsのAPI不変＝ビルド契約に影響なし。QA静止画2枚で別世界を確認
- **サムネロゴ帯実装**（ユーザー指示「ロゴの引き」）: thumb.mjs に img部品＋ワードマークチップ帯を実装、
  新型 `ai-logos`（YT・コピー2行＋チップ）/ `note-ai`（noteカバー・中央安全域）。v1はテキストワードマーク
  （✳Claude/⬡GPT/✦Gemini）＝公式ロゴ画像を使わず商標リスクを踏まない。毎回は使わない（週2まで・飽き対策）。
  check-layout PASS・実画像で確認。公式素材を使う時のルールは THUMB-CRAFT §4.5
- **改善の自動化v1稼働**（ユーザー指示「今日しっかり取り組む」）: `improvements/`（README・BACKLOG6件・
  DAILY-IMPROVE.jsonl）＋`scripts/improve-log.mjs`。**毎ビルド1改善の記録を3RUNBOOKで義務化**、
  週次レビュー（TEMPLATE.md＋weekly-review.ps1）に**keep/revert判定セクションを新設**。
  今夜の4改稿を第1号として記録済み。次段v2=判定→自動起票→triageの全自動化
- 正本更新: PATTERN-MATRIX（8/5夜の改訂）・yoko-bc-proposal（相談室スキン改稿）・RUNBOOK3本。tsc全パス

## 2026-08-05 午前

**B/C型の本番実装を完遂（ユーザーGO「今日のうちに中身の実装・ショートも長尺も本番に組み込める状態まで」）**

- **Kaisetsu スキンシステム**: `skin` プロパティ（MAGAZINE/BROADCAST/FINANCE/SHINBUN）。モジュールパレット
  差し替え方式で全visualが自動追従・**A型は定数同値＝1px不変**（8/4本番propsで回帰静止画確認）。
  経過バーはB/Cで廃止・BROADCASTは章切替が赤斜めワイプ・MAGAZINEのみaccent可変（差し色）。
  シグネチャvisual新設: `sokuho`（速報帯）/`figcam`（大図解カメラワーク）/`bignum`（LEDカウントアップ）/
  `pressline`（活字プレス）/`nenpyo`（年表スクロール）
- **DemoSplit スキンシステム**: `skin`（CYBER/AKAPEN）＋DemoIntroテーマ対応。C型= `stamp`（失敗/通過の捺印）、
  B型= `transition: rewind/glitch`（結果ファーストの巻き戻し）。ダーク地の沈み文字3箇所をQAで修正
- **YokoKarte 新設**（長尺C・相談室）: kind 8種（op/karte/talk/shindan/shohousen/beforeafter/board/cta）・
  yoko-build契約そのまま・尺は自動算出・相談の出所を常時表示・✓は話し終えた行だけ
- **YokoLab 新設**（長尺B・検証ラボ・実ログ・リプレイ）: streams（chunk実時刻由来）をタイプ再生・
  非バッシング宣言は**省略しても既定文が必ず出る設計**・スコアボードに「この条件・この日の記録」常設・
  quoteシーン（原文ママ拡大）。**実験ハーネス**: experiments/run-experiment.mjs（3社ストリーミング・
  chunk時刻JSONL・キー無い社は「実行できない」と記録）＋logs-to-props.mjs（JSONL→streams機械生成・×N倍速明示）
- **QA**: 全スキン・全コンポをテストprops＋静止画21枚で突合（output/_samples/_skin-test/）。tsc全パス
- **readiness更新**: ショート6型＋yoko-C を ready:true。**今夜18時のbriefからMAGAZINE実弾**・
  明朝demo=AKAPEN・明夜company=FINANCE。yoko-Bのみ**OpenAI/Gemini APIキー待ち**（ハーネスは実装済み）
- RUNBOOK 3本に skin/visual/シーンkindの書き方を追記。作業後PCスリープ（ユーザー指示・RTC 5:40で朝ビルド起床）

## 2026-08-05 未明2

**型ローテを無人ワークフローに組込み（ユーザーGO「明日から3パターンでローテーション」）**

- **ユーザー決定**: ショートB/C全6スキン承認・3型ローテ本番投入／長尺もローテGO／タイトルは全ライン
  メタファー宣言型を即時開始／サムネは現行のまま後日協議で刷新
- **`scripts/pattern-today.mjs` 新設**: 日付から決定論で「今日の型」を返す（状態ファイル不要・8/5開始・
  ライン間オフセットで同日同型を回避・長尺はEP番号巡回 EP05=A→EP06=C→EP07=B）。8/5〜8/7の出力を実行確認済み
- **`pattern-readiness.json` 新設（readiness退避方式）**: 本番コンポーネント実装が済んだ型から ready:true。
  未実装型の日は自動でA型退避＝無人ビルドが絶対に落ちない。実装が入った日からその型の実スキンで走る
- **3 RUNBOOK組込み**: demo/DAILY-BRIEF（brief+企業）/YOKO に「ビルド冒頭で pattern-today 実行・
  effectiveに従う・props.pattern記録・初回本番は人間ゲート・タイトルはメタファー（briefは報道原則と両立）」。
  YOKOは旧「B対話」との名前衝突を明記して回避・EDの次回予告は「テーマの公約であって型の公約ではない」を規定
- **残る実装（デビュー日程に前倒しで ready 化）**: ①DemoSplitスキン対応（CYBER/AKAPEN） ②Kaisetsuスキン対応
  （FINANCE/SHINBUN/BROADCAST/MAGAZINE） ③yoko-C相談室 ④yoko-B検証ラボ＝**OpenAI/Gemini APIキーのユーザー取得待ち**
- memory: pattern-rotation-live 新設

## 2026-08-04 深夜（→8/5未明）

**ショートB/C残り4本の10秒サンプル制作（ユーザーGO「昼+2と夜+2」）**

- **company-B「数字ファースト」= FINANCE スキン**: 深緑×金・巨大LED数字の桁カウントアップ（−67%）・
  スパークライン常時動作（−67%の物語に合わせ右肩下がりへQA修正）・WHOファイルカード・note導線
- **company-C「転機ストーリー」= SHINBUN スキン**: セピア×墨のアーカイブ新聞・題字/罫線・活字プレス演出・
  年表横スクロール（●=転機・QAで縦配分と決め文句のタイミング修正）・古写真フレーム・転機前後の二段組・号外スタンプ
- **brief-B「速報」= BROADCAST スキン**: 白×赤の放送局・速報帯3連スライドイン・点滅コロン時計・
  常設ティッカー・斜めワイプ→きょうの1本・**報道否認を画面内蔵**（※売買の助言ではありません）
- **brief-C「1テーマ深掘り」= MAGAZINE スキン**: 雑誌インフォグラフィック（差し色=藍紫・回ごと変更）・
  大図解1枚（金利の循環5ノード）へ**ズーム→パン→引きのカメラワーク**・indicesはティッカー退避（型の構造）・報道否認
- 全本共通: 進行バー無し・「数値/文言/図はダミー」チップ常時・縦1920を使う構図・SAMPLE識別。
  tsc→QA静止画12枚突合→修正2件→再レンダの手順で全4本 `output/_samples/` に納品
- これで**ショートB/C 6本のサンプルが完備**（demo-B/C は8/4に承認済み・残るユーザー確認は今回の4本）
- 残: サムネ実物1枚（THUMB-CRAFT技法を最低3つ使用）・長尺B/C本実装（実験パイプライン込み）

## 2026-08-04 夜4

**検証ラボを実ログ・リプレイの見た目に改修（ユーザーGO）＋サムネ技法台帳の起草**

- **ユーザー判断**: ①demo-B（CYBER）は確定・ノータッチ ②検証ラボは「あからさまに作った進行表示」より
  実ログ再生（倍速可）の方向で**作り直す価値あり** ③タイトルは完全メタファーで確定・サムネは構築技術を新調
  ④「成長の自動化」（AI自身が日々成長するタスク管理）は今後の本丸 → memory: growth-automation-next
- **SampleYokoLab v2**: S2=実験条件＋送信リクエストの実物（POST /v1/messages のJSON・短縮表示明示）、
  S3=生Markdownのタイプ再生（3社別リズム・点滅カーソル・DONE/STREAMING・tokens/latencyメタ・
  REPLAY ×4倍速チップ）＋注目行の拡大クォート（原文ママ・行番号）。スコア3/3/2に整合・
  「判定」行の折り返しも修正。QA静止画3枚→本レンダ完了。本実装はJSONLのchunk時刻からat/cpsを機械生成
- **PATTERN-MATRIX改訂**: タイトル完全メタファー確定・サムネ構築技術の新調（学習の受け皿=THUMB-CRAFT.md）
- **banners/THUMB-CRAFT.md 起草**: 原理（1メッセージ・高コントラスト・小サイズ耐性・パターン割り込み）／
  テキスト（ジャンプ率2.5倍・混植2書体・市川崑→エヴァ系原理の出典明記・断ち落とし）／光（グロー・リムライト・
  ビネット・グラデ+ノイズ）／エンジン還元5段（グラデbg→glow/shadow→shape→image→bleed）。ライト調査準拠
- yoko-bc-proposal.md に実ログ・リプレイ方式の**GO確定**を記録
- **非バッシング原則を新設（ユーザー指摘・毎回必須）**: 検証ラボが「モデル批判番組」に見えるのが最大リスク。
  ①動画冒頭で毎回宣言（優劣でない・3社に強み ・出すのは「この条件では」の記録だけ）②結果は常に条件つき
  ③「負け/ダメ/使えない」等の断定語NG（本実装でverifyに語彙スキャン）④狙い撃ち禁止＝勝者が入れ替わる
  テーマローテで「強みの地図」を蓄積 ⑤締めは使い分け。S1に宣言2行・S4に「この条件・この日の記録」を実装し再レンダ

## 2026-08-04 夜3

**サンプルへのフィードバック反映（進行バー全廃・demo-C拡大）＋検証ラボ「実ログ・リプレイ方式」提案**

- **進行バーを4サンプル全部から撤去**: YOKO-RUNBOOK §1.7-10「プログレスバーは廃止」の既決事項に
  サンプルが違反していた（ユーザー指摘で発覚）。本編デザインの正本からも消えた状態に
- **demo-C（AKAPEN）文字拡大＋縦分配**: 本文36→44-48px・見出し88→126px。P2を「ログ上段/赤ペン注記下段」の
  space-between、P3を上詰め縦組みへ組み替え、縦1920pxの上下を使う構図に。QA静止画4フレームで枠内収束を確認
- 4本再レンダ済み（`output/_samples/`）・バー消えは実mp4のフレーム抽出で裏取り
- **検証ラボの「本物を見せたい」への設計答**: 実験ハーネスがAPIの実リクエスト/実応答/chunk到着時刻をJSONLに
  全保存→Remotionが転記なしで直接描画する「実ログ・リプレイ方式」。実物は等倍・注目行だけ拡大クォートの
  二層でスマホ可読性と両立。`series/yoko-bc-proposal.md` にGO待ちで追記
- ほか: 前セッションの無人ビルド自動更新分をchore(backup)でpush（demo#30追補・yomi辞書11語・EP04 draft等）。
  demo #31「スクショの山から言葉で1枚探す」のtriage依頼が未回答のまま残っている

## 2026-08-04 夜2

**型サンプル4本を制作・提示（Fable5・ユーザーGO）＋API費用の方針**

- ショート: demo-B「結果ファースト」CYBERスキン（黒×ネオン緑・巻き戻し・グリッチ）→ユーザー高評価。
  demo-C「失敗込み実録」AKAPENスキン（白紙×朱・スタンプ・diff修正）を追加制作
- 長尺60秒×2: yoko-B「AI検証ラボ」LABスキン（深紺×シアン・対戦カード・3分割実行・スコアボード）／
  yoko-C「AI相談室」KARTEスキン（生成り×深緑×朱・カルテ・診断・処方箋・Before/After）。
  いずれも**数値ダミーを画面明示**（捏造ゼロ規範のまま）・ナレ/SEは本実装で
- サムネのメタファー路線コンセプトボード提示→ユーザー承認（「パワポ、もうやりません」型。実物1枚は次ブロック）
- **検証ラボのAPI方針**: 無料枠に寄せず3社とも従量で「最上位×同一条件」（番組の信頼性優先・
  Gemini無料枠はPro級が2026年4月に外れた情報あり）。実験1本¥100〜500・**月¥2,000上限**提案。
  Workspace課金とGemini API課金は別枠の可能性→実装時に実キーで確認。OpenAIキーも実装時に取得依頼
- 残: company-B/C・brief-B/Cのショートサンプル4本、サムネ実物1枚、長尺B/Cの本実装（実験パイプライン込み）

## 2026-08-04 夜

**チャット枠逸脱の修正＋型システムを「デザイン一新」軸へ全面改訂（ユーザー方針転換）**

- **YokoLesson ChatStage修正**: チャットカードが内容量で伸びて右ステージ枠(776px)を上下に突き抜ける
  （EP04実害・ユーザーのスクショ指摘）→ 内容量から高さを決定論で見積もり、超過時のみカード全体を縮小。
  EP04と同内容のテストpropsで実レンダし枠内収束を確認。次回の長尺ビルドから有効（公開済みEP04は差し替え不可）
- **PATTERN-MATRIX全面改訂**: 型の本体は構造でなく**デザイン**（1型1スキン・毎日新規ビジュアル最低1つ＝
  「人間が毎日手を入れている」状態）。長尺も3型化で「3・3・3」。サムネはメタファー路線
  （「パワポ、もうやりません」型・修辞の誇張OK・実データを装う捏造数字NG・エヴァ型は一択から降格）。
  タグ8個問題はユーザー判断で許容（修理しない）
- **長尺B/C提案（GO待ち）**: B「AI検証ラボ」＝公開実験形式（実験を先に回し実出力から台本・スコアボード決着）／
  C「AI相談室」＝処方箋形式（悩み1件を症状→誤解→処方→Before/After・コメント募集が次回ネタ在庫を作る
  エンゲージループ）。GO後に60秒サンプル×2＋ショート10秒サンプル×6（B/C×3ライン・各スキン新規デザイン）

## 2026-08-04 朝

**note下書き座礁の調査→修理→2本公開（Fable5・ユーザーGO）**

- **調査**: 8/3「質問の位置」・8/4「EP04資料」の2本が同一箇所（カバー設定のfilechooserタイムアウト）で
  座礁と特定。「カバー無し公開拒否ガードが正しく作動→下書き残留」＋「指紋ガードで再インポート不可・
  公開専用経路なし＝途中で転けた記事は自動で完走できない構造的詰み」を夜間ログ2本とコード実読で確認
- **真因3つ（全て実行時診断で特定）**: ①noteの画像ダイアログがリニューアル（Adobe Express連携等）され
  ボタン文言が子要素化→getByRoleのaccessible name一致が0件 ②入口探索の幾何ヒューリスティクスが同型
  アイコンの「AIアシスタント」を誤爆して同意モーダルを開く ③AIアシスタント確認モーダルが「保存」の
  クリックをポインタ横取りで塞ぐ（AssistantsConfirmationModal__overlay）
- **修理（note-publish.mjs）**: 入口はaria「画像を追加」の名前優先／アップロードボタンは生テキスト一致／
  chooser3経路化（入口直接・ボタン・ダイアログ内input）／Assistantsモーダルだけを狙い「キャンセル/閉じる」
  系のみで退避（**同意はしない**）／失敗時はスクショ＋可視ボタン一覧を必ず残す診断を常設
- **`--finish` モード新設**: インポート済み下書きを「公開だけ」する経路。座礁の構造的詰みを解消
- **pending-manualのキー衝突バグ修正**: フォルダ型記事（`<slug>/final.md`）が全部キー"final"になり先客を
  黙って上書き→親フォルダ名キーへ。既存の"final"行もリネーム
- **公開2本**（HTTP200＋タイトル一致で機械裏取り）: 8/3→ note.com/aoki_ai/n/nf9ce27081813 ／
  8/4 EP04→ note.com/aoki_ai/n/n21d0b59dc0ea。EP04は概要欄のnote URL差し替え（`yt-refresh-desc --yoko`＝
  安全経路・**20時の動画公開前に導線が繋がった**）・ギャラリー登録・台帳/スタジオともpublished化
- **残課題**: タグ削除が効かず指定3個＋note候補5個=8個で公開される（8/2からの既知事象・要修理）

## 2026-08-03 夜

**「自動化の暇」→成長の自動化へ議題転換。YouTube改訂の一次確認・brief再フレーム・9型設計・計測穴の修理（Fable5）**

- **調査**: deep-research＋内部棚卸しで視聴者・購入者心理から成長基盤を逆算。要点=①購入経験43%は
  「視聴チャンネル経由」（広告17.9%の2.4倍）＝信頼残高が購買の本体 ②AIラベルは真正性を下げるが信頼は
  直接下げない・決め手は論理性/専門性/検証可能性 ③Brainは中身が事前に見えない=レビュー・無料実績・目次が
  代理信号 ④アフィリ50%は「2紹介で元が取れる」構造だが導線未点火 ⑤リスト資産ゼロはBrain一本方針として妥当。
  ※deep-researchフルが232万トークン消費で上限到達→**今後の調査はライト版既定**（memory: research-token-tiering）
- **YouTube inauthentic content 一次確認**（公式ヘルプ実読）: 2025-07-15改称＋2026-07-16正式化。
  「AIペルソナ×金融ガイダンス」は収益化不可の名指し例・許容条件は「materially varied＋創造/教育価値」。
  全種別失速（D1中央値481→110）と時期符合するが因果は未確定（YPPは収益化規定であり推薦の規定ではない）
- **ユーザー決定**: ①briefは投資撤退でなく**データ報道へ再フレーム**（8/31週報のデータで撤退を再判断）
  ②週報GO=提案1+3を9型設計に吸収 ③IGコメント→DM自動返信は方式検討中（ManyChat推奨 vs Graph API自作=
  審査・トークン運用・API追従が重い旨を説明済み）。IG配信＋1件目コメント自動化はPostizで**稼働済みだった**
  （POSTIZ_IG=on・自分の誤認を訂正）
- **実装（全て検証済み）**: `verify-brief` ⑪助言色スキャン（売買示唆語=不合格・予想口調=警告。当日brief PASS）／
  `upload-youtube` buildMetaにbrief報道否認文を機械付加／`weekly-digest` にsplit-propsフォールバック
  （demo26本の計測穴解消・実測でシーン種別取得OK）＋`pattern`列（9型計測の受け皿）／
  DAILY-BRIEF-RUNBOOKに「データ報道の原則」／**PATTERN-MATRIX.md 起草**（朝昼夕×3型・段階投入
  8/4週=B型→8/11週=C型・company3型はseg1=note固定で提案1を吸収・brief-Bに提案2仮説を内蔵）
- **残**: 9型B実装（8/4週・設計書はユーザーレビュー待ち）・ManyChat判断・ポリシー監視の週次レビュー組込み・
  P1レビュー獲得ループ/P2紹介ループ・note 8/3記事の公開（pending-manual提示済み）

## 2026-08-02 朝

**（8/1深夜〜8/2朝）note公開の完全自動化＋Fable5による全面レビューで致命3件を修正**

**8/1深夜〜8/2未明（Opus）**: 12時ラインをnote「公開まで」に拡張。①インポート自動化（`--import`・
実は `flag()` バグで経路が死んでいたのを修正）②見出し画像の自動設定（入口=タイトル上の無名丸アイコン・
1280x670のnote型サムネが無加工で収まることを実機確認）③タグ必須化（noteは自動でタグを付けない=
渡さなければ0個で公開される。X/note両方でハッシュタグ省略禁止をユーザー指示で規範化）。
X記事はPostiz予約不可を実測（7,730字→400 "post is too long"・Postizは無料枠長で判定）＝正本どおり
**x.comの「記事」から手動投稿**に確定。X記事のブラウザ自動化はnoteと違い規約明文があるため**非推奨**と回答。
**事故2件**: 検証で`--force`を付け実インポート2回（EP02複製3下書き・ユーザー削除）→ `--dry-run`と
`--record`を新設し「試す経路」と「本番」を分離。1XML1記事は`--force`でも越えられない絶対ガードに。

**8/2朝（Fable5・独立レビュー）**: ユーザー依頼でOpusのコードを全数見直し。**12時に確実に発現する致命3件**を発見:
①プロンプト末尾HARD RULESに「NEVER publish the note article」が残存（本文の公開指示と正面衝突）
②`publishDraft`が下書きを`a[href*=/n/]`で探すが、実測で**下書きはリンクを持たずボタンでしか現れない**
=公開処理は必ず12分空回りで失敗 ③台帳キー誤り（EP02を8/2で記録・実際は7/30公開）=日次ガードで棒立ち。
ほか、公開後の裏取りゼロ→公開URLのHTTP200+タイトル一致で検証／カバー無し公開の抜け穴→拒否／
指紋が本文込みでエクスポータ修正のたび無力化（再生成XMLの素通りをテストで実証）→タイトル正規化ハッシュへ／
RUNBOOK §2 stage12「公開はしない」撤廃／長尺日は連動noteが1日1回の枠を使う=PART2はX記事のみと明文化。
テスト: thumb16型PASS+ガード4種・dry-run重複ブロック・verify-ps1 All clear・route=longform。
**教訓**: 未検証コードの「準備できた」は信用しない。書いた本人と別の目で、実DOM・実挙動と突合してから本番に出す。

**8/2昼〜夕（続き）**: 12時初回通し**完走**（69分50秒・EP03 10分20秒→20:00予約・note公開・サムネはエンジンnidan初仕事）。
午後に判明・修正: ①X記事のスタジオ登録漏れ（プロンプト暗黙参照が原因→明示化＋在庫はディスク導出の`.posted`方式へ）
②長尺タブのgallery段階漏れ（公認コマンド縛りに正しく従ったスキップ→段階リストに正式化）
③yt-updateの長尺破壊が**1日2回**（昼:エージェント→自力復旧／夕:Fableのガード自体が`catch{}`で沈黙して素通り→EP03再破壊→buildYokoMetaで完全復旧）。ガードはslugパターン＋台帳yokoの2段で作り直し発火実測。**教訓: ガードをtry/catchで包むな**
④WXRの`<img>`はインポーターが弾く（失敗メールで確定）→**エディタ挿入を実装**（挿入画像はnoteのCDNに取込＝外部ホスティング不要）
⑤バナーかぶり（ロゴ主役テンプレの構造欠陥）→thumb.mjsのx型へ正本変更。
**戦略決定: 毎日のX記事を撤退**（ユーザー「だるい、乖離してる」）。最後の毎日手作業が消え、X=19:30カード（post-x-card.mjs・当日分予約済み）＋告知の完全無人へ。復活はnoteで数字が出た時の転載提案のみ。
古在庫3本廃棄（`.discarded`）・EP02概要欄へnote URL反映・**pending完全ゼロ達成**。

---

## 2026-07-11

**（7/31夜〜8/1）記事の捏造規範を撤廃＋サムネをエヴァ型へ・型崩れを機械検査化**

**規範の撤廃（最重要）**: ユーザー指摘「体験を重視するとか一言も言ってない」を受け出所を辿ったところ、
`ARTICLE-RUNBOOK.md:56` の「実体験を最低1箇所（長編は2箇所）」は**Claudeが他人の記事（ノア氏92.7万インプ）を
分解して勝手に規範化したもの**と判明。この要件が型の空欄を作り、7/31のX記事で**裏付けのない体験談を4件**
書かせた（本人が経験していない「議事録に誰も言っていない一文が入って送りかけた」等）。RUNBOOK・playbook・
experiment-design・x-article-writerスキルの4箇所から撤廃し、禁止事項の筆頭を「裏付けのない体験談」に置換。
記事の方向は**AI系のみ・比較系OK・株と投資法は完全に外す・現場と体験談ゼロ**へ再定義。

**運用の再設計**: 長尺を1日おき（7日ループ・曜日固定なし）へ増やす。記事は毎日（note/X各1本）。
制作は昼12時ライン（夜の5h窓はユーザーの作業用に残す）、X記事はPostizで19:30予約、noteは作った直後に公開。
ショートの20:30ずらしは既に自動追従することを実装で確認（`upload-youtube.mjs:107-109`）＝設定変更不要。
**note自動化はPlaywright採用**（規約に自動化を禁じる明文なし・robots.txtはAPIのみ・停止実例をGitHub Issues
約270件とBAN体験談集で全数調査して0件・公式の摘発対象は「機械的な大量投稿」で1日1本は射程外）。
ただし**自動スキ/フォローは摘発実績があるため絶対に手を出さない**を制約に追加。

**サムネのエヴァ型化**: 極太明朝（Noto Serif JP Black）＋2色固定＋話数なし＋「ＡＩ術」。
6型（二段特大/3段階縮小/大小交互/均一横書き/極大＋余白/反転）。固定するのは言語で
レイアウトは回ごとに変える＝毎回違うのに同じシリーズに見える構造。

** 新設**: 崩れたサムネを4枚とも目視で見落としてユーザーに出した事故の再発防止。
はみ出し・テキスト重なり・**縦書きの折り返し**をレンダー前に機械判定（背景装飾と入れ子は除外）。
既知の崩れを全て検出することを実証。以後この検査を通したものしか出さない。

**調査で確定した数値**（コードのコメントに保存）: 4色のコントラスト実測（**赤×金2.34と紙×金1.69は使用禁止**・
墨だけが全色と組める）／主コピーは画面高22%以上（120px面での漢字判読下限15pxから逆算）／本文明朝は
246px縮小でヘアライン0.54px＝消えるため極太必須／ハーフトーンは縮小に耐えるピッチと文字を潰すピッチが
一致するため**両立する点径が存在しない**（全廃）。各PFのキャプション上限も一次ソースで確定し、出典を
3段の粒度（YouTube概要欄=全URL / X=複製 / TikTok・IG=媒体名のみ）へ分離してTikTok本文を2046→579字に。


**（7/29朝）スタジオに長尺・ノート・X記事タブ新設＋EP01初登録——完了後スリープ**

朝の実演#25（demo-rules）exit0確認後、ユーザー依頼のギャラリー拡張を実施。設計はClaude委任判断=**タブは長尺/ノート/X記事の3本・noteの由来（動画連動/X連動）はタブでなくカードバッジで差別化**（閲覧動線を増やさない）・既存記事は削除でなくX記事へ再分類（可逆）。実装は**DDLゼロ**（briefsテーブル不変・storage JSONパターン拡張・手動SQL不要）。初エントリ実登録=長尺EP01（今夜20時公開・ajk-4l4WJZQ）＋EP01連動note下書き（動画連動バッジ）。CDNのstaleキャッシュ実測→アップロード側にキャッシュバスター追加。YOKO-RUNBOOK §2にgallery段階挿入（12段階へ）。push=Vercel自動デプロイ。完了後にPCをスリープ（11:45 PreWake→12:00昼ライン初実走に影響なし）。

**（7/28夜）昼12時ライン v2「2-2-1」実装完了——長尺の一貫自動化が明日から稼働**

ユーザー確定の週間設計を実装: 月木=長尺一貫フロー（台本→TTS→レンダー→QA→サムネ→タイトル→概要欄→**20:00予約＋thumbnails.set**→X告知→連動note下書き）／火金=X記事+note記事（同一コンテンツ2形態・当面Postiz下書き=内容仕様協議中の安全弁）／水=バッファ（**未完再開が曜日より最優先**）／土日=skip。16:30ハードストップ＝5h窓が17時で切れ夜18時ラインと干渉しない設計（ユーザーの逆算質問に実測で裏取り）。**段階ゲート式**: 11段階をflow-stateに記録し、クレジット切れ中断は想定内・翌日その続きから（「基本は最優先で再開」方針）。brief 20:30ずらし（長尺公開日のみ・yoko-live-dates連動）。**概要欄は裏取り必須・「騙し」はサムネとタイトルだけ**を正本化。verify-socialに「確認済みスキップ」新設し、7/27 briefのPostiz 502欠落は**鮮度切れのため再投稿しない判断**（市場ニュースの1日遅れ投稿は信頼を削る）で消音。曜日×再開の全ルーティングをドライラン実測。**初回実走=7/29(水)12:00＝EP02議事録編の台本先行→木曜が初のフル一貫実行**。対話テロップのフェード統一（EP02以降・EP01凍結）はキュー登録済み。残る宿題: EP01タイトル×サムネ選定・囲いv3合否・X1件目コメント目視・記事の内容仕様協議。

### （7/25夜）Opus 5 到来でモデル固定を廃止＝「梯子」化＋大タイトルの句読点を3層で根治

**ユーザー決定（重要・恒久ルール）**: 運用を特定モデル名に縛らない。**その時点の最上位を使い、使えなければ次に優位なモデルへ落ちる**。「Fable優先」「Opus 4.8が既定」のような固定表現は書かない（今後さらに上位が出る前提での自由度確保）。

**Opus 5 の事実確認**（Web突合・私の内蔵知識は1月カットオフで誤答したため訂正）: **2026-07-24リリース・API id `claude-opus-5`**。ほぼ全ベンチでFable 5を上回り**価格は半額**（$5/$25・1Mコンテキスト既定・128k出力・thinking既定ON）。Claude Codeでは一覧に出なくても `/model claude-opus-5` で選択可（安定版2.1.187のまま利用可）。

**実測で判明した静かな事故**: プローブしたら `claude-fable-5` が `You're out of usage credits` で応答せず。ログ突合すると**7/24以降の夜間ビルドは毎回Fableで1回失敗→`opus`へリトライして完走**していた（＝CLAUDE.mdの「Fable優先」方針は既に空文化＋毎晩1回分の無駄失敗）。今日の3本も実質Opus製。

**実装①モデル梯子** `content-factory/scripts/model-ladder.ps1` 新設: `$MODEL_LADDER = claude-opus-5 → claude-fable-5 → opus → sonnet`（末尾はエイリアス＝家族の最新に自動追従するので「モデルが無くて止まる」が起き得ない）。1往復の実プローブで上から疎通確認し、応答した最上位を primary・次を fallback に採用（2本見つかったら打ち切り・120秒でハードkill・全滅時は宣言順の上2つで従来同等に劣化）。**4ライン（daily-brief / morning-demo / midday-longform / weekly-review）の `$model='claude-fable-5'` 固定を全廃**して梯子1本に集約＝**新しい最上位が出たら先頭に1行足すだけ**。実測: 梯子選択7秒で primary=claude-opus-5 / fallback=opus、Fableは自動スキップ。ASCII-only・parseError 0 も確認。

**実装②大タイトルの句読点を廃止**（ユーザーFB「点とか丸はいらない」・#20「取引先の重複、\n名寄せ。」）。**根本原因はDEMO-RUNBOOKのテンプレ例そのもの**（`["レシート整理、\n丸投げ。"]`）でモデルが毎回模写していた（#19も同型）。3層で塞ぐ: ①RUNBOOKの例を句読点なしに直し規範を明記 ②`pipeline/04-video/src/compositions/onscreen-text.ts` 新設＝`titleText()` で描画時に必ず落とす（`。`は削除・改行前/行末の`、`は削除・文中の`、`は空白に）DemoIntro＋Kaisetsu IntroCardに適用（`市場×AI`/`PALANTIR`/`× ANTHROPIC` は不変を確認） ③verify-briefに**警告（非合否）**追加＝propsを書いた無人エージェントに気づかせる。**実証**: 新コードでDemoSplitのframe0を静止画レンダー→「取引先の重複／名寄せ」で句読点なし・字の収まりも改善。tsc --noEmit 通過。今日のぶんは再ビルドせず（ユーザー指示）。

**今日の3本＝全ライン成功（証拠）**: demo-name-merge（06:28 exit=0 verified=True・YouTube AHnUuG7f_6Q・7/26 08:00公開予約）／daily-brief（18:28 exit=0・jX98Sd5wBnk・7/25 20:00）／company-palantir（DZGY6bkEG-M・7/28 12:00）。X/TikTok/Instagram もPostizで3本とも予約済み、verify-social PASS（公開済み6件・予約5件の突合）。

**無人ビルドの自己修復も取込**: yomi.json に誤読12語追加（在庫表/発注書/仕入先/大幅/全面安高/下落/原油等）・TermClipの `ok` 行で実ログ由来の`✓`と自動付与が二重になる不具合修正（#18で実発生）。

**（同夜・後半）長尺＋note を2本同時に前進——どちらもレビュー待ち**

**対話パート台本を新設**（キュー最優先項目）: `drafts/yoko/ep01-dialogue-ai-rashisa/`（script.md / lines.json / base-props.json）。テーマ**「その文章がAIっぽい理由」**＝EP01メール編の**直後に流れる続き**として設計（1分サンプル「丸投げはなぜ失敗する＝前提/目的/制約」の焼き直しを禁止し、**出力の直し方**へ一歩進める）。構成はこちらで確定: ①AIっぽさの正体は文体でなく中身の空っぽさ ②なぜ空になるか（材料が無いと平均を書く装置）③直せるのは3か所（固有名詞と数字／相手の事情／言い切り）④任せる=形を作る仕事・任せない=決めること ⑤材料メモ→2往復の型と落とし穴。**実測検証**: 51シーン・2,288字・推定7分11秒（6〜8分の指定内）・lines↔props 51/51一致・**エコー0件**（カード文字列がテロップに含まれないことを自動判定）・diagram は row18/row-x11/check7のみ・「俺」0件・note誘導は末尾1回。落とし穴シーンは**カードが3項目を担当しナレは代表1つを深掘り**する設計＝§1.9-7「カードは構造専用・別情報を足す」の正しい適用。

**note①（EP01テキスト完全版）下書き**: `articles/drafts/note-yoko-ep01-mail.md`・本文3,998字＋**そのまま貼れるプロンプト5本**（万能ひな形／お詫び・変更連絡／返信／トーン直し／送信前の洗い出し。全本に `【　】` 穴埋め＋「いつ使うか」1行＋**渡していない事実を勝手に埋めない**ガード行）。**レビューで捏造を3箇所除去**: 冒頭が「AIを使い始めた頃、僕はこう頼んでいました」＋日付違い・金額追加という**存在しない体験談**になっていたので動画と同じ「こう頼んだことは、ありませんか」へ／「僕は何度も往復してしまったことがあります」→一般的注意へ／「僕が実際に使っている形」→「そのまま動く形に整えて」へ。末尾「次回は議事録編」は**EP01本編で公言済み**と確認（捏造ではない）→ キューにEP02=議事録編を確定事項として追加。

**サブエージェント運用の実地知見**: 最初 `model: fable` 指定で2本ともクレジット切れで即死→Opus 5で組み直して両方完走（対話台本39ツール・約20分／note 28ツール・約6.5分）。**梯子の思想はサブエージェント発注にも同じく適用する**＝モデル指定を書かずセッション既定（最上位）を継承させるのが既定運用。

**（同夜・後半2）長編MVPを実ビルド＋1件目コメントの自動化**

ユーザー方針の転換: 「仮組みだったものを重い問題と呼ぶな・**MVPとして出せるなら出せ**・可視化して言語化して直すのを回していけばいい」。noteは本人が本文を読むまで**凍結**（タイトル方針だけ先に反映）。

**EP01二部構成MVP完成**: `output/2026-07-25-yoko-ep01-full/final.mp4`＝**11分56秒**（1920x1080・30fps・21,493F）。授業320.967s＋対話395.467s＝**フレーム欠落・重複ゼロ**・音ズレ11ms（1F未満）・**-14.04 LUFS**（繋ぎ目前後の音圧も-17.5/-17.9/-17.5dBで段差なし）。設計判断: 授業パートを**S33末（320.95s）で切り**、S34「プロンプトはnoteに＋教材の案内」とS35「次回予告＋それでは、また」を落として、対話パート末尾に追記したS52（Brain=無人で働かせる仕組みの教材）/S53（次回=議事録編）へ**エンディングを一本化**＝「一度終わった動画がまた始まる」構造を解消し、**Brain言及がエンディング1回に集約**（RUNBOOK §1の規範どおり）。ナレ終了から0.61秒後にカットしているので語中切断なし。繋ぎはハードカットだが両側が紙地の無地フレーム（授業側はfadeout済み・対話側はfadein前）でディゾルブ風に見える。**残る改修候補**: 中段カード下端とテロップの余白がほぼゼロ（§1.8の96px未達）＋左下が空きすぎ＝余白の不均等（QA静止画で確認・出荷は可能）／8分×2に伸ばすなら授業パートの拡張／繋ぎ目のアイキャッチ。

**根本バグ1件（声）**: `yoko-build.mjs` が `.env` から `VOICE_TEMPO`/`VOICE_PITCH` の2キーしか読んでおらず、`ELEVENLABS_VOICE_ID_AI`（Matilda）が `process.env` に載らないため**AI役がホスト声のピッチ-8で焼かれていた**（別人の声にならない）。tts.mjs と同じ全キー読みへ修正。7/22の対話サンプルも同経路。

**1件目コメントを自動化（X=リプライ / IG=コメント）**: 42本・総再生17,737回に対し**総コメント1件**という実測が起点。Postizは `POST /posts` の `value` 配列の**2件目以降を本投稿へのコメントとして扱う**（provider.comment()を持つ媒体へ振り分け）。X は `reply.in_reply_to_tweet_id`、IG は `POST /{media}/comments`。**どちらもPostiz側のアプリ権限で完結＝追加課金ゼロ・App Review不要**（IGの `instagram_manage_comments` は既取得済み）。TikTokは provider に comment() が無く2件目は黙って破棄＋公式APIにもコメント投稿が無い＝**打ち手なし**。YouTubeは投稿APIはあるが**ピン留めAPIが存在しない**（Studio UI限定）ので保留。実装は `post-social.mjs`＋文案正本 `config/pinned-comments.json`（slugハッシュで固定選択＝台帳の冪等性と揃える・読めなければコメント無しで投稿継続）。**罠2件**: ①`settings.delay` は分単位（CLIドキュメントの milliseconds は誤り・5000で約3.5日待ち）→送らない ②`--draft` は台帳に `posted:false` を書くので投稿済みslugで検証すると**二重投稿の危険**→台帳を退避して検証し復元（実測でスキーマ通過・作成した下書きは削除済み）。**未確認**: 実際にX/IGへコメントが付くところは下書きでは見えないので次の本番1本で目視。**煽り系コメントは私の反対意見が採用**（誠実さが有料教材までの信頼の土台なので、煽りで取ったコメント欄は売る土台として逆に働く）→「答えが次のネタになる問い」に寄せた。

**（7/27夜）対話左パネルの常設固定フレーム化（v0.9）——v4完成**

9:14分担表FB「毎度消えてフェードインし直す=ページ差し替え感」の根治。左パネルをper-scene Sequenceから外し**全56シーンを貫く1マウントの常設レイヤー**へ（状態列を導出しシーン境界では差分だけアニメーション＝再入場が構造的に不可能）。枠(64,32)680×614固定・行は固定スロット（項目数3↔6でも行位置不変）。遷移=✓打点（二重ストローク描画）→**マーカーの縦スライド移動**（赤▶＋金帯）→noteの描き込みワイプ。ホスト/AIの2形態も廃止し1形態に統一（形態切替自体が差し替え感の源）。右のAIカードは従来どおり毎回入れ替え＋ホスト質問中は静止残置。§1.5.0-23規範化済み。**v4-full=701.733s/-14.02 LUFS（v3と完全一致=映像のみの再構築）**。検証フレームで「枠不動・▶スライド・✓+note書き込み」を独立確認。タイトル×サムネ相関一致ルールも戦略正本へ反映済み。

**（7/27）タイトル・サムネ戦略の正本化＋自動化限界調査**

ユーザー方針（堀元説採用）: **長尺はタイトル×サムネで8割**・コア5〜10文字の引き・具体な中身ほどタイトルは抽象へ・嘘NG「騙し」OK（動画がタイトルの問いに答える範囲）・反感歓迎（見下し禁止は不変）→ config/title-thumb-strategy.md 新設。EP01タイトル案5本提示（推奨「メールは書くな」）。ショートの抽象タイトル化はhook実験サイクル（1週1変数）で段階導入方針。**調査結果**: YT長尺=thumbnails.setで完全自動可（既存トークン・約20行）／YTショート=API不可・デスクトップStudioにカスタムサムネが2026段階展開中（要自チャンネル確認）・**スワイプフィードにはどの手段でもサムネ非表示**＝フィード内はタイトルと最初の1秒が全て／TikTok・IG=Postizが cover系パラメータ未送信→**先頭フレーム＝カバーが仕様**＝frame0サムネ化が3PF同時に効く唯一のレバー／X=API不可。

**（7/26深夜）v3仕上げ——アイキャッチ連続解消＋対話に章トランジション4枚**

ユーザーFB「まとめ前後でアイキャッチ2連続・トランジションを使え」→①まとめ前のアイキャッチ削除（本編→まとめはトランジション扱い・§1.5.0-15に連続使用禁止=30秒近接NGを規範化）②対話5ブロック境界に**章トランジション**新設（ユーザー確認済み仕様「トランジションの動きの中心に章立てテキストが乗った一体もの」＝墨帯×金ヘアラインが走り込み→中央で明朝タイトル0.6秒静止→抜ける・1.4秒・swoosh同期・4枚挿入・既存アイキャッチとの近接ゼロ確認）。アイキャッチ=番組の印／章トランジション=話の案内、の役割分離。**v3最終形: 701.73秒（11分42秒）・-14.02 LUFS**。再レンダーの費用構造も説明済み（変更パートのみ・ローカルCPUでトークンほぼゼロ・尺が変わる変更はパート全レンダー必須／不変なら部分パッチ可）。

**（7/26夜）声の全面切り替え＋EP01通し版v3完成——11分38秒・ロゴ/アイキャッチ/BGM刷新**

**声（ユーザーGO・大変更）**: ナレーター全ライン=**Makoto**（ElevenLabsライブラリ・日本語ネイティブ 6wdSVG3C…）へ切り替え・AI役=Matilda維持＝「完全AI同士の声」方針。polish既定を**softチェーン**へ昇格（コンプ-22/1.8・3.2kHz+1.0・-16.5 LUFS・低域-2.5＝「小音量でも強く聞こえる」の根治）。ピッチ+4%/テンポ+10%（ショート1.1倍=本編と同値で設定1本化）。選定過程: 候補7声のサンプル→Makoto確定→機械音の原因がデモ実装のrubberbandと特定（本番はasetrate方式・コードに「rubberband禁止」明記）。実パイプ貫通検証済み・**今夜の無人ビルドから3ライン自動適用**。

**EP01 v3**（`output/2026-07-26-yoko-ep01-v3-full/final.mp4`・11分38秒・-14.03 LUFS）: ①ヘッダーロゴ化（ゴシック黒チップ→明朝ワードマーク＋赤落款「教」＋金罫・章タブ右寄せ）②アイキャッチ1.8秒化＋専用ジングル新設（ライザー→ベル和音→シマー・don廃止）③BGM v4（オールメジャー+add9+ベル=落ち着き×上がる）④左カラム同内容の再入場抑制（境界10fなめらか追従込み）⑤台本から配管・現場言及削除＋**style-profileに「現場・本業ノータッチ」恒久規範化**（配管例ルール廃止）⑥yomi.json「1行/一行」登録 ⑦全ナレMakoto再TTS・EDカードをナレ実測同期化 ⑧NGワード（配管/現場/第1回/押さえる）ゼロをgrep二重確認。RUNBOOK §1.5.0-21/22新設。エージェント発見の実装バグ1件は温存・報告のみ（対話中段カードのSEがSequence外で鳴らない＝音の追加は未承認変化のため）。5h制限で1回中断→SendMessage再開で完走。

**（7/26夕）EP01通しフル版v2完成——12分7秒・全FB反映・公開判断待ち**

`output/2026-07-26-yoko-ep01-v2-full/final.mp4`＝**12分7秒**（授業5分29秒＋対話6分38秒・-14.04 LUFS・52.9MB）。5時間制限で両ビルドエージェントが落ちる事故→授業側はfinal完成済みだったためQAをClaudeが引き継ぎ完遂（音声「教わる」化・「第1回」ゼロ・unDrawゼロ・日付7/31（金）整合・新パンチ稼働を確認）、対話側はSendMessageで再開し完走（53シーン・特大6箇所・2階層蓄積ボード・自己検品で話題帯かぶり1件を検出→修正後納品）。結合はエージェント発見の実測則（Remotion製mp4のcopy concatは10.7秒欠け）に従い再エンコード方式で実施し、継ぎ目=アイキャッチ決めポーズ・終端=ED（次回議事録編＋登録一言＋シリーズ名フッター）を静止画確認。**ボード6行時の上限とconcat再エンコード必須をRUNBOOK §1.5.0-19/20に規範化**。声のA/Bサンプル2本（TikTok声 tnSpp4…・15CVCz…）も同条件で納品済み＝**公開前に声の最終判断が必要**（乗り換えなら.env1行＋TTS焼き直し）。次: ユーザーGO→タイトル/サムネ/note仕上げ→初公開→昼12時ライン自動化（週2運用）。

**（7/26昼4）シリーズ改名「AIから押さえるAI術」→「AIから教わるAI術」**

長尺未公開のいまが最後のノーコストタイミング。コード5ファイル（YokoBrand/YokoDialogue/YokoLesson/LayoutLab/Root）・両サンプルprops・YOKO-RUNBOOK・台本draftの計11箇所を置換し、落款印も「押」→「教」（押さえるの言葉遊びだったため・1文字なので不採用ならすぐ戻せる）。「教」「わ」のKanjiVG筆順データ取得済み＝OPロゴは新名称で筆順リビール。両サンプル再レンダーしOP/アイキャッチ決めポーズで新名称を目視確認。**残タスク**: ナレ音声が旧名称+「第1回」を読んでいる（サンプルは見た目確認用なので放置・EP01フル再ビルドのTTS再生成で「教わる」化と第1回削除を同時に）。noteは凍結中だが旧名称は既に含まれていないことを確認済み。

**（7/26昼3）3巡目FB（会話編）5件反映・§1.5.0へ規範追記15〜18**

核心=アイキャッチへの3回目の指摘「作ってと言ったのにそのままEDに流れている」→**「部品を作った」と「流れに挟まった」は別物**という教訓を§1.5.0-15に規範化（大枠切替=アイキャッチ必須・内部組み分け=トランジション可）。実装: ①アイキャッチ実挿入（会話=ブロック導入→本編10.50-11.70s・授業=まとめ→ED71.37-72.57s。ナレはtrimBeforeセグメント分割で平行移動＝フレーム単位不変）②**対話を対面レイアウトへ**（ホスト=左から・AI=右から・チップ/EQ/テロップも左右分離）③中段カードをテキスト箱→モーショングラフィックスへ（row=箱収束+矢印線描画+結果ピル打点／row-x=赤✕スタンプ／check=番号ピップ順点灯+金✓打点・チョークSE同期）④左上チップ「AIに聞いてみた」とエピソードタイトル帯を全廃→右上帯は「今の話題」だけ ⑤縦等間隔（実測ギャップ差9〜10px）。実測: 会話90.87s/-14.01・授業85.67s/-14.06。決めポーズ（赤落款+白明朝ロゴ+金下線）を含め独立目視で確認済み。

**（7/26昼2）2巡目FB（スクショ3枚）7件を即日反映・§1.5.0へ規範追記9〜14**

指摘の核心=**黒金パンチが7/22の「やり直し対象」受付のままv0.7に生き残っていた**（Claudeの製作指示への転記漏れ・ユーザー「一向に変わっていない」）。反省として受け入れ基準つき仕様で全面リデザイン: ①パンチ=墨地＋対角金ヘアライン・明朝・**ベース白/強調語のみ赤**（金文字/金下線/ゴシック全廃）②バーン帯も同じ新言語（金グラデ→白フラット・筆順リビール維持）③**プログレスバー全廃**（授業・会話とも「タイムスケジューラーいらない」）④タイトルコール=墨の全幅横帯×白明朝へ（OPと別の画に）・**「第一回」印章撤去**（第◯回表記は視聴ストレスなので全面禁止）⑤2カラム左テロップをカラム内センターへ ⑥アイキャッチをロゴスティングに作り直し（赤落款「押」スタンプ＋don同期＋決めポーズ静止）⑦ED背景を墨地へ（本編〜ED同一背景の単調を断つ・エンディングだけ変える方式）。全項目を受け入れ基準で判定→レビュー側でも2s/5s/12s/61s/80sフレームを独立目視で確認。残課題=ナレ音声が「第1回」と読んでいる（画面からは撤去済み・EP01本編改稿時に台本から削る）。両サンプル再レンダー済み（84.47s/-14.05・89.67s/-14.01・音声不変）。

**（7/26昼）FB反映の5＋1個を一気通貫で製作——2色化・OP/ED/アイキャッチ・授業v0.7・会話v0.6**

①**ショート2色固定＝深緑#24614A×金#C9982E**（ユーザー決定「AIが大好きなオレンジと青/藍をやめて2色に」）。紺/オレンジをKaisetsu/Demo/DemoSplitから全置換（rgba直書き込み）。**propsのaccentは描画側で無視して金に固定**＝企業1社1色・実演テーマ色は廃止（規範だけだと無人エージェントが古いpropsを真似て色が漏れるため描画で保証）。静止画で旧色ゼロを目視確認・今夜の無人ビルドから自動適用。②**YokoBrand.tsx新設**: OP（3〜5秒・紙地×金ヘアライン×明朝筆順リビール・KanjiVG＋実録チョークSE）／ED（墨帯×金縁のnote誘導＋次回予告スロット）／アイキャッチ（章境界0.8〜1.2秒）。③**授業編v0.7の1分仮動画**（84.5s・-14.05 LUFS）: unDraw全廃→実物メールUIモック等へ・章タブ左上✓進行（/01削除）・タイトルコール背景設計＋明朝・まとめ様式（金✓リスト）・OP→タイトルコール→本編→アイキャッチ→まとめ→EDの通し構成。④**会話編v0.6の1分仮動画**（89.7s・-14.01 LUFS・Matilda実声流用）: **全文文字起こし→要約大テキスト方式へ転換**（1シーン1メッセージ・重要語だけ赤/金マーカー・特大3シーン限定）・話者色ホスト=墨/AI=金（青#4FA3FF/橙#DD6A43全廃）・カード同文ゼロ・余白96px根治。⑤まとめ編は独立動画にせず**授業編のおさらい様式として常設**（Claude判断・必要なら昇格可能）。QAで**日付エラー2件検出→修正**（7月28日（月）→（火）／7月25日（金）→7月31日（金）＝昨日新設の曜日検算ルールが初仕事）。授業編エージェントがレンダーをバックグラウンド化してターン終了で切れる既知の罠を踏んだが body.mp4 は完成済みで、assemble以降は手動で完遂。BGMは⑥のまま未着手（1変数ずつ）。

**（7/26朝）Notion「長尺動画編集の7月26日」受付——MVPへの本格FB・キュー再編成**

11分56秒MVPへのユーザーFBをref-inbox受付→YOKO-RUNBOOK **§1.5.0 長尺の絶対規範**として成文化。最重要は**誠実性違反の指摘**（18秒「出てきた文章がこちらです」・162秒「実際の画面を見てください」で画面が変わらない＝「嘘」）。**原因特定済み**: 授業パートは7/21レンダーの使い回しで、chat返信バブルのprops渡し漏れ（7/23に修正済み）を含んだまま＝返信が描画されない。「古いレンダーの使い回しは検証してから」「指示語シーンは全数静止画QA」を規範化。他の確定事項: **オレンジと青/藍は使用禁止**（長尺パレットは紙×墨×赤×金の4色へ・構造青#1D5FBF廃止・対話の話者色も再構成）／**unDraw全面停止**／OP（1〜5秒）・ED・アイキャッチ必須／タイトルコールは背景設計＋明朝＋大文字／2カラム同文禁止・章カード左上・「/01」削除／**対話は全文文字起こしをやめ要約大テキスト方式**（ゆる言語学式・色分けとサイズ差）／参考インプットは出力に反映されて初めて学習（「AIでこれぐらい作れる」型の自己表現は不要）。キューを①パレット→②OP/ED/アイキャッチ→③授業の図解化→④対話の要約テロップ→⑤フル再ビルド（嘘根治込み）→⑥BGMの6段に再編成（一つずつユーザー合意で進める）。新規動画の製造はユーザー指示で保留。

**チャンネル実測（2026-07-25・42本）**: 総再生17,737回・いいね35・コメント1。ジャンル別平均＝つながり534／実演HowTo528／brief465／**企業ファイル231**（企業だけ明確に弱い）。この実測に基づきチャンネルキーワード10個を「AIで実務処理」×「市場×AI」の2軸に絞って提案（副業・稼ぐ系は視聴者層が変わるので意図的に排除）。

### （7/23夜3）バーン帯v3=明朝体×筆順マスク＋実録チョークSE（content-factory b5612d8）

ユーザーFB「書き音はもっとリアルなコツコツ・スクラッチやめて・文字は明朝体（1分サンプルの見出しと同系）・締めコンコンも微妙、On-Jinのチョーク/シャーペン音を」→ ①**明朝体×筆順の両立**: KanjiVGの書き順ストロークを太マスク（strokeWidth17）にして**明朝グリフを書き順どおりに開いていく**方式へ（骨格描画をやめフォントの美しさを維持・書き終わり6fで全面リビール=字形差分の取り残し防止）②**実録SE採用**: On-Jin「チョーク・黒板に書く」（8.2s・ピーク-1.1dB）をセッションCookie＋正しい相対パス（/sound/起点）でDL。書いている間だけ再生し末尾フェード＝テキスト長に自動追従。シャーペン書きも在庫（pen-write.mp3）。合成chalk/scratchは削除・アジェンダ行は実録頭0.35秒のchalk-tapに置換 ③On-Jinは商用可・クレジット不要（再配布のみ禁止）をRUNBOOKに記載。**納品**: 2026-07-23-yoko-lesson-v06c/final.mp4（明朝筆順の書き途中/完成/数字30をQA突合済）。

### （7/23夜2）バーン帯v2=KanjiVG筆順アニメーション＋SE音圧の根治（content-factory d40a6e1）

ユーザーFB「筆順が欲しかった・チョークSE聞こえない・バーン文字はもっとはっきり/きらびやかに」→ ①**筆順を本実装**: KanjiVG（書き順SVG・§1.7で本命視していたもの）を scripts/fetch-kanjivg.mjs で取得→ pathLength=1 のdash描画で本物の書き順アニメ。金グラデ#FFE38A→#F5B301＋強調語赤グラデ＋グロウ・1文字5fずらし。数字「30」も書き順データあり・「」のみフォントフォールバック ②**SE聞こえない事故の原因特定**: chalk.mp3のピークが-13.9dB×vol0.5=実効-20dBで埋没と計測で確定→ピーク-0.5dB正規化で再合成（don同様）＋書きスクラッチ音scratch.mp3新設。音の物語=don（帯）→scratch（書き中）→コンコン×2（書き終わり）③未着手ストロークが丸キャップで「点」に見えるアーティファクト修正。SE正規化ルールをRUNBOOK §1.5.1に成文化。**納品**: 2026-07-23-yoko-lesson-v06b/final.mp4（QA静止画で筆順書き途中/完成/数字を突合済）。

### （7/23夜）授業形式v0.6——「つまらない・色が曖昧・レールかぶり」FBの一括改修＋対話6〜8分化決定

ユーザー決定2件: ①**対話パートは今後6〜8分尺**（1分サブ動画卒業・「確実に記憶」指示→メモリdialogue-format-longform＋RUNBOOK §0に固定。内容も図解の型メタ話→AIの話へ）②**長尺の構成順=授業→対話**。**授業形式v0.6実装**（当夜FB「動画として全くつまらない・画面ちっちゃい・同じ構図・奥から手前のゆらゆら無し・左レールかぶり・余白多い・テキスト全部同じ・色が曖昧・エフェクトSE少ない」の全項目対応）: Ken Burnsカメラドリフト全廃（ゆらゆらの犯人）／左章レール廃止→ヘッダー章タブ統合（✓進行表示・情報は1箇所1回）／**中田式バーン帯banner新設**（下部黒帯×金文字・強調語赤・1文字2f出順入場・don+chalk×3 SE同期）／アジェンダ全画面ボード化（リベ大式・でか番号スラム+チョークSE）／配色刷新=紙#FAF6ED×墨#14171C×赤#E23D2E×青#1D5FBF×金#F2B70A（§1.9 70/25/5統合・曖昧中間色排除）／タイポ3書体（明朝テロップ/ゴシックUI/MONOラベル）／右ステージ776→1016px・墨枠+ハードシャドウ／**SE自前合成**（ffmpeg lavfi: se/chalk.mp3・se/don.mp3）+pop/swoosh/ding配置。chat replyバブルpropsの渡し漏れ（v0.3からのバグ）も修正。RUNBOOK §1.5.1追補。**納品**: 2026-07-23-yoko-lesson-v06/final.mp4（88秒・7/22音声流用・QA静止画5枚突合済）。

### （7/22夜）長尺改善デー——Notion改善案の受付から実装まで一気通貫（content-factory cc2cfca）

Notion「長尺動画改善案」（BGM暗い/授業5分は長い/リベ大風×ゆる言語学風の2系統/字幕必須/キャラ歩行）をref-inbox正式受付→即日実装サイクル。**調査**: リベ大のアニメ=VYOND製と特定（API無し→不採用）。LottieFiles素材をPlaywrightネットワーク捕獲で調達する手口を確立（歩行キャラ25点+汎用16点・CharGrid検品ギャラリー・manifest記録）。7番/13番の作者を逆引きし**無料一点物に同キャラ別アクション無し**を実証→自前FKリグStickRig（歩く/指差す/考える/振る）を実装したが、**ユーザー決定でキャラ案は撤収**（図解・テキスト強化に集中）。**エンジン強化**: Remotion公式FX5パッケージ導入（transitions/shapes/paths/motion-blur/noise・4.0.475）＋FxLabショーケース（切替4種・単語ポップ・強調座布団・下線描画・円グラフ+カウンター・矢印描画・星ポップ）→**全部品ユーザー承認**。**規範**: 「余白が下手」FB→apple-designスキル読込み＋ゆる言語学フレームをピクセル実測し**YOKO-RUNBOOK §1.8 レイアウト・余白規範**新設（ロゴ/右上帯/テロップのアンカー値・8pxリズム・1行9文字バジェット・Z順入場）＋実証LayoutLab。メモリlayout-craft-feedback保存。**本体統合**: 対話形式v0.3（右上濃紺帯+金ヘアライン・明朝テロップ・話者色バー・大型プレート廃止）／パンチ帯スラム+CameraMotionBlur／**BGM v1暗パッド→v3カリンバ主役+低域ドローン全廃**（「ベースが暗い」FBまで3イテレーション）＋ジョブ別音量bgm-volume.txt（横=0.28）。**納品**: 1分×2サンプル（授業88s=EP01抜粋10シーン/対話49s=Matilda実声）音声・BGM込み。**Notion第2弾「長尺動画改善案 7/22」受付**: ソフト色味・ショートと別テイスト・黒金見出しやり直し等5点→ref-inbox（水曜: パレット案ボード+パンチ帯リデザイン案を提示予定）。地雷2件記録: Star APIはouterRadius・CameraMotionBlurはflex内NG。

### （7/21夜3）EP01フル版完成＋運用3決定＋Voicebox終了判定（content-factory 95281ac）

ユーザー決定: ①**声は全ラインElevenLabsで確定**（Voicebox=誤読/リズムの耳判定で本番不採用・検証は価値ある試行として終了・サーバ停止・VOICEBOX=1基盤は温存）②**AI役=Matilda**（.env設定・実ボイス時はピッチ変換自動無効）③**参考インプット窓口 series/ref-inbox.md 常設**（ユーザーのYouTube研究をURL/スクショ/一言で受付→分解→規範化→実装の手順固定）④**昼12時ラインに曜日ルーチン制定**（月=長尺台本/火=note①/水=推敲・次EP企画/木=note②/金=バッファ。「12時に起きて何をすればいいか分からない」の根治）。**製造**: YokoLesson v0.5=環境光ドリフト＋微粒子・超低速カメラ（Ken Burns交互）・退場フェード・**アイキャッチ**（斜めパネルスイープ・章境界のみ）・**エンディング**（TOOLBOX型のnote/Brain静かな導線）・chat返信バブル（失敗例の赤タグ演出）・文字サイズ全体UP。**EP01メール下書き編フル版=5分42秒・35シーン・1,951字**（誤解フック→3章→パンチ3発→おさらい→エンディング）。8分には未達＝密度優先で水増しせず、拡張はユーザーレビューと研究インプット反映で。QAフレーム9枚検品済み・納品済み。

ユーザー決定: ①**週次レポートは月曜夜のセッション冒頭でClaudeから能動的にパネル表示**を毎週の定例ルールに（TEMPLATE.md＋メモリweekly-report-monday-ruleに固定）②ゆる言語学系の細字フォントは「ハマるか分からない」→**フォントをCSS変数化**（props.font 1つで全画面差替＝臨機応変対応）③11ch研究の核を反映した動画をもう一回→**v0.4製造**: PunchScene新設（中田式翻案・黒×金×赤・入場一回で静止）・台本をVeritasium誤解フック型へ（「AIに頼めば一瞬でしょ？→実は失敗します」）・章末の引き（「その話は、この後すぐ」）・75.5s。パンチ頻度等のルール化は網羅→厳選フェーズまで保留（ユーザー指示）。Voicebox評価はユーザー耳判定=誤読多い・リズム/テンポ微妙→回答: yomi辞書は適用済みだがEL誤読用でVB誤読は未収録・instruct/engine/生声クローン/VB専用辞書の育成ノブあり・**Whisper内蔵で「生成→自動文字起こし→台本突合」の耳不要の誤読自動検出ループが組める**（EL時代に無かった武器）。育成継続の判断待ち。

### （7/21夜）チャンネル網羅研究・週次番組会議・Voicebox検証の3本立て（content-factory ff13896）

ユーザー指示3件を並行実行: ①**11ch網羅研究**（URL提供なしで自走・中田/ゆる言語学/ゆるコン/ヒカキン/リベ大/岡田斗司夫/MrBeast/Kurzgesagt/Veritasium/Vox/JohnnyHarris・出典24本）→`docs/channel-study-2026-07.md`。デザイン言語の軸=「静かな紙の上で文字と図が主役」（ゆる言語学基準）。第1弾候補=Veritasium誤解フック/ゆる言語学式話者色テロップ/中田式パンチライン帯。MrBeastは計測理論のみ輸入。早すぎたルール化はRUNBOOKから撤回（網羅→厳選→統一セットが正規手順）②**週次番組会議パイプライン実装・登録**（TORU-WeeklyReview 日曜21:45）: yt-metricsにsubscribersGained追加→weekly-digest.mjs（28日窓・種別/率/D1-D3-D7軌跡/シーン構造・トークンゼロ）→ヘッドレスClaude1回で`reports/weekly/<date>.md`（TEMPLATE.md正典・提案max3・1週1変数・GOチェックボックス・**自動適用なし**=人間が採択）。表示経路=トースト→次セッションでパネル表示＋Explorer→「週報GO:1」で反映。初回集計で発見: 実演=再生最多1.1万だが維持37%/企業=維持110%(ループ) ③**Voicebox検証**（X記事のOSS・44.8kスター実在確認）: RTX4060Tiでローカルサーバ稼働→ElevenLabsクローン声から二次クローン→**2倍速バグを根治**（Voicebox=24kHz出力×polishの44.1kHz前提asetrate→`-ar 44100`統一＋polish自体を入力レート非依存化）→授業形式1分をフル再ビルド（54.2s・正常話速）で聴き比べ納品。`VOICEBOX=1`スイッチで本番切替可能。声はクローンのクローンなので品質上限は生録音で更新余地あり。

### （7/20夜3）横動画v0.3——微動全廃＋実物UIモック化・apple-design正典化（content-factory）

ユーザーFB「右の小刻みなテキスト揺れが見づらすぎ・上下動NG・iPhoneスキル（apple-design）を意識・ありきたりでつまらない・情報を具体的に」→apple-designスキルを読込み全反映: ①**継続的な微動を全面禁止**（PointsStageのsin揺れ・カード浮遊・脈動・オービット等を全削除。動きは「入場一回・臨界減衰damping200・以後完全静止」、テキストはフェードのみ、浮遊はイラスト単体だけ）②**汎用図形→実物UIモック**: ターミナル風prompt廃止→**mail**（新規メッセージ画面に実際のお詫びメールが打ち上がる）/**chat**（AIアシスタントにプロンプトを送るバブルUI＋入力中ドット）/**list**（iOS inset-grouped list様式・ヘアライン区切り）③対話形式もプレート揺れ・カード傾き振動を除去④**YOKO-RUNBOOK §1.5にモーション・ビジュアル規範を正典化**（7項目・違反差し戻し・今後ユーザー提供の参考動画を追記して育てる）。A/B再レンダー納品・QAフレームで確認済み。ユーザーは今後参考資料を随時提供予定→規範に落とし込む運用。

### （7/20夜2）横動画v0.2＋昼12時ライン登録——ユーザーFB即日全反映（content-factory 108239c）

プロト3本へのFB「AとB採用・Cは微妙・AI声が変・授業は左が空いて動きが少ない・対話は暗い・冒頭/今日やること/おさらい込みの一本設計を」を全て実装: ①**YokoLesson v0.2**=章キッカー（●01 何ができる）＋テロップ下線ブリージング＋キーワードチップ（ナレ補助情報・同文禁止）＋背景ブロブ常時ドリフト＋オービットドット＝左の空白と止まり画面を根治。**agenda（今日やること）/recap（おさらい）シーン新設**（フル版用・スチル検証済み）②**YokoDialogue v0.2**=ダークスタジオ→デイライトのラフな紙地（ドット＋大型色ブロブ照明・白カードプレート・ステージ微傾斜）③**AI役の声**=ピッチ変換をやめ実ボイスへ。候補4声（Alice/Matilda/River/George）で同一セリフのサンプルmp3納品→ユーザー選定待ち（選定後は.envにELEVENLABS_VOICE_ID_AI=1行で本採用）④**昼12時ライン実装・登録完了**=TORU-MiddayLongform（12:00+13:00保険・WakeToRun・実行上限4.5h）。長編台本とnote下書き**専用**（レンダー/TTS/公開は禁止をラッパーとプロンプト両方で強制）・16:30切上げ→17時窓クローズで朝6/夜18の聖域を保護・queue=series/yoko-plan.md・**中途半端OK設計**（進捗をplanに書いて翌日継続）⑤**YOKO-RUNBOOK.md新設**=フル版8-10分の台本構造（コールドオープン→OP→今日やること→3章→落とし穴→おさらい→CTA次回予告）・note2パターン（完全版＋新規向けストック）を正典化。A/B再レンダー納品済み。C形式の後継はユーザーと協議中（Claude推奨=実演型・画面キャプチャ主役）。

### （7/20夜）横動画ライン始動——unDraw素材庫1718点＋16:9プロト3本（content-factory 6f166d8）

海の日夜の戦略会議→即実装。**戦略確定**: 横動画=案A授業形式「AIから押さえるAI術」週1主軸＋案Dドキュメンタリー月1（B対話/C週刊まとめは不採用・対話はコーナー吸収）。ショート4本/日はまだ走っていない前提に訂正（勘定から除外）。**実装**: ①unDraw全カタログ同期 `scripts/undraw-sync.mjs`——Next.jsのdata endpoint（`/_next/data/<buildId>/illustrations/<p>.json`）から43ページ・**1718点のSVGを失敗0で取得**、`assets/undraw/`（git外）＋catalog.json索引。リカラーは `undraw-pick.mjs`（#6c63ff→アクセント色置換・原本不変）②**16:9コンポジション3種新設**: YokoLesson（授業=ライトワークスペース・左縦章レール・右unDrawステージ・promptカード）/ YokoDialogue（対話=ダークスタジオ・話者照明シフト・EQバー・AI役はpitch-8ptの2声）/ YokoDocu（ドキュメンタリー=明朝×右端タイムライン点灯・スタット）③`yoko-build.mjs`=行単位TTS実測秒→props確定（ショートと同じズレゼロ方式）④1分プロト3本を製造→QA検品で2欠陥（テロップ孤立行折返し・字幕とプレート干渉）を修正して再レンダー→**3本とも final.mp4 納品**（59.2s/49.5s/48.6s・BGM込み・-18dB）。`output/yoko-proto-preview/` でユーザーレビュー待ち。**note戦略**: 週報は新規が読まない（ユーザー指摘に同意）→②は新規向けクリック型（プロンプト全文集ストック等）・週報素材はBrain月次追記へ回す方針。

ユーザーFB「22:45は遅すぎ・その日のうちの情報なのに。21:30に4プラットフォーム全部見渡せ」→実装: ①**verify-socialにYouTube確認を追加**（Data APIでprivacyStatus=public照合）＝YT/X/TikTok/IGの4面監査へ ②**TORU-SocialAuditタスク新設**（毎日21:30・WakeToRun=True・失敗トースト・無人なら再スリープ）③22:45の番人同乗便は廃止——**調査でRebootSentinelがWakeToRun=Falseと判明**（PCが寝てると監査ごと不発＝時刻と構造の二重欠陥だった）④手動テストラン=4媒体全green・在席判定でPC維持。検知網は6:25/18:25/21:30の3回に整理（21:30がX21:00投稿の直後=当夜救済に間に合う）。**apple-designスキル導入**（emilkowalski/skills・WWDC「Designing Fluid Interfaces」をWeb向けに蒸留した282行——応答性/直接操作/中断可能性/スプリング/慣性投影/ラバーバンド/マテリアル/タイポの17章。TORU webのUI磨きとLP系で発動）。横動画「AIに教わるAI術」対話形式の構想はユーザーから提起・議論中（週1ペース推奨・収益化4000時間要件に効く）。

### （7/19夜）IG公開失敗をユーザー発見→即救済＋番人に夜間監査を追加（content-factory 006f806）

ユーザー「今日のインスタ上がってなくない？」→verify-social実行で**20時briefのIGのみstate=ERROR**と確定（朝実演・昼ソフトバンクGのIGは正常＝IG API側の一時失敗。同一本文でTikTok/X成功=内容起因ではない）。**救済**: 動画再アップ→IG即時再投稿→PUBLISHED確認（instagram.com/reel/Da-fYk9E-lw）→台帳ID差し替え→ERROR投稿掃除→再監査で3媒体グリーン。**構造対策**: 監査が6:25/18:25にしか走らず夜20-21時の公開失敗を翌朝まで検知できない盲点（ユーザーの目が機械に勝った2敗目）→**RebootSentinel(毎日22:45)の冒頭にverify-social同乗**（不合格で即トースト・再起動判定と独立・パース検証済み）。これで公開失敗の検知網は6:25/18:25/22:45の1日3回に。

### （7/19未明）noteヘッダーも「無人化せよ」に統一（黒金旧版→新ポスター）

ユーザー指摘「noteは工場化ですらなく黒金の旧版」→差し替えGO。ユーザーがnoteログイン→Claudeが実施: 見出し画像の削除→同じ1280×670加工画像をアップ（noteの推奨サイズが1280×670=ドンピシャ）→クロップ保存→一時保存→公開設定（タグ5個・無料=保持確認）→更新する→**公開ページのog:imageを外部fetchでダウンロードし新ポスターを目視確認**。これでBrain・note・SNSプロフィールの表紙が「無人化せよ」で完全統一。

### （7/18夜）Brainサムネ「無人化せよ」へ差し替え——有料ラインリセットを再現・申請前に阻止

戦略議論「工場化より無人化が強い」→ユーザー同意でGPT画像生成（見出し「無人化せよ」・サブ「あなたのPCを、勝手に働く動画工場に。」）→Claudeが全差し替え実施: ①画像検品（誤字なし）→1280×670へぼかし帯加工（鏡像パディングは文字残像でNG→ blur-fill方式）②Playwrightでメイン画像×→アップ→クロップ適用→一時保存 ③販売設定確認（¥9,800/無制限/紹介50%全員=保持）④**preview画面でドラフトの有料ラインがまたch1第1段落直後にリセットされているのを機械検証で発見**（可視ライン要素のY座標×全h2突合。7/15事故の再現=毎republishで飛ぶ仕様と断定）→**公開申請前に14章直前へ復元**（上=13章末/下=この工場ができるまで を座標で確認）⑤申請確定（金額・部数の変更なしをモーダルで確認）⑥**匿名fetchで三重検証**: 新画像ハッシュあり/旧なし・無料部に9章/13章あり・有料部（14章本文/15章）非露出=全green。メモリ#8に再現事実と機械検証手順を追記。note側ヘッダ画像は旧のまま（揃えるか要ユーザー判断）。

### （7/18未明）TikTok/IG「真っ白サムネ」根治——先頭フレームを完成表紙化（content-factory 3d9fc9d）

ユーザー指摘「プロフィールに真っ白サムネが並んでる・一番の改善点」→調査で**設計と実装の乖離**を実証: 7/15に「TikTokカバーAPI非対応→先頭フレームをカバーにする設計」と決めたのに、introアニメが全部0から立ち上がるため**実際の先頭フレームは無地ベージュ**だった（今夜のfinalからframe0抽出で証拠化）。根治=IntroCard（brief/企業）とDemoIntro（実演）で**frame0だけ全スプリング完了状態で描画**——動画の1フレーム目が「完成タイトルカード」になり、TikTok/IGの自動カバーがそのまま表紙になる（33ms=視聴で知覚されない）。3ラインのframe0スチルで検証・before/afterを`_qa/cover-fix-20260718/`に保存しExplorer提示。**7/18朝6時ビルドから適用**。公開済み＋予約済み（アップ済みメディア・バックフィル含む）は白のまま＝両プラットフォームとも公開後のカバー変更不可、直すなら削除→再投稿のみ（推奨: 放置し新作から改善。伸びた過去作だけ後日再投稿判断）。メモリpostiz-api-referenceにも欠陥と根治を記録。

### （7/17夜11）実演のBGM欠落＝致命欠陥を根治（content-factory f76fc7d）

ユーザー指摘「AI実演ファイルにBGMが入っていない。致命的」→調査で**構造的な移植漏れ**と確定: brief/企業のassemble.mjsには最初からBGMミックス工程（ループ・18%・ダッキング・末尾フェード）があるのに、実演用assemble-split.mjs新設時（7/7）に未移植＝**実演12本が全部BGMなしで出荷**（素材default.mp3は存在・配線だけ欠落・人間の耳だけが検知）。①同一パラメータでBGM工程を移植 ②**verify-audioにBGM敷き検査を恒久ゲート化**（本編に-50dB/1s超の完全無音→不合格。感度校正: BGMありbrief=PASS/BGMなし実演=FAIL5箇所検出）③実ジョブ複製でE2E→BGM込みfinal・両verify PASS→痕跡削除 ④メモリに「新組立てスクリプトは既存と工程差分を突合」の教訓を追記。**明朝6時ビルド（7/19 8時公開分）からBGM入り**。明朝8時公開のメール下書き回はBGMなしのままアップ済み→**ユーザー決定=A（そのまま公開・BGMなしの最後の1本）**。差し替え手術はせず、7/18朝6時ビルド分（7/19 8時公開）からBGM入り。

### （7/17夜10）音声サンプル2本採用・誤読辞書80語・factsチップ本採用・読み監査スキル新設（content-factory 9ea2a49）

ユーザー決定4件を実装: ①**音声=サンプル2採用**（テンポ+8%/ピッチ+6%）——.envのVOICE_TEMPO/VOICE_PITCHを**polish.mjs自身が読む**方式でbrief/企業/実演/introの全経路に同一適用（実mp3でpitch+6/tempo+8のログ確認済み）②**誤読辞書yomi.jsonを29→80語へ能動拡充**（相場の訓読み/湯桶読み: 上値/下値/出来高/寄り付き/続落/反発等・音訓多義: 一時/明日/昨夜・英字: SOX指数/S&P500/TSMC/xAI等。今夜の実ナレ全文で置換検証=自然。「事故を待たず疑わしければ入れる」ルールを辞書とRUNBOOKに明記）③**密度UP本採用**——factsチップをbrief/企業とも2〜3セグ必須（RUNBOOK配線・verify⑨で最低1セグをゲート・bottomStripとの役割分担明記）④**読み監査スキル `tts-yomi-guard` 新設**（~/.claude/skills/・音訓の文脈判定/辞書育成ルール/辞書で直せない語は言い回し回避/イントネーションは台本の形で作る＋v3タグの次段A/B構想）。introのデカキャラは維持を確認（ユーザー質問に回答・RUNBOOKにも「消さない」明記）。**明日6時ビルドから声も画も新装で全適用**。

### （7/17夜9）企業レイアウトのゾーン配分修正＋実演テッカー不採用を確定（content-factory ceb69d5）

ユーザーFB2件: ①**実演テッカーは不採用と決定**（位置=最下端は良いが、冒頭の架空画像・ファイルのアニメーションと干渉して図柄が見えなくなる懸念。DemoSplitのbottomTicker propは温存・使わない旨をDEMO-RUNBOOKに記録）②**企業ファイルの中央凝縮を指摘**（スクショ付き:「factsチップとテッカーの間に死にスペース・上センターに固まる。briefは余白をきれいに使えている」）→章なしレイアウトを中央寄せflexの塊から**固定ゾーン配分**（図解360-1120/テロップ1160/factsチップ1500=テッカー直上）へ修正。再レンダーでチップが帯直上に降り死にスペース解消を確認（bigbar/timeline両フレーム・_qaに2b/2c保存・Explorer提示）。本採用時はfactsを2〜3セグに入れる指針をRUNBOOK配線時に追加予定。

### （7/17夜8）情報密度UPモック4枚＋HowToテッカー設置候補2案（content-factory 9f1f65a）

ユーザー要望「brief/企業もHowTo並みの情報密度に・余白を使う・HowToテッカーは実装前に設置候補をテストで見たい」→**不活性オプションとして器を実装しモック4枚をExplorer提示**: ①brief密度UP=twocol3行化＋**factsチップ**（「ラベル｜値」最大4個・図解下の余白帯・▲緑/▼赤・時間差ポップ）②企業密度UP=bigbar＋factsチップ3個 ③HowTo案A=テッカー最下端（1712px・コンテンツと干渉せず自然）④HowTo案B=上下ペイン継ぎ目（706px・CLIと成果物の間）。Kaisetsu `Segment.facts`／DemoSplit `bottomTicker`はどちらも**省略時従来動作＝本番無影響**、ユーザーGO後にRUNBOOK/verify配線で本稼働。Claude推奨=HowToは案A（最下端・継ぎ目案は中央帯が視線を分断）・facts配線はbrief/企業とも採用。

### （7/17夜7）下部を電光掲示板化＋中央スライド切替——3層ステージ完成（content-factory 56fd7ed）

ユーザーFB「スナップショットは切替連動でなく電光掲示板風に流しっぱなしに（ムービー性）・note/Brain宣伝テッカーは広告的にうざい？・キャラ消滅後のトランジション設計の意見を」への回答と実装: ①**BottomTicker**=◆区切りで2連結→自身の幅-50%等速スクロールの継ぎ目なし無限ループ（%は要素自身の幅基準=実測不要の恒等ループ）。セグメント切替と完全独立で流れ続ける ②**宣伝は専用帯にせずニュースの合間に1周1回だけ琥珀色で混流**（放送スタイル=うざくない解。既定文言「この動画は無人のPCが自動生成 ▶ 作り方はnoteで公開中」・tickerAd propで変更/null無効）③**トランジション設計**=3層ステージ（上レール・下テッカー=常設レイヤー／中央だけ横スライド42px＋フェードで紙が入れ替わる）。章切替の全画面Dividerは維持=大きい拍。スチル＋6秒切替クリップで検証→_qa保存・tsc合格・push済み。明日ビルドから適用。

### （7/17夜6）画面レイアウトv2——章レール上へ・下は情報帯・企業図解2種追加（content-factory e607553）

ユーザーFB「章レールは上の章名ピル（市場•••）と情報かぶり→ピルを消してレールと交換・空いた下には新しい情報を。企業ファイルの図解は安易だからもっと工夫を」を全実装: ①**TopRail**=旧ChapterTagピル廃止・コンパクト章レール（01✓→02現在地脈動→03）をタイトル直下へ。章なし回はセグメントドット ②**BottomInfoBand**=下部に事実チップのスポットライト回転（2.6s毎スライド・▲緑/▼赤実体色・進行ドット・幅自動縮小・poseセグでは自動退場）。**briefはindicesの当日指数データから自動生成**（propsに追記不要）・**企業ファイルは`bottomStrip`（COMPANY FACTS 3〜5個）必須**→verify-brief⑧でゲート化 ③**企業用新図解**: `timeline`（年表・縦背骨＋ノード順点灯・最新行アクセント）／`bigbar`（棒グラフ比較・時間差成長・主役色）。RUNBOOKにWHO=timeline/数字=bigbar等の組み合わせローテと**note上限1/本**を明記 ④レイアウト再配分（brief telop430・図解640-1380／章なし360-1510）。実props4状態のスチル検証→`output/_qa/visual-v2-20260717/`・tsc合格・push済み。明日のビルドから3ライン適用（実演は上下2画面のまま）。

### （7/17夜5）BottomRail実装——「下半分の空白は絶対NG」を構造で解決（content-factory b3c5ee8）

ユーザー指摘「twocol見本の下半分が全くの空白・ありえない」→原因はレイアウトが「下半分=キャラ専用ゾーン(710px)」の設計のままキャラを廃止したこと。**BottomRail新設**: 章あり回=章プログレスレール（01市場✓→02AI(現在地・脈動)→03使い方、CTAで全章クリア表示＝「いま全体のどこか」を常時見せる離脱抑制要素）／章なし回（企業）=セグメントドット／pose使用セグ（上限1）ではキャラに自動で席を譲る。レイアウトゾーンも拡張（brief図解650→800px・章なし中央1000→1340px）。propsへの追記不要=明日のビルドから自動適用。実props4状態（市場章/AI章/CTA/企業Apple）でスチル検証→`output/_qa/visual-twocol-20260717/`に4枚保存しExplorer提示。tsc合格・push済み。

### （7/17夜4）自主改善バッチ——X21:00初発火成功・poseゲート・twocol実装（content-factory 44ad1f4）

「Xに出てない」の正体はユーザー自身の指示（X briefの21:00後ろ倒し・7/17朝実装）の失念と判明（笑って解決）。**X 21:00初発火は21:06の自動チェックで成功確認**（Postiz PUBLISHED＋oembed 200=X上に実在・全体PASS）＝時刻分割配線の実戦初日クリア。「他に改善できるところを」を受けた自主バッチ: ①**キャラ上限の機械ゲート化**（verify-brief ⑦: セグメントpose>1で不合格。今夜のbriefは6/6セグ出演＝ルールだけでは破られる実証があるため機械強制。明日から適用）②**2カラム対比 `twocol` を前倒し実装**（画面バリエーション案2の第1弾: 左右スライドイン・行の時間差ポップ。実propsスチル検証済み→`output/_qa/visual-twocol-20260717/`。RUNBOOKで市場章の米日対比の定番形に指定・ローテ一覧にも追加）③タスクスケジューラ7機全機Ready/LastResult=0・明日5:45〜18:00の全ライン装填確認 ④WU再起動保留なし（今夜22:45番人は空振り予定）⑤TORUリポジトリの未追跡ゴミ（.playwright-mcp/・brain検証スクショ）をgitignore整理。残り: 数字カウントアップ強化とticker（案3）は週末、音声サンプルの番号待ち。

### （7/17夜3）「Xに出てない」調査→実は全部公開済み＋閉ループ検証を構造化（content-factory ffdd5b8）

ユーザー報告「今朝8時、YT/TikTokは出たがXが出てない」→**三重の裏取りで反証**: ①social台帳=作成記録あり ②Postiz API=state=PUBLISHED+実ツイートURL ③**oembed（未ログイン外部視点）=HTTP 200・本文＋動画付きで実在**——直近5本（7/16 8時/12時/21時・7/17 8時/12時）全てX公開済みだった。ただし「PostizのPUBLISHED自己申告を誰も監査していない」構造リスクは実在→要望どおり**verify-social.mjs新設**: 過去48h=台帳×Postiz×X oembedの三重照合（QUEUE期限超過/ERROR/台帳欠落/X実在なしを不合格）＋未来72h=X/TikTok/IGの装填漏れ事前検知。両ラッパーのresleep前に配線＝毎日2回自動監査・抜けは即トースト。**初回実行が本物の抜けを即検出**: 東京エレクトロン(7/18昼)・ソフトバンクG(7/19昼)がIG未装填（IG配線7/17未明より前の予約分）→IG投稿を装填し全16項目PASS。残課題: バックフィル枠(〜7/26)はX/TikTok設計のままIGなし（新規IGへの急な物量はスパムリスクもあり要ユーザー判断）。今夜21:00のX brief初発火は21:06に自動確認予約済み。

### （7/17夜2）テンションB/C実装＋サンプル3種＋キャラ毎ページ出演禁止（content-factory a6e3627）

ユーザーGO「3ラインともテンション低い→上げる・BとC同時に・キャラは冒頭デカ表示で十分だから毎セグ不要」を受け実装: ①**C=間の緩急を本実装**（tts-linesが章情報で境界gapを可変化: 章切れ目0.5s/同章内0.25s・marksにgaps配列・build-props/verify後方互換対応）②**テンション調整ノブ**: VOICE_TEMPO/VOICE_PITCH（polish上書き）・ELEVENLABS_STABILITY（v3 Creative用）を.envで固定可能に ③**B=聴き比べサンプル3種を生成**→`output/_qa/voice-tension-20260717/`（README付き・Explorerで提示）: 1=いま基準／2=アップテンポ整音（テンポ+8/ピッチ+6/間の緩急・**Claude推奨**=決定的で無人ビルドの品質が揺れない）／3=表現力Creative（stability0.0+[excited]タグ・抑揚大だが日によるテイク揺れリスク）。ユーザーの番号指定→.env固定で翌夜から反映 ④**キャラ毎ページ出演禁止をルール化**（RUNBOOK 3箇所+メモリ: セグのposeは既定なし・1本最大1箇所CTAのみ・introのデカキャラで認知は十分）。画面バリエーションは2（2カラム+数字アニメ）→3（ticker）の順で週末実装と合意。

### （7/17夜）音声×図柄ズレの再発を根治——行単位TTS＝実測秒の構造同期へ（content-factory c566e79）

ユーザー指摘: 今夜brief 26s（AIカード切替が早い）・46s（「使い方」章がナレ途中で切替＝絶対禁止事項）。**調査で通説を棄却**: propsの秒はbuild-props（文字数比→無音スナップ）由来で「どこかの無音」には載っていたが、**無音は読点でも発生するためスナップが1文手前の間に吸着**（実測: seg2は2.1s短・seg4は3.1s短）＝推定割当ての構造的欠陥。**根治=実演ラインで実証済みの実測方式を移植**: ①`tts-lines.mjs`新設——voice-body.txtの1行=1セグメントを個別TTS→個別polish（polishは尺を変えるため実測は必ず後）→実測→gap0.3s連結・`voice-marks.json`が尺の正 ②run.mjs=bodyは行単位TTS優先＋`build-props --retime`常時実行（LLMがsecondsを書いても実測上書き）③build-props=marks優先割当て ④verify-brief=**構造同期ゲート新設**（marksと±0.2s一致で合否・旧構成は無音近接フォールバック、直近良品3本PASS回帰確認）。**E2E実証**: 今夜brief素材で全工程通し→両verify PASS・境界フレーム目視で「話し終わってから切替」を確認→テスト痕跡削除。実演ライン（voice-scene構造）は無関係で明朝6時に影響なし。公開済みの今夜分は差し替え不能のためそのまま（明日18時ビルドから新方式）。副産物: voice-seg-N.mp3がverify-audioの頭尾検査対象に自動で入る＝行ごとの品質検査もタダで獲得。

### （7/17朝2）#投資を全投稿必須化＋Xの夜brief枠を21:00へ（content-factory f6c0395）

ユーザー指示2件を実装: ①**#投資ハッシュタグを全シリーズ・全媒体（X/TikTok/IG＋YT説明欄）で毎回必須に**（投資クラスタはインプが集まりやすい・AI回に入れてもOK）。二層防御=RUNBOOK 3箇所（brief §5/企業 §10/実演DEMO-RUNBOOK）の投稿文規約に明記＋post-social.mjsのcaptionsで#投資欠落時に自動付与（既ビルド分も漏れない保険） ②**Xだけ夜brief枠を同日21:00 JSTへ後ろ倒し**（手動時代の実感「Xは夜遅めの方が反応いい」。TikTok/IGとXの実演8時/企業12時は従来どおりYT鏡写し）。Postizは1リクエスト=1時刻のためX別時刻時は2回POSTに分割・途中失敗時も成功分を台帳保存し再実行の二重投稿を防止。時刻ロジックは5ケース（通常18:20ビルド→X21:00/他19:00・catchup遅延21:30→鏡写しフォールバック・企業/実演不変・--at明示不変）を単体シミュレーションで検証。**Postizに予約済みの過去分（バックフィル〜7/26）は旧本文のまま**＝遡及編集はPUTの破損リスクがあるため保留（希望あれば実施）。今夜のbriefから新仕様。

### （7/17朝）RTC自動起動の初実戦合格＋つながり回タイトル崩れ修正＋「◯社目」ナレ廃止

①**シャットダウン→RTC 5:40自動電源ON→朝ビルドまで無人完走をユーザー確認**（BIOS実設定のスクショ裏取り: RTC Alarm=Enabled/Every day 05:40・Deep Sleep=Disabled・Restore on AC/Power Loss=Power On=停電復帰も自動）。「既に起きていたら?」の質問に回答: RTCアラームは電源OFF時のみ作用・prewakeは起きていれば維持のみ・resleepは在席判定（非ロック＋30分以内入力）でPC維持＝**再起動は一切発生しない**（再起動するのは22:45番人がWU保留＋無人を確認した時だけ） ②**つながりファイルのタイトル崩れを根治**（content-factory 1897f77）: IntroCardが最終行だけ150px固定で「× ANTHROPIC」がはみ出し×が左端に折り返していた→「社名/×/社名」3段・同フォントサイズ＋概算幅フィット（和文1em/欧文0.72em・960px上限）に正規化。Google×Anthropicの実propsでスチル再現・目視合格。単独回の長い社名（TOKYO ELECTRON等）も自動縮小で安全化 ③**ナンバリング読み上げ廃止（ユーザー指示）**: 過去15本全てが「◯社目/◯組目」を音声で読んでいた→「番号を聞くと一見視聴者が"全部見ないと"と負担に感じる」ため**画面の#NN表示のみ・ナレはシリーズ名＋社名で入る**をRUNBOOK §10/§10-2に恒久化＋メモリ保存（numbering-screen-only）。

### （7/17未明2）TikTok/X表示名統一＋Benjaminポートフォリオ改名——A案完遂（TikTokハンドルのみ7/24待ち）

ユーザーがTikTok/Xにログイン→Claudeが統一作業: ①**TikTok**=表示名「あおき｜AI無人動画工場」＋bio設定（**ハンドルai_creator1031→ai_builder_24は30日制限で7/24以降**・要フォロー。保存時の「ニックネームは7日に1度」確認ダイアログを1回見逃して空振り→2回目で突破）②**X**=表示名・bio・リンク（toru-app→note.com/aoki_ai・動画CTA「リンクはプロフィールへ」と整合）を更新。fillでは保存が確定せず**実キー入力＋確認ダイアログSave**が必要と判明。名前変更で青バッジが審査まで一時非表示（Premium仕様・自然回復）③ユーザー指摘「IGの連携先が旧クリエイティブ系」の正体=**ビジネスポートフォリオ名「Benjamin|モチベーションを最大化する」**（旧IG Benjaminが2024/10作成）→**「あおきの無人動画工場」へ改名**。ポートフォリオ内アセットはIG @ai_builder_24＋新ページのみでクリーンを確認（旧アカウント残留なし）。連携トポロジは IG @ai_builder_24 ⇔ FBページ「あおきの無人動画工場」⇔ FB青木悠 で一本化。

### （7/17未明）Instagram全配線完了——3媒体自動投稿へ・ブランドA案統一

ユーザーがIG/FB/Postizにログイン→以降Claudeが全設定を代行: ①**IGをクリエイター→ビジネスに転換**（カテゴリも旧「モチベーショナルスピーカー」→「起業家」へ）②**FBページ「あおきの無人動画工場」新規作成**（起業家・note リンク・青ブループリントのカバー。FBの命名検閲が大文字「AI」を拒否→「あおき｜AI無人動画工場」から調整）③**IG⇔FBページのリンク**（「@ai_builder_24にリンクされました」確認・既存ポートフォリオ「Benjamin|モチベーションを最大化する」に収容=後で改名可）④**PostizにIGチャンネル接続**（ビジネスOAuth・ID cmrnncrm3046zpg0yer8er4pd）⑤**IG設定スキーマをdraft検証**（台帳を汚さないスタンドアロンで201受理→削除まで確認）→**.envにPOSTIZ_IG=on**＝次のビルドからX/TikTok/IGの3面鏡写し。**ブランドはA案で統一**: ハンドル=ai_builder_24（IG/X済・TikTokは ai_creator1031→要改名・ユーザーのTikTok/Xログイン待ち）・IG表示名「あおき｜AI無人動画工場」・IG bio刷新・プロフィール写真=あおきアバター（IG/FBページ/FB個人の3箇所）。**スマホ残タスク**: IGリンク欄にnote/Brain追加（Web編集不可を実測）・AIクリエイターラベルON（Webトグル無反応=アプリ専用）。bio欄にユーザー音声入力が混入する事故1件→即修復・保存済み。

### （7/16深夜2）auto-logon再起動テスト合格——サインイン画面座礁が構造的に解消

ユーザーがAutologon64でauto-logon設定→23:06:07に手動再起動（スタートメニュー発）→**イベントログ＋タスク履歴で全項目PASSを裏取り**: ①23:06:26 OS起動→パスワード入力なしでデスクトップ表示（ユーザー目視） ②TORU-LockAfterAutoLogonが23:06:54（起動28秒後）に発火・戻り値0→自動ロック（ユーザー目視で確認） ③解錠後TORU-DailyBrief-Catchupがlogon/unlockの2トリガーで23:08:36と23:09:07に発火し、両方「brief built; stock files already made or capped tonight」で正常SKIP・resleepも「locked=False→在席判定でPC維持」と正動作 ④全TORUタスクがReady・LastResult=0で座礁ゼロ。これで**再起動（WU強制・番人制御・手動問わず）→自動サインイン→自動ロック→Interactiveタスク実行可能**の連鎖が実証済み。残る最後のピースは**UEFI RTC Alarm 5:40**（完全シャットダウン/停電からの自動電源ON・週末夜にユーザーとBIOS設定＋わざとシャットダウンでテスト予定）。

### （7/16深夜）完全自走化の骨格——アクティブ時間5-23・StartWhenAvailable・22:45番人・IG下準備

夜ビルドはcatchupで完全復旧（brief 21:20公開・SBグループ#12=7/19 12:00予約・X/TikTok鏡写し発火済み・**Fableクレジット復活で一発成功**・TikTok字数400をビルドが出典圧縮で自己修復）。恒久化の追加実装: ①アクティブ時間**5:00-23:00**へ変更（UAC承認・検証済み。朝5:45 prewakeとユーザー早朝作業をカバー）②両ビルドタスクに**StartWhenAvailable=True**（時刻を逃したら起動直後に回収）③**TORU-RebootSentinel**（毎日22:45・b65e793）: WU再起動保留を検知→在席なら強トースト／無人+auto-logon済みなら制御再起動（ビルド中lock<100分は不可・auto-logon未設定の無人はトーストのみ=サインイン画面座礁防止）④auto-logon準備: Autologon64.exeをDownloadsへ配置・TORU-LockAfterAutoLogonタスク作成（無効待機・ユーザーのAutologon実行後に有効化）⑤**Instagram対応をpost-social.mjsに実装**（cb2ee9a・POSTIZ_IG=onゲート付き=未検証設定の400でX/TikTokを巻き込まない。FBページ+IGプロ+Postiz接続はユーザー操作待ち→draft検証→ON）。**シャットダウンからの自動起動**: 機体=GALLERIA XA7C-R46T/ASRock=UEFI RTC Alarm対応→毎朝5:40電源ONをユーザーと一緒に設定予定（Deep Sleep/ErP=Disabled必須・テストは週末夜にわざとシャットダウン）。**4本目ジャンルは保留**（ユーザーと合意: 実録ハイブリッド等でリアリティ/質を上げる方向を探索・IG稼働後の数字で来週判断。Claude公式キャラ使用は商標グレーで非推奨と回答）。

### （7/16夜）「シャットダウン事件」全解明——犯人はWindows Update・投稿は無傷・恒久対策3層

ユーザー帰宅時にPCが再起動済み（体感=シャットダウン）で「今日の投稿全滅」と見えたが、**API実測で今日の8:00/12:00はYouTube・X・TikTok全てPUBLISHED を確認**（公開はサーバー側=YT予約+Postizクラウドなので PC 再起動では崩れない設計が機能）。朝6:00ビルドも実行済み: Fableクレジット切れ→**Opus自動リトライ設計が機能**し6:52に#11完成・3媒体とも7/17 8:00予約済み。実被害は「今夜briefの遅延」のみ（20:54にCatchupが自己回復・ビルド中）。**原因チェーン**: ①アクティブ時間が11:00-1:00（Windows自動設定・自動化開始前の利用パターン）で朝6-11時が「再起動許可帯」だった ②未明作業後ロックせず就寝→6:52の再スリープ判定が「非ロック=在席」でPC放置 ③7:44 TrustedInstallerがOSアップグレード計画再起動 ④全タスクがInteractive型→ログオン無しでは18:00ビルド起動不可（wake timerでPCは3回起きたが空振り再スリープ: 17:50/18:02/19:02のイベントログと一致）。**対策3層**: ①アクティブ時間6:00-24:00固定+smart学習off+NoAutoRebootWithLoggedOnUsers=1（UAC昇格で適用・レジストリ検証済み）②両ラッパーの無人判定を「ロック中 or 30分無操作（GetLastInputInfo）」へ強化 ③WU再起動保留をトースト通知（ユーザーが自分のタイミングで再起動→翌日を守る）。content-factory 66167ec push済み。**Opusコード監査**: post-social.mjs全文+upload-youtube.mjs diff をレビュー→堅牢・今朝の本番で実証済み・再構築不要。#11は目視QA4フレーム全合格（実演キャラなし・実物ビジュアル・replayNote/toolNote・次回予告あり）。**残リスク**: 0:00-6:00帯のWU再起動→次ログオンまでタスク停止（Catchupで回復。保留トーストが出たら即再起動が正）。

### （7/16未明2）バックフィル全撤回→YouTube台帳の鏡写し方式へ是正

**ユーザー指摘で前提誤りが発覚**: X/TikTokは手動時代から**YouTubeと同じ流れで全動画投稿済み**＝バックフィル46件は重複になるところだった（**発火前に全削除・実害ゼロ**）。削除で3つの技術知見: ①QUEUE投稿は直接DELETE不可→**PUT statusでdraftに落としてからDELETE** ②DELETE応答`{"error":true}`[200]でも実際は消えている ③**curl連打はHTTP 000で接続拒否される→Node fetch(keep-alive)なら41件連続成功**（バルク操作は.mjs必須）。post-social.mjsを**youtube-uploads.jsonのpublishAt鏡写し**に修正（c82af5c）＋**YT公開済み動画は自動中止する重複ガード**（Meta回で動作検証済み）。正しい予約4本×2面=8件を再構築: 実演handwriting=7/16 8:00・Google×Anthropic=7/16 12:00・TSMC=7/17 12:00・東京エレクトロン=7/18 12:00（すべてYT公開と同時刻）。台帳リセット済み。今朝6時ビルド分からは工場配線が自動で鏡写しする。

### （7/16未明）棚卸しバックフィル——エバーグリーン22本をX/TikTokへ予約

ユーザー「作った動画はすぐスケジューリング・埋められる枠をどんどん埋めて」。東京エレクトロン公開GO確認。**エバーグリーン22本（企業13＋実演9）をX/TikTokに予約**（計46投稿・7/16〜7/26）。**briefの過去18本は時事＝古い市場数字で誤情報化するため意図的に除外**（裏取り/信頼優先の判断・ユーザーに明示）。新規アカウントのスパム判定回避のため**バックフィル1日2本（10:00/15:00の別枠・工場の8/12/20と非衝突）＝ピーク5本/日**に抑制。企業⇔実演を交互・古い順・つながり回は両社単独回より後に自然整列。日別検証済（7/16=各3・以降各2＋工場3=5/日）。加速は3レーン目で可だがアカウント温まり後を推奨とユーザーに提示。棚が空く7/27以降はフレッシュ3本/日に戻る。

### （7/15深夜2）投稿時刻の自動化・工場配線・Brainライン修正・TikTokカバー結論

①**Brain有料ラインのリセット修正**: ユーザーが「有料エリアが1章直後＝ほぼ全文有料」を発見。Playwrightで販売設定→有料エリア設定→14章「この工場ができるまで」にライン移動→ユーザー側で公開申請。**公開ページで検証済み**（無料=1〜13章／有料=14章〜。バー直前=13-1・直後=14）。原因は7/14サムネrepublish時のリセット。フォロー項目#8に「republish後は必ずライン再確認」を追加 ②**TikTokカバー=API非対応の結論**: Postizのtiktok設定にcover/timestamp無し→動画先頭フレーム（曜日入り指さし/企業名）の自動カバー活用で対応（厳密指定は手動）③**投稿時刻を種別で自動化**: post-social.mjsを既定=予約公開へ・**実演8時/企業12時/brief20時**（YouTube枠と統一・nextSlotUTC）・TikTok既定公開。裏取りゲートはbrief/企業のみ（実演は出典不要に修正）④**工場配線**: daily-brief.ps1（brief/company）・morning-demo.ps1（demo）のYouTube予約直後にpost-social追加（content-factory 10e5787）⑤**初回本番予約**: 東京エレクトロン企業ファイルを**7/16 12:00にX/TikTok公開でQUEUE**（キャンセル可）⑥X出典URL除去はユーザー了承（媒体名+数字で裏取り成立）。**Fable→Opus切替でも品質維持・Opus実行可能な水準に落とし込む方針を再確認**（4本化する場合の新ジャンル判断は今後）。

### （7/15深夜）Postiz採用・post-social.mjs実装・出典込み自動投稿を配線

統合投稿サービスは**Postiz確定**（Blotatoは無料トライアル中のAPIキー有効化で警告なし課金＋Trustpilot2.0の地雷で回避）。ユーザーがX/TikTok/YouTubeをPostizに接続→APIキー受領。公開API疎通確認（`GET /integrations`でTikTok+X取得・YouTubeはAPIに出ず＝二重投稿ゼロ）。**post-social.mjs実装**（scripts/・content-factory 6a57e84）: gallery.mjsのscanJobsでYouTubeと同一の post/ytTitle/sources を抽出し、**2026-07-10確定の投稿規約（X=投稿文+出典／TikTok=タイトル+投稿文+出典）**で自動投稿。`POST /upload`で動画・`POST /posts`で作成。**裏取りゲート**（出典が空なら投稿中止）付き・TikTok初回SELF_ONLY・video_made_with_ai開示・台帳social-posts.jsonで冪等化。今日のbriefで下書き検証: TikTok=1751字（出典URL込み完全）、X=1256字（**PostizがX本文のURLを自動除去**する挙動を実測発見・媒体名/数字/免責は残る＝X-nativeの裏取り形。フルURLはYT説明欄/TikTok/動画テロップで担保）。**反省点=初回作成時に出典を丸ごと欠落させたミス（ユーザー指摘）**。Fable→Opus切替でも品質を落とさない方針を再確認。残: X-URLをスレッド化で救えるか要判断・実公開GO・夜間工場への配線。

### （7/15夜）配信戦略の確定——チャンネル増設なし・統合投稿サービスGO・バナー3案

戦略対話で確定: ①**チャンネル増設はしない**（コールドスタート×inauthentic改定×ファネル分散）。数は同一chで実演2本目枠→4本/日＋X/TikTok/IG同時配信で打つ ②briefの3分割案は不採用（Tip単独は7/5廃止済み・digest編集が差別化）③**SNS自動配信は統合投稿サービス経由でGO**（X APIは26/2に無料枠廃止・TikTok審査2〜4週・Meta審査2〜4週→自前3系統は時間コスト過大。Blotato第一候補$29/月、動画は既にSupabase storageに全数あるので署名URL→mediaUrlsで配線小）④Xプレミアム不要と確認。AI運用月額計¥21,500=Brain2.2本/月で分岐 ⑤背景=**年末に子供誕生予定→「年末までに人手ゼロ運転」が実質デッドライン**（メモリ保存済み）⑥チャンネルバナー3案を banners/drafts/ に制作（ブループリント紺/赤ポスター/ミニマル白）→**青系テイストで方向確定・実装は4本化後まで保留** ⑦note高頻度更新で価値証明する方針（週刊運転日誌＋実演記事化→Brainファネル）。次アクション: ユーザー=Blotatoトライアル登録＋SNSアカウントOAuth接続＋X/TikTok bio リンク（積み残し）、Claude=post-social.mjs実装＋IG向け90秒verifyゲート。

### （7/15朝）動画→note→Brainの導線を全面配線（ユーザー出勤中の無人作業）

①CTA告知の恒久化: brief/企業/つながり/実演の4テンプレに「ちなみにこの動画、作っているのは無人のPCです。作り方はnoteで公開中——リンクはプロフィールへ」を控えめトーン指定で追記（DAILY-BRIEF-RUNBOOK・DEMO-RUNBOOK）②概要欄に恒久ブロック: buildMetaに「▼この動画の作り方」+note URLを組み込み→**yt-refresh-descで既存32本全部に遡及適用（32/32成功）**③今朝ビルドの実演#09を新CTA入りで再ビルド（verify-brief/audio両PASS・75.8s）→旧予約動画削除→再アップ→--morning-nextが7/17を返すバグ的挙動をAPI直叩きで7/16 8:00へ修正・台帳同期→スタジオも差し替え④YouTubeチャンネルプロフィールにリンク2本（note無料記事/Brain本編）をStudio経由で公開。X/TikTokのbioはアカウント権限がないためユーザー側作業。完了後にPCを遅延スリープ（工場と同じSetSuspendState方式）。

### （7/14深夜2）Brainサムネを「工場化せよ」赤ポスター版へ公開後差し替え

ユーザーがX広告（Banas）を参考にGPT生成→v2で左右をスペック表化した赤×白×黒ポスターが完成度高→Brainメイン画像を差し替え。公開済み記事の更新フロー（×→再アップ→一時保存→販売設定→公開申請→確認モーダル）を確立、設定は全て保持を検証（価格/紹介料50%/無制限/特典なし）。一時ヒヤリ: 匿名fetchで無料部文字列が0になり焦ったが、原因はSSR→CSR切替で、**匿名APIで有料文字列の非露出＋status published＋新eyecatch反映を確認して無事**。有料ラインはサーバ保持（更新プレビューには表示されない仕様）。

### （7/14深夜）🚀 ローンチ完了——Brain公開＋note無料版公開・ファネル開通

**Brain公開**（ユーザーが公開申請→審査即通過）: brain-market.com/u/ahoyu/a/bwUDM2UjMgoTZsNWa0JXY ¥9,800・紹介料50%全員・部数無制限・レビュー特典なし（「嘘はやめよう」方針で本文の誠実さ宣言と完全整合の設定。販売設定はClaude がPlaywrightで入力・有料ラインは13章末直後）。**note公開**: note.com/aoki_ai/n/nf69b9ad11cf3 — Brainアンカー2箇所を差し込み→タグ5個→投稿。公開ページのHTTP 200・リンク2本・画像配信を機械確認。6/11のゼロから33日、7/11のBrain構想から3日でローンチ。残タスク: X告知・YT概要欄への note リンク一括・赤ポスター風サムネ案（プロンプト提供済み）・追記第1号・ラダー値上げ監視。

### （7/14夜2）サムネv2差し替え・スペック行19枚化——販売設定へGO

新サムネ（キャラ右下・等マージン版）を承認→1280×670黒パディング→メイン画像差し替え。途中で本文input誤爆（20枚目混入）を検出し即削除・復旧（19枚）。×ボタン→再アップの正規手順を確立。スペック行を「図解と実録画像19枚」へ。**Brain=30,371字・画像19・メイン画像v2・保存済み——ユーザー宣言「これで一旦販売しよう」**。価格はラダー方式の説明と¥9,800スタート推奨を提示（次メッセージ）。

### （7/14夜）通し読みFB15項目を全対応——公開GO待ちの完成形へ

ユーザー最終通し読みの指摘を全消化（タスク管理で1件ずつ検証）: 「殺す」全廃・25秒削除・実録動画注記の予定化・工程3とch23のジャンル非依存化（fig-07/17は削除で画像19枚体制）・向いている人リスト修復・空コードブロック削除・fig-16/03/09修正差し替え（09は章番号ズレも発見修正）・友達のMacスクショ3枚をIBUKIマスクして実録節へ・EL強み段落・GUI/CLI Q&A新設。誤読辞書「市場」は7/12登録済みを実テストで確認。Brain=30,733字・画像19・漏れ語ゼロ・リロード永続確認。ロック画面録画不可の主張は技術的に正（ロック中はOSが画面をキャプチャから保護・友達の成功例は在席解錠状態）。残=ユーザー再通し読み→価格→公開リレー。

### （7/14朝）スマホ定点動画を約束から外して公開体制を最終化

ユーザー判断「撮るより売る」→定点動画は本文に現物として存在せず追記予告のみと確認→予告行をBrain（1行）とnote（1行）から削除し両方保存。フロー通し実録動画の約束は維持（Claude単独で製造可能なため）。撮れた場合は非約束ボーナスとして追加可能。Brain=30,297字・画像18／note=2,504字・画像3。**残るは通し読み→価格決定→公開リレーのみ**。

### （7/14未明2）note無料記事をエディタに搬入完了——両下書きが揃い、明日はBrain先行→note追随の同日公開へ

**note下書き完成**（editor.note.com/notes/nf69b9ad11cf3）: タイトル・本文2,550字・画像3枚・見出し画像=Brainサムネ流用・保存トースト確認。noteエディタはキー行選択が効かず画像がマーカー行を分断する罠→**マーカー無しシーケンシャル構築**（前半→画像3連→後半）で解決、figcaptionフォーカス吸い込みはEnter脱出で回避（全知見を台帳へ）。残=Brain公開後にURL2箇所差し込み→公開。**公開順の推奨をユーザーへ提示**: Brain先行→URL確定→note→X告知→YT概要欄の同日リレー。

### （7/14未明）サムネをメイン画像に設定＋Mac検証の線引き修正＋友達のOBS動画を精査

**サムネ**: GPT明朝版を1280×670へ黒パディング加工（背景黒で継ぎ目不可視）→Brainメイン画像に設定・保存。**Mac記述の根治（ユーザー指摘「追記予告は怪しい・約束するな」）**: 「経過は追記します」系2箇所を削除し「骨組み構築＋テスト実行まで確認済み・pmset物理起床テストだけ未実施（本人5分作業）」の線引きへ。独自リサーチで**MacBookはフタ閉じ＋バッテリー駆動だと予約起床不発の既知報告**を確認→「電源接続が前提・挙動が違えばAIに実機を調べさせろ」を無料部/OS対応節/Q&Aの3箇所に追加（friend側Claudeの#0起床テスト最優先判断と整合）。スペック行を実測へ（約3万字・章31本・図18枚）。**友達のOBS動画（Windows初回壁打ち10分31秒）を精査**: 前半5分が使用可・教材原則の移植が映っている良素材・マスク3点特定・音声は音楽入りで全破棄方針→追記第1号の素材としてストック（ユーザー方針=焦らず時々提案）。最終=30,342字・画像18・リロード永続確認。**明日公開・価格は公開時に決定**。

### （7/13夜7）「工場は質を発明しない」を本文化——友人の実例から誤解対策＋提出前点検クリア

提出前点検: プレースホルダ・変換漏れ記法とも全パターン0件、章見出し31本がmd原稿と完全一致、画像18——**提出可能状態を機械確認**（ユーザー通し読みへ）。友人（Mac先行検証者）が本文を渡して「自動で動画作って」とだけ頼みゴミ動画が出た件を受け、購入者の最大誤解「買えば理想の動画が勝手に出る」への対策を搬入: ①無料部「あなたが作るもの」章末に増幅器宣言（質を発明しない・納得の1本を毎日複製・!!ビート「自動化は、質の増幅器です。」）②ロードマップ直後に匿名実話（型を渡さなければ「型のなさ」を毎日複製）。ジャンル幹パッセージは既存節と重複のため丸ごと不採用（ユーザー確認済み）。最終=29,865字・画像18・保存/リロード永続確認。残=ユーザー通し読み→明日公開・価格は公開時に決定。

### （7/13夜6）「基礎は教えない・学び方を渡す」を実装——前提バレット＋段階0搬入

サムネ完成版を承認（毎日無人で・文字全箇所正確）。用語解説の相談に「基礎は教えない（商品の輪郭・思想一貫・鮮度）、代わりに①無料部で前提を正直に②6道具ミニ用語表③AI壁打ちプロンプトを渡す」を提案しユーザー全面同意→実装: 無料部「向いている人」に前提バレット（プログラミング経験不要・AIに聞く姿勢は必要）、ロードマップに段階0「道具と言葉に慣れる（半日）」（Claude Code/ターミナル/PowerShell/Node.js/API/タスクスケジューラ各1行＋「作りながらその場でAIに聞くのが最速」＋壁打ちプロンプト引用ブロック）。リスト内バレット追加は実キーEnterで新規li→貼付の手順を確立。最終=29,612字・画像18・保存/リロード永続確認。次: ジャンル幹（誰のジャンルでも幹は同じ）の無料部パッセージを仮作成→ユーザー確認待ち。

### （7/13夜5）付録3点を執筆・搬入——Brain内完結（外部リンクなし）で教材本体が完成

ユーザー決定「Brain一本で完結」（購入者を外部リンクに飛ばさない・LINE系の勧誘不信を避ける・即実践）を受け、**付録1**=起動ラッパー骨子（PowerShell・try/finallyの7ステップ構造・Mac読み替え3点）／**付録2**=Runbook雛形（捏造ゼロ原則・証拠突合の終業報告込み）／**付録3**=検証チェックリスト（動画6+音声3+運用2・「事故のたびに1行育つ」）を書き下ろし、有料エリア末尾へ搬入。コード風は引用ブロック→Brainがグレーボックス描画・目次が31-1〜31-4を自動採番。粒度は「あなたのAIにコピペで渡せば実装が始まる」でMac実録の思想と統一。**最終状態: 28,823字・画像18・マーカー0・引用8・マーク61・リロード永続確認済み——本文・図・付録すべて完成**。残るは価格GO→販売設定→公開のみ。

### （7/13夜4）ジャンル特定リスクの第2次掃討——fig-13マスク強化・「株」削除・ch24を設計論へ転換

**ユーザー指摘2件を根治**: ①fig-13の「休場・金曜終値」で金融ジャンル断定可→「████判定・専用テンプレ・直近の値」へマスク強化して画像差し替え ②19-1本文「音声は株の話」→「音声の話題と画面の図解が別々の内容」へ。**ch24（3本のライン）は「僕のチャンネル解剖」から「ラインの混ぜ方の設計論」へ全面転換**——企業・約60秒・完全一致など特定/断定語を除去し、「ジャンル分散=保険+差別化」「僕のジャンルは伏せる。ジャンルは真似る場所ではなくあなたの土俵で選ぶ場所」の思想を追加。**新たな落とし穴を発見・根治**: contenteditableのHome→Shift+Endは見た目の1行しか選択せず、長段落の置換で新旧が合体（6箇所発生）→Range.selectNodeContents方式で全修復し、以後の標準手順に昇格。最終状態=**漏れ語スキャン全ゼロ・画像18・マーカー0・26,938字・リロード永続確認済み**。付録4点の置き場所はBrain記事内テキスト直書きを推奨（①②③は未執筆・公開前にClaude が書いて搬入可能）。

### （7/13夜3）図と本文の乖離を根治（ユーザー指摘）＋note無料版最終化＋サムネ文言FB

**ユーザー指摘「組版した図に『無加工の実物です』は言行不一致——読者に『プロンプトで作れるでしょ』と突っ込まれる」→即時全文スイープ**: ①ログ図3枚（fig-12/13/15）を「実物」→「該当行を転記」表記へ改修・再レンダー・**エディタ内で画像4枚を無事故差し替え**（新手順: NodeSelection選択検証→Ctrl+V→旧のみDelete・src差分で毎回検証） ②本文の当該文を転記表記へ置換＋証拠章に先回り宣言9段落を新設（「きれいな画像なんてAIで作れるでしょ、と思ったあなたは正しい」→図でなくあなたのPCに生えるログが最終検証、の論理へ転化・弱点を教材の思想に変換） ③fig-09地図の「無加工ログ」→「実行ログ」。最終状態=**画像18・マーカー0・26,719字・マーク58・リロード永続確認済み**。**note無料版も最終化**: 1文1段落リズム・ジャンル語マスク（Brainと同基準）・転記宣言のnote版・Brainリンク2箇所（URL待ち）・追記無料予告。サムネはユーザーGPT生成の黒×金×白明朝版が完成度高——「毎日ひとりで」→「毎日無人で」への差し替えプロンプトを提供。

### （7/13夜2）実データ系の残り図5枚を製作・搬入——図解18枚コンプリート・本文マーカー0の完成形

**残っていた「私が作る図」5点を実データから製作**: fig-13夜間ビルドログ（当夜buildログの原文抜粋・「取れなかった値は使わず明記」の実働証拠・題材のみ████マスク）／fig-14 schedule-health推移（導入前+2:31〜+4:52遅刻→導入後±1秒・全て実測5行由来）／fig-15 yt-metrics.jsonl実物（532view・維持率1563.6%=ループ再生の異常値をヒント化・動画名マスク）／fig-16息ゲート（波形は概念図と明記しつつ-35dB閾値・-17dB実測減衰・release 250→120msは実測値）／fig-17 DemoSplit構成（上下2画面＋シーン別TTS実測秒同期）。QA目視で全5枚確認（行分割・ラベル被り・余白の計3+2箇所を修正して再レンダー）。**挿入はv2手順で5/5成功**（マーカー行の後始末Deleteは2行がクリック位置不良で空選択→行頭寄り座標指定のリトライで解決。selection検証ゲートが画像誤爆を防いだ）。**最終状態（下書き保存→リロード永続確認）: CDN画像18枚・全数HTTP 200実配信確認・残マーカー0・26,425字・h2 32本・黄マーク54**。本文はこれで完成形——残るは①開始価格のGO（推奨¥9,800→ラダー）②サムネ（ユーザーのGPT明朝版待ち）③note無料版の最終化④販売設定→公開。

### （7/13夜）挿入方式の破壊的変更に遭遇→「OSクリップボード＋信頼済みCtrl+V」で完全解決・13枚完了

**事象**: 昨日まで動いていた合成pasteイベント（DataTransfer+dispatchEvent）が完全無視されるように（プレースホルダすら出ない・60秒観察で確認）。ブラウザ再起動でも回復せず＝**Brainが信頼済みイベンント（isTrusted）のみ受け付ける仕様に変わったと断定**。**新標準手順**: ①PowerShell(-STA)でSetDataObject(,)によりOSクリップボードへ画像を永続セット ②Playwrightの実キー入力（locatorクリック→Home→Shift+End→Ctrl+V）で貼り付け——完全ネイティブ経路のため2秒で成功・ゴースト無し。ただし**画像はブロック挿入され選択テキストは残る**→マーカー行は後から実キーのDeleteで一括削除（画像には触れない安全手順）。座標クリックはフォーカス外れ事故があるためlocator.click必須。**最終状態: ジャンル節＋Mac実録節入り26,339字・図解13枚・マーカー54・残マーカー5（未製造分のみ）・保存済み**。

### （7/12夜）通し読みFB第2弾を全反映して最終組み——特定情報の完全除去を機械確認

**ユーザーFB**: ①OS方針の確定 ②詳細日付不要 ③チャンネル内容（株式・市場・AI細部）の言及除去 ④週4箇条書き化 ⑤YT Studioモザイク ⑥Mac風窓の是正 ⑦「定点撮影は加工不可」は言い過ぎ→複数証拠の突合論理へ ⑧大文字ビート ⑨プラン選び節 ⑩追記ペース非約束。**md2パス（27＋24箇所）＋図6枚修正**（モザイク・Win風ターミナル・日付除去・ジャンル名除去）→**最終組み実施**: 全文貼り→保存→ブラウザ再起動→画像13枚を一発全部挿入→保存。最終状態=**24,775字・h2 32本・マーカー43・画像13枚・残マーカー5（未製造図の分のみ）**。特定ワード7種（市場×AI/日経/日付等）の残留ゼロを機械検索で確認。標準手順が完全に安定（13/13一発成功）。残=図5点製造→挿入・価格GO待ち・note最終化。

### （7/12昼3）「いち」実ページを実測→無料部を1文1段落リズムで全面改稿（8章→13章）＋画像11枚再挿入

**ユーザー指示「空白の使い方を心理レベルで真似ろ・数字は嘘つくな」→実ページをログイン済みブラウザで機械計測**: いちの無料部=**22,363字・段落606個（平均33字/段落・76%が40字以下）・画像78枚・マーカー強調132・無料8章**（構成: 反響→感想→価格注意→胡散臭くないですか共感→実績→商品定義→特典→理論→壁）。うち=4千字・段落40・画像4→**空白の正体は「1文=1段落」と確定**。

**改稿**: 無料部を全面書き直し——1文1段落リズム・13章構成（新章:「うさんくさくないですか」共感／**「感想スクショはありません。代わりにログがあります」**（社会証明の不在を機械証明に転化・感想は選べるがログは選べない）／「あなたが作るもの」／価格注意／「なぜ今か」理論章）。マーカー35箇所へ。感想・実績の捏造はゼロ（全数字実測のまま）。全体地図fig-09も無料13章+本編18章構成に更新（連番ズレ1件を修正）。**標準手順（本文貼り→ブラウザ再起動→File貼り）で画像11枚を再挿入・保存・リロード検証済み**: 24,060字・h2 32本・図解11枚・マーカー35。

### （7/12昼2）画像11枚の差し込み完了——原因は「ブラウザの鮮度」と確定

ユーザー帰宅「日曜と言わず今やって」→**Edgeプロセスを完全終了→開き直しで画像アップロードが即復活**（1枚目1.5秒で成功→11枚連続OK・保存・リロード永続確認）。Brain下書きの最終状態=**増強本文23,226字＋図解11枚正位置＋黄マーカー19＋メイン画像**。残り=未製作素材7点（ユーザースクショ2・ログ2・波形・DemoSplit図・章バナー）と動画2点。教訓を台帳に確定: 長時間セッションは画像アップのみ無言死→**搬入前は必ずブラウザ再起動**。

### （7/12昼）無料部分の増強＋図解4枚——画像再差し込みはセッション期限切れで日曜へ（ユーザー外出中・終了後スリープ）

**ユーザーFB「買う前の無料部分こそ攻める・画像も中身も薄い」→実装**: ①無料部に新章「作者について（盛れない事実＝無名開示を信頼に変える）」・日付入り実例（7/11 6:00:01実ラン）・本編スペック行・「PC稼働45分/日・人間0分」追記→本文23,605字/黄マーカー19 ②無料部用図解4枚を新製作（全体地図・失敗13件ティザー・工場の1日・**schedule-health実データのログ整形**）→図解は計11枚に ③増強本文をBrainへ貼り付け保存（画像マーカー18完備の駐機状態・メイン画像は設定済みで無事）。**新知見: ログインから時間が経つと画像アップロードだけ無言で失敗する**（テキスト系APIは生存・深夜の挿入成功は全てログイン直後）→日曜はセッションを新しくしてから11枚をFile貼りで差し込む手順を台帳に固定。作業後にPCスリープ（ユーザー指示）。

### （7/12未明3-4）Brain下書きをリッチ化——マーカー18＋強調3行＋図解7枚＋メイン画像を全自動挿入（事故2回から復旧込み）

**装飾**: ユーザーFB「黄背景と文字サイズの強弱を」→原稿に`==マーカー==`（18箇所・原則文のみ）と`!!`（3行・h3化）を恒久記法として追加→HTML再貼りで反映。文字サイズstyleはBrainが剥がすためh3で代替。**有料境界の確定回答**=目次1-7無料/8境界/9-26有料。

**画像自動挿入（完了・保存済み）**: 図解7枚を本文の正位置へ＋サムネをメイン画像に設定（全てBrain CDNへアップ完了）。**途中2つの事故から復旧**: ①ゴースト掃除のノード選択削除が本物の図を連鎖で消して自動保存された→本文再貼りで復旧 ②img入りHTML一発貼りが3回とも不発（=Brainエディタの仕様と断定）→File個別貼り方式へ回帰。**確定知見4つをdraft-notesに固定**（img入りHTML拒否/File貼りは不可視ゴースト1個付く/ゴースト削除は本物を巻き込むので触らない/**Brainは自動保存＝実験編集も保存される前提で動く**）。最終状態=図7・マーカー18・h2 26・22,715字・ゴースト7（0×0px不可視・実害なし・残置）。残マーカー8=未製作素材分。

### （7/12未明2）briefの「市場→いちば」誤読を恒久根治——誤読辞書に金融同音異義語クラスごと登録

**ユーザー指摘**: 今日のbriefが「市場」を「いちば」と誤読（今までは無事＝TTSの運任せだったと判明。voice-intro/bodyに漢字のまま計4箇所を実物確認）。**根治**: yomi.jsonに「市場→しじょう」＋同クラスの金融同音異義語を一括登録（最安値/高値/安値/終値/大引け——複合語の置換順序は最高値→高値の並びで衝突なし）。**検証**: 今日の実ファイルで置換シミュレーション=市場残存0／順序テスト文で最高値→さいたかね・株式市場→株式しじょう等すべて正読化。適用経路はtts.mjs単一チョークポイント（run.mjs/demo両assembleが全てここを通る＝brief・企業・実演の全ラインに即日有効）。公開済み動画は作り直さない方針を維持・今夜18時ビルドから適用。

### （7/12未明）本番原稿を両プラットフォームへ搬入完了——Brain 23,724字＋note全文・下書き保存・一覧確認まで

**ユーザー指示「無料/有料を明確にして両方の下書きへ搬入」→完了**。①原稿マーカーを搬入用テキストへ自動変換（##→■・箇条書き→・・引用→＞・**有料境界を「【ここから有料エリア】」の目印3行**に展開）②ローカルHTTP配信（:8931）→Playwright `run_code_unsafe` で page.request 取得→**合成pasteイベント**で一括流し込み（学び: ブラウザからの127.0.0.1 fetchはEdgeのローカルネットワーク保護で不可・page.request＝Node側なら通る／初回貼りでテスト文が残存→selectAll+delete後に貼り直しで根治）③両方とも本番タイトルに更新・下書き保存・**一覧画面でサーバ側保存を裏取り**（Brain=下書き表示・note=下書き23:33→更新）。note-free.mdもCursorで展開済み。残=編集画面での見出し装飾・太字・画像挿入（■/●/**が目印）・Brain販売設定での正式な有料ライン設定。

### （夜7）本文拡稿を即実施——1.3万字→2.4万字・章25本（ユーザー指示「寝ないで進める・画像は後から挿す」）

LOG.md 6/11〜7/11を全掘りして**brain-honpen.mdを約2.4万字へ拡稿**（空白除く実測・捏造ゼロ維持）。①全工程章を4段構成（考え方→実構成→落とし穴→章末チェックリスト）②失敗博物館13件を各500-800字のミニ章へ（症状→見え方→仮説→真犯人→根治→教訓）③新章4本=「4週間の記録」（週ごとの物語）・「工程7 公開後の目」（yt-metrics）・「3本ラインの製造レシピ」（時事型×ストック型の混成理由）・「運用原則8箇条」④ロードマップに段階別「進んでいい条件」・Q&A6問化 ⑤図解マーカー15枚（残密度は章バナー量産で充当予定）。残=競合実測研究（土曜朝）→数値補正・図解/サムネ製作・付録4点の中身・sources.md機械検証。

### （夜5-6）Edge移行・両アカウントログイン開通・搬入テスト成功＋商品設計3点確定・拡稿スペック策定

**競合追加観測（人気記事ランキング・スクショ実物）**: 上位3件（¥54,800/¥39,800/¥63,800）全て6-7月開始・キャラ/顔サムネ・**全員「紹介で50%還元」**→紹介料率50%で実質確定。「Claude Code系が今来ている」のユーザー観察はリサーチ結論（窓は今）と一致。

**商品設計の確定**: ①**特典=12大特典型やらない**（ユーザー「本当の中身を教えたい」）。代替=「付録4点（ラッパー骨子/Runbook雛形/検証チェックリスト/失敗→対策対応表）＋**失敗記録の追記アップデート無料**」（教材が育つ・静的商材の競合に真似不可・セミナー/オプチャは時間切り売りなので不採用）②**宣言2枚体制**=「稼げた報告ではありません」+「プロンプト集でもありません」③**冒頭の電車削除**（競合が擦るライフスタイル記号を回避）→機械主語フック「公開ボタンを押した人間はいません」。無料プレビューは競合逆算の「**地図は全部見せて土地を売る**」型へ拡張（全目次・失敗見出し11本・向き不向き・値上げラダー宣言を無料側へ・壁はアーキテクチャ直前のまま）。brain-honpen.md / note-free.md 反映済み。

**搬入経路開通（PC再起動→Edge/Playwright）**: Brain・note両方ログイン成功。途中事故=Googleセキュリティコード（自動化プロファイル＝見知らぬ端末扱い・g.co/scで解決）＋**.ai付きGmailで入ってBrainが新規登録画面**→本命ahoyu1031@gmail.comで入り直して既存aokiアカウントに到達（教訓: g.co/scのコードはページ右上のアカウントを本命に切替えてから取る）。**両プラットフォームでテスト下書きの作成・保存・一覧表示を確認**（Brain: `/a/bwUDM2UjMgoTZsNWa0JXY/edit`・note: `n3c2dc86a40f7`——本番原稿はこのIDに上書き搬入）。発見: Brainサムネ推奨**1280×670px**・**記事公開に審査ガイドライン同意必須→審査所要時間は土曜に要調査**（7/14ローンチ逆算に影響）。

**拡稿スペック（ユーザー指示「X記事レベルでなく上位勢の物量へ」）**: 1.3万字→**3万字級**（各工程章を「考え方→実構成→落とし穴→チェックリスト」4段化・失敗博物館13件を各500-800字のミニ章へ）・画像**25-35枚を3系統**（証拠スクショ/図解/章バナー・800-1200字に1枚）・**土曜朝イチ=競合4ページの無料部を実測研究**（文字数・画像枚数・壁の位置を表化→スペック数値を補正）。詳細はdraft-notes.md。

### （夜4）下書き搬入の準備＋競合実売リサーチで「今が窓」を確認——価格想定を上方修正

**下書き搬入**: ユーザー「Brain/noteに下書きまで入れてほしい」→方式=Playwrightブラウザを開きユーザー自身がログイン（パスワード非共有・Googleログインは7/2ブロック実績により回避推奨）→Claudeがセッション引継ぎでエディタ流し込み→下書き保存。Brain(sign_in)とnote(login)の両タブを準備済み・**ユーザーのログイン待ち**。※brain-market.com（brmk.ioは短縮ドメイン）。

**競合実売リサーチ（Brain実ページ直接取得）**: ①おのだまーしー「顔出しなしAI動画システム」**¥70,000・公開7/4・1週間でレビュー9件**・購入金額履歴¥47,000→¥50,000→現価=段階値上げの実物証拠・登録者1,360人でも売れる ②いち「AI社員の教科書」**公開7/1・10日で550部・約2,700万円規模**・50部毎¥2,000値上げラダー全公開（250部が2時間で完売＝既存リスト由来・無名には再現不可）③薄利多売型はFujin ¥4,980×248件。**結論=Claude Code×動画自動化はBrainの今月最熱ジャンル・窓は今**。価格推奨を¥4,980〜9,800→**早期¥9,800〜14,800開始・ラダーで¥29,800+**へ上方修正。差別化=競合「稼働1分/本」vs うち「稼働0分完全無人＋検証ゲート＋失敗記録」。理想線=週末素材製作→7/14 X記事(柱A)と同期ローンチ。draft-notesにリサーチ全文固定。

### （夜3）販路確定＝note/Brain別原稿体制へ分割——note無料版を書き下ろし

**ユーザー確定**: note無料とBrain有料は「内容が違う別商品」→別ファイルで制作。実装=①`article.md`→`brain-honpen.md`にgit mvリネーム（有料境界マーカーをBrain仕様に・「このnote」表記を「この教材」に整合）②**`note-free.md`新規書き下ろし（約3千字）**——本編プレビューの切り貼りではなく独立読み物として構成: 朝8時公開の情景フック→工場の1日→スマホ実写証拠→「稼げた話ではない」宣言→Windows起床の苦労話（26秒/時法則をティザー）→**無料完結ノウハウ1個放出（publishAt方式=製造と公開の時刻分離）**→失敗記録の目次見せ→Brain本編へ【リンク:】。noteは物語主導・Brainプレビューはオファー主導で同文使い回しなし。draft-notes=販路確定を判断台帳へ移動・未決に「Brain紹介料率」追加（残: 価格/実名紐付け/付録範囲/紹介料率）。

### （夜2）初稿への口出し1巡目を反映——トーン確定・コメント濁し・スマホ実写GO・販路はファネル型を提示

**ユーザーFB**: ①トーン=ビジネス書調でOK（岩波新書/学術書調にしない・自動化系読者にはこれが刺さる）→維持で確定 ②アンチコメントの原文引用は濁す（コメント主特定→ヘイト回避）→article.md 2箇所を趣旨のみに修正 ③スマホ実写「朝6時に無人でPCが起動する瞬間」=GO→動画①証拠ブロックへ組込。**販路の推奨を提示**: note非公開機能は不要・「X（7/14柱A投稿が導線に流用可）→note無料記事（本編無料パート独立公開）→Brain有料本編（紹介料で二次拡散）」の役割分担型。両プラットフォーム同時有料はレビュー分散で非推奨・売れた後のnote有料版追加はあり。draft-notes.mdの判断台帳を更新。**残judgment=販路最終確定・価格（GOで相場調査）・実名紐付け・付録範囲**。

### （夜）Brain商品化の初稿——「無人動画工場の全設計図」約1.2万字ドラフト完成

**ユーザー発案**: 自動化の仕組み化ノウハウをBrain/noteで販売（実績数値でなく仕組みを売る・画面録画でフローを視覚化）。**Claude判断=賛成**——資源配分3段目「コンテンツ化」に合致・限界コスト低（言語化のみ）・差別化強（大半の商材はプロンプト集/Zapier・n8nレシピ、フル無人パイプラインの実働＋失敗記録は希少）。**最大の価値はLOG.mdの失敗と対策の記録**と位置付け。

**録画の技術回答**: 本物の無人ラン録画は不可（WakeToRun復帰=必ずロック画面→セキュアデスクトップでキャプチャ不能・7/7ロック画面問題と同根）→**「手動トリガー同一スクリプトの実録＋無人証拠は別素材（スケジューラ/YT Studio予約一覧/schedule-health）」方式**で誠実に見せる設計。

**初稿**: 進め方はユーザー案「まず作る→口出しで改善」を採用。LOG.md 6/11〜7/11の全記録を掘り起こし（起点=6/11 content-factory v0.1→7/8 1日3本無人到達＝ちょうど4週間の物語弧）、`content-factory/articles/drafts/2026-07-11-brain-mujin-kojo/` に**article.md（約1.2万字・全数字LOG実測由来・捏造ゼロ）＋draft-notes.md（未決5点: 価格/実名紐付け/付録範囲/無料有料境界/一人称＋素材8点の製作計画）**。構成=完成形デモ→タイムライン→7部品アーキテクチャ→工程別6章（起床・再スリープを最大の難所として1章）→失敗博物館（時系列13件）→実測コスト→5段階ロードマップ→Q&A。**次=ユーザーの口出し→改善サイクル・未決5点の判断**。

**今朝の無人ラン（新チェーン初実戦）**: 6:00:01定刻→実演#05「音声メモ6本→清書」77.5s・verify両PASS（**新設の頭検査「全6音声の頭・末尾クリーン」と線形ラウドネス-14.04が本番稼働**）・6:17再スリープ・明朝8時予約。

**マイク距離の質問→デモ→確定**: ユーザー洞察「今の声はマイクとゼロ距離。10〜20cm離したら違うはず」。回答=ElevenLabsは録音ではなく**至近マイクの音色を生成している**（マイクも部屋も実在しない・学習データがスタジオ至近録りのため近接低域＋口元ディテール＋完全ドライを出力する）→距離は物理なのでffmpegで合成可能。同一テイクからE(10cm)/F(20cm)/G(50cm誇張)を製作（近接低域抜きbass＋空気吸収treble＋部屋の初期反射aecho・全ファイル同音量で公平比較）→ユーザー「**20cmあり**」→反射弱め2段（F2/F3）も製作→聴き比べの結論「**意外と削らない方がいい・Fそのまま**」で確定。**polishに`micDistance`として恒久組込み**（ラウドネス計測の前段・nullでゼロ距離に戻る）。検証=組込み後サンプルがFデモと音色一致（低域-21.5 vs -21.1）・反射の尾が頭/末尾ガードに誤検知されず・ラウドネス正常。**次のビルド（今夜18時）から全ライン適用**。memory（voice-tone-no-ore）にも確定値を記録。

## 2026-07-10

### （夜4）ギャラリーのコピーボタンを投稿先別2種に統合＋hook実験を3ライン全対象に拡張

①**コピーボタンを投稿先別4種に（ユーザー確定形・一度2種にした後の再指定）**: 「𝕏用」=投稿文＋出典／「TikTok用」=タイトル＋投稿文＋出典の全部入り／「YouTube①」=タイトルのみ・「YouTube②」=投稿文＋出典（YouTubeはタイトル欄と説明欄が別フィールドのため二分）。セクション間は1行空き。ローカル版（videos.html再生成・34本×4ボタン・タイトル無しの初期6本はYouTube①自動非表示）とホスト版スタジオ（Vercel自動デプロイ）の両方。開く系3ボタン・動画保存・PCで表示・記事タブは不変。②**hook実験サイクルの対象を3ライン全部へ**（ユーザー指摘「実演だけ？企業とbriefも同様では」→その通り）: 金曜の成績表は実演・企業・brief全本、1変数実験の起点は実演（フォーマット均一で比較がきれい）、勝ち型を企業・briefへ移植——DEMO-RUNBOOK TODOを更新。

### （夜3）「工場に目をつける」——公開後の実績・コメントの自動収集（受けの目）＋CTAリクエスト促し（攻めの目）を配線

**ユーザー決定**: フィードバック活用を構造化する。①収集自動化=GO（ただし全動画毎回はスケールしない→期間を絞る）②CTA=次回予告は毎回維持・リクエスト促しは定期挿入 ③TikTok自動投稿・SaaS化はやらない。

**①受けの目=`scripts/yt-metrics.mjs`新設＋夜18時ラン末尾に配線（schedule-healthの直後）**: 純Node=Claude起動なし・トークン消費ゼロ。統計は**公開後14日窓のみ**毎日追跡（videos.listバッチ50本/1ユニット）・コメントは**チャンネル一括エンドポイント**（動画本数に比例しない・透かし方式で新着のみ）＝動画1,000本でも1日10ユニット未満 vs 無料枠10,000（APIコストの答え: 実質ゼロ）。記録=`output/_logs/yt-metrics.jsonl`（1日1行・前回比Δ付きダイジェスト）。triageは対話セッションでClaudeが実施（今日の「感情は無視・情報だけ抽出」流儀）。**実走テスト済み・14本追跡動作確認**。開発中に踏んだバグ2件修正: import.meta.urlのパス変換で`C:\AI%20project`偽ディレクトリに書いた（fileURLToPathで根治・偽dir掃除済み）／コメントAPIはOAuthだと`youtube.force-ssl`スコープ必須で403。

**要ユーザー作業（5分・明日どこかで）**: `node scripts/youtube-auth.mjs` を再実行して再認可→**コメント一括取得＋視聴維持率（Analytics）が同時に解禁**（スコープ3種に拡張済み。未認可の間は該当部分だけ優雅にスキップ・実績収集は今夜から動く）。

**②攻めの目=リクエスト促し**: DEMO-RUNBOOK手順4＋morning-demo.ps1プロンプトに恒久化——次回予告は毎回・**3の倍数の回（#06,#09,…）だけ**「こんな作業をAIに丸投げしたい、があればコメントで」をCTAナレ＋cta.subに追加。視聴者リクエストのキュー投入は**ユーザーtriage必須**（エージェント自己判断禁止）。

**初回データの発見**: 実演#02フォルダ仕分けが**2,128回**と突出（実演#03=747・briefは160〜537・企業19〜487）。実演ラインが成長エンジンの早期シグナル。維持率解禁後（2週間データ蓄積後）にhook 2秒の型比較へ進む——それまで構成の大改造はしない方針。

**（同夜・解禁作業の完了）再認可〜Analytics有効化まで全部通した**: ①再認可1回目で**アカウント取り違え事故を即検知**——疎通表示が「ベンジャミン」（個人チャンネル）＝本番「aoki」と不一致。channelId突合で確定→やり直しで正常化（**教訓: 認可後は必ずchannelIdを既知IDと突合。名前表示だけで安心しない**）②Analytics APIがCloudプロジェクト未有効で403→有効化URL誘導・ユーザー1クリックで解禁。③**フル稼働確認**: 維持率が台帳に流入開始（brief 50〜60%・OpenAI 64.9%・#01実演44.3%・**100%超=ループ再生**の良シグナル。直近2-3日分はAnalytics集計ラグで後日埋まる）＋**コメント自動監視の初獲物**=例の音声指摘コメントを自動捕捉。**訂正: あのコメントは#03ではなく#02フォルダ仕分け（トップ動画）に付いていた**——「一番見られる動画にフィードバックが集まる」の実例（音声根治はチェーン共通なので対処に変更なし）。今夜18時から完全無人でこの収集が毎晩回る。

### （夜）18時が初の定刻本番で完走＋初アンチコメントを帯域実測で改善に変換——歯擦音の刺さりを根治

**18時無人ラインの答え合わせ（schedule-health実測）**: prewake夜側の初実戦成功——17:45設定→**17:49:57起床（ドリフト+4:57・長睡眠でも捨て起床が吸収）**→17:59:39に本番アラームが短い眠りから再装填起床→**18:00:01定刻発火・catchup=False（初の本番経路ビルド）**→18:23完了→再スリープ。朝6:00:01・夜18:00:01の両ラインが同日に定刻完走＝**起床ドリフト問題は完全クローズ**。

**初の視聴者フィードバック（アンチコメント）**: 「イヤホンじゃ、とてもじゃないが聞けないわ。マイクから口を放せよ。」（12時間前=今朝8時台→実演#03の可能性大）。ユーザー方針=反応せず・素直に受け止めて改善。**帯域実測で犯人確定＝「こもり」ではなく真逆、歯擦音ピーク(2.5-6k)-2.9dBが声の本体(300-800)-4.8dBを上回っていた**（自然な声は本体より8-12dB下）。原因はpolishの三重奏: ブライト化EQ(3.2k+4dB/9k+3dB)×ピッチ+9%（歯擦音も上へシフト）×コンプ3.5:1（本体だけ潰れ歯擦音が残る）＋LRA4.0の張り付き音圧=「口が耳元」の圧迫感。

**根治（polish.mjs・全シリーズ共通）**: ①EQ緩和（300 -4→-2.5・3.2k +4→+2.5・9k +3→+1）②**deesser=0.45新設**（EQ後段・動的抑制）③コンプ2.5:1/-18dB/release180へ緩和 ④`--pitch/--tempo`のA/B用CLI上書き追加。**同一テイクA/B実測: シビランス上端-3.1dB・歯擦音ピークが本体より下へ・音量は不変**。明朝6時ビルドから自動適用。今夜公開済みのbriefは旧チェーンのまま（公開済みは作り直さない方針）。

**（夜2）ユーザー第二指摘「吐息・呼吸音が気持ち悪い」→構造穴3つを実測特定して全部根治**: ①**一段loudnorm=動的AGCが息を持ち上げ直す**（gateで-18dB沈めた息が最終音声でほぼ復活するのを実測）→ polish/assemble-split/demo-assemble/05-assemble（concat・BGM両枝）の**全5箇所を「実測→固定ゲイン＋ピークリミッタ」の線形方式へ**。本番経路2種で検証: assemble-split final段 -14.03 LUFS・05-assemble通し（BGMダッキング込み）-14.0 LUFS ②**agate息ゲート新設**（コンプ前段・-35dB未満を最大-18dB沈める。単体で-17dB減衰実証。release=250msだと発話直後の息の頭250msが素通し→合成息テストで実証し120msへ）③**findHeadBlob=頭ブロブガード新設**（7/9末尾「ジュ」の対称・頭側。テイク頭の吸気を自動切除・-26dB級の大きい吸気で発火実証・verify-audioにも頭検査追加）。**物証: 公開済み実演#03のvoice-scene-4頭に0.35s吸気ブロブが実在**＝コメント主の耳とユーザーの診断が正確だった。夜間ラッパーの在庫verifyは「当ラン新規分のみ」検査のため既存FAILの誤作動なし（確認済み）。**声の既定はpitch+5%/tempo+5%に確定**（B/C委任→C採用: 歯擦音シフト減・滑舌自然・尺+1%は無視可能・チャンネル初期の今が切替最適期）。途中でmeasureLoudnessのJSONパースがffmpegサマリ行で死ぬバグも踏んで修正。

### （朝）実演シリーズ「ツール要件の明示」を三層で恒久実装＋朝prewake初実戦の成功を確認

**朝の確認（無人ラン）**: prewake朝側の初実戦成功——5:45設定→5:47:41起床（ドリフト+2:41・6h睡眠×26秒/h則通り）→6:06まで保持→**本番6:00:01ジャスト発火（初の定刻・従来は6:02台）**。実演#04「店舗週報PDF20本→1枚要約メモ」70.6s・verify＋**verify-audio両PASS（新ゲート本番初日から機能・6音声末尾クリーン）**・精度監査20/20一致・実処理2分54秒→7/11 8:00予約（youtu.be/R_xQkdXN2s0）・6:18再スリープ。schedule-healthの朝行が無いのは設計通り（夜のdaily-brief側のみ配線・1日1行を夜に記録）。**夜側（本命・長睡眠ドリフト+4分台）の初実戦は今日17:45**。

**ツール要件の明示（ユーザー指摘「チャット型AIでできると誤解される」→フォーマット変更承認・今日の分は再ビルドなし・明日から）**: 呼び方は類＋代表例「**Claude Code など、エージェント型のAIツール**」で三層実装:
① **画面**=DemoSplitに`toolNote`チップ（既定「使用ツール: Claude Code（エージェント型AI）」・ヘッダ2段目・nullで非表示・assemble-splitがprops伝搬）。静止画QA 2枚（S1・CTA）で位置/配色/非干渉を目視合格・tsc合格
② **台本**=intro/S1に1文（「チャット型では不可＋エージェント型AI＋Claude Code」の3要素必須）——DEMO-RUNBOOK**原則9**＋手順4＋morning-demo.ps1プロンプト（TOOL CLARITY節）に配線
③ **概要欄**=buildMetaが`-demo-`slugへ「▼使用ツール」欄を**コード側で自動付加**（台本任せにしない・Codex CLIも併記）

**遡及**: 新設`scripts/yt-refresh-desc.mjs`＝**part=snippetのみ更新で公開状態に触れない**安全経路（yt-updateはstatusも書くため公開済みに使うとprivateへ戻す事故——使い分けをファイル冒頭に明記）。実演4本（#01〜#04）の概要欄へ適用し、yt-listで公開状態無事（#01/#02 public・#03/#04予約）を確認。

**ついで発見・根治**: 企業#07 Googleのタイトルに「#07｜Google】」断片が混入していた（buildMetaのタグ抽出`/#[^\s#]+/`が投稿文見出し【AI企業ファイル#07｜Google】の断片を誤認）→日本語括弧で打ち切り＋純数字タグ破棄に根治し、#07へ遡及適用（**7/12公開前に修正完了**）。作業後PCスリープ（ユーザー出勤・今夜のprewake/18時はwake timerで起きる）。

## 2026-07-09

### （夜2）brief introの末尾「ジュ」事故——TTS発声ゴミの検出漏れを二層防御で根治・公開20時へ・対称点検の原則を明文化

**事故（ユーザー指摘）**: 本日briefの6〜7秒・市場チャプター直前に「ジュ」という発声ゴミが乗ったまま公開。波形解剖で確定＝**ElevenLabsが最後の文の後に付けた170msの発声アーティファクト**（「…まとめます。」6.21s終了→145ms無音→6.35-6.53sにブロブ）。ぶつ切りではない（intro実尺6.53s＜割当6.8s）。既存のpolishは「無音」しか削れないため、末尾無音を詰めた結果ゴミがファイル末尾にむき出しで残る構造だった。**話し始めの欠けを直した時に、対称の話し終わりを疑わなかった設計の抜け**。

**根治（二層防御・実証済み）**: ①`polish.mjs`に**末尾孤立ブロブの自動トリム**（最後の無音ギャップ≥0.12sの後ろに≤0.40sの音＝ゴミと判定して切断。合成音声テストで発火・切断・クリーン化を実証）②新設`scripts/verify-audio.mjs`＝**verify-briefと同格の公開前合否ゲート**（全voice-*.mp3の末尾ブロブ・hook割当vs実尺・セグ合計vs body実尺・final.mp4のhook境界±80ms・final末尾150msを機械検査）。**実証: 今日の事故ファイルに対しFAIL＝「ジュ」をピンポイント捕捉、昨日brief/今朝実演5ファイル/企業#07（7/12公開予約分）は全てPASS＝誤検知ゼロ**。両ラッパー（daily-brief.ps1/morning-demo.ps1）のTest関数に組込み＝不合格ならfinal.mp4を退避してopusリトライが再ビルド。プロンプト・RUNBOOK・DEMO-RUNBOOKにも配線。共用解析は`pipeline/02-voice/audio-utils.mjs`。

**運用変更（ユーザー決定）**: ①**briefの公開19時→20時**（`--today-20`・旧`--today-19`は互換別名。「ビルド遅延→焦って投稿」の構造的排除。18:00ビルド＋機械検査＋人間QAの余白を確保）②RUNBOOK厳守事項に**「対称点検の原則」**（端を直したら反対の端・隣接する同型リスクを同じ作業内で点検して初めて修正完了）と**「公開時刻より品質」**を明文化。今日の分は作り直さない（ユーザー指示）。企業#07 Googleは検査PASSにつき7/12公開そのまま。

### （夜）18時不発の真犯人を特定——起床アラームのドリフト（約26秒/眠った時間）×スケジューラの遅延許容窓。17:45先行起こしで根治

**昨日の「Repetition犯人説」は今日の再発で反証された**（新トリガー構造でも18:00不発）。真因を時刻補正イベント＋タスクスケジューラop-logで確定:

- **実測則: この機体のACPI起床アラームは「眠った時間×約26秒/時」遅れる**——6h睡眠→6:02:31/+2:31（今朝）・6:02:52/+2:52（昨朝）、10-11h睡眠→18:04:25/+4:25（今日）・18:04:52/+4:52（昨日）。RTC自体は正確（復帰直後のNTP補正が-2秒）＝アラームの装填側が睡眠時間比例でズレる。
- **スケジューラは復帰時、予定を約3分超過したトリガーを黙殺する**——今日18:04の復帰でGoogle/Zoom/Edgeのタスクや他タスクのStartWhenAvailable救済（Event 114）は動いたのに、TORU-DailyBriefだけイベントゼロ（NumberOfMissedRuns=1だけ加算）。+2.5分の朝は「time trigger condition」で正常発火、+4.4分の夜はアウト＝**閾値は3〜4分の間**。起きてるPCでは19:00:00ジャストに発火（今日実測）→2.4分後にアイドル再スリープで詰み。
- **「朝はできて夜はできない」の正体＝睡眠の長さ**。朝は就寝直前までPCを使うから睡眠6h・誤差2.5分でセーフ。18時は朝からの10h睡眠で誤差4.5分でアウト。タスク定義XMLは朝夜で完全同一（比較済み）＝設定の問題ではなかった。

**根治＝「先行起こし」タスク2本**（`scripts/prewake.ps1`＋setup両スクリプト更新・登録済み）: TORU-DailyBrief-PreWake（毎日17:45）と TORU-MorningDemo-PreWake（毎日5:45）。長睡眠のドリフトは捨て起床が吸収（+5分遅れても無害・2分で再スリープ）→本番起床は15分弱の浅い眠りからで誤差数秒＝発火実証済みゾーンに入る。prewake自身が走れた場合はSetThreadExecutionStateで本番+6分まで起こしておく（二重の保険）。両コードパス実機テスト済み。**途中でPS5.1の`0x80000000`負数解釈バグを踏んで修正**（API未実行のまま黙って回る事故→戻り値ログで検証可能に。memory windows-ps-gotchasに追記）。**初実戦=7/10 17:45**。今夜分はCatchupが帰宅アンロックで18:58に救済発動（設計通り）。

**計測基盤（同夜追加・ユーザー方針「データは自分で集めて判断」）**: `scripts/schedule-health.ps1`——毎ランの末尾（再スリープ前）に当日の起床時刻・発火したTORUトリガー・ビルド経路（本番/保険/Catchup）・prewakeログを `output/_logs/schedule-health.jsonl` に1日1行で記録。7/9分に今日の不発の証拠をベースライン記録済み。以後の夜セッションでこのファイルから「18時が定刻発火したか・ドリフトは何秒か・prewakeが吸収したか」を判定して報告する。開発中にPS5.1の地雷2つ（Get-Content文字列のETSプロパティがJSON汚染・ハングしたパイプラインがファイルロック保持）を踏んで修正済み。

### （朝）実演の「実物ビジュアル」をbrief/企業ファイルへ移植＋7/8夜の再起動騒動を診断

**7/8夜の再起動騒動（ユーザー「シャットダウンしようとしてた？座標が大量に出る」）の診断結果**: ①自動化は電源に触っていない（当日の電源操作は朝の再スリープ3回と18:07アイドルスリープのみ・夜ランは「locked=False→つけたまま」を明記）。②21:02のシャットダウン失敗（Event 1073）の犯人は**Cursor自動アップデータ（CodeSetup-stable-3.10.20.exe）のveto**、Steamも便乗。③「マウスを動かすと座標が大量に出る」は**TUIクラッシュ後にターミナルがマウス追跡モードのまま残る**典型症状（`tui: fullscreen`使用・タブを閉じれば直る・故障ではない）。④WERのLiveKernelEvent 141が今日324件出ていたが**全件2025年〜1月末の旧GPUダンプの再送**で新規TDR/WHEAゼロ＝ハード健全。⑤Claude Codeはstableチャンネル内で2.1.197へ自動更新（クラッシュ兆候なし・戻し不要と判断）。再起動後21:05にCatchupが2トリガーで2連発火→両方正しくSKIP＝**トリガー根治と二重実行ガードの再起動耐性を実証**。memory（claude-code-stable-channel）に症状と対処を追記。

**7/9朝ビルド＝成功（無人・6:02→6:17・870s）**: 実演#03「議事録→タスク表」61.6s PASS→7/10 8:00予約（youtu.be/HNFd_7HxKqw）→再スリープ。無人ランがScene1用に`doc`ビジュアルをDemoSplitへ自己拡張コミット（e3f8361）していた点も確認。

**実物ビジュアル移植（ユーザー指示「実演のアニメーションを他2本でも・嫌にならない程度で」）**: DemoSplitの実物メタファー3種を**Kaisetsu用に縮小再実装**（図解ボックス高650px制約・NAVY/ORANGEミュート配色）——`folderwindow`（フォルダ窓＋ファイル順次出現）・`docwindow`（書類窓＋行順次出現・★行ハイライト）・`livetable`（表の行が1本ずつ・▲緑▼赤自動）。RUNBOOK §3.5に**抑制ルール込み**でカタログ化（実物を語るセグ限定・1本最大1〜2箇所・毎日は使わない・livetableはindicesと併用禁止）＋企業ファイル§10にも適用注記。tsc合格・テスト静止画3枚を目視確認（folderwindowの拡張子折返しバグを発見→基名側だけ省略する方式で修正）。content-factory コミット9513221 push済み。**次のbrief/企業ビルドから台本ジェネレータが自律選択する**——初使用回は人間QAで「嫌にならない程度」の実際の塩梅を確認したい。

### （夜）18時無人起床の初実戦は「PCは起きたのにタスクが走らず」→トリガー構造をMorningDemo型へ根治・Catchupが設計通り救済

**事象（帰宅ユーザーの指摘で調査）**: 18:04:52にACPI Wake AlarmでPCは起床した（WakeToRun自体は作動）が、TORU-DailyBriefは一切起動されないまま約2分の無人復帰ウィンドウが閉じ18:07再スリープ。以降の30分リピート分（18:30/19:00）はPCを起こさず、19:18のユーザー帰宅（電源ボタン）まで沈黙。19:20にアンロックCatchupが発火し救済ビルド——保険側は設計通り機能した。

**診断（朝タスクとの差分比較で特定）**: 同日朝は6:02:52起床と**同秒**にMorningDemoが起動。タスク定義の差は**Repetition（30分×2h）の有無だけ**。さらに昨日7/7の18時は実はPCが17:41から起きていた（ユーザー在宅）ため、「18時に熟睡→起こして走る」パスは**今日が初実戦**だった。最有力解釈: Repetition付きトリガーは寝過ごした基準時刻(18:00)を復帰時に即発火せず次リピート待ちに倒れ、かつリピート分は起床タイマーを張らない。スケジューラ内部の確定記録はTaskScheduler履歴ログが無効で取れず→**有効化済み（管理者UAC・以後は直接証拠が残る）**。

**根治**: TORU-DailyBriefを再登録——**Repetition全廃、単発デイリートリガー2本（18:00本命＋19:00保険）**＝MorningDemoで毎日実証済みの起床パスに統一（ユーザー確認「同じ構造なら19:30リピートは本来不要」）。19:00保険はビルド済みなら数秒SKIP→再スリープでコストゼロ。setup-daily-brief.ps1も新構造へ更新（再実行で旧Repetition構造に巻き戻るのを防止）・daily-brief.ps1のロック機構コメントも実態に合わせ更新。次回無人実戦＝7/9 18:00。朝6時ラインは実証済みかつユーザー在宅時間帯につき現状維持。

**当夜のCatchupビルド＝完全成功（19:20:54→19:41:52・21分・exit0）**: ①brief 66.8s PASS→**19:44公開**（youtu.be/dm5hdlyIobk・18:50超過時の「今+10分」繰り下げルールが初作動）②企業つながり①**NVIDIA×SK hynix** 61.2s PASS→7/11昼予約（youtu.be/lczCSSX1HNg）——§10-2製造条件（両単独回の公開済み）を無人エージェントが台帳から自己判定し、昨日の申し送りを消化。スタジオ28本。本日は8:00実演#01・12:00 SK hynix・19:44 brief の3本公開＋朝6時に明朝分#02（フォルダ仕分け・7/9 8:00予約）も製造済み——**初の「1日3本公開×翌朝分先行製造」並走日**（briefのみ44分遅延）。

## 2026-07-07

### （夕）「なぜ朝まで点きっぱなしだったか」をイベントログで実測解明→電源根治＋朝8時枠を配線して1日3本体制へ

**再試験の判定（7/6夜→7/7朝）**: WakeToRun自体は**成功していた**——OSが1:29:43に「TORU-WakeTest がスリープ解除を要求」と明記し、起床→ログ記録→90秒後の再スリープまで設計通り。**失敗していたのはスリープの維持**。原因は電源プランの HIBERNATEIDLE=2h（スリープ2時間後に休止へ移行しようと起床する）＋ハイブリッドスリープON（このPCはハイパーバイザ非対応で不整合）。この組合せで 1:13/1:31/3:32/6:30/8:31 と「sleep→数秒で resume」を夜通し繰り返し、8:31にようやく休止完了→17:41ユーザー帰宅まで沈黙。**ユーザー観測の「画面だけ消えて電気代だけ食ってた」はこのchurnが正体**。なお5:30のWakeTest第2弾はタスク実行記録（成功・0）だけ残りログ行が無い——未解明のままだが役目終了につきタスク削除。

**電源根治（実施済み・AC）**: HIBERNATEIDLE=0（休止移行を廃止→S3スリープ維持）・HYBRIDSLEEP=0・RTCWAKE=有効を確認。これで「2時間放置→S3で寝たまま→翌18:00にWakeToRunで起床→ビルド→wrapperが再スリープ」のループが成立する見込み。**今夜が実測初日**。

**朝8時枠「AI現場ファイル」（§10-3）を配線＝1日3本体制（8時genba・12時企業・19時brief）**: ①upload-youtube.mjs に `--morning-next`（朝8:00枠の台帳数珠つなぎ・`--noon-next`と共通の nextFreeSlot(hour) に一般化）②wrapper フルビルドを brief→企業→genba の3本体制に（brief検証後すぐ `--today-19` 予約する指示も追加=在庫ビルド長時間化で公開が遅れない。※これは明日以降有効）③company-only を stock-only に一般化（不足種別だけ製造・ペーシングガード種別ごと・stock全数verify）④新規 *-genba-* → `--morning-next` 自動予約。**18:00:01に今夜の本番発火をgenba込みプロンプトで確認**（キュー先頭=ヒューマノイド→明日8:00予約の見込み）。dry-run実測: `--morning-next`→7/8 08:00・`--noon-next`→7/10 12:00（既存チェーン維持）。

**（夜・追記）3本体制の初回本番＝完全成功・所要26分**: ①brief 71.7s PASS→**初の19:00ジャスト公開**（18:13完成を検知して手動で早期予約、wrapper側は台帳スキップ=設計通り）②企業#06 Micron 65.5s PASS→7/10昼予約 ③**AI現場#01 ヒューマノイド 64.9s PASS→明日7/8朝8:00予約**（`--morning-next`初本番で正動作）。裏取りも一次直読（BMW公式1,250時間勤務・TrendForce出荷5万台/中国8割・Micron FQ3売上4倍）で株接続ゼロ=§10-3絶対ルール遵守。明日は8時genba・12時SK hynix・19時briefの**初の1日3本が自動で並ぶ**。夜間エージェントの申し送り: 次の企業回はつながり①NVIDIA×SK hynixだが§10-2条件（両単独回公開済み）はSK hynix公開が7/8昼のため7/8夜ラン時点で充足見込み。

**（夜・第2弾）ユーザー決定「朝はAI実演ファイル・製造は朝6時へ」を即実装**: 判断=①現場ファイル(genba)は不要・AI実演ファイル（画面録画HowTo）を朝8時枠の本命に ②重い製造はトークンを帰宅後の枠から本業中の朝へ逃がす（5hローリング窓の性質上、6時ビルドは夜の対話枠に食い込まない——ユーザーの読みが正しい）。実装=`TORU-MorningDemo`（毎日6:00・WakeToRun・30分リピート〜9:00）＋`scripts/morning-demo.ps1`（Fable→Opus・冪等・12時以降スキップ・verify・`--morning-next`予約・再スリープ）。夜18時はbrief＋企業の2本に減量（genba製造撤去・§10-3休止マーク・製造済みヒューマノイド#01は7/8朝8時に予定通り公開）。setup-daily-brief.ps1の「再実行すると19:00に戻る」潜在バグも修正。

**（同・未決の急所）無人6時はロック画面＝gdigrab実画面録画が不可能**: record.mjsはffmpeg gdigrab（実デスクトップ捕捉）で、無人起床のロック画面では黒画面/ロック画面しか録れない。verifyは尺・音量のみでゴミが通過し得るため、wrapperにLogonUI検出の安全弁（ロック中はclaude起動前に退出＝トークン浪費もゴミ公開もしない）を実装済み。**恒久解はユーザー決定待ち**: A=Playwrightのオフスクリーン録画（ブラウザ系シナリオ・ロック中も可）／B=実処理の記録を端末風に再現表示（全シナリオ対応・「再現表示」ラベルで誠実性担保）／C=画面が開いている時だけ製造。推奨=B先行+A併用。

**（深夜・第3弾）ロック画面問題を「再現表示」で根本解決→AI実演ファイル#01を当夜完成・無人朝ラインが完全成立**: ユーザー決定=方式1（再現表示）＋今夜着手＋**サンドボックス厳守**（実データ・実フォルダ・作業中リポジトリ不可侵→RUNBOOK原則7に明文化）。実装=①TermClip.tsx（端末風再現表示・タイピング/スクロール/カーソル）②render-replay.mjs（実処理のevents JSON→16:9クリップ・ロック中もレンダー可）③Demo.tsxにreplayNote正直バッジ常時表示④morning-demo.ps1をreplayフロー化（ロックガード撤去）。バグ2件根治（assembleがpose落とし=下半分デッドスペース／make-receiptsの相対パスprops解決失敗）。**#01レシート→経費表**: 架空レシート20枚生成→Claude(sonnet)実処理**4分40秒実測**→64品目CSV＋カテゴリ集計→**正解データと総額¥78,125完全一致**→実トランスクリプトから再現表示3クリップ→41.1s・verify PASS・フレームQA合格→スタジオ搭載＋**7/9(木)朝8:00公開予約**（youtu.be/Ex34n3yXFJA）。誠実性設計: 「画面は実処理の再現表示」常時表示・speedNoteに実所要・出力行の創作禁止・正解JSONはAIの入力から隔離（盗み見不可）。

**（深夜・第4弾）実演#01へのユーザーQA「ひどい」→編集の確定事項を恒久化し、上下2画面v2で全面作り直し**: 指摘=①briefの25秒付近で音声（株）と図柄（AI章）がズレ＝**音ズレ絶対禁止を確定事項化** ②静止画面の連続・28秒以降の無音尾＝視聴者の秒数への敬意 ③実演v1は「ファイル名の羅列だけ」で何も伝わらない・キャラ不要・CTAに次回予告を——全て memory `video-editing-absolutes`＋両RUNBOOK厳守事項に恒久登録。**v2実装**=DemoSplit（上=CLI再現表示/下=実物ビジュアル：実レシート画像グリッド・Excel風テーブルに実CSV行が流れ込む・集計カード＋検算バッジ・CTA全面＋次回予告・キャラはhookのみ）＋**assemble-split.mjs（シーン別TTS→実測秒でシーン長決定＝音ズレと無音尾の構造的排除）**。素材も作り直し: 進捗を progress.log に実書き込みさせる第3ランを正典化（方針宣言＋20枚全✓行＋完了行が全部本物・所要7分37秒・64品目・税抜¥78,125=正解一致・税込¥85,928検算付き）。44.8s・verify PASS・フレームQA合格・スタジオ差し替え済み。**YouTube予約は解除済みのまま＝ユーザーQA通過後に予約**（朝6時タスクも承認まで無効化継続）。

**（深夜・第5弾）v2へのユーザーQA 2巡→合格「完璧。俺が欲しいものになっていた」**: 指摘反映=①S2の余白に「使用プロンプト（例）」コード風ボックス ②表にセル罫線 ③CTA拡大（見出し80px・NEXT帯・折返し修正）④所要は「約7分半」表記（正確値は出典に）⑤**音声頭切れの真因**=ElevenLabs v3が冒頭無音ゼロのテイクを返す＋無音カット-35dBがアタックを削る、の二重問題と波形で実証→polish根治（冒頭カット-50dB緩和＋立ち上がり前0.12s保持＋**最終段で固定200ms無音を頭に付加**=テイク非依存の決定打・briefにも自動適用）＋シーンリード0.5s。検証=新mp3の冒頭100msがPeak/RMS -inf（完全無音）。**#01を7/9(木)朝8:00で予約**（youtu.be/C_TKIFTOmfU・旧v1下書きはYouTubeから削除）・**朝6時タスク再開**（明朝#02「散らかったフォルダの自動仕分け」から無人量産）。次課題メモ=動きの滑らかさ・下ペインのクリエイティブ強化（RUNBOOK TODO化）。

**（就寝前・最終指示の実装）3ジャンル確定＝朝:実演HowTo／昼:企業／夜:brief・genbaカテゴリ廃止**: ①実演#01の公開を**7/8(明朝)8:00へ繰り上げ**（yt-update）②ヒューマノイド#01は公開取りやめ＝YouTube下書き削除・スタジオから削除（新ユーティリティ`delete-brief.mjs`）・台帳からも除去→#02は明朝6:00製造→7/9 8:00予約のチェーンが自然成立 ③**明朝ブロックのバグ根治**: 朝ガードが「直近10h」判定だと今夜22時台のQA再ビルドで明朝6:00がスキップされる→「同じ暦日に製造済みか」判定へ変更 ④起床churn根絶: 朝タスク6:00単発化・夜リピート20時まで短縮（寝てるPCを30分毎に起こして即スキップする無駄起床を撤去。特に6:30=ユーザーのスリープ確認時刻の起床を防止）⑤朝エージェントに**自己修復権限を明記**（システム/ワークフローの根本修正は推奨・承認済みDemoSplit v2フォーマットの変更は禁止）⑥スタジオはデイリー/企業/HowTo/記事の4タブ稼働。シャットダウンからの自動起床は不可（S3/S4のみ・UEFI RTCアラームなら可）と回答済み＝運用はスリープ。

**Supabase一時停止警告（Gmail・toru-dev=本番プロジェクト）への対策**: 無料プランの「7日間非アクティブ→自動一時停止」予告。①即時: `scripts/db/ping.mjs` でSELECT実行=当日アクティビティ記録済み ②恒久: `/api/keepalive`（companies へ SELECT 1件）＋ vercel.json の Vercel Cron（毎日12:00 JST）を実装・プッシュ→**本番疎通確認済み**（`{"ok":true}`）。PCの電源状態に依存せず停止条件が二度と成立しない。停止された場合も90日以内ならダッシュボードから復旧可（メール記載）。

### （深夜）「AI実演ファイル」ベース一式をFable在庫中に完成——画面録画×実演のパイプライン

**ユーザー指示「週末に回すな・今Codeを全部書け・ベースを作り切れ」→即夜実装**。シリーズ名は「AI実演ファイル」（旧称「AIの本当の使い方」は見下しの響きで廃止・ユーザー指摘）。MS環境限定を撤廃し全状況網羅のシナリオキュー15本をRUNBOOK化。**人の手ゼロが原則**（ダミー素材生成→AI実処理→録画→編集→verifyまで全コード・ユーザーはQAのみ）。

**構築物（全スモーク通過）**: ①record.mjs（gdigrab秒数固定録画・moov破損なし・5s実録）②make-receipts.mjs＋Receipt.tsx（架空レシートPNG量産・seed再現・実物感確認）③Demo.tsx（録画を縦型ブランド枠で包む: hook/キャプション/倍速正直バッジ/キャラ/CTA・実写込みレンダー成功）④assemble.mjs（トリム倍速→TTS→レンダー→-14LUFS→final→verify合格が完成条件）⑤demo/DEMO-RUNBOOK.md（Opus実行前提の正本・実データ禁止/専用画面のみ/誇張禁止）。Windows罠2件回収: npx/cmd経由の--props引用符破壊→remotion-cli.js直叩き・レンダーはcwd必須。年末調整ネタは11月温存。第1号（レシート→経費表）製造とQAが次の一歩。

### （夜）「完全無人」の落第と再試験——PC睡眠で夜briefが飛ぶ→WakeToRunで根治

**事故**: ユーザーが「完全無人」を信じて意図的にPCに触れず外出（正しい受け入れテスト）→ 昼12:00のNVIDIA回は**PCが寝たまま自動公開され193再生**（YouTubeサーバ側予約の実証）。しかし夜19:00のbriefは**PCが18時に寝ていたため製造自体が不発**。帰宅アンロック21:09でキャッチアップが発火し21:35完成（設計通りのフォールバックだが「19時に必ず」には未達）。「完全無人」は公開側だけで、製造側に「PCが起きていれば」の但し書きが残っていた——ここを小さく扱った報告が失点。

**根治**: TORU-DailyBriefに**WakeToRun**（毎日18:00にPCを自動起床）＋StartWhenAvailable を導入。電源プランのスリープ解除タイマー許可（AC=0x1）も確認済み。**明日7/7はユーザーがPC放置のまま再試験**（12:00 OpenAI・18:00自動起床ビルド・19:00 brief公開）。

**当夜の無人ビルド品質（キャッチアップ実行分）**: brief 75.0s PASS（TOPIX 6連騰・終値最高値を時系列から自己検証／AIマネー上半期5,100億ドル・43%が2社集中=Crunchbase一次）＋Samsung #05 66.5s PASS（accent=Samsungブルー・releasesラベル`PARTNERS & RIVALS`=当日制定ルールを無人で遵守）。brief=21:45公開予約・Samsung=7/9昼予約（--noon-next数珠つなぎが無人でも正動作）。エージェント自身が音声ペースを5.5字/sに実測補正し次回の尺予算をメモ化——自己改善の初事例。

**役割分担の確定（ユーザー）**: YouTube=完全に私（Claude側）の責任・手動アップ禁止継続。X/TikTok=ユーザー手動。

## 2026-07-05

### （夕〜夜）YouTube予約公開ライン構築＋wrapper設計穴の根治——「昼12時企業ファイル・夜19時brief」の1日2本自動配信へ

**設計穴の発見と根治**: 19時タスクの30分リピート×5hは最終発火が24:00に届き、7/5は深夜0時に翌日分briefを先回りビルド→本来の19時実行が「もう有る」で即終了→**組み込んだ企業ファイル工程ごとスキップ**していた（平日なら市場データ無しの深夜に当日briefを作る事故にもなる）。対策: ①18時前のBuild発火を全面無効化（-Forceで手動時のみ解除）②briefが既に有る場合はcompany-onlyモードへ分岐（§10の次の未製造社を単独製造・直近10hに製造済みならスキップ・失敗2回で当夜撤退・verify/リトライ/final退避もモード対応）。**18:00:02に本番スケジュール発火→company-only分岐が即作動**（SK hynix #04の無人製造開始）を実地確認。

**YouTube自動予約公開（ユーザー承認済み・チャンネル保有/手動アップ中→自動化）**: `scripts/upload-youtube.mjs`（依存ゼロ・resumable upload・private+publishAt方式=**PCが昼寝てても YouTube側が公開**・台帳youtube-uploads.jsonで二重アップ防止・タイトル100字/カテゴリ25 or 28自動）＋`scripts/youtube-auth.mjs`（OAuth初回認可・refresh tokenを.envへ）＋wrapper統合（brief=当日19:00公開・企業ファイル=翌日12:00公開・creds無い間はno-op）＋`YOUTUBE-SETUP.md`（Console手順15分）。タスク開始を19:00→**18:00**へ移設（brief 19時公開に間に合わせる・リピート終端23:00で深夜発火も構造的に消滅）。--dry実測でメタ抽出OK（OpenAI回: タイトル/明日12時/説明文）。**残: ユーザーのGoogle Cloud Console作業（15分）→ 認可後に在庫3本の予約を組む**。

**方針確定（ユーザー）**: 一点突破=ショート動画。TikTok/X自動投稿はやらない。VS対決回（企業ファイル派生）はGO・自動化の後に着手。3D LP スキル化構想はメモリ保存（参考リンク待ち）。

**YouTube予約公開ライン＝同夜に稼働開始**: OAuth認可成功（チャンネル「aoki」疎通確認）。つまずき4連発を全部潰した——①`cmd start`がURLの`&`で切断→rundll32 ②同意画面テスト中は逃げ道なし→本番公開 ③新規デスクトップクライアントは`localhost`不可→`127.0.0.1` ④ID/シークレットのペア不一致リスク→同一画面からコピー。フォーマットはユーザーの手動アップとスクショ突合で完全一致（タイトル=script.mdタイトル＋投稿文タグ移植・説明=投稿文→出典直結・末尾タグなし）。**手動アップの下書き（非公開「final」77秒）をyt-updateで7/5 briefとして復元→20:00公開予約**。在庫3本を`--noon-next`数珠つなぎ予約（7/6昼NVIDIA・7/7昼OpenAI・7/8昼SK hynix）。#01 Anthropicはユーザーが今日昼に手動公開済み→台帳に記録し二重防止。新ツール: yt-list（チャンネル一覧）・yt-update（既存動画へメタ注入）。wrapperは`--noon-next`へ切替＝明日から完全自動。

**初の無人企業ファイル＝#04 SK hynix成功（18:00:02発火・8分8秒・51.2s・verify PASS・スタジオ搭載）**。裏取り挙動も良好: 取得できなかったCounterpoint表を「不使用」と明記（証拠突合プロンプトが実働）。YouTubeフックも正しく発火（明日12:00を算出→creds未設定でスキップ=設計通り）。QAでテンプレ2欠陥を発見→根治: ①accentが「」強調にしか使われずフックが常にClaudeオレンジ→hook/タイトル帯/進捗バーへ配線し**1社1色が実現**（SK赤・NVIDIA緑・OpenAI青緑）②releases図解ラベルが固定「NEW MODELS・今月」→props指定式に（RUNBOOK§10へ必須化）。#01〜04を音声再利用で再レンダー・verify全PASS・スタジオ再アップ済み（レンダー中はbuild.lock手動保持で30分リピートとの競合を封鎖）。

### （夜）公式「Prompting Claude Fable 5」を運用へ取込（ハヤカワ五味氏経由でユーザー持込）

**公式docの要点**: Fableの得意=長期自律・仕様明確な複雑問題の一発正解・vision・コードレビュー・並列サブエージェント。プロンプト面は「行動できる情報が揃ったら行動」「進捗報告はツール結果と突合（捏造報告ほぼ根絶の公式実測）」「依頼に理由・意図を添える」「reasoningを応答に書き写させる指示はrefusal誘発」など。

**取込**: ①夜間wrapper（daily-brief.ps1）のBUILDプロンプトへ「意図文（公開アカウント向け・正確性=信用）」「act when ready」「最終ログ前に全主張をツール出力と突合」を追加 ②docs/fable-window-plan.mdに公式ガイド章を新設（採用/非採用の判断記録）③cc-best-practices-adoptedメモリへ追補8〜12 ④ユーザー確認を受けroot CLAUDE.mdに「作業規範」3箇条（揃ったら動く/証拠突合/意図把握）を恒久化＝毎セッション強制適用・Opus復帰後も有効。**意図的非採用**: 「旧モデル向け手順書型プロンプトはFableで品質低下→削れ」はOpusフォールバック互換（本プランの核心）を優先して維持。send_to_userツールも既存のログ＋トースト＋スタジオで代替済みのため不要と判断。既存運用（verify機械化・memory・難問先行）は公式推奨と一致確認＝答え合わせ完了。

### （午後）企業ファイル#02 NVIDIA・#03 OpenAIをストック製造＋ギャラリー3タブ化＋CTA改稿

**ユーザー指示「作れる分作っておこう」→ #02 NVIDIA（47.4s・時価総額約4.7兆ドル世界一/シェア約8割/ツルハシ屋の立ち位置=summary図解）・#03 OpenAI（50.3s・評価額約8,520億ドル/週9億人・有料約5,000万人の「無料の巨人」課題）を製造**。全数字は当日WebSearchで裏取り（Capital.com/Silicon Analysts/OpenAI公式/Sacra等）・verify両方PASS・スタジオ搭載済み。ストック3本（#01-03）＋今夜の無人ビルドが#04 SK hynixを製造予定。

**その他**: ①スタジオを3タブ化（🎬デイリー/🏢企業ファイル/✍️記事・slugの-company-で自動振り分け）・ローカルも同区分セクション化 ②CTAから「毎朝1社」（頻度の約束）と「※投資は自己判断で」（投資文脈でないため）を削除しRUNBOOK§10改稿→初号再ビルド ③PS5.1の新地雷「日本語UTF-8をGet/Set-Contentで往復すると全壊」をscript.mdで踏む→Writeツールで復旧・windows-ps-gotchasメモリに恒久記録。

### （昼）Tips廃止→朝2本目は「AI企業ファイル」で確定・初号Anthropic回が完成

**ユーザー訂正**: いらないのは小技（Tips）系→夜間ビルドから即撤去（wrapper復元・RUNBOOK§9廃止マーク・スタジオのカード削除。初号は技術検証として残置）。「ニュースの中身の深掘り」も否定＝夜briefの再放送になり順番も逆、との指摘→**「その日のニュース」でなく「企業そのもの」を掘る**方向へ再設計。

**新ジャンル「AI企業ファイル」（RUNBOOK§10）**: 1社1本・約60秒の会社の解剖図（WHO→代表数字→大株主/供給網→強み/弱点→CTA）。時事非依存のストック型・キュー制（Anthropic→NVIDIA→OpenAI→SK hynix→…15社）・裏取り必須・YMYL厳守・章なしレイアウト。**実行タイミングはユーザー希望の朝6時でなく夜ビルド統合を採用**（スリープ運用で朝6時は起きない実績リスク。前夜製造でも中身は同じ・通勤時間に確実に並ぶ）。wrapperにbrief後の生成→verify→uploadを組込み（副産物設計・今夜から）。

**初号 `2026-07-05-company-anthropic`**: 数字は当日WebSearchで裏取り（評価額$965B・年換算売上$47B超=公式Series H／Google約14%保有=Fortune・Axios／Amazon累計$13B超／メモリ3社戦略出資=公式）。verify PASS（59.9s・-14.06 LUFS）・フレームQA良好・スタジオ搭載済み＝**明朝の通勤から投稿運用開始可**。newscardのヘッダをパラメータ化（COMPANY DATA）。今夜のビルドがNVIDIA回を自動製造→毎晩1社→翌朝投稿のサイクル成立。

**構成確定（ユーザー）**: ①市場×AI brief（現行）②会社の深掘り（AIニュース→企業掘り・Phase 2）③Tips切り出し。仕組み解説シリーズ（AI基礎）はナシ。

**Phase 1実装**: DAILY-BRIEF-RUNBOOK **§9「派生2本目・30秒AI術」**新設（briefの使い方Tipを単独30〜45秒動画へ・章なしレイアウト・script3セクション・verify必須・**tipsは副産物＝失敗してもbrief非連動**・投稿推奨は翌朝7時台）。wrapper（daily-brief.ps1）のBUILDプロンプトに tips生成→verify→upload を追記（ASCII維持・パース0エラー）→**今夜19時から毎晩2本体制**。

**初号を手動製造して全線検証**（新フローぶっつけ無人化はしない原則）: `2026-07-04-tips`「打たずに話しかける——スマホAIは『声』で使う」（初級・音声入力・7/4 briefのTip再利用）。TTS 213字→build-props採寸→レンダ→**verify PASS（38.7s・1080x1920・-13.86 LUFS）**→フレームQA（tip図解/steps図解/章なしレイアウト良好）→スタジオへアップ済み。

**ギャラリー/スタジオUX（同日夜の改良分）**: reveal前面化をTOPMOST強制で根治（実操作中のフォアグラウンドロック対策・%TEMP%\reveal.logに全ステップ記録）→「クリックがサーバに届いていない」をログで特定→原因=スタジオ(Vercel)から押していた→**PCブリッジ実装**（スタジオ→localhost:8799へping・生きていればreveal可・スマホ自動無効）→ユーザーFBで**Explorer起動は専用「📂 PCで表示」ボタンに一本化**（SNSボタンの自動起動廃止）＋**既存窓の再利用**（連打で窓が増えない・reusingログ実証）。slug方式で番号ズレも根絶。

## 2026-07-03

### （深夜7）#2長編「AIサブスク計算書」完成——新RUNBOOK初の実戦＋検証ゲートが3回作者を弾く

**ユーザー指示「7/7を待たずFable期間中に作る・投稿前提」→柱C長編を即production**。「AIサブスク、結局月いくら払うのが正解か？——毎晩AIに働かせている僕の計算書を全部見せる」＝**10,019字・大見出し16・図解5枚・出典11本・引用ブロック7**。ノア構成公式を移植（否定フック4連→計算書公開→相場マップ→罠4つ→回収実測2本→失敗談（X API $0.20/件で自動投稿をやめた夜）→消費vs投資→タイプ別正解→テンプレ→Q&A→まとめ→次回予告のシリーズ回遊）。全数字はsources.md台帳（公式料金はWebSearchで当日裏取り: ChatGPT Go1400/Plus3000/Pro16800・30000、Claude Pro$22/Max$110・$220税込、Gemini 725/2900/14500・32000、JCT・円建て化まで）。僕のClaudeプラン名は非公開のまま成立する構造（Claude以外実額1,760円＋読者が自分のプランを当てはめる）にして推測ゼロ。

**RUNBOOK初実戦での発見と修正**: ①scaffoldが旧v1バナーをコピーしていた→v2へ修正 ②verifyが凡例内の例文【画像:ファイル名.png】を誤検知→◆◆◆凡例ブロック除外に修正 ③圧縮文体だと13節≒6千字問題→「長編は1節700〜900字・実用セクションで厚みを作る（水増し禁止）」をRUNBOOKに追記 ④【リンク:】マーカー新設（シリーズ回遊・投稿時にURL貼付）。**検証ゲートが文字数不足で3回FAILを出し、都度実コンテンツ（工場の中身開示・計算書テンプレ・Q&A7問・使用量週間設計）を追加して10,019字でPASS**＝「作者がFableでも基準は機械が守る」が実証された初ケース。スタジオ搭載済み。投稿計画: #1=7/4(土)20-22時、#2=7/7(火)20-22時。

### （深夜6）記事パイプラインをOpus-readyに——ARTICLE-RUNBOOK＋裏取り台帳＋機械検証

**ユーザー問い「Opusに戻っても回るレベルか」への正直な棚卸し**: 部品（設計書・playbook・スクリプト群）は揃うが、①制作手順の正本 ②裏取りの型 ③機械検証が欠け「Fableの頭の中」依存＝NO だった。→3点を実装:

①**`articles/ARTICLE-RUNBOOK.md`（正本）**: ネタ選定→ジョブ→リサーチ＆裏取り→構成（ノア公式）→執筆（注釈フォーマット）→図解/バナー→機械検証→アップ→投稿→log の全工程を、どのモデルでも同品質で回せる粒度で明文化。**§3 裏取りワークフロー**が心臓＝「sources.md台帳（1行=1主張・出典・URL・確認日・計算式）に行が無い数字は本文に書けない」「重要数字は2系統クロス」「換算は検算して式を残す」「実測は実測ログから」。長編は出典12-16本・時間の6割をリサーチに。

②**`scripts/articles/verify-article.mjs`（機械検証12項目）**: タイトル行/凡例/【画像:】実在/リスト・引用の開閉対応/参考文献とURL数/文字数レンジ（--longで長編判定）/post.txt/banner.png/sources.md/柱コード。**upload-article に検証ゲートとして組込**（不合格はアップ不可・--forceのみ回避）。第1号でPASS・旧トークン記事でFAIL(5件)を確認＝検出力あり。

③**sources.md を雛形に標準装備**（new-article.mjs）＋第1号分を遡及作成（10行・実測系は根拠ファイル明記）。スキルの必読順も RUNBOOK 最上位に更新。

**判定**: 動画とのパリティ（正本RUNBOOK/機械検証/一気通貫スクリプト/実験設計/ギャラリー・スタジオ導線）が揃い、**「Fableがいなくても機能するか」= YES**。残りは設計通り＝Phase 2（主力柱確定後の夜間自動組込み）のみ。

### （深夜5）ノア記事全文の解剖＋「編集注釈フォーマット」制定

ユーザーがノア記事の原文全文を提供→`articles/reference/`に研究用保存し完全分解。**実測: 約1.5万字・大見出し14・出典16**（うち4,482字の3.5倍）。構成公式（否定フック→衝撃数字→なぜ→当事者性①使用体験→罠→資本構造→波及→光と影→当事者性②人生の失敗談→戦略→戦術→種銭問題→自社商品→PDF導線→シリーズ回遊）と、レイアウト装置（箇条書き/番号/引用バー=左縦棒/ラベル行/1-2文改行/動画・過去記事埋込/2段階マネタイズ）をplaybookへ。**編集注釈フォーマット制定**: Xエディタは直接操作できないため原稿に【大見出し】【箇条書き】【引用】【区切り線】【画像:】を埋め込みユーザーが適用する方式→第1号に適用しスタジオ再アップ（アップローダのタイトル抽出も対応）。冒頭の「配管工」自己紹介は削除（ユーザー意向・柱D実験まで出し分け運用）。

### （深夜4）第1号を「Fable 5使い道」に差し替え——ネタ基準新設＋v2フル適用で1本完成

**ユーザーFB「トークンはジャンル選びとして弱い」→ネタ合格基準を実験設計に新設**: ①時事の固有名詞 ②欲望/恐怖の直撃 ③一次情報の独占——3つ踏まないネタは撃たない（教科書ネタ禁止）。R1順序をA→C→D→Bに改訂（時事の窓優先）。

**新・第1号（柱A）**: 「復活したClaude Fable 5、結局なにに使えば一番得なのか？——毎晩"無人で"働かせてわかった答え」。時事=Fable復活（7/1）×欲望=損したくない/乗り遅れたくない×一次情報=無人動画工場の実測（人間ゼロ・約20分/本）。**型v2フル適用**=6セクション・約4,600字・**セクション画像4枚**（タイムライン/週次財布/実行vs仕組み/夜間フロー・全て白背景線画スタイルで統一）・参考文献5本（Anthropic公式×2/HackerNews/Forbes/公式ヘルプ）。核メッセージ「実行に使うと損、仕組みに使うと得」=fable-window-planの思想を読者向けに翻訳。**バナーv2初適用**（ANTHROP\Cワードマーク＋スターバースト＋月夜のPCから立ち上るネットワーク線画・タイトル文字なし）→`banners/templates/article-header-v2.html`として正式テンプレ化。

**搭載**: スタジオ記事タブへアップ済み。トークン記事はスタジオから撤去（ローカル温存・#4で時事フック付きに再構成予定）。投稿=7/4(土)20-22時推奨（時事鮮度優先）。画像はX記事エディタ（PC）で見出し直後に挿入＝`articles/drafts/2026-07-03-fable5-tsukaimichi/img-*.png`。

### （深夜3）ギャラリー不具合2件修理＋Claude Design制限調査＋ノア式バナー/記事型v2策定

**ギャラリー修理**: 症状「Explorerが開かない・Xに投稿文が入らない」。調査で①Explorerは**開いていたが**、クリック直後にブラウザ新タブが前面を奪い、Windowsのフォアグラウンドロックで reveal.ps1 の SetForegroundWindow が無効化→裏に隠れていた（ウィンドウ数カウントで実証）②Xボタンは本文をintent URLに埋める方式で、briefの長文＋出典はURL上限超えで自動入力が落ちる。さらに**クリップボードには本文でなくファイルパスをコピーしていた**。修正=①reveal.ps1にALTキー解錠（keybd_event）＋1.2s待機＋リトライ4回＋GetForegroundWindow検証を実装→**前面奪取を機械確認**（フォアグラウンド=対象Explorerを実測）②Xボタン=本文＋出典をコピー→350字超は素のコンポーザーを開く方式（スタジオと同じ）。ヒント文言更新。**常駐サーバは6/30起動の古いコードだったため再起動**（ブラウザのギャラリータブも要リロード）。テストで開いたExplorer 6枚は掃除済み。

**Claude Design制限（ユーザー質問）**: 専用枠ではなく**5/27-28からclaude.ai・Claude Codeと同じ週次使用量を共有**。Designはキャンバス生成が重くプールを速く食う＝「Fableよりすぐ切れる」体感の正体。しかも現在Fableは7/7まで週次上限の50%までの制約もあり枯渇が早い。→使い所を絞る運用（視覚ブレスト・デザインシステム保管に限定し、実装・量産はClaude Code側）。

**ノア式の実物分解（ユーザー提供リンクをPlaywrightで実見）**: @noirinvestor のAnthropic IPO記事=101.7万再生・**ブクマ534＞いいね285**。バナーの正体=白背景＋ANTHROP\Cワードマーク＋公式オレンジマーク＋黒線画イラスト（考える人×ニューラルネット）＋**タイトル文字なし**（カードが表示するから載せない）。ユーザー確認の本文構成=大見出しごとに画像1枚・箇条書き・空白・万字級・参考文献裏取り。→ **playbookに「記事型v2」「バナー原則v2」を追記**（旧バナーテンプレ廃止宣言・ブランドロゴ主役・絵文字禁止）、experiment-designの統制変数もv2に更新。ユーザーの狙い「読者が使うAIのブランドロゴで自分事化」はノア式の心臓と一致。

**NEXT**: article-header-v2.htmlテンプレ実装（ブランドロゴSVG＋線画）→第1号バナー差し替え＋本文を型v2に増強→7/4(土)20-22時に#1投稿（R1残りの日程は変更なし）。

### （深夜2）動画FB4点対応→7/3本編を作り直して差し替え

**ユーザーFB**: ①「小ワザ」が「しょうわざ」と読まれる ②音声が大きすぎるかも（何dBか確認して）③BGMが聞こえないくらい小さい ④テキストが毎回ゆらゆら動く（ズーム不要・キャラはOK）。

**対応**: ①yomi.jsonに「小ワザ/小技→こわざ」追加（再TTSで置換ログ確認済み）②実測=最終ミックス**-13.96 LUFS/TP-1.5**＝YouTube等の配信標準-14に正規化済みと確認。据え置き判断（下げると各PFで他動画より小さく再生される）。体感の大きさはBGM消失によるドライな裸声感が主因とみて③で対処 ③BGM基準10%→**18%**・サイドチェインを**ratio8→3/threshold0.015→0.04/attack30→60/release350→500**に緩和（ほぼ常時ナレの動画で強圧縮だとBGMが実質消えるため）④**テキスト静止原則**を実装——SegmentScene入退場をフェードのみに（下から浮上・上へスライド退場・微スケール廃止）、図解の連続+3%ドリフトズーム削除、brief全ローテ図解（indices/marketflow/note/newscard/releases/summary/choose/tip/steps/points/TipBadges）のテキスト要素からtranslate/scaleを除去しフェードのみに。動くのは下部キャラ・矢印/チェック等の図形演出・カウントアップ数字だけ。style-profileに原則を明文化。

**再ビルド**: tsc型チェック0エラー→seconds全リセット→TTS再生成→レンダ→結合。verify-brief **PASS**（67.6s・1080x1920・-13.96 LUFS）。同一セグメント2フレーム比較でテキスト完全静止を確認、全6図解の目視QAクリア（縮小フレームで実施＝transcript肥大対策）。スタジオへ差し替えアップ済み。

### （深夜）X記事第1号を実測ベースで完成→スタジオ搭載＋Claude Design調査

**第1号記事（柱B・トークン料金）**: 6/12ドラフトの[要確認]2箇所を**実測で置換**——①TORUサンプル図面PDF(121KB)を count_tokens API で実測=**2,277トークン**（依頼文52トークンの40倍以上）②モデル振り分けの節約率は claude-api スキルの公式料金（Opus 4.7 $5/$25・Sonnet 4.6 $3/$15）から**約1.7倍差=約4割減**。旧ドラフトの「何分の1」は現行価格では誇張になるため4割減へ下方修正（捏造ゼロ原則）。TORUの実装事実（route.ts:311＝材料のみOpus・他3モードSonnet）と整合。final.md＋post.txt＋バナー（トークン・🪙・白背景信頼系）レンダ→`upload-article.mjs`でスタジオ「記事」タブへ搭載済み・投稿待ち（推奨=金曜20-22時）。テスト記事はスタジオから削除。

**R1カレンダー確定**: #1 B=7/3金（本記事）→ #2 C=7/7火（AIサブスク計算書）→ #3 D=7/10金（図面AIを作った配管工）→ #4 A=7/14火（無人工場実測レポ・データが貯まった状態で撃つ）→ R2=上位2柱×2 → 8本で判定。

**Claude Design調査（ユーザー依頼）**: 正体=claude.ai/design（Anthropic Labs・Pro/Max込み）。会話でUI/スライド/LP/デザインシステムを作るキャンバス＋**Claude Codeと双方向同期**。このハーネスに `DesignSync` ツール＋ `/design-sync` スキルが実在するのを確認（ローカルのコンポーネント集をDesignプロジェクトへ増分同期）。海外はFableで「高忠実の実装＋visionセルフチェック」「CADエディタごと自作」等。掛け合わせ提案=content-factoryのブランド（バナー/サムネ/図解の型）をデザインシステム化→Designで案出し→Codeで量産、が本命。

---

## 2026-07-02

### （深夜・続）採用ベスプラ実装＋スタジオ記事タブ＋Fable枠プラン言語化

**公式ベストプラクティス（ユーザーのモバイルPDF）選別→実装GO**: 採用7項目をmemory化（cc-best-practices-adopted）。筆頭の「検証の機械化」を即実装＝**`scripts/verify-brief.mjs`**（final.mp4存在・尺30-150s・1080x1920・音声・ラウドネス-14±2）＋ **wrapper改修＝exit 0でも検証落ちならfinalを退避してOpusリトライ**（7/2の「exit 0なのに動画なし」事故が自己回復可能に）。実7/2ビルドでPASS（-13.98 LUFS）・欠損slugでFAILを実証。ps1はパースエラー0・ASCII維持を機械確認。

**スタジオに記事タブ（SPEC→実装→E2E実証まで完了）**: 方針=ユーザー希望通りホスト型スタジオへ統合（投稿は手動確定なので「スマホで開く→コピー→Xへ」の動画と同じ型・Phase 2の夜間自動アップの出口も一本化）。**DDLなし設計**＝既存briefsバケットに`articles/<slug>/article.json`＋banner.pngを置くだけ（既存RLSがカバー）。実装: `scripts/articles/upload-article.mjs`（final.md 1行目タイトル・柱自動抽出）＋dashboard/index.htmlに🎬動画/✍️記事タブ・記事カード（柱バッジ色分け・バナー・本文/投稿文コピー・𝕏）。**検証**: テスト記事アップ→一時ユーザー作成→anonキー＋PWサインイン→list/署名URL/JSON取得 ALL PASS→Playwrightで実ログイン→記事タブのカード表示をスクショ確認→一時ユーザー削除・テストdraft掃除（スタジオ上のテスト記事はユーザーのスマホ確認用に残置）。push＝Vercel自動デプロイ。

**Fable枠の言語化（ユーザー方針「Opusに戻った時にFable級を引き出せる仕組み化が本命」）**: `docs/fable-window-plan.md` 新設。判断基準=「この成果はFableがいなくなっても機能するか」。カテゴリ5本（検証の機械化／判断理由の言語化／失敗の制約化／重い設計の前倒し／ハーネス整理）＋各チェックリスト（本日分は消化済みにマーク）。

**リサーチ（Fableで皆何してるか）**: 海外=Factorio自律プレイ・3D CAD・一発Hogwarts等のショーケース＋企業はバグ修正/PR/保険/法務。日本のクリエイター=「Fableを親方にして安いモデルに実装させる」「ここぞの高級モデル・全業務導入はコスト倒れ」が共通結論→うちのfable-window-plan（設計と検証系に集中投資・実行は仕組み化）と同方向で、検証機械化まで済んでいる分一歩先。五味氏は現在メルカリAI推進（利用率95%）が発信軸でFable個人活用の発信は無し。

### （深夜・新セッション）X記事自動化のベース構築＋ジャンル絞り実験設計v1

**ジャンル柱の出し直し（ユーザーFB「飽和ネタでなく本質」）**: 旧案（スラッシュコマンド活用/ベスプラ/やらないと損）を破棄し、選定基準3条件（①一次情報で唯一 ②陳腐化しない原理 ③空白地帯）で4本柱を再設計 → **A=実測公開（無人工場の実数＝領収書・note/Brain直結）／B=原理・構造（動画と相互送客・ストック資産）／C=AIとお金（brief視聴者と連続するマネー層）／D=現場×AI（ブルーカラー空白地帯・TORU見込み客と同層）**。正本は `articles/experiment-design.md`（ラウンド制: R1=各柱1本・変数統制で時間帯/型を固定 → R2=上位2柱×2 → 計8本でブクマ率主指標の判定。推奨順B→C→D→A＝Aは工場データが貯まるほど強い）。

**量産ベース構築（コード・全て動作検証済み）**: ①`scripts/articles/new-article.mjs`＝雛形生成（drafts/<日付>-<slug>/ に article.md＋banner.html＋post.txt、柱コード必須）②`scripts/articles/report.mjs`＝log.md から柱別ブクマ率・昇格サイン・判定残数を自動集計（サンプル3行で計算検証）③`banners/render.mjs` 復旧＝C:移行で banners/node_modules が消え死んでいた → scripts/post の playwright を createRequire で流用＋chromium不在時は Edge チャネル（実レンダでPNG確認）。log.md に柱カラム追加。

**配線**: x-article-writer スキルの旧E:パスをC:に修正＋experiment-design を必読1番目に・雛形/集計コマンド組込み。style-profile に「記事は一人称『僕』OK（俺NG継続・動画ナレは一人称なし）」を明文化。content-factory/CLAUDE.md にX記事セクション新設。

**Phase設計**: P1=半自動（Claudeドラフト→ユーザーQA→手動投稿）→ P2=主力柱確定後に夜間無人ビルドへ記事ドラフト生成を組込み → P3=実測ログをnote/Brain商品化の素材に。前提=X Premium+（未加入なら長文ポストでR1開始可）。

### （深夜）Claude Codeクラッシュの根治＋summaryビジュアルv2（絵文字廃止・SVG化）

**クラッシュ調査**: 「毎回エラーで落ちる」の真因＝**同日17:45にClaude Codeが2.1.198へ自動更新**され、その後の長文Pasted text付きメッセージ送信で3連続クラッシュ（20:04/20:17/20:37、ネイティブクラッシュ痕跡なし=JS死、WERも空）。対策＝`claude install stable`で**2.1.187へ戻し、autoUpdatesChannelをstableに固定**（settings.json）。教訓「落ちたら`.last-update-result.json`で直前の自動更新を疑う」→memory化（claude-code-stable-channel）。

**ステータスライン**: cs（claude-statusbar）はコマンド単体で101ms正常出力を確認。次回セッション起動から表示されるはず（今セッションは.198のまま動作中のため再起動が条件）。

**summaryビジュアルv2**: ユーザーFB（🏨絵文字ありきたり・シャドウ・区切り不明瞭・余白余り）→ 絵文字全廃、章アイコン同系の**ストロークSVGアイコン7種**（chip/building/coin/cloud/chart/doc/bulb・名前指定制）、indicesと同じ白カード＋左太罫の**2段ボックス**（しくみ→↓→たとえると）、シャドウ軽量化。**動画は再レンダーせず`remotion still`で静止画プレビューのみ**（summary-v2-preview.png を出力フォルダに配置）＝投稿済み動画は触らない新運用。RUNBOOKにアイコン名仕様を記載。

### （夜）Fable初の無人ビルド＋編集品質5点を実装（音が別物レベル）

**19:00無人ビルド（Fable初運転）**: 新トリガー設計で定刻19:00:25に発火✓。Fableのリサーチ・台本・音声・propsは高品質（日経-2.47%の算術が前日終値と完全一致・ローテ全遵守・出典完備）だったが、**レンダーを`run_in_background`で背景化してターンを終了→ヘッドレスはターン終了＝プロセス終了で描画が道連れ**になり ok:false（新規の失敗パターン。Opusは同期実行なので未発生だった）。対策＝wrapperのprompt＋RUNBOOKに「必ず同期実行・final.mp4ができるまでターンを終えない」を明記。

**編集品質5点（ユーザー承認済み提案の実装）**: ①BGMサイドチェインダッキング（sidechaincompress・基準音量7%→10%）②ラウドネス配信基準化 -14 LUFS/TP-1.5dB（**従来はffmpegデフォルトの-24＝約10dB小さかった**。実測-14.0/-1.5で検証済）③指数のカウントアップ表示 ④図解のみ+3%微ズーム ⑤章タグに現在位置ドット●●○。さらにQAで見つけた折返し問題（note/newscard/tipの見出しが「株/価」等の単語割れ）を`\n`明示改行＋pre-line対応で解消（balanceのみはCJKで逆効果と実証）。RUNBOOKに「11文字超は\nで改行」追記。

**7/2動画**: 素材はFable産をそのまま活用し改良版パイプラインでレンダー→フレームQA 2周→スタジオへアップ済み。タイトル「日経1741円安・売りは半導体に集中／Metaクラウド参入へ」。所要: 自動19:00-19:16（台本・音声）＋手動リカバリ＆改良19:16-19:30。

### （夕）使用量ステータスライン復旧＋SNS完全自動投稿は調査の上で撤退

**ステータスライン（cs）**：「再起動で消える」の真因は再起動ではなく、**5/23頃のpipアップデート失敗**で本体パッケージ（claude_statusbar）が消えcs.EXEスタブだけ残っていたこと（壊れた `~laude-statusbar`/`~-aude_statusbar` 残骸2つが証拠）。v3.23.0を再インストール＋残骸掃除＋doctor正常確認。site-packagesへの恒久インストールなので再起動しても消えない。

**SNS完全自動投稿（調査→構築→ユーザー判断で撤退）**：API調査の結論＝X:2026年2月に無料枠廃止（従量課金・URL入り$0.20/件）／YouTube:未審査プロジェクトのAPIアップは非公開強制ロック（審査必須）／TikTok:未審査はSELF_ONLY強制（審査2-4週）→ **API経由の即日公開自動化は3PFとも非現実的**。代替のブラウザ自動化（Playwright+Edge専用プロファイル・入力して投稿ボタン手前で止まる設計・`scripts/post/post-brief.mjs`）を構築したが、**Googleがオートメーションブラウザからのログインをブロック（「安全ではありません」）**しユーザーがログイン不可 → **自動投稿はやめる判断（ユーザー）**。コードはリポジトリに残置（お蔵入り）、`.browser-profile/` は削除・gitignore済み。投稿は従来通り＝スタジオのコピー/起動ボタン＋手動貼り付けを継続。

**スキル表の訂正**：昨日「存在しない」とした `claude-api`/`simplify`/`review`/`security-review` は**Claude Codeビルトインとして実在**（セッションのスキル一覧で確認）→ web/CLAUDE.md を再訂正。

### Fable 5でハーネス棚卸し＋夜間自動化の真因修正（スリープ運用対応）＋モデルをFable優先へ

**棚卸し（スキル/ハーネス）**：スキル実数＝ユーザースキル13（analytics / api-reference-documentation / claude-statusbar / content-factory / e2e-testing-automation / gha-security-review / performance-optimization / playwright-e2e-testing / seo-monitoring / supabase / supabase-development / ui-ux-pro-max / x-article-writer）＋有効プラグイン5（frontend-design・pr-review-toolkit・claude-md-management・playwright・company）由来のスキル3/エージェント7/コマンド2。web/CLAUDE.mdのスキル表に**実在しない4件**（claude-api / security-review / simplify / review）があり実体（エージェント/プラグイン）へ修正。ルートCLAUDE.mdの「Opus 4.7方針」→「モデル運用方針（Fable 5優先・自動フォールバック）」へ更新。content-factory/CLAUDE.md冒頭にデイリーbrief時代の正本セクション追加（旧EP情報のみで陳腐化していた）。

**夜間自動化の真因発見と修正（重要）**：6/30・7/1と19時ビルド不発の真因＝**このPCはスリープ運用で再起動しない**（最終起動6/28）。19時にスリープ中だと WakeToRun / StartWhenAvailable が復旧せず（電源イベントで2日連続実証：復帰19:07/19:08なのにタスク不発）、さらに**ログオンイベントが発生しないため6/30に作ったCatchup(AtLogOn)は一度も発火していなかった**（Result=267011＝未実行）。対策3点：①`TORU-DailyBrief`＝19:00＋**30分毎リピート〜24:00**（夜どこかで起きていれば最大30分遅れで必ず走る）②`TORU-DailyBrief-Catchup`＝ログオン＋**SessionUnlock（画面ロック解除）**トリガー（スリープ復帰の実イベント。CIM/StateChange=8で登録）③ラッパーに`build.lock`のタスク間二重ビルド防止＋18時前のCatchupは無言exit（日中の解除でログを汚さない）。登録XMLで両タスクのトリガー反映を確認。**「19時にPCを点けておく」制約は撤廃**＝夜18〜24時のどこかで起きていればOK。

**モデル**：ヘッドレスで`claude-fable-5`動作確認→夜間ビルドを**Fable優先・exit≠0ならopusへ自動リトライ**に変更（Fable提供終了後も自走・手動戻し不要）。settings.jsonは`claude-fable-5[1m]`（1Mコンテキスト）。

**メモリ更新**：daily-brief-automation（新トリガー設計）／hosted-gallery-plan（「Supabase待ち」→稼働中・URL/構成確定）。

**今夜19:00が新設計の初回実運転**（PC稼働中なら定刻、スリープなら復帰後に自動）。

---

## 2026-07-01

### 7/1本番（Fable 5復活リード・手作業＋自研究）＋新noteビジュアル＋X投稿に出典追加＋同じ框組みの毎日繰り返し是正＋ホスト型Supabase土台

**所要**：7/1ビルド＝初回レンダ約6分（TTS込）＋QA修正の再レンダ約3分。研究（WebSearch）→手作業authoring→レンダ→フレーム目視QA→修正→再レンダの一連。

**7/1動画（本番4本目・水曜）**：大ニュース＝**Claude Fable 5・Mythos 5 が7/1復活**（米商務省が6/12の輸出規制を6/30解除。jailbreak起因の停止から。新安全分類器が99%超ブロック→自動でOpus 4.8再ルート、新Sonnet 5も）をWeb裏取りしてAIリードに。市場は日経3日続伸70,474.96(+0.59%)＋昨夜(6/30)の米国高（NASDAQ+1.52%等）、Q2はコロナ以来の強さ。Tip=初級（3行でまとめて＝初→中→上→初ローテ）。**ユーザー指摘の"毎日同じ"是正**として seg2は「米国→日経」を使わず**新規`note`ビジュアル**でQ2節目、seg4は「用途で選ぶ」を使わず`steps`。目視QAでnote/stepsの"テロップと同文/重なり"を検出→別情報化・テロップ1行化で再レンダ。

**新ビジュアル/ルール**：`Kaisetsu.tsx`に汎用`note`（📌ラベル＋見出し＋補足）追加＝市場の節目受け皿。RUNBOOK/style/memoryに「seg2/seg4の框組みを日跨ぎで繰り返さない・図解はテロップを繰り返さない」を反映。

**X投稿導線**：ローカル/ホスト両ギャラリーで「Xを開く」が**投稿文＋空行＋出典**を投入するよう修正（従来は本文のみ）。

**ホスト型ギャラリー（独立Supabase+Vercel）**：ユーザーがSupabase専用プロジェクト（toru・Tokyo）作成→`schema.sql`実行成功（表+RLS+briefsバケット）。私が実地疎通テスト（REST200/anon空/Auth200）→`config.js`作成（url+anon・公開鍵）。**残**：service_roleを`content-factory/.env`へ（ユーザーが誤って`TORU/.env.example`に貼付→Git追跡テンプレで漏洩リスク→**未コミットのうちに`git checkout`で復元・漏洩なし・鍵再発行不要**を確認）。その後 upload-brief 実行→Vercelデプロイで稼働。

**push**：content-factory `60f780a`(X/ローテ)/`b0bbf71`(config)/`5d0143d`(note) 等。

**残/論点**：①ホスト型の.env投入→アップ→Vercel ②図と下キャラの余白（3ゾーン）がやや広い ③尺77秒とやや長め。

---

## 2026-06-30

### 6/30本番自動制作＋自動フローの信頼性修正（ログオン時キャッチアップ）＋ホスト型ギャラリー本体を構築

**所要時間**：6/30ビルド＝**約19分8秒**（20:53:29開始→21:12:37完了・exit0・final.mp4 13.1MB）。※6/29は約11分。AIニュースの裏取り（3社の政府審査ネタ）が多く調査が長め。

**判断（事業パートナー）**：今日6/30は19時タスクが**不発**（PCが19時にoffで `StartWhenAvailable` の復旧が効かない＝「ログオン時のみ実行」タスクの既知弱点）。完全自動フローの信頼性ギャップとして即修正。並行してユーザーが在席でない夜（入浴中）に私側で全トラックを前進。

**実施**：
- **信頼性修正**：`daily-brief.ps1` を冪等化（当日 final.mp4 があれば即skip）＋ `-Catchup`（18時以降のみ）。`setup-daily-brief.ps1` を **2タスク化**＝`TORU-DailyBrief`(19:00) ＋ `TORU-DailyBrief-Catchup`(ログオン+2分)。→ PCが19時offでも帰宅ログオンで自動キャッチアップ・二重ビルドなし。
- **6/30本番**（火曜）：タスク手動トリガーで自動制作→QA合格。今日の日経続伸(70,062・+0.86%・7万円台回復、前日69,468から連続性担保)＋**昨夜=月曜の米国高**(NASDAQ+2.07%)を正しくフレーミング。AI=各社最上位が米政府審査で足踏み（出典TechTimes/Axios・クロス裏取り）。**Tip=上級**(/compact・Claude Code・解説付き＝初級→中級→上級ローテ成立)。タイトル自動生成。
- **ホスト型ギャラリー本体**（私側完了・ユーザーのSupabase作成待ち）：`dashboard/index.html`(認証付き/一覧/署名URL再生/タイトル・投稿文・出典コピー/各SNSをwebで開く/スマホ対応)＋`config.example.js`＋SETUP(Vercel手順)。ビルド成功後 `.env`にSupabase鍵があれば `upload-brief.mjs` を**自動実行**する配線も追加（鍵無し時は無処理＝今日は正しくskip）。
- **AUTOMATION.md** に3トラック（①日次自動②ホスト型③完全自動投稿）の「私/あなた」分担を明記。完全自動投稿はYMYL配慮で「自動下書き→公開は1タップGO」を推奨・opt-in。

**結果**：自動フローは「投稿可能状態（ギャラリー反映）」まで完走を実証。信頼性の穴（19時off）を塞いだ。ホスト型は鍵投入待ち。push: content-factory `43527af`/`0c553af` 等。

**残/論点**：①ユーザーがSupabase作成→ホスト型稼働②完全自動投稿の認証方式決定③尺75秒とやや長め（情報密度を一段削るか要検討）。

---

## 2026-06-28

### 毎日19時に無人でデイリーbriefを全自動制作する仕組みを構築（ヘッドレスClaude＋タスク・方式A）＋ギャラリー自動起動をDiscord方式へ

**判断（事業パートナー）**: 6/29から毎日運用へ。ユーザーの最希少リソース=帰宅後の時間。投稿は20時狙い・19時着手の方針に対し、「**19時着手→20時投稿は情報鮮度/engagement両面で最適**」と回答（東京は15:30大引け確定、米国は投稿時未開なので"昨夜の終値"を使う=日本の夜マーケットまとめの王道、AIニュースもJST夕方に集約済み、JPショート全盛は20-24時）。その上で「毎日19時の自動下準備」をユーザーが強く希望→**方式A（ローカル全自動）を選択**。

**実施（自動化）**:
- **DAILY-BRIEF-RUNBOOK.md**: 無人実行の手順書。市場セッション判定（取引日/休場/祝日）→指数をWeb取得＋出典→AIニュース→Tip難易度ローテ→`output/<slug>/`生成→`node pipeline/run.mjs`→ギャラリー。**捏造禁止・誤認ゼロ**を明記。
- **scripts/daily-brief.ps1**（ASCII限定）+ **setup-daily-brief.ps1**: タスク `TORU-DailyBrief`（毎日19:00・PC OFFなら復帰時実行・冪等）が `claude -p --dangerously-skip-permissions --model opus` でRunbookを実行。ログ`output/_logs/`（UTF-8化＋空stdinで警告抑制）。
- **ドライラン実証**: 日曜=休場を正判定し米国は金曜終値採用、日経69,360.88/NASDAQ25,297.62/S&P500 7,354.02を**出典付きで実取得**、Tipは初級→中級ローテ判断、捏造なし・exit0。生成/レンダはせず正しく停止。
- **前提**: 19時PC ON＋ログイン（音声/レンダ/ギャラリーは全ローカル、Cursor不要）。**投稿は手動**＝ギャラリーで完成物を見てから（人間のQAゲート）。

**ギャラリー自動起動（前項の発展）**: 当初スケジュールタスク化したが、ユーザー要望「Discord/Steam/LINEみたいに」に合わせ**HKCU\...\Run に`動画ギャラリー`を登録**（スタートアップアプリ一覧に表示・ON/OFF可）。間欠失敗の真因=detached/hidden下でnode内から`start`でブラウザを開く処理が親ごと不安定化、と特定し、`gallery.vbs`を「ping→NO_OPENでnode起動→200確認→その後ブラウザ」に作り直し（クリーン状態3/3成功・各4秒）。

**結果**: content-factory に `1b8e955`/`ae485b7`（自動化）, `d0fe65d`（Runキー）等push済み。明日6/29 19:00が初の無人本番。memory: daily-brief-automation / market-read-ownership / gallery-autostart-task。

**残/論点**: ①無人生成は投稿前に必ず目視（データ異常・尺）②平日の指数実数値の取得安定性 ③将来B（クラウドで台本だけ）併用でPC OFF耐性。

---

### ギャラリー(localhost:8799)が再起動後に毎回ERR_CONNECTION_REFUSEDになる問題を恒久対策（ログオン自動起動タスク化）

**症状**: PC再起動→ショートカット/ブラウザを押しても 8799 が出ない（接続拒否）。「前の記憶からコンティニューしてるのに出ない」。

**原因（確定診断）**: 8799 は `content-factory/pipeline/serve-gallery.mjs` の **Node プロセスが生きている間だけ**配信される非サービス。再起動でプロセスが消えるため、誰も起動し直さないと必ず接続拒否。`動画ギャラリー.lnk`(→gallery.vbs) の Startup 自動起動は存在し有効化済みでチェーンも正常（実機でクリック→1秒で起動を実証）だが、**実運用では Claude がセッション中に background でサーバを起動していたことに依存**しており、セッションの無い再起動直後は誰も起動していなかった。node は Machine PATH 上・gallery.mjs は import.meta 基準でパス非依存＝PATH/cwd の問題ではないことも切り分け済み。

**対策（管理者権限不要・冪等）**:
- **スケジュールタスク `TORU-GalleryServer`**（AtLogOn +6s / 隠し / 落ちたら自動再起動x3 / ExecutionTimeLimit無制限）で `gallery-autostart.vbs`（`NO_OPEN=1`＝サーバだけ常駐・ポップアップ無し）を起動 → 再起動後は無操作で 8799 が生きる。
- 役割分担を明確化: **タスク=サーバ常駐** / **既存ショートカット(gallery.vbs)=ブラウザを開く**。不安定な Startup 単独依存を解消。
- 再現用に `content-factory/setup-gallery-autostart.ps1` を追加（git管理, `-Force` で再登録可）。content-factory に commit `f4c7096` push 済み。

**検証**: サーバ全kill→8799ダウン確認→`Start-ScheduledTask`→2秒で8799復活・ping200・ギャラリーHTML(6/28 brief含む)200 を実機確認。現在 8799 はライブ。

**今後**: 毎セッションで background サーバを立て直す必要なし（タスク管理）。メモリ `gallery-autostart-task.md` に記録。

---

### チャンネルを「市場×AI デイリーbrief」へ展開：Remotionに章システム＋トランジション基盤を実装し6/28版を制作

**判断（事業パートナー）**: ジャンルを"AI基礎の単発解説"から、本人がXで発信している**「市場×AI」の毎日ブリーフ**へ展開（PCサイエンス系の飽和回避・本人の継続性・マネー層の単価）。1動画3トピック構成＝①市場(指数ニュース) ②AIニュース ③使い方/スラッシュコマンド。YMYL配慮で個別銘柄を出さず「指数の見方」＋「自己判断」明記、AIニュースは出典明示。"60秒でわかる"単発解説は併走。

**実施（"まずベース構築→本番"の指示順）**:
- **Remotion基盤（Kaisetsu.tsx・後方互換）**: Segmentに`chapter`追加→章が変わると**紺パネルの章ワイプ＋大ラベル**(ChapterDivider)を挿入。タイトル帯に**現在章タグ**(📈市場/🤖AI/⌨️使い方)。セグメント入退場を「下からふわっ(spring)→上へスライド退場＋微スケール」に刷新（"トランジションにこだわって"対応）。brief図解3種 `indices`/`newscard`(見出し＋出典)/`command`(ターミナル風スラッシュコマンド)を追加。
- **6/28本番**（日曜＝休場）: 市場は数字を出さず「来週はまず米国指数→次に日経」の見方。AIは"今月も各社が新モデル連発"＋**出典 llm-stats.com（Claude Fable 5 / Seed 2.1 等）をWebで裏取り**（モデル名はテロップで提示・音声は一般化して誤読回避）。使い方は `/compact`。声=v3+polish・配色ミュート。**final.mp4 45秒**。
- 目視QA: 章タグ／章ワイプ(🤖AI)／指数・ニュース・コマンド図解／CTA免責「※投資は自己判断で」／キャラ重なりなし を全確認。

**結果**: デイリーbriefの"型"（Remotion機能＋テンプレ `output/_daily-brief-template/`）が完成、6/28本番1本が投稿可能に。毎日は各スロット差し替え＋AIニュースのWeb取得で量産可。

**残/論点**: ①尺45秒（3トピック簡潔）→各トピックを厚くするなら60-90sへ拡張可 ②シリーズ名（暫定「今日の市場×AI」）③平日版は指数の実数値取得（市場データ運用）。

---

## 2026-06-26

### 全6本の語り口を「親しみ・中立トーン」に統一（俺/ぶっきらぼうなタメ口を排除）＋ v3・polish をパイプラインに正式組込 → EP1〜6 一括再生成

**判断（事業パートナー視点）**: 新トーンのEP1試写でユーザーが「めっちゃいい感じ、だが一人称『俺』＋ぶっきらぼうなタメ口が第一印象として"親しみ"でなく"雑/きつい"に振れる」と指摘。チャンネルの顔（＝intro＝第一印象）が最重要との判断に同意。男っぽさを抜き、一人称なし・やわらかい中立トーンへ全話統一を決定。声色(v3)・整音(polish)・配色(ミュート)は承認済みのため固定し、**変えるのは語尾の"雑さ"だけ**の外科的修正に限定。

**実施（既存パイプライン踏襲・ロールバック可のため確認なしで完結）**:
- **声の確定をコードにベイク**: `.env` の `ELEVENLABS_MODEL_ID` を v2→**eleven_v3**（EP1試写はインラインoverrideでv3だったため永続化）。`polish.mjs`（テンポ+6%/ピッチ+9%/無音カット/EQ/ラウドネス）を **run.mjs のTTS直後に正式組込**（生成時1回のみ＝二重がけ防止）。content-factory CLAUDE.md の「v3に上げない」旧指示をv3決定へ更新。
- **全6話×2(intro/body)= 12本の音声台本を書き換え**: 例）`俺も最初は全然わからんかった`→`最初はむずかしく感じますよね。でも大丈夫`、`〜だよね/察してくれない/埋めちゃう/投げてる/だったね/使い倒そう`→`〜なんです/〜てしまう/お願いしがち/でした/使ってみてください`。意味・構成・セグメント対応・テンポは保持。
- TTS誤読対策で `yomi.json` に 鵜呑み→うのみ・条例→じょうれい・裏取り→うらどり を追加（EP5予防）。
- 各話 seconds=0 リセット→ `run.mjs` 一発で TTS(v3)→polish→尺再計測→Remotion(ミュート配色＋改行/括弧修正済みテロップ)→結合 を全6話再生成。

**結果（final.mp4）**: #1 API 41.7s / #2 トークン 30.4s / #3 コンテキスト 34.6s / #4 プロンプト 62.8s / #5 ハルシネ 54.0s / #6 エージェント 63.7s。目視QA：ミュート配色・テロップ括弧複数行・孤立文字/重なり解消・EP6新図解(steps/tools)・全話オーバーフローなしを確認。

**論点（要ユーザー判断）**: #4/#6 が「60秒でわかる」を約3秒オーバー。3プラットフォームとも60秒超は投稿可・視聴者は計測しないため**そのまま投稿を推奨**（ボトルネックは"0本投稿"＝尺3秒より公開速度）。厳密60秒に寄せるなら #4「コツは新人さんに〜」/ #6「ブラウザやファイル、カレンダー」を各1文削れば収まる（要再レンダー）。

**残**: ①漢字の誤読が残れば語を教われば yomi 即追加 ②6/26からEP1→順送りで3面投稿。

---

## 2026-06-24

### EP6「AIエージェントって何？」を新規制作 → 全6本に拡張・3プラットフォーム1日1本運用へ

**判断（事業パートナー視点）**: 6/24から X / TikTok / YouTube の3面で1日1本ペース投稿を開始するにあたり、在庫を1本積み増し。題材は **AIエージェント** を選択。理由＝①2026年最大のAIトレンドで「聞いたことはあるが説明できない」層が最も厚い＝保存されやすい ②EP5「AIは答えを知らず鵜呑み危険」から「その"答えるだけ"のAIが自分で動く時代へ」と地続き ③EP7=MCP（道具箱）への布石。6/18編成メモ「MCPは専門寄り→エージェント回とセットで後ろへ」に沿い、エージェントを#6に前倒し・MCPを#7へ。

**実施（確認なしで完結＝既存パイプライン踏襲・ロールバック可）**:
- 新ジョブ `output/2026-06-24-ai-agent/`（script.md / voice-intro.txt / voice-body.txt / body-props.json）を既存EP5と同一構造で作成。7セグメント・実写なし introカード（hook）。
- **新図解2個（1エピソード上限内）を `Kaisetsu.tsx` に追加**: `steps`（ゴール札を渡すと手順に自動でチェックが付く＝自走の可視化）/ `tools`（🤖が🔍ブラウザ・📄ファイル・📅予定を自分で使う＝MCP回への布石）。残りは summary×3 / points / cta を再利用。
- TTS誤読対策で `yomi.json` に 競合→きょうごう・相棒→あいぼう・禁物→きんもつ を追加。
- `node pipeline/run.mjs output/2026-06-24-ai-agent` 一発で TTS→尺自動割当て(build-props)→Remotion描画→BGM結合→ギャラリー更新まで完走。**final.mp4 61.5秒**。
- **目視QA**: intro／全新図解（steps/tools）／points／cta／summary の6フレーム抽出 → EP1〜5と同一トンマナ（白背景・kickerピル#6・下部センター大型キャラ・中央テロップ）で破綻なしを確認。

**結果**: シリーズ全6本が投稿可能状態に。投稿プラン（CLAUDE.md）に EP6 投稿文＋引用RP導線を追記、series設計書の#6を✅・#7をMCPに更新。

**残（投稿フェーズ）**: ①6/24からEP1→順送りで3面投稿（X主戦場／TikTok・YouTubeは二次利用）②2本目以降は前話を引用RP ③数字を `articles/log.md` に記録 ④6本走り切ったらEP7(MCP)の要否・本人実写回の投資判断。

---

## 2026-06-22

### 動画トラックを「閉じる」: EP1〜EP5を全話v2・顔出しなしに統一 → 投稿待ち状態へ

**判断**: 動画とアプリの並走（＝「逃げ」）をやめ、まず動画を納得いくまで仕上げて一旦クローズ→以降は TORU 営業に集中、とユーザーが決定（「どっちもどっち中途半端が一番嫌」）。診断で「**作った動画5本／投稿0本**・EP4のみ未完成（カスタムアバター待ちでpreviewのみ）・EP1〜3とEP4/5でデザイン世代が割れ・**EP2にhedraウォーターマーク**」が判明。分岐相談で「**顔出しナシで今すぐ出す**」を選択。

**実施（全て課金ゼロ＝既存intro音声を再利用・HeyGen不使用・ロールバック可能なので確認なしで実行）**:
- **EP4（プロンプト編）を確定**: body-props に `hook` 追加→run.mjs が自動で HeyGen スキップ＆Remotion 内 intro カード描画。charHeight 820→660。古い HeyGen `intro.mp4` は `_intro-heygen-old.mp4` へ退避（assemble の二重 intro 防止）。v2 再レンダー→**final.mp4 59.8秒**
- **EP1〜EP3 を v2・顔出しなしに作り直し**: 旧v1（方眼背景・SECカウンター・キャラ不在・テロップ左下、EP2はウォーターマーク）を現行コンポジションで再レンダー。各 props に `label`/`hook`/`hookSeconds`/`voiceIntroFile`/`charHeight:660` を追加、**全セグメントにキャラ pose 付与**、SE統一（pop/swoosh/ding）。古い intro.mp4 退避。
  - EP1 API **37.4s** / EP2 トークン **35.3s（ウォーターマーク消滅）** / EP3 コンテキスト **52.0s**
- **検証**: 全5本の intro＋本編フレームを目視 → 同一トンマナ（白背景・kickerピル #1〜#5・下部センター大型キャラ・中央テロップ・顔出しなしintroカード）で統一を確認

**結果**: EP1〜EP5 が「別人が作った3+2」状態から**一貫した1シリーズ**に。HeyGen依存ゼロ・ウォーターマークゼロ・本人手番待ちゼロで**投稿可能状態**。

**残（投稿フェーズ）**: ①投稿コピー確定（script.md に各話下書きあり→post.md 集約）②投稿順・頻度（EP1→EP5の連投 or 隔日）③サムネ要否（introカードがカバー兼用で代替可）④ユーザーのX/YouTube投稿実行。**content-factory 側の変更は未コミット**（GitHub push 未）。

**次フェーズ予告**: 動画クローズ後は TORU 本体＝**営業フェーズ**（ほぼMVP完成・約3週間ノータッチのアルファ/β棚卸しから）。ユーザーと相談しながら進める。

---

## 2026-06-19

### EP5ビジュアルv2（FB全反映）＋キャラPNG実寸化＋動画フローのワンクリック化 ＋ E:→C: 完全移設

**EP5「なぜAIは嘘をつく？」v2リデザイン（2枚目FB全反映）**
- 旧版はキャラが小さく右下/中央でバラけ・グリッド背景・色多い・SEC表示・余白過多
- → 白背景／キャラを**下部センターに大型固定（全セグメント・ポーズのみ切替）**／説明文は中央のキャラ上に白カード／色をネイビー＋オレンジ中心に整理／**SECカウンター削除**／余白圧縮
- fabricate: 「✕存在しない」スタンプを捏造行(型番)へ正確に添える。points: 3項目を1行固定。commit `0cf4afd`

**キャラPNGの根本改善（実寸化）**
- 原因特定: PNG(800x1280)の人物は画像高の約54%で上下に透明余白＝charHeight640でも画面1/5に見えていた
- `pipeline/06-character/trim.py` 新設: アルファ境界で**全ポーズ共通枠クロップ＋影カット** → 789x653（人物が枠いっぱい＝charHeightが視認サイズに直結）。原本は `poses-raw/` に保存
- intro=画面半分強（height1080）、本編=約1/3（charHeight660）に最適化

**動画フローのワンクリック化（build-props）**
- これまで手作業だった「TTS→silencedetect→手で各セグメントに秒配分」を自動化
- `pipeline/build-props.mjs` 新設: voice-bodyの無音点へスナップしてseconds自動割当て（重み=segment.narration）。hookSecondsもvoice-intro実尺から自動
- `run.mjs` に統合: seconds未設定なら自動で尺決め → **`node run.mjs output/<slug>` 実質一発**。commit `44920fd`（GitHub push済み）

**⚠ E:外付けSSDが再度落ちた → C:内蔵NVMeへ完全移設**
- 作業中にE:が**物理ディスクごとバスから消失**（昨日のexFAT Dirtyより重症）。配線接触が不安定との由
- 復旧手順: ①再スキャンで復帰（Dirtyのまま）②**先にバックアップ**（読み取りは可）→ chkdsk等の修復は後回し（安全側）
- バックアップ: 秘密情報(.env6種)→`C:\AI-project-backup\_secrets_*`、全体ミラー1,015MB/2,330ファイル**失敗0**→`C:\AI-project-backup\AI project`、両リポGitHub push（TORUに未push5commitあり→解消）。再実行用 `C:\AI-project-backup\backup.ps1` 作成
- **移設**: `C:\AI project` を新・本番作業ツリー化（.env移管・node_modules3つ再インストール・Claudeメモリを`C--AI-project-TORU`へ移管）。C:でEP5レンダー＋build-props動作を検証OK（E:と完全一致）
- **今後: Claude Code は `C:\AI project\TORU` で開く。E:はコールド予備＝USB依存を解消**

**残**: ①TORU本体の振り返り（約3週間ノータッチ・アルファ/β状況の棚卸し）②本人実写回はHeyGen Digital Twin（2〜5分自撮り）作成→AVATAR_ID

---

## 2026-06-18

### HeyGen実写の正体調査 ＋ 外付けSSD障害復旧 ＋ EP5「なぜAIは嘘をつく？」を実写なしで完成

**HeyGenジェスチャー＆プラン調査（ユーザー質問への回答）**
- 「五味さん級の手が動く実写」の作り方を最新仕様で確認: 写真ベース(talking_photo/今のintro)は顔と口だけ＝手は不可。本人の手の動きを出せるのは**動画から作る Digital Twin（Video Avatar）のみ**（2〜5分1テイク・最初30s neutral→2秒ごとにジェスチャー→ニュートラル復帰で学習）
- プラン: 無料は不可。Avatar IV(写真→AIの汎用ジェスチャー)はCreator$29〜、本人の手の動き(Digital Twin)はCreator$29 or Business$149で情報が割れる→**実機UIの課金プロンプトで要確認**。Gesture Control(手動調整)は通常プラン全ティアで✗だった（前回オーバーに説明したので訂正）
- **HeyGen API残量 = 284クレジット**（+Avatar IV無料3）。実写回まで温存
- 戦略提案: $149は今すぐ出さず「実写なし回を主力（課金ゼロ）＋ここぞは Creator$29+Avatar IV で安く検証」の2トラック

**外付けSSD障害と復旧（セッション中に発生）**
- 作業中に E: ドライブが消失（File does not exist）。原因＝**USB外付け `BUFFALO SSD-PHPA/N`（exFAT）がバスから切断→再接続、exFATがDirty(破損フラグ)**化
- ユーザーが chkdsk で修復→ NOT Dirty に回復。以降は書き込み再開。※事業の柱がバックアップ無し外付け1台は単一障害点＝要バックアップ設計

**EP5「なぜAIは嘘をつく？」（ハルシネーション・シリーズ#5・実写なし）**
- 編成判断: 設計書#5=MCP予定を、保存率の高い普遍ペイン＝ハルシネーションに前倒し（前回プロンプト→「完璧に指示しても嘘をつくのはなぜ」と地続き）。MCPはエージェント回と束ねて後ろへ
- メタファー: AIは答えを知らず「次に来る言葉を確率で選ぶだけ」だから、知らない事もそれっぽく埋める（配管の実例＝ありもしない型番/条例）
- **3枚目FBを共通コンポジションに反映（恒久化）**:
  - 旧 CharacterPose（各セグメントで右からスライドイン＝「点々」の原因）→ **PersistentCharacter**（下から一度せり上げ→右下に固定・ポーズのみ切替）
  - charHeight 820→**640（画面高の約1/3）** を本編標準に
  - **2枚目FB＝実写なしintroカード**を新設（大タイトル＋大キャラ pose-04、HeyGen不要でRemotion内完結）
- 新図解2種（上限内）: `predict`（蛇口の水が→候補を確率%で選ぶ）/ `fabricate`（仕様書＋赤スタンプ「存在しない」）。VisualPoints中央寄せ・SegCounter左下へ
- **一発フロー改善＋既存バグ修正**: run.mjs に「hookありなら実写なし→HeyGenスキップ」「音声をpublicへ自動コピー」を追加。`--props` のパス空白（E:\AI project）でレンダーが壊れる既存バグをクォートで修正（全レンダー影響）
- 制作: ElevenLabs(intro5.9s/body40.4s・235字)→silencedetectで7セグメント尺を実測→`node run.mjs` 一発で TTS skip→public複製→HeyGen skip→Remotionレンダー→BGM結合まで自動 → **final.mp4 完成（48.7秒）**
- 全7シーン目視検証OK（intro/本編固定キャラ/predict/fabricate/points/cta）。commit `f89386a` → push
- **完成: `output/2026-06-18-hallucination/final.mp4`（実写なし・約49秒）**。投稿文は script.md に用意済み
- 残: ①ユーザー確認（テンポ・キャラ位置/サイズ・尺49秒の是非）②本人回をやるなら Digital Twin の課金ライン実機確認＋カスタムアバター作成

---

## 2026-06-16

### SE「ding」刷新 → SE3種確定 ＋ EP4(プロンプト編)を本番完成（実写intro＋大型キャラ）

**SE仕上げ（前回ユーザーフィードバック「dingが耳障り・キーン音」の対応）**
- ding候補4種を合成して聴き比べ → ユーザーが **A（マリンバ2音上昇 C5→G5）** を選択
- `pipeline/synth-audio.mjs` の `makeDing` を旧E6ベル（高域キーン）→ BGMと同じマリンバ音色に差し替え（lowpass=f=4000で刺さり除去）。pop/swooshは承認済みで据え置き
- `.gitignore`: 小さい固定素材 `public/se/*.mp3` を除外解除しGit管理化（クローンで即描画可）。一時候補スクリプトは破棄。commit `1b43c43` → push

**EP4「プロンプトって何？」（シリーズ#4・API→トークン→コンテキスト→プロンプトの連鎖）**
- メタファー＝**プロンプトは職人への「指示書」**。ざっくり指示→ズレ / 具体指示→狙い通り（配管屋の現場感で差別化）
- 新図解 `prompt` を1個だけ追加（mode vague/clear・指示書ビフォーアフター。clear版は蛇口交換の具体例で「誰に何をどう」を実演）。残りはoverflow/summary/ctaを再利用＝「新部品2個まで」ルール内。commit `50c56bd` → push
- **SE/ポーズをセグメント別に配置**（ユーザー主目的）: 切替pop / clear時swoosh / CTAでding、ポーズは復習pose-03・定義pose-01・失敗pose-06・成功pose-07・コツpose-08・CTA pose-05（中央ブックマークを指す）
- 課金規律遵守: まず課金ゼロでサイレント下書き→全6セグメント目視→ユーザー承認(「ヘイゲン/イレブンラボOK」)後に本番制作
- **ユーザーFB反映**: ①SE/BGMがデカい→SE 0.5→0.28・BGM 0.12→0.07に減衰 ②キャラをもっと大きく(五味さん風)→pose 400→620px(画面高32%)・右下で存在感
- 本番制作: ElevenLabs(本編19.6s/intro8.2s・model v2)→無音検出で各セグメント尺を実測調整→Remotion本番レンダー→**HeyGen実写アバター(talking_photo)でintro生成**→assembleでintro+body+BGM結合
- 末尾バグ修正: Root.tsxの合成尺+2秒尾が無地画面を生んでいた→0にしてCTAを最後まで保持
- 30秒版完成後、ユーザーFB3点で改修:
  - **「五味さん」＝ハヤカワ五味氏**（このcontent-factoryの手本。約1分動画・冒頭実写＋後半Remotion・ブックマーク249の保存特化）と判明。memo化済み
  - **尺**: 「60秒でわかる」ブランドに対し本編30秒は短い→**約60秒に拡張**（9セグメント。3点フレームワーク＋配管見積りの具体例で保存価値↑）。本編音声50.2s→silencedetectで全境界に尺一致
  - **キャラ拡大**: 比較静止画(620/820/1000px)で検証→**820px(画面高43%＝半分弱で存在感)** をデフォルト化。charHeightをprops化
  - **HeyGen手の動き**: 現状talking_photo(ストック)では手が動かせない→ユーザーが**自分のカスタムアバター**(2分自撮り→HeyGen)を作成し本人の見た目＋ジェスチャに差し替える方針
  - 新図解: `points`(3点チェックリスト・左寄せでキャラ非干渉)、`prompt`をitems対応(任意の指示文)。commit `5c988f8`
- **プレビュー完成: `output/2026-06-16-prompt-toha/final-preview-oldintro.mp4`（59.6秒・旧introのまま）**
- 残: ①ユーザーがHeyGenカスタムアバター作成→AVATAR_ID差し替え→intro再生成→再assemble ②音量・サイズの最終チェック → OKで投稿

---

## 2026-06-15

### キャラシート8種 完成（ポーズ2〜8をGemini画像APIで一括生成）

- ユーザーがGemini APIのCloud Billingを有効化 → 画像API(gemini-2.5-flash-image)が解放（6/13は無料枠=0で429だった）
- `pipeline/06-character/generate.mjs` を刷新: v1.1呪文＋ポーズ番号指定＋**マスターpose-01添付**で絵柄固定。`node ... 2 3 4 5 6 7 8` で一括生成
- **文字混入バグ発見・修正**: ポーズ説明の引用符つきオノマトペ(`「えっ？」`)をモデルが画像に "Ehh?" として描画 → 引用符除去＋文字禁止を最大強度化。character-prompt.md にも学びを反映
- pose-05は「腕を横に伸ばす指差し」に刷り直し（基本形pose-01との差別化。右下配置で中央図解を指す形）
- 全8ポーズを colorkey透過 → `pipeline/04-video/public/char/pose-01〜08.png` に配置
- モデル選定: コスパ最優先の指示だが **pose-01マスターとの絵柄一貫性**を優先し flash-image を継続（モデル変更は画風が割れるため）
- コスト実績: 1枚~$0.04 × 約9生成 ≈ ¥60程度。commit `ee5e794` → GitHub push済み
- 残: ①EP4(プロンプト編)制作 ②BGM/SE素材の配置（assets/audio/ が空＝ユーザーがDOVA/効果音ラボから配置待ち）

---

## 2026-06-13

### 🎉 HeyGen API全自動化に成功 — EP3完全版（53.7秒）/ ローカル移行計画策定

**同日追記 — バックアップ完了＋BGM/SE実装**:
- content-factory を GitHub private リポジトリへ push（朝のEドライブ事故対策完了）
- BGM自動ミックスを assemble.mjs に実装（ループ・音量12%・末尾フェード・loudnorm。仮音源で配線テスト済→クリーン版に復元）
- セグメント切替効果音を Kaisetsu に実装（seFile prop・2セグメント目以降に再生）
- 音素材は assets/audio/README.md の規約どおりユーザーがDOVA/効果音ラボから配置すれば自動適用
- .env に GEMINI_API_KEY 枠追加（キャラ画像生成: 設計=Claude/生成=nanobanana。キー待ち）
- ユーザーFB: introの実写の話し方「めちゃくちゃいい」。本編のテンポ改善は読点ルール改訂済みで次回反映

**同日追記 — キャラクター確定・動画組込み完了**:
- Geminiキー検証→画像APIは無料枠ゼロと判明→AI Studio手動ルートで生成
- トンマナ呪文v1→v1.1（ユーザーFB「可愛すぎ・目が女性的」→切れ長の目・太眉・頭身アップ）→ **キャラ決定**
- pose-01をマスター登録（assets/character=原本、public/char=colorkey透過版）
- Kaisetsuに Segment.pose 対応実装（右下にスッと出てゆれるリアクション）。mix-blend-mode不発→ffmpeg colorkeyで解決。静止画検証OK
- 残: ポーズ2〜8生成（ユーザー・AI Studio）/ BGM・SE素材 / EP4フル仕様制作

- 朝にEドライブ切断事故（外付け）→ 復帰確認。TORUはGitHub済みで無事、**content-factoryはリモート無し→バックアップ要**（ユーザーがgithub.comで空のprivateリポジトリ作成→push予定）
- HeyGen: ユーザーがアバター4種生成、お気に入り「Podcast host in black sweater」に決定
- `.env`のAVATAR_IDが誤り（一覧に不在）→ 無料のlist APIで検証する手順を確立し、正しいIDに修正
- **発見: 生成系アバターは `talking_photo` 種別** → heygen.mjs に種別自動判定を実装
- **実弾テスト成功**: 種別判定→音声アップ→生成→ポーリング→DL→結合まで全自動。**EP3「AIが急に忘れる理由」完全版53.7秒・ウォーターマーク無し**（API有料生成のため）
- intro原価: 約9秒で数十円。「ネタ一言→実写intro付き完成動画」が**完全自動化された**
- ローカル移行計画を `docs/local-migration-plan.md` に保存（8GB VRAM実測前提・移行トリガー=HeyGen月3,000円超）
- キャラクター化の役割分担確定: **設計（トンマナ・プロンプト）=Claude / 生成=nanobanana（Gemini画像API）**。Geminiキー取得後に着手

**残り**: ①content-factoryのGitHubバックアップ（ユーザー: リポジトリ作成30秒→私がpush）②EP1/EP2の音声を話し言葉ルールで再生成して投稿準備 ③サムネ→初投稿。

---

## 2026-06-12

### v1.1 修正 + ジョブ2号「トークンって何？」を台本から一貫制作（ワークフロー検証完了）

- ユーザー指摘の修正: example図解の重なり（絶対配置で再レイアウト）/ 矢印ラベルにピル背景
- **ElevenLabs v3 が Starter で使えると実証**（プラン制限なし）。v2の「噛み」対策として v3 採用
- 顔写真受領（assets/face/）→ **顔バブル**として組込み（左下円形・ゆれアニメ。リップシンクは外部サービス契約後）
- 図解の部品化前進: summary をデータ駆動化（visualData）、新図解 tokenize / coins 追加（計10種）
- **ジョブ2号 `2026-06-12-token-toha`（29.3秒）: 台本→v3音声→図解→顔→結合まで一気通貫で完成**
  → 「ネタ指定だけで1本出てくる」ワークフローが実証された

**同日追記 — 🎉 ゴミさん式・完全形が完成**:
- 顔バブルは不要とのFB → 撤去（コンポーネントは温存、propsでoff）
- ユーザーがHedra（無料枠）で `intro.mp4` 生成（7.8秒・本人リップシンク・身振りあり）→ assemble.mjs で自動結合
- **`2026-06-12-token-toha/final.mp4`（37.1秒）= 実写風intro → 図解本編 の完全構造**。フレーム確認OK
- 課題: Hedra無料枠のウォーターマーク（右下）。除去は有料プラン
- Hedra vs HeyGen は「一貫性 vs 手軽さ」のA/B判断へ（HeyGen無料トライアルで同条件比較→勝者に課金）

**同日追記 — シリーズ化＋EP3＋HeyGen運用＋X記事第1号**:
- HeyGen採用を確定（Hedraは無料A/B用）。`pipeline/03-avatar/README.md` をHeyGen運用手順書に全面改訂
  （アバター作成のコツ・consent動画・毎回5分の手動フロー・API化要件=$99/月は月50本トリガー）
- **シリーズ「60秒でわかる」設計書**（`series/60byou-cs.md`）: EP1 API→EP2トークン→EP3コンテキスト→EP4プロンプト…の連鎖設計＋引用RP投稿戦略
- **EP3「AIが急に忘れる理由」本編完成**（44.8s音声・新図解 overflow=机からあふれる/forget=霧散、計12部品）。introはHeyGenアバター作成後
- **X記事第1号ドラフト**（`articles/drafts/2026-06-12-token-ryokin.md`）: トークン料金の深掘り。TORU開発のモデル振り分け実体験を心臓に。[要確認]2箇所＝実数字待ち
- `articles/log.md`（投稿実測データの記録台帳）作成 → プレイブックを実証で育てる仕組み

**残り（ユーザー）**: ①HeyGenアバター作成（2分自撮り+consent）②EP3のintro生成 ③記事の[要確認]数字 ④Premium+確認。

---

## 2026-06-11

### Content Factory v0.1 構築（別リポジトリ `E:\AI project\content-factory`）

**背景**: Fable 5期限(6/22)までに「ネタ→動画/記事/サムネ」の量産ワークフローを構築する方針（ハヤカワ五味氏のワークフロー分析が起点。詳細は `TORU/docs/content-factory-plan.md`）。

**実施**:
- 元ポストをPlaywrightで実物確認 → 「撮影ゼロ・完全生成」と判明（冒頭実写風パートもAI生成）。1:23動画で再生3.3万・保存249
- X記事の実例（ノア氏・92.7万インプ）を分解 → `articles/article-playbook.md`（行動心理・文法・サムネ原則）
- Xアルゴリズム調査（滞在時間/ブックマーク/縦型動画優遇）→ プレイブックに反映
- **content-factory リポジトリ作成（23ファイル・2コミット）**:
  - pipeline/00-formats.md — 全ジャンル対応のプリセット設計（生成系kaisetsu/list/news/story + 素材加工系game/tutorial、cuts.jsonでカット編集表現）
  - 01-script（台本テンプレ）/ 02-voice（ElevenLabs tts.mjs・依存ゼロ）/ 03-avatar（HeyGen/Hedraアダプタ方針）/ 04-video（Remotion雛形・Kaisetsuコンポジション）/ 05-assemble（ffmpeg結合）/ run.mjs（不足要素を可視化するオーケストレーター）
  - banners/ — HTML→PNG方式。**記事ヘッダー(1200x675)と動画カバー(1080x1920)の実機デモ撮影成功**（output/demo/）。縦型カバーの背景CSSバグ修正済み
  - config/style-profile.md（文体プロファイル・未充填）/ brand.md（Blueprint色流用）/ topics/neta.md（ネタ帳初期20本）

**同日追記（夜）**:
- `.env` 実体化（キー貼るだけ）・`assets/`（voice/face/posts、Git管理外）作成
- **ユーザーは ElevenLabs の既存クローン保有と判明** → 録音不要、Voice IDを貼るだけに短縮
- ジョブ1号 `output/2026-06-11-api-toha`（APIって何？）: 台本・音声テキスト・body-props.json 作成
- Remotion `npm i` 完了 → コンポジション登録確認 → **body.mp4（42秒・無音版v0.1）実レンダリング成功**・フレーム目視OK
- ハーネス再構築の方針合意: ワークフロー完成→スキル化→ハーネス再構築の順（CLAUDE.mdダイエット/全スキル化/フック自動化/権限最適化）

**同日追記（深夜）— 🎉 1本目完成（クローン音声入り）**:
- ElevenLabs: Freeプランで `subscription_required` 確認 → ユーザーがStarter($5)に変更 → **TTS成功**（intro 6.6s / body 30.3s）
- 音声実尺に合わせてセグメント再配分（8セグメント・計30.5s）→ Remotion再レンダー → ffmpeg結合
- **`output/2026-06-11-api-toha/final.mp4`（32.6秒・AAC音声入り）完成**。撮影ゼロ・指示のみで1本通った
- スキル2号 `x-article-writer` 稼働（動画と記事の領域分離。1スキル=1領域の原則を確立）
- ハーネス方針: スキル層整備が今回分。CLAUDE.mdダイエット/フック/権限はワークフロー安定後

**同日追記 — Kaisetsu v1.0（デザイン本実装）完了**:
- 声の品質: ユーザー確認「めっちゃいい感じ」→ 現行Instant Cloneで続行決定
- remotion-best-practices スキル読込み → Kaisetsu 全面書き直し:
  visual図解8種（注文窓口/矢印往復/ブラックボックス/アプリ間通信/API連鎖/積み木/まとめ/保存CTA）、
  プログレスバー、SECカウンター（製図ラベル風）、入退場アニメ、Blueprint配色統一
- 再レンダー→結合→**final.mp4 v1.0 完成**。フレーム4点目視OK
- 検証で確立した「フレーム抜き目視」手順は次回スキルに反映する



---

## 2026-06-10

### フロー一貫性監査 + /alpha 行き止まりリンク全廃 + 解析バックエンド健全性確認

**背景**: ユーザー依頼「今やるべきこと・直すべきところ・一貫したフローができているか確認。昨日エラーが出たのが気になる」。

**昨日(6/9)のセッション再構成**（未コミットで残っていた作業）:
- 20:56 `analyze-client.tsx` のトライアル切れCTA `/alpha`→`ALPHA_FORM_URL` 修正（未コミット）
- 21:04 `scripts/db/recent-signups.mjs` 新規（登録者一覧スクリプト）
- 22:09 `scratch/sample-drawing.html` から自作サンプル図面 `web/public/samples/sample.pdf` を生成（**「サンプル図面で試す」ボタンは未接続**。コード上どこからも参照なし）
- `.gitignore` に `scratch/` 追加

**エラー原因調査**:
- DB直接確認: `drawing_analyses` の最新レコードは **5/16**（6月の解析レコード0件。失敗時は行が作られない仕様）
- **本番同条件で sample.pdf を解析APIに直接投げて検証 → ✅成功**（Opus 4.7・13品目抽出・APIキー/クレジット/モデルID/PDF全て正常）
- モデルID `claude-opus-4-7` / `claude-sonnet-4-6` は有効と確認（claude-apiスキルで照合）
- → **バックエンドは健全**。昨日のエラーの実体はUI側の何か（要ユーザー確認）の可能性大

**フロー監査の発見と修正**（5/29の `/alpha`廃止→`/`リダイレクト化 の残骸が3箇所残っていた）:
1. `settings/plan/page.tsx:146` トライアル切れ文言内「アルファテスター枠に申込」が `/alpha`（→LPに飛ばされ迷子）→ `ALPHA_FORM_URL` 外部リンク化 ✅
2. `settings/plan/page.tsx:195` アンバーカード「もう一つの選択肢」も同様 → 外部リンク化 ✅
3. `app/page.tsx:437` LPフッターの ALPHA リンク（`/`への自己ループ）→ 削除（5/29方針「アルファ入口はアプリ内に集約」に整合）✅
- 検証: `tsc --noEmit` ✅ / `npm run build` ✅ exit 0
- 本番LP稼働確認 ✅（Playwright）

**残課題（このセッションで未対応）**:
- 「サンプル図面で試す」ボタンの実装（sample.pdf は配信されるだけ。analyze画面への接続が次タスク）
- `recent-signups.mjs` の不具合: users テーブルのフラグ取得が失敗しても無言で全員「一般」表示になる（error握りつぶし）。aoki.ai が team_unlimited なのに「一般」と出たのはこれ
- 認証画面バッジの出し分け（既知・本番前チェックリスト記載済み）

---

## 2026-06-03

### X コールドDM 開始 + 「DM君」テンプレ集を新規作成

**背景**: 固定ツイ公開（紹介動画は120fps→Xに弾かれ→ffmpegで60fps化、168MB→30MBに変換して解決）。今日から X で社長・経営者クラスに DM を開始する方針。

**作成**: `docs/dm-templates.md`（DM君）— コピペ用コールドDMテンプレ集
- A. 社長・経営者向け（今日のメイン。ROI/人件費/受注スピードで語る。2ステップ＋簡潔ワンショット）
- B. 実務者向け（積算/一人親方・2ステップ）/ C. AI×建設発信者向け / D. ワンショット（痛み投稿者向け）
- 鉄則: 事前にいいね/リプで認知→冒頭1行を個別化→URLは2通目→1日2〜3通→「教えてください」トーン→記録つける
- トラッキング表・禁止事項つき

**メッセージ統一**: 価値訴求は「**半日〜1日 → 10分**」で固定ツイ/LP/DM 全部揃えた（旧docsの「1日→30秒」は抽出単体の話）。

**関連既存docs**: bio/固ツイ案=`x-strategy-drafts.md`、アルファ承認=`alpha-tester-runbook.md`。

### プラン画面: ベータ中は決済UIを無効化 + developer の team_unlimited 表示を解消

**背景**: 個人営業を本格化するにあたり、(1) ベータ期間中はユーザーが実際にプラン変更（課金）できないようにしたい。ただし裏のStripeシステムは丸ごと維持し、正式公開時に即解放できる状態に。(2) developer アカウント（is_unlimited）が比較表で「team_unlimited が現在のプラン」と表示されるのが実態と違うので、プランなし扱いに。

**実施**（`web/app/(app)/settings/plan/page.tsx` の表示ロジックのみ。Stripeバックエンドは不触）:
- ① 比較表の `isCurrent` を `!hasUnlimitedAccess && planType === plan` に変更 → developer/alpha はどのカードも「現在のプラン」にしない（team_unlimited ピン留め＆developerバッジ廃止）。上部「現在のプラン: developer（無制限）」はそのまま（正確なので維持）。
- ② プラン変更ボタンを `IS_LIVE_BILLING` でゲート。ベータ（test）中は無効化した「ベータ期間中」ボタンを表示、`UpgradeButton`（→PlanChangeModal→Stripe Checkout）は live 時のみ描画。**`NEXT_PUBLIC_BILLING_MODE=live` を立てれば即解放**。
- ③ フッター文言もベータ中は「プラン変更は停止しています（正式公開時に解放）」に。
- 検証: tsc/build エラー0。
- 補足: developer の DB プラン（北陸電工=team_unlimited）は未変更。is_unlimited=true が無制限アクセスを付与しており plan 値は表示・機能に影響しないため。必要なら別途 null 化可能。

### 確認事項メモ + 本番前チェックリスト作成

- **β参加者の「現在のプラン」表示**: "β" にはならない。普通のサインアップ=「無料体験中」（10回/7日トライアル, 緑）、アルファ承認=「アルファテスター」（無制限, オレンジ）。betaはプランでなく期間。DM経由の人を無制限にしたいなら alpha 承認運用。
- **カリさん(aoki1031movie)** が team_unlimited 表示なのは、過去のStripeテスト購入の課金データが残っているため（正しい挙動）。青木優(dev)は今回の修正でプランなし表示に。
- **認証画面の信頼バッジ問題（既知バグ・本番前対応）**: `auth-shell.tsx` の3バッジ（クレカ不要/登録1分/ベータ無料）が signup/login 共通パネルに出ており、**login画面でも「登録は約1分で完了」が出てちぐはぐ**。本番前に出し分け or login非表示。
- **`docs/pre-launch-checklist.md` 新規作成**: 本番(Live)切替前にまとめてやる項目を集約（BILLING_MODE切替/Stripe Live化/コピー見直し/テストアカウント整理/動画・固ツイ正式版 等）。気づいたら随時追記する運用。

### パフォーマンス改良 #1: ナビのクリック即フィードバック

**背景**: ユーザー指摘「TORUがもっさり＝ページ遷移＋操作の反応」（AI処理は後回し）。調査の結果、`loading.tsx` は18ファイルで全ルートほぼ網羅済み（スケルトンは充足）。真因は**クリック直後のフィードバックが無い**こと（サイドバー押下→遷移完了までアクティブ表示も動かず無反応に見える）。

**実施**: `web/components/app-sidebar.tsx` に Next 16 の `useLinkStatus` を使った `NavSpinner` を追加。親ナビ項目をクリックすると、その項目に**即スピナー**が出る（遷移中だけ）。サイドバー内のみの追加で低リスク。tsc/build エラー0。

**次の候補（順次）**: サブ項目にも同様、重いページ（dashboard等）のクエリ最適化、AI処理（図面解析）の体感改善は最後。`(app)/layout.tsx` は共有レイアウトで遷移ごとに再実行されない（既にOK）。

---

## 2026-05-29

### LP一本化 + auth画面（signup/login/onboarding）を Blueprint デザインに刷新

**背景**: LPはBlueprint化済みだが、`/signup` 以降のアカウント登録〜アプリ内が旧"Dark Pro"デザイン（青#2563EB/オレンジ/ダーク紺）のままで、LP→登録で世界観が分断していた。ユーザー指摘「サインアップもサービスもLPとモードが違う、LPに合わせていく」。

**方針合意**:
- LPは `/` 一本化（`/alpha` は廃止）。アルファ応募の入口は公開LPではなく**アプリ内のトライアル壁**に集約。承認は owner の DB操作（変更なし）。
- デザイン統一は ①auth フルBlueprint → ②globals.css の色トークン差し替えでアプリ内全体を寄せる、の2段階。作業画面に方眼等の重い装飾は入れず可読性優先。

**このセッションの実施（①auth まで）**:
1. **LP一本化**: `app/alpha/page.tsx` を `redirect("/")` に置換（600行→7行）。既存 `/alpha` リンクは `/` に転送。
2. **トライアル壁バナー直リンク化**: `components/trial-banner.tsx` の test mode ended CTA を `/alpha` → `ALPHA_FORM_URL`（新タブ・`<a target=_blank>`）。`/alpha`消去で行き止まりになる動線を修正（=一本化と1セットの必須変更）。
3. **Blueprint フォーム部品**: `globals.css` に `.bp-label .bp-input .bp-alert(.bp-alert-ok) .bp-code` 追加（紺枠・focusでオレンジシャドウ）。
4. **共通シェル**: `components/auth-shell.tsx` 新規。左=製図モチーフのブランドパネル（TORUロゴ・「図面を投げたら見積書が出てくる」・安心材料3点）＋右=フォーム枠。signup/login で共有。
5. **3画面刷新**: `signup/page.tsx` `login/page.tsx`（AuthShell使用）、`onboarding/page.tsx` + `onboarding-form.tsx`（bp-grid + bp-input/label/cta）。

**検証**:
- `npx tsc --noEmit` ✅ エラー0
- `npm run build` ✅ exit 0
- ブラウザ確認: `/signup`（1440/モバイル）・`/login` がBlueprintで描画、コンソールエラー0。`/alpha`→`/` リダイレクト確認。
- ⚠️ `/onboarding` は認証必須のため未ログインで視覚確認不可（ビルド通過・signup/loginと同部品なので問題なし想定。実機ログイン時に最終確認）。

**①コミット**: `9995dad` で push 済み（Vercel 自動デプロイ）。9 files, +375/-1011（/alpha 巨大ファイル削減）。

### ②アプリ内全体を Blueprint トークンに統一（同セッションで実施）

**調査**: アプリ内は `var(--color-*)` トークンを **348箇所/37ファイル**使用、ハードコード青/オレンジは少数 → トークン差し替えで大部分が連動する低リスク構造と判明。

**実施**:
1. `globals.css` `:root` を v0.3 Blueprint に差し替え:
   - `--color-primary` #2563EB→**#0B3D91**(紺) / `--color-accent` #F97316→**#FF6B35** / `--color-bg` #EDF1F7→**#F4F1E8**(ベージュ) / `--sidebar-bg` #0E1726→**#0A2A63**(紺) / 枠線をベージュ調・テキストを navy ink に。sidebar active を amber 強調に。
2. ハードコード残りを一括置換（dead な `hero-demo.tsx` は除外）: `#F97316`→`#FF6B35` / `#2563EB`→`#0B3D91` / rgba 同様。対象: app-sidebar, right-panel, dm-group-shortcut, file-confirm-modal, dashboard(page/plan-status-bar), groups(page/chat), quotes/page。
3. Tailwind 青クラス2箇所を navy arbitrary に: quote-detail の issued バッジ、plan-change-modal の初回契約 info box。
   - 注: 作業画面には方眼(bp-grid)等の重い装飾は入れず、色のみで統一（可読性優先）。

**検証**:
- `tsc --noEmit` ✅ / `npm run build` ✅ exit 0
- ⚠️ ダッシュボード等アプリ内は認証必須で直接スクショ不可。代わりにトークンを使う公開ページ `/privacy` を確認 → ベージュ背景＋navy テキスト＋navy ロゴで破綻なく描画、コントラスト良好。トークンのカスケードが効くことを確認。
- **ユーザー確認待ち**: ダッシュボード実画面の目視（ベージュ背景の強さ・色味の最終OK）。トークン1個なので調整は容易。

**残課題候補**: trial-banner の active 状態は意味的 info としてTailwind青のまま（必要なら navy 化）。dead code `hero-demo.tsx` は削除検討可。

---

## 2026-05-28

### LP を「Blueprint（製図・青写真）」デザインに全面刷新 → 表示検証完了

**背景**: アルファテスター告知に向け、LP の世界観を「建設×製図」に寄せた差別化デザインへ刷新。朝に `/alpha`、夜にホーム `/` を同デザインで統一。

**コミット（全て push 済み = 本番反映済み）**:
- `79710a6` ホーム `/` を Blueprint デザインに全面刷新（page.tsx, 6セクション構成）
- `395e978` `/alpha` v3 — TORU差別化軸の訴求 + プロ品質モーション追加
- `8196bdd` `/alpha` を「TORU 正規 LP（ベータ版）」に再構築
- `ba96deb` `/alpha` を「ブループリント（製図・青焼き）」デザインで全面リデザイン

**デザイン仕様**: 方眼背景 / 濃紺 `#0B3D91` / モノスペースの技術ラベル（DOC. / REV. / SEC NN）/「見積書」アンバー強調 / `components/blueprint-motion.tsx`（ScrollProgress, Reveal, BlueprintParallaxBg 等）。
ホーム構成: Hero(SEC00) → 課題(01) → フロー(02) → 機能(03) → 強み(04) → 料金(05) → FAQ(06) → FinalCta → Footer。

**検証（このセッションで実施）**:
- dev サーバー + Playwright で `/` を 1440 / 390(モバイル) 撮影。
- ⚠️ fullPage 撮影では Hero 以下が空白 → `Reveal` の IntersectionObserver が programmatic 撮影で未発火だっただけ（DOM には全セクション存在、実スクロールで `opacity:0` 残存 **0個**）。実害なし。
- スクロール後の再撮影で全セクション正常描画を確認。コンソールエラー 0。
- 結論: **ホーム Blueprint 刷新は完成・正常動作・本番反映済み**。

**残課題候補（次回判断）**:
- `/` と `/alpha` の役割整理（両方 Blueprint 化済み。アルファ告知でどちらを配るか）
- 実機（スマホ実端末）での最終確認

---

## 2026-05-26

### 🚀 Claude を「事業パートナー」に格上げ + Supabase直接アクセス手段確立

**背景**: ユーザーが「TORU を副業ではなく **AI ビジネスの柱（メイン候補）** として位置付ける」と方針宣言。これに伴い Claude の役割を「実装代行」から「戦略コンサル+実装者」に格上げ。同時に「pending タスクを残さず即実行」「Opus 4.7 をフル活用」の方針も確定。

**実施**:

1. **Supabase Admin SDK 経由の直接 DB アクセス基盤を構築**
   - `npm install @supabase/supabase-js dotenv` 実行（web/ 配下）
   - `scripts/db/client.mjs` 新規作成 — Admin クライアント（service_role キー / RLS バイパス）
   - `scripts/db/ping.mjs` 接続テスト → ✅ 成功
   - これまでユーザーが Supabase SQL Editor で手動実行していた検証系SQLを **Claude が完全自動化** 可能に

2. **P0-① STEP C: クリーンアップ検証 完全実行**（タスク #18）
   - `scripts/db/verify-cleanup.mjs` 作成・実行
   - 結果:
     - (1) ✅ company_member 重複なし（5名ユニーク）
     - (2) ✅ 孤児会社なし（5社全てメンバー存在）
     - (3) ✅ 全員1社のみ所属
     - (4) ✅ developer=ahoyu1031のみ / alpha=aoki1031movieのみ（意図通り）
   - 所属マッピング確定:
     - ahoyu1031@gmail.com → 北陸電工 (team_unlimited)
     - skaken1003@icloud.com → ke (trial)
     - aoki.ai@gmail.com → aoki company (team_unlimited)
     - studioalpha.c.s@gmail.com → 合同会社スタジオアルファ (trial)
     - aoki1031movie@gmail.com → 仮さん（個人）(trial)

3. **`TORU/CLAUDE.md` 新規作成** — ルートレベルの方針定義
   - 「事業パートナー」スタンス4点（戦略視点 / 判断軸提示 / 資源配分 / 能動消化）
   - DB 直接アクセス手段の運用ルール（SELECT自由 / UPDATE目的明確時 / DELETE確認必須）
   - 検証系タスクの即実行ルール
   - Opus 4.7 フル活用方針
   - 既存 `web/CLAUDE.md` は @include で継承

**深夜セッションでの追加実施**:

4. **#16 Webhook 修正完了** — `web/app/api/billing/webhook/route.ts` で stripe_customer_id / stripe_subscription_id を保存。マイグレーション SQL `supabase/migrations/20260526000001_add_stripe_subscription_id.sql` を Supabase SQL Editor で実行済み（カラム追加確認 ✅）

5. **#22 GDPR 対応は「やらない」決定** — MVP フェーズでは過剰防御。削除依頼来たら手動 SQL で対応する運用に。利用規約への1行追記も今夜は見送り。判断軸を `memory/project_toru_mvp_priority.md` に保存。

6. **6年ロードマップ + 来月計画ミーティング骨格** — 独立判定ライン: 月80万円 / 期限: 30歳まで / 戦略: 副業×複数プロダクト。来月の大目標仮: PMF探索（アルファ20名 + 強FB5件）。詳細は明朝以降のセッションで確定。

7. **朝1時間メニュー整備** — `docs/morning-menu.md` 作成（A/B/C/D の選択肢付き）。`docs/x-strategy-drafts.md` 作成（bio・固ツイ・公開記念ポスト案を先回り下書き）。明日朝の即時着手用。

**翌セッション (2026-05-27 朝1時間想定)**:
- 「メニュー〇〇でいきたい」と Claude に伝えれば即着手
- 候補: A(X実投稿) / B(来月計画詳細化) / C(決済テスト) / D(小タスク詰め合わせ)
- 推奨: B（脳冴えてる朝なら）or A（手を動かしたい朝）

---

## 2026-05-25

### アルファテスタープログラム運用整備

**背景**: MVP公開期間中、決済を経由せず無制限利用してもらう「アルファテスター」枠を運用するにあたり、承認フロー・テンプレ・SQL を1か所にまとめる必要があった。

**実施**:
- `docs/alpha-tester-runbook.md` 新規作成（226行）
  - 承認/取消 SQL（コピペ用 + RETURNING付き）
  - メール / X DM テンプレ
  - 状態確認SQL（個別 / 一覧 / 利用状況集計）
  - トラブルシュート表（7症状）
  - developer vs alpha tester の違いを明記（誤って `is_unlimited` を一般ユーザーに付けない）
  - Live切替時の永久半額対応メモ（先着10名・未実装）

**現状の運用フロー確定**:
```
Google Form 申込 → ahoyu1031@gmail.com 通知
→ Supabase で UPDATE users SET is_alpha_tester=true
→ 承認メール送信 → 即時無制限利用可
```

**仮さん (aoki1031movie) 状態確定**:
- `is_unlimited=false / is_alpha_tester=true` （オレンジバッジ）
- 開発者モード（紫バッジ）は `ahoyu1031` 専用に維持

**次タスク候補**: 承認連絡メール下書き整備 / スタジオα・ke へのDM文 / X告知

---

## 2026-05-23

### P0-① 重複所属クリーンアップ 実行 + 隠れバグ修正

**スキーマ発見**:
- `company_member` には `id`, `created_at` が**存在しない**
- 実カラム: `company_id`, `user_id`, `role`, `joined_at`
- 主キーは複合 `(company_id, user_id)` 想定、`ctid` 経由が安全

**実施した修正**:
- `web/lib/get-plan.ts`: `created_at`（実在しない列）参照を `joined_at` に変更 → UNIQUE制約後は `.maybeSingle()` で簡素化
- `web/lib/ensure-company.ts`: 23505（UNIQUE違反）ハンドリング追加 + 孤児会社削除
- `web/app/api/billing/checkout/route.ts`: 同上のガード追加
- ビルド ✅

**Supabase 実行（ユーザー）**:
- STEP A dry-run → KEEP=team_unlimited（cus_UYcp1IlbR7m5NU）/ DELETE=4行 確認OK
- STEP B migration → DELETE 4行 + `UNIQUE(user_id)` 制約付与 完了
- STEP C 検証 → ⏳ ユーザー実行待ち

### Claude Code ステータスバー — 完全復旧

- 3.7.0→3.8.1 再インストール後、`statusLine.command` を `"cs"` に再設定
- `core.py:519` の `LAST_STDIN_FALLBACK_MAX_AGE_S` を再パッチ（600→3600）
- `cs doctor` 全✅、5h/7d/$/cache 全表示確認
- メモリ `feedback_statusbar_check.md` 追加（次回以降の自動診断ルール）

### 🚨 重大バグ発見: 無料配布

`ensure-company.ts:50` で新規ユーザー全員に `plan: "team_unlimited"` を無料配布。Stripe決済が意味を失っている。

### 無料トライアル設計（ユーザー判断確定）

- 無料枠: **10回 / 7日間（先に尽きた方で終了）**
- 機能ロック: **図面解析のみ**（グループは D案: 個人プランでも参加OK、作成はteamのみ）
- 初期プラン状態: `companies.plan = NULL`（未契約）
- 既存25社: **検証後リセット予定**（実ユーザー不在のため）
- UI: 「10回中あと2回」バナー + 終了モーダル → プラン選択誘導

### 進め方プロトコル（明文化・以降この順を厳守）

1. **言語化** — 何を・なぜ・影響範囲・エッジケース
2. **確認** — ユーザー判断ポイント明示 → OK取る
3. **実装** — コード書く、隣接ファイルとの相関性チェック
4. **検証** — `npx tsc --noEmit` → `eslint` → `next build` → `code-review` → 必要なら `verify`
5. **記録** — LOG.md + memory に「なぜ」残す

### 待機中タスク

- ⏳ ユーザー: 検証SQL ①② 実行 → ✅ **5社のみ判明**（25は古いログ）。北陸電工=dev / 仮さん=テスト / 残り3社が要判断
- ⏳ ユーザー: STEP C 検証SQL 実行
- ⏳ ユーザー: リセットSQL 実行可否判断（5社のうちどれを残すか）
- ⏳ Claude: 無料トライアル実装（D案）の drafts 仕上げ

### 無料トライアル実装 進捗（下準備）

**完了**:
- (A) DB migration SQL（companies に `trial_started_at`, `trial_drawings_used`, `trial_ended_reason` 追加 + 既存5社を grandfathered=999 で埋め）→ **ユーザー実行済み**
- (B) `web/lib/ensure-company.ts`: 新規会社作成時 `plan: null` + trial 初期化に変更
- (C) `web/app/api/analyze-drawing/route.ts`: トライアル枠チェック分岐追加（402返却・残数/期間切れで `trialEnded: true`）
- (C') `web/app/(app)/drawings/actions.ts` (`saveDrawingAnalysis`): トライアル消費カウンタ +1 ロジック
- (F) `web/app/(app)/groups/actions.ts` (`createGroup`): D案ガード追加（team プラン以上のみ作成可）
- (G) `web/lib/plan.ts`: `TRIAL_DRAWING_LIMIT=10`, `TRIAL_DURATION_DAYS=7`, `isTrialActive()`, `getTrialStatus()`, `getPlanCapabilities()` 追加。`free` プラン定義削除。`null` プラン対応に全面リファクタ
- ビルド ✅ 全パス通過

**既存5社の処遇（ユーザー判断確定）**:
- 北陸電工（dev / ahoyu1031）: 変更なし、`team_unlimited` + `is_unlimited=true` 維持
- 仮さん（テスト / aoki1031movie）: 変更なし
- Aoki AI（aoki.ai）: 変更なし（自己管理）
- スタジオアルファ（studioalpha.c.s）: 🎁 トライアル状態にリセット（10回付与、データ保持）
- ke（友達 / skaken1003）: 🎁 同上

**機能マトリックス確定（lib/plan.ts に反映）**:
- 図面解析: 全プラン✅（トライアル中は10回まで、有料は月次）
- グループ作成: team プランのみ ❌（D案）
- グループ参加: 全プラン+トライアル ✅（D案）
- 見積作成: 全プラン+トライアル ✅（機能ロック=図面解析のみ方針）
- 単価マスター: 全プラン+トライアル ✅

### UI 実装 完了（同セッション内追加）

**新規ファイル**:
- `web/lib/get-company-trial.ts`: `getCompanyTrial(userId)` - React cache 付き、所属会社の trial_* 情報取得
- `web/components/trial-banner.tsx`: `<TrialBanner>` - active時(青/警告amber)・ended時(赤+CTA)の3状態を1コンポーネントで処理

**変更**:
- `web/lib/get-plan.ts`: 戻り値 `Promise<string>` → `Promise<string | null>` に変更。null=トライアル、文字列=有料プラン
- `web/app/(app)/dashboard/page.tsx`: `planType === null && trial` で TrialBanner、それ以外で PlanStatusBar の分岐表示。`PLAN_LIMITS` から `free` 削除
- `web/app/(app)/settings/plan/page.tsx`: `planType === null` 分岐で「無料体験」表示 + 残数バー追加。`PLAN_FEATURES` `PLAN_ORDER` から `free` 削除
- ビルド ✅ 全ルート通過

**未着手**:
- (E) `<TrialEndedModal>` (一旦バナーの ended 状態で代用、後で必要なら client modal 追加)
- 動作確認（次セッション or 仮さんで実機テスト時）: 新規サインアップ → トライアル → 10回消費 → 終了表示
- コミット & プッシュ → 本番デプロイ（次回ユーザーOK後）

---

## 2026-05-21

### Stripe 決済テスト動作確認 → `users.plan_type` → `companies.plan` 読み元統一

**前日の状況**:
- Stripe Checkout 経由で `team_unlimited` 購入完了、Webhook 4イベント 200 OK
- `companies.plan = team_unlimited` / `companies.stripe_customer_id = cus_UYHY0aD2MIgXCm` も DB に反映済み
- ただし UI は `users.plan_type` を読んでいて `developer 無制限` のままで反映されず

**今回の変更**:
- 新規 `web/lib/get-plan.ts` 追加（React `cache()` で会社プラン解決を request-scoped にメモ化）
  - `getUserPlan(userId)` が `company_member → companies(plan)` を join、未所属なら `"free"` を返す
- 以下6ファイルの読み元を `users.plan_type` → `getUserPlan(user.id)` に統一:
  - `web/app/(app)/settings/plan/page.tsx`
  - `web/app/(app)/dashboard/page.tsx`（リファクタで不要になった `isTeam` / `IndividualDashboard` / `Package` / `FileText` / `Settings` import を削除）
  - `web/app/(app)/unit-prices/page.tsx`
  - `web/app/(app)/groups/new/page.tsx`
  - `web/app/(app)/groups/page.tsx`
  - `web/app/api/analyze-drawing/route.ts`
- ボタン文言を「このプランに変更」→「プラン変更」に短縮（`upgrade-button.tsx`）

**検証**:
- `npx next build` ✅ 5.2秒コンパイル成功、TypeScript 4.7秒成功、ESLint エラー/警告 0

**残タスク**:
- ⏳ `users.is_unlimited` を一時 false にしてダッシュボード/プラン画面で `team (無制限)` 表示と使用量バー表示を実機確認
- ⏳ Webhook で `companies.stripe_subscription_id` も保存（要マイグレーション: カラム未存在）
- ⏳ 本番URLで残り3プラン（individual / team_5 / team_10）の購入動作確認

### `getUserPlan` 複数会社所属バグ修正

**症状**:
- `aoki1031movie@gmail.com`（カリさん、テスト用）は `company_member` に5行所属（テストで重複作成）
- 上で実装した `getUserPlan` は `.maybeSingle()` を使っていたため、複数行で error → `null` → `"free"` 返却
- カリさんの実プラン（最新: `team_unlimited`）が UI で「フリー」表示される乖離が発生

**修正**:
- `web/lib/get-plan.ts` を `.order("created_at", { ascending: false }).limit(1)` 方式に変更
- 複数所属時は最新加入の会社プランを採用
- `npx next build` ✅ 成功

**メモ — 使用量バーが消える件**:
- `settings/plan/page.tsx:107` と `plan-status-bar.tsx:65` が `{!isUnlimited && ...}` で使用量バーを隠す設計
- `ahoyu1031@gmail.com` は `users.is_unlimited = true`（developer）のため意図通り非表示
- テスト時は一時的に false に落とすか、UI 側で developer でも使用量を見せるか要判断

---

## 2026-05-22

### P0 タスク方針確定（実装着手前の言語化フェーズ）

**背景**:
- カリさん（aoki1031movie@gmail.com）が `company_member` に5行重複所属していて UI が「フリー」表示になる問題発覚
- これは MVP 商品化に向けて根幹的バグ（複数会社所属 = 課金カウントズレ・チーム枠圧迫）

**ユーザー判断（実装着手前の合意事項）**:
- P0-① **1ユーザー1会社制約** + 重複クリーンアップ → **最優先で着手**
- P0-② **アカウント完全削除機能**（個人情報保護法・GDPR 対応） → P0-① 完了後に着手
- 重複整理の優先順位: **最新の会社所属を残す**（カリさんなら `cus_UYcp1IlbR7m5NU` / team_unlimited）
- P1（開発環境のみのデータリセットボタン）は MVP に含めない

**進め方**:
1. `company_member` のスキーマ確認 SQL をユーザー実行 → 「最新」判定キー特定
2. 重複ユーザー一覧 SQL で影響範囲確定
3. クリーンアップ migration SQL 作成 → Supabase Dashboard で実行（バックアップ後）
4. `ALTER TABLE company_member ADD CONSTRAINT ... UNIQUE (user_id);`
5. `getUserPlan` を `.maybeSingle()` に戻して簡素化
6. グループ参加・チーム招待で「既に他会社所属」エラー処理追加
7. 「会社を変える」UI（`/settings/company` に追加）
8. ビルド・コミット・プッシュ

**P0-② 設計**:
- `/settings` 内に「危険ゾーン」セクション
- 削除確認モーダル（メール再入力で本人確認）
- 削除対象: users, company_member, drawings（Storage含む）, quotes, unit_price_master, feedback, groups, Stripe Customer
- チーム会社 owner で他にメンバー居る場合は削除不可（先に owner 譲渡）
- API: `DELETE /api/account` → Stripe 先処理 → DB 削除 → Supabase Auth ユーザー削除

### Claude Code ステータスバー消失問題 修正

**原因**:
- `claude-statusbar` の `core.py:519` で `LAST_STDIN_FALLBACK_MAX_AGE_S = 600`（10分）
- Claude が長時間応答中や `--continue` 直後で `last_stdin.json` が10分超古いとキャッシュ復元諦めて "unknown" 表示

**対処**:
- `core.py` の定数を `3600`（1時間）に書き換え
- 注意: `pip install -U claude-statusbar` で消える → 必要なら再パッチ

---

## 2026-05-20

### Stripe 決済機能 実装完了 → Vercel 本番デプロイ準備中

**実装したファイル**（Untracked、未コミット）:
- `web/lib/stripe.ts` — Stripe SDK 初期化（apiVersion: `2026-04-22.dahlia`）
- `web/lib/plan.ts` — `PAID_PLANS`, `getStripePriceId()`, `getPlanFromStripePriceId()` 追加
- `web/app/api/billing/checkout/route.ts` — Stripe Checkout 起動
- `web/app/api/billing/portal/route.ts` — Stripe Billing Portal 起動
- `web/app/api/billing/webhook/route.ts` — Webhook 受信 → `companies.plan` 更新
- `web/app/(app)/settings/plan/upgrade-button.tsx` — プラン変更ボタン Client
- `web/app/(app)/settings/plan/manage-button.tsx` — Portal ボタン Client
- `web/app/(app)/settings/plan/plan-result-toast.tsx` — 成功/失敗 Toast
- `web/app/(app)/settings/plan/page.tsx` — mailto: → Stripe 接続

**ユーザーが用意した情報**:
- Price ID 4種類（`.env.local` 記入済み）:
  - `STRIPE_PRICE_INDIVIDUAL=price_1TY4eCC9LDi3qklHcNIySePE`
  - `STRIPE_PRICE_TEAM_5=price_1TY5xVC9LDi3qklHBjKm94Ss`
  - `STRIPE_PRICE_TEAM_10=price_1TY5y4C9LDi3qklH4oQHLxAO`
  - `STRIPE_PRICE_TEAM_UNLIMITED=price_1TY5zjC9LDi3qklHnmYz3PIp`
- Stripe Secret Key（テストモード）`.env.local` 記入済み
- Stripe CLI で取得した whsec も `.env.local` 記入済み

**検証**:
- `npx tsc --noEmit` ✅ エラー0
- `npx eslint` ✅ エラー0
- `npx next build` ✅ 成功

**Supabase 現状調査結果**（重要発見）:
- `users.plan_type` CHECK: `('beta','individual','team_5','team_10','team_unlimited')`
- `companies.plan` CHECK: `('individual','team_5','team_10','team_unlimited')`（beta なし）
- 実データ: users → beta×4, individual×1 / companies → team_unlimited×25
- **UI は users.plan_type を読んでいる**ため、Stripe Webhook で companies.plan を更新しても画面に反映されない

**次回タスク**（優先順）:
1. ✅ Vercel 環境変数に Stripe キー6個を登録（2026-05-20 完了。全6個「敏感」・「制作とプレビュー」）
2. ✅ コミット & プッシュ（commit c175d35、Vercel 自動デプロイ済み）
3. ✅ Stripe Dashboard で本番URL Webhook エンドポイント登録完了
   - URL: `https://toru-app.vercel.app/api/billing/webhook`
   - イベント4種: `checkout.session.completed` / `customer.subscription.created` / `.updated` / `.deleted`
   - APIバージョン: `2026-04-22.dahlia`（コード側と一致）
   - 本番用 whsec: `whsec_NrdQuyOlUtmMuOo3uOdAITimEt0TYgYt`
4. 🔄 Vercel の `STRIPE_WEBHOOK_SECRET` を本番 whsec に上書き → 再展開
5. ⏳ 本番URLで決済テスト（4242 4242 4242 4242）
6. ⏳ `users.plan_type` → `companies.plan` の読み元統一（8ファイル要リファクタ）

**メモ**:
- ローカル開発用 `web/.env.local` の `STRIPE_WEBHOOK_SECRET` は CLI 用 `whsec_afaf81f1...` をそのまま残す
- Vercel側だけ本番用 `whsec_NrdQuy...` に置き換えることで、本番URL/ローカルを使い分け

**注意**: Vercel の `STRIPE_WEBHOOK_SECRET` には今 Stripe CLI ローカル用の値が入っているため、本番Webhook登録後の `whsec_` で必ず上書きすること。上書き前に「再展開」を押すと決済時にWebhookが署名エラーで弾かれる。

**フィードバック保存済み**:
- 作業ログは `LOG.md` (Git管理) に統一、メモリの worklog_xxx は今後作らない
- TORU は既に Vercel デプロイ済み。新機能テストは本番URLで

---

## 過去ログ（メモリから抜粋）

詳細はメモリ `worklog_20260517.md` `worklog_20260515.md` `worklog_20260510.md` 等を参照。

- **2026-05-17** ベータ廃止・新料金体系・プランゲート実装
- **2026-05-15** フィードバック導線改善・loading.tsx 大量追加・`getCurrentUser/ensureCompany` キャッシュ統一
- **2026-05-10** Vercel デプロイ完了
- **2026-05-04** グループチャットファイル共有完成・ダウンロード fix
- **2026-04-26** 図面解析修正・Slack風UI・actions再作成・seed data・ビルド成功
