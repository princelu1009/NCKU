---
title: "Exploring the \"Internet from space\" with Hypatia"
authors: [Simon Kassing, Debopam Bhattacherjee, André Baptista Águas, Jens Eirik Saethre, Ankit Singla]
venue: "ACM IMC 2020（Internet Measurement Conference），2020-10-27～29，線上"
doi: 10.1145/3419394.3423635
code: https://github.com/snkas/hypatia
tags: [LEO, simulator, Hypatia, ns-3, satgenpy, shortest-path, access-satellite, RTT, TCP, congestion-control, path-churn, Starlink, Kuiper, Telesat]
---

## Citation
S. Kassing\*, D. Bhattacherjee\*, A. B. Águas, J. E. Saethre, A. Singla, "Exploring the 'Internet from space' with Hypatia," in *Proc. ACM IMC '20*, 2020, 16 pages. DOI: 10.1145/3419394.3423635

ETH Zürich；\*前兩位作者順序用丟硬幣決定。

## 一句話總結
這篇不是路由論文，而是「**一個工具＋用這個工具做的量測**」。作者做了 **Hypatia**：建在 ns-3 上、會考慮衛星高速移動的封包級 LEO 模擬器，另外附 Cesium 3D 視覺化。

用 Starlink S1、Kuiper K1、Telesat T1 和全球前 100 大城市做實驗，得到三個重點：

1. **RTT 一直在變**：就算網路是空的，Manila→Dalian 也在 25～48 ms 之間跳。
2. **TCP 很吃虧**：路徑變短 → 封包亂序 → NewReno 誤以為掉包、cwnd 砍半；路徑變長 → Vegas 誤以為壅塞、吞吐量崩掉。
3. **瓶頸到處跑**：流量和路由規則都固定，但衛星在動，每條 link 上的流量組合一直換。

路由部分只有最短路（Floyd-Warshall），每 100 ms 重算一次。

**English:** Hypatia is an ns-3–based packet-level simulator plus a Cesium visualizer for LEO mega-constellations. With Starlink S1, Kuiper K1, Telesat T1 and the 100 most populous cities, the paper shows that RTTs vary a lot even on an empty network, that both loss-based (NewReno, hit by reordering) and delay-based (Vegas) TCP suffer, and that a fixed traffic matrix over fixed shortest-path routing still produces moving bottlenecks. Routing is plain shortest path recomputed every 100 ms.

---

## 0. 背景知識

### 0.1 最小仰角 l（§2.1，Fig. 1）
- 衛星在地面站天空中的仰角 ≥ l 才能連線。
- l 越小 → 看得到的衛星越多，但越靠近地平線，訊號越差。
- 本文用的值：Starlink 25°、Kuiper 30°、Telesat 10°（Telesat 的 10° 作者自己也懷疑可不可行）。
- 程式裡不是直接算仰角，而是設一個「GSL 最長距離」。Starlink 550 km 約 1,090 km，換算約 26° 仰角。

### 0.2 三個星座的第一層（Table 1）
| 星座 | 層 | 高度 | 軌道數 × 每軌衛星 | 傾角 | 最小仰角 |
|---|---|---|---|---|---|
| Starlink | S1 | 550 km | 72 × 22（1,584 顆） | 53° | 25° |
| Kuiper | K1 | 630 km | 34 × 34（1,156 顆） | 51.9° | 30° |
| Telesat | T1 | 1,015 km | 27 × 13（351 顆） | 98.98° | 10° |

注意：§4 單一路徑和 §5.4 頻寬實驗用的是 **Kuiper K1**，不是 Starlink。

### 0.3 +Grid
每顆衛星 4 條 ISL：同軌前後各 1 條、左右相鄰軌道各 1 條，形成網格。名字來自 [[Network_topology_design_at_27000_km_hour]]（Motif）。Hypatia 的 ISL 固定不換。

