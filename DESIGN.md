# DESIGN.md — AI Air Doctor 系統設計與開發移交規範文件

> **專案名稱**：AI Air Doctor: 結合 IoT 空品數據與環境醫學知識的個人化空氣品質健康代理人  
> **英文名稱**：AI Air Doctor: A Domain AI Agent for Personalized Air-Quality Health Advisory Integrating IoT Sensing and Environmental Medicine Knowledge  
> **專案狀態**：DIC 4 論文投稿與 OpenSpec 規範階段 (IEEE Conference Draft & OpenSpec Integration)  
> **指導教授**：陳煥 教授 (Prof. Huan Chen)  
> **開發團隊**：7115093066_楊禾睿、7115093063_徐崇皓、7115064183_謝秉樺、7115064202_譚人傑  
> **課程**：物聯網與智慧系統應用專題 (Topics on IoT and Smart System Applications)  
> **移交標準**：遵循「標準移交鏈條（Standard Handover Pipeline）」，確保任何後續開發者皆可無縫理解、本機重現、驗證並持續迭代本專題。

---

## 移交導引鏈條（Handover Pipeline Overview）
```text
Problem ──> Requirements ──> Architecture ──> Components ──> Data
  └──> AI/Analytics ──> Domain Knowledge ──> Algorithm ──> Implementation
         └──> How to Run ──> Results & Evaluation
```

---

## 1. Problem（核心問題定義）

空氣污染（PM2.5、O₃、NO₂）已躍升為全球第二大過早死亡風險因子（僅次於高血壓），每年造成全球約 790 萬人死亡。在台灣，西半部尤其是中南部地區，秋冬季節受中央山脈背風渦流阻擋擴散與境外冷高壓季風傳輸雙重影響，PM2.5 日均濃度頻繁突破紅害警戒，對全台超過 200 萬氣喘患者、慢性阻塞性肺病（COPD）長者及孕幼族群造成嚴峻健康威脅。

然而，現有解決方案存在三大核心斷層：
1. **數值與行動脫節**：政府測站與現存 App 僅廣播抽象的 AQI 數值或顏色，未與個人疾病（氣喘、COPD、心血管疾病）與生活作息（晨跑、通勤、通風開窗）連動。
2. **純模型無語意**：學術界預測模型多為純黑盒子數值回歸（如 LSTM、Transformer），僅輸出孤立數值矩陣，一般大眾無法理解預測數字背後的氣象成因。
3. **通用 AI 醫療幻覺**：通用 LLM 缺乏即時在地 IoT 數據感知能力，且缺乏臨床醫學約束，極易捏造錯誤之防護偏方或民間迷思。

**本專題核心定位**：打造一個「懂領域、會取資料、能預測、有依據」的 Domain AI Agent。

---

## 2. Requirements（系統需求規範與 OpenSpec 追溯）

本系統需求嚴格對應 `openspec/changes/ai-air-doctor-proposal/specs/` 中定義之標準規格：

### 2.1 功能性需求（Functional Requirements）
* **FR-1 (即時多源空間感知 - `REQ-DAT-01`)**：支援根據使用者輸入之經緯度或地標名稱，自動調取方圓 3 公里內台灣環境部標準測站與民生公共物聯網（Civil IoT）微型感測器之最新即時數值（延遲 $\le 800$ ms）。
* **FR-2 (前瞻 24 小時時序預測 - `REQ-FCST-01`)**：提供目標地點未來 1 至 24 小時之逐時 PM2.5 濃度預測與 95% 信賴區間，24h RMSE 預期較 Persistence 基準提升 $> 30\%$。
* **FR-3 (大氣氣象成因歸因 - `REQ-SHAP-01`)**：透過 TreeSHAP 演算法動態產出氣象成因分析（逆溫層滯留、弱風累積、境外傳輸），轉譯為自然語言解釋。
* **FR-4 (動態生理暴露評級 - `REQ-MED-01`)**：依據使用者健康檔案（年齡、氣喘/COPD病史）與活動強度換氣係數（$\omega_{\text{activity}} = 1.0 \sim 1.8$），換算個體吸收暴露量，並對齊 WHO 2021 與台灣 AQI 雙軌安全門檻。
* **FR-5 (醫療反思安全護欄 - `REQ-SAFE-01`)**：整合 ChromaDB 檢索臨床醫學知識，輸出建議必須強制附帶資料來源與醫學指引出處，不符標準者自動觸發反思重新生成，醫療建議幻覺率壓制在 $< 3\%$。

