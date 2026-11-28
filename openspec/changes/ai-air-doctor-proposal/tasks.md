# AI Air Doctor — Implementation Tasks

> **Change ID:** `ai-air-doctor-proposal`  
> **Timeline:** 8 Weeks (W1–W8)  
> **Effort Unit:** Person-Hours (ph)  

---

## W1–W2: Foundation & Data Pipelines (基礎架構與數據管線)

- [ ] T-001: Development Environment & Repository Setup
- [ ] T-002: MOENV & Civil IoT SensorThings API Pipeline
- [ ] T-003: CWA Meteorological Observation Client & Caching
- [ ] T-004: Project Skeleton with 8-Module Architecture
- [ ] T-005: Micro-Sensor Hygroscopic Calibration Filter

### T-001: Development Environment & Repository Setup
| Field | Value |
|---|---|
| **Module** | All (①–⑧) |
| **Hours** | 8 ph |
| **Dependencies** | — |
| **Description** | Initialize Python 3.11+ workspace, requirements (`langgraph`, `fastapi`, `xgboost`, `chromadb`, `torch`, `shap`, `streamlit`), pre-commit hooks, and OpenSpec structure. Configure `.env.example`. |
| **Acceptance Criteria** | `pip install -r requirements.txt` succeeds; OpenSpec CLI validation passes; CI linting active. |

### T-002: MOENV & Civil IoT SensorThings API Pipeline
| Field | Value |
|---|---|
| **Module** | ④ Data Acquisition |
| **Hours** | 12 ph |
| **Dependencies** | T-001 |
| **Description** | Build asynchronous client to query Taiwan MOENV OpenAPI (standard stations) and Civil IoT SensorThings API (AirBox micro-sensors). Support spatial radius querying based on GPS coordinates. |
| **Acceptance Criteria** | Given (lat, lon), returns nearest standard station and top-5 micro-sensors within 3 km in < 800 ms; caches responses for 5 minutes in SQLite. |

### T-003: CWA Meteorological Observation Client & Caching
| Field | Value |
|---|---|
| **Module** | ④ Data Acquisition |
| **Hours** | 10 ph |
| **Dependencies** | T-001 |
| **Description** | Ingest CWA surface weather observations (wind speed, wind direction, temperature, relative humidity, pressure). Compute orthogonal wind vectors $(u, v)$ with degree-to-radian conversion. |
| **Acceptance Criteria** | Returns verified $(u, v)$ wind components; unit tests pass for cardinal directions ($0^\circ, 90^\circ, 180^\circ, 270^\circ$). |

### T-004: Project Skeleton with 8-Module Architecture
| Field | Value |
|---|---|
| **Module** | All (①–⑧) |
| **Hours** | 6 ph |
| **Dependencies** | T-001 |
| **Description** | Implement module package directories: `scenario/`, `input/`, `planner/`, `data/`, `analytics/`, `domain/`, `decision/`, `output/`. Define abstract base interfaces and data models using Pydantic. |
| **Acceptance Criteria** | Module interfaces import cleanly; package passes static type checks with `mypy`. |

### T-005: Micro-Sensor Hygroscopic Calibration Filter
| Field | Value |
|---|---|
| **Module** | ④ Data Acquisition & ⑤ Analytics |
| **Hours** | 8 ph |
| **Dependencies** | T-002, T-003 |
| **Description** | Implement empirical moisture growth calibration formula for optical sensors under high relative humidity ($RH > 70\%$). |
| **Acceptance Criteria** | Reduces sensor variance against collocated BAM station by $\ge 40\%$ under $RH \ge 85\%$ simulated condition. |

---

## W3–W4: Machine Learning & Analytics Engine (預測模型與成因歸因)

- [ ] T-006: Spatio-Temporal Feature Pipeline (Lags & Inversion Indicators)
- [ ] T-007: XGBoost 24-Hour Multi-Horizon Regressor
- [ ] T-008: Bidirectional LSTM Sequence Forecaster
- [ ] T-009: SHAP Explainability Explainer for Atmospheric Dynamics