### 0.4 TLE 和 SGP4
- **TLE（Two-Line Element）**：描述一顆衛星軌道的兩行文字（傾角、RAAN、平近點角、每天繞幾圈…）。
- **SGP4**：讀 TLE，算出任意時間的衛星位置。TLE 是食譜，SGP4 是照食譜煮。
- 2020 年這些星座還沒發射完，所以 Hypatia 用申請文件的參數**自己產生** TLE。
- 用 Hypatia 時 SGP4 是內建的，不用自己處理。

---

## 1. Problem
- **Problem**（§1、§2.5）：HotNets 2018 的 position paper（例如 [[Delay_is_Not_an_Option_Low_Latency_Routing_in_Space]]）指出 LEO 的路由和壅塞控制會有問題，但沒有工具能在「路由器本身在高速移動」的情況下做封包級實驗。
- 既有工具都不夠：SNS3 只做 GEO；Motif 只算距離和 hop 數；GMAT、SaVi 只能看軌道。
- **Target**：一個開源工具，能放進任意軌道、地面站、路由、壅塞控制，並量化 LEO 動態對 RTT、TCP、路由的影響。
- **Formulation**：沒有。工具＋量測論文。

---

## 2. Hypatia 的架構（§3）

### 2.1 兩個步驟
1. **satgenpy（Python，事先算好）**
   - 產生 TLE、+Grid ISL
   - 每個時間步：算每個城市看得到哪些衛星 → 建圖 → Floyd-Warshall 最短路
   - 寫出 `fstate_<t>.txt`：「在節點 X，要去城市 Y，下一跳是 Z」
2. **ns-3（C++，封包級模擬）**
   - 每個時間步載入新的 `fstate`
   - 衛星位置**持續**更新，每個封包的延遲用當下距離算
   - 跑 ping / TCP / UDP，輸出 log

一句話：**路由是事先算好的，衛星移動和延遲是即時算的。**

### 2.2 各元件
| 元件 | 做法 | 備註 |
|---|---|---|
| TLE | 從申請文件參數產生 | 圓軌道、等距、RAAN 均勻 |
| ISL | +Grid，每顆 4 條 | 固定，不支援動態 ISL |
| GSL | 每個 GS、每顆衛星 1 個介面，可送給任何範圍內的對端 | 假設無干擾、換手不掉包 |
| 地面站 | 固定位置、多天線（gateway 型） | 不是一般家用天線 |
| 路由 | 每 100 ms 用 Floyd-Warshall 算最短路 | 只支援「依目的地」的靜態路由表 |
| 視覺化 | Cesium | 軌道、天空視角、路徑、link 擁擠程度 |

### 2.3 跑多快（§3.4，Fig. 2）
- 瓶頸是「每個封包的事件處理」，不是星座大小。
- 單核：10 Gbit/s 跑 10 秒 → UDP 約 33 分鐘、TCP 約 100 分鐘。
- 所以大型 TCP 實驗通常把 link 速率調低（論文用 10 Mbps）。

---

## 3. 輸入與輸出：小例子
程式在 `hypatia_toy/`：

- `hypatia_toy.py` + `hypatia_toy_output.txt`：48 顆衛星（6 軌 × 8 顆，1,200 km）、台北/東京/雪梨，10 秒一步，跑 300 秒。產生的檔案格式和 satgenpy 一樣（軌道是簡化的圓軌道，ns-3 沒有實際跑）。
- `srv6_vs_hypatia_toy.py` + 輸出：比較「依目的地查表」和「SRv6 把路徑寫進封包」（見第 9 節）。

### 3.1 satgenpy 的輸入檔
| 檔案 | 內容 | 例子 |
|---|---|---|
| `tles.txt` | 第一行「軌道數 每軌顆數」，之後每顆衛星 3 行 | `6 8`、`toy_48 0`、TLE 兩行 |
| `isls.txt` | 每行一條 ISL | `0 1`（同軌）、`0 8`（隔壁軌） |
| `ground_stations.txt` | 城市 ID、名稱、經緯度、xyz | `0,Taipei,25.03,121.57,…` |
| `description.txt` | GSL / ISL 最長距離 | `max_gsl_length_m=3132046…` |

