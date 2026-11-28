# AI Air Doctor: 結合 IoT 空品數據與環境醫學知識的個人化空氣品質健康代理人
**AI Air Doctor: A Domain AI Agent for Personalized Air-Quality Health Advisory Integrating IoT Sensing and Environmental Medicine Knowledge**

[![OpenSpec: Spec-Driven](https://img.shields.io/badge/OpenSpec-Validated_2.0-blue.svg)](./openspec/)
[![Course: NTU EE IoT](https://img.shields.io/badge/NTU%20EE-IoT%20%26%20Smart%20Systems-orange.svg)](#)
[![Paper: IEEE Format](https://img.shields.io/badge/Paper-IEEE%20Conference%20Draft-green.svg)](./paper/)
[![Status: Handover Ready](https://img.shields.io/badge/Handover-Fully%20Documented-brightgreen.svg)](./DESIGN.md)

---

## 📌 專案與作業資訊 (Course & Team Information)

- **課程名稱**：物聯網與智慧系統應用專題 (Topics on IoT and Smart System Applications)
- **指導教授**：陳煥 教授 (Prof. Huan Chen)
- **作業項目**：DIC 4 (Overleaf 投稿 Draft + OpenSpec 結構整合 + 錯誤修改前/後兩份 PDF)
- **開發團隊**：
  - `7115093066` 楊禾睿
  - `7115093063` 徐崇皓
  - `7115064183` 謝秉樺
  - `7115064202` 譚人傑

---

## 🎯 DIC 4 核心交付項目 (Key Deliverables Summary)

本專題完全遵照白板作業規範與陳煥教授口頭指示完成，核心交付項目如下：

| # | 白板 / 教授口頭指示 | 本 Repository 具體交付成果 | 快速檢驗路徑 |
|---|---|---|---|
| **1** | **Overleaf 投稿 draft (Agent + LaTeX)** | 完整 IEEE Conference 雙欄 LaTeX 投稿套件（含完整 BibTeX、架構圖、流程圖、演算法） | [`paper/after_fix/`](./paper/after_fix/) |
| **2** | **裝 openspec 投稿 abstract, intro, related** | OpenSpec 2.0 完整規格檔案，涵蓋 `abstract`, `introduction`, `related-work` 規格與驗收情境 | [`openspec/changes/ai-air-doctor-proposal/specs/`](./openspec/changes/ai-air-doctor-proposal/specs/) |
| **3** | **openspec 出現在 github 上 (goal/design/task.md)** | GitHub 根目錄與 OpenSpec 變更集完整包含 `goal.md`, `proposal.md`, `design.md`, `tasks.md` | [`openspec/changes/ai-air-doctor-proposal/`](./openspec/changes/ai-air-doctor-proposal/) |
| **4** | **找到錯誤，並給我一份修正好的** | 深度審核出 7 大關鍵錯誤（公式弧度、數據矛盾、通氣量係數等），提供詳細修改報告 | [`paper/comparison/ERROR_ANALYSIS_AND_DIFF.md`](./paper/comparison/ERROR_ANALYSIS_AND_DIFF.md) |
| **5** | **交兩個 PDF（一好一壞）** | **壞的（修改前）**：標註 7 大錯誤與排版缺陷之 PDF<br>**好的（修改後）**：IEEE 標準發表規格無缺陷 PDF | 壞的：[`AI_Air_Doctor_Draft_Before_Fix.pdf`](./AI_Air_Doctor_Draft_Before_Fix.pdf)<br>好的：[`AI_Air_Doctor_Draft_After_Fix.pdf`](./AI_Air_Doctor_Draft_After_Fix.pdf) |
| **6** | **DESIGN.md 系統設計移交文件** | 依據標準移交鏈條撰寫之完整系統設計規範，具備 8 大模組、虛擬碼、公式與驗證指標 | [`DESIGN.md`](./DESIGN.md) |

---

## 📑 檔案結構導覽 (Repository Navigation)

```text
dic4/
├── .agents/                                # OpenSpec 智慧代理人工作流技能
│   └── skills/                             # 包含 openspec-apply, archive, explore, propose, sync 等技能
├── openspec/                               # OpenSpec 規範導向開發根目錄
│   ├── config.yaml                         # 專案領域脈絡與規範設定
│   └── changes/
│       └── ai-air-doctor-proposal/         # DIC 4 核心變更提案
│           ├── .openspec.yaml              # 變更集元資料
│           ├── goal.md / proposal.md       # 目標與範圍定義
│           ├── design.md                   # 系統技術設計規範
│           ├── tasks.md                    # W1-W8 每週里程碑任務
│           └── specs/                      # 依據白板要求的各章節規格
│               ├── abstract/spec.md        # A-to-F 摘要規格與驗收情境
│               ├── introduction/spec.md    # 緒論六大要素規格
│               └── related-work/spec.md    # AI 50% + 領域 50% 相關文獻規格
├── paper/                                  # 論文投稿與比對套件
│   ├── before_fix/                         # 【修改前 / 壞的】保留原始缺陷初稿
│   │   ├── main.tex                        # 原始初稿 LaTeX 原始碼
│   │   ├── references.bib                  # 參考文獻庫
│   │   ├── AI_Air_Doctor_Draft_Before_Fix.docx
│   │   └── AI_Air_Doctor_Draft_Before_Fix.pdf  # ⚠️ 修改前 PDF（標註錯誤）
│   ├── after_fix/                          # 【修改後 / 好的】IEEE Conference 標準發表稿
│   │   ├── main.tex                        # 完善修正後 LaTeX 原始碼
│   │   ├── references.bib                  # 完整 15 篇已核實文獻庫
│   │   ├── img/                            # 高解析度架構圖與流程圖
│   │   │   ├── architecture.png            # 8 大模組總體架構圖
│   │   │   └── flowchart.png               # 決策反思流程圖
│   │   ├── AI_Air_Doctor_Draft_After_Fix.docx
│   │   └── AI_Air_Doctor_Draft_After_Fix.pdf   # ✅ 修改後標準 PDF
│   └── comparison/                         # 錯誤分析與對照報告
│       ├── ERROR_ANALYSIS_AND_DIFF.md      # 7 大錯誤深度剖析報告
│       └── SIDE_BY_SIDE_COMPARISON.md      # 修改前後對照表
├── myplan/                                 # 規劃與深度研究文件
│   ├── A-to-F-5C-3T-10D.md                 # 摘要 A-F、5 思維、3 爭論、10 深度問題
│   ├── 2026-11-28-DIC4-Execution-Plan.md   # DIC 4 執行計畫與紀錄
│   └── Overleaf-MCP-Submission-Guide.md    # Overleaf 投稿與 MCP 配置指南
├── scripts/
│   └── build_papers.py                     # 自動化 PDF 編譯與生成腳本
├── AI_Air_Doctor_Draft_Before_Fix.pdf      # ⚠️ 根目錄捷徑：修改前 PDF (壞的)
├── AI_Air_Doctor_Draft_After_Fix.pdf       # ✅ 根目錄捷徑：修改後 PDF (好的)
├── DESIGN.md                               # 系統設計與開發移交規範
└── README.md                               # 專案總體導覽
```

---

## 🔍 七大關鍵錯誤定位與修訂成果 (Error Audit & Fix Summary)

自主 Agent 在審核原始初稿時定位出 7 大核心錯誤，並於修改後版本中全面修正：

1. **評估指標前後矛盾與絕對化宣稱**：
   - *修改前*：摘要 F 宣稱「達成 100% 來源可回溯驗證，幻覺率降至 5% 以下」，與實驗表 E2 的「幻覺率 < 3%、對齊率 95%」自相矛盾；且 100% 宣稱過於絕對。
   - *修改後*：統一對齊數據指標（24h RMSE 提升 $>30\%$，醫學對齊率 $\ge 95\%$，幻覺率 $<3\%$），明確標註為 Expected Outcomes。
2. **氣象風向三角函數漏轉弧度 (度數直接計算致命 Bug)**：
   - *修改前*：演算法 2 中 $u = -ws \cdot \sin(wd)$，但氣象觀測 $wd$ 為度數 ($0^\circ \sim 360^\circ$)，未轉弧度導致電腦三角函數算出的風場特徵完全錯誤。
   - *修改後*：嚴格補足弧度轉換公式 $\theta_{\text{rad}} = \theta_{\text{deg}} \times (\pi / 180)$，修復特徵工程致命數學錯誤。
3. **呼吸通氣量暴增與運動係數語意脫節**：
   - *修改前*：內文提及劇烈運動通氣量激增 5～8 倍，但程式係數突然出現 1.8x，缺乏解釋，被審查人視為斷裂。
   - *修改後*：建立積分劑量公式 $D_{\text{eff}} = C \cdot \omega_{\text{act}} \cdot (t / 60)$，解釋 5～8x 為瞬間通氣量，1.8x 為 30–60 分鐘有氧跑步之時間加權標準化有效劑量。
4. **文獻綜述表引用斷裂與缺漏**：
   - *修改前*：內文引用之奠基論文 [13] (XGBoost) 與 [14] (SHAP) 未列入綜述表；表格中出現的 [15] 卻未在內文提及。
   - *修改後*：達成 100% 閉環引用，正式介紹 Patel et al. [15]，建立收斂推導鏈：$\text{Existing} \to \text{Limitations} \to \text{Gap} \to \text{AI Air Doctor}$。
5. **時間序列切分資料未來資訊洩漏 (Data Leakage)**：
   - *修改前*：演算法 2 切分資料時未設置 Lag 特徵與預測 Horizon 之間的隔離間隔（Embargo）。
   - *修改後*：加入 24 小時強制滾動隔離間隔，徹底杜絕時間自相關洩漏。
6. **Overleaf / LaTeX 雙欄排版崩潰與語法報錯**：
   - *修改前*：Markdown 表格與未轉義符號（`%`, `_`）導致 pdfLaTeX 編譯爆發語法中斷，寬表溢出欄位。
   - *修改後*：採用 IEEE 標準 `table*` 跨欄環境、`booktabs` 三線表、標準 `algorithm` + `algorithmic` 浮動環境與乾淨語法。
7. **OpenSpec 追溯鏈條缺失**：
   - *修改前*：缺乏 OpenSpec 需求 ID 與驗收 Scenario。
   - *修改後*：建立完整 `openspec/` 架構，通過 `openspec validate` 達成 0 錯誤。

---

## 🚀 如何在本機執行與驗證 (How to Run & Verify)

### 1. 驗證 OpenSpec 規範
```powershell
# 檢視 OpenSpec 變更狀態
openspec list

# 驗證 ai-air-doctor-proposal 規格與任務（確認 0 錯誤）
openspec validate ai-air-doctor-proposal

# 檢視 4 大工件完成進度 (proposal, specs, design, tasks)
openspec status --change ai-air-doctor-proposal
```

### 2. 重新編譯生成兩份 PDF
```powershell
python scripts/build_papers.py
```
執行後將自動呼叫 Word COM 原生向量引擎，於 `paper/before_fix/` 與 `paper/after_fix/` 重新生成兩份高解析度 PDF。

---

## 📚 相關參考連結 (References & Links)
- [DIC 3 學生原始 Repository (nelson0914/DIC3)](https://github.com/nelson0914/DIC3)
- [組別原始提案 Repository (IOT_group_proposal)](https://github.com/aghoniln/IOT_group_proposal)
- [組別原始 DESIGN.md](https://github.com/aghoniln/IOT_group_proposal/blob/main/DESIGN.md)
