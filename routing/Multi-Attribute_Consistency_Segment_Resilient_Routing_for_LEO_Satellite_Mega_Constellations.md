---
title: "Multi-Attribute Consistency Segment Resilient Routing for LEO Satellite Mega Constellations"
authors: [Zhuang Du, Jian Jiao, Hao Liu, Ye Wang, Qinyu Zhang]
venue: "IEEE Transactions on Mobile Computing, vol. 24, no. 10, pp. 10823–10839, Oct. 2025"
doi: 10.1109/TMC.2025.3570670
affiliation: "哈爾濱工業大學（深圳）廣東省航天通信與網路技術重點實驗室、鵬城實驗室（通訊作者 Jian Jiao）"
license: "Open access, CC BY 4.0"
dates: "Received 2024-10-30; revised 2025-03-19; accepted 2025-05-13; published 2025-05-15"
tags: [LEO, satellite-routing, segment-routing, SRv6, multi-attribute, QoS, Pareto, dominant-path, resilient-routing, ephemeris, Walker-Delta, hierarchical, Hypatia, Starlink, Kuiper]
---

## Citation
Z. Du, J. Jiao, H. Liu, Y. Wang, Q. Zhang, "Multi-Attribute Consistency Segment Resilient Routing for LEO Satellite Mega Constellations," *IEEE Transactions on Mobile Computing*, vol. 24, no. 10, pp. 10823–10839, Oct. 2025. DOI: 10.1109/TMC.2025.3570670.

## 一句話總結
**MCSR** 把「切區域降低收斂時間」和「多屬性（QoS）選路」放在同一個框架裡。(1) **切區（SRD, segment routing domain）**：把 Walker-Delta 星座切成不重疊的 K×L 小格（K 條軌道 × 每軌 L 顆），K、L 用暴力搜尋讓「區內 + 區間路由更新時間」T_Cov 最小（Alg. 1，式 1–2）。每區有一顆 **designated satellite（DS）** 收集區間 ISL 資訊、算區間路由、發 **CSIB**，並當 **SRv6 controller** 發 SID。(2) **多屬性一致性（multi-attribute consistency）**：每條 ISL 帶一個 tuple (D 傳播延遲, A 可用 buffer 比例, J jitter)，路徑延伸時 D 相加、A 取 min、J 取 max；一條路「D 較小、A 較大、J 較小」就算支配另一條（其實就是 **Pareto dominance**，理論來自 Sobrinho & Ferreira SIGCOMM 2020 [30]）。區間（Alg. 2）和區內（Alg. 3）都算出 **dominant path set**，再依服務類型挑：LS（低延遲）挑最小 D、TS（吞吐）挑最大 A、HR（高可靠）挑 J < 15 ms 中 A 最大的。(3) **韌性重路由**：可預期的 ISL handover 用星載 **TLE 星曆** 預先關閉跨軌鏈路（類似 OPSPF）；隨機故障則是連續 3 次收不到 SLS 封包就觸發，**先從 dominant set 裡拿備用路**，更新範圍依故障位置限制在區內、區邊界或 DS/CSIB。另外每 3 分鐘做一次週期性更新。作者在 **Hypatia（ns-3）** 上加了 MCSR 模組和 SRv6 擴充，用 Kuiper K1、Starlink S1、Walker3024、Walker5040（加上 Fig. 10/14 的 Walker10000）和 100 個人口最多城市當地面站，對 SPF、OSPF（引 ASER [22]）、AODV、TPLB、CMCR 比較。宣稱：收斂時間最多比 SPF 少 63%、RTT 少約 33%、吞吐多約 19%、PDR 高 3–5%。**但文字裡的數字和圖對不太起來（見 §5.3），收斂時間的故障模型和流量設定也都沒交代。**

**English:** MCSR combines area-style segmentation with multi-criteria (QoS) routing for Walker-Delta mega-constellations. The constellation is partitioned into non-overlapping K×L segment routing domains (SRDs), with K and L chosen by exhaustive search to minimise a joint intra/inter-SRD update time T_Cov (Alg. 1, Eqs. 1–2). Each SRD has a designated satellite that gathers inter-SRD link state, computes inter-SRD routes, distributes them in a "constellation segment information base" (CSIB), and assigns SRv6 SIDs. Each ISL carries a tuple (propagation delay D, available buffer A, jitter J); path extension adds D and takes min A and max J, and one path "achieves multi-attribute consistency" over another when it is better in all three, which is Pareto dominance. Dominant path sets are computed between SRDs (Alg. 2) and inside each SRD (Alg. 3). Each service class then picks from the set: latency-sensitive takes min D, throughput-sensitive takes max A, and high-reliability takes max A among paths with J < 15 ms. Predictable ISL handovers are handled by closing inter-orbit links in advance from onboard TLEs. Random failures are detected after three missed SLS packets, are answered first with a backup path from the dominant set, and trigger updates whose scope depends on where the failed link sits (inside an SRD, on its boundary, or between SRDs). A periodic update runs every 3 minutes. The evaluation uses a Hypatia/ns-3 testbed extended with MCSR and SRv6 on four or five Walker-Delta shells with the 100 most populous cities as ground stations. Baselines are SPF, OSPF (cited as ASER), AODV, TPLB and CMCR. The paper claims up to 63% shorter convergence than SPF, about 33% lower RTT, about 19% more throughput and 3–5% higher delivery ratio. Several numbers in the text do not match the plotted figures, and the failure and traffic models behind them are not described.

