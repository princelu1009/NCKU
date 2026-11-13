---
title: "Clustered Multi-Criteria Routing Algorithm for Mega Low Earth Orbit Satellite Constellations"
authors: [Jian Jiao, Penglin Yang, Zhuang Du, Ye Wang, Qinyu Zhang]
venue: "IEEE Transactions on Vehicular Technology, vol. 73, no. 9, pp. 13790–13803, Sep. 2024"
doi: 10.1109/TVT.2024.3396350
affiliation: "哈爾濱工業大學（深圳）廣東省航天通信與網路技術重點實驗室、鵬城實驗室（通訊作者 Ye Wang、Qinyu Zhang）"
license: "Open access, CC BY 4.0"
dates: "Received 2023-08-31; revised 2024-03-16; accepted 2024-04-30; published 2024-05-02"
tags: [LEO, satellite-routing, clustering, multi-criteria, QoS, Pareto, dominant-path, time-varying-graph, MCPTT, MCD, opportunistic-routing, Walker, CMCR]
related: "MCSR (Du, Jiao et al., TMC 2025) 的直接前身，MCSR 引為 [31] 並拿它當 baseline"
---

## Citation
J. Jiao, P. Yang, Z. Du, Y. Wang, Q. Zhang, "Clustered Multi-Criteria Routing Algorithm for Mega Low Earth Orbit Satellite Constellations," *IEEE Transactions on Vehicular Technology*, vol. 73, no. 9, pp. 13790–13803, Sep. 2024. DOI: 10.1109/TVT.2024.3396350.

## 一句話總結
**CMCR** 是同一團隊（HIT 深圳 Jiao 組）後來 MCSR 的前身，做兩件事。(1) **分群（clustering）**：依 **飛行方向**（ascending / descending 不混在同一群）、**LoS 可視範圍**和**緯度**，把 72×22 的 Walker 星座切成不重疊的 cluster。赤道附近每群 9 條軌道 × 2 顆，飛過門檻緯度 l1 = 55° 後兩群**合併**成 18×2，回到低緯度再**拆開**。每群有一顆 **CH（cluster head）**，除了一般的 4 條 ISL 之外，還有 **4 條額外的 ISL 連到相鄰群的 CH**。分群讓拓樸變成「時槽數少很多」的**時變圖（time-varying graph）**。(2) **多準則選路**：每條 ISL 帶 tuple **(D 延遲, A 可用 buffer 比例)**，延伸時 D 相加、A 取 min。論文把「一條路 D 不比較大、A 不比較小」叫做 **attribute consistency**（其實就是 **Pareto dominance**），算出每個目的地的 **dominant path set**，再依服務挑：**MCPTT**（重延遲）→ DS path、**MCD**（重可靠）→ RS path、best-effort → HS path（最少跳）。挑的時候用兩個門檻 th1、th2 把路分成 **congested / busy / free** 三類（借自 TPLB）。叢集間路由會判斷「直接走相鄰群邊界的 **edge ISL**」還是「經過 CH 的捷徑」比較少跳；也可以開 **opportunistic routing（OR）**，在**反方向飛行**的 CH 之間建動態 ISL。理論上證明無迴圈、會收斂到 dominant paths，複雜度 [n·O(N²), n·O(N³)]。模擬：1584 顆、72 軌、550 km、**傾角 70°**（不是 Starlink 實際的 53°），4 條 flow、CBR / Poisson 1000–2000 kbps，對 TPLB、IUDR 比延遲、PDR、吞吐。**圖上的差距很小**（延遲差幾 ms、PDR 差 ≤ 2.5 個百分點、吞吐差 ≤ 4%），模擬器、flow 配對、吞吐的定義都沒交代。

