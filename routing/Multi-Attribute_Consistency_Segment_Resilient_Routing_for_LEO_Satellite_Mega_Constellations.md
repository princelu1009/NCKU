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

### 用「寄包裹」來理解 SRD / DS / CSIB / SRv6 / uSID
把衛星想成**郵局**，封包想成**包裹**：

| 名詞 | 類比 | 說明 |
|---|---|---|
| **SRD** | **行政區** | 1584 間郵局（Starlink S1）被切成 48 個行政區（6×6 一區）。每間郵局只熟自己區內的街道，不知道別區裡面長怎樣。 |
| **DS** | **區總局** | 每區有一間郵局負責對外。它和其他區的總局交換資訊，算出「要到某一區，該經過哪些區」。 |
| **CSIB** | **區總局發的路線單** | 總局把答案寫成一張單子：「要到 D 區，經過 B 區（或經過 C 區）」，**影印給區內每一間郵局**。同區的人拿到的單子一模一樣；每隔幾分鐘或有路斷掉時更新。單子上常常一個目的地有 2–3 個選項（一條比較快、一條比較不擠），只要不是每一項都比別人差就保留 → 這就是 dominant path / 多屬性一致性。 |
| **SRv6** | **貼在包裹上的檢查點標籤** | 第一間郵局（寄件人頭上的衛星）看路線單，依服務挑一條（LS 挑最快、TS 挑最不擠），在包裹上貼標籤：「檢查點 1 → 檢查點 2 → 檢查點 3 → 終點局」。檢查點就是**換區的那幾間郵局**。沿路每間郵局只看標籤：「下一個檢查點是我嗎？是 → 劃掉，看下一個；不是 → 用自己區內的街道往那個檢查點送」。**郵局不用記住任何一個包裹**，計畫跟著包裹走。 |
| **uSID** | **標籤上的簡碼** | 寫完整地址（IPv6 一個 16 bytes）標籤會很大。uSID 給每間郵局一個 2-byte 簡碼，一張普通大小的標籤（一個 128-bit 位址 = 32-bit block + 6 個 16-bit uSID）就能寫 6 個檢查點，經過一個檢查點就把位址左移 16 bit。 |

**一句話**：區總局（DS）做路線單（CSIB）；第一間郵局從單子挑一條路，把檢查點清單貼在包裹上（SRv6），用簡碼寫（uSID）；之後每間郵局只看「下一個檢查點」。

補充幾個容易誤會的地方：
* 標籤是**每個包裹一張**，不是每顆衛星一張。同一個 flow、同一個服務、同一段時間內的包裹，標籤一樣；換服務（LS/TS）、或過一段時間衛星移動了，標籤就不同（因為標籤上寫的是**哪幾顆衛星**，不是地點）。
* 標籤只寫**換區的點**，不是每一跳。一條 25 跳的路，可能只有 5–9 個檢查點；區內怎麼走由當地郵局自己決定（loose source routing）。
* 衛星身上只有小表：「我的簡碼是多少」＋「區內怎麼走」＋（同區共用的）CSIB。表的大小跟區的大小有關，跟流量多少無關 —— 這是 SRv6 + 切區能擴展的原因。代價是每個包裹多一張標籤（header），uSID 就是用來把這個代價縮小。
* 斷路時：起點郵局的路線單裡本來就有備用路（dominant set 的另一條），新包裹直接貼新標籤就好；已經在路上、貼舊標籤的包裹，走到斷掉的檢查點前會被丟掉或就地繞路。

### 集中式 vs 分散式（精簡版，2026-11-18）
> 這是 §I 的動機敘述，不是論文的貢獻所在；標籤怎麼叫不影響演算法本身，簡報一句帶過即可。

* **定義**：集中式 = 一個 controller 替每顆衛星算好路由表再送下去（傳的是**答案**）；分散式 = 消息泛洪給所有衛星、每顆衛星自己算（傳的是**消息**）。衛星一多，前者算不完、後者傳不完。
* **MCSR 其實是階層式**：
    * 區間：每區一個 DS 跑 Alg. 2，算「本區到其他各區」的路並發 CSIB / SID。對區內成員來說 DS 替大家算（局部集中）；但全星座沒有凌駕所有 SRD 的 controller，約 48 個 DS 各算各的，等於**以 SRD 為節點的分散式 link state**（類似 OSPF 分區、ASER）。
    * 區內：每顆衛星自己跑 Alg. 3（分散式）。ㄋㄟˉ
* **作者原文**（§I 最後一段）說「分散式切區 + 集中式多屬性選路」；照論文自己的方法，集中的只有 DS 的區間路徑，區內選路仍是每顆衛星自己算，所以那段話是簡化過的說法。
* ⚠️ DS 要算到所有 SRD 的路，需要其他區的邊界 ISL 資訊，論文沒說 DS 之間怎麼交換、多久交換一次。
* **簡報一句**：「MCSR 是階層式：切成 SRD，每區一個 DS 負責區間路由，區內由每顆衛星自己算。」

---

## 1. Problem
* 集中式（virtual node / virtual topology / snapshot + SPF）在大型星座上要替每顆衛星更新路由表，開銷大。
* 分散式 link-state 要在幾千顆衛星間泛洪，收斂時間過長。
* 現有切區方法 [22]–[24]（含 **ASER**）只按幾何均分，**沒有把「路由更新時間」當成切區的目標**。
* 多屬性 QoS 路由（joint optimization、條件限制、加權融合函數）要調權重，不同服務的決策會互相衝突；同團隊的 CMCR [31] 已在**叢集內**用 attribute consistency，但**叢集間路由和重路由**還沒做。
* 韌性路由：OPSPF [35]、R3 [34] 這類「預先算好所有故障情況」的方法，在大型星座上計算和儲存都太重；STARCURE [36] 是另一條路。
* 模擬工具：Hypatia 只實作靜態 SPF，沒有多屬性路由。

### 1.1 §I-A Related Works：用 toy 例子看舊方法的問題和 MCSR 的改進（2026-11-18）⭐
§I-A 有四段，每段點出一個缺口，各對應 MCSR 的一個部分。下面用同一個小世界：**8 條軌道 × 每軌 4 顆 = 32 顆衛星，每條 ISL 10 ms**。

**(1) 切區（ASER [22]、[23]、[24]）→ MCSR 的 SRD + Alg. 1**
* 舊方法：照幾何切，例如「切成兩半」（兩區各 4 軌 × 4 顆）。沒有把「路由更新時間」當目標。
* MCSR：用 T_Cov（區內傳完 + 區間交換的時間，式 1–2）替每種切法打分，Alg. 1 全部試一遍取最小。

| 切法（K × L） | 區數 | T_Cov |
|---|---|---|
| 不切（8×4） | 1 | 140 ms |
| 切兩半（4×4，照幾何） | 2 | 110 ms |
| **4×2 或 2×2（Alg. 1 選的）** | 4 或 8 | **100 ms** |

* 區太大 → 區內泛洪慢；區太小 → 區間交換慢；中間有最佳值。
* ⚠️ 這個好處是用論文自己的公式算的，不是量測。
* ⚠️ 這段開頭引的「segment routing」[20]、[21] 是 SRv6 那種 source routing（標頭裡放 waypoint list），後面卻接到「切區」（segmentation）。兩件事只是剛好同一個字，MCSR 兩個都用（SRD 切區、SRv6 放 waypoint），但這段把它們混在一起講。

