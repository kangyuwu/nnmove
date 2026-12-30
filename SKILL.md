---
name: nnmove
description: 恩恩的移動方式庫：把動畫、遊戲、特效和電影裡「角色怎麼跨過距離、從一個地方到另一個地方」的手法（飛越、吊鋼絲、瞬步、瞬間移動、殘影、傳送門、時間凍結、衝刺、踏空階梯、化成粒子、影子潛行、傳送陣、彈射、滑行等），加上剪接上讓長距離看起來連得上的手法（動作中切、甩鏡、變速、閃白格、插入 Boss 反應、J-cut、衝擊格），整理成可以抽籤的池子 V（42 項），附英文提示詞、怎麼藏 AI 弱點、對應的 nnmagic 強化／加速魔法，以及「長距離接近 Boss」的做法和移動中保持強化狀態的寫法。使用者說「移動方式」「飛越」「瞬間移動」「穿梭時空」「跳過去」「還沒到就接上」「nnmove」「用 nnmove」時使用。
---

# nnmove：恩恩移動方式

給恩恩的 AI 短影音用，負責「她怎麼從這裡到 Boss 面前」。動畫、遊戲和電影有一整套讓角色跨過距離的畫法，剪輯也有一套把長距離剪得可信的接法；這份把它們整理成可以抽籤的池子，每一項都寫成能直接貼進提示詞的英文句子。

為什麼要這份：橡皮鴨自由版 18～20 秒，恩恩 15～17 秒身上的冰霜強化（霜氣、銀藍髮尾、青色光紋、繞身冰晶）一切鏡頭就不見了；20.5 秒她才從橋上躍起，下一個鏡頭已經貼在鴨嘴前，中間飛過去的那段沒拍到。這份讓「她怎麼過去」有明確的畫法，也讓強化狀態一路跟著她。

## 一、固定規則（每次都要遵守）

1. **移動只靠強化自身或加速**（nnmagic 使用規則第 1、2 條；nnreels 硬規則第 2 條）：飛、跳、衝、瞬移、滑行都可以，但魔法效果只出現在她的身體、頭髮、武器和移動軌跡上。不對 Boss 放攻擊魔法，不召喚任何東西來載她或幫她。
2. **強化狀態一路跟著她**（nnreels 硬規則第 15 條）：移動前身上有的氣場、髮色、發光紋路、繞身碎片，移動中和移動後都要在，顏色、亮度一樣。每個移動鏡頭都寫「狀態延續句」（見第五節）。
3. **看得到她怎麼過去**：長距離不能從「起跳」直接跳到「已經到了」。至少要有一個鏡頭拍到中途（空中、殘影、光軌、踏空），或用剪接手法交代（見池子 V 的剪接類）。
4. **Boss 一直在畫面裡，兩人一直對視**（nnreels 硬規則第 11 條）：移動中 Boss 也留在背景或畫面邊緣；她移動的方向就是 Boss 的方向。
5. **方向一致、不越軸**（nnreels 硬規則第 12 條）：Boss 在右邊，她整段都往右（或右前方）移動，下一個鏡頭也一樣。
6. **武器一直在手上**（nnreels 硬規則第 10、15 條）：同一把劍、右手正握，移動時不換手、不消失。
7. **一個鏡頭只做一種移動**：短鏡頭 2～4 秒，一個鏡頭一種移動方式、一個角度（nninterpolation「讓 AI 影片看起來絲滑的剪輯手法」）。
8. **用正面句子寫**：寫「她身上的霜氣保持不變」，不要只寫「霜氣不要消失」。
9. **每段提示詞最後照樣加 nnreels 硬規則第 18 條的固定排除句**（用 build_prompt.py 自動加）。

## 二、池子 V：移動方式（42 項）

分成 12 類：飛越、瞬間移動、穿梭時空、衝刺、殘影分身、滑行、踏空、光化與粒子、影子潛行、傳送陣、彈射，最後是剪接類。

