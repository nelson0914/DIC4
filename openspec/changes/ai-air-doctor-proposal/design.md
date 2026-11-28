# Design Specification: AI Air Doctor Domain AI Agent

> **Change ID:** `ai-air-doctor-proposal`  
> **Status:** Draft / Active  
> **System Architecture:** 8-Module Autonomous ReAct Agent Pipeline  
> **Target Platform:** Python 3.11+, LangGraph, FastAPI, ChromaDB, XGBoost, PyTorch, Streamlit  

---

## 1. System Architecture Overview

AI Air Doctor is an end-to-end Domain AI Agent designed to translate multi-source atmospheric data into personalized health guidance. The system strictly organizes its data flow into eight interconnected modules:

```mermaid
flowchart TB
    subgraph S1["① User & Application Scenario"]
        U1["Asthma / COPD Patients"]
        U2["Outdoor Runners & Athletes"]
        U3["Schools & Vulnerable Groups"]
    end

    subgraph S2["② Query & Input Processing"]
        NLP["Natural Language Query Parser"]
        DB_U[("SQLite Local Health Profile")]
    end

    subgraph S3["③ Planner & Reasoning Agent (ReAct)"]
        CORE["LangGraph State Coordinator"]
        GUARD["Reflective Verification Guardrail"]
    end

    subgraph S4["④ Multi-Source Data Acquisition"]
        API_EPA["MOENV OpenAPI (National Standards)"]
        API_IOT["Civil IoT SensorThings (AirBox Network)"]
        API_CWA["CWA Weather OpenAPI (Wind & Humidity)"]
    end

    subgraph S5["⑤ Analytics & Forecasting Engine"]
        FEAT["Orthogonal Wind & Lag Feature Pipe"]
        MODELS["XGBoost + LSTM 24h Regressor"]
        SHAP["SHAP Attribution Explainer"]
    end

    subgraph S6["⑥ Domain Knowledge Integration"]
        VEC_DB[("ChromaDB Vector Store")]
        DOC_WHO["WHO 2021 Global Air Guidelines"]
        DOC_AQI["Taiwan MOENV AQI Health Standards"]
        DOC_MED["Pulmonology & Allergic Guidelines"]
    end

    subgraph S7["⑦ Decision & Recommendation Synthesis"]
        DOSE["Dynamic Dose Assessment Engine"]
        THRESH["Dual Threshold Risk Engine"]
    end

    subgraph S8["⑧ Output & Interaction Layer"]
        UI_WEB["Streamlit Interactive Dashboard"]
        UI_BOT["LINE Messaging Official Bot"]
        EVID["Verifiable Station & Paper Citations"]
    end

    S1 --> S2
    S2 --> S3
    S3 <--> S4
    S3 <--> S5
    S3 <--> S6
    S3 --> S7
    S7 --> S8
```

---

## 2. Mathematical Formulations & Algorithmic Corrections

### 2.1 Atmospheric Wind Vector Decomposition (Corrected)

In raw station outputs, wind direction $\theta_{deg}$ is provided in degrees ($0^\circ \le \theta_{deg} < 360^\circ$). Standard trigonometric functions require radian input. The orthogonal meteorological wind vector components $(u, v)$ represent eastward and northward wind velocity:

$$\theta_{rad} = \theta_{deg} \times \frac{\pi}{180}$$

$$u = -ws \cdot \sin(\theta_{rad})$$

$$v = -ws \cdot \cos(\theta_{rad})$$

*Where $ws$ is scalar wind speed ($m/s$). A positive $u$ denotes wind blowing from the west toward the east; a positive $v$ denotes wind blowing from the south toward the north.*

### 2.2 Micro-Sensor Hygroscopic Growth Correction

Low-cost optical particle sensors overestimate PM2.5 in humid conditions ($RH > 70\%$) due to deliquescent water droplet scattering. The calibrated PM2.5 concentration is computed as:

$$PM_{2.5, calibrated} = \frac{PM_{2.5, raw}}{1 + a \cdot \left(\frac{RH}{100 - RH}\right)^b}$$

Where $a = 0.25, b = 1.05$ are empirical coefficients fitted against collocated MOENV reference beta-attenuation monitors (BAM).

### 2.3 Dynamic Effective Exposure Dose

Unlike ambient concentration alone, biological burden is mediated by pulmonary ventilation rate during exercise:

$$D_{eff} = C_{PM2.5} \times \omega_{activity} \times \left(\frac{t_{exposure}}{60}\right)$$

Where:
- $\omega_{activity} = 1.0$ (Sedentary / Indoor rest)
- $\omega_{activity} = 1.35$ (Brisk walking / Light outdoor commute)
- $\omega_{activity} = 1.80$ (Jogging / Intensive aerobic training)