**(2) 多屬性路由（TPLB [26]、[27]–[29]）→ (D, A, J) 一致性 + Alg. 2/3**
三條從 A 到 B 的路（數字取自 Fig. 1(c)）：
* P1：延遲 50 ms、可用 buffer A = 0.3（快但忙）
* P2：延遲 64 ms、A = 0.6（慢一點但空）
* P3：延遲 70 ms、A = 0.2（兩項都比 P1 差）

舊方法一：**加權和 [29]**，分數 = w ×（延遲/100）+（1 − w）× 負載，負載 = 1 − A，越低越好。

| 權重 w | P1 分數 | P2 分數 | 誰贏 |
|---|---|---|---|
| 0.5 | 0.60 | 0.52 | P2，所有服務都走 P2 |
| 0.8 | 0.54 | 0.59 | P1，所有服務都走 P1 |

* 問題 1：**所有服務只有一個贏家。** w = 0.5 時視訊通話被迫走慢的路；w = 0.8 時大檔下載被迫走忙的路，總有人吃虧。就算每種服務各調一個 w，也還有下面兩個問題。
* 問題 2：**權重沒有依據，w ≈ 0.68 就翻盤。** 延遲除以 100 還是 200 答案也會變，因為是把毫秒和比例加在一起。
* 問題 3：**很脆弱。** 在翻盤點附近，A 只要小小變動（每秒都在變），所有流量會一起從一條路跳到另一條。
* 問題 4：**加總表達不了瓶頸。** 負載真正的意義是最忙那條鏈路（min A），逐段相加會讓「一條全滿 + 幾條很空」看起來和「幾條半忙」差不多。

舊方法二：**門檻（TPLB [26]）**：「走最快的路，直到它的 buffer 超過 θ 才換。」
* θ = 0.8：大家都留在 P1（已 0.7 滿），越塞越滿。
* θ = 0.6：大家一起跳到 P2，P2 滿了又一起跳回來（羊群效應、來回震盪）。
* 正確的 θ 取決於當下流量，而流量一直在變。
* ⚠️ **TPLB 原文其實不是這樣（2026-11-24 讀了 TPLB 原文，Shi、Liu、Liu，VTC2022-Spring）**：MCSR 把它寫成「先用延遲選 3 條候選、再用 buffer 門檻挑」，但 TPLB 實際是：
    * 每顆衛星每 T_Tc 算**最佳 + 次佳兩條不重疊的路**；鏈路權重 = σ(傳播延遲 + 用 **Kalman filter 預測**的排隊延遲)。
    * **預先分流（pre-shunting）**：來源依兩條路「接下來兩跳」的擁塞等級，**按機率**分配流量（式 10），在擁塞發生前就把流量分散。
    * 已經擁塞時：用 Th1、Th2 把鏈路分成 free / busy / congested（加上下一跳共 9 種情況），查表把流量轉到最佳、次佳或長距離鏈路；另有 dynamic public queue 暫存快被丟的封包。Th1、Th2 由最壞輸入速率公式算出（式 11–12），不是隨便調的。
    * 實驗：類 Iridium 70 顆衛星、7 軌、780 km、ISL 10 Mb/s、100 條 flow，ns-3 比 TLR、SALB；掉包和吞吐較好，端到端延遲略高（繞路）。
    * 所以 MCSR 的批評只有一半成立：門檻不是亂調的；真正站得住的是 **TPLB 對所有服務用同一個權重**，沒有依服務分開選路。

**MCSR 的做法**：不把指標混成一個分數。丟掉 P3（被 P1 全面支配），保留 P1 和 P2（互不支配），每種服務用自己的規則挑：LS（視訊）挑最小 D → P1；TS（下載）挑最大 A → P2。不用調權重、不用混單位。CMCR [31] 已在**叢集內**這樣做，MCSR 擴到**叢集間 + 重路由**。
* ⚠️ 公平地說：MCSR 沒有完全解決問題 3。TS 還是追著每秒變動的 A 跑，所以我們的重現裡 TS 在 100 s 內換路 34 次。MCSR 解決的是「調權重」，不是「換路震盪」。
* **一句話總結（簡報可用）**：「舊方法把延遲、負載、抖動混成一個固定的分數或門檻，忽略了不同服務在意的指標不同，所以所有服務走同一條路，而且權重 / 門檻很難調。MCSR 保留所有互不支配的路，讓每種服務自己挑。」（對應原文：舊方法 "neglect the sensitivities of diversified services to different QoS metrics, leading to conflicts"。）

**(3) 韌性路由（R3 [34]、OPSPF [35]、STARCURE [36]）→ §V**
* 舊方法：替每一種可能的故障先算好備用表。
    * Toy 有 64 條鏈路：單一故障 64 張表，雙故障 C(64, 2) = 2,016 張。
    * Starlink S1 約 3,168 條鏈路：雙故障約 500 萬種，衛星上算不完也存不下。
* MCSR：備用路是「順便」得到的。P1 上某條鏈路斷了，同一次計算已經有 P2，直接切過去不用重算；更新範圍也只在區內，只有區間鏈路斷了才通知 DS。
* ⚠️ 前提是 dominant set 真的有 2 條以上。我們的 Hypatia 重現裡平均只有約 1 條，所以常常沒有備用路。

**(4) 模擬平台 → Hypatia 擴充（§VI-A）**
* STK 擅長軌道、不擅長網路；ns-3 可擴展；SNS3 針對 GEO；Hypatia [41] 適合巨型星座但「只有靜態 SPF」，所以作者加上 MCSR + SRv6。
* 對我們的意義：在 Hypatia 上重現是公平的，和作者起點相同。

**整段一句話**：舊方法「照形狀切、用一個固定規則打分、把所有故障先算好」；MCSR「照更新時間切、保留所有互不支配的路讓服務自己挑、同一組路順便當備用」。

**§I-A 值得質疑的地方**
* 有些引用很鬆：[28] 是內容放置（content placement）的論文，卻被引來說「條件限制」；[33] 是微控制器輻射測試，被引來說「小衛星容易故障」。
* 「segment routing」和「segmentation」混用（見 (1)）。
* 對 TPLB「門檻難調」的批評，同樣適用在 MCSR-TS（A 一直變 → 換路震盪）。

### 1.2 多屬性一致性從零開始（2026-11-18）
1. **單一指標時「最好」很明確**：SPF 只看延遲，50 ms 的路贏 64 ms 的路，Dijkstra 一定有唯一贏家。
2. **多個指標時「最好」不再明確**：每條 ISL 有三個值，D（延遲，越低越好）、A（可用 buffer，0 = 佇列滿、1 = 全空，越高越好）、J（抖動，越低越好）。
    * 比喻：買機票。航班 1：$300、14 小時；航班 2：$500、9 小時；航班 3：$550、15 小時。航班 3 兩項都比航班 1 差 → 「被支配」，直接丟掉。航班 1、2 各贏一項，沒有誰是「最好」，看人選：學生選 1、商務客選 2。{1, 2} 就是 **Pareto set**，論文叫 **dominant path set**。
    * MCSR 多屬性路由的全部想法：**保留所有「三項都沒有被別人全面打敗」的路，再讓每種服務自己挑。**