欄位說明：
- **樣子**：畫面上看到什麼。
- **何時用**：適合的距離和氣氛。
- **英文提示詞**：直接貼進影片提示詞，再接狀態延續句。
- **藏 AI 弱點**：這種畫法能遮住 AI 影片常見的哪種毛病（變形、狀態跳掉、距離接不上、背景不一致）。
- **nnmagic 相容**：配哪一種 nnmagic 魔法，括號是 nnmagic 的編號。

### V-A 飛越（leap／flight，1～5）

武俠片用鋼絲和滑輪讓演員飛起來，做出輕功（qinggong）的感覺，這種拍法叫 **wire fu（吊鋼絲武打）**。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 1 | 輕功飛躍 qinggong leap | 她輕輕一蹬就飄起來，身體拉長、衣擺和長髮往後飄，慢慢越過一大段距離 | 中長距離；優雅、從容 | `she pushes off lightly and soars forward in a long graceful leap, body stretched out, hair and coat tails floating behind her, slow motion` | 慢動作讓身體變形不明顯；空中姿勢單純，不容易多出手腳 | 輕身躍進（25）：`violet gravity rings loosen around her boots` |
| 2 | 吊鋼絲弧線 wire-fu arc | 像被鋼絲吊著一樣，沿著一條高高的弧線飛過，落地很輕 | 中距離、有高低差；武俠感 | `she glides along a high smooth arc through the air as if lifted by invisible wires, then lands lightly, continuous single arc` | 弧線是單一方向、等速，適合補幀 | 風之翼（9）：`translucent ribbons of wind unfurl from her back like wings` |
| 3 | 大跳拋物線 long parabolic leap | 用力蹬地，跳出一條完整的拋物線，看得到上升、最高點、下降 | 中距離；有力、果斷 | `she crouches and launches into a powerful leap, tracing a full parabolic arc: rising, hanging at the top, then descending toward the boss, the whole arc visible` | 完整弧線交代了距離，不會「起跳就到了」 | 踏地彈躍（16）：`the ground firms and glows under each step and she launches into long low leaps forward` |
| 4 | 空中翻騰飛越 aerial flip leap | 躍起後在空中翻一圈，再朝 Boss 落下 | 短中距離；炫、節奏快 | `she leaps and turns one clean forward flip in mid-air, then drops toward the boss, slow motion` | 翻轉時身體容易變形，只翻一圈、用慢動作 | 輕身躍進（25） |
| 5 | 滑翔俯衝 glide and dive | 在空中平平滑翔一段，再往下俯衝到 Boss 面前 | 長距離；壓迫感 | `she glides forward through the air on a long level path, then dives down toward the boss, hair streaming straight behind her` | 平飛路線單純，背景用霧遮住 | 風之翼（9）、光翼滑翔（40） |

### V-B 瞬間移動（teleport／blink／flash step，6～10）

**Teleportation（瞬間移動）** 是不經過中間的空間、直接從一點到另一點。動畫裡的 **瞬步（shunpo，BLEACH）** 和 **瞬身術（body flicker，NARUTO）** 其實是極快的移動，快到看起來像消失，常留下殘影。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 6 | 瞬步 flash step（shunpo） | 她原地一晃就不見，下一瞬間出現在更前面，原地留下一個淡淡的殘影 | 中距離；快、俐落 | `she vanishes from where she stands in a flash and reappears several strides ahead toward the boss, a faint afterimage of her fading where she stood` | 消失的一兩格遮住身體變形；但要拍到殘影，才看得出是移動不是跳接 | 暗影疾步（36）：`she steps into a short ribbon of shadow and reappears a stride ahead, a dark afterimage fading behind her` |
| 7 | 連續瞬步 chained flash steps | 連續閃現兩三次，每次都留下殘影，一路往 Boss 靠近 | 長距離；急促、有節奏 | `she flash-steps forward three times in a row, each time leaving a fading afterimage behind her, closing the distance to the boss step by step` | 每次閃現之間看得到殘影，距離一段段被交代 | 時空殘影（52） |
| 8 | 眨眼瞬移 blink | 遊戲常見：身體化成一小團光或粒子，瞬間在前方重組 | 短中距離；乾淨、俐落 | `her body briefly dissolves into a small burst of glowing particles and reforms a few strides ahead, the particles keeping the same color as her aura` | 化成粒子那幾格可以遮住換鏡頭造成的狀態差異，但重組後狀態要一樣 | 空間折躍（53） |
| 9 | 塗抹格瞬移 smear-frame dash | 動畫的 **smear frame（塗抹格）**：快速移動的一兩格，把身體拉長、模糊成一道色塊，下一格已經在前面 | 短距離；動感、卡通感 | `for one or two frames her body stretches into a long blurred smear of her own colors along the direction of motion, then she is further ahead, sharp again` | 塗抹格本來就是模糊的，身體比例不對也看不出來 | 疾風步（12） |
| 10 | 瞬身殘跡 body flicker trace | 瞬身術常見的畫面：人一下子不見，原地只剩幾片飄著的葉子、雪花或冰晶 | 短中距離；忍者感、靜中帶快 | `she flickers away and only a few drifting snowflakes and ice crystals hang in the air where she stood, then she is ahead near the boss` | 原地留下的東西讓觀眾知道她從哪裡走的 | 花瓣疾風（62）改成冰晶：`a swirl of glowing ice crystals rushes past her and carries her forward` |