---

## 0. 背景知識
### 這篇用到的名詞
| 名詞                                           | 意思                                                                                                                    |     |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --- |
| **SRD**（segment routing domain）              | 一塊 K 條軌道 × L 顆衛星的邏輯區域，成員固定、跟著衛星一起動（和 ASER 的 area 同概念）。                                                                |     |
| **Boundary / member / designated satellite** | 邊界衛星收集區間 ISL 狀態；成員衛星監控自己 4 條 ISL、算區內路由；**DS** 是區代表，算區間路由（Fig. 2）。                                                     |     |
| **DS 預設位置**                                  | 四個角落 V(Qmax,Xmax)、V(Qmax,Xmin)、V(Qmin,Xmin)、V(Qmin,Xmax) 是候選（同時接兩個 SRD），預設右上角，其他三個當備援。                                |     |
| **CSIB**                                     | Constellation segment information base，DS 週期性發給區內衛星的區間路由資訊。                                                           |     |
| **SRv6 / SID / uSID**                        | 每個 DS 當 SRv6 controller，替區間 dominant path 發 SID，SID list 寫在 SRv6 header 做 source routing；testbed 用 micro-SID 壓縮 [46]。 |     |
| **SLS 封包**                                   | Satellite link state：來源衛星 ID、DS ID、SRD ID、ISL 屬性 tuple、時間戳。只在相鄰衛星間交換，不泛洪。                                             |     |
| **Access-stable factor γ**                   | 一顆衛星的鄰居中有幾顆在同一個 SRD。四個鄰居都同區 = access-stable。地面站優先接 access-stable 的衛星，其次接 γ 最大的，目的是減少接入衛星跨 SRD。                        |     |
| **LS / TS / HR**                             | Latency-sensitive、throughput-sensitive、high-reliability 三種服務。                                                         |     |
| **Multi-attribute consistency（≺）**           | 路徑 i 的 tuple 在三個屬性都不差於路徑 j → i ≺ j。否則記為 ≺/（不可比）。這就是 Pareto dominance。                                                 |     |
| **Dominant path set**                        | 同起終點、互相不可比的路徑集合（Pareto front）。                                                                                        |     |

### 為什麼「一致性」重要（§III-B，Fig. 3）
Tuple 延伸是 E(T_i, T_j) = {D_i + D_j, min(A_i, A_j), max(J_i, J_j)}（式 7）。這三個運算都是「單調」的：
* 若 T_1 ≺ T_2，接上任何第三段 T_3 之後仍然 E(T_1,T_3) ≺ E(T_2,T_3)（性質 1）。這讓「先剪掉被支配的路」是安全的，和 Dijkstra 能剪枝是同一個道理（Sobrinho 的 isotonicity）。
* 若 T_1、T_2 不可比，接上 T_3 之後誰好可能會變（性質 2），所以兩條都要留。

所以 MCSR 的核心其實是「**多目標的 Bellman-Ford/Dijkstra，只保留 Pareto front**」，再加上「切區讓每次算的圖變小」。

---

## 1. Problem
* 集中式（virtual node / virtual topology / snapshot + SPF）在大型星座上要替每顆衛星更新路由表，開銷大。
* 分散式 link-state 要在幾千顆衛星間泛洪，收斂時間過長。
* 現有切區方法 [22]–[24]（含 **ASER**）只按幾何均分，**沒有把「路由更新時間」當成切區的目標**。
* 多屬性 QoS 路由（joint optimization、條件限制、加權融合函數）要調權重，不同服務的決策會互相衝突；同團隊的 CMCR [31] 已在**叢集內**用 attribute consistency，但**叢集間路由和重路由**還沒做。
* 韌性路由：OPSPF [35]、R3 [34] 這類「預先算好所有故障情況」的方法，在大型星座上計算和儲存都太重；STARCURE [36] 是另一條路。
* 模擬工具：Hypatia 只實作靜態 SPF，沒有多屬性路由。