3. **一條路的三個值怎麼算（式 7）**：P1 = 鏈路 1 (20, 0.8, 3) + 鏈路 2 (30, 0.3, 5)。
    * D 相加：20 + 30 = 50 ms（延遲會累加）。
    * A 取最小：min(0.8, 0.3) = 0.3（一條路只跟它最忙的那段一樣空，瓶頸）。
    * J 取最大：max(3, 5) = 5（最差的抖動決定整條）。
    * 所以 P1 = (50, 0.3, 5)；另一條 P2 = (64, 0.6, 10)。P1 延遲、抖動較低但 buffer 較少，P2 相反 → 互不支配，兩條都留。
4. **每種服務從集合裡挑**：LS（視訊）挑最小 D → P1；TS（大檔下載）挑最大 A → P2；HR（可靠控制流量）先要 J < 15 ms（兩條都過），再挑最大 A → P2。
* **「一致性」的意思**：如果 P1 現在三項都贏 P3，兩條接上同一段之後 P1 還是贏（D 加同樣的值、A 和同樣的值取 min、J 和同樣的值取 max，順序不變）。所以**提早丟掉 P3 是安全的**，Alg. 2/3 才能像 Dijkstra 一樣剪枝，不用列舉所有路。
* **我們重現的觀察**：實際跑起來 P1、P2 通常共用最後幾段很忙的鏈路，A 變成一樣，其中一條就被另一條全面支配，集合通常只剩 1 條，所以 LS 和 TS 大多選同一條路。

## 2. Solution 概觀（§II-B，Fig. 1）
```
地面站 GS1 ──GSL──> 接入衛星 Vc ──(intra-SRD)──> SRD 出口 ──(inter-SRD, 依 CSIB/SID)──> ... ──> 接入衛星 Vd ──GSL──> GS2
```
* 區內：每顆衛星自己用 Alg. 3 算到同區所有衛星的 dominant paths。
* 區間：DS 用 Alg. 2 以「SRD 為節點、四種 port（a/b/c/d 四個邊界）為介面」算到所有 SRD 的 dominant paths。
* 目的地在別區時，先走區內路到本區的出口衛星，再沿區間路走。
* 作者自稱「分散式切區 + 集中式多屬性選路」的混合；實際上是階層式（見 §0 精簡版）。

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
* **一句話（簡報可用）**：「MCSR 決定路徑；SRv6 把這條路徑寫在封包標頭裡帶著走；uSID 把它壓縮。」
    * SRv6 不是網際網路平常的轉送方式（平常是每台路由器自己查表決定下一跳），而是「**由發送端把整條路寫進標頭**」的變形，剛好符合 MCSR 由 DS 決定路徑的做法。
    * uSID 是一種編碼技巧：同一串 waypoint 改用 16-bit 的短 ID 打包，不用每個都放完整 16 bytes 的 IPv6 位址，標頭就變小（例：6 個 waypoint 從 96 bytes 降到約 16 bytes）。
    * ⚠️ 論文只說有做，沒有給標頭大小或開銷的任何數字。

### 6.1.1 Hypatia 和 MCSR 的關係：一層一層看（2026-11-19）⭐
**比喻：駕駛模擬器 + 導航 app**
* **Hypatia = 駕駛模擬器**：負責整個世界（每一刻每台車、每條路在哪裡），再讓車子真的開過去。
* **MCSR = 導航 app**：只負責「往哪裡轉」。把它插進模擬器裡，看它表現好不好。

| 層 | 比喻 | 誰負責 |
|---|---|---|
| 1. 軌道 | 每 100 ms 每台車在哪 | Hypatia（satgenpy：TLE + 軌道推算） |
| 2. 拓撲 | 現在有哪些路、多長（ISL、GSL） | Hypatia（satgenpy） |
| 3. **路由** | **導航 app：往每個目的地要怎麼轉** | **MCSR 放在這一層**，取代 Hypatia 內建的 SPF |
| 4. 封包轉送 | 車子真的在路上開：排隊、塞車、掉包 | Hypatia 的 ns-3 部分 |
| 5. 量測 | 花多久到、多少車到得了 | ns-3 app：ping RTT、TCP/UDP 吞吐（對應 Fig. 11–13） |

* **MCSR 只在第 3 層**，第 1、2、4、5 層都是 Hypatia 提供的。作者（和我們的 `algorithm_mcsr.py`）只換掉路由那一塊，其他沿用。

**兩個和 MCSR 特別有關的限制**
1. **Hypatia 平常是「先離線把路由算好，再跑流量」**，像出發前就把每段路線印好。SPF 只要路長（D），這樣沒問題；但 MCSR 的 A（可用 buffer）取決於即時流量，只有第 4 層才有。所以要正確用 A，路由必須在 ns-3 裡**邊跑封包邊算**。這就是作者把 MCSR + SRv6 放進 ns-3 的原因，也是我們離線版只能近似 A 的原因。
2. **Hypatia 不模擬路由訊息本身**。它直接把正確的表瞬間發給每顆衛星（上帝視角），所以泛洪、DS 之間的交換、CSIB 這些訊息（也就是 T_Cov、收斂時間在講的東西）Hypatia 都不會模擬，要另外建模或自己加。看論文的收斂時間結果（Fig. 14）時要記得這點。

### 6.1.2 Hypatia 的實作細節：檔案怎麼從 satgenpy 流到 ns-3（2026-11-20）
**一句話**：satgenpy 用 Python 算出「世界」和「路由」，寫成文字檔；ns-3 讀這些檔，用真的封包把路由「重播」一次。

**Hypatia 的 GitHub（snkas/hypatia）裡有什麼**
| 資料夾 | 做什麼 |
|---|---|
| `satgenpy/` | Python。產生 TLE（像 S1 這種合成星座是它自己寫 TLE）、用 SGP4 算位置、建 ISL / GSL、算路由（`satgen/dynamic_state/`） |
| `ns3-sat-sim/` | ns-3.31 + satellite-network 模組：讀 satgenpy 的檔案、模擬封包（排隊、掉包）、量 RTT / 吞吐 |
| `satviz/` | Cesium 視覺化（像 MCSR Fig. 7(a)–(d) 那種圖） |
| `paper/` | 重現 Hypatia 論文自己實驗的腳本 |
| `integration_tests/` | 整合測試（我們在 PC 上跑過的 Manila→Dalian） |

**satgenpy 輸出的檔案（= 兩半之間的介面）**
* 靜態：`tles.txt`、`isls.txt`、`ground_stations.txt`、`gsl_interfaces_info.txt`。
* 每個時間步（例如每 100 ms 或 1 s）一份：
    * `fstate_<t>.txt`：每顆衛星（和地面站）往每個目的地的**下一跳**，也就是路由表。
    * `gsl_if_bandwidth_<t>.txt`：GSL 介面頻寬。