### V-C 穿梭時空（portal／rift／time freeze，11～15）

**Portal（傳送門）** 和 **rift（裂縫）** 是在空間上開一個口；**wormhole（蟲洞）** 是連接兩個時空點的通道。**Bullet time（子彈時間）** 是畫面裡的時間變慢或停住，鏡頭卻照常移動。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 11 | 穿越傳送門 portal step-through | 她面前打開一個發光的圓形門，她跨進去，從 Boss 附近的另一個門出來 | 長距離；奇幻、神秘 | `a glowing circular portal opens just ahead of her, she steps through it and emerges from a matching portal close to the boss, the portal rim glowing in the color of her aura` | 進門和出門可以分成兩個鏡頭，中間的長距離不用拍 | 空間折躍（53）：`a small ring of warped space opens just ahead of her and she steps through it` |
| 12 | 空間裂縫 rift | 空中裂開一道鋸齒狀的縫，她從縫裡穿過去 | 長距離；強烈、危險感 | `a jagged vertical rift of light tears open in the air in front of her, she passes through it and comes out beside the boss, the rift edges crackling in her aura color` | 裂縫的光可以蓋住接點 | 空間折躍（53） |
| 13 | 時間跳過 time-skip | 畫面一閃，周圍的雪和霧突然換了位置，她已經前進一大段 | 長距離；詭異、快 | `a brief stutter in time: the falling snow hangs still for an instant, then she is much closer to the boss, her pose continuing the same motion` | 接在閃白格後面最自然；前後姿勢要接得上 | 時流加速（51） |
| 14 | 時間凍結穿梭 frozen-time pass | 周圍一切停住（雪花、碎冰停在空中），只有她照常往前走或飛，穿過停住的世界 | 中長距離；帥、從容 | `time freezes around her: snowflakes, ice shards and mist hang motionless in the air while she moves forward alone toward the boss, then time resumes` | 背景不動，背景不一致看不出來；她的動作單純 | 時流加速（51）：`faint glowing clock rings rotate slowly around her while she moves faster than everything around her` |
| 15 | 變速凍結 speed-ramp freeze | 剪接的 **speed ramp（變速）**：她躍起後畫面突然變慢到幾乎停住，停在空中一瞬，再突然加速衝向 Boss | 中距離；強調起跳和衝刺 | `she leaps and the motion ramps into extreme slow motion, hanging at the top of the jump, then ramps back to fast speed as she shoots toward the boss` | 慢的那段身體穩；加速那段模糊，變形不明顯 | 時流加速（51） |

### V-D 衝刺（dash，16～19）

