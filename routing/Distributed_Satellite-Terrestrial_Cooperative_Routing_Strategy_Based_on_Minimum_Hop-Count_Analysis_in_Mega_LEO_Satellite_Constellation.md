---
title: "Distributed Satellite-Terrestrial Cooperative Routing Strategy Based on Minimum Hop-Count Analysis in Mega LEO Satellite Constellation"
authors: [Xin'ao Feng, Yaohua Sun, Mugen Peng]
venue: "IEEE Transactions on Mobile Computing, vol. 23, no. 11, pp. 10678–10693, Nov. 2024"
doi: 10.1109/TMC.2024.3380891
arxiv: 2404.00988 (v1, 2024-04-01)
affiliation: "北京郵電大學 網絡與交換技術國家重點實驗室（通訊作者 Yaohua Sun）"
tags: [LEO, satellite-routing, distributed-routing, minimum-hop, ground-relay, satellite-terrestrial-cooperation, load-balancing, source-routing, Walker-Delta, Starlink]
cited_by: "MCSR [14]（§I 當作「分散式路由」的例子）"
---

## Citation
X. Feng, Y. Sun, M. Peng, "Distributed Satellite-Terrestrial Cooperative Routing Strategy Based on Minimum Hop-Count Analysis in Mega LEO Satellite Constellation," *IEEE Transactions on Mobile Computing*, vol. 23, no. 11, pp. 10678–10693, Nov. 2024. DOI: 10.1109/TMC.2024.3380891. arXiv: 2404.00988.

> **閱讀方式**：初稿依 arXiv v1 的 HTML 全文整理；2026-11-18 已對照**正式出版版 PDF**（TMC vol. 23 no. 11，pp. 10678–10693，使用者上傳），內容和 arXiv 版一致。Alg. 2、Alg. 3、式 31–32 已依 PDF 補正，§5.2 補上從圖讀到的結果。

## 一句話總結
**問題**：巨型星座只靠 ISL 多跳轉送，端到端跳數多、延遲長；用 Dijkstra 建全網路由表又太重。**做法**：在地面放少量 **ground relay（GR）**，讓封包可以「下地再上天」抄捷徑（一次下行 + 一次上行 = 2 跳，可能取代十幾跳 ISL）。作者先把地球切成 N×M 格（每格剛好一顆衛星），用 O(1) 公式算兩顆衛星間的 **ISL 最少跳數**（Alg. 1）；再只拿「看得到 GR 的衛星（key node）」加上起終點建一張小圖 **KNBG**，在小圖上跑 Dijkstra，得到「最少跳數的骨架路徑」（Alg. 2，KNBG-MHCE）。來源衛星把骨架寫進封包標頭（source routing），沿途衛星只在「水平 / 垂直兩個方向」之間依佇列長度挑一個（Alg. 3），保證總跳數不變但能避開壅塞。**宣稱**：計算量比傳統 Dijkstra 少約 39 倍；端到端延遲比只用 ISL 的方法少 200 ms 以上；吞吐比 ISL-only 多 100% 以上，比其他「也用 GR」的方法多 13.3%（Ka 頻段 ISL）/ 32.5%（雷射 ISL）。

**English:** The paper adds a small set of ground relays (GRs) to a Starlink-like Walker-Delta shell so that a packet can go down to a GR and back up as a two-hop shortcut. It divides the Earth into N×M regions with one satellite per region, which gives an O(1) closed form for the ISL minimum hop count between two satellites (Alg. 1). It then builds a small "key node based graph" (KNBG) containing only satellites visible to a GR plus the source and destination satellites, and runs Dijkstra on it to obtain a minimum-hop skeleton (KNBG-MHCE, Alg. 2). The source writes the skeleton into the packet header. Each satellite then chooses locally between the one horizontal and one vertical direction that keep the path minimum-hop, using queue lengths (Alg. 3). Overloaded GR up/down links are redirected to a nearby gateway. Claims: about 39× fewer operations than Dijkstra, more than 200 ms lower end-to-end delay than ISL-only routing, and 13.3% (Ka) / 32.5% (laser) more throughput than other cooperative schemes. Access-satellite selection is explicitly out of scope.

---

## 0. 背景知識
### 這篇用到的名詞
| 名詞 | 意思 |
|---|---|
| **GR（ground relay）** | 地面中繼站。可以同時連好幾顆仰角夠的衛星，負責「下地再上天」。模擬裡有 25 個，平均緯度 28°。 |
| **SGL（satellite-ground link）** | 衛星—地面鏈路；下行和上行各算 1 跳。 |
| **SG / key node** | Satellite gateway：當下有 SGL 連到某個 GR 的衛星。所有 SG 合稱 key nodes。平均每個 GR 有 X = 10 顆。 |
| **RTPG** | Satellite Real-Time Position based Graph：把地球依軌道切成 N×M 個區域，每個區域同一時間剛好一顆衛星，用 (P, R) 兩個整數當衛星座標。 |
| **KNBG** | Key Node Based Graph：只含 key nodes + 起點 S_c + 終點 S_d 的小圖，邊權重是兩點之間的最少跳數。 |
| **KNBG-MHCE** | 在 KNBG 上跑 Dijkstra 得到「最少跳數估計」和骨架路徑。 |
| **Type I / Type II** | Type I = 只用 ISL 的方法（DSP、DIS、LSP）；Type II = 衛星 + GR 合作的方法（DSPCR、DISCR、LSPCR 和本文）。 |
| **Ka / laser ISL** | 兩種 ISL 設定：Ka 頻段 ISL 25 Mbps，雷射 ISL 2.5 Gbps。Ka 情況下 ISL 很慢、SGL 很快，GR 抄捷徑的好處特別大。 |

### 為什麼「下地再上天」會比較少跳
* +Grid 上從東亞到北美可能要十幾到二十幾跳 ISL。如果路上有一個 GR 同時看得到「靠近起點那邊的衛星」和「靠近終點那邊的衛星」，就能用 2 跳（下行 + 上行）跨過去。
* 這跟 [[Delay_is_Not_an_Option_Low_Latency_Routing_in_Space]] 的「用地面站當 relay」是同一個直覺，只是這篇把它系統化成一張圖（KNBG），再加上分散式的負載平衡。
* 代價：GR 的上下行可能變成熱點，所以 §3.4 有「GR 太忙就換旁邊的 gateway」的機制。

---

## 1. Problem
* **集中式**（virtual topology / virtual node / snapshot + Dijkstra）：路由表更新量大、計算重。
* **分散式、用全網資訊**（OSPF 類）：要泛洪；引用 Iridium 上 OSPF 收斂要 38.43 s。
* **分散式、只用本地資訊**：ELB 沒看自己的送出佇列；LSP 看了自己但沒看下一跳；TLR 兩個都看，但會「繞圈」造成多餘跳數。
* **改拓樸的方法**（動態 / 臨時 ISL）：和 Iridium、Starlink 用的規則 4-ISL「Manhattan」格子衝突，作者認為格子比較穩、比較好管。
* **最少跳數估計**：模擬法太慢；Walker 星座的 O(1) 估計 HCEM 不能直接用在「有 GR」的情況；在 3D 轉 2D 的圖上跑 Dijkstra 要 O((n+k)³)。
* 所以目標是：**分散式、低複雜度、跳數最少、還能避開壅塞**，並且把 GR 放進來。

## 2. Solution 概觀
```
來源衛星 S_c ──ISL 最少跳──> key node SG_a ──下行──> GR_k ──上行──> key node SG_b ──ISL 最少跳──> 目的衛星 S_d
            （骨架由 KNBG-MHCE 算，寫在封包標頭；ISL 段的每一跳由沿途衛星依佇列挑水平或垂直）
```
* 「骨架」= 經過哪些 key node / GR，以及每段 ISL 要走幾個水平跳、幾個垂直跳、往哪個方向。
* 骨架在來源算一次；ISL 段內的「先水平還是先垂直」由每顆衛星自己決定。只要水平、垂直的剩餘跳數都照扣，總跳數就一定是最少跳數。
* ⚠️ **起終點的接入衛星 S_c、S_d 是給定的**，論文明說不在討論範圍內（"out of scope"）。

---

## 3. 方法細節
### 3.1 星座模型與 RTPG（§II–III，式 1–9）
* Walker-Delta：N 條軌道、每軌 M 顆、相位因子 F、傾角 α。ΔΩ = 2π/N、ΔΦ = 2π/M、Δf = 2πF/(NM)。每顆衛星 4 條 ISL（2 同軌 + 2 跨軌）。
* 衛星分成 **ascending**（緯度上升、往北飛）和 **descending**（往南飛）。
* **區域切法**：
    * 經度方向（式 1）：第 P 區 = [P·ΔΩ, (P+1)·ΔΩ]，P = 0..N−1。這裡的「經度」是升交點經度，不是衛星正下方的經度。
    * 緯度方向（式 2）：第 R 區的邊界 = arcsin(sin α · sin(π/2 − (2π/M)(M−R)))，所以**緯度方向的格子不等高**（傾角造成）。
    * 結果：N×M 個區域，**同一時間每區剛好一顆衛星**。Fig. 4 是 N=5、M=10 的例子。
* **從星曆算座標**（式 3–8）：由衛星的緯度、經度反推相位 u（ascending / descending 走不同分支）和升交點經度 L，再得到 P = ⌊L/ΔΩ⌋、R = ⌊(u′ − π/2)/ΔΦ⌋。
* P 的週期是地球自轉週期，R 的週期是軌道週期。

### 3.2 純 ISL 最少跳數：Alg. 1（§IV-A，式 10–14）⭐
* 四種走法：（往右 / 往左）×（往上 / 往下）。最少跳數 = 四種組合裡最小的那個（式 10）：
  H_min = min{ H_h^→ + H_v^→↑, H_h^→ + H_v^→↓, H_h^← + H_v^←↑, H_h^← + H_v^←↓ }
* 水平跳數（式 11）：H_h^→ = mod(N − (P1 − P2), N)，H_h^← = mod(N + (P1 − P2), N)。
* **關鍵細節（式 12–13）**：往旁邊的軌道走 H_h 跳之後，因為相位偏移 Δf，**垂直座標 R 會跟著偏移**。偏移量 = ⌈(H·Δf − |邊界 − u|)/ΔΦ⌉（mod M）。這就是 Walker-Delta 的「螺旋」效應；本文把它正式寫進公式。
* 垂直跳數（式 14）：H_v^↑ = mod(M + (R2 − R′), M)，H_v^↓ = mod(M − (R2 − R′), M)。
* 複雜度 O(1)：四個組合各算一次，取最小。
* ⚠️ 式 9 把邊界寫成 U_u / U_l，式 12–13 寫成 U_upper / U_lower，符號不一致；式 14 也漏了方向上標。

### 3.3 加入 GR：KNBG-MHCE（§IV-B，式 15–23，Alg. 2）⭐
* **找 key node**：
    * 每個 GR 有一個「搜尋圓」，半徑 r_s = r_e·β，β = π/2 − θ − γ（式 15，θ 是最小仰角）。
    * 暴力法要檢查 K×S 次仰角（K 個 GR × S 顆衛星）。作者改成：先把 GR 也換算成 RTPG 座標（ascending、descending 各一組），只在它附近 ΔP × ΔR 個格子裡找（式 16–23）。
    * ⚠️ 式 16 同時用了「180/π」（度）和 ΔΩ（弧度），單位對不起來。
* **建邊**：衛星編號 i = (n−1)·M + m。
    * 兩顆是**同一個 GR 的 gateway** → 權重 w = 2（下行 + 上行），除非它們用 ISL 本來就不到 2 跳（那就用 ISL 跳數）。
    * 其他 key node 對 → 權重 = Alg. 1 的 H_min。
* **Alg. 2 流程**：
    1. 每個週期 T（模擬 600 ms）重建一次 key node 集合和它們之間的權重 → KNBG。
    2. 有使用者要從 S_c 送到 S_d 時，把 S_c、S_d 加進圖，算它們和所有 key node 的權重。
    3. 在這張小圖（約 K·X + 2 = 252 個點）上跑 Dijkstra → 最少跳數 + 骨架路徑。
* Alg. 2 全文（PDF 對照）：第 1–17 行在**每顆衛星**上每個週期 T 執行（找 key node、算 w_ij、建 KNBG）；第 18–27 行是**有使用者接入、目的地是 S_d** 時才跑：KN* = [S_c, S_d]，算所有 key node 到 KN* 的權重 w*，加進 KNBG 後跑 Dijkstra。

### 3.4 分散式轉送：Alg. 3（§V，式 24–27）
**封包標頭**：一串「segment」。ISL 段記方向（左 / 右、上 / 下）和剩下的水平、垂直跳數；SGL 段記 GR 編號。

**ISL 段：每一跳在兩個方向裡挑一個**
* 方向在整段路上是固定的（例如「往右 + 往上」），所以每一跳只有兩個候選：水平那條、垂直那條。兩個都會讓剩餘跳數減 1，**總跳數不變**。
* 估計兩個方向的等待時間（式 24）：
  T^h = (自己水平佇列 + 下一跳的平均佇列) / R_ISL，T^v 同理。
* 門檻（式 25）：Γ = η1 · (2B_s/R_ISL − max(T^h, T^v))。佇列越滿，Γ 越小（可能變負）。
* 決策順序（已對照 PDF 的 Alg. 3）：
    1. 某方向剩餘跳數 = 0 → 走另一個方向。
    2. 某方向（自己或下一跳）佇列滿到 B_s、另一方向沒滿 → 走沒滿的方向。
    3. 否則：剩餘跳數**比較多**的方向優先（保留之後的彈性），除非它的等待時間比另一方向多出 Γ 以上。
    * ⚠️ **PDF 原文的不等式方向看起來反了**：Alg. 3 第 7 行和正文都寫「H_h^r ≤ H_v^r 且 T^h − T^v ≤ Γ → 走垂直」。照字面，垂直方向越塞（T^v 越大、T^h − T^v 越負）反而越會走垂直；合理的寫法應該是 T^v − T^h ≤ Γ。上面第 3 點是照合理讀法整理的。

**SGL 段：GR 太忙就換旁邊的 gateway**
* 下行（式 26）：Ψ_down = η2·τ·R_ISL + η3·τ·R_SGL^down。SG 往 GR 的下行佇列不超過 Ψ_down 就直接下；否則在 |P_i − P_j| ≤ N0（N0 = 4）的範圍內找同一個 GR 最不忙的 gateway SG_j，先用 ISL 走過去再下。
* 上行（式 27）：同樣，GR 往預定 SG 的上行佇列超過 Ψ_up，就改送到附近最不忙的 SG_q。
* **標頭更新（Fig. 8，5 種情況）**：正常到站就刪掉該段；改換 gateway 時用 Alg. 1 重算那一小段；**衛星飛走、不再是 key node** 時，從當下位置重跑整個 KNBG-MHCE。
* ⚠️ 正文沒有講 ISL / SGL **斷線（故障）** 怎麼處理，只有壅塞處理。

---

## 4. 理論分析（§VI）
### 4.1 計算複雜度
* 本文：O((K + 0.5)·K·X² + 5.5·K·X)。
* 傳統 Dijkstra（全星座 + GR）：O(K·S + K·X(X−1)/2 + S²)。
* 比值（式 28）在 K = 25、X = 10、S = 1584 時：分子 39,600 + 1,125 + 2,509,056 = 2,549,781；分母 63,750 + 1,375 = 65,125 → **39.15**（我自己驗算過）。
* ⚠️ 這是**大 O 項的運算次數比**（常數都丟掉），不是實測執行時間。真正省下來的主要是「Dijkstra 從 1584 點縮成 252 點」的 S² 項。

### 4.2 路徑存活機率（式 29–32，Fig. 6–7）
* p、q、r = 跨軌 ISL、同軌 ISL、SGL 可用的機率。
* DSP / DIS（固定一條路）：P1 = p^{H_h} q^{H_v}。
* LSP：P2 依 H_h、H_v 大小分兩種情況（式 29）。
* 本文：最少跳數路徑共有 C(H_min, H_v) 條（式 30），只要其中一條活著就好，用排容原理算（式 31），再乘上 SGL 的 r^{H_g}。
* Fig. 6 例子（H_h = 3、H_v = 2）：P1 = p³q²，P2 = p³q²(2 − pq)²（這兩個我驗算過）。本文 P3 = pq(2 − pq)·r²（式 32）**也對得起來**：看 Fig. 6 的圖，本文的路是先走 ISL 到 satellite gateway、下地到 GR 再上來，ISL 段只剩 1 個水平 + 1 個垂直跳。這段有兩種走法（先水平或先垂直），沒有共用鏈路，排容後 = pq + pq − p²q² = pq(2 − pq)；再乘上 2 個 SGL 跳的 r²。（之前懷疑是 HTML 轉換問題，看了圖之後確認沒問題。）
* Fig. 7（r = 1）：本文最高。

### 4.3 什麼時候「最短距離路徑 = 最少跳數路徑」（式 33–43）
* 問題：本文以「跳數」選路，但真正影響延遲的是距離。作者推導充分條件，讓最短距離的路一定也是最少跳數的路。
* 兩種情況：最短距離路多走水平、少走垂直（條件：L_hmin > H_v^max/(H_v^max + 1) · L_v），或反過來（L_v > H_h^max/(H_h^max + 1) · L_hmin）。
* L_hmin = 最短的跨軌 ISL 長度（出現在高緯度），L_v = 同軌 ISL 長度 = 2 sin(π/M)(r_e + h)。
* Z（式 35）由相位因子 F 決定，限制「繞一圈」時垂直方向能少走幾跳。
* ⚠️ 論文說 Starlink Phase I 滿足這個條件，但**沒有代入數字驗算**；模擬只說「Dijkstra 和最少跳數方法的跳數分布幾乎一樣」。

---

## 5. Evaluation（§VII）
### 5.1 設定（Table II）
| 參數 | 值 |
|---|---|
| 星座 | 「1584/72/39/550/53°」，表上沒有欄位名。我推測是 1584 顆 / 72 軌 / **F = 39** / 550 km / 53°（因為 72 × 22 = 1584，39 不可能是每軌顆數）。 |
| GR | 25 個（Fig. 9：第一期 12 個 + 第二期 13 個），平均緯度 28°；每個 GR 平均 X = 10 個 gateway |
| ISL 速率 | 25 Mbps（Ka）/ 2.5 Gbps（雷射） |
| SGL 下行 / 上行 | 1.5 / 2 Gbps（Ka）；5 / 5 Gbps（雷射） |
| 送出 buffer B_s | 5 Mbit（Ka）/ 10 Mbit（雷射）；公共等待 buffer B_w 40 Mbit / 1 Gbit；GR 上行佇列無上限 |
| 流量 | 3,000 條 on-off flow（照 ELB [23] 的設定）；每條 R_pac = 1–9 Mbps（Ka）/ 80–350 Mbps（雷射） |
| 其他 | KNBG 每 600 ms 重建；τ = 1 ms；N0 = 4；模擬 20.51 s；η1 = 0.01（Ka）/ 0.5（雷射），η2..η5 = 2, 1, 2, 1 |
| 比較對象 | Type I：DSP（Dijkstra）、DIS（DisCoRoute [46]）、LSP [24]；Type II：DSPCR、DISCR、LSPCR（作者把 Type I 方法加上 GR 的版本）+ 本文 |

* ⚠️ 正文沒寫用哪個模擬器（PDF 也沒有）。只靠 SGL 就能送到的 flow 不算進路由比較。

### 5.2 結果（正文數字 + 2026-11-18 從 PDF 圖讀到的）
| 圖 | 內容 | 正文的結論 |
|---|---|---|
| Fig. 10 | Alg. 1 的最少跳數分布 vs Dijkstra、HCEM | 三者一致 |
| Fig. 11 | KNBG-MHCE vs Dijkstra（不同 GR 數），1.5 百萬組起終點 | CDF 重疊 |
| Fig. 12–13 | 吞吐 vs R_pac、vs B_s | 雷射一律較高；吞吐隨 R_pac 上升到飽和（Ka 約 150 Mbps、雷射約 350 Mbps），B_s 超過約 2 Mbit（Ka）/ 2.5 Mbit（雷射）後不再增加 |
| Fig. 14–15 (a) | 跳數分布 | Type II 明顯比 Type I 少跳，GR 越多越少 |
| (b) | 傳播延遲 CDF | – |
| (c)(d) | 端到端延遲 CDF | **本文比 Type I 少 200 ms 以上**（所有情況） |
| (e) | 掉包率 vs R_pac | 本文最低 |
| (f) | 平均吞吐 vs R_pac | 比 Type I **多 116.99%（Ka）/ 104.73%（雷射）以上**；比其他 Type II **多 13.29%（Ka）/ 32.5%（雷射）** |
| (g)(h) | 轉送速率加倍 | 吞吐上限約加倍 |

**從圖讀到的（PDF Fig. 10–15）**
* Fig. 10：最少跳數範圍約 1–44 跳，Alg. 1 / Dijkstra / HCEM 三根長條幾乎一樣高。
* Fig. 14(a)、15(a)：Type II（有 GR）跳數集中在 [5, 10)；Type I 分散到 [40, 45)。
* Fig. 14(b)、15(b)：Type II 的傳播延遲大多 < 100 ms；Type I 約 100–230 ms。
* Fig. 14(c)(d)、15(c)(d) 的「減少 200 ms」箭頭標在 **CDF ≈ 0.5（中位數）**，比的是 **Type I**：Ka 1 Mbps「> 200 ms」、Ka 4 Mbps「> 300 ms」、雷射 80 / 350 Mbps「約 200 ms」。
* ⚠️ **大部分好處來自 GR 本身，不是轉送演算法**：和其他 Type II（LSPCR、DISCR、DSPCR，也有 GR）相比，延遲 CDF 很接近；吞吐差距是 13.29%（Ka）/ 32.5%（雷射），而對 Type I 是 116.99% / 104.73%。Fig. 14(h)（轉送速率加倍）也一樣：對 Type I 多 107.64%，對 Type II 只多 14.3%。
* Fig. 12 的吞吐軸是 Gbps，Ka 最高約 8 Gbps；Fig. 14(f) 在 R_pac = 9 Mbps 時本文約 3.2 Gbps。
* 小錯：Fig. 15（雷射）的圖例寫「Ours, Ka SGLs, 12GRs」，應該是 laser。

* ⚠️ **奇怪的地方**：
    * 1–1584 號裡奇數當起點、偶數當終點，最多只有 792 × 792 ≈ 63 萬種不同組合，但論文說用了 150 萬組，所以一定有重複。
    * Table II 的 Ka R_pac 只到 9 Mbps，但 Fig. 12 的 x 軸到 300 Mbps、飽和點約 150 Mbps，是另一組超出表格範圍的掃描（Fig. 14 的 x 軸才是 1–9 Mbps）。
    * 吞吐定義（式 44）正文說是「封包平均大小」，式子算的是封包數，沒有單位。
    * 飽和速率：Ka 用 SGL 上行 2 Gbps × 1 ms，雷射卻用 ISL 2.5 Gbps × 1 ms（忽略 5 Gbps 的 SGL），取法不一致。
    * 符號重複：N 同時是軌道數和取模函數；Γ 同時是式 25 的門檻和式 43 的角度。
    * 模擬只有一個星座、一次 20.51 s、GR 位置固定。

---

## 6. 和 MCSR、我們的重現、其他筆記的關係 ⭐
| 主題 | 本文 [14] | [[Multi-Attribute_Consistency_Segment_Resilient_Routing_for_LEO_Satellite_Mega_Constellations]] |
|---|---|---|
| 路由架構 | 完全分散式；來源算骨架（source routing） | 區內分散、區間由 DS 小集中；SRv6 SID list |
| 「最少跳數」 | **明確的目標**；O(1) 公式 + 每跳在兩個方向間挑 | Alg. 2/3 的波前**實際上**只比較最少跳數的路（我在 Fig. 1(c) 驗證的），但論文沒這樣說 |
| 多條等價路 | 所有最少跳數路都可用（C(H_min, H_v) 條），每跳依佇列挑 | Pareto set 裡保留 D/A/J 互不支配的路 |
| 負載 | 每跳看自己和下一跳的佇列 | TS 看瓶頸 A（可用 buffer） |
| 接入衛星 | **不在範圍內**（S_c、S_d 給定） | §II-E 的 γ 規則，**不看目的地** |
| 地面 | GR 當中繼，「下地再上天」 | 地面站只當起終點 |
| 故障 | 沒處理（只處理壅塞和衛星飛走） | TLE 預先關鏈路 + 3 次收不到 SLS + Pareto 備用路 |

**對我們重現的意義**
1. **接入衛星的問題這篇沒有答案。** 我原本期待它會說怎麼依目的地選接入衛星，結果它直接假設 S_c、S_d 已知。所以「MCSR 的 RTT 差距來自接入衛星」這個問題，還是要回到 Hypatia SPF 的做法（依目的地聯合選接入衛星）或去問作者。
2. **Alg. 1 的「水平走完後 R 會偏移」（式 12–13）** 正好說明為什麼 Walker-Delta 上起點、終點接到不同方向（ascending / descending）的衛星時會繞很遠：兩群衛星在 RTPG 上的 R 座標差很多（相位 u 一個在 [−π/2, π/2]、一個在外面）。我們看到的 Tokyo → Delhi 要繞約 36 個軌道面，可以用式 10–14 直接算出來。
3. **最少跳數路有 C(H_min, H_v) 條**（式 30）：這也印證了 MCSR 筆記 §4 的批評，「每個節點保留的 Pareto 路徑數可能很多」，MCSR 的複雜度分析沒算這個。
4. **每跳依佇列換方向** 和 MCSR-TS 一樣會讓同一條 flow 的封包走不同的路（亂序）。我們在 MCSR-TS 看到 100 s 換路 34 次；這篇也沒討論亂序對 TCP 的影響，是 [[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]] 的觀點可以切入的地方。

**和其他筆記**
* [[Delay_is_Not_an_Option_Low_Latency_Routing_in_Space]]：也用地面站當 relay；Handley 是為了低延遲，本文是為了少跳數 + 負載。
* [[OPSPF_Orbit_Prediction_Shortest_Path_First_Routing_for_Resilient_LEO_Satellite_Networks]]：同樣是北郵、同樣用軌道可預測性；OPSPF 處理斷線，本文處理跳數和壅塞。
* [[A_Distributed_Survivable_Routing_Algorithm_for_Mega-Constellations_With_Inclined_Orbits]]（Qi 2020）/ [[A_Disruption_Tolerant_Distributed_Routing_Algorithm_in_LEO_Satellite_Networks]]（DTDR）：也是格子座標 + 分散式方向選擇；本文的 RTPG 可以看成把座標系統做得更精確（考慮緯度不等高和相位偏移）。
* [[Exploring_the_Internet_from_space_with_Hypatia]]：Hypatia 的 `algorithm_free_one_only_over_isls` 是「依目的地選接入衛星」；本文和 MCSR 都沒有。

---

## 7. 讀後評論
* **優點**
    * O(1) 最少跳數公式（Alg. 1）把 Walker-Delta 的相位偏移、ascending/descending 都考慮進去，很實用，可以直接拿來分析我們的重現結果。
    * 把 GR 放進路由圖的方式很乾淨：只取 key node，圖從 1584 點縮到約 250 點。
    * 「骨架由來源決定、每跳只在兩個方向間挑」保證跳數最少又能避壅塞，概念簡單。
    * 有路徑存活機率和「最短距離 = 最少跳數」的條件分析。
* **限制 / 質疑點**
    * **接入衛星選擇不在範圍內**，這正是我們重現裡最大的誤差來源。
    * **沒有故障處理**，只有壅塞處理；跟 MCSR、OPSPF 比，韌性那一塊是空的。
    * 39.15 倍是大 O 運算次數比，不是實測時間。
    * 只用跳數當距離的代理；「最短距離 = 最少跳數」的條件沒有代入 Starlink 數字驗算。高緯度跨軌 ISL 很短、低緯度很長，跳數相同的路距離可能差很多。
    * 每跳依佇列改方向會造成亂序，沒有討論。
    * GR 上行佇列假設無上限；GR 的部署（25 個、平均緯度 28°）和實際 Starlink gateway 的關係沒說明。
    * 評估只有一個星座、一次 20.51 s；比較對象的 Type II 版本是作者自己改的。
    * 多處符號、單位、數字不一致（§5.2）。
* **對研究的啟示**
    * 如果要修 MCSR 的接入衛星問題，可以借本文 Alg. 1 的 O(1) 跳數公式，對每個目的地評估「接哪顆衛星跳數最少」（成本是每對地面站 × 候選衛星數個 O(1) 計算），不用跑全網 Dijkstra。
    * GR 抄捷徑的想法可以和 MCSR 的 SRD 結合：GR 可視為跨 SRD 的「捷徑 port」。

---
*筆記建立：2026-11-18，依 arXiv v1（2404.00988）HTML 全文整理；同日對照正式出版版 PDF，補上 Alg. 2/3、式 31–32 和圖的讀數。標 ⚠️ 的是無法從正文驗證或我自己的觀察。*