城市的節點編號排在衛星後面：台北 = 48、東京 = 49、雪梨 = 50。

### 3.2 satgenpy 的輸出：路由表
`dynamic_state_10000ms_for_300s/fstate_<時間 ns>.txt`，每行是 `目前節點, 目的城市, 下一跳, 我的介面, 對方介面`：

```
48,49,9,0,4    台北 → 東京：先上衛星 9
9,49,49,4,0    衛星 9 → 東京：直接下地
```

- t = 0：台北→東京走 48 → 9 → 49，RTT 39 ms。
- 只寫「有改變的行」：`fstate_0` 有 150 行，t = 20 s 那個檔是空的。
- t = 70 s：衛星 9 離開台北的範圍，新的一行 `48,49,43,0,4` → 改走 48 → 43 → 3 → 49，RTT 從 **39 跳到 64.5 ms**（§4.1 RTT 跳動的縮小版）。

### 3.3 ns-3 的輸入與輸出
- 輸入 `config_ns3.properties`：指向上面的資料夾，設定更新間隔、link 速率、queue 大小，以及流量：
  - ping：`pingmesh_endpoint_pairs=set(48->49)`
  - TCP：`schedule.csv`，例如 `0,48,49,100000000000,0,,`（flow 0、台北→東京、大小、t = 0 開始）
- 輸出 `logs_ns3/`：每個 ping 的 RTT；每條 TCP flow 的 RTT、cwnd、進度；link 利用率。
- 流量是**自己設計的**。論文用 100 城市隨機配對，作者自己說「不具代表性」。

---

## 4. Hypatia 的最短路怎麼選接入衛星（論文只寫一句，細節在程式）
論文 §3.1 只說地面站可以「連多顆」或「只連最近一顆」。實際邏輯在 `satgenpy/satgen/dynamic_state/fstate_calculation.py`。預設的 `algorithm_free_one_only_over_isls`：

**目的端**：每顆衛星 `curr` 各自挑一顆目的端接入衛星 `b`
```
dst_sat(curr, d) = 讓「ISL 距離(curr → b) + GSL 距離(b → d)」最小的 b
```

**來源端**：每一對 (s, d) 各自挑一顆來源接入衛星 `a`
```
src_sat(s, d) = 讓「GSL 距離(s → a) + 從 a 到 d 的距離」最小的 a
```

意思是：
- 同一個城市送往不同目的地，可以從**不同衛星**上去。
- 兩端的接入衛星都是**依目的地**挑的，這是最樂觀的設定（假設地面站能同時對所有看得到的衛星送封包）。

Hypatia 內建的其他選項：
| 演算法 | 接入規則 | 用途 |
|---|---|---|
| `algorithm_free_one_only_over_isls` | 兩端都依目的地選 | 論文主實驗 |
| `algorithm_paired_many_only_over_isls` | 每個城市只連最近的一顆 | 「最近衛星」版的最短路 |
| `algorithm_free_one_only_gs_relays` | 不用 ISL，靠地面站中繼 | 附錄 A（bent-pipe） |
| `algorithm_free_gs_one_sat_many_only_over_isls` | GS 1 個介面、衛星多個 | |

---

## 5. 單一路徑的結果（§4，Kuiper K1，200 s）

**這一節在做什麼**：先不看整個星座，而是放大看 3 對城市（Rio → St. Petersburg、Manila → Dalian、Istanbul → Nairobi），問「用這個網路時，一條連線實際會遇到什麼」。

一句話：**5.1 說明路徑一直在變；5.2 說明這些變化會騙 TCP 降速。**

### 5.1 傳送時會遇到的狀況（Fig. 3）
設定：網路是空的，來源每 1 ms ping 目的地一次，跑 200 秒。

**第一步：先檢查程式對不對**