### 2.2 非功能性需求（Non-Functional Requirements）
* **NFR-1 (響應延遲)**：端到端對話串流首字延遲 $\le 1.5$ 秒，完整決策報告生成 $\le 5.0$ 秒。
* **NFR-2 (容錯與離線機制)**：若政府 OpenAPI 連線超時（$> 3.0$ s），系統自動降級讀取 SQLite 本機最近有效快取，並主動提示使用者標註「離線快取數據」。
* **NFR-3 (隱私安全)**：個人健康檔案（病史、年齡）僅保存在本機 SQLite，嚴禁未去識別化上傳至外部日誌。

---

## 3. Architecture（八大模組架構）

系統依據八步式架構嚴格解耦，採用分層模組化設計：

```text
① User Scenario ──> ② Query & Health Profile ──> ③ Planner & Reasoning Agent (ReAct)
                                                     ├── ④ Data Acquisition (MOENV + Civil IoT)
                                                     ├── ⑤ Analytics Engine (XGBoost + LSTM + SHAP)
                                                     └── ⑥ Domain Knowledge (ChromaDB RAG)
                                                           └── ⑦ Decision & Recommendation
                                                                 └── ⑧ Output & Interaction
```

```mermaid
flowchart TB
    subgraph Layer1["① Client & Interaction Layer"]
        UI["Streamlit 響應式儀表板 / LINE Bot 官方帳號"]
    end

    subgraph Layer2["② Gateway & Profiling Layer"]
        GW["FastAPI Gateway"]
        U_DB[("SQLite: User Profiles & Session Cache")]
    end

    subgraph Layer3["③ Reasoning Core (LangGraph)"]
        AGENT["Planner & Reasoning Agent (ReAct State Machine)"]
        GUARD["Citation & Safety Verification Guardrail"]
    end

    subgraph Layer4["④ Tool Execution Layer"]
        T_AQ["Tool: get_realtime_aq"]
        T_WX["Tool: get_weather"]
        T_FC["Tool: forecast_pm25"]
        T_KB["Tool: search_health_kb"]
    end

    subgraph Layer5["⑤ Analytics & Storage Layer"]
        EXT_API[("環境部 & 氣象署 OpenAPI")]
        ML_ENG["XGBoost / LSTM 推論引擎 + SHAP"]
        V_DB[("ChromaDB: WHO & AQI 醫學向量庫")]
    end

    UI <--> GW
    GW <--> U_DB
    GW <--> AGENT
    AGENT <--> T_AQ & T_WX & T_FC & T_KB
    T_AQ & T_WX <--> EXT_API
    T_FC <--> ML_ENG
    T_KB <--> V_DB
```

---

## 4. Components（各子組件規格）

| 組件編號 | 組件名稱 | 核心職責 | 關鍵技術 / 函式庫 | 驗證標準 |
| :---: | :--- | :--- | :--- | :--- |
| **C-1** | `AgentOrchestrator` | 狀態機流程控制、意圖識別、Tool 調用與 Guardrail 循環 | LangGraph, LangChain-Core | 支援並行 Tool 呼叫，反思循環不超過 2 次 |
| **C-2** | `MeteoDataCollector` | 串接環境部與氣象署 OpenAPI，進行空間最近鄰測站匹配 | `requests`, `geopy`, `tenacity` | API 逾時 3s 自動切換本機 SQLite 快取 |
| **C-3** | `AeroForecastEngine` | 載入 XGBoost/LSTM 權重，進行特徵工程與 24h 時序預測 | `xgboost`, `torch`, `scikit-learn` | 推論時間 $< 50$ ms，24h RMSE 改善 $> 30\%$ |
| **C-4** | `SHAPExplainer` | 計算各氣象特徵之 Shapley 貢獻值，轉譯為大氣診斷語意 | `shap`, `numpy` | 輸出 Top-3 關鍵因子自然語言解釋 |
| **C-5** | `MedicalRAGRetriever`| 依據活動與疾病關鍵字檢索向量庫中最佳防護指引 | `chromadb`, `sentence-transformers` | Top-3 檢索 Recall $\ge 90\%$ |
| **C-6** | `SafetyGuardrail` | 強制驗證回答內包含數據來源與引用標註，過濾醫療偽建議 | 自建規則引擎 + LLM 反思模組 | 幻覺率壓制在 $< 3\%$ |

---

## 5. Mathematical Formulations（數學公式與修訂驗證）

