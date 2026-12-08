---
title: "SkyOctopus: Enabling Low-Latency Mobile Satellite Network through Multiple Anchors"
authors: [Shaojie Su, Jiasheng Wu, Zijie Ying, Zhiyuan Zhao, Xiangyu Jia, Wenjun Zhu, Yue Gao]
venue: "IEEE INFOCOM 2025"
doi: 10.1109/INFOCOM55648.2025.11044594
affiliation: "Institute of Space Internet / School of Computer Science, Fudan University"
tags: [LEO, 5G-NTN, mobile-satellite-network, UPF, I-UPF, anchor-point, PDU-session, gateway-selection, egress-selection, k-median, Open5GS, UERANSIM, Starlink, Kuiper, OneWeb]
---

## Citation
S. Su, J. Wu, Z. Ying, Z. Zhao, X. Jia, W. Zhu, Y. Gao, "SkyOctopus: Enabling Low-Latency Mobile Satellite Network through Multiple Anchors," in *Proc. IEEE INFOCOM 2025*. DOI: 10.1109/INFOCOM55648.2025.11044594（復旦大學；通訊作者 Wenjun Zhu）

## 一句話總結
* **問題**：5G NTN（手機直連衛星）現在的做法是「基地台搬上衛星、核心網留在地面」，所以每個 **PDU session 只有一個固定的地面錨點（anchor，也就是 UPF）**。不管你要連哪台伺服器，流量都得先繞到那個錨點再出去 → **繞路（circuitous routing）**。
* **直覺解法不行**：把錨點（完整 UPF）放到衛星上？衛星每 **2–5 分鐘**換一次，錨點一換 PDU session 就得重建、IP 會變，連線直接斷。
* **SkyOctopus 的做法**：錨點**留在地面、但有很多個**（例如 20 個 ground station 各放一個 UPF）；在衛星上放一個只做「分流」的 **Satellite UPF（S-UPF，一種 I-UPF）**，依**目的 IP** 把封包送往**最適合的那個地面錨點**。S-UPF 不是錨點，所以衛星換手時只要換 S-UPF，session 不用重建。
* **三個設計**：(1) 新的 PDU session 建立流程，**同時（平行）**跟所有錨點建連線，時間不隨錨點數線性成長；(2) **錨點選擇**＝先用 IP 地理位置挑「離伺服器最近」的錨點，再用「星曆算衛星段延遲＋ICMP 量地面段延遲」持續更新；(3) **錨點佈署**＝在 n 個地面站中挑 h 個放錨點，證明 NP-hard，用 greedy 逐一刪除。
* **結果**（Open5GS + UERANSIM 原型，Starlink/Kuiper/OneWeb 星曆驅動）：Starlink 平均端到端延遲 **70.5 ms**（Standard 187.7、Standard-GS 120.8、Standard-SAT 104.5 ms）；20 個錨點時 session 建立 **713 ms vs 4.5 s**；greedy 佈署比 K-means 低約 8%、比 random 低約 17%。

**English:** Today's 5G NTN keeps one ground anchor (UPF) per PDU session, so traffic detours through that anchor regardless of destination. SkyOctopus keeps many anchors on the ground and puts a traffic classifier (S-UPF, a kind of I-UPF) on the access satellite that sends each destination IP to the best anchor. Anchor choice starts from IP geolocation and is refined by ephemeris-computed in-constellation delay plus ICMP-measured anchor-to-server delay. A parallel session setup keeps setup time flat in the number of anchors, and a greedy drop algorithm places h anchors among n ground stations (claimed NP-hard, k-median-like).