| | networkx（「Computed」線） | ns-3 ping（「Pings」線） |
|---|---|---|
| 是什麼 | Python 的圖論函式庫，算最短路 | 在模擬器裡送虛擬封包、計時 |
| 怎麼算 RTT | 每 100 ms 把衛星凍結 → 路徑長度 ÷ 光速 × 2 | 封包一跳一跳送過去再回來，記錄收到時間 − 送出時間 |
| 有沒有封包 | 沒有，純計算 | 有（模擬的，不會真的送出電腦） |
| 衛星在途中有沒有動 | 沒有（快照） | 有 |
| 看得到繞路尖峰嗎 | 看不到 | 看得到 |

兩條線幾乎重疊 → Hypatia 新寫的部分（衛星移動、link 延遲、路由表載入、逐跳轉送）大概沒寫錯。

**這個檢查能證明什麼、不能證明什麼**
- 這是 **verification（驗證程式）**：「程式有沒有照我們的意思做？」
- 不是 **validation（驗證模型）**：「我們的模型符不符合真實世界？」
- 兩者用同樣的 TLE、同樣的 +Grid、同樣的「光速、無干擾」假設；假設不真實的話，兩個會一起錯，但還是會一致。
- 要 validation 需要真實量測（例如和真的 Starlink 資料比），2020 年做不到，論文也沒有聲稱。
- 論文原文也只說這是「對**部分**衛星相關程式碼的驗證」。

**第二步：真正的發現（使用者會遇到的狀況）**
- **換路時 RTT 跳一下**：Rio → St. Petersburg 在 t = 32.9 s 換到另一串衛星，96 → 111 ms。
- **不換路 RTT 也會慢慢飄**：衛星在動，link 一直變長變短。Manila → Dalian 在 25～48 ms 之間（將近 2 倍）；Istanbul → Nairobi 47～70 ms。
- **路徑可能整個消失**：St. Petersburg 太北，約 155～165 s 看不到任何仰角夠高的 Kuiper 衛星，連線中斷。
- **尖峰**：封包出發時走當時的最短路，途中路由表更新，封包到了一顆已經不在新路徑上的衛星，只好繞路。這只有 ns-3 看得到。

**Takeaway**：LEO 的延遲不穩定，視訊通話這類應用要以**最大 RTT** 來設計緩衝。

### 5.2 TCP 對這些變化的反應（Fig. 4、5）
設定：同樣的路徑，整個網路只有這一條 TCP 連線（沒有真正的壅塞）；10 Mbps、queue 100 個封包。

**TCP 背景**
- **cwnd（congestion window）**：TCP 允許同時在路上的封包數。
- 路徑大約能裝 **BDP**（頻寬 × RTT）個封包，再加上 queue 的 **Q** 個。
- 正常行為：cwnd 爬到 BDP + Q → queue 滿 → 掉一個封包 → cwnd 砍半 → 再爬（鋸齒狀）。

**NewReno 和 Vegas 是什麼**
- 兩個都是 **ns-3 內建的標準 TCP**，不是 Hypatia 設計的；在設定檔用 `tcp_socket_type=TcpNewReno` / `TcpVegas` 選。
- 選這兩個是因為它們分別代表兩大類壅塞控制：NewReno 看**掉包**、Vegas 看**延遲上升**。
- 測它們是為了看「**TCP 在 LEO 上好不好用**」，不是為了驗證 Hypatia。
- BBR 當時 ns-3 沒有成熟實作，所以沒測。ns-3 有的 TCP 都可以在 Hypatia 上跑。

**發現**
| 演算法 | 發生什麼 | 為什麼 |
|---|---|---|
| NewReno（看掉包） | Istanbul → Nairobi 約 140 s，cwnd 砍半，但其實沒掉任何封包 | 路徑突然短了約 16 ms，後送的封包走短路**超車**先到 → 接收端看到亂序、送出重複 ACK → TCP 以為掉包 |
| Vegas（看延遲） | Rio → St. Petersburg 約 33 s 後，吞吐量一直很低 | 路徑變長 → RTT 上升 → Vegas 以為網路壅塞、降速，之後再也沒恢復 |

**Takeaway**：TCP 用來判斷壅塞的兩個訊號（掉包、延遲）在 LEO 都可能騙人，因為路徑本身在變，TCP 會在沒有問題的時候降速。