漫畫用 **motion lines／speed lines（動線、速度線）** 表示速度；影片用 **motion blur（動態模糊）**。**Itano circus（板野馬戲團）** 是動畫師板野一郎的招牌：大量飛彈拖著扭轉、交纏的煙霧軌跡。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 16 | 速度線衝刺 speed-line dash | 她往前衝，背景拉出放射狀或平行的速度線 | 中距離；熱血、快 | `she dashes forward at high speed, speed lines streaking past her along the direction of motion, background blurred` | 速度線和模糊背景遮住背景細節 | 疾風步（12）：`she dashes forward in a blur, dust lines streaking behind her` |
| 17 | 動態模糊衝刺 motion-blur dash | 她的身體和四肢帶著方向一致的模糊，背景跟著拉長 | 中距離；寫實、快 | `she sprints forward with natural directional motion blur on her limbs and hair, the background streaking behind her` | 模糊本身遮住手腳變形 | 雷紋疾走（48） |
| 18 | 螺旋光軌衝刺 spiraling light trails | 她衝刺時身後拖出好幾條扭轉、交纏的光軌，像板野馬戲團的飛彈煙跡 | 長距離；華麗、很有看頭 | `she races forward trailing several twisting, spiraling ribbons of light that curl and weave behind her, like spiraling missile contrails` | 光軌填滿背景，背景不一致不明顯 | 光速衝刺（39）：`she dashes forward in a streak of white-gold light, a clean bright light trail stretching behind her` |
| 19 | 低身衝刺 low dash | 她壓低身體貼地往前衝，劍拖在身後 | 中距離；蓄勢、準備攻擊 | `she drops low and dashes forward close to the ground, sword trailing behind her, snow spraying from her boots` | 低姿勢身體變化小 | 烈焰疾步（4）或雷紋疾走（48） |

### V-E 殘影分身（afterimage，20～21）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 20 | 直線殘影 afterimage trail | 她快速前進，身後排著一串越來越淡的自己 | 中距離；快、清楚 | `translucent copies of her trail behind in a straight line as she speeds toward the boss, each afterimage fading smoothly` | 殘影交代路線；但殘影要跟本尊同一套衣服、同一種強化狀態 | 時空殘影（52）、幻光殘像（67） |
| 21 | 殘影分身 afterimage clones | 兩三個半透明的她同時出現在路線上，最後合成一個 | 中距離；幻術感 | `two or three shimmering translucent copies of her appear along her path toward the boss, then merge back into her as she arrives` | 多個身影讓眼睛忙不過來，小瑕疵不明顯；殘影是她自己的幻影，不是別人 | 幻光殘像（67）：`shimmering illusory afterimages of her trail behind as she speeds forward` |

### V-F 滑行（glide／slide，22～24）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 22 | 冰面滑行 ice glide | 腳下鋪出一條霜路，她站著滑過去，身後拖著冰晶 | 中長距離、冰面或雪地；順、優雅 | `a thin frost path forms under her boots and she glides forward, ice crystals trailing behind her` | 腳不用交替踩，不會出現腳步錯亂 | 冰面滑行（50） |
| 23 | 地面滑行 ground slide | 她壓低身體貼地滑行一段 | 短中距離；閃避感 | `she drops into a low slide across the icy ground toward the boss, ice spray fanning out behind her` | 低姿勢、單一方向 | 失重滑行（28） |
| 24 | 踏浪滑行 water glide | 腳下一片薄水流推著她前進，身後一道水痕 | 中距離、有水的場景 | `she glides forward on a thin sheet of water that flows ahead of her boots, a smooth wake trailing behind her` | 同 22 | 踏浪滑行（8） |

### V-G 踏空（air steps，25～26）

動畫裡角色能踩著空氣在空中走，例如《咒術迴戰》宿儺的「空中歩行」。遊戲裡也有 **double jump（二段跳）**：在空中再跳一次。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 25 | 踏空階梯 air steps | 她在空中一步一步往前踩，每踩一下，腳下就亮出一片小小的光或冰，像看不見的階梯 | 長距離、中間是空的（斷橋、深谷）；穩、一步步逼近 | `she runs forward through the air, each step landing on a small glowing platform that appears under her boot and fades behind her, like an invisible staircase leading toward the boss` | 每一步都看得到落點，距離被一段段交代；不會從起跳直接跳到終點 | 白羽輕步（24）：`each step leaving a soft glowing print`；冰系改成 `a small glowing ice platform` |
| 26 | 空中二段跳 mid-air double jump | 跳到最高點時，她在空中再蹬一下，往前再衝一段 | 中距離；延伸跳躍 | `at the top of her leap she kicks off the air a second time, a small ring of light bursting under her boot, and surges further toward the boss` | 第二次蹬可以把兩段跳躍接起來，補上中途 | 輕身躍進（25） |