**English:** CMCR is the predecessor of MCSR from the same HIT-Shenzhen group. It clusters a 72×22 Walker constellation by flying direction (ascending and descending satellites never share a cluster), line-of-sight range and latitude. Clusters are 9 planes × 2 satellites near the equator and merge pairwise into 18×2 above a threshold latitude l1 = 55°, splitting again on the way back. Each cluster has one cluster head (CH) with four extra ISLs to neighbouring CHs. Clustering turns the topology into a time-varying graph with far fewer slots. Each ISL carries a tuple (delay D, available buffer ratio A); extension adds D and takes min A. "Attribute consistency" between two paths with the same endpoints means one is no worse in both attributes, i.e. Pareto dominance, and the algorithm keeps the dominant (Pareto-optimal) path set per destination. Paths are then binned as congested / busy / free with two buffer thresholds borrowed from TPLB. MCPTT traffic takes the lowest-delay non-congested path (DS), MCD takes the lowest-delay free path or else the highest-A path (RS), and best-effort takes the fewest-hop non-congested path (HS). Inter-cluster routing decides per destination whether direct edge ISLs or the CH-to-CH shortcut gives fewer hops, and can optionally add opportunistic ISLs between counter-rotating CHs. The paper proves loop-freedom and convergence to the dominant paths and gives complexity [n·O(N²), n·O(N³)]. Simulations use 1584 satellites at 550 km with a 70° inclination (not Starlink's real 53°), four flows at 1–2 Mbps, and compare with TPLB and IUDR. The plotted gains are small (a few ms of delay, at most about 2.5 points of delivery ratio, at most about 4% throughput), and the simulator, flow placement and throughput definition are not stated.

---

## 0. 背景知識
### 這篇用到的名詞
| 名詞 | 意思 |
|---|---|
| **CH / CM** | Cluster head / cluster member。CM 有 4 條 ISL（同軌 2 + 鄰軌 2）；CH 另外有 **4 條 ISL 連到相鄰群的 CH**（等於 CH 要 8 個 ISL 終端）。 |
| **Ascending / descending** | 往高緯度飛（北上）/ 往低緯度飛（南下）的衛星。兩者之間的 ISL 不穩定，所以同一群只放同方向的衛星（引 Chen TVT 2021 [35]）。 |
| **θ（LoS 角）** | 兩顆衛星連線剛好擦過地表（加上餘裕 τ）時，對地心張開的角度：θ = 2·arccos((R+τ)/(R+h))，τ ∈ [0.5, 200] km。 |
| **l1 / l2** | l1：分群大小改變的門檻緯度（本文 55°）；l2：衛星能到的最高緯度 = 傾角（本文 70°），過 l2 時鄰軌 ISL 天線方位反轉，要暫時關閉。 |
| **Width / length** | 一群佔幾條軌道 / 每條軌道佔幾顆衛星。赤道附近 w = 9、z = 2；高緯 18 × 2。 |
| **Time-varying graph** | 把網路週期切成 K 個時槽，每個時槽一張靜態圖 G_k，串起來 G = {G_1, …, G_K}（Fig. 4）。 |
| **Edge ISL** | 相鄰兩群「邊界上的 CM」之間的一般 ISL。不走 edge ISL 就得經過 CH。 |
| **OR（opportunistic routing）** | 在**反方向飛行**的 CH 之間建立動態 ISL（Fig. 3(b)），可縮短路徑，但會讓時槽數暴增。 |
| **MCPTT / MCD** | 3GPP TS 23.501 的兩種任務關鍵服務：MCPTT 要求延遲 75 ms、PER 10⁻²；MCD 要求延遲 300 ms、PER 10⁻⁶。 |
| **DS / RS / HS path** | Delay-sensitive（給 MCPTT）、reliability-sensitive（給 MCD）、hop-sensitive（給 best-effort）。 |
| **Attribute consistency** | 兩條**起終點相同**的路，若其中一條的 tuple「被偏好」（D ≤、A ≥）就說 consistency achieved。⚠️ 名稱容易誤會，其實就是 **Pareto dominance**。 |
| **Dominant paths** | 互相不可比的路徑集合（Pareto front）。 |
| **Congested / busy / free** | 依 A 和兩個門檻 th1、th2 把候選路分三類（§3.6）。 |
| **IUDR / TPLB** | 兩個 baseline：IUDR = Han et al. TVT 2023 [32]（SNR、ISL 持續時間、佇列加權成 link utility）；TPLB = Shi et al. VTC 2022 [33]（先依估計延遲算 3 條候選路，再依 buffer 門檻分流）。 |

### 為什麼 (+, min) 能剪枝
* 延伸運算是 (D_1 + D_2, min(A_1, A_2))。兩個運算都**單調**：若路 1 支配路 2，接上同一段第三條路後，路 1 還是支配路 2（Theorem 1）。所以被支配的路可以安全丟掉，這和 Dijkstra 能剪枝是同一個道理（Sobrinho 的 isotonicity，論文引 Sobrinho & Ferreira SIGCOMM 2020 [29]、Garcia-Luna-Aceves 的 dominant-distance vectors [30]）。
* 若兩條路不可比，接上第三段後可能變成可比（Theorem 2），所以兩條都要留。
* ⚠️ **我的觀察**：(sum, min) 這種「一個加總 + 一個瓶頸」的雙準則，每個節點的 Pareto front 最多只有「圖上不同 A 值的個數」條（同一個 A 值只會留 D 最小的那條）。所以這個組合本身是好算的。加入第三個加總型屬性（例如 §4.3 的跳數 H）之後就沒有這個上限了。

---

## 1. Problem
* **網路建模**：既有方法把動態拓樸「遮掉」，分三類：topology planning（把衛星攤成固定 2D 座標，大型星座難攤平）、virtual node、virtual topology / snapshot（大型星座需要非常多時槽，儲存量大）。時變圖（ETEG [23]、time-expanded graph [24]）能描述 ISL 隨時間變化，但衛星一多、計算還是重。
* 借 WSN / MANET 的**分群**來降計算量。既有衛星分群：Yang 2011 [27]（CM–CH ≤ 2 跳、相鄰 CH ≤ 5 跳）、Liu 2022 [28]（完全分散式、分群開銷高）。
* **路由計算**：多種服務（MCPTT、MCD）偏好的屬性不同；傳統 link-state / distance-vector 只能最佳化單一度量。IUDR 要決定各屬性權重（難）；TPLB 的門檻和估計延遲在大型星座難定。
* 目標：不用調權重，在每一跳都能從多個屬性裡選出各服務的最佳路。

## 2. Solution 概觀
```
網路建模：分群（方向 + LoS + 緯度） → 叢集時變圖（intra / inter 兩層）
路由計算：Alg. 1 算 dominant paths（Pareto） → 依 th1/th2 分 congested/busy/free → 各服務挑一條
叢集間：Alg. 2 判斷每個目的地「走 edge ISL」或「走 CH 捷徑」，再呼叫 Alg. 1 拼起來
可選：OR，在反向飛行的 CH 之間開動態 ISL
```
* 計算是**以來源衛星為單位**算到所有目的地的路由表 RT（Alg. 1 輸出 routing table）。⚠️ 論文沒說清楚是每顆衛星自己算（分散式），還是 CH 或地面集中算；Alg. 1 的輸入是整張 G，看起來比較像知道全拓樸的 link-state 式計算。

---

## 3. 方法細節
### 3.1 系統模型（§II-A，Fig. 1）
* Walker 星座 P = 72 軌、每軌 S = 22 顆、h = 550 km、phase factor 1、**傾角 70°**（理由：涵蓋大部分人類活動區）。
* 網路週期切成 K 個時槽，每個時槽一張靜態圖 G_k = (V, E_k)，每顆衛星 4 條 ISL。
* 同軌 ISL 穩定，鄰軌 ISL 大部分時間穩定；**K 主要被反方向衛星之間的 ISL（也就是 OR）決定**。

### 3.2 分群方法（§II-B，Fig. 1–2）⭐
**大小怎麼來**
* 用 LoS 角 θ 決定一群最大能多寬：讓相鄰 CH 在同緯度時的距離接近 θ，CH 數就最少。
* 論文例子：τ = 100 km、h = 550 km → θ = 45.8°。赤道上 θ 內有 10 顆（跨軌方向），同軌方向約 3 顆（同軌間距 360°/22 = 16.36°）。所以 w = x1 − 1 = 9、z = y − 1 = 2。
* ⚠️ **數字對不上（我自己算的）**：R = 6371 km 時，τ = 100 km 得到 θ = **41.6°**，不是 45.8°；θ = 45.8° 對應的是 τ ≈ **4.5 km**（τ = 0 時 θ = 46.0°）。論文最後採用的 w = 9 和 45.8° 一致，所以實際上用的應該是 τ 很小的情況。
* 高緯度時，θ 內的衛星數變多（軌道收斂），55°N 時 θ 內有 19 顆 = 2W + 1，所以門檻緯度 **l1 = 55°**（Step 2）。

**步驟（G_1 的初始分群）**
* **Step 0**：算 θ，得到 w、z。
* **Step 1**：離赤道最近的衛星標 s_11；其他軌道最靠近赤道的依逆時針排成 s_12 … s_1P；每條軌道其餘衛星依順時針排成 s_2j … s_Sj。第一群 C_1 = s_11 到 s_zw，CH = s_(z/2+1),(w/2+1)（群的中心）。P、S 除不盡時有 Case 1–4，用 ⌈·⌉/⌊·⌋ 讓各群大小接近（和 MCSR Alg. 1 的 Case 1–4 寫法幾乎一樣）。
* **Step 2**：找 l1（θ 內衛星數 = 2W+1 的緯度）。
* **Step 3**：CH 在 (−l1, l1) 之外的群，兩兩合併成寬 2W 的大群；只保留**軌道編號較大**那個 CH，另一個 CH 暫停服務。P 不是 2W 的倍數時（Case b）用 λ1、λ2 組合寬度。
* **之後的時槽**：寬 ≤ W 的群其 CH 飛出 (−l1, l1) → 合併（Cluster Merged）；寬 > W 的群其 CH 飛回 (−l1, l1) → 拆開（Cluster Split，Case I/II）。
* 每顆衛星**只屬於一個群**（成員不變，只是群合併/拆開），避免換群造成中斷。

**本文的實際數字（我依論文的規則推算）**
* 赤道附近：72 / 9 = 8 個群 × 22 / 2 = 11 = **88 群**，每群 18 顆。
* 高緯（> 55°）合併成寬 18，每群 36 顆。
* 模擬裡 CH 的 buffer 設成 CM 的 ρ 倍，ρ = 群內最多衛星數（若是 36，CH buffer = 36 × 500 = 18,000 個封包；⚠️ ρ 的實際值論文沒寫）。
* ⚠️ **CH-CH ISL 很長**：相鄰 CH 的角距離設計成接近 θ ≈ 45°，在 550 km 高度弦長約 5,300 km（約 18 ms 傳播延遲）。這是我用幾何推的，論文沒給 CH-CH ISL 的長度或可行性討論。

### 3.3 叢集時變圖與時槽數（§III-A，Fig. 3–4）
* 群內 CM、CH 之間的 ISL 一直穩定，直到群在 ±l1 合併或拆開：產生 **(S/z)·(2P/W)** 個時槽。
* 衛星飛過 ±l2（= 傾角，轉折點）時鄰軌 ISL 天線方位反轉，先關掉、整排都過了再重建：產生 **S·(2P/W)** 個時槽。
* 不開 OR 時 **K = (S/z)·(2P/W) + S·(2P/W)**。⚠️ 代入 S = 22、z = 2、P = 72、W = 9 得 K = 176 + 352 = **528**（我算的，論文沒寫出數字，也沒和 snapshot 法比較時槽數）。
* 開 OR 時，反向 CH 之間的 ISL 每個時槽都在變（Fig. 3(b) 的 CH_38），時槽數會增加。
* 時變圖有 K+1 層，CM_uv^q 表示 CM_uv 在時槽 t_kq 的 ISL（Fig. 4）。在 t_k 算路由時，只用 [t_k, t_k+1] 內的 ISL。
* ⚠️ Fig. 3 圖說寫 CH_2「在 t_k1 和 t_k2」無法和其他 CH 建 ISL，正文寫「t_k2 和 t_k3」，兩者矛盾（正文和圖比較一致）。

### 3.4 ISL 屬性（§III-B）
* D = d/c + p/r + b_k/r（傳播 + 傳輸 + 佇列延遲），A = (B − b_k)/B。佇列 b_k = m_k + g_k − u_k，假設 M/M/1。
* 延伸：(D_1, A_1) ⊕ (D_2, A_2) = (D_1 + D_2, min(A_1, A_2))。例：s11–s21 (18, 0.6) ⊕ s21–s22 (38, 0.2) = (56, 0.2)。
* ⚠️ 正文寫「D 依 descending (≤) 排序、A 依 ascending (≥)」，方向的用詞和符號有點反，意思是 D 小比較好、A 大比較好。

### 3.5 Dominant path 計算（§III-B 1)–2)，Fig. 5，Alg. 1 第 1–15 行）⭐
* 三個集合：T（還沒算的衛星）、R（這輪要當「計算衛星」的）、U（下一輪的候選）。從來源開始，每輪對 R 裡的衛星把路延伸到鄰居，和鄰居已有的 dominant paths 比較，被支配的丟掉。
* **重點**：Alg. 1 第 7–9 行：如果鄰居**已經算過**（不在 T 裡）但又多了一條新的 dominant path，就把那個鄰居重新當計算衛星、再往外延伸。這讓它是 **label-correcting**（會回頭修正），所以**跳數比較多的路也能進 front**。Fig. 5 的 Step 5 就是這種情況：s11-s21-s31-s41-s42-s32 走 5 跳，比最少跳數多 2 跳，仍然被加進 s32 的 dominant set。
* **Fig. 5 例子**（2×4 格子，從 s11 出發）：

| 目的地 | Dominant paths（論文） |
|---|---|
| s21 | s11-s21 (18, 0.6) |
| s31 | s11-s21-s31 (36, 0.6) |
| s41 | s11-s21-s31-s41 (46, 0.6) |
| s12 | s11-s12 (14, 0.8) |
| s22 | s11-s12-s22 (20, 0.8) |
| s32 | s11-s12-s22-s32 (50, 0.3)；s11-s21-s31-s32 (60, 0.55)；s11-s21-s31-s41-s42-s32 **(82, 0.6)** |
| s42 | s11-s12-s22-s32-s42 (60, 0.3)；s11-s21-s31-s41-s42 (64, 0.6) |

* **我用腳本重算（`cmcr_example/cmcr_fig5_check.py`，輸出在 `cmcr_example/cmcr_fig5_check_output.txt`）**：列舉所有簡單路徑、取完整 Pareto front，**結果和論文的集合完全一樣**，只有一個算術錯誤：
    * s11-s21-s31-s41-s42-s32 = 18 + 18 + 10 + 18 + 10 = **74**，不是 82（大概是 s42–s32 那段誤用了 18）。改成 74 之後它和 (60, 0.55) 仍然不可比，所以結論不變。後面從它延伸出去的 (106, 0.55)、(112, 0.3) 也跟著多算了 8。
* 正文裡還有幾個路徑名稱的筆誤（不影響結果）：
    * Step 2.2：「consistency is achieved by s11−s21−s22」應該是 s11−s12−s22 支配 s11−s21−s22。
    * Step 3.1：拿來比較的「s11−s12 with (18, 0.6)」應該是 s11−s21。
    * Step 5：「s11−s21−s31−s32−s42−s41 (78, 0.3)」應該是 s11−s12−s22−s32−s42−s41（Fig. 5 上 s41 的標籤 2:s42:1 也是這條）。
* **和 MCSR 的差別（重要）**：MCSR 筆記裡發現 MCSR 的 Alg. 3 是「波前」做法，算過的衛星不再更新，只比較最少跳數的路。**CMCR 的 Alg. 1 反而有回頭修正**，在 Fig. 5 上算出的是完整 Pareto front。也就是說，MCSR 在這一點上比 CMCR 簡化了（⚠️ 這是對照兩份筆記得出的推論，MCSR 論文本身沒有討論這個改動）。

### 3.6 依服務選路（§III-B 3)，Alg. 1 第 16–39 行）⭐
* 每顆衛星 s_ij 有兩個門檻：
    * th1 = min((η·ε_k − u_k)/B, 1)：本時槽最多可能進來的新封包數（η 條 ISL × 每條收 ε_k 個 − 送出 u_k）佔 buffer 的比例。
    * th2 = min(2·th1, 1)。
* 依路徑的 A 分類：A ∈ [0, th1] → **congested**；(th1, th2] → **busy**；(th2, 1] → **free**（分類法引 TPLB [33]）。
    * ⚠️ Alg. 1 第 22–27 行寫的是 A < th1、th1 ≤ A < th2、th2 ≤ A ≤ 1，邊界的開閉和正文相反。論文例子 A = 0.3 = th1 被當成 congested，是照正文的寫法。
* 選路規則：

| 服務 | 規則 |
|---|---|
| **MCPTT → DS path** | busy ∪ free 不空 → 選其中 D 最小；否則從 congested 選 A 最大 |
| **MCD → RS path** | free 不空 → 選其中 D 最小；否則從 busy ∪ congested 選 A 最大 |
| **Best-effort → HS path**（§IV-C） | busy ∪ free 不空 → 選其中跳數 H 最小；否則從 congested 選 A 最大 |

* 例子（腳本也驗證過分類）：s32 若 th1 = 0.3、th2 = 0.6 → congested = {(50, 0.3)}、busy = {(60, 0.55), (82, 0.6)}、free = ∅。MCPTT 選 (60, 0.55)，MCD 選 (82, 0.6)。s42 若 th1 = 0.2、th2 = 0.4 → busy = {(60, 0.3)}、free = {(64, 0.6)}，MCPTT 選 60、MCD 選 64。
* ⚠️ **我的觀察**：th1 是「每顆衛星」的門檻，但 A 是「整條路」的瓶頸值（路上最小的 A）。用目的地衛星的門檻去判斷整條路的狀態，論文沒解釋為什麼合理。另外 A 和 th 都會隨流量改變，選路因此是**流量相依**的，論文沒討論路徑振盪。

### 3.7 叢集間路由（§III-C，Fig. 6，Alg. 2）
* 把跳數拆成 **width hop**（跨軌）和 **length hop**（同軌）。
* 來源 s_ij（CH = s_ae），目的 s_uv（CH = s_mo）：
    * 走 edge ISL（直接走格子）：I = 同軌方向環狀距離，J = 跨軌方向環狀距離。
    * 經過 CH：length = X + Q + Z、width = Y + M + L（來源到自己 CH、CH 到 CH、目的 CH 到目的）。Q = min(a − m, 1)、M = min(e − o, 1)。
    * 若 I ≤ X + Z + Q 且 J ≤ Y + L + M → 目的放進 V1（走 edge ISL 不會比較長）；否則放進 V2（走 CH 捷徑）。
* V1：在「edge ISL 連通」的圖上直接跑 Alg. 1。V2：分三段跑 Alg. 1（來源 → 自己的 CH → 目的的 CH → 目的）再拼起來。
* Fig. 6 例子：走 edge ISL 最少 width 1、length 4 跳；不走要 width 2、length 6 跳。
* ⚠️ **疑點**：
    * 正文 Step 2 標「(without edge ISLs)」處理 V1、Step 3 標「(with edge ISLs)」處理 V2，但 Step 1 的定義和 Alg. 2 第 9、12 行剛好相反（V1 是 edge ISL 連通）。正文的括號標反了。
    * Q = min(a − m, 1) 在 a < m 時會是負數，看起來少了絕對值；而且上限 1 表示只考慮「相鄰 CH 一跳」，CH 之間隔好幾群時怎麼算沒說。
    * 分三段各自取最佳再拼起來，不保證整條路是 Pareto 最佳（三段的 dominant set 要做組合比較，論文沒說怎麼合併多條候選）。
* **故障**（§III-C 末）：三種情況會讓 ISL 失效：群合併/拆開、衛星過 ±l2、衛星毀損。做法是**把含失效 ISL 的路全部刪掉，對受影響的衛星重算 p**。例：s31–s41 斷掉後，論文給 p41 = {s11-s12-s22-s32-s42-s41}，p42 = {s11-s12-s22-s32-s42, s11-s12-s31-s32-s42}。
    * ⚠️ 腳本重算：p41 應該有**兩條**，(78, 0.3) 和 **(88, 0.55)** s11-s21-s31-s32-s42-s41，論文漏了後者；p42 的第二條「s11-s12-s31-s32-s42」不存在（s12 和 s31 不相鄰），應該是 s11-s21-s31-s32-s42 (70, 0.55)。
    * 和 MCSR 不同，CMCR **沒有**「先從 dominant set 拿現成備用路」的機制，也沒有區分故障位置的更新範圍。

---

## 4. 理論分析（§IV）
### 4.1 收斂（§IV-A）
* 性質（引 [29]、[30]）：ir-reflexivity、transitivity、completeness。
* **Theorem 3（dominant paths 無迴圈）**：若 α→γ 的 dominant path 經過 β，則 β→γ 那段支配整條（D 比較小、A 不比較小）。迴圈 β1→…→βn→β1 遞移後得到自己支配自己，矛盾。**Lemma 1**：選出的路由路徑來自 dominant set，所以也無迴圈。
    * ⚠️ Definition 1 只定義「起終點相同」的兩條路怎麼比，Theorem 3 卻拿起點不同的路（β→γ 和 α→γ）來比，超出定義範圍。結論要成立還需要每條 ISL 的 D > 0。
* **Definition 2 / Theorem 4（收斂到最佳）**：在任一靜態圖上有限時間內得到 dominant paths，之後不再改變。證明是反證，主要是重述定義。
### 4.2 證明裡的小錯（附錄）
* **Theorem 1 證明**（A_3 ≤ A_2 的情況）寫「A_1 ≥ A_3 ≥ A_2」，其實兩條延伸後的 A 都是 A_3（相等），結論靠 D 比較小還是對的。另外它假設 D_1 ≤ D_2 卻寫出嚴格的 D_1 + D_3 < D_2 + D_3。
* **Theorem 2 證明**選 A_3 > A_2，然後寫 min(A_2, A_3) = A_3。這是錯的，應該是 A_2，這樣兩條路延伸後仍然不可比，證明不成立。正確的反例要選 **A_3 ≤ A_2**：兩條的 A 都變成 A_3，D 較小的路 2 就變成支配者。定理本身是對的，只是證明寫錯。
### 4.3 複雜度與擴充（§IV-B、IV-C）
* 複雜度：外層 while O(N)；最壞時每顆衛星都要重算 O(N)；用鄰接矩陣找鄰居 O(N)；n 個屬性延伸 O(n) → **[n·O(N²), n·O(N³)]**。
    * ⚠️ 沒算每個節點保留幾條 dominant path。(D, A) 兩屬性時每節點最多「不同 A 值個數」條（見 §0），加上跳數 H 之後沒有這個上限。
* 擴充：加入跳數 H，三元 tuple (H, D, A)；論文寫「只有 H_1 < H_2、D_1 < D_2、A_1 > A_2 才算支配」（全部嚴格），和兩屬性時的 ≤/≥ 寫法不一致。

---

## 5. Evaluation（§V）
### 5.1 設定（Table I）
| 參數 | 值 |
|---|---|
| 星座 | 1584 顆、72 軌 × 22、550 km、**傾角 70°**、phase factor 1（引 Handley [38]，說是避免碰撞） |
| ISL 頻寬 | 100 Mbit/s |
| 封包大小 | 1000 bytes |
| Buffer | 500 packets（CH 是 CM 的 ρ 倍，ρ = 群內最多衛星數） |
| 流量 | CBR 或 Poisson，1000–2000 kbps |
| Flow 數 | 群內實驗 2–8 條（CBR 1500 kbps，群大小 9×2）；之後固定 **4 條** |
| 比較對象 | TPLB [33]、IUDR [32] |

* ⚠️ 論文說參數「參考 Starlink Phase I」，但 Starlink 第一層實際傾角是 53°，這裡用 70°。MCSR 的 S1 就用回 53°。
* ⚠️ **沒交代**：用什麼模擬器、模擬多久、flow 的來源/目的在哪、TPLB 和 IUDR 怎麼實作、OR 的 ISL 建立成本、群間實驗的 flow 是否跨很多群。
* ⚠️ **流量量級怪**：4 條 1–2 Mbps 的 flow 跑在 100 Mbit/s 的 ISL 上，照理不會壅塞，但圖上延遲從約 55 ms 漲到約 100 ms、PDR 也掉了。可能有沒說明的背景流量，或 ISL 實際分到的頻寬更小（我的推測）。
* ⚠️ **吞吐的定義不清**：Fig. 11 在 CBR 1000 kbps、PDR ≈ 100% 時吞吐約 1.65 Mbps。若是單一 flow，應該 ≤ 1 Mbps；若是 4 條加總，應該約 4 Mbps。兩種都對不上。Fig. 7 也一樣：8 條 × 1.5 Mbps、PDR 約 92% 時吞吐只有約 4.2 Mbps。

### 5.2 結果（數字是我目測讀圖，誤差約 ±1 格）
| 圖 | 內容 | 讀到的數字 |
|---|---|---|
| **Fig. 7** 群內，flow 2→8 | 延遲上升、PDR 下降、吞吐在 5 條後趨緩，所以之後固定 4 條 | 延遲 DS 約 15→65 ms、RS 約 16→70 ms；8 條時 PDR DS 91.3%、HS 92.0%、RS 92.6%；吞吐約 2.15→4.2 Mbps |
| **Fig. 8** 群間，有/無 OR | 有 OR 一律比較低 | 差距只有約 1–4 ms；延遲約 54–57 ms（1000 kbps）到 99–108 ms（2000 kbps）。正文寫「TS path」，應該是 RS（筆誤） |
| **Fig. 9** 平均延遲 | 低流量時 CMCR 三種路都比 TPLB/IUDR 低；高流量時 RS 最高 | CBR 1000：CMCR 約 55、TPLB 約 58、IUDR 約 57 ms；CBR 2000：DS 約 98.5、HS/TPLB/IUDR 約 100–101、RS 約 104 ms |
| **Fig. 10** PDR | RS 一直 100%；DS、HS 比 TPLB、IUDR「significantly higher」 | CBR 2000：RS 100%、HS 98.4%、DS 97.8%、TPLB 97.3%、IUDR 95.6%。**DS 只比 TPLB 高約 0.5 個百分點** |
| **Fig. 11** 吞吐 | DS、HS 比 TPLB、IUDR 高；RS 高流量時接近 IUDR | CBR 2000：DS 約 2.26、HS 約 2.22、RS/TPLB 約 2.20–2.21、IUDR 約 2.17 Mbps，差距 ≤ 4% |

* **我的解讀**：圖支持「RS 路能把 PDR 維持在 100%，代價是高負載時延遲最高」這個 trade-off，這是多準則路由的合理效果。但對 TPLB、IUDR 的優勢都很小，正文的「significantly」說得太重。沒有報告計算時間、路由更新次數、時槽數，所以「分群降低計算開銷」這個主要動機**沒有實驗驗證**。

---

## 6. 值得讀的段落
1. **§III-B + Fig. 5**：照著圖手算一次 dominant path，再對照 `cmcr_example/cmcr_fig5_check_output.txt`。這是理解 MCSR §III 的最好入門，因為 MCSR 的 Fig. 1(c) 是同一套概念，連數字風格都很像（MCSR 式 8–9 的 (64, 0.6, …)、(50, 0.3, …)）。
2. **§III-B 3)**：congested / busy / free 三分類，是 CMCR 特有、MCSR 拿掉的部分。
3. **§II-B + Fig. 2**：LoS 決定分群大小的幾何想法（注意 τ 的數字錯誤）。
4. **附錄 A/B**：練習找證明的錯（Theorem 2 的 min 算錯）。
5. **Fig. 9–11 對照正文**：差距其實很小。