### 5.3 這一節的結果有多可信
- 只有「ping vs networkx」是在檢查程式。
- 其他（RTT 跳動、TCP 被騙，還有第 6 節整個星座的結果）都是「**如果**星座照申請文件蓋、**如果**模型假設成立，就會這樣」的推論，沒有和真實網路比對過。

---

## 6. 全星座的結果（§5，100 城市、200 s）

### 6.1 RTT（Fig. 6、7）
- 排除距離 < 500 km 的城市對。
- 三個星座都有 > 80% 的連線，最大 RTT < 2 × 光速直線來回時間 → 大多比現在的光纖網路快。
- **意外的結果**：Telesat 衛星最少，RTT 卻最低、最穩；Starlink 比 Kuiper 差。
  - Telesat：仰角 10°，看得到的衛星多。
  - Starlink：每軌只有 22 顆、間距大，路徑常要在軌道之間 zig-zag。
- Starlink 的 max − min 中位數約 10 ms；超過 30% 的連線 max 比 min 大 ≥ 20%。
- 作者提醒：不要因此說 Telesat 設計比較好（低仰角訊號差；申請文件可能各家樂觀程度不同）。

### 6.2 換路次數（Fig. 8）
- 「換路」= 連續兩個時間步之間，路徑上有任何一顆衛星不同。
- 200 s 內中位數：Starlink、Kuiper 4 次，Telesat 2 次；10% 的連線 ≥ 7 次。
- Starlink 超過 1/3 的連線，hop 數最多和最少差 ≥ 2。
- 兩次換路之間有幾十秒，所以「更新路由」本身不是瓶頸。

### 6.3 時間步要多細（Fig. 9）
| 時間步 | 漏掉 ≥ 1 次換路的城市對 |
|---|---|
| 100 ms | 0.4% |
| 1000 ms | 6% |

結論：100 ms 是好的折衷。

### 6.4 頻寬（Fig. 10、14、15）
- 固定流量、長 TCP flow、固定最短路，看 Rio → St. Petersburg 路徑上沒用到的頻寬。
- 31% 的時間有超過 1/3 容量沒用到；如果星座凍結不動，只有 11%。
- 原因：每條 link 承載很多城市對，衛星一動，流量組合就一直換，TCP 來不及重新分配。
- 跨大西洋的 ISL 最擠。
- Takeaway：軌道可預測，可以**事先**把流量從快要變成瓶頸的 link 移走。

---

## 7. 限制與 future work（§7、附錄 A）
- GSL 模型最粗糙：沒有天線增益、干擾；地面站是 gateway，不是家用天線。
- 沒有 Doppler、天氣模型。
- 多路徑路由、多路徑壅塞控制要改程式。
- 附錄 A：bent-pipe（靠地面站中繼）Paris → Moscow 比走 ISL 多約 5 ms。

---

## 8. 值得讀的段落
| 段落 | 為什麼 |
|---|---|
| §3.1「Forwarding state」⭐ | 路由的全部說明，搭配本筆記第 4 節 |
| §3.1「GS-satellite connectivity」 | 所有對接入的理想化假設 |
| §4.1 + Fig. 3 | RTT 跳動和繞路尖峰 |
| §4.2 + Fig. 4–5 ⭐ | 亂序讓 NewReno 砍半、Vegas 崩潰 |
| §5.1 + Fig. 6–7 | 為什麼 Telesat 衛星少反而快 |
| §5.3 + Fig. 9 | 100 ms vs 1000 ms 時間步 |
| §5.4 + Fig. 10 | 路由、流量都固定，瓶頸照樣跑 |

---

## 9. 讀後評論

### 優點
- 開源、可以直接改，後來很多 LEO 論文都用它當平台。
- 把「路由器在動」對 TCP 的影響講得很具體，這只有封包級模擬看得到。
- 對 100 ms 時間步這個近似有做敏感度分析。

