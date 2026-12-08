---
title: Hypatia 教程（重跑 MCSR 的 Fig. 7–14）
date: 2026-12-07
doc: https://claude.ai/artifact/Gm2TDCmCvHk3NZQCQVVECF
see_also: Hypatia 手動調整對照表 https://claude.ai/artifact/2s7QbD9VAtbwLJkHxWzXZv
---

# Hypatia 教程

## 這份教學怎麼用

照我做過的順序，從第 0 步做到第 6 步，就能自己重跑整套 Fig. 7–14。每步都寫了要打的指令和產出放在哪裡，最後有我的數字讓你對答案。最久的是第 5 步 Fig. 11–13，我當時估計合計要 16–18 小時。這份只教怎麼操作；某個參數在哪個檔案第幾行，查 [Hypatia 手動調整對照表](https://claude.ai/artifact/2s7QbD9VAtbwLJkHxWzXZv)。

| 步 | 做什麼 | 用到什麼 | 產出放在（Linux） |
| --- | --- | --- | --- |
| 第 0 步 | 進入 Linux，把我的結果改名保存 | PowerShell | 我的結果：`/root/mcsr_repro/results_claude` |
| 第 1 步 | 小測試，確認環境沒壞 | ns-3 + Python | `results/cosim_test` |
| 第 2 步 | 產生 5 個星座，和我的比對 | satgenpy | `constellations_redo`（比對完可刪） |
| 第 3 步 | Fig. 7 | ns-3 | `results/fig07` |
| 第 4 步 | Fig. 8–9、Fig. 10 | Python | `results/fig08_09`、`results/fig10` |
| 第 5 步 | Fig. 11–13 | ns-3 和 Python 每秒交換 | `results/fig11_13` |
| 第 6 步 | Fig. 14 | Python | `results/fig14` |

指令前面寫 `PS>` 的，在 Windows 的 PowerShell 打；寫 `$` 的，在 Linux（WSL）裡面打。這兩個符號本身不用打。

## 全貌：重跑的順序

先做三步準備（第 0–2 步），再跑四組圖（第 3–6 步），最後對答案。只有第 5 步要 ns-3 和 Python 每秒交換，也最久。建議先把比較快的 Fig. 7–10 跑完對過答案，再開始第 5 步。

## 第 0 步：進入 Linux，先把我的結果改名保存

重跑前先把我的結果搬到旁邊。這樣你的結果不會和我的混在一起，`run_batch.py` 也不會看到舊的 `result.json` 就跳過不跑。

1. 開 PowerShell（開始功能表搜尋 PowerShell）。
2. 進入 Linux。提示字元變成 `root@...:~#` 就是進去了，打 `exit` 回到 Windows：

```
PS> wsl -d Ubuntu-20.04 -u root
```

3. 把我的結果改名，再建一個空的 `results`：

```
$ cd /root/mcsr_repro
$ mv results results_claude
$ mkdir results
```

要改回來就打 `mv results_claude results`（先把你的 `results` 改成別的名字）。打包的 zip 裡也有一份我的結果。

4. 之後每一步都在 Linux 裡跑：先進到 scripts 資料夾，再打各步寫的 `python3 ...`：

```
PS> wsl -d Ubuntu-20.04 -u root
$ cd /root/mcsr_repro/scripts
$ python3 <腳本> <參數>
```

`PYTHONPATH`（讓 Python 找得到 Hypatia 的 satgenpy）已經寫進 `/root/.bashrc`（2026-12-08），不用再手動 export。開著的舊視窗要關掉重開才有效；沒設的話會出現 `No module named 'satgen'`。

5. 原始腳本已經備份在 `/root/mcsr_repro/scripts_original`（2026-12-07，69 個檔案，和 `scripts` 完全相同）。改壞了可以拿它比對或還原。
6. `wsl_run.sh` 已經改名成 `wsl_run.sh.unused` 停用。它原本會從 Windows 的 `mcsr_repro\scripts` 複製腳本，那個資料夾已經刪了。桌面上的捷徑「mcsr_repro (WSL)」可以直接打開 `\\wsl$\Ubuntu-20.04\root\mcsr_repro`。

跑很久的步驟（第 5 步要十幾個小時），PowerShell 視窗要一直開著，電腦也不能睡眠。視窗關掉，Linux 裡的模擬會跟著停。睡眠設定記得跑完再改回來。

## 第 1 步：小測試，確認環境沒壞

先花幾分鐘跑兩個小測試，確認 Hypatia、ns-3 和腳本都還能動，再開始跑大的。兩個都用 S1 星座、20 秒的模擬。

```
python3 run_cosim_test.py
python3 verify_baselines.py
```

- `run_cosim_test.py`：先在沒有流量時，比對 ns-3 和 Python 每秒交換跑出來的路徑、RTT，和純 Python 離線算的是否一樣；再跑一次有流量的。結果在 `/root/mcsr_repro/results/cosim_test`。
- `verify_baselines.py`：2 條流加 ping，SPF、AODV、TPLB、CMCR、OSPF 全部跑一次，檢查路徑對不對、有沒有繞圈。

沒有出現 `Traceback`（Python 的錯誤訊息）、最後印出比較結果，就是能跑。印出來的確切格式我沒有記下來，有疑問把最後幾行貼給我看。

這兩個測試沒過，後面的步驟就不要跑，先找原因（見最後一節）。

## 第 2 步：產生 5 個星座，和我的比對

星座只要做一次，之後每張圖都讀同一份 `/root/mcsr_repro/constellations`。後面的腳本大多直接讀這個資料夾，所以你重新產生的星座先放到新資料夾，和我的比對一樣後，繼續用原本那份。

這一步要在 Linux 裡面打（`gen_constellation.py` 不在 scripts 裡）：

```
$ cd /root/mcsr_repro
$ python3 gen_constellation.py /root/mcsr_repro/constellations_redo
$ diff -r constellations constellations_redo && echo 完全一樣
```

不加星座名稱應該是 5 個都產生（不確定；如果只產生一部分，在最後面加上名稱）。`ls constellations` 可以看到 5 個星座的資料夾名稱，例如 `starlink_s1`。

每個星座資料夾裡有：

| 檔案 | 內容 |
| --- | --- |
| `tles.txt` | 每顆衛星的軌道（TLE 格式） |
| `isls.txt` | +Grid 的星間鏈路：哪兩顆衛星相連 |
| `ground_stations.txt` | 前 100 大城市的經緯度 |
| `gsl_interfaces_info.txt` | 每個節點有幾個衛星對地面的介面 |
| `params.txt` | 軌道數、每軌衛星數、高度、傾角、φ_min |

`diff` 沒印出任何差異，就表示你的環境產生的星座和我用的一模一樣。如果有差異，先停下來把差異貼給我，因為後面所有圖都建立在這一步上。比對完可以刪掉 `constellations_redo`。

想另外檢查軌道和 Hypatia 原本的工具算的一不一樣，可以跑 `python3 /root/mcsr_repro/check_constellation.py`。

## 第 3 步：Fig. 7（4 對城市的 RTT）

Fig. 7 是 4 個星座各一對城市，比較 MCSR（兩種接入規則）和 SPF 的 RTT。路由先用 Python 離線算好，再交給 ns-3 模擬 200 秒，每 10 ms ping 一次，沒有其他流量。分三段跑，輸出都在同一個資料夾：

```
python3 fig07.py routes /root/mcsr_repro/results/fig07
python3 fig07.py ns3 /root/mcsr_repro/results/fig07
python3 fig07.py collect /root/mcsr_repro/results/fig07
```

| 段 | 做什麼 |
| --- | --- |
| `routes` | 算每一秒的路由，寫成 ns-3 讀的 `fstate_sr` 檔 |
| `ns3` | 每個城市對、每種方法跑一次 ns-3（`main_satnet`） |
| `collect` | 讀 ns-3 的 ping 紀錄，算平均 RTT，整理成表 |

城市對在 `fig07.py` 第 28–31 行（`CASES`）：K1 Manila–Dalian、S1 Rio de Janeiro–St Petersburg、W3024 Guangzhou–Chicago、W5040 London–Sydney。跑完的數字和「對答案」那一節比。

## 第 4 步：Fig. 8–9 和 Fig. 10（只用 Python）

這兩組不經過 ns-3，只用 Python 算路由和數 iteration。

### Fig. 8–9：路徑多常換、RTT 波動多大

4 個星座（K1、S1、W3024、W5040），前 100 大城市的地面站，200 秒，每 100 ms 算一次路由。我跑了兩組：

1. SPF 參考組，每個星座各跑一次。後面三個數字是模擬秒數、時間步（ms）、同時跑幾個：

```
python3 fig08_09.py /root/mcsr_repro/constellations/<星座資料夾> /root/mcsr_repro/results/fig08_09/spf/<星座資料夾> 200 100 18
```

2. MCSR-LS 組，一次跑完 4 個星座 × 2 種接入規則，共 8 個工作：

```
python3 fig08_09_mcsr.py /root/mcsr_repro/results/fig08_09
```

我的結果分成 `spf`、`mcsr_paper`、`mcsr_dest` 三個子資料夾。`fig08_09_mcsr.py` 會不會自己建 `mcsr_paper`、`mcsr_dest` 子資料夾我不確定，跑完看一下。

每個星座會產生一個 67–93 MB 的 `steps_<星座>.npz`（每一步的路由），三組加起來約 1 GB，硬碟要留空間。最後用 `plot_fig08_09.py` 畫圖、`table_fig08_09.py` 出表。這兩支要給什麼參數我沒記下，先打開檔案看開頭的說明。

### Fig. 10：算一次路由要幾次 iteration

```
python3 fig10.py /root/mcsr_repro/results/fig10
```

對每個星座數 MCSR、CMCR、OSPF、AODV、TPLB、SPF 各要幾次 iteration。

## 第 5 步：Fig. 11–13（最久，要十幾個小時）

這三張圖都用 S1 星座、20 條流，ns-3 和 Python 每 1 秒交換一次：ns-3 跑 1 秒、寫出每條星間鏈路的佇列和 jitter，`cosim.py` 讀進來選路、寫新的路由表，ns-3 再跑下一秒。

```
python3 run_batch.py fig1213 6
python3 run_batch.py fig11 8
python3 plot_fig11_13.py
python3 fig11_results.py
```

| 指令 | 跑什麼 | 我當時估的時間 |
| --- | --- | --- |
| `run_batch.py fig1213 6` | Fig. 12–13：3 個種子 × 各方法 × 10–50 Mbps，共 156 個 run，每個模擬 200 秒，6 個同時跑 | 約 9–10 小時 |
| `run_batch.py fig11 8` | Fig. 11：種子 1、每條流 30 Mbps，8 種方法各模擬 30 分鐘，加上 100 個城市之間每秒 ping，8 個同時跑 | 約 7–8 小時 |
| `plot_fig11_13.py`、`fig11_results.py` | 讀所有 run 的紀錄，整理成表和圖 | 沒計時 |

最後的數字是同時跑幾個。8 個同時跑幾乎用滿 WSL 的約 15.5 GB 記憶體；你的電腦同時在做別的事，就把數字調小，只是會跑更久。

`run_batch.py` 會跳過已經有 `result.json` 的 run。中途停掉（關視窗、當機）再打同一行指令，會從還沒跑完的接著跑。

每個 run 一個資料夾，在 `/root/mcsr_repro/results/fig11_13` 底下（Fig. 12–13 在 `fig1213` 裡），名稱像 `mcsr_dest_TS_s1_r50`：方法、服務類型、種子、每條流的速率。看還剩多少：

```
$ find /root/mcsr_repro/results/fig11_13 -name result.json | wc -l
```

印出的是已經跑完的 run 數。想看 Fig. 12–13 的掉包是不是在目的地那條 GSL，跑完可以用 `python3 gsl_check.py <輸出的 CSV>`。

## 第 6 步：Fig. 14（只用 Python）

Fig. 14 是「有一條鏈路壞掉之後，多久才能恢復路由」。我用的是訊息層級的模型，不跑 ns-3：

```latex
T = 3 \times T_{SLS} + T_{notify} + N_{iter} \times t_{iter}
```

偵測時間是連續 3 次沒收到 SLS（間隔 100 ms）；通知時間是傳播延遲加每跳 1 ms；重算時間是 iteration 次數 × 0.5 ms，0.5 ms 是我調成讓 W10000 的 SPF 對上論文約 5,400 ms。

```
python3 fig14.py /root/mcsr_repro/results/fig14
python3 plot_fig14.py /root/mcsr_repro/results/fig14
```

這幾個數字在 `fig14.py` 第 53–57 行（`H_MS`、`SLS_MS`、`T_ITER_MS`、故障次數 `N_FAIL`）。程式也會掃一遍 SLS 50–500 ms 和每次 iteration 0.05–1 ms，看結果對這兩個假設有多敏感。

## 對答案：重跑後要對上的數字

設定和種子都一樣，你重跑的數字應該和我的一樣或非常接近。差很多，通常代表腳本或環境被改過。這是推測：我沒有在同一台電腦上把整套再跑第二次。

| 圖 | 看什麼 | 我的結果 | 論文圖上 |
| --- | --- | --- | --- |
| Fig. 7 | 平均 RTT，S1 Rio–St Petersburg | MCSR 論文接入 140.0 ms、依目的地 99.5 ms、SPF 99.5 ms | 約 120–135 ms |
| Fig. 7 | 平均 RTT，其他三對（K1 / W3024 / W5040） | MCSR 論文接入 170.6 / 107.8 / 177.6 ms；依目的地 50.7 / 98.2 / 135.0 ms；SPF 50.7 / 98.2 / 133.8 ms | 見模擬重現文件 |
| Fig. 8 | 200 秒內路徑變化次數中位數（K1 / S1 / W3024 / W5040） | MCSR 論文接入 11 / 6 / 26 / 14；依目的地 4 / 3 / 4 / 4；SPF 5 / 6 / 7 / 8 | 4 / 6 / 6 / 8 |
| Fig. 10 | W10000 算一次路由的 iteration 次數 | MCSR 1,496、CMCR 1,441、OSPF 3,358、AODV 4,480、TPLB 14,039、SPF 10,000 | MCSR 1,850、CMCR 2,850、OSPF 2,950、AODV 3,800、TPLB 3,100、SPF 6,250 |
| Fig. 11 | S1 平均 RTT | SPF（依目的地）66.4、MCSR 依目的地 68.1、SPF 最近衛星 = TPLB = OSPF 120.4、CMCR 121.0、AODV 123.2、MCSR 論文接入 124.4 ms | MCSR 78、CMCR 82、TPLB 92、AODV 98、SPF 132 ms |
| Fig. 12 | 每條流 50 Mbps 時的總吞吐量 | 都約 1,000 Mbps，只有 MCSR 論文接入 975 Mbps | MCSR-TS 920、CMCR 900、TPLB 875、AODV 790、SPF 535 Mbps |
| Fig. 13 | 送達率 | 各 baseline 99.76–99.97%，MCSR 論文接入 97.53% | 見模擬重現文件 |
| Fig. 14 | W10000 恢復時間 | MCSR 674、CMCR 681、OSPF 2,174、AODV 4,356、TPLB 4,694、SPF 5,496 ms | MCSR 1,500、CMCR 2,000、OSPF 2,450、TPLB 2,550、AODV 2,850、SPF 5,400 ms |

每張圖完整的結果和我對差異的解釋，在 [MCSR 模擬重現：設定與結果](https://claude.ai/artifact/4HrVc9m8cBMrhqtNs17VD1) 的「結果」一節。

## 改參數後重跑、出錯時怎麼辦

### 改參數重跑

1. 在 [Hypatia 手動調整對照表](https://claude.ai/artifact/2s7QbD9VAtbwLJkHxWzXZv) 的「參數對照表」找到參數在哪個檔案第幾行。
2. 直接改 Linux 的 `/root/mcsr_repro/scripts`，改之前確認 `scripts_original` 備份還在。
3. 同一個參數有好幾份的要一起改：鏈路設定在 `cosim.py` 和 `fig07.py`；180 s 重算間隔在 `run_batch.py`、`fig08_09_mcsr.py`、`cosim.py`；預先關閉的 3° 在 `cosim.py` 和 `fig10.py`。
4. 輸出換一個新資料夾名稱（例如 `fig14_sls50`），才能和原本的比。Fig. 11–13 的輸出位置是固定的，要先把舊的 `results/fig11_13` 改名。
5. 改了星座參數，要從第 2 步重產生星座。改了 Hypatia 的 C++，要重新編譯，再跑第 1 步的小測試：

```
$ cd /root/hypatia/ns3-sat-sim/simulator && ./waf
```

### 出錯時

| 看到什麼 | 通常是什麼 | 怎麼辦 |
| --- | --- | --- |
| `No such file or directory`，指向 `results` 底下某個資料夾 | 第 0 步建的是空的 `results`，那個腳本沒自己建資料夾 | `mkdir -p` 那個路徑再跑一次 |
| `Killed` | 記憶體不夠，Linux 把程式殺掉 | 把 `run_batch.py` 最後的數字調小 |
| 某個 run 好久沒進展 | WSL 時鐘跳動（我遇過） | `cosim.py` 30 分鐘沒進展會自己中止；再打同一行指令會接著跑 |
| ns-3 報錯，提到 TTL 或封包超過跳數 | IP TTL 太小，AODV 繞路時會發生 | `cosim.py` 第 333 行應該是 255，確認沒被改掉 |
| 編譯失敗 | C++ 改錯，或存檔用了 Windows 的 CRLF 換行 | 錯誤訊息在輸出最後；存檔改用 LF |
| Fig. 7 或 Fig. 11–13 突然全部跑不動 | `/root/hypatia` 被 git 還原，來源路由和交換的修改不見了 | 不要用 `git stash`、`checkout`、`reset`；已經發生的話貼錯誤給我 |

卡住時把指令和最後 20 行輸出貼給我。如果要我直接在你的 PC 上幫你跑，你需要再按一次允許。