## 7. MCSR 在 CMCR 上加了什麼（對照 [[Multi-Attribute_Consistency_Segment_Resilient_Routing_for_LEO_Satellite_Mega_Constellations]]）⭐
| 面向 | CMCR（TVT 2024） | MCSR（TMC 2025） |
|---|---|---|
| 分區方式 | **Cluster**：大小由 LoS 角 θ 決定（赤道 9×2，> 55° 合併成 18×2），會合併 / 拆開 | **SRD**：K×L 用暴力搜尋讓 T_Cov（區內 + 區間更新時間）最小，成員固定，不合併 |
| 代表衛星 | **CH**：多 4 條長距離 ISL 連到相鄰 CH，叢集間可走 CH 捷徑 | **DS**：不多加 ISL，只收集區間資訊、算區間路由、發 CSIB、當 SRv6 controller |
| 叢集間路由 | 依跳數判斷走 edge ISL 或 CH 捷徑，三段 Alg. 1 拼起來 | 以 SRD 為節點、四種 port 為介面跑多屬性搜尋（Alg. 2），再用 SRv6 SID list 做 source routing |
| 屬性 | (D, A) 兩個；§IV-C 加跳數 H | (D, A, **J jitter**) 三個 |
| 服務 | MCPTT (DS)、MCD (RS)、best-effort (HS)；用 th1/th2 分 congested/busy/free | LS（最小 D）、TS（最大 A）、HR（J < 15 ms 中 A 最大）；**拿掉三分類門檻** |
| Dominant path 搜尋 | Alg. 1 **有回頭修正**，Fig. 5 上得到完整 Pareto front | Alg. 3 波前式，**只比最少跳數的路**（MCSR 筆記的發現） |
| 故障處理 | 刪掉含失效 ISL 的路、受影響衛星重算 | **韌性重路由**：TLE 預先關跨軌 ISL；連續 3 次收不到 SLS 判定故障；先用 dominant set 的備用路；依故障位置限制更新範圍；每 3 分鐘週期更新 |
| OR | 有（反向飛行 CH 之間的動態 ISL） | 沒有（⚠️ 依 MCSR 筆記，未見 OR） |
| 實作 | 模擬器沒說；1 個星座（70° 傾角）、4 條 flow | Hypatia/ns-3 + SRv6/uSID；K1、S1、Walker3024/5040/10000，100 城市地面站 |
| Baseline | TPLB、IUDR | SPF、OSPF（引 ASER）、AODV、TPLB、**CMCR** |

