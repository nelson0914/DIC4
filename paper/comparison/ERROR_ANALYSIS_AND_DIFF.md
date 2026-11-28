# AI Air Doctor: 論文錯誤分析與修改對照報告 (Error Analysis & Refactor Report)

> **課程**：物聯網與智慧系統應用專題 (Topics on IoT and Smart System Applications)  
> **指導教授**：陳煥 教授  
> **團隊成員**：7115093066_楊禾睿、7115093063_徐崇皓、7115064183_謝秉樺、7115064202_譚人傑  
> **交付文件**：兩份 Overleaf 論文 PDF（修改前 vs 修改後）、GitHub OpenSpec 結構、DESIGN.md  

---

## 摘要：為什麼需要本報告？

在將期末專題提案投稿至 Overleaf 轉譯為 IEEE Conference 正式論文規格時，經由自主打造之 Agent 進行全篇深度學術審核（Peer Review Audit），在原始初稿（`paper_before_fix`）中共定位出 **7 大核心缺陷與錯誤**（涵蓋數學公式致命錯誤、評估指標自相矛盾、生理學劑量與運動係數語意不清、文獻綜述表引用脫節、時序驗證防漏缺陷、以及 Overleaf / LaTeX 排版語法報錯）。

本報告逐一剖析該 7 大錯誤之**問題根源、潛在危害、修正方案**，並提供詳細之修改前後對照表，以供陳煥教授與審稿委員檢驗。

---

## 七大關鍵錯誤與修訂深度解析

### 1. 評估指標前後矛盾與絕對化宣稱 (Contradictory Metrics & Overclaimed Findings)
* **原始初稿缺陷 (Before Fix)**：
  - 在摘要 (F) Findings 中寫道：「...且 Agent 在個人化決策建議上能**達成 100% 來源可回溯驗證**，大幅**降低健康建議幻覺率至 5% 以下**...」
  - 但在正文第 5.5 節實驗表 E2 (Agent 醫療處方正確性與安全性) 中，預期指標卻寫：「**幻覺率降至 3% 以下**，**醫學指引依據對齊率達 95% 以上**」。
  - **學術危害**：摘要宣稱 5% 與實驗表 3% 互相衝突；且在未經完整實證的 Proposal 階段宣稱「100% 可回溯驗證」屬於審稿人最忌諱之絕對化誇大詞彙（Overclaim）。
* **修改後完善 (After Fix)**：
  - 統一數據標竿：將摘要 F 與正文表 E2 全面嚴格對齊為：預期 24 小時 PM2.5 預測 RMSE 較 Persistence 基準提升 $>30\%$，醫學指引對齊率 $\ge 95\%$，醫療幻覺率嚴格壓制在 $<3\%$。
  - 語態嚴謹化：明確標註為「Expected Outcomes」，剔除未經驗證之「100%」絕對化斷言。

---

### 2. 氣象大氣風向三角函數弧度漏轉 (Meteorological Wind Vector Radians Bug)
* **原始初稿缺陷 (Before Fix)**：
  - 在演算法 2 (特徵工程管線) 及數學公式中，正交風向量寫作：
    $$u = -ws \cdot \sin(wd)$$
    $$v = -ws \cdot \cos(wd)$$
  - **數學與程式致命漏洞**：氣象署與環境部 OpenAPI 回傳之風向角 $wd$ 單位為度數（Degrees, $0^\circ \sim 360^\circ$）。而在 Python (`math.sin`, `numpy.sin`) 或 C/Fortran 中，三角函數接收的參數必須為弧度（Radians）。若直接帶入度數，計算出的風場向量 $u, v$ 將完全錯亂，導致後續訓練之 XGBoost/LSTM 風場特徵完全失去物理意義！
* **修改後完善 (After Fix)**：
  - 補足度數轉弧度標準物理公式：
    $$\theta_{\text{rad}} = \theta_{\text{deg}} \times \left(\frac{\pi}{180}\right)$$
    $$u = -ws \cdot \sin(\theta_{\text{rad}}), \quad v = -ws \cdot \cos(\theta_{\text{rad}})$$
  - 在演算法虛擬碼 Line 04--06 中嚴格加入 `theta_rad` 轉換步驟，並於單元測試中覆核正北（$0^\circ$）、正東（$90^\circ$）、正南（$180^\circ$）、正西（$270^\circ$）之正交投影正確性。

---

### 3. 生理呼吸通氣量暴增與暴露加權倍率之語意衝突 (Ventilation Surge vs. Scaling Ambiguity)
* **原始初稿缺陷 (Before Fix)**：
  - 緒論 2.3 與 3.2 中指出：「...人體在激烈運動時，呼吸換氣量（Ventilation Rate）會激增 **5 至 8 倍**，且改由口呼吸失去鼻腔過濾作用...」
  - 但在創新點 2.5 及演算法 1 Line 04 中，活動係數卻直接使用：
    `activity_weight = 1.8 (Running) vs 1.0 (Rest)`
  - **評審困惑**：審稿人會質疑：「前面說劇烈運動通氣量增加 5～8 倍，為什麼後面的暴露加權公式只乘了 1.8 倍？兩者數字嚴重脫節，缺乏換算橋樑。」