### V-H 光化與粒子（light／particle form，27～28）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 27 | 光化衝刺 light-form dash | 她化成一道光往前衝，光的顏色就是她氣場的顏色，到了再變回人形 | 長距離；華麗 | `she turns into a streak of light the same color as her aura and shoots forward toward the boss, then reforms into herself, her aura, hair color and glowing veins unchanged` | 化成光的那幾格沒有身體，不會變形；但變回來時最容易換狀態，要寫明狀態不變 | 光速衝刺（39） |
| 28 | 化成粒子移動 particle drift | 她的身體散成一群發光粒子（冰晶、火星、花瓣），粒子往前飛，再聚回人形 | 長距離；夢幻、奇幻 | `her body breaks into a swirling stream of glowing particles that keeps her outline and colors, the stream flows forward toward the boss and gathers back into her, same aura and hair color` | 散開和聚攏可以遮住接點；聚回來時檢查服裝和狀態 | 星塵疾行（59）：`a trail of glittering star dust streams behind her` |

### V-I 影子潛行（shadow step，29）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 29 | 影子潛行 shadow step | 她沉進地上自己的影子，影子貼地快速滑向 Boss，再從影子裡站起來 | 中距離、地面有影子或暗處；暗殺感 | `she sinks into her own shadow on the ground, the shadow races along the ground toward the boss, and she rises out of it a few strides from the boss, her aura glowing as she emerges` | 在影子裡的那段沒有身體細節；出來時要接回強化狀態 | 暗影疾步（36） |

### V-J 傳送陣（magic circle，30）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 30 | 傳送陣推進 magic-circle launch | 腳下亮起魔法陣，光環升起包住她，把她往前推出去；魔法陣只用來推動她，不叫出任何東西 | 中距離；儀式感、蓄力 | `a magic circle lights up beneath her feet and rises as glowing rings around her body, pushing her into a faster stride toward the boss` | 光環包住身體時可以接鏡頭 | 魔法陣托身（57） |

### V-K 彈射（launch，31～33）

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞 | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 31 | 地面彈射 ground launch | 她腳下的地面炸開一圈衝擊波，把她像砲彈一樣彈出去 | 中長距離；爆發力 | `the ground under her boots bursts into a ring of force and she is launched forward like a shot, debris and snow trailing behind her` | 衝擊波和碎屑遮住起跳那一刻 | 踏地彈躍（16） |
| 32 | 冰柱彈射 ice-pillar launch | 腳下升起一根冰柱或石柱，把她往上往前頂出去 | 中距離、需要高度；奇幻 | `a pillar of ice surges up under her boots and launches her up and forward toward the boss, ice fragments scattering` | 柱子交代了高度變化 | 霜晶護甲（49）的冰系、踏地彈躍（16） |
| 33 | 蹬牆彈射 wall-kick launch | 她踩上旁邊的牆或柱子，蹬一下往前彈出去（跑酷的 wall run 是沿著牆跑幾步） | 短中距離、旁邊有牆；靈活 | `she plants one boot on the stone wall beside her and kicks off it, launching herself forward toward the boss` | 蹬牆動作短，接點好藏 | 踏地彈躍（16） |

### V-L 剪接：把長距離剪得可信（editing，34～42）

這些不是她的動作，是剪輯上的接法，用來把「起跳」和「到達」之間接得順。可以跟上面任何一種移動搭配。