## 0. 背景知識
### 這篇用到的 5G 名詞
| 名詞 | 白話 |
|---|---|
| **PDU session** | 手機到某個 data network（如 Internet）的一條邏輯通道：UE → 基地台（gNB）→ UPF → Internet |
| **UPF**（User Plane Function） | 核心網裡唯一「真的經手使用者封包」的元件；管理 session context、固定流量路徑，所以叫這個 session 的 **anchor point（錨點，3GPP 叫 PSA）**。使用者的 IP 是錨點給的，錨點換 = IP 換 |
| **I-UPF**（Intermediate UPF） | 夾在基地台和多個 UPF 之間、**不當錨點**的 UPF，只負責依規則分流。地面上用在 MEC、私網／公網分流 |
| **PDR / FAR / BAR / QER / URR** | UPF 的規則表：PDR（Packet Detection Rule，比對封包，有優先序）→ 對到的 PDR 指向 FAR（轉送到哪）、BAR（緩衝）、QER（QoS）、URR（計量）。**S-UPF 的分流就是一堆「目的 IP 前綴 → 某錨點」的 PDR** |
| **PFCP** | SMF 設定 UPF 規則用的控制協定（N4 介面）|
| **GTP-U / TEID** | 使用者封包在基地台、UPF 之間走的隧道；TEID 是隧道 ID |
| **SMF / AMF / PCF / UDM** | 控制面：SMF 管 session、AMF 管接入與行動性、PCF 給 policy、UDM 存訂閱資料 |
| **Transparent（bent-pipe）vs Regenerative** | 透明模式：衛星只轉發，基地台在地面。再生模式：基地台在衛星上，可走 ISL。本文假設 **regenerative＋ISL** |
| **Open5GS / UERANSIM** | 開源 5G 核心網／開源 UE＋gNB 模擬器 |

### 為什麼單錨點會繞路（§II-B，Fig. 2，Table I）
* Fig. 2：UE U 的錨點在 F。要去伺服器 S，路徑是 U–A–B–C–D–F–S（先在星座裡飛到 F 下地，再走地面網路到 S）；更好的是 U–A–B–E–S（在靠近 S 的 E 下地）。
* Table I（Starlink，使用者在大西洋 42.2°N, 60.0°W，連巴黎伺服器）：

| 錨點地面站 | User→GS | GS→Server | 總計 | 節省 |
|---|---|---|---|---|
| Ashburn（離使用者最近）| 4.8 ms | 42.5 ms | 50.3 ms | – |
| London（離伺服器最近）| 22.8 ms | 4 ms | 26.8 ms | 44% |

* 重點：**衛星網路裡多飛一段，常常比在地面網路裡跑同樣距離快**（作者引用 Mohan WWW 2024 的 Starlink 量測當依據）。所以「在離目的地近的地方下地」通常比較好。

### 為什麼不能直接把錨點放衛星上（§II-C）
* 每顆衛星放完整 UPF，使用者用頭頂那顆當錨點 → 沒有繞路。
* 但衛星或使用者一動、基地台換手，錨點也跟著換 → **PDU session 要釋放再重建**：除了換手中斷，還多幾百 ms 中斷，而且 **IP 可能被重新分配**，TCP 之類的連線會斷。
* 作者引用自家 INFOCOM 2024 [14]（Accelerating Handover in Mobile Satellite Network）：錨點重選約每 **2–5 分鐘**一次（PDF 文字抽出是「25 minutes」，從排版看應是 2–5，推測）。
* 這就是 baseline **Standard-SAT** 的概念（受 SKYCASTLE, INFOCOM 2024 [26] 啟發：錨點分群放在衛星上）。

## 1. Problem
* **Problem**（§I、§II、§III）：
    * 行動衛星網路沿用地面 5G 的**單錨點 PDU session**，使用者目的地遍佈全球，固定錨點常不在「基地台→目的伺服器」的最快路徑上 → 端到端延遲高。
    * 錨點放衛星則有頻繁重選、session 重建、IP 變更的問題。
* **Target**：在**不改變錨點在地面**（避免衛星移動造成錨點重選）的前提下，讓一個 session 有**多個全球分布的錨點**，並為每個目的 IP 選出端到端延遲最低的那個。
* **兩個挑戰**（§III）：
    1. **錨點選擇（anchor selection）**：目的地多樣、衛星在動，怎麼為每個目的挑對錨點。
    2. **錨點佈署（anchor distribution）**：UPF 有成本，只能放 h 個，放哪裡。