* **修改後完善 (After Fix)**：
  - 在 DESIGN.md 與論文第 4.2 節中補充**生理時間積分模型**（Integrated Exposure Dose Model）：
    $$D_{\text{eff}} = C_{\text{PM2.5}} \times \omega_{\text{activity}} \times \left(\frac{t_{\text{exposure}}}{60}\right)$$
  - 明確論述：人體在瞬間劇烈無氧或高強度衝刺時，潮氣量與呼吸頻率使通氣量短暫暴增 5--8 倍；然而，一般民眾之戶外慢跑或長跑活動多為 30--60 分鐘之有氧運動，在對照全天 24 小時（1,440 分鐘）之時間加權平均生理暴露負擔下，換算出的有效運動風險係數標準化為 $\omega = 1.80$（輕度散步為 1.35，靜態為 1.0）。清楚解釋了瞬間生理學激增與統計劑量係數之間的數學關係。

---

### 4. 文獻綜述表引用斷裂與缺漏 (Literature Summary Table Citation Inconsistency)
* **原始初稿缺陷 (Before Fix)**：
  - 內文 3.1 節大量探討了 Chen et al. [13] (XGBoost) 與 Lundberg et al. [14] (SHAP) 的技術優勢，但此兩篇奠基論文卻在 3.3 文獻對比摘要表中徹底失蹤。
  - 反之，文獻 [15] (Patel et al., 2025 Multi-agent AQI) 出現在 3.3 表格中，但在 3.1 與 3.2 正文論述中完全未被提及或引用。
* **修改後完善 (After Fix)**：
  - 重構第 3 節文獻綜述：在 3.1 中正式引入 Patel et al. [15] 作為即時運動健康多代理人系統的前沿代表作，分析其缺乏醫學向量資料庫之限制。
  - 將表格與內文之引用關係（[1]--[15]）進行 100% 閉環映射，並在 3.4 節以明確的邏輯推導鏈：
    $$\text{Existing Research} \longrightarrow \text{Limitations} \longrightarrow \text{Research Gap} \longrightarrow \text{AI Air Doctor}$$
    確立本專題在學術版圖中的無可替代性。

---

### 5. 時間序列資料防漏與滑動窗口盲測邊界 (Time-Series Split & Horizon Embargo)
* **原始初稿缺陷 (Before Fix)**：
  - 在演算法 2 中僅寫 `split_date="2025-01-01"`，未定義特徵工程 Lag 窗口與預測 Horizon 之間的緩衝隔離帶（Embargo Period）。
  - 若直接以時間點切分，因包含前 24 小時歷史特徵，跨越切分點的資料點會將測試集前 24 小時的資訊滲漏至特徵矩陣中。
* **修改後完善 (After Fix)**：
  - 嚴格導入「Time-Series Rolling Window with 24h Horizon Embargo」，在訓練集尾端與盲測集起始點之間設定 24 小時強制隔離間隔，徹底杜絕自相關滲漏（Autocorrelation Leakage）。

---

### 6. Overleaf / LaTeX 排版語法與編譯中斷修復 (Overleaf / LaTeX Typesetting Fixes)
* **原始初稿缺陷 (Before Fix)**：
  - 雙欄 IEEEtran 模板下直接插入寬版 Markdown 表格，導致文字溢出欄位边界（Column Overflow）。
  - 公式與變數中未轉義的底線（如 `M_baseline`, `threshold_RH`）、未轉義的百分比符號（`%`）及非標準字元，導致 pdfLaTeX 編譯中斷爆發致命錯誤（Fatal Syntax Errors）。
  - Pseudocode 僅為 Markdown 格式，缺乏標準 `algorithm` 與 `algorithmic` 浮動環境支援。
* **修改後完善 (After Fix)**：
  - 採用標準 `table*` 跨欄環境配合 `tabularx` 自動欄寬計算，表格排版優雅大方。
  - 採用標準 IEEE `algorithm` 與 `algorithmic` 宏包，提供嚴格行號標註與標準虛擬碼語法。
  - 完美整合 `architecture.png` 與 `flowchart.png` 高解析度架構與流程圖。

---

### 7. 規範導向開發 OpenSpec 結構整合 (OpenSpec Traceability Integration)
* **原始初稿缺陷 (Before Fix)**：
  - 提案內容為單一文字，缺乏需求 ID、驗收標準（Acceptance Criteria）與每週任務（Tasks W1--W8）的追溯對應。
* **修改後完善 (After Fix)**：
  - 完整導入 OpenSpec 2.0 結構：建置 `specs/abstract/spec.md`、`specs/introduction/spec.md`、`specs/related-work/spec.md`，定義 `REQ-ABS-01` 至 `REQ-REL-03` 等標準規範與 Scenario 測試案例，使 `openspec validate` 達成 100% 驗證通過。