## 2. Solution 概觀（§II-B，Fig. 1）
```
地面站 GS1 ──GSL──> 接入衛星 Vc ──(intra-SRD)──> SRD 出口 ──(inter-SRD, 依 CSIB/SID)──> ... ──> 接入衛星 Vd ──GSL──> GS2
```
* 區內：每顆衛星自己用 Alg. 3 算到同區所有衛星的 dominant paths。
* 區間：DS 用 Alg. 2 以「SRD 為節點、四種 port（a/b/c/d 四個邊界）為介面」算到所有 SRD 的 dominant paths。
* 目的地在別區時，先走區內路到本區的出口衛星，再沿區間路走。
* 作者自己的描述是「分散式結構做切區、集中式策略做多屬性選路」的混合。

---

## 3. 方法細節
### 3.1 星座模型與編號（§II-A，§II-C Step 0）
* Walker-Delta N/N_O/h/α，ΔΩ = 2π/N_O、ΔΦ = 2π/N_P、Δf = 2πf/(N_O N_P)。每顆衛星 4 條 ISL（2 同軌 + 2 跨軌，連到同方向的鄰居）。
* 每個時間區間把拓樸當成加權無向連通圖 G(V,E)（snapshot）。
* 編號：離赤道面最近的那顆當 V_0，其餘逆時針排，V_i = N_P·Q_m + X_n（式 3），寫成二維邏輯座標 V(Q_m, X_n)。
* ⚠️ **我的觀察**：Walker-Delta 最後一軌接回第一軌時，衛星編號會偏移 f（Qi 2020 說的「螺旋 / spiral」）。論文的 SRD 格子和 Alg. 1 都把網路當成規則的 N_O × N_P 格子，**沒有說 seam 兩側的 SRD 怎麼接**。

### 3.2 切區：讓 T_Cov 最小（§II-C，式 1–2，Alg. 1，Fig. 2）⭐
* T_Cov = (N_O/K)·T_x + (N_P/L)·T_y + T_Flood + T_Cal（式 1）。T_x、T_y = 跨軌、同軌 ISL 平均傳播延遲；T_Cal 假設是常數。
* T_Flood ≈ L·T_x + K·T_y（式 2），意思是「SRD 對角兩顆衛星間的傳播延遲」。
* Alg. 1：對所有 K ∈ [1, N_O]、L ∈ [1, N_P] 暴力算 T_Cov，取最小。
* 除不盡時有 4 種情況：N_O mod K 和 N_P mod L 是否為 0（Case 1–4），用 ⌈·⌉/⌊·⌋ 讓各 SRD 大小盡量接近。
* SRD 更新（§II-D）：同一個 shell 加衛星 → 依新幾何重新切；加在不同 shell → 當成新的一層，原層當 relay。多顆衛星故障時也要重新評估切法。
* 直覺：K、L 越大，區間那兩項越小（區少），但區內泛洪那項越大，所以有一個中間最佳值。
* ⚠️ **公式疑點（我的觀察）**：L 是「同一軌道上」的衛星數，走過 L 顆應該是 L 個**同軌**跳（T_y），K 條軌道應該是 K 個**跨軌**跳（T_x）。式 2 卻寫成 L·T_x + K·T_y，看起來 T_x/T_y 對調了。若照物理意義改成 K·T_x + L·T_y，最佳解直接變成 K* ≈ √N_O、L* ≈ √N_P，和延遲值無關。
* ⚠️ **論文沒有報告任何星座實際選到的 (K, L) 或 SRD 數 r。** 我自己用 t=0 snapshot 估 T_x、T_y 跑了 Alg. 1（[[mcsr_example/mcsr_toy.py]]，輸出在 `mcsr_example/mcsr_toy_output.txt`）：

| 星座 | T_x（跨軌平均） | T_y（同軌） | 照式 2 原文 (K,L) | 若改成 K·T_x+L·T_y |
|---|---|---|---|---|
| Kuiper K1 34×34 | 3.63 ms | 4.31 ms | (5, 6)，約 42 區 | (6, 6)，約 36 區 |
| Starlink S1 72×22 | 1.71 ms | 6.57 ms | (4, 9)，約 54 區 | (8, 5)，約 45 區 |
| Walker3024 72×42 | 1.59 ms | 3.45 ms | (6, 10)，約 60 區 | (8, 6)，約 63 區 |
| Walker5040 84×60 | 1.25 ms | 2.42 ms | (7, 11)，約 72 區 | (9, 8)，約 80 區 |

> T_x 是我用 t=0 位置算的平均值（論文沒給它用的數字），phase factor f = 1。這張表只是幫助理解量級，不是論文的結果。所以 SRD 大約是幾十顆衛星一區、整個星座幾十區。

![[mcsr_example/mcsr_toy.png]]

### 3.3 地面站接入（§II-E）
* 最大 GSL 長度 L_MAX-GSL = h / sin φ_min（式 6）。⚠️ 這只是粗略近似（正確公式要考慮地球曲率），論文就這樣寫。
* 一個 GS 同時只接一顆衛星；優先 access-stable，再選最近的；沒有就選 γ 最大的。目的是減少接入衛星跨 SRD 換手。