| 編號 | 中文／英文 | 樣子 | 何時用 | 英文提示詞（下一個鏡頭的開頭） | 藏 AI 弱點 | nnmagic 相容 |
|---|---|---|---|---|---|---|
| 34 | 動作中切 match cut on action（cutting on action） | 上一個鏡頭她正在起跳，下一個鏡頭從同一個動作的中間接下去，看起來是連續的 | 任何距離；最基本的接法 | `the leap is already in motion at the start of the shot, continuing the same jump from the previous shot, same direction` | 眼睛跟著動作走，不會注意接點的小差異 | 任何加速魔法 |
| 35 | 甩鏡轉場 whip pan | 鏡頭快速橫甩，畫面糊成一片條紋，甩完已經是下一個位置 | 中長距離；快、有衝勁 | `fast whip pan blur in the direction she is moving, then the shot settles on her further along toward the boss` | 糊掉的那幾格什麼都看不清，接點完全被遮住 | 任何加速魔法 |
| 36 | 變速銜接 speed ramp transition | 前一個鏡頭結尾加速變糊，下一個鏡頭從模糊中慢下來 | 中距離；節奏變化 | `the shot ends as her motion speeds up into a blur, the next shot begins in that blur and slows down as she nears the boss` | 模糊遮接點 | 時流加速（51） |
| 37 | 閃白格／塗抹格轉場 flash frame／smear frame | 接點放一兩格全白或全亮的畫面，或一格拉長的色塊 | 任何距離；衝擊感 | `a one-or-two-frame white flash at the cut, then she is further along, same aura and hair color` | 一兩格的閃光遮住狀態差異；但閃光後一定要檢查狀態有沒有變 | 任何強化魔法，閃光顏色跟氣場同色 |
| 38 | 插入 Boss 反應 cutaway to boss reaction | 中間插一個 Boss 的鏡頭：牠抬頭、眼睛跟著她移動、舉起爪子 | 長距離；讓 Boss 也有反應 | `cutaway to the boss reacting, its eyes tracking her as she flies toward it, claw rising` | 插入鏡頭期間不用拍她，回來時她已經前進一段，距離就合理了；Boss 要一直看著她 | 不影響 |
| 39 | J-cut 聲音先到 J-cut | 下一個鏡頭的聲音（風聲、落地聲、魔法聲）在畫面切過去之前就先出現 | 任何距離；讓剪接聽起來順 | 後製做法：把下一個鏡頭的聲音往前移 0.3～0.5 秒 | 耳朵先接受了下一個畫面，眼睛比較不會覺得跳 | 魔法聲照 nnreels 硬規則第 13 條 |
| 40 | 衝擊格 impact frame | 動畫在碰撞瞬間放 2～4 格高對比的閃光畫面（黑白或單色反轉） | 到達或對擊那一下；力量感 | `a two-to-four-frame high-contrast impact flash at the moment she lands or clashes, then back to normal colors` | 衝擊格遮住碰撞瞬間的變形 | 對擊後魔法爆開（nnreels 硬規則第 17 條） |
| 41 | 遠景交代距離 wide shot of the gap | 插一個大遠景，同時看到她、中間的距離和 Boss，讓觀眾知道還有多遠 | 長距離；交代空間 | `extreme wide shot showing her small on the bridge, the long gap, and the colossal boss far ahead` | 遠景裡人小，細節不用準；但要看得出她的強化光色 | 不影響 |
| 42 | 跟隨鏡頭一路跟拍 continuous tracking | 鏡頭跟著她一起飛或跑，一路從起點跟到 Boss 面前，不切 | 中長距離；臨場感 | `the camera tracks alongside her the whole way, following her from the leap to the moment she reaches the boss, one continuous move` | 沒有接點就沒有接點跳掉；但一個鏡頭太長容易變形，只適合 3～4 秒內跟完 | 任何加速魔法 |

## 三、抽籤規則

1. **先看距離**：短距離（幾步）從 6～10、19、23、33 抽；中距離從 1～5、16～24、26、30～32 抽；長距離（中間隔著斷橋、深谷、很遠的 Boss）從 5、7、11～14、18、25、27、28 抽，並搭配剪接類。
2. **再看這次的魔法**：抽到的移動方式要能配這次的 nnmagic 魔法（看「nnmagic 相容」欄）；配不上就重抽。
3. **長距離一定加一個剪接類**（34～42），或選一個本身就拍得到中途的移動（7、25、42）。
4. **衝突就重抽**：會讓 Boss 出畫、方向反掉、她手上沒劍、或強化狀態消失的組合，重抽那一項。
5. 抽法照 nnreels：用亂數，不固定種子；岡育指定就照指定。

## 四、「長距離接近 Boss」做法