### 5.1 正交風向向量分解（度數轉弧度修正）
大氣擴散動力學中，風向正交分解為東西向分量 $u$ 與南北向分量 $v$。環境部與氣象署觀測角度 $\theta_{\text{deg}}$ 為度數（$0^\circ \le \theta_{\text{deg}} < 360^\circ$），**必須先轉為弧度**：

$$\theta_{\text{rad}} = \theta_{\text{deg}} \times \left(\frac{\pi}{180}\right)$$

$$u = -ws \cdot \sin(\theta_{\text{rad}})$$

$$v = -ws \cdot \cos(\theta_{\text{rad}})$$

*其中 $ws$ 為風速 ($m/s$)。正 $u$ 代表西風吹向東，正 $v$ 代表南風吹向北。若未進行弧度轉換，電腦三角函數會將度數當成弧度計算，導致特徵完全錯誤。*

### 5.2 微型感測器高濕潮解校正
光散射感測器在相對濕度 $RH > 70\%$ 時，吸水性氣膠顆粒膨脹（Hygroscopic Growth）導致讀數虛高。校正公式如下：

$$PM_{2.5, \text{calibrated}} = \frac{PM_{2.5, \text{raw}}}{1 + 0.25 \cdot \left(\frac{RH}{100 - RH}\right)^{1.05}}$$

### 5.3 動態有效暴露劑量模型
人體微粒沉積總量取決於環境濃度、暴露時間與呼吸換氣量：

$$D_{\text{eff}} = C_{\text{PM2.5}} \times \omega_{\text{activity}} \times \left(\frac{t_{\text{exposure}}}{60}\right)$$

*係數標定說明*：
- $\omega_{\text{activity}} = 1.00$：室內靜態休息 / 辦公
- $\omega_{\text{activity}} = 1.35$：輕度戶外散步 / 通勤
- $\omega_{\text{activity}} = 1.80$：戶外慢跑 / 有氧運動（以 30--60 分鐘有氧運動對照全天時間加權生理基準）

---

## 6. Core Algorithms（核心演算法虛擬碼）

### Algorithm 1: AI Air Doctor 主代理人推理調度演算法
```text
Algorithm 1: AI Air Doctor Reasoning and Advisory Pipeline
Input : User query string Q, User profile record U
Output: Verified advisory report R, Risk level score S, Citation list C
01: Initialize context buffer B ← ∅
02: (location, target_time, activity) ← LLM_EntityExtractor(Q)
03: user_group ← U.medical_condition  // e.g., Asthma, COPD, Healthy
04: activity_weight ← LookupActivityFactor(activity)  // e.g., Running: 1.8, Rest: 1.0
05: if target_time ≤ CurrentTimestamp() + 1 hour then
06:     raw_aq ← Tool_FetchRealtimeAQ(location)
07:     raw_wx ← Tool_FetchRealtimeWeather(location)
08:     aq_calibrated ← CalibrateMicroSensor(raw_aq, raw_wx.humidity)
09:     pm25_val ← aq_calibrated.pm25
10:     shap_explanations ← "Direct Real-time Observation"
11: else
12:     features ← BuildLagAndMeteoFeatures(location, horizon=target_time)
13:     (pm25_val, conf_interval) ← Tool_RunForecastModel(features)
14:     shap_explanations ← Tool_RunSHAPExplainer(features)
15: end if
16: effective_dose ← pm25_val * activity_weight
17: threshold ← GetDynamicThreshold(user_group)  // WHO 2021 (15 ug/m3) or National AQI
18: S ← ComputeRiskLevel(effective_dose, threshold)
19: knowledge_docs ← Tool_RAGSearch(query=activity, condition=user_group, risk=S, top_k=3)
20: R_candidate ← LLM_Synthesize(Q, pm25_val, S, shap_explanations, knowledge_docs, U)
21: citations_valid ← CheckEvidenceGuardrail(R_candidate, knowledge_docs)
22: if citations_valid is False then
23:     R_candidate ← LLM_SelfRefine(R_candidate, knowledge_docs, mode="strict_citations")
24: end if
25: R ← FormatResponseWithDisclaimers(R_candidate)
26: C ← ExtractSourceMetadata(knowledge_docs, location)
27: return (R, S, C)
```