* **一句話**：MCSR 把 CMCR 的「多準則 Pareto 選路」原封不動保留（還加了 jitter），把「分群」換成「以收斂時間為目標的切區 + SRv6」，再補上 CMCR 完全沒有的「韌性重路由」。
* 從 MCSR 的 Fig. 11–14 看，MCSR 對 CMCR 的實際優勢很小（RTT 約 5%、吞吐約 2%、收斂時間約 25%），符合「同一個核心演算法、只改架構」的預期。

## 8. 和專案裡其他 routing 筆記的關係
* **[[ASER_Scalable_Distributed_Routing_Protocol_for_LEO_Satellite_Networks]]（ASER）**：都是「切區降計算 / 泛洪」。ASER 的 area 用固定 l×m 並保證區間鄰接不變；CMCR 的 cluster 會隨緯度合併 / 拆開，等於主動讓區間拓樸改變，換來 CH 數量少。CMCR 沒有引用 ASER（MCSR 才引）。
* **[[OPSPF_Orbit_Prediction_Shortest_Path_First_Routing_for_Resilient_LEO_Satellite_Networks]]（OPSPF）**：CMCR 在衛星過 ±l2 時暫時關閉鄰軌 ISL、整排過了再重建，和 OPSPF 依軌道預測在高緯度關 ISL 是同一類想法；但 CMCR 是把它當成「時槽邊界」寫進時變圖，不是協定機制。
* **[[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]]（StableRoute）**：方向相反。StableRoute 想減少換路；CMCR 的 DS/HS 規則依 A 和 th 動態選，會隨佇列狀態換路，論文沒討論振盪或 TCP 亂序。
* **[[A_Distributed_Survivable_Routing_Algorithm_for_Mega-Constellations_With_Inclined_Orbits]]（Qi 2020）**：都處理傾斜軌道星座的方向問題。Qi 明確處理 Walker-Delta 的 seam / 螺旋；CMCR 用「同群只放同方向衛星」避開反向 ISL，但同樣沒說 seam 兩側的群怎麼接。
* **[[A Load Balancing Routing Strategy for LEO Satellite Network]]（SIDA/SSLB）**：同樣想把流量從擁擠的路分開。SIDA 改 Dijkstra 的平手規則和節點權重；CMCR 用 buffer 狀態把路分成三類再選。
* **[[Stable_Hierarchical_Routing_for_Operational_LEO_Networks]]（SHORT）**：都是階層式；SHORT 錨在地面地理 cell，CMCR 的 cluster 跟著衛星動。
* **[[Delay_is_Not_an_Option_Low_Latency_Routing_in_Space]]（Handley）**：CMCR 引它來說明 phase factor 1「避免碰撞」，只是背景引用。