*Note on Physiological Alignment:* While instantaneous tidal volume and respiratory rate surge 5–8$\times$ during peak anaerobic exertion, aerobic jogging over a 30–60 minute session yields an integrated effective ventilation multiplier of $1.8\times$ compared to the 24-hour time-weighted baseline.

### 2.4 Risk Threshold Matrix

| Vulnerability Tier | 24-Hour Benchmark | Advisory Action at $PM_{2.5} \ge 15\,\mu g/m^3$ | Advisory Action at $PM_{2.5} \ge 35.5\,\mu g/m^3$ |
|---|---|---|---|
| **Tier 1: High Risk (Asthma, COPD, Infants)** | WHO 2021 ($15\,\mu g/m^3$) | Restrict outdoor aerobic exercise; close windows | Mandatory N95 respirator; HEPA continuous filtration |
| **Tier 2: Moderate Risk (Elderly, Pregnant)** | Hybrid ($25\,\mu g/m^3$) | Caution for outdoor running; monitor symptoms | Move workouts indoors; seal living spaces |
| **Tier 3: General Population** | MOENV Standard ($35.5\,\mu g/m^3$) | Normal activities permitted | Reduce intense prolonged outdoor exertion |

---

## 3. Module Specifications & Interfaces

### C-1: Agent Orchestrator (LangGraph Core)
- **Role:** Coordinates the ReAct execution graph. Parses user intents, dispatches tool execution, and inspects candidate responses against guardrails.
- **State Schema:**
  ```python
  class AgentState(TypedDict):
      query: str
      user_profile: dict
      extracted_entities: dict
      realtime_aq: dict
      forecast_data: list
      retrieved_guidelines: list
      candidate_advisory: str
      verification_passed: bool
      retry_count: int
      final_response: dict
  ```

### C-2: MeteoDataCollector
- **Role:** Ingests live data from MOENV (85 standard stations), Civil IoT (12,000+ AirBox nodes), and CWA.
- **Failover:** If network response latency exceeds 3.0s, falls back to local SQLite cache (`offline_mode = True`).

### C-3: AeroForecastEngine & SHAP Explainer
- **Role:** Generates 24-hour hourly forecasts using a hybridized pipeline:
  - Fast-inference gradient boosted trees (`xgboost.XGBRegressor`)
  - Sequence-dependent bidirectional LSTM (`torch.nn.LSTM`)
- **Interpretability:** Evaluates TreeSHAP values for each lag and weather variable:
  $$\phi_i(f, x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!(|F| - |S| - 1)!}{|F|!} (f_x(S \cup \{i\}) - f_x(S))$$
  Explains whether high pollution is caused by nocturnal radiation inversion ($\Delta T_{dew} < 2^\circ C$), stagnation ($ws < 1.0\,m/s$), or regional advection.

### C-4: MedicalRAGRetriever
- **Role:** Vectorized index over WHO 2021 guidelines, Taiwan thoracic medicine guidelines, and ASHRAE ventilation protocols in ChromaDB using `text-embedding-3-small` / `paraphrase-multilingual-mpnet-base-v2`.

### C-5: SafetyGuardrail & Fact-Checking Filter
- **Role:** Enforces two hard constraints before any advice reaches the user:
  1. **Source Grounding:** Every specific numerical claim or medical instruction must possess an extractable citation link to an MOENV station ID or WHO/Thoracic guideline section.
  2. **Medical Disclaimer:** Appends non-negotiable legal disclaimer regarding clinical consultation.

---

## 4. Requirement-to-Module Traceability Matrix

| Requirement ID | Description | Primary Module | Secondary Module | Test Verification |
|---|---|---|---|---|
| `REQ-ABS-01` | A-to-F Consistent Narrative | ①, ③ | ⑧ | Abstract checklist |
| `REQ-DAT-01` | Multi-Source IoT Ingestion | ④ Data Acq | ⑤ Analytics | API mocking & latency tests |
| `REQ-FCST-01`| 24h Horizon Forecast | ⑤ Analytics | ③ Planner | Time-series test set RMSE |
| `REQ-SHAP-01`| Dynamic Atmospheric Attribution | ⑤ Analytics | ⑧ Output | SHAP summary consistency |
| `REQ-MED-01` | Evidence-Based RAG Retrieval | ⑥ Domain | ③ Planner | RAG recall@3 benchmark |
| `REQ-SAFE-01`| Citation & Disclaimer Guardrail | ③ Planner | ⑧ Output | Regex & LLM reflection test |