用在她和 Boss 之間距離很長、需要 4～7 秒才到得了的時候（例如 18～25 秒）。

1. **先在故事板寫清楚三段**：起跳（在哪裡、什麼姿勢）→ 中途（用哪種移動、經過哪裡）→ 到達（在 Boss 面前哪裡、什麼姿勢）。每一段都寫強化狀態。
2. **拆成 2～3 個短鏡頭**：
   - 鏡頭 A（約 2 秒）：起跳或出發，動作做到一半就切（動作中切，34）。
   - 鏡頭 B（約 2～3 秒）：中途。拍她在空中、踏空、殘影或光軌，背景裡看得到 Boss 越來越大。
   - 鏡頭 C（約 2 秒）：到達，接對峙或對擊（nnreels 硬規則第 17 條）。
3. **接不上時**：在鏡頭之間加插入 Boss 反應（38），或用甩鏡（35）、閃白格（37）遮接點；聲音用 J-cut（39）。
4. **每個鏡頭都接狀態延續句**（第五節），起始格先對照故事板（nnreels 硬規則第 15 條）。
5. **每個鏡頭先生 2 版**（nnreels 硬規則第 16 條），挑中途看得到、狀態沒跳的那版。

### 範例：橡皮鴨自由版 18～25 秒

問題：18 秒切到奔跑鏡頭後，霜氣、銀藍髮尾、青色光紋和繞身冰晶都不見了；20.5 秒她在橋上躍起，21 秒已經貼在鴨嘴前。

| 秒數 | 鏡頭 | 移動方式 | 畫面 | 強化狀態 |
|---|---|---|---|---|
| 18～20 | A 起跳 | 3 大跳拋物線＋34 動作中切 | 她在冰橋上蹬地躍起，身體往右前方的巨鴨飛出去，跳到一半切 | 霜氣、銀藍髮尾、青色光紋、繞身冰晶都在 |
| 20～22.5 | B 中途 | 25 踏空階梯（冰） | 她在冰橋斷掉的空中一步步往前踩，每一步腳下亮出一片冰台，巨鴨在右前方越來越大，眼睛盯著她 | 同上，冰台跟冰晶同一個顏色 |
| 22.5～25 | C 到達與對擊 | 34 動作中切＋40 衝擊格 | 她從最後一片冰台躍向鴨嘴，劍砍在鴨嘴上，衝擊格一閃，冰晶爆開 | 同上，對擊後冰霜魔法爆開 |

鏡頭 B 英文提示詞：

```
she runs forward through the air above the broken ice bridge, each step landing on a small glowing ice platform that appears under her boot and fades behind her, moving toward the towering rubber duck far ahead on the right, the duck growing larger as she approaches, its eyes locked on hers, the duck stays visible the whole time, slow motion, her frost power-up stays exactly as before: a steady cyan frost aura around her body, silver-blue glowing hair tips, cyan glowing veins on her suit, ice shards circling her, same sword in her right hand
```

## 五、移動中保持強化狀態

每個移動鏡頭都在動作後面加這一句，把這次的強化狀態逐項寫出來：

```
her power-up stays exactly as in the previous shot throughout the move: [氣場], [髮色或髮尾], [發光紋路], [繞身的碎片或粒子], same brightness and color, same outfit, same sword in her right hand
```

冰霜版：

```
her frost power-up stays exactly as in the previous shot throughout the move: a steady cyan frost aura around her body, silver-blue glowing hair tips, cyan glowing veins on her suit, ice shards circling her, same brightness and color, same outfit, same sword in her right hand
```

容易掉狀態的地方：
- **換鏡頭的第一格**：新鏡頭常常重新畫一次她，最容易把特效拿掉。起始格要挑有完整強化狀態的那一格。
- **化成光、粒子、影子的移動**（8、27、28、29）：變回來的時候要檢查。
- **閃白格、衝擊格之後**（37、40）：閃光後的第一格要檢查。
- **殘影和分身**（20、21）：殘影也要有同樣的強化狀態。

## 六、生成後檢查