### 3.4 ISL 屬性與服務選路（§III-A，Alg. 2 第 18–28 行）
* D = ISL 長度換算的傳播延遲；A = (B − b_t)/B，b_t 是時槽 t 的佇列長度、B 是最大佇列；J = 這次和上次封包到達時間差的絕對值（主要來自衛星移動和 ISL 換手）。
* 選路規則：
    * **LS**：最小 D；執行中依 A 動態調整。
    * **TS**：最大 A，D 在可接受範圍內（範圍沒定義）。
    * **HR**：J < 15 ms（引 [43]）中 A 最大的。⚠️ Alg. 2 第 26 行原文是「Select the largest J < 15 ms, then select the largest A」，「largest J」可能是筆誤，文字 §III-C 3) 的寫法是「J < 15 ms，多條就挑 A 大的」。
* 衛星會持續監控 ISL 流量，A 掉下來就重算新的最佳路來避開壅塞。⚠️ 這代表選路是**流量相依**的，可能讓路徑更常變動，論文沒討論振盪問題。

### 3.5 區間路由（§III-C，Alg. 2）
* **SRD-BCM**（boundary cooperation mechanism）：邊界衛星投票選 DS，DS 收集區間 ISL 資訊、產生 CSIB 並週期性下發。一開始選右上角，之後依各 snapshot 的區間 ISL tuple 選「最佳」DS（怎麼算最佳沒說）。
* SRD 有四種 port：a = {a_1..a_L}、b = {b_1..b_K}、c、d（四個邊界上的 ISL）。
* 演算法用三個集合：T（未算）、F（這輪要算）、R（已算）。從來源 SRD 開始，每輪對 F 中每個 SRD，把它往「還不在 R 裡」的鄰區的 port 延伸 tuple，同種 port 之間做一致性比較；如果某個鄰區同時被多個 F 中的 SRD 碰到，再對這些重複的路比一次。算完把 F 移進 R，鄰區放進下一輪 F，直到 T 為空。最後用 hop-by-hop port tracing 還原路徑。

### 3.6 區內路由（§III-D，Alg. 3，Fig. 1(c)）⭐
* 和區間相同，只是單位換成衛星、每對鄰居只有一條 ISL。
* Fig. 1(c) 的 3×3 例子：從 V(1,1) 到 V(3,3) 有兩條 dominant path：
    * 式 8：V(1,1)→V(1,2)→V(1,3)→V(2,3)→V(3,3)，tuple (64, 0.6, 10)
    * 式 9：V(1,1)→V(2,1)→V(3,1)→V(3,2)→V(3,3)，tuple (50, 0.3, 5)
    * 兩者不可比（式 9 的 D、J 較好但 A 較差），所以兩條都留。LS 選式 9，TS/HR 選式 8。
* **我用腳本重算了 Fig. 1(c)**（邊上的 tuple 從圖讀下來）：
    * 照 Alg. 3 的「波前（wave-front）」做法（已算過的衛星不再更新，所以只有**最少跳數**的路會互相比較），結果和論文的圖**完全一致**。
    * 但如果照 Definition 2 字面意思做**完整 Pareto**，V(2,2) 應該有兩條：(28, 0.6, 5) 經 V(1,2)，和 **(44, 0.8, 10)** 經 V(2,1)→V(3,1)→V(3,2)（A 比較大）。V(1,2) 甚至也多一條繞一圈的 (54, 0.8, 10)。
    * 意思是：**Alg. 3 實際上只在最少跳數的路之間找 Pareto front**，不是所有路。這對 TS/HR 服務可能錯過 A 比較大但多幾跳的路。下面 Theorem 2 說的「收斂到最佳」要在這個前提下理解。

---

## 4. 理論分析（§IV、§V-B）
* **性質**（引 [44]）：ir-reflexivity（路徑不能支配自己）、transitivity。
* **Theorem 1（無迴圈）**：若 dominant path 有迴圈 o_1→…→o_n→o_1，沿途每段都被下一段支配，遞移後得到 P(o_1) ≺ P(o_1)，和 ir-reflexivity 矛盾。成立的前提是每條 ISL 的 D > 0（D 嚴格增加）。
* **Definition 3 / Theorem 2（收斂到最佳）**：在任何靜態圖上，有限時間內得到 dominant paths，之後不再改變。證明是反證：如果有一條不在 P 裡的更好的路，依一致性比較它會被加進 P。⚠️ 證明很短，主要是重述定義；配合 §3.6 的觀察，它沒有處理 wave-front 只比最少跳數路徑這件事。
* **Lemma 1（故障下收斂）**：把故障鏈路拿掉，在剩下的拓樸上同樣成立。本質是「在新的靜態圖上重算一次」。
* **複雜度**：區間 [n·O(r²), n·O(r³)]，區內 [n·O((N/r)²), n·O((N/r)³)]，總共 [n·O((N/r)² + r²), n·O((N/r)³ + r³)]，n = 屬性數。⚠️ 這個分析**沒有算 Pareto set 的大小**：每個節點保留的路徑數在最壞情況下會隨跳數成長（格子上光是最少跳數路就有 C(K+L, K) 條），論文等於假設每節點只留常數條。