* **正式 formulation**：只有錨點佈署有（§IV-C，式 1–8）；錨點選擇是規則式，沒有最佳化模型。

## 2. Solution 概觀（§III，Fig. 3）
* 星座：每顆衛星 4 條 ISL（同軌前後、鄰軌左右），作者假設 **ISL 拓樸穩定**（+Grid）。
* 每顆衛星上：**gNB ＋ S-UPF**（同一顆衛星）。
* 地面：多個 ground station 各放一個 **UPF 當錨點**（實驗 40 選 20）；核心網控制面（SMF 等）在地面（Fig. 3 畫在 Tokyo）。
* 資料面：UE → 衛星上的 gNB → **S-UPF 依目的 IP 查 PDR** → 經 ISL 飛到選定錨點的衛星 → 下地到該錨點 UPF → Internet → Server。回程流量由各錨點送回 S-UPF 聚合後給 gNB。
* S-UPF 換手：衛星移動時，核心網把**新的 S-UPF 換進現有 session**（類似基地台換手），gNB 與錨點的 session context 保留 → **不重建 session、IP 不變**。

## 3. 方法細節
### 3.1 新的 PDU session 建立流程（§IV-A，Fig. 4）
| 步驟 | 內容 | 與標準流程差異 |
|---|---|---|
| 0 | gNB 先和**同顆衛星**上的 S-UPF 建 GTP-U 連線（斷線時連附近的 S-UPF）；S-UPF 定期向核心網回報接了哪些 gNB，並取得這些 gNB 的 PDR | **新增** |
| 1–3 | UE 送 PDU Session Establishment Request → SMF 認證、向 UDM 取訂閱、向 PCF 取 policy | 相同 |
| 4 | SMF 依 policy 指定一個錨點**負責配 IP**；但 **PFCP Session Establishment 送給所有錨點**，每個錨點回傳給 S-UPF 用的 TEID，負責配 IP 的那個另外回 UE 的 IP | **修改**（一對多、平行）|
| 5.a | SMF 經 AMF 向 gNB 要無線資源（5.a.1），gNB 配資源並告訴 UE 它的 IP（5.a.2），回覆 SMF（5.a.3）| 相同 |
| 5.b | SMF **同時**送 PFCP Session Modification 給 S-UPF（5.b.1），S-UPF 設好 TEID 和 PDR 後回覆自己的 IP 與 TEID 列表（5.b.2）| **新增**，和 5.a 平行 |
| 6 | SMF 核對 TEID，並更新各錨點的 PDR，讓下行流量送到 S-UPF 而不是 gNB | **修改** |

* 為什麼快：(1) 不用「先建好 session 再一個一個插入錨點」（地面 I-UPF 的 insertion-based 流程，時間隨錨點數線性成長）；(2) 錨點們是平行處理，總時間 ≈ 最慢的那一個；(3) S-UPF 和 gNB 在同一顆衛星，到核心網的時間幾乎一樣，5.b 不額外加時間。
* 作者主張 S-UPF 是核心網管的一種 UPF，**不增加控制面負擔**（論文沒有量控制面訊令量，這句是主張）。

### 3.2 錨點選擇（§IV-B，Fig. 5）⭐
**(1) Location-based 初始選擇**
* 為每對（使用者, 目的 IP）手動設 PDR 不可能（IPv4 就約 10^19 對）。
* 規則：**選離目的伺服器最近的錨點**。理由：衛星網路 hop 少、延遲穩，在衛星裡多飛比在地面網路裡跑划算。
* 做法：用 IP 地理位置資料庫（GeoIP / MaxMind）把全球 IP 依「離哪個錨點最近」分組；每組產生一份目的 IP 前綴的 PDR 清單，**合併子網**減少 PDR 數量；當作初始 PDR 預先裝在 S-UPF。