## 9. 讀後評論
* **優點**
    * 用 Pareto（attribute consistency）取代加權和，避免調權重；(sum, min) 組合單調，剪枝正確。
    * Alg. 1 的回頭修正讓 Fig. 5 上算出完整 Pareto front（MCSR 反而簡化掉了）。
    * congested / busy / free 三分類讓「服務偏好」有明確、可解釋的規則。
    * 用 LoS 幾何決定分群大小，比純粹均分有物理根據。
* **限制 / 質疑點**
    * **核心動機（降計算開銷、降時槽數）沒有實驗**：沒報告計算時間、時槽數、和不分群的比較。
    * CH 需要 8 個 ISL 終端，CH-CH 鏈路長約 5,000 km（我推算的），可行性沒討論；CH 換人（合併時另一個 CH 停用）的切換成本也沒討論。
    * 例子和證明有多處小錯：θ 的數字、Fig. 5 的 82 vs 74、故障例子漏路徑、Theorem 2 證明的 min、V1/V2 標籤標反、Fig. 3 圖說的時槽。
    * 模擬設定交代不足（模擬器、flow 位置、吞吐定義），流量量級和 100 Mbit/s ISL 對不上；傾角 70° 和「參考 Starlink」不符。
    * 對 TPLB、IUDR 的優勢很小，正文的用詞誇大。
    * 選路是流量相依的，沒有討論振盪、控制開銷、A 資訊要多快在網路裡傳開。
    * 三段拼接的叢集間路徑不保證整體 Pareto 最佳。
    * 沒有程式碼。
* **對研究的啟示**：讀 MCSR 之前先讀這篇，比較容易看懂 MCSR 的多屬性部分是從哪裡來的；而 MCSR 的主要新貢獻其實是切區目標函數、SRv6 和韌性重路由。如果要做多準則 LEO 路由，(D 加總, A 瓶頸) 這個組合的 Pareto set 很小，在實作上很划算；但要注意 CMCR 和 MCSR 的 dominant path 搜尋寫法不同，前者比較完整。

---
*筆記建立：2026-11-13，依上傳 PDF（14 頁）逐段閱讀，所有圖表都看過。標 ⚠️ 的是我無法從論文驗證或我自己的推算 / 觀察；§5.2 的數字是目測讀圖。Fig. 5 驗算腳本：`notes/routing/cmcr_example/`（cmcr_fig5_check.py、cmcr_fig5_check_output.txt）。*