## 5. 韌性重路由（§V）
### 5.1 Dominant set 當備用路（§V-A）
* 一次計算就得到多條 dominant path。Fig. 1(c) 若 V(2,1)–V(3,1) 斷了，式 8 那條還能用，不必重算。
* 作者在貢獻裡宣稱「重路由計算次數少 45%、ISL 換手期間服務可用率 99.8%」。⚠️ **正文的實驗沒有任何一張圖或表量這兩個數字**（99.8% 只出現在 Fig. 13 MCSR-HR 在 15 Mbps 時的 PDR），我無法驗證。

### 5.2 觸發模式（§V-C，Fig. 4–5）
* **週期性更新**：全網同步，間隔一開始設 **3 分鐘**（理由是軌道週期約 90 分鐘）。衛星和鄰居互送 SLS 封包，只交換 4 條直連 ISL 的狀態和鄰居 ID，不泛洪；邊界衛星要把資訊匯整給 DS。
* **可預期的 ISL 換手**：星載 TLE 預先算好，衛星飛到**緯度接近傾角 α** 時預先關閉跨軌 ISL，同軌 ISL 不動。（這就是 OPSPF 的想法，OPSPF 是 Walker-Star 在緯度 > 70° 關。）
* **條件觸發（隨機故障）**：相鄰衛星**連續 3 次**收不到 SLS 就判定故障（類似 OSPF dead interval）。更新範圍看故障鏈路的位置：
    1. 兩端都在同一 SRD 內、都不是邊界衛星 → 只更新區內。
    2. 一端在區內、一端是邊界衛星 → 更新整個 SRD（含邊界）。
    3. 兩端都是同一 SRD 的邊界衛星 → 只更新該區邊界。
    4. 兩端是**相鄰 SRD 的邊界衛星** → 影響最大，通知 DS 並重算 CSIB。
* **衛星故障** = 它所有鏈路一起斷：成員衛星故障 → 剪掉 4 條 ISL、重算區內；邊界衛星（非 DS）→ 通知區內和 DS，DS 重算 CSIB；DS 故障 → 換備援 DS，備援都壞了就從剩下的邊界衛星選新的，再走第 2 種流程。
* ⚠️ SLS 的發送間隔沒給，所以「3 次收不到」到底是多少毫秒不知道，這直接決定故障偵測時間。

---

## 6. Evaluation（§VI）
### 6.1 Testbed（§VI-A，Fig. 6–7）
* 以 **Hypatia** [41] 為基礎，三個模組：
    1. 星座產生（numpy、astropy、pyephem 產 TLE、sgp4、networkx、geopy），建 ISL/GSL、決定 SRD。
    2. MCSR 路由計算（含 §V 的韌性策略）。
    3. ns-3 封包層模擬 + **Cesium** 視覺化；支援 **SRv6 extension header**、multi-attribute SID 用 uSID 壓縮。
* Fig. 7：四個星座的路徑視覺化和「理論 RTT vs 模擬 RTT」（Manila–Dalian、Rio–St. Petersburg、Guangzhou–Chicago、London–Sydney）。
* ⚠️ 程式碼沒有公開連結。

### 6.2 設定（§VI-B，Table II）
| 參數 | 值 |
|---|---|
| Kuiper K1 | 1156 / 34 軌 / 630 km / 51.9°，φ_min = 45°（論文寫的；我沒去核對 FCC 文件） |
| Starlink S1 | 1584 / 72 軌 / 550 km / 53°，φ_min = 25° |
| Walker3024 | 3024 / 72 軌 / 550 km / 60°，φ_min = 45° |
| Walker5040 | 5040 / 84 軌 / 550 km / 70°，φ_min = 45° |
| Walker10000 | 10000 / 100 軌 / 550 km / 70°（只出現在 Fig. 10、14 的圖說，Table II 沒列） |
| Phase factor f | 1 |
| ISL / GSL 頻寬 | 1 Gbps / 100 Mbps |
| Buffer 長度 B | 500（單位沒寫） |
| 封包大小 | 1380 bytes |
| 地面站 | 世界人口前 100 大城市，「所有 GS 配對」 |
| 比較對象 | SPF [11]、OSPF [22]、AODV [18]、TPLB [26]、CMCR [31] |