### T-006: Spatio-Temporal Feature Pipeline (Lags & Inversion Indicators)
| Field | Value |
|---|---|
| **Module** | ⑤ Analytics Engine |
| **Hours** | 14 ph |
| **Dependencies** | T-003 |
| **Description** | Build temporal feature pipeline: 1h, 2h, 3h, 6h, 12h, 24h lag features, diurnal sine/cosine embeddings, temperature dewpoint spread (inversion proxy). Ensure rolling time-series split to prevent lookahead data leakage. |
| **Acceptance Criteria** | Feature matrix 생성 verified; no future timestamps present in training folds. |

### T-007: XGBoost 24-Hour Multi-Horizon Regressor
| Field | Value |
|---|---|
| **Module** | ⑤ Analytics Engine |
| **Hours** | 16 ph |
| **Dependencies** | T-006 |
| **Description** | Train multi-output XGBoost regression models on 2022–2024 MOENV historical data. Benchmark against persistence baseline on 2025 hold-out evaluation period. |
| **Acceptance Criteria** | 24h ahead PM2.5 RMSE improves by $\ge 30\%$ over persistence baseline; 6h ahead $R^2 \ge 0.82$. |

### T-008: Bidirectional LSTM Sequence Forecaster
| Field | Value |
|---|---|
| **Module** | ⑤ Analytics Engine |
| **Hours** | 18 ph |
| **Dependencies** | T-006 |
| **Description** | Construct PyTorch Bi-LSTM with 24-step sequence length and attention mechanism to capture diurnal atmospheric cycle and lag correlations. |
| **Acceptance Criteria** | Convergence achieved within 50 epochs; inference latency $< 50$ ms per query. |

### T-009: SHAP Explainability Explainer for Atmospheric Dynamics
| Field | Value |
|---|---|
| **Module** | ⑤ Analytics Engine |
| **Hours** | 12 ph |
| **Dependencies** | T-007 |
| **Description** | Implement TreeSHAP explainability pipeline. Translate feature importance vectors into semantic atmospheric reasons (e.g., stagnation, radiation inversion, long-range transport). |
| **Acceptance Criteria** | Produces natural language summary of dominant weather driver for top-3 features within 200 ms. |

---

## W5–W6: Domain Knowledge, RAG & Decision Engine (領域知識與決策引擎)

- [ ] T-010: Vector Knowledge Base Ingestion (WHO 2021 & Taiwan Guidelines)
- [ ] T-011: Dynamic Exposure Dose Calculator
- [ ] T-012: Dual-Threshold Safety Engine (WHO vs. National AQI)
- [ ] T-013: LangGraph ReAct Planning Loop with Fact-Checking Guardrail

### T-010: Vector Knowledge Base Ingestion (WHO 2021 & Taiwan Guidelines)
| Field | Value |
|---|---|
| **Module** | ⑥ Domain Knowledge |
| **Hours** | 14 ph |
| **Dependencies** | T-004 |
| **Description** | Ingest and chunk WHO 2021 Air Quality Guidelines, Taiwan MOENV health advisories, and thoracic society recommendations into ChromaDB. Attach metadata (citation, page, vulnerability tier). |
| **Acceptance Criteria** | Vector collection populated with $\ge 200$ verified chunks; hybrid retrieval Recall@3 $\ge 90\%$ on test medical queries. |

### T-011: Dynamic Exposure Dose Calculator
| Field | Value |
|---|---|
| **Module** | ⑦ Decision Engine |
| **Hours** | 8 ph |
| **Dependencies** | T-004 |
| **Description** | Implement activity-weighted exposure formula: $D_{eff} = C_{PM2.5} \times \omega_{activity} \times \Delta t$, scaling from sedentary ($\times 1.0$) to running ($\times 1.8$). |
| **Acceptance Criteria** | Unit tests confirm distinct dosage calculations for identical ambient concentrations under varying activity types. |

### T-012: Dual-Threshold Safety Engine (WHO vs. National AQI)
| Field | Value |
|---|---|
| **Module** | ⑦ Decision Engine |
| **Hours** | 10 ph |
| **Dependencies** | T-011 |
| **Description** | Implement threshold comparator: when user health profile includes asthma, COPD, cardiovascular conditions, or pregnancy, enforce strict WHO 2021 24h benchmark ($15\,\mu g/m^3$) over standard AQI. |
| **Acceptance Criteria** | Sensitive user profiles receive elevated caution advisories when PM2.5 is between 15 and 35 $\mu g/m^3$, while general profiles receive green/yellow notices. |

