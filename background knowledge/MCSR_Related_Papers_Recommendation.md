---
title: MCSR 相關論文推薦（實驗室推薦會議）
date: 2026-12-07
source: DCL Training 投影片（Recommended Conference Proceedings）+ awesome-satellite-network 清單 + 網路搜尋
doc: https://claude.ai/artifact/KcJ8vw6vQKXwiHFr6D48Tr
---

# MCSR 相關論文推薦（實驗室推薦會議）

實驗室推薦的會議：MobiCom、MobiHoc、MobiSys、ICDCS、INFOCOM、GLOBECOM、DSN、SRDS、PRDC、VNC、VTC。
方向代號：A 依目的地接入、B 穩定性、C 重現與比較（見 MCSR 碩論計畫）。

## 先讀這 3 篇

1. **STARCURE（INFOCOM 2023）**：專門處理衛星故障的路由，和 MCSR 主打的「區段韌性」正面對打。我們的 Fig. 14 只和 OSPF、SPF 這類重新計算的方法比，它是更強的對照組（C）。
2. **A Networking Perspective on Starlink's Self-Driving LEO Mega-Constellation（MobiCom 2023）**：用 Starlink 的真實資料說明，衛星自動避碰會造成星間鏈路中斷、鄰居改變。MCSR 和我們的重現都假設隨機斷鏈，這篇能讓故障模型更貼近真實（B）。
3. **SkyOctopus（INFOCOM 2025）**：一個連線只有一個錨點時會繞遠路，它改成依位置選多個地面錨點。這和我們重現時發現的問題同一類：論文的接入規則讓 MCSR 繞路（A）。

## 推薦清單（依建議的閱讀順序）

GCR 是 MobiCom 底下的 workshop（LEO-NET）。