* ⚠️ **沒交代的東西**：每個實驗有幾條 flow、哪些 GS 配對；CBR 流量怎麼分配；收斂時間實驗的故障模型（幾條鏈路、隨機還是指定、多久故障一次）；「iteration 次數」怎麼數；jitter 在模擬裡怎麼產生；各 baseline 怎麼實作。
* ⚠️ **引用怪異**：SPF 引的是 [11]（一篇 CubeSat DTN routing survey）；「OSPF」引的是 **[22] ASER**（所以 OSPF baseline 可能其實是 ASER 的分區 OSPF，論文沒說清楚）；Fig. 10/14 的「1–4」是 Starlink S1、Walker3024、Walker5040、Walker10000，Kuiper K1 沒出現在這兩張圖。
* 模擬長度：Fig. 8 是 200 s；Fig. 11 是 30 分鐘；其他沒寫。

### 6.3 結果，以及文字和圖的落差 ⭐
下表左邊是論文正文寫的數字，右邊是**我從圖上讀的大約值**（目測，誤差大約 ±5%）。

| 指標 | 論文文字 | 我從圖讀到的 |
|---|---|---|
| **Fig. 8 路徑變化**（200 s 中位數） | K1 4 次、S1 6 次、W3024 6 次、W5040 8 次；max−min hop > 5 的連線 ≤ 10%；S1 max/min hop ≥ 1.5 的連線 ≤ 20% | 和文字大致一致 |
| **Fig. 9 RTT 波動** | S1 變化最大，max−min 中位數約 5 ms；約 30% 連線 max RTT 比 min 大 20% 以上 | 大致一致 |
| **Fig. 10 iteration 次數**（Walker10000） | MCSR < 3000，SPF > 6000，SPF「接近 MCSR 的兩倍」；OSPF、CMCR 成長比 TPLB、AODV 快 | MCSR ≈ 1850、SPF ≈ 6250（約 3.4 倍）；AODV ≈ 3800 最高、TPLB ≈ 3100、OSPF ≈ 2950、CMCR ≈ 2850，**和文字說的排序相反** |
| **Fig. 11 平均 RTT**（S1，30 min） | MCSR-LS < 100 ms；AODV/TPLB/CMCR 約 110–130 ms；SPF 接近 150 ms；快約 33% | MCSR-LS ≈ 78、CMCR ≈ 82、TPLB ≈ 92、AODV ≈ 98、SPF ≈ 132 ms。**CMCR 只差約 5%**，對 SPF 約少 40% |
| **Fig. 12 吞吐**（S1，50 Mbps CBR） | 比 AODV、CMCR 多約 19%，比 TPLB 多約 30% | MCSR-TS ≈ 920、CMCR ≈ 900、TPLB ≈ 875、AODV ≈ 790、SPF ≈ 535 Mbps。**對 CMCR 只多約 2%、TPLB 約 5%、AODV 約 16%**，只有對 SPF 才有大差距（約 70%） |
| **Fig. 13 PDR**（S1，15→50 Mbps） | MCSR-HR 從 99.8% 降到 97.2%；SPF 92.5%；AODV、CMCR 約 94% | 50 Mbps 時 MCSR-HR ≈ 94.2%、CMCR ≈ 92.8%、TPLB ≈ 92.4%、SPF ≈ 91.8%、AODV ≈ 91.6% |
| **Fig. 14 收斂時間**（ISL 故障，Walker10000） | MCSR ≈ 2200 ms；OSPF ≈ 6000、CMCR ≈ 4800、SPF ≈ 5400 ms；比 SPF 少最多 63% | MCSR ≈ 1500、CMCR ≈ 2000、OSPF ≈ 2450、TPLB ≈ 2550、AODV ≈ 2850、SPF ≈ 5400 ms。對 SPF 約少 72%，**對 CMCR 只少約 25%** |

* 圖說也有小錯：Fig. 11、12、13 的圖說沒列 TPLB，但圖例和正文都有。
* **我的解讀**：圖本身支持「MCSR 比 SPF 好很多」，但對同團隊的 CMCR，以及 TPLB，差距比文字小很多。數字可能是改版時圖或文字沒同步更新，**引用這篇的數字時最好用圖、不要用正文**。

---

## 7. 值得讀的段落
1. **§III-B + Fig. 3 + 式 7**：多屬性一致性 = Pareto dominance，以及為什麼 (+, min, max) 延伸保持單調。想深入可以去讀 Sobrinho & Ferreira SIGCOMM 2020 [30]。
2. **Fig. 1(c) + 式 8–9**：對著圖自己算一次 3×3 的 dominant path，再和 [[mcsr_example/mcsr_toy.py]] 的完整 Pareto 結果比，就能看出 wave-front 的限制。
3. **§II-C 式 1–2 + Alg. 1**：切區目標函數；注意 T_x/T_y 的疑點。
4. **§V-C 2)**：四種故障位置對應的更新範圍，是 SRD 能把故障影響「局部化」的具體機制，可和 ASER、Qi 2020 的 restricted flooding 對照。
5. **Fig. 10–14 對照正文**：練習「看圖不要只看文字」。