**ns-3 那一半怎麼用這些檔**
* ns-3 **自己也讀 `tles.txt`、自己跑 SGP4**，所以鏈路延遲是隨衛星移動**連續變化**的；只有路由表在兩個時間步之間是固定的。
* ns-3 **不跑路由演算法**，只是到時間就換上下一份 `fstate` 照表轉送 → 這就是 §6.1.1 說的「離線路由表」限制。
* 路由訊息（泛洪、SLS、CSIB）完全不模擬，表是「瞬間」發到每顆衛星。

**GitHub 裡沒有的（MCSR 的部分全部沒公開）**
* MCSR 路由模組、SRv6 / uSID 的 ns-3 擴充、baseline（OSPF、AODV、TPLB、CMCR）。Hypatia 只內建 SPF 類的演算法。
* 論文寫 ns-3.40，但 Hypatia 固定用 ns-3.31（版本對不上）。
* 所以我們的重現是在 satgenpy 裡自己加 `algorithm_mcsr.py`，輸出一樣格式的 `fstate` 給 ns-3。

**Fig. 8 的指標定義（論文 §VI-C 說 Fig. 8–9 是 MCSR 路由的路徑變化和 RTT 穩定性；指標的算法和 Hypatia 論文的分析相同）**
* **Path change（Fig. 8(a)）**：同一對地面站，每個時間步重算路由；新路徑和上一步不一樣（任何一顆衛星不同）就算 1 次。例：0–40 s 用路徑 A、40–90 s 用 B、90–200 s 用 C → 2 次。
* **Max / min hop（Fig. 8(b)(c)）**：同一對地面站在整個 200 s 裡，路徑跳數的最大值和最小值。(b) 畫 max/min（接近 1 = 路徑長度幾乎沒變），(c) 畫 max−min。
* 想說的事：路由一直在變（每 25–50 s 換一次），但路徑長度大多差不多 → 收斂速度很重要。

* RTT（傳播 / 傳輸 / 排隊延遲）的解釋和例子移到 §6.3.2。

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

* ⚠️ **沒交代的東西**：每個實驗有幾條 flow、哪些 GS 配對；CBR 流量怎麼分配；收斂時間實驗的故障模型（幾條鏈路、隨機還是指定、多久故障一次）；「iteration 次數」怎麼數（見 §6.3.1）；jitter 在模擬裡怎麼產生；各 baseline 怎麼實作。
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

### 6.3.1 Fig. 10 的「iteration」是什麼（2026-11-20）
* 指的是**計算量**：路由演算法算出一次路由要跑幾步迴圈。**不是**整個實驗中路由表更新了幾次（那是 3 分鐘週期更新或故障觸發），**也不是**時間（那是 Fig. 14 的收斂時間，ms）。
* ⚠️ 論文沒定義怎麼數。最合理的讀法：1 次 iteration = Dijkstra / wave-front 「確定一個節點」的一步。
    * **SPF**：整個星座跑一次 Dijkstra → 次數 ≈ 衛星總數 N。
    * **MCSR**：衛星只在自己的 SRD 裡跑（K×L 顆），DS 只在 SRD 圖上跑（r 個點）→ 次數 ≈ SRD 大小 + SRD 數量，小很多。

**例子 1：8×4 = 32 顆，切成 4 個 4×2 的 SRD（每區 8 顆）**
| | 要算的範圍 | iteration |
|---|---|---|
| SPF | 全部 32 顆 | **32** |
| MCSR 區內（Alg. 3） | 自己 SRD 的 8 顆 | 8 |
| MCSR 區間（Alg. 2，DS） | 4 個 SRD | 4 |
| MCSR 合計 | 別區不用算，照 CSIB 走到出口衛星 | **12** |

**例子 2：放大到 10,000 顆（100 × 100），SRD 10 × 10 → 100 個 SRD、每區 100 顆**
* SPF：**10,000** 次；MCSR：100（區內）+ 100（SRD 圖）= **200** 次。
* 星座越大差距越大 → 這就是 Fig. 10 的趨勢。

* ⚠️ 論文實際的差距小很多（W10000：MCSR ≈ 1,850 vs SPF ≈ 6,250，約 3.4 倍），所以作者的數法一定不一樣（可能把每個節點保留多條 dominant path 的額外工作、或兩層都算進去），論文沒說。玩具例子只用來解釋**趨勢**，不能拿來預測他們的數字，也不能和其他論文的 iteration 直接比。

### 6.3.2 RTT 是什麼：傳播延遲 vs 傳輸延遲（2026-11-20）
* **RTT（round-trip time，往返時間）**：封包 A → B 加上回覆 B → A 的總時間；路徑對稱時約等於單程延遲的 2 倍。Fig. 7、Fig. 11 量的就是它。
* RTT 由幾種延遲組成：
    * **傳播延遲（propagation）** = 距離 ÷ 光速。看「路有多長」。Fig. 7 的紅線（理論 RTT）只算這個；MCSR 的 **D** 也是它。
    * **傳輸延遲（transmission）** = 封包位元數 ÷ 鏈路頻寬。看「鏈路多快」，是把整個封包「推上」鏈路的時間。每一跳都要付一次（衛星要先收完整個封包才能轉送）。
    * **排隊延遲（queuing）**：在 buffer 裡等的時間，流量大才明顯。Fig. 7 藍色帶（模擬 RTT）比紅線多出來的部分和抖動（J）主要來自這裡。
* 比喻：車隊上高速公路。**傳輸** = 整個車隊通過收費站要多久；**傳播** = 開到下一個城市要多久。

**例子：台北 → 東京，經過兩顆衛星，一個 1,380 byte（11,040 bit）的封包**
| 鏈路 | 距離 | 頻寬 | 傳輸延遲 | 傳播延遲 |
|---|---|---|---|---|
| 台北 → Sat1（GSL） | 1,000 km | 100 Mbps | 0.11 ms | 3.3 ms |
| Sat1 → Sat2（ISL） | 2,000 km | 1 Gbps | 0.011 ms | 6.7 ms |
| Sat2 → 東京（GSL） | 1,000 km | 100 Mbps | 0.11 ms | 3.3 ms |
| **合計** | 4,000 km | | **≈ 0.23 ms** | **≈ 13.3 ms** |

* 單程 ≈ 13.5 ms（+ 排隊），**RTT ≈ 27 ms**。
* 改變什麼會影響哪一個：
    * 頻寬加倍 → 傳輸減半（≈ 0.12 ms），傳播不變。
    * 衛星移動、路徑變 8,000 km → 傳播加倍（≈ 26.7 ms），傳輸不變。
    * 改傳 10 MB 檔案 → 100 Mbps GSL 上傳輸 ≈ 0.8 s，反而比傳播大。
* **結論**：LEO 裡小封包的延遲幾乎全是傳播延遲，所以選路主要是選短的路（MCSR 的 D、LS 服務、Fig. 11）；傳輸延遲只有大量資料或慢鏈路才重要（對應吞吐，Fig. 12）。