| 論文 | 會議 | 作者 | 做了什麼 | 和碩論哪裡有關 |
| --- | --- | --- | --- | --- |
| [Achieving Resilient and Performance-Guaranteed Routing in Space-Terrestrial Integrated Networks](https://ieeexplore.ieee.org/abstract/document/10229104)（STARCURE） | INFOCOM 2023 | Zeqi Lai、Hewu Li、Yikun Wang 等 | 把拓撲變化轉成流量變化來穩定拓撲；可預期的故障事先用最佳化處理，突發故障用依位置導引的保護路由。硬體迴路測試平台上可達性接近 100% | Fig. 14 故障恢復：比 OSPF 重新收斂更強的對照組；MCSR「區段韌性」要贏的對象 |
| [A Networking Perspective on Starlink's Self-Driving LEO Mega-Constellation](https://dl.acm.org/doi/10.1145/3570361.3592519) | MobiCom 2023 | Yuanjie Li、Hewu Li、Wei Liu 等 | 用 Starlink 資料分析衛星自動避碰：避碰造成星間鏈路中斷，跨軌道殼的機動讓鄰居一直改變 | 方向 B：真實的故障和拓撲變化來源，可取代隨機斷鏈 |
| [SkyOctopus: Enabling Low-Latency Mobile Satellite Network through Multiple Anchors](https://ieeexplore.ieee.org/document/11044594) | INFOCOM 2025 | Shaojie Su、Jiasheng Wu、Zijie Ying 等 | 一個連線只有一個錨點會繞路；在衛星上把流量分到多個地面錨點，依位置選錨點。Starlink、Kuiper、OneWeb 星曆驅動的原型，延遲最多降 53% | 方向 A：和 MCSR 固定接入造成繞路是同一類問題 |
| [Accelerating Handover in Mobile Satellite Network](https://ieeexplore.ieee.org/document/10621115) | INFOCOM 2024 | Jiasheng Wu、Shaojie Su、Xiong Wang 等 | 用可預測的衛星軌跡事先算出下一顆接入衛星，省掉核心網的信令。Open5GS 原型，換手延遲約降 10 倍 | 方向 A：接入衛星可以事先算好，換接入時路由也要跟著換 |
| [SKYCASTLE: Taming LEO Mobility to Facilitate Seamless and Low-latency Satellite Internet Services](https://ieeexplore.ieee.org/document/10621390) | INFOCOM 2024 | Jihao Li、Hewu Li、Zeqi Lai 等 | 分散在衛星上的錨點加上錨點管理器，使用者和衛星都在動時減少中斷。不中斷時間最多多 55.8%，延遲最多降 47.8% | 方向 A：看它怎麼量「換接入」造成的中斷 |
| [Optimal Oblivious Load-Balancing for Sparse Traffic in Large-Scale Satellite Networks](https://ieeexplore.ieee.org/document/11571543) | INFOCOM 2026 | Rudrapatna Vallabh Ramakanth、Eytan Modiano | 在 N×N torus（和 +Grid 同形狀）上，流量集中在熱點時負載平衡的理論下界，以及達到下界的方法；Valiant 負載平衡不是最佳 | MCSR 的 TS、HR：負載平衡的理論參考。我們的 Fig. 12–13 沒塞車，熱點流量可能是讓差距出現的設定 |
| [Exploiting Topology Awareness for Routing in LEO Satellite Constellations](https://vbn.aau.dk/ws/portalfiles/portal/461029288/2021_GLOBECOMRouting_author.pdf) | GLOBECOM 2021 | Jonas W. Rabjerg、Israel Leyva-Mayorga、Beatriz Soret 等 | 依星間鏈路速率設計路由指標，比跳數、延遲指標多撐 53% 的流量 | 和 MCSR 多屬性選路同一類：用鏈路屬性而不只是距離 |
| [Segment Routing based on Geographic Checkpoints](https://www.nitindermohan.com/documents/2024/pubs/segmentRoutingLEONET24.pdf)（GCR） | LEO-NET 2024（MobiCom workshop） | Valentin Hartig、Marcin Bosk、Nitinder Mohan 等 | 依固定的地理區段做 segment routing，不依賴即時拓撲；Starlink 上和來源路由效能相當 | 和 MCSR 的 SRD 切區最像，可以拿來比切法 |
| [Transmitting, Fast and Slow: Scheduling Satellite Traffic through Space and Time](https://dl.acm.org/doi/abs/10.1145/3570361.3592521)（Umbra） | MobiCom 2023 | Bill Tao、Maleeha Masood、Indranil Gupta 等 | 地球觀測衛星的下行排程，用時間展開網路建模；吞吐量多 13–31% | 關係較遠：時間展開網路的建模方式可以借用在可預測的拓撲變化上 |

還有幾篇只確認了會議和標題，沒讀到摘要，有興趣再看：FALCON: Towards Fast and Scalable Data Delivery for Emerging Earth Observation Constellations（INFOCOM 2023）、Minimum-hop Constellation Design for Low Earth Orbit Satellite Networks（INFOCOM 2025）、Time-Dependent Network Topology Optimization for LEO Satellite Constellations（INFOCOM 2025）、PMPS: Predictive Multi-Path Scheduling for Handover-Free LEO Communications（INFOCOM 2026）。

MobiHoc、MobiSys、ICDCS、DSN、SRDS、PRDC、VNC、VTC 這次沒有找到和 LEO 路由直接相關的論文。這是我搜尋的範圍有限，不代表這些會議沒有。

## 你已經有筆記的相關論文

這幾篇也在推薦的會議裡，但已經讀過、做過筆記，上面的清單不重複列。

| 論文 | 會議 | 和 MCSR 的關係 |
| --- | --- | --- |
| StableRoute: When Dijkstra's Algorithm Meets Topology-Varying Satellite Networks | INFOCOM 2025 | 拓撲一直變時怎麼讓路徑穩定 |
| Stable Hierarchical Routing for Operational LEO Networks（SHORT） | MobiCom 2024 | 分層路由，和 MCSR 的切區想法最像 |
| Your Mega-Constellations Can Be Slim | INFOCOM 2024 | 少放衛星但保持存活度和效能 |
| Network Characteristics of LEO Satellite Constellations: A Starlink-Based Measurement from End Users | INFOCOM 2023 | Starlink 實測的延遲和換手 |
| Enabling Low-latency-capable Satellite-Ground Topology for Emerging LEO Satellite Networks（CSGI） | INFOCOM 2022 | 地面站接哪顆衛星，和接入規則有關 |
| Tang 等，snapshot 星間鏈路重新分配 | INFOCOM 2015 workshop | 早期的拓撲快照路由 |

期刊方面，PDF 推薦的期刊裡也讀過 MCSR 本身（TMC 2025）、CMCR（TVT 2024）、Feng 的 min-hop 路由（TMC 2024）和 Ekici 的 DRA（ToN 2001）。

## 來源

會議清單來自上傳的 DCL Training 投影片（Recommended Conference Proceedings 兩頁）。實際打開讀過的頁面：

- 論文清單與會議年份：[awesome-satellite-network](https://github.com/liuwei-network/awesome-satellite-network)
- STARCURE：[論文 PDF（頁首標 INFOCOM 2023）](https://yangtaodeng.github.io/files/pdf/publications/2023-INFOCOM.pdf)
- Starlink 自動避碰：[MobiCom 2023 演講投影片](https://www.sigmobile.org/mobicom/2023/media/presentations/LiNetworkingLEO.pdf)
- SkyOctopus：[arXiv 2502.03250](https://arxiv.org/abs/2502.03250)
- Accelerating Handover：[arXiv 2403.11502](https://arxiv.org/pdf/2403.11502)
- SKYCASTLE：[arXiv 2407.06623](https://arxiv.org/html/2407.06623v1)
- Oblivious Load-Balancing：[arXiv 2601.02537](https://arxiv.org/abs/2601.02537v2)
- GLOBECOM 2021 拓撲感知路由：[作者版 PDF](https://vbn.aau.dk/ws/portalfiles/portal/461029288/2021_GLOBECOMRouting_author.pdf)
- GCR：[論文 PDF（ACM 引用格式標 LEO-NET 24）](https://www.nitindermohan.com/documents/2024/pubs/segmentRoutingLEONET24.pdf)
- Umbra：[論文 PDF（ACM 引用格式標 MobiCom '23）](https://deepakv.web.illinois.edu/assets/papers/umbra_mobicom_23.pdf)

IEEE Xplore 和 ACM 的頁面打不開，表格裡的標題連到那些正式頁面，摘要則是從上面的 arXiv 或 PDF 讀的。
