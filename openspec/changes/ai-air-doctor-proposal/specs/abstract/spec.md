## ADDED Requirements

### Requirement: REQ-ABS-01 — Attention Getter (Motivation & Objective Evidence)
The abstract MUST begin with an Attention Getter establishing the societal urgency, health burden, and scale of air pollution using credible 2025–2026 epidemiological evidence and Taiwan's regional atmospheric reality.

#### Scenario: Validating Motivation and Empirical Evidence
- **Given** an academic reviewer reading the paper abstract
- **When** the introductory sentence of the abstract is evaluated
- **Then** it MUST cite the latest WHO or Health Effects Institute *State of Global Air 2025* statistics (7.9 million premature deaths globally, 4.9 million from outdoor PM2.5) and specify Western Taiwan's leeward vortex winter red-alert context affecting over 2 million asthma/COPD patients.

---

### Requirement: REQ-ABS-02 — But (Challenges & Research Gaps)
The abstract MUST articulate the specific research gaps of existing monitoring networks, conventional numerical models, and generic LLMs.

#### Scenario: Articulating the Three Distinct Research Bottlenecks
- **Given** existing solutions in air quality management
- **When** the research gap is stated in the abstract
- **Then** it MUST identify: (1) official monitoring (MOENV AQI) providing passive single-point numbers without actionable disease translation, (2) pure machine learning (LSTM/Transformer) generating isolated regression matrices without semantic reasoning, and (3) generic LLMs lacking live sensor integration and clinical grounding, causing hazardous medical hallucinations.

---

### Requirement: REQ-ABS-03 — Cure (Proposed Solution Naming & Stance)
The abstract MUST unambiguously introduce the proposed system: AI Air Doctor (A Domain AI Agent for Personalized Air-Quality Health Advisory).

#### Scenario: Formally Introducing AI Air Doctor
- **Given** the stated research gaps
- **When** the solution is presented
- **Then** it MUST state: "To overcome these critical limitations, this project proposes AI Air Doctor: a domain AI agent system integrating live multi-source IoT sensing, 24-hour predictive modeling, and environmental medicine knowledge."

---

### Requirement: REQ-ABS-04 — Development (Methodology & 8-Module ReAct Agent)
The abstract MUST summarize the technical methodology, including tool-calling, hybrid forecasting, SHAP explainability, and RAG clinical grounding.

#### Scenario: Detailing Technical Implementation Architecture
- **Given** the system design
- **When** the development method is described in the abstract
- **Then** it MUST mention: (1) ReAct reasoning framework with tool-calling for Taiwan MOENV and Civil IoT AirBox data, (2) hybridized XGBoost and LSTM forecasting for 24-hour PM2.5 trends with SHAP meteorological attribution, and (3) ChromaDB RAG retrieval of WHO 2021 and Taiwan thoracic clinical guidelines coupled with user health profiles.

---

### Requirement: REQ-ABS-05 — Experiments (Dual-Track Evaluation Design)
The abstract MUST specify the dual-track experimental evaluation framework across predictive accuracy and agent decision quality.

#### Scenario: Verifying Dual-Track Evaluation Metrics
- **Given** the evaluation plan
- **When** experimental methods are stated
- **Then** it MUST specify: (1) time-series forecasting benchmarks against persistence baselines over Taiwan MOENV 2022–2025 datasets using MAE, RMSE, and $R^2$, and (2) decision quality evaluation across 30 physician-vetted real-world clinical cases evaluating accuracy, citation grounding rate, and hallucination reduction.

---

### Requirement: REQ-ABS-06 — Findings (Internally Consistent Expected Outcomes)
The abstract MUST state expected findings clearly labeled as expected outcomes, with strict internal consistency against Section 5 evaluation targets.

#### Scenario: Consistent Quantitative Target Verification
- **Given** the expected outcomes section of the abstract
- **When** quantitative metric targets are reported
- **Then** the expected 24h forecasting RMSE MUST be stated as $>30\%$ improvement over persistence baseline, medical guideline alignment MUST achieve $\ge 95\%$, and hallucination rate MUST be constrained to $<3\%$, with zero unverified claims of "100% absolute proof" before full empirical trials.