### 6.3.3 為什麼 MCSR-LS 的 RTT 比 SPF 低？論文其實沒解釋（2026-11-20，重讀 PDF）
* **論文 §VI-C 4) 原文（Fig. 11）**：MCSR-LS 平均 RTT「below 100 ms」，比 AODV / TPLB / CMCR（「110∼130 ms」）低 15–20%；SPF 最高「close to 150 ms」，所以 MCSR-LS「roughly 33% faster」。
* **唯一給的理由**：「The MCSR-LS algorithm employs multi-attribute consistency to derive the dominant path set, offering an optimized routing solution for LS services.」→ 只是把方法名稱再說一次，**沒有說路為什麼比較短、延遲為什麼比較低**。
* **為什麼這說不通**：
    * 論文自己在 §I 定義 SPF 是找「a routing path with minimum propagation delay」。MCSR-LS 也是挑最小 D，**只看路徑長度的話最多跟 SPF 打平，不可能贏**。
    * 所以差距一定來自別的地方：**排隊延遲**（SPF 讓所有流擠在同一批最短鏈路上）、**路由表過時**（SPF 更新慢、故障後恢復慢，Fig. 14）、或 **SPF 的接入衛星選法**（最近衛星 vs 依目的地）。論文**一個都沒討論**。
    * 沒交代的設定：Fig. 11 有幾條 flow、負載多大；SPF 多久重算一次；SPF 用哪種接入規則；RTT 裡傳播和排隊各佔多少（見 §6.3.2）。
    * 唯一相關的機制在 §III-C：MCSR「monitors real-time traffic variations」，A 變低就重算路徑避免壅塞。但那是 **A（負載）**，LS 是依 **D** 選路，論文也沒把它連到 Fig. 11。
* **數字也對不上圖**：文字說 CMCR 110–130 ms、SPF 約 150 ms；圖上讀起來是 CMCR ≈ 82、SPF ≈ 132 ms（見 §6.3 表）→ 連宣稱的差距都誇大了。
* **我們的重現**：SPF 若用 Hypatia 內建「依目的地選接入衛星」的版本（約 64 ms）反而最快；「最近衛星」版 SPF 約 146 ms，比較接近論文的 SPF → 論文的 SPF 很可能是較弱的最近接入版本（見 §6.4）。
* **給老師的一句話**：「論文說 MCSR-LS 的 RTT 最低，但沒有給機制。SPF 本來就是最小傳播延遲的路，所以增益只可能來自排隊、路由新舊或接入選擇，而這些都沒有報告；我們用公平的 SPF 重現時，SPF 反而比較快。」

### 6.3.4 Fig. 12–14：論文怎麼解釋、解釋站不站得住（2026-11-23，重讀 PDF）
| 圖 | 量什麼 | 論文的解釋 | 我的判斷 |
|---|---|---|---|
| Fig. 12 吞吐（MCSR-TS，S1） | CBR 10→50 Mbps 時送達的總 Mbps | 「multi-attribute consistency」 | 機制合理但論文沒講清楚：TS 挑最大 A（最空的 buffer），流量避開擁塞鏈路、掉包少；SPF 讓所有流擠在同一批最短鏈路上。⚠️ 我們的重現裡 TS 100 s 換路 34 次（flapping），論文沒提。 |
| Fig. 13 遞送率（MCSR-HR，S1） | 15→50 Mbps 時封包送達的比例 | 「more resilient in handling high traffic loads」，沒有機制 | HR 的規則是「J < 15 ms 再挑最大 A」，增益應該來自 **max A**（和 TS 一樣），不是 jitter 篩選。貢獻裡的「99.8% 可用率」其實只是這條曲線 15 Mbps 那一點，沒有另外的可用率實驗。 |
| Fig. 14 收斂時間（4 個星座） | ISL 故障後路由重新穩定的時間 | SRD 切區：故障只在一個 SRD 或它的 DS 範圍內更新，不用全網泛洪 | **三張裡最有說服力**，和 §V 的四種故障範圍一致。⚠️ 但沒說斷幾條、斷哪裡、怎麼計時；Hypatia 本身不模擬路由訊息（§6.1.2），所以數字來自作者沒公開的模型。 |

* **整體**：圖支持 **MCSR ≫ SPF**；對 CMCR、TPLB 的差距只有 2–25%，文字一再誇大。三個解釋裡只有收斂時間（SRD 範圍）有清楚的機制。RTT 的部分見 §6.3.3。

### 6.4 我們在 Hypatia 上的重現結果（2026-11-17）⭐
**環境**：PC 上 WSL2 Ubuntu 20.04 + Hypatia（ns-3.31，論文是 ns-3.40）。Starlink S1（72 軌 × 22 顆、550 km、53°）、+Grid ISL、100 個人口最多城市、4,950 對地面站。路由在 satgenpy（Python）裡每秒算一次，跑 100 s；ns-3 只照表轉送封包。程式在 project files 的 `mcsr-replication/hypatia_mcsr/`。

**路徑層級比較（RTT = 路徑長 ÷ 光速 × 2，沒有排隊）**

| 跑法 | 平均 RTT | 路徑變化次數（中位數） | 對 SPF 的 RTT 比值（中位數 / p95） |
|---|---|---|---|
| SPF（Hypatia 內建） | 80.1 ms | 2 | – |
| MCSR-LS（論文 γ 接入規則） | 188.4 ms | 3 | 2.25 / 13.1 |
| MCSR-TS、MCSR-HR | 198.5 ms | **34** | 2.44 / 14.3 |
| MCSR-LS，放寬 SRD 最少跳數限制 | 188.4 ms | 3 | 完全一樣 |
| MCSR-LS，改成最近衛星接入 | 187.7 ms | 3 | 2.22 / 13.3 |

* Alg. 1 在真實 TLE 下選出 **K = 6、L = 6，共 48 個 SRD**（論文沒寫它用的 K、L）。

**ns-3 封包層級（我們版本的 Fig. 7(f)）**：Rio de Janeiro ↔ St Petersburg，每 10 ms 一個 ping，100 s，ISL 10 Mbit/s。

| 路由 | 平均 RTT | 最小 / 最大 | 回應 |
|---|---|---|---|
| SPF | 125.9 ms | 108.4 / 130.1 | 9990 / 10000 |
| MCSR-LS（source routing） | 155.3 ms | 130.1 / 160.8 | 9986 / 10000 |
| MCSR-TS（source routing） | 156.3 ms | 131.6 / 161.4 | 9986 / 10000 |

論文 Fig. 7(f) 的 MCSR 約 112–118 ms（理論）／120–135 ms（模擬），**比較像我們的 SPF，不像我們的 MCSR**。

**發現**
1. **SRD 本身不花代價**：同一對接入衛星之間，MCSR 的路徑和真正最短路一樣長（抽查 300 對，比值 1.000）。放寬 SRD 限制結果完全不變。
2. **差距幾乎全部來自「接入哪顆衛星」**：§II-E 的 γ 規則（和「最近衛星」）都**不看目的地**，每個城市固定接一顆。Walker-Delta 上同一個城市看得到往北飛和往南飛的兩群衛星；如果起點接到往北那群、終點接到往南那群，ISL 路徑要繞過約 36 個軌道面。例：Tokyo → Delhi 單程 48,500 km，換一顆接入衛星只要約 8,100 km。Hypatia 的 SPF 會依目的地挑接入衛星，所以是比看起來更強的 baseline。
   * 離線測試（合成 Starlink 格子）：讓來源城市**依目的地挑接入衛星**後，MCSR 對 Hypatia SPF 的中位數比值從 1.55 降到 **1.14**，而且 MCSR、CMCR、TPLB、ASER、SPF 彼此只差約 2%。
   * 推論：作者的實作很可能也是依目的地選接入衛星，雖然 §II-E 寫的是固定一顆。**可以拿去問指導教授／作者。**