**(2) Path update**
* 為什麼需要：IP 定位會錯（動態 IP、proxy）；離伺服器最近的錨點不一定端到端最快。
* 端到端延遲拆兩段：
    * **網內（intra-network）**：S-UPF → 錨點，主要是 ISL 和星地傳播延遲 → **用星曆（ephemeris）算**。
    * **網外（inter-network）**：錨點 → 伺服器，地面 Internet 難預測 → **錨點發 ICMP 實測**。
* 核心網把兩段加起來，算出每個錨點的總延遲，選最小者，通知 S-UPF。

**(3) 運作順序（Fig. 5）**
1. 某使用者的某目的 IP **第一次出現**，對到初始 PDR → 先照 location-based 結果送到「舊路徑」錨點。
2. 同時觸發 path update：S-UPF 把目的 IP 報給核心網 → 核心網叫所有錨點 ICMP 探測該 IP → 結合星曆計算結果 → 為 S-UPF **新增一條更高優先序的 PDR**（指向最佳錨點）。
3. 之後持續監測；若別的錨點變更好，就**修改**（而非新增）那條 PDR。

* 論文**沒有說**：監測／探測的頻率、切換門檻（hysteresis）、ISL 段延遲是用哪種路由（推測是最短路）、PDR 數量上限、ICMP 被擋時怎麼辦。

### 3.3 錨點佈署：h-anchor distribution（§IV-C，式 1–8，Alg. 1）
* 符號：衛星集合 Sat（m 顆）、地面站集合 G（n 個）、錨點集合 AP ⊂ G（|AP| = h）、使用者 U（p 個）、伺服器 S（q 個）、p(u, s) = 使用者 u 使用服務 s 的機率。以錨點為界，延遲拆成 L_in(u, ap, Sat) ＋ L_out(ap, s)。
* 目標（式 1）：

  min_{AP} Σ_u Σ_s p(u, s) · min_{ap ∈ AP} [ L_in(u, ap, Sat) ＋ L_out(ap, s) ]

* ILP 形式（式 5–8）：x_{i,j,k} = 1 表示 (u_j, s_k) 用 g_i 當錨點；y_i = 1 表示 g_i 有放錨點。PL_{g,u,s} = p(u,s)(L_in + L_out)。
    * min Σ x·PL；s.t. x_{i,j,k} ≤ y_i（有放才能用）、Σ_i x_{i,j,k} = 1（每對恰選一個）、Σ y_i = h。
* **Theorem 1**：NP-hard。把每個（使用者, 伺服器）對當成一個「客戶」o_t，距離 d(g_i, o_t) = PL，問題就是**非度量空間的 k-median**。
* **Alg. 1（greedy 逐一刪除）**：G_c = G；當 |G_c| > h：找出「刪掉後 Cost 最小」的 g_m，刪掉；剩 h 個就是答案。複雜度推測約 O((n−h)·n·p·q·n)（論文沒寫），也**沒有近似比保證**。

## 4. Evaluation（§V）
### 4.1 設定
| 項目 | 設定 |
|---|---|
| 星座 | Starlink 1,584 顆／72 軌；Kuiper 1,296 顆／36 軌；OneWeb 636 顆／12 軌（FCC 申請資料）；用 **skyfield** 跑軌道 |
| 原型 | 改過的 **Open5GS**（S-UPF＋新 session 流程）＋ **UERANSIM**（UE、gNB）；一台筆電（2.7 GHz、24 GB RAM）|
| 地面站 | **AWS 29 個 availability zone 的 40 台伺服器**當 ground station，選 **h = 20** 個放錨點 |
| 使用者 | **100 個**在**大西洋**不同位置移動的使用者 |
| 目的地 | 全球前 50 大網站中隨機挑 **25 個**伺服器 |
| 比較方案 | **Standard**：標準 5G NTN，依註冊區域指定唯一錨點，整個 session 不變。**Standard-GS**：指定離使用者最近的地面站當錨點。**Standard-SAT**：錨點分群放在衛星上，用接入衛星所屬群的錨點（受 SKYCASTLE 啟發）|
| 佈署比較 | **K-means**（地面站分群取中心）、**Random** |