### 限制
- 路由只有最短路，而且「依目的地選接入衛星」這件事正文沒寫，只能讀程式碼才知道。
- 接入是理想化的（無干擾、無換手成本、多天線），所以任何「接入穩定」的好處在 Hypatia 裡都看不出來。
- 只支援「依目的地」的路由表：不能依來源或服務類別走不同路徑，SRv6 這類「路徑寫在封包裡」的做法需要改 ns-3（見 `hypatia_toy/srv6_vs_hypatia_toy.py`）。
- 流量是隨機配對，不具代表性。
- TCP 大流量模擬很慢。

### 對研究的啟示
1. 比較路由方法時，**接入規則要當成獨立的變數**，並寫清楚每個方法用哪一種。
2. 想證明「少換路」或「接入穩定」有好處，要加上換手成本，或用 TCP 長流量測亂序。
3. 「事先把流量移離快要變擠的 link」可以當作預測型負載平衡的 motivation。

---

## 10. 對 MCSR 復現的意義
（這節只和我們的 MCSR-on-Hypatia 復現有關。）

### 10.1 RTT 差距來自接入規則
- 第一版 MCSR（γ 規則，每個城市固定一顆衛星）：188.4 ms，Hypatia 最短路 80.1 ms。
- 給同樣的接入衛星，分段（SRD）本身造成的路徑增長約 0%。
- 來源端改成依目的地選（`NET_SRC_ACCESS=best`）→ 比值中位數 1.14。
- 原因就是第 4 節：Hypatia 最短路兩端都依目的地選衛星，MCSR 不是。

### 10.2 建議的三組比較
| 比較 | MCSR 設定 | Hypatia baseline |
|---|---|---|
| 都用最近衛星 | `MCSR_ACCESS=nearest` | `algorithm_paired_many_only_over_isls` |
| 都依目的地選 | `NET_SRC_ACCESS=best` | `algorithm_free_one_only_over_isls` |
| 論文原設定 | γ / `gamma_dir` | 最近衛星版 |

### 10.3 其他注意事項
- **時間步**：目前用 1000 ms，比較換路次數時改用 100 ms（§5.3）。
- **TS 換路太頻繁**：100 s 內 34 次（SPF 3 次），依 §4.2 可能讓 TCP 因亂序降速，建議用 TCP 長流量測。
- **SRv6**：Hypatia 不支援，我們的 v2 用 `fstate_sr` 走出相同路徑，但沒有 header 成本，也不能讓不同服務類別在同一次模擬裡混跑。
- **A、J 屬性**：路由事先算好，看不到即時 queue，我們用 M/M/1 估計。
- **MCSR 的收斂時間圖（Fig. 10、14）**：Hypatia 不模擬路由訊息，做不出來。

---

## 11. 和其他筆記的關係
- [[Network_topology_design_at_27000_km_hour]]（Motif）：同一個實驗室；+Grid 名字的來源；只算距離和 hop，本文補上封包級。
- [[Delay_is_Not_an_Option_Low_Latency_Routing_in_Space]]（Handley）：本文在回應的 position paper 之一；zig-zag 現象在 Fig. 13 再次出現。
- [[Enabling_Low-latency-capable_Satellite-Ground_Topology_for_Emerging_LEO_Satellite_Networks]]（CSGI）：專門研究地面站怎麼選衛星，和第 4 節同一個主題。
- [[OSPF_in_Low_Earth_Orbit_Stability_overhead_and_routing_dynamics]]：用改過的 Hypatia 產生拓樸，再接真的 OSPF 容器，是繞過「只有靜態路由」的一種做法。
- [[Network_Characteristics_of_LEO_Satellite_Constellations_A_Starlink-Based_Measurement_from_End_Users]]：真實 Starlink 量測，可對照本文的模擬預測。
- [[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]]：想減少的正是 §5.2 量到的換路。
- [[Multi-Attribute_Consistency_Segment_Resilient_Routing_for_LEO_Satellite_Mega_Constellations]]（MCSR）：用 Hypatia 當測試平台，見第 10 節。
- [[Clustered_Multi-Criteria_Routing_Algorithm_for_Mega_Low_Earth_Orbit_Satellite_Constellations]]（CMCR）：MCSR 的前身。