3. **TS 會分散負載，但會一直換路（flapping）**：TS 讓最忙那條 ISL 的負載降約 21%，但 100 s 內換路 34 次（LS 只有 3 次），RTT 也多約 10 ms。原因是 A（可用 buffer）每秒都在變，路徑一直追著最不忙的鏈路跑。論文沒有討論這個震盪，和 [[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]] 關心的問題一樣。
4. **HR = TS**：沒有真實排隊時 J 很小（遠低於 15 ms），HR 的 jitter 條件永遠成立，退化成 TS。
5. **LS ≈ TS 在多數地面站對上**：往同一個目的地的最少跳數路徑，瓶頸 A 通常在共用的最後幾段，Pareto set 平均只有約 1 條路，多屬性很少真的改變選擇（離線：只有 0.2–1% 的衛星 LS/TS 選不同下一跳）。

**還沒重現的部分**：真正的 SRv6/uSID header（決定先不做）、DS/CSIB 的訊號交換（所以沒有收斂時間 T_Cov 和訊號開銷）、AODV、CMCR 的 CH 長距離 ISL。故障、極區預先關鏈路、3 分鐘週期更新和 CMCR/TPLB/ASER baseline 已經寫好並離線測過，還沒在 PC 上跑。

### 6.5 重現結果的細部分析（2026-11-17）
從 6.4 那幾次跑的原始輸出（WSL `~/mcsr_hypatia`，`ns3_runs/` 和 `gen_data/`）重新整理，沒有重跑模擬。下面全部是 4,950 對地面站、100 s、每秒一張路由表。

**(a) 比值分布：MCSR 不是「平均慢一點」，而是大多數地面站對都慢很多**

| 對 SPF 的 RTT 比值 | ≤ 1.05 | ≤ 1.2 | ≤ 1.5 | ≤ 2 | 2–5 | > 5 | > 10 |
|---|---|---|---|---|---|---|---|
| MCSR-LS | 0.5% | 4.1% | 18.1% | 42.0% | 39.3% | 18.6% | 7.8% |
| MCSR-TS | 0.1% | 2.1% | – | 36.0% | 43.3% | 20.8% | 8.7% |

* 多出來的 RTT：LS 中位數 +100 ms、p90 +195 ms、最多 +360 ms；TS 中位數 +111 ms。
* 平均 ISL 跳數：SPF 6.8 跳，LS 22.4 跳，TS 23.1 跳。**多出約 16 跳就是「繞到另一群衛星」的代價**（見 6.4 發現 2）。

**(b) 越近的城市越慘：比值隨距離下降**

| 城市間大圓距離 | 對數 | SPF 平均 RTT | LS 平均 RTT | LS/SPF 中位數（p90） |
|---|---|---|---|---|
| < 2,000 km | 588 | 13 ms | 150 ms | 11.6（23.6） |
| 2,000–5,000 km | 1,015 | 38 ms | 170 ms | 4.5（8.2） |
| 5,000–10,000 km | 1,415 | 79 ms | 199 ms | 2.5（3.9） |
| 10,000–15,000 km | 1,405 | 118 ms | 202 ms | 1.7（2.3） |
| 15,000–21,000 km | 527 | 137 ms | 205 ms | 1.5（1.9） |

* MCSR-LS 的 RTT 幾乎**不隨距離變**（150 → 205 ms），代表它的路徑長主要是「接入衛星的錯配」決定的固定成本，不是城市距離。
* 最差的例子都是很近的城市：Kuala Lumpur ↔ Singapore（316 km）SPF 7.6 ms、LS 290 ms；Chennai ↔ Hyderabad（517 km）8.6 → 286 ms；Karachi ↔ Ahmadabad（600 km）8.5 → 271 ms。兩個城市各自接到不同方向的衛星，封包要繞半個星座。
* 這也解釋為什麼論文 Fig. 11 的 MCSR 看起來不差：如果作者的流量偏長距離（像 Fig. 7(f) 的 Rio ↔ St Petersburg，約 11,000 km），比值本來就只有約 1.2–1.7；短距離的悲劇在平均 RTT 圖上看不出來。⚠️ 論文沒交代 Fig. 11 的地面站對怎麼選。
* Tokyo ↔ Delhi：SPF 75.4 ms、LS 173.8 ms、TS 188.0 ms（時間平均；6.4 的 48,500 km 是某一秒的單程路徑長）。

**(c) 換路次數的分布**

| 跑法 | p10 | 中位數 | p90 | 最多 |
|---|---|---|---|---|
| SPF | – | 2 | – | 8 |
| MCSR-LS | 2 | 3 | 5 | 53 |
| MCSR-TS | 16 | 34 | 57 | 89 |

* TS 有 10% 的地面站對在 100 s 內換路 57 次以上，等於**不到 2 秒換一次**；最多 89 次幾乎每秒都換。對 TCP 這是很糟的情況（亂序 + cwnd 和新路徑不合，見 StableRoute 筆記）。
* LS 少數地面站對也到 53 次：推測是 D 幾乎相同的兩條路在 tie-break 之間來回，⚠️ 還沒逐一查。

**(d) TS 和 LS 的關係（補充 6.4 發現 5）**
* 每一對的時間平均 RTT：**TS 從來沒有比 LS 短**（TS < LS 的比例 0%）；TS − LS 中位數 +6.5 ms、p90 +24 ms、最多 +73 ms；跳數平均多 0.8 跳。
* 只有 0.8% 的地面站對兩者差在 0.5 ms 以內。這和 6.4 發現 5「每一刻 LS/TS 只有 0.2–1% 的衛星選不同下一跳」不衝突：每一刻差別很小，但 TS 一直在換，100 s 累積下來幾乎每對都至少有幾秒走了比較長的路。
* 換句話說，TS 用約 6.5 ms（中位數）的延遲換到最忙 ISL 負載降約 21%（6.4 發現 3）；這個 trade-off 本身合理，**問題是震盪**，不是代價。

**(e) ns-3 封包層級細節（Rio de Janeiro ↔ St Petersburg）**

| 路由 | 一開始 RTT | 結束時 RTT | 每秒最低 RTT 跳動 > 0.5 ms 的時刻 | 標準差 |
|---|---|---|---|---|
| SPF | 128.1 ms | 108.4 ms | t = 83 s（+1.8 ms）、88 s（**−21.4 ms**） | 6.1 ms |
| MCSR-LS | 147.1 ms | 143.1 ms | 3 s（+13.2）、71–72 s（−6.6 兩次）、85 s（−17.5）、89 s（+13.2） | 7.9 ms |
| MCSR-TS | 150.6 ms | 144.3 ms | 1 s、3 s、71–72 s、74 s、85 s、89 s（和 LS 幾乎同時，外加幾次小跳） | 7.7 ms |