- 每個移動鏡頭的強化狀態還在嗎？顏色、亮度一樣嗎？
- 看得到她怎麼過去嗎？有沒有從起跳直接跳到已經到達？
- 她移動的方向一直朝 Boss 嗎？Boss 一直在畫面裡、一直看著她嗎？
- 劍一直在右手、同一把嗎？
- 有沒有多出披風、別人或 Boss 手上的武器？（nnreels 硬規則第 18 條）

## 七、和其他 nn 技能的關係

- **nnmagic**：移動方式只能配強化自身或加速的魔法；本庫每一項都標了對應的 nnmagic 編號。
- **nnreels**：硬規則第 2、10、11、12、15、17、18 條；之後可以併成池子 V。
- **nninterpolation**：「讓 AI 影片看起來絲滑的剪輯手法」講短鏡頭、慢動作、切在動作中間；本庫剪接類是它的延伸，專講長距離。
- **nnblocking**：移動中的鏡頭角度和站位照池子 T。

## 來源

| 主題 | 來源 |
|---|---|
| 吊鋼絲武打 wire fu | [Wikipedia: Wire fu](https://en.wikipedia.org/wiki/Wire_fu_film) |
| 輕功 qinggong | [Wikipedia: Qinggong](https://en.wikipedia.org/wiki/Qinggong) |
| 瞬步 shunpo | [GameRant: Bleach Shunpo, Explained](https://gamerant.com/bleach-shunpo-explained/) |
| 瞬身術 body flicker | [Narutopedia: Body Flicker Technique](https://naruto.fandom.com/wiki/Body_Flicker_Technique)（搜尋結果摘要） |
| 瞬間移動 teleportation | [Wikipedia: Teleportation in fiction](https://en.wikipedia.org/wiki/Teleportation_in_fiction) |
| 塗抹格 smear frames | [Bloop Animation: The Art of Smear Frames](https://www.bloopanimation.com/the-art-of-smear-frames/) |
| 衝擊格、塗抹格、速度線 | [Slopcannon Director's Wiki: Impact frames, smears and speed lines](https://slop.cc/wiki/impact-frames-and-smears) |
| 漫畫動線 motion lines | [Japanese with Anime: Manga Motion Lines](https://www.japanesewithanime.com/2020/03/motion-lines.html) |
| 動態模糊 motion blur | [Wikipedia: Motion blur](https://en.wikipedia.org/wiki/Motion_blur) |
| 板野馬戲團 Itano circus | [Wikipedia: Itano Circus](https://en.wikipedia.org/wiki/Itano_Circus) |
| 殘影 speed echoes | [TV Tropes: Speed Echoes](https://tvtropes.org/pmwiki/pmwiki.php/Main/SpeedEchoes)（搜尋結果摘要） |
| 蟲洞 wormhole | [Wikipedia: Wormhole](https://en.wikipedia.org/wiki/Wormhole) |
| 子彈時間 bullet time | [Wikipedia: Bullet time](https://en.wikipedia.org/wiki/Bullet_time) |
| 變速 speed ramp | [Flashboards: Speed Ramp](https://flashboards.yaroflasher.com/learn/post-production/speed-ramp/) |
| 空中歩行 airwalk | [GameRant: Sukuna's Airwalk Technique](https://gamerant.com/jujutsu-kaisen-jjk-gege-reveals-sukuna-airwalk-technique/) |
| 影子移動 shadow walker | [TV Tropes: Shadow Walker](https://tvtropes.org/pmwiki/pmwiki.php/Main/ShadowWalker)（搜尋結果摘要） |
| 動作中切 cutting on action | [Wikipedia: Cutting on action](https://en.wikipedia.org/wiki/Cutting_on_action) |
| 甩鏡 whip pan | [Wikipedia: Whip pan](https://en.wikipedia.org/wiki/Whip_pan) |
| J-cut、L-cut | [Epidemic Sound: J-cuts vs. L-cuts](https://www.epidemicsound.com/blog/j-cuts-and-l-cuts/) |
| 插入鏡頭 cutaway | [FilmDaft: Cutaway Shot](https://filmdaft.com/cutaway-shot-in-film-definition/)（搜尋結果摘要） |

查證日期：2026-12-30。標「搜尋結果摘要」的頁面打開時被擋，只依搜尋結果的摘要確認名稱和意思。