## 8. 和專案裡其他 routing 筆記的關係
* **[[OPSPF_Orbit_Prediction_Shortest_Path_First_Routing_for_Resilient_LEO_Satellite_Networks]]（OPSPF，MCSR 的 [35]）**
    * MCSR 在 related work 把 OPSPF 歸為「預先替所有可能的故障算好路由表」的 proactive 方法，並批評它在大型星座上計算和儲存太重。⚠️ 這個描述和 OPSPF 本身不太一樣：OPSPF 是用軌道預測拿掉**可預期的**極區斷線，突發故障還是靠 OSPF Hello/LSU，並不是替所有故障預算。
    * 諷刺的是，MCSR 處理週期性 ISL 換手的方式（**星載 TLE、預先關跨軌 ISL、同軌不動**）**基本上就是 OPSPF 的靜態模組**，只是關閉的位置從極區（> 70°）換成 Walker-Delta 的「緯度接近傾角 α」。
    * 隨機故障：OPSPF 用 OSPF Hello 逾時 + 全網 LSU；MCSR 用連續 3 次沒收到 SLS + **依 SRD 限制範圍**的更新，再加上 dominant set 裡的現成備用路。
    * 規模差很多：OPSPF 是 LEO-48 Walker-Star（Exata/STK）；MCSR 是 1156–10000 顆 Walker-Delta（Hypatia/ns-3）。MCSR 的 baseline 沒有 OPSPF。
    * OPSPF 的後續 [[Lightweight_Route_Flooding_via_Flooding_Topology_Pruning_for_LEO_Satellite_Networks]] 是另一種降低突發故障泛洪的方法（修剪泛洪拓樸）；MCSR 是切區限制泛洪範圍。兩者可以疊加。
* **[[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]]（StableRoute）**
    * MCSR **沒有引用** StableRoute。
    * 共同點：都「保留不只一條候選路」。StableRoute 保留所有**等長**最短路的下一跳，目的是不必換路就不換；MCSR 保留 **Pareto 不可比**的路，目的是 QoS 選擇和故障時的備用。
    * 相反點：StableRoute 的目標是**減少換路**（TCP 怕亂序）；MCSR 的 LS/TS 規則會**依 A（佇列）動態換路**，Fig. 8 中位數 200 s 內換 4–8 次（大約 25–50 s 一次）。MCSR 完全沒討論換路對 TCP 的影響，這正好是 StableRoute 擔心的事。
    * 可以想像一個組合：在 MCSR 的 dominant set 裡套用 StableRoute 的「念舊」規則（原本的路還在 dominant set 裡就不換）。
    * StableRoute 用 Walker-Star、每條連線成本 1；MCSR 用 Walker-Delta 和實際延遲，等長路應該少很多，但 Pareto 的不可比路可能更多。
* **[[A_Distributed_Survivable_Routing_Algorithm_for_Mega-Constellations_With_Inclined_Orbits]]（Qi 2020）**
    * MCSR **沒有引用** Qi 2020，但兩篇問題非常接近：都是 **Walker-Delta、分散式、抗故障**。
    * 限制故障影響範圍的方法不同：Qi 用 **f_ttl 跳的 restricted flooding**（範圍以跳數算，和位置無關）；MCSR 用 **SRD 邊界**（範圍由切區決定，邊界上的故障影響比較大）。
    * 備用路：Qi 每個目的地有 1–2 條 primary + 2 條 secondary（X-Y routing，O(1) 算出）；MCSR 的備用路來自 dominant set（數量不固定，要跑多目標搜尋）。
    * 拓樸：Qi 明確處理 Walker-Delta 的**螺旋 seam（phase factor F）**；MCSR 的 SRD 格子沒有討論 seam 兩側怎麼接（見 §3.1）。
    * Qi 只看延遲和故障，沒有 QoS 多屬性；MCSR 只用 Pareto 而沒有 Qi 的 loop-avoidance header（MCSR 的無迴圈靠 Theorem 1 加上 SRv6 source routing）。
    * 若要把 MCSR 加進 PC 上 qi2020-replication 那套實驗，最直接可比的是「20% 鏈路故障下的延遲」和「signalling 封包數」，但 MCSR 沒有給這兩種數字。
* **[[Stable_Hierarchical_Routing_for_Operational_LEO_Networks]]（SHORT，MCSR 的 [17]）**
    * MCSR 在 related work 把 SHORT 歸成「**geographic routing**，依位置給衛星地理位址」。⚠️ 這個分類不太準：SHORT 是**階層式**路由（地面 / shell / orbit 三層），位址綁在**地面地理 cell** 和 orbital-geodetic 座標上，不是 Henderson 那種逐跳貪婪的地理路由。
    * 兩篇都是「切階層來降低更新」，但錨點相反：SHORT 錨在**地面不動的地理位置**，GSL 換手不必更新路由；MCSR 的 SRD **跟著衛星動**（和 ASER 一樣），GSL 換手會讓接入衛星改變，所以要靠 access-stable factor γ 減少跨 SRD。
    * SHORT 用 StarryNet 重播真實 TLE，量路由表更新次數（少 9–31,816×），沒有流量模型；MCSR 有流量和 QoS 指標，但收斂時間的故障模型沒交代。兩篇剛好互補。
    * SHORT 處理多 shell；MCSR 目前只有單層，多層留作 future work（§II-D 只說新 shell「當新的一層、原層當 relay」）。