* RTT 的每一次跳動都是**換路**，不是排隊：同一秒內 RTT 比該秒最低值平均只多 0.2–0.3 ms（ping 流量很小，10 Mbit/s ISL 沒有塞）。
* SPF 在 88 s 換到一條短 21 ms 的路；MCSR 在 85 s 短了 17 ms，但 89 s 又長回 13 ms，**換路後變差**。這是因為 MCSR 的接入衛星不看目的地，接入換手時不一定換到比較好的方向。
* 「回應 9986 / 10000」不是掉包：沒回來的 14 個（SPF 是 10 個）全部是最後 0.1–0.14 s 送出、模擬結束前來不及回來的 ping。MCSR 少 4 個只是因為 RTT 比較長。**這段 100 s 內三種路由都是 0 掉包**（沒有注入故障）。
* 論文 Fig. 7(f) 的 MCSR 約 112–118 ms，比我們的 SPF（108–130 ms）還接近；我們的 MCSR 是 130–161 ms。和 (b) 一起看，同一對城市差 25–30 ms 也來自接入衛星。

**(f) 這些數字對研究的意義**
1. 如果要拿 MCSR 當 baseline，**一定要先決定接入規則**：照 §II-E 字面（固定一顆）會讓 MCSR 比 SPF 差 2–12 倍，任何新方法都能輕鬆贏，結論沒意義；改成依目的地選接入衛星才公平（離線估計差距縮到約 14%）。
2. 短距離的地面站對最能暴露接入問題，之後畫圖建議**依距離分組**，不要只報全體平均。
3. 換路次數要報分布（p90、max），只報中位數會看不到 TS 的震盪。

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

## 10. Improvement（改進方向，2026-12-04）
這一節把讀論文、重現模擬、和相關論文比較時發現的問題整理在一起。每一項都寫「問題 → 為什麼重要 → 可以怎麼改 → 怎麼驗證」。來源標籤：**［論文］** 是論文寫的，或直接從論文看得出來；**［重現］** 是我們在 Hypatia 上量到的；**［推論］** 是我的判斷，還沒驗證。

### 10.1 總表
| # | 問題 | 來源 | 改進方向 |
|---|---|---|---|
| 1 | DS 負載集中、單點 | 論文＋推論 | 分散 DS 的工作、依負載選 DS |
| 2 | (A, J) 過時 | 論文＋重現 | 分開兩種時間尺度、本地即時重選、換路門檻、預測 |
| 3 | 和 ASER 的差別沒交代清楚 | 論文＋重現 | 同一套路由只換切區方法，做消融 |
| 4 | 接入衛星不看目的地 | 重現 | 依目的地或飛行方向選接入衛星 |
| 5 | 備用路常常不存在 | 重現 | 保留不共用鏈路的備用路，或用 ε-支配 |
| 6 | 多屬性的好處要壅塞才看得到 | 重現 | 報告鏈路使用率，用真實流量矩陣測 |
| 7 | 故障偵測、收斂時間沒定義 | 論文 | 定義 SLS 間隔，真的模擬控制訊息 |
| 8 | 切區公式和固定格子 | 論文＋推論 | 修正式 2；依流量、隨時間調整切區 |
| 9 | Baseline 不完整 | 論文 | 加 OPSPF、調好的 OSPF、只泛洪 n 跳 |
| 10 | 其他小問題 | 論文＋重現 | 見 10.11 |

### 10.2 DS 負載集中（單點問題）
* **問題［論文］**：每個 SRD 的區間 ISL 資訊彙整、區間路徑計算和下發，全部由一顆 DS 做。DS 壞了才換備援 DS。論文沒報告 DS 平常的計算量和訊息量；DS 一開始選 SRD 的右上角，之後說要依區間 ISL 的 (D, A, J) 選「最佳」DS，但沒說怎麼算。
* **為什麼重要［推論］**：DS 同時是計算瓶頸和流量熱點（所有邊界衛星都要把資訊送給它），而它自己也要轉送使用者流量。星座和 SRD 越大，DS 的負擔越重；DS 壞掉時，整區的區間路由都要等新的 DS。
* **可以怎麼改**：
    1. 讓多顆邊界衛星分擔：依目的 SRD 分工，例如把目的 SRD 編號 hash 到不同的邊界衛星。
    2. 依負載輪替 DS：把 DS 的 A（buffer）或計算負載放進選 DS 的條件，定期輪換；換 DS 要加遲滯，避免 DS 一直換來換去。
    3. 預先指定熱備援，換 DS 時不用重新收集資訊。
* **怎麼驗證**：量 DS 收送的訊息數、計算時間、DS 所在鏈路的 A；比較 DS 故障時的收斂時間。

### 10.3 (A, J) 過時
* **問題［論文］**：A 和 J 是每秒都在變的本地量，但區間路徑由 DS 彙整後，每 3 分鐘才全網同步更新一次。論文沒說區間路徑的更新頻率和 A 的變化速度怎麼配合。dominant set 是最多 3 分鐘前算的，當下最好的路可能根本不在集合裡［推論］。
* **我們看到的［重現］**：Hypatia 上 MCSR-TS 每 100 s 換路 34 次（SPF 3 次），最忙鏈路的負載少約 21%。這比較像一窩蜂（herding）：大家都換到最空的路，那條變擠，再換回來。資訊過時會讓它更嚴重，但我們還沒證明過時就是原因。另外同步模擬量到的 J 都小於 0.01 ms，遠低於 HR 的 15 ms 門檻，所以 HR 和 TS 挑的路一樣。
* **可以怎麼改**：
    1. 分開兩種時間尺度：DS 每 3 分鐘下發「候選路集合」，只用 D 和拓樸來建（變化慢），並刻意保留不共用鏈路的幾條候選；每顆衛星用本地即時的 A、J 從集合裡挑。我們的同步模擬就是這樣挑的。
    2. 換路加門檻和遲滯：新路要比現在的好超過某個比例才換，換了之後一段時間內不換回來（[[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]] 的想法）。
    3. 防一窩蜂：同一個目的地的流依 A 的比例分散到 dominant set 裡的幾條路，不要全部擠去 A 最大的那條；已經在跑的流固定走原本的路，新流才用新的選擇。
    4. 讓 A 更新、更穩：A 用指數平滑（EWMA）去掉瞬間波動；或參考 DLBR 的時空流量預測，用預測值取代 3 分鐘前的量測值；也可以讓封包沿路帶回鏈路狀態（in-band telemetry）。
    5. J 裡面由衛星移動造成的部分是可預期的，可以直接從 TLE 算，不用等量測［推論］。
* **怎麼驗證**：每條流的換路次數、TCP 亂序、吞吐量；和「A 每秒都是最新」的理想情況比，看過時造成多少損失。

### 10.4 和 ASER 的比較（MCSR 的定位）
* **相同［論文］**：[[ASER_Scalable_Distributed_Routing_Protocol_for_LEO_Satellite_Networks]] 的 l × m area 和 MCSR 的 K × L SRD 幾乎一樣：都是固定、跟著衛星動、用來限制泛洪範圍的小區。MCSR 的「OSPF」baseline 引的也是 ASER [22]。
* **不同**：ASER 用 m > W（W = 一條軌道上同時落在跨軌鏈路關閉區的衛星數）保證相鄰區永遠連通；MCSR 用 T_Cov 選大小，再加上 DS 和多屬性選路。ASER 是為極軌 Walker-Star 設計的，MCSR 用 Walker-Delta；論文沒說 m > W 怎麼套用，也沒說 ASER baseline 怎麼實作。
* **MCSR 拿掉了 m > W 這個條件［論文＋重現］**：MCSR 的 SRD 每條軌道取 L 顆，對應 ASER 的 m。用 Alg. 1 選出的 L 和我們估的 W 比（W 是假設跨軌鏈路在 |緯度| ≥ 傾角 − 3° 時關掉算的）：

