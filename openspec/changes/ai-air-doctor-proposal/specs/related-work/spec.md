## ADDED Requirements

### Requirement: REQ-REL-01 — Balanced AI and Domain Know-how Coverage
The related work section MUST devote approximately 50% of content to AI technology (spatio-temporal forecasting, ReAct agents, RAG, SHAP explainability) and 50% to domain knowledge (WHO/Taiwan air regulations, atmospheric dynamics, respiratory pathophysiology).

#### Scenario: Assessing AI and Domain Know-how Balance
- **Given** Section 3 of the conference draft
- **When** the subsections are analyzed
- **Then** Section 3.1 MUST detail: XGBoost [13], LSTM/TFT [11, 12], SHAP attribution [14], ReAct [7], and RAG [8]; and Section 3.2 MUST detail: WHO 2021 air guidelines [2], Taiwan AQI [3], radiation inversion dynamics, photochemical ozone production, and exercise ventilation deposition physics [1].

---

### Requirement: REQ-REL-02 — Complete & Unbroken Article Summary Table
The related work section MUST present a structured Article Summary Table with columns: Ref, Year, Problem, AI Method, Domain Knowledge, Dataset, Findings, Limitation/Gap.

#### Scenario: Validating Literature Summary Table Completeness
- **Given** Table 3.3 in the paper
- **When** the table rows are evaluated
- **Then** every paper included in the table ([9], [10], [11], [12], [15]) MUST have full descriptions across all eight columns, and foundational citations ([13], [14]) cited in the prose MUST be accurately reconciled in the literature narrative.

---

### Requirement: REQ-REL-03 — Formal Convergence & Gap Deduction Formula
The related work section MUST explicitly synthesize prior art into an explicit logical deduction chain leading directly to the project's positioning:
$$\text{Existing Research} \longrightarrow \text{Limitations} \longrightarrow \text{Research Gap} \longrightarrow \text{Our Project}$$

#### Scenario: Verifying Research Gap Deduction
- **Given** Section 3.4 of the conference draft
- **When** the synthesis is reviewed
- **Then** it MUST clearly delineate the two polarized camps of existing research (pure numerical forecasting black-boxes vs. general conversational LLMs) and pinpoint the exact unaddressed gap: a system integrating Taiwan high-density IoT data, explainable 24-hour predictive models, and clinical-grade personalized respiratory health reasoning.