### Algorithm 2: 多源氣象時序特徵工程與混合預測模型訓練演算法
```text
Algorithm 2: Spatio-Temporal Air Quality Forecasting Pipeline
Input : Historical station dataset D (2022–2025), Forecasting horizon H = 24 hours
Output: Trained multi-output forecast model M_best, Evaluated metrics dict E
01: D_clean ← ImputeMissingData(D, method="KNN_Spatiotemporal", k=5)
02: D_clean ← FilterHumidityAnomalies(D_clean, threshold_RH=95%)
03: Feature_Matrix F ← ∅
04: for each timestamp t in D_clean do
05:     theta_rad ← D_clean[t].wind_dir * (π / 180.0)  // Verified degree-to-radian conversion
06:     u_wind ← -1.0 * D_clean[t].wind_speed * sin(theta_rad)
07:     v_wind ← -1.0 * D_clean[t].wind_speed * cos(theta_rad)
08:     lags ← ExtractLags(D_clean.pm25, t, window=[1, 2, 3, 6, 12, 24])
09:     diurnal ← [sin(2 * π * t.hour / 24), cos(2 * π * t.hour / 24)]
10:     inversion_pot ← D_clean[t].temp_surface - D_clean[t].temp_dewpoint
11:     F.append([lags, u_wind, v_wind, diurnal, inversion_pot, D_clean[t].RH])
12: end for
13: (F_train, F_test) ← TimeBasedRollingSplitWithEmbargo(F, split_date="2025-01-01", embargo=24)
14: M_baseline ← FitPersistenceModel(F_train)
15: M_xgb ← TrainXGBoostRegressor(F_train, objective="reg:squarederror", n_estimators=500)
16: M_lstm ← TrainLSTMSequenceModel(F_train, seq_length=24, hidden_units=128)
17: E_base ← EvaluateMetrics(M_baseline, F_test)
18: E_xgb ← EvaluateMetrics(M_xgb, F_test)
19: E_lstm ← EvaluateMetrics(M_lstm, F_test)
20: M_best ← SelectBestModelByRMSE(E_base, E_xgb, E_lstm)
21: return (M_best, {E_base, E_xgb, E_lstm})
```

---

## 7. How to Run & Verify（本機執行與驗證指南）

### 7.1 環境需求
- OS: Windows 10/11, Linux, or macOS
- Python 3.11+
- Node.js & npm (for OpenSpec CLI)

### 7.2 OpenSpec 驗證
```powershell
# 1. 檢視目前所有 OpenSpec 變更與規範
openspec list

# 2. 驗證 ai-air-doctor-proposal 規格與任務（確認 0 錯誤）
openspec validate ai-air-doctor-proposal

# 3. 檢視工件完成度進度
openspec status --change ai-air-doctor-proposal
```

### 7.3 論文 PDF 編譯與重新生成
```powershell
# 執行 Python 論文編譯腳本，直接生成修改前與修改後兩份 PDF
python scripts/build_papers.py
```
輸出檔案：
- `paper/before_fix/AI_Air_Doctor_Draft_Before_Fix.pdf` (修改前 / 壞的)
- `paper/after_fix/AI_Air_Doctor_Draft_After_Fix.pdf` (修改後 / 好的)

---

## 8. Results & Evaluation（實驗規劃與預期指標）

| 編號 | 實驗名稱 | 資料集與測試對象 | Baseline 基準 | 評估指標 | 預期達標成果 (Strictly Aligned) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **E1** | 24h PM2.5 預測效能 | 台灣環境部 2022–2025 歷史觀測數據 (2025 盲測) | 1. Persistence 基準<br>2. 多元線性回歸 | MAE, RMSE, Pearson $R^2$ (1h, 6h, 24h) | 24h RMSE 較基準提升 $> 30\%$, 6h $R^2 \ge 0.82$ |
| **E2** | 醫療處方正確性與安全性 | 30 組臨床醫師審核之真實病例問答 (氣喘/COPD/孕幼) | 1. 無工具 GPT-4o<br>2. 純 RAG 無預測系統 | 1. 醫學指引對齊率 (%)<br>2. 偽建議與幻覺率 (%) | 幻覺率壓制在 $< 3\%$, 臨床指引對齊率 $\ge 95\%$ |
| **E3** | 成因可解釋性專家評核 | 10 場台灣秋冬紅害事件 (逆溫/境外/光化) | 無 SHAP 解釋之純文字預測 | 氣象專家歸因評分 (1–5 Likert) | 專家吻合度達 $\ge 4.5 / 5.0$ 分 |
| **E4** | 系統端到端延遲與可用性 | 100 次並行自然語言壓力測試 | 純雲端無快取系統 | 1. 響應延遲 (Latency)<br>2. 易用性評分 (SUS) | 95% 請求 $\le 5$ 秒內完成, SUS 評分 $\ge 80$ |