* 論文**沒說**：L_out（錨點→伺服器的地面延遲）在模擬裡怎麼得到（真的 ICMP？模型？）、p(u, s) 怎麼設、實驗跑多久、ISL 段用什麼路由。

### 4.2 結果
**端到端延遲（Fig. 6，CDF）**
| Starlink（文字給的數字）| 平均 | 最大 |
|---|---|---|
| **SkyOctopus** | **70.5 ms** | **163.8 ms** |
| Standard | 187.7 ms | 396.6 ms |
| Standard-GS | 120.8 ms | 327.9 ms |
| Standard-SAT | 104.5 ms | （未給）|

* 依上表自己算：SkyOctopus 比 Standard 低 62%、比 Standard-GS 低 42%、比 Standard-SAT 低 33%。最大延遲比 Standard 少 59%、比 Standard-GS 少 50%（論文數字）。
* Kuiper、OneWeb 只有 CDF 圖（Fig. 6b、6c），SkyOctopus 都最好；三個星座的延遲差約 6%。作者解釋 OneWeb 雖然最高，但拓樸規則、星內延遲較低，所以最好。
* **文中「平均降低 53%」vs 摘要「最多降低 53%」說法不一致**；Starlink 三個 baseline 的平均降幅我們算約 46%，Kuiper／OneWeb 沒有文字數字無法核對。

**錨點選擇（Fig. 7，只有一個使用者、Starlink、25 個伺服器）**
* 初始（location-based）錨點和第一次 path update 後的錨點 **68% 一致**。
* 剩下 32%（約 8 個伺服器）path update 換了錨點，延遲**平均降 21%、最多降 42%**。
* 不一致的三個原因：(1) 離伺服器最近 ≠ 端到端最快（網內延遲可能遠大於網外）；(2) IP 定位不準；(3) 路徑狀況變化（衛星移動、壅塞、故障）。

**PDU session 建立時間（Fig. 8，錨點數 5/10/15/20）**
* Proposed 幾乎不隨錨點數變（最大變化約 13%），Standard（insertion-based）幾乎線性成長。
* Starlink、20 個錨點：**713 ms vs 4.5 s**；論文說三個星座平均節省 **86%**（713/4500 單看 Starlink 約 84%）。
* 圖上：Proposed 約 0.6–0.8 s；Standard 5 錨點約 1.2–1.5 s，20 錨點約 4.0–4.8 s（讀圖值）。

**錨點佈署（Fig. 9，平均網路延遲）**
| 星座 | Proposed（greedy）| K-means | Random |
|---|---|---|---|
| Starlink | 67 ms | 73 ms | 79 ms |
| Kuiper | 64 ms | 70 ms | 80 ms |
| OneWeb | 62 ms | 67 ms | 75 ms |
* 平均比 K-means 低 **8.3%**、比 Random 低 **17.2%**。原因：greedy 直接最佳化目標函數；K-means 只追求地理上平均，但服務分布不平均、距離與延遲非線性。

## 5. 值得讀的段落
* §II-B + Table I：用一個具體例子講清楚「在哪裡下地」對延遲的影響。
* §IV-B 2) Path update：網內用預測（星曆）、網外用量測（ICMP）的分工。
* §V-B Anchor Point Selection 的三個不一致原因。

