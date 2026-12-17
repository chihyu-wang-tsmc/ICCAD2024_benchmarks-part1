# ICCAD2024_benchmarks-part1（ICCAD 2024 CAD Contest 測資，第 1／2 個）

[ICCAD 2024 CAD Contest](https://www.iccad-contest.org/2024/Problems.html) 三題的題目說明、測資、評分工具和結果。整份約 0.65 GB，分成兩個 repo，每個不超過約 0.5 GB：

| Repo | 內容 |
|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part1)（這個） | Problem A、B 全部；Problem C 的文件、腳本、ASAP7 library、10 個設計的 netlist／DEF／SDC，以及 5 個公開設計的 IR tables；大會共用文件 |
| [part2](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part2) | Problem C 的 hidden1～hidden5 IR tables |

2026-12-17 下載，內容沒有修改（只有幾個檔名為了好辨認而改過，見 `MANIFEST.tsv`）。

## 來源

官網 [Problems 頁](https://www.iccad-contest.org/2024/Problems.html)上 A、B 兩題和 C 題文件都是 Google Drive 連結，C 題測資放在出題方的 GitHub。`MANIFEST.tsv` 逐一列出官網上的 28 個 Drive 檔：官網名稱、Drive 檔名、大小、連結、這裡的存放位置、SHA-256 和核對方式。Google Drive 不提供雜湊值，所以 Drive 下載的檔案核對的是位元組數；`SHA256SUMS` 是下載時算的。

| 題目 | 來源 |
|---|---|
| A: Reinforcement Logic Optimization for a General Cost Function | 官網 Google Drive |
| B: Power and Timing Optimization Using Multibit Flip-Flop | 官網 Google Drive |
| C: Scalable Logic Gate Sizing Using ML Techniques and GPU Acceleration | 文件取自官網 Google Drive；測資、簡報、腳本取自出題方官方 GitHub [ASU-VDA-Lab/2024_ICCAD_Contest_Gate_Sizing_Benchmark](https://github.com/ASU-VDA-Lab/2024_ICCAD_Contest_Gate_Sizing_Benchmark)（commit `2037507`，2024-11-07） |

## Problem A（`ProblemA/`）

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| 題目說明 | `A_20240522.pdf` | 369,919 |
| case1 | `case1_release.tar.gz`（Drive 上叫 `release.tar.gz`）：`release/netlists/design1～6.v`、`lib/lib1.json`、`cost_estimators/cost_estimator_1～8`（Linux 執行檔）、`examples/toy_case1～2.v`、`README` | 1,781,247 |
| cost estimator | `cost_estimator_release.tar.gz`（Drive 上叫 `release .tar.gz`）：較新的同一套 release，多了 `toy_case3～4.v`，`README` 也更新 | 1,782,342 |
| Q&A | `Problem A_QA_0905.pdf` | 592,221 |
| alpha test result | `2024CAD_Alpha Test Results_Problem A_20240731.pdf` | 321,986 |
| beta test result | `2024CAD_Beta Test Results_Problem A.docx` | 52,571 |

官網沒有放 Problem A 的 hidden case。

## Problem B（`ProblemB/`）

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| 題目說明 | `B_20240628.pdf` | 667,859 |
| case1 | `ICCAD24_Contest_Problem_B_20240510.zip`（Drive 檔名有單引號 `ICCAD'24_...`，這裡去掉）：早期題目說明 docx、`sampleCase`、`sampleOutput`、`sanity`（05/10 版）、`readme_sanity.txt` | 418,355 |
| readme_sanity | `readme_sanity.txt` | 481 |
| testcase_0812 | `testcases_0812.zip`：`testcase1_0812.txt`、`testcase2_0812.txt` | 5,363,961 |
| testcase_3 | `testcase3.zip`：`testcase3.txt` | 2,164,634 |
| preliminary | `preliminary.zip`：`preliminary-evaluator`（Linux 執行檔）和說明 | 5,422,477 |
| hidden case | `hiddencases0102.7z`、`hiddencase0304.7z`（Drive 資料夾裡的兩個檔） | 4,292,578、4,252,846 |
| checker | `checker_main.7z`（Drive 上叫 `main.7z`） | 3,909,301 |
| Q&A | `Problem B_QA_0905.pdf` | 2,293,352 |
| alpha test result | `2024CAD_Alpha Test Results_Problem B.pdf` | 293,676 |
| beta test result | `2024CAD_Beta Test Results_Problem B.docx` | 19,427 |
| 簡報 | `2024 ICCAD CAD Contest Problem B Power and Timing Optimization Using Multibit Flip-Flop.pptx` | 2,969,187 |
| Top 3 Evaluator & Runtime Data | `Top 3 Evaluator & Runtime Data.xlsx` | 10,921 |
| sanity_20240801 | **沒有收錄**，見下方 | 12,023,648 |

## Problem C（`ProblemC/`）

`ProblemC/official_drive/`（官網 Google Drive）：

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| Q&A | `Problem C_QA_0905.pdf` | 1,068,485 |
| alpha test result | `2024CAD_Alpha Test Results_Problem C.xlsx` | 7,903 |
| beta test result（每個 case 前兩隊） | `2024CAD_Beta test result top_2_team_for_each_case_0827.xlsx` | 11,180 |
| beta test result（每項指標前三隊） | `2024CAD_Beta test result top_3_each_metric_0827.xlsx` | 10,553 |

官網的題目說明 `C_20240905.pdf`（955,989 bytes）和出題方 GitHub 裡的 `ICCAD2024_Logic_Gate_Sizing_Problem.pdf` SHA-256 相同，只存後者一份。

`ProblemC/ASU-VDA-Lab_2024_ICCAD_Contest_Gate_Sizing_Benchmark/`（出題方官方 GitHub，原樣複製；原 `README.md` 改名為 `README_official.md`，原 `.gitmodules` 改名為 `gitmodules_official.txt`）：

| 路徑 | 內容 |
|---|---|
| `design/` | 10 個設計（`NV_NVDLA_partition_m`、`NV_NVDLA_partition_p`、`ariane136`、`mempool_tile_wrap`、`aes_256`、`hidden1`～`hidden5`）的 netlist `.v`、placement 後的 `.def`、`.sdc` 和參考解 `.size`，都是 `.bz2`（60 MB） |
| `IR_Tables/` | CircuitOps IR tables（cell／net／pin 的屬性和邊，`.csv.bz2`）。這裡有 5 個公開設計（230 MB）；`hidden1`～`hidden5` 在 [part2](https://github.com/chihyu-wang-tsmc/ICCAD2024_benchmarks-part2) |
| `platform/ASAP7/` | ASAP7 7.5T RVT cell library 的 `.lib` 和 `.lef`（45 MB，出題方說明為 BSD-3-Clause） |
| `src/` | OpenROAD Python API／CircuitOps 範例、中間檔產生器、評分腳本 `evaluation.py`、`check_validity.py` |
| `ICCAD_Contest_Problem_C.pdf` | 官網「Problem Presentation Slides」 |
| `top3_teams_result.xlsx` | 官網「Top 3 Teams Results」 |
| `Dockerfile`、`Dockerfile_dgl_cuda` | 出題方的環境建置檔 |

解壓：`design/unzip.sh`、`IR_Tables/unzip.sh` 會把各子資料夾的 `.bz2` 解開（會刪掉原本的 `.bz2`，建議先複製一份再跑）。

出題方 repo 的兩個 submodule 沒有收：[NVlabs/CircuitOps](https://github.com/NVlabs/CircuitOps)（commit `62638d0`）、[bingyuew/OpenROAD](https://github.com/bingyuew/OpenROAD)（commit `cde1403`），要用請自行 clone。

## 沒有收錄

- Problem B `sanity_20240801`（12,023,648 bytes，08/01 版 sanity checker 執行檔）：超過下載工具 10 MB 的上限。官網連結：<https://drive.google.com/file/d/1KUor-vqX4ZfiHWwiirELyxaidp1NtBzJ/view>。05/10 版的 `sanity` 在 case1 的 zip 裡。
- Problem C 的 submodule（見上）。

## 授權

官網和 Google Drive 上沒有看到 A、B 兩題的授權聲明。Problem C 出題方 GitHub 沒有 LICENSE 檔；其中 ASAP7 library 依出題方說明是 BSD-3-Clause。

## 其他檔案

- `common/`：大會共用文件（競賽主機使用手冊 `2024 CAD Contest Competition Host software_20240423.pdf`、繳交規則 `Final Test Submission Guideline(20240820).pdf`）。
- `MANIFEST.tsv`：官網 28 個 Drive 檔案的名稱、大小、連結、存放位置、SHA-256、核對方式。
- `SHA256SUMS`：這個 repo 每個檔案的 SHA-256，用 `sha256sum -c SHA256SUMS` 核對。