| 星座 | MCSR 的 (K, L) | W | L > W？ |
|---|---|---|---|
| S1 | (4, 9) | 6 | ✓ |
| W3024 | (6, 10) | 8 | ✓ |
| W5040 | (7, 11) | 8 | ✓ |
| W10000 | (8, 12) | 14 | ✗ |

* W10000 上 L < W，最壞情況下兩個跨軌相鄰的 SRD 之間的跨軌鏈路可能同時全關，區間鄰接會斷，要靠繞路。
* **iteration［重現］**：S1 上 MCSR 542 次、ASER 555 次，幾乎一樣；W10000 上 MCSR 1,496 次，ASER 照它自己模擬用的 6 區是 3,358 次；但如果直接拿 MCSR 的 SRD 當 ASER 的區，只要 206 次。也就是說，MCSR 在 Fig. 10 的優勢主要來自「區切多大」，不是多屬性選路（用我們的數法；論文沒寫怎麼數）。
* **可以怎麼改**：Alg. 1 改成「在 L > W 的條件下讓 T_Cov 最小」；並做消融，同一套路由只換切區規則（Alg. 1、ASER 的 m > W、√N 規則），分別量 T_Cov、iteration、收斂時間和路徑變長多少，才知道 MCSR 的增益有多少來自切區、多少來自多屬性。

### 10.5 接入衛星不看目的地（§II-E 的 γ 規則）
* **［重現］**：照字面，每個城市固定接一顆衛星，不管目的地在哪。Hypatia 上 MCSR 的 RTT 中位數是 SPF 的 2.2 倍（188.4 vs 80.1 ms）；東京到德里繞了 48,500 km，換一顆接入衛星只要 8,100 km。Fig. 7 重跑時，照論文規則慢 9–120 ms；依目的地選時，4 對城市裡有 3 對和 SPF 走一模一樣的路。
* **可以怎麼改**：依目的地或飛行方向（升軌／降軌）選接入衛星。離線測試把和 SPF 的比值從 2.2 降到 1.14。這是碩論文件的方向 A。

### 10.6 備用路常常不存在
* **［論文］**：故障時直接拿 dominant set 裡的另一條路，不用重算。
* **［重現］**：往同一個目的地的最少跳數路徑，瓶頸 A 常常在共用的最後幾段，所以 Pareto set 平均只有約 1 條路，常常沒有備用路。
* **可以怎麼改**：另外保留一條和主路不共用鏈路的備用路，或用 ε-支配（只差一點點的路也保留）讓集合大一點。驗證時量「故障時有現成備用路的比例」。

### 10.7 多屬性的好處要壅塞才看得到
* **［重現，2026-12-04］**：照論文的鏈路設定（ISL 1 Gbps、GSL 100 Mbps、buffer 500 個封包），20 條 50 Mbps 的流塞不滿任何一條 ISL：最忙 ISL 的 A ≥ 0.998、沒有掉包、送達率 99.5% 以上，所以 LS、TS、HR 挑一樣的路。論文 Fig. 12 裡 SPF 約 535、MCSR-TS 約 920 Mbps 的差距，用論文寫的參數做不出來。
* **［推論］**：作者應該有沒交代的設定，例如流更多或更集中，或鏈路其實更慢。
* **可以怎麼改**：報告鏈路使用率和流量矩陣；用依人口分布的流量矩陣和熱點情境來評估，並畫出「負載多高時 MCSR 才開始贏」。結果報告分布（不只平均），並依城市對的距離分組。

### 10.8 故障偵測和收斂時間沒定義
* **［論文］**：SLS 多久送一次沒寫，所以「連續 3 次收不到」是多少毫秒不知道；Fig. 14 斷幾條、斷哪裡、怎麼計時也沒寫。Hypatia 本身不模擬路由訊息，所以收斂時間一定來自作者沒公開的模型。
* **可以怎麼改**：明確定義 SLS 間隔並掃描；在封包層級真的模擬 SLS 和 DS 的訊息，把收斂時間拆成偵測、通知、計算、下發四段。

### 10.9 切區公式和固定格子
* **［推論］**：式 2 看起來把 T_x、T_y 寫反了，照物理意義改過來，最佳解變成 K ≈ √軌道數、L ≈ √每軌衛星數。T_Cov 是公式算的，不是量的。論文沒報告選到的 K、L；我們用 Alg. 1 算出 S1 是 (4, 9)，共 54 區。
* **［重現］**：限制路徑走在 SRD 裡只讓路徑長 0–1.5%，切區本身代價很小。
* **可以怎麼改**：修正式 2 並用模擬量 T_Cov；改成依流量、不均勻、隨時間調整的切區（碩論文件的方向 D）。

### 10.10 Baseline 不完整
* **［論文］**：SPF 的接入規則沒寫（我們的重現看起來像最近衛星版，數字和論文比較接近）；「OSPF」其實是 ASER；沒有和 OPSPF、加了 ECMP 的 OSPF（[[OSPF_in_Low_Earth_Orbit_Stability_overhead_and_routing_dynamics]] 在 288 顆上 30–60 ms 就恢復）、只泛洪 n 跳的方法（[[A_Distributed_Survivable_Routing_Algorithm_for_Mega-Constellations_With_Inclined_Orbits]]、[[A_Disruption_Tolerant_Distributed_Routing_Algorithm_in_LEO_Satellite_Networks]]）比。
* **可以怎麼改**：把這幾個加進比較；SPF 同時報告「最近衛星」和「依目的地」兩種接入。

### 10.11 其他小問題
* **L_MAX（式 6）是平面近似**：S1 算出 1,301 km，但考慮地球曲率後，25° 仰角對應約 1,123 km；1,301 km 實際對應約 20° 仰角，所以會多放進仰角 20–25° 的衛星。Hypatia 自己的 Starlink 設定是約 1,090 km。
* **Jitter 的定義**：照字面是「相鄰兩個封包的到達時間差」，會把發送間隔也算進去；比較合理的是「相鄰兩個封包的延遲差」（我的解讀）。
* **HR 的 15 ms 門檻**：引的是 TCP 壅塞控制的研究，不是可靠度標準；而且 J 實際上遠小於 15 ms（見 10.3），這個門檻幾乎不起作用。
* **K1 的 φ_min = 45°**：用這個值時 St Petersburg 完全沒有衛星覆蓋，可能是論文寫錯（Hypatia 的 Kuiper 用 30°）。
* **沒處理的情況**：多顆衛星同時故障、多層 shell、Walker-Delta 的 seam。
---
*筆記建立：2026-11-03，依上傳 PDF（17 頁）逐段閱讀，所有圖表都看過。標 ⚠️ 的是我無法從論文驗證或我自己的觀察；§6.3 右欄是目測讀圖。Toy 腳本與圖：`notes/routing/mcsr_example/`（mcsr_toy.py、mcsr_toy.png、mcsr_toy_output.txt）。*