## 6. 和專案裡其他 routing 筆記的關係
### MCSR／CMCR
* [[Multi-Attribute_Consistency_Segment_Resilient_Routing_for_LEO_Satellite_Mega_Constellations]] 和 [[Clustered_Multi-Criteria_Routing_Algorithm_for_Mega_Low_Earth_Orbit_Satellite_Constellations]] 處理的是**星座內（ISL 段）怎麼走**；接入和出口地面站基本上是「最近的」。SkyOctopus 剛好相反：**ISL 段當作已知（用星曆算延遲，推測是最短路）**，處理的是**出口錨點（egress gateway）要選哪一個**。兩者是**互補的不同層**。
* 和我們碩論方向 A（destination-aware access）最直接相關：SkyOctopus 的 Table I 和 Fig. 6 是「**依目的地選出口，比選最近的好很多**」的實證（Standard-GS = 最近地面站，比 SkyOctopus 慢 42%）。可以當方向 A 的動機引用。差別：SkyOctopus 選的是**出口地面站**，方向 A 想選的是**接入衛星／區段**（推測可以合併成「接入＋出口一起依目的地選」）。
* 可借用的點子：path update 的「網內預測＋網外量測」分解，可以對應 MCSR 的 SRv6 segment 選擇加上地面段延遲。

### StableRoute
* [[StableRoute_When_Dijkstras_Algorithm_Meets_Topology-Varying_Satellite_Networks]] 關心路徑隨時間的**穩定性**（換路造成 TCP 亂序、cwnd 不匹配）。SkyOctopus 的 path update **會換錨點（換出口）**，等於換了整條端到端路徑，但論文**沒有評估錨點切換頻率、沒有 hysteresis、也沒看 TCP 影響**。這跟方向 B（穩定性＋hysteresis）的問題是同一類（推測）。

### 其他
* [[Distributed_Satellite-Terrestrial_Cooperative_Routing_Strategy_Based_on_Minimum_Hop-Count_Analysis_in_Mega_LEO_Satellite_Constellation]]（Feng TMC 2024）也有「透過地面段中繼」的想法，但它不處理 5G session／錨點。
* Handley HotNets 2018（notes/background/）論證 ISL 路徑比地面光纖快，SkyOctopus 的「在離目的地近的地方下地」基本假設與此一致。
* SKYCASTLE（INFOCOM 2024）是 Standard-SAT 的來源，見 notes/background/MCSR_Related_Papers_Recommendation.md。

## 7. 讀後評論（我們的看法，非論文內容）
* **評估規模小、場景單一**：使用者只在大西洋、100 人、25 個伺服器、Fig. 7 只看一個使用者。大西洋正好是「最近地面站（美國）和目的地（歐洲）很遠」的情境，對 SkyOctopus 最有利。
* **53% 的說法不一致**（摘要 up to vs 內文 average），而 Starlink 我們算出的平均降幅約 46%。
* **NP-hard 證明方向寫反**：要證明 h-anchor 是 NP-hard，應該把已知 NP-hard 的 k-median **歸約到** h-anchor；論文寫的是把 h-anchor 歸約到 k-median。結論本身應該成立（k-median 是它的特例，推測），但證明寫法不嚴謹。
* **Greedy 沒有近似比、沒有複雜度分析**，也沒和 ILP 最佳解比較（40 選 20 的規模應該可以用 solver 解，推測）。
* **Path update 的成本沒量**：每個新目的 IP 都要觸發所有錨點 ICMP 探測、核心網計算、下 PDR；S-UPF 上的 PDR 數量、控制面訊令量、更新延遲都沒有數字。
* **S-UPF 換手沒評估**：主張「換 S-UPF 不用重建 session」，但沒量換手中斷時間。
* **ISL 段路由與負載沒考慮**：網內延遲直接用星曆算，沒有壅塞；若大量流量都往少數熱門錨點走（作者在 §VII-B 自己提到 CDN 會讓流量集中），ISL 和錨點都可能塞。這是 MCSR／負載平衡類論文可以補的地方。
* **L_out 的來源不清楚**：模擬裡錨點到伺服器的延遲怎麼產生沒交代，影響結果可信度。

## 8. 論文自己的 Discussion / Limitation（§VII）
* **Satellite computing**：S-UPF 可以把流量分流到衛星上的運算節點（在軌 MEC）。
* **CDN**：本文假設使用者固定連特定伺服器；有 CDN 時服務會集中在某些錨點附近、提高其使用率，需要錨點間合作，留作未來工作。