* **[[ASER_Scalable_Distributed_Routing_Protocol_for_LEO_Satellite_Networks]]（ASER，MCSR 的 [22]）**：MCSR 最直接的前身。ASER 的 l×m area 和 MCSR 的 K×L SRD 幾乎是同一件事。差別是 ASER 用「m > W（極區換手區）」保證區間鄰接不變；MCSR 改用 T_Cov 選大小，並加上多屬性選路和 SRv6。MCSR 的「OSPF」baseline 引的就是 ASER。
* **[[On_distributed_geographic-based_packet_routing_for_LEO_satellite_networks]]（Henderson）**：MCSR related work 的「geographic routing」那句其實比較像在講這類方法，卻引了 SHORT。
* **[[A_Disruption_Tolerant_Distributed_Routing_Algorithm_in_LEO_Satellite_Networks]]（DTDR）**：DTDR 也是「故障只泛洪 n 跳」，和 Qi 一樣以跳數限制範圍；MCSR 以區域限制。
* **[[STARVERI_Efficient_and_Accurate_Verification_for_Risk-Avoidance_Routing_in_LEO_Satellite_Networks]]**：兩篇都用 **source routing**（STARVERI 用 relay + MAC、MCSR 用 SRv6 SID list）讓來源控制路徑；MCSR 的 SRv6 區間路徑理論上可以拿來做 STARVERI 那種「避開某區」的路徑控制。
* **[[OSPF_in_Low_Earth_Orbit_Stability_overhead_and_routing_dynamics]]**：那篇量的是 OSPF 在 LEO 的收斂和 SPF 事件頻率；MCSR 的 Fig. 14 是同一類指標，但設定交代得少很多，很難直接比。
* **[[Network_topology_design_at_27000_km_hour]]（Motif，MCSR 的 [37]）**：MCSR 只在「模擬 testbed 很重要」那句引用它，和 ISL 拓樸設計本身無關。

## 9. 讀後評論
* **優點**
    * 把「切區降收斂」和「多屬性 QoS」接在一起，問題設定有意義；用 Pareto 取代加權和，避免調權重。
    * 四種故障位置的更新範圍設計清楚，是 SRD 架構真正的好處。
    * 和 SRv6 / uSID 接軌，比很多只停在演算法層的論文更接近實作。
    * 規模大（到 10000 顆）、用 Hypatia + 真實星座參數。
* **限制 / 質疑點**
    * **正文數字和圖不一致**（§6.3），而且不一致的方向都對 MCSR 有利；對 CMCR、TPLB 的實際優勢比文字小很多。
    * 收斂時間實驗的**故障模型、流量設定、baseline 實作**都沒交代；「重路由次數少 45%、可用率 99.8%」沒有對應實驗。
    * **Alg. 3 只比最少跳數的路**（我用 Fig. 1(c) 驗證過），和 Definition 2、Theorem 2 的「完整 dominant set」說法有落差。
    * 複雜度分析忽略 Pareto set 大小。
    * 式 2 的 T_x/T_y 可能對調；論文沒報告實際的 (K, L)。
    * 選路依佇列 A 動態變動，可能造成振盪和 TCP 亂序，論文沒討論（StableRoute 的觀點）。
    * Walker-Delta 的 seam、多 shell、DS 單點負載（每區所有區間計算和 CSIB 都在 DS）都沒處理。
    * A 和 J 是**本地、即時**的量，但區間路由要由 DS 彙整再週期性下發（3 分鐘？），資訊很可能過時；論文沒說 CSIB 的更新頻率和 A 的更新頻率關係。
    * 程式碼沒有公開。
* **對研究的啟示**：如果要延伸 OPSPF / Qi 這條線，MCSR 提供了兩個可借用的想法：(1) 用**區域**而不是**跳數**限制故障更新範圍；(2) 用 Pareto set 同時當 QoS 選擇和故障備用。但它的實驗數字不適合直接拿來當 baseline 比較，比較適合自己重做。

---
*筆記建立：2026-11-03，依上傳 PDF（17 頁）逐段閱讀，所有圖表都看過。標 ⚠️ 的是我無法從論文驗證或我自己的觀察；§6.3 右欄是目測讀圖。Toy 腳本與圖：`notes/routing/mcsr_example/`（mcsr_toy.py、mcsr_toy.png、mcsr_toy_output.txt）。*
