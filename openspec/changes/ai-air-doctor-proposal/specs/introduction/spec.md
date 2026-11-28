## ADDED Requirements

### Requirement: REQ-INT-01 — Attention Getter (Objective Societal Urgency)
The introduction MUST frame air pollution as an urgent public health and environmental justice challenge in Western Taiwan, citing authoritative epidemiological and geographical data.

#### Scenario: Epidemiological Context and Geographic Vulnerability
- **Given** Section 2.1 of the introduction
- **When** the societal motivation is presented
- **Then** it MUST reference *The Lancet Planetary Health* and *State of Global Air 2025* data, and explain the meteorological mechanism where the Central Mountain Range blocks winter monsoon dispersion, trapping pollutants in leeward western Taiwan (Taichung to Kaohsiung/Pingtung).

---

### Requirement: REQ-INT-02 — Background (IoT Infrastructure & AI Capabilities)
The introduction MUST present Taiwan's world-class IoT environmental monitoring infrastructure and recent breakthroughs in ReAct/Tool-Calling LLM agents.

#### Scenario: Synthesizing Sensor Infrastructure and Agent Reasoning
- **Given** Section 2.2 of the introduction
- **When** background technologies are described
- **Then** it MUST document: (1) Taiwan MOENV's 80+ standard regulatory stations, (2) Civil IoT Taiwan's 10,000+ micro-sensors (AirBox) providing real-time OpenAPI access, and (3) ReAct and Function Calling frameworks enabling LLMs to orchestrate tools, query vector databases, and perform verifiable reasoning.

---

### Requirement: REQ-INT-03 — Problem Definition (The Four Essential Pillars)
The introduction MUST define the core problem through a realistic citizen query ("65-year-old asthma patient planning a 7 AM morning run") and specify the four mandatory pillars required to resolve it.

#### Scenario: Validating the Four Pillars of Real-World Air Health Advisory
- **Given** Section 2.3 of the introduction
- **When** the core problem is defined
- **Then** it MUST establish that accurate resolution requires: (1) hyper-local real-time micro-environment sensing, (2) proactive 24-hour predictive modeling, (3) personalized physiological dosage models (accounting for exercise ventilation rates), and (4) authoritative clinical medical guidelines.

---

### Requirement: REQ-INT-04 — Existing Limitations (Systematic Comparison Table)
The introduction MUST include a comparative table categorizing existing solutions and detailing their technical bottlenecks.

#### Scenario: Reviewing Comparative Limitations Table
- **Given** Section 2.4 of the introduction
- **When** existing approaches are evaluated
- **Then** it MUST systematically analyze: (1) Official monitoring apps (passive broadcast, no personalized advice), (2) ML forecasting models (isolated numerical matrices without semantic interpretation), (3) Generic LLMs (hallucinatory medical claims, lack of live sensor tools), and (4) Policy-oriented environmental LLMs (macro-regulations without personal health profiling).

---

### Requirement: REQ-INT-05 — Innovation (Four Key Innovations)
The introduction MUST clearly articulate the four core innovations of AI Air Doctor: 3D integrated architecture, dynamic exposure dose engine, fact-checking guardrails, and localized boundary alignment.

#### Scenario: Verification of Proposed Innovations
- **Given** Section 2.5 of the introduction
- **When** project innovations are enumerated
- **Then** each of the four innovations MUST detail its technical novelty:
  - 3D fusion: Live IoT + 24h predictive ML + Medical RAG.
  - Dynamic dose: Activity ventilation factor ($\omega = 1.0 \sim 1.8$) replacing raw concentration.
  - Guardrail: Mandatory citation verification and automated reflection loop.
  - Taiwan alignment: Native integration with MOENV OpenAPI and Civil IoT SensorThings API.

---

### Requirement: REQ-INT-06 — Contributions (Four Concrete Academic & Engineering Contributions)
The introduction MUST list four explicit contributions spanning architecture, technical modeling, domain knowledge, and open-source engineering.

#### Scenario: Verifying Handover and Academic Contributions
- **Given** Section 2.6 of the introduction
- **When** project contributions are inspected
- **Then** it MUST list: (1) Architectural contribution (`DESIGN.md` specification standard), (2) Technical contribution (Taiwan atmospheric feature pipeline with XGBoost/LSTM and SHAP attribution), (3) Knowledge contribution (structured WHO 2021/Taiwan AQI medical vector base), and (4) Engineering contribution (reproducible GitHub repository with complete handover assets).