### T-013: LangGraph ReAct Planning Loop with Fact-Checking Guardrail
| Field | Value |
|---|---|
| **Module** | ③ Planner & Reasoning Agent |
| **Hours** | 20 ph |
| **Dependencies** | T-002, T-007, T-010, T-012 |
| **Description** | Implement ReAct state graph using LangGraph. If generated advisory lacks explicit station data or medical citation links, re-route to reflection node for self-correction. |
| **Acceptance Criteria** | 100% of generated responses pass automated citation presence checks; hallucinations filtered to $< 3\%$. |

---

## W7–W8: System Integration, Evaluation & Overleaf Submission (整合評估與論文發表)

- [ ] T-014: Streamlit Interactive Dashboard & Visualizations
- [ ] T-015: 30 Clinical Benchmark Case Studies Evaluation
- [ ] T-016: System End-to-End Latency & Stress Testing
- [ ] T-017: Overleaf Paper Typesetting & Verification (IEEE Conference Format)
- [ ] T-018: Final Handover Package Documentation (DESIGN.md & README.md)

### T-014: Streamlit Interactive Dashboard & Visualizations
| Field | Value |
|---|---|
| **Module** | ⑧ Output & Interaction |
| **Hours** | 14 ph |
| **Dependencies** | T-013 |
| **Description** | Build responsive user UI in Streamlit: map view of local sensors, 24h forecast curve with confidence bands, SHAP attribution bar chart, personalized health advisory card, and clickable source citations. |
| **Acceptance Criteria** | Dashboard loads and executes end-to-end user query within 5 seconds; renders all 5 visual components. |

### T-015: 30 Clinical Benchmark Case Studies Evaluation
| Field | Value |
|---|---|
| **Module** | All (①–⑧) |
| **Hours** | 16 ph |
| **Dependencies** | T-013 |
| **Description** | Run evaluation over 30 clinical case scenarios (asthma morning run, COPD elderly park walk, pregnant window ventilation). Compare against vanilla GPT-4o baseline. |
| **Acceptance Criteria** | AI Air Doctor achieves $\ge 95\%$ medical guideline alignment and $< 3\%$ hallucination rate vs. vanilla baseline ($\sim 25\%$ hallucination rate). |

### T-016: System End-to-End Latency & Stress Testing
| Field | Value |
|---|---|
| **Module** | All (①–⑧) |
| **Hours** | 8 ph |
| **Dependencies** | T-014 |
| **Description** | Benchmark 100 concurrent simulated queries. Evaluate caching behavior, failover handling, and end-to-end response latency. |
| **Acceptance Criteria** | 95% of queries finish in $< 5.0$ s; zero unhandled API crash exceptions. |

### T-017: Overleaf Paper Typesetting & Verification (IEEE Conference Format)
| Field | Value |
|---|---|
| **Module** | All (Documentation) |
| **Hours** | 12 ph |
| **Dependencies** | T-015 |
| **Description** | Produce two formal Overleaf LaTeX packages: `paper_before_fix` (documenting the identified raw proposal flaws) and `paper_after_fix` (corrected, fully typeset, compliant with IEEE conference style and Prof. Chen's A-to-F requirements). Generate both PDFs. |
| **Acceptance Criteria** | Both PDFs generated successfully; side-by-side error diff documented; zero LaTeX compilation errors on `after_fix`. |

### T-018: Final Handover Package Documentation (DESIGN.md & README.md)
| Field | Value |
|---|---|
| **Module** | All (Documentation) |
| **Hours** | 8 ph |
| **Dependencies** | T-017 |
| **Description** | Finalize GitHub repository with comprehensive `DESIGN.md`, `README.md`, OpenSpec validation, and clear links to the paper and code artifacts. |
| **Acceptance Criteria** | Next developer can clone, install, run, and verify the entire project without external verbal guidance. |
