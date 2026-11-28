# Goal & Proposal: AI Air Doctor OpenSpec Specification

## Summary

The goal of this OpenSpec change (`ai-air-doctor-proposal`) is to formalize, standardize, and govern the development and academic submission of **AI Air Doctor: A Domain AI Agent for Personalized Air-Quality Health Advisory Integrating IoT Sensing and Environmental Medicine Knowledge**.

This project bridges the gap between raw IoT air pollution data, 24-hour predictive machine learning, and personalized environmental medicine knowledge, targeting Taiwan's acute winter air pollution challenges. This specification covers the formal refactoring of the conference paper submission draft for Overleaf (IEEE format), addressing prior flaws in the initial proposal, establishing verifiable A-to-F abstract requirements, and defining traceable implementation milestones.

## Motivation & Problem Statement

1. **Information-Action Disconnect**: Government monitoring platforms (MOENV AQI) provide only macro-scale, historical/current numbers with broadcast color alerts, failing to translate raw numbers into actionable, disease-specific advice for citizens (e.g. asthma patients, elderly with COPD, pregnant women).
2. **Pure Predictive Black Boxes**: Academic PM2.5 forecasting models (LSTM/Transformers) output numerical matrices without semantic domain reasoning or explainable atmospheric dynamic causes.
3. **General LLM Medical Hallucinations**: Generic LLMs (ChatGPT/Claude) lack live sensor integration and clinical guidelines, easily generating dangerous medical misguidance or folklore remedies.
4. **Draft & Submission Flaws in Initial Proposal**:
   - Discrepancy between Abstract expected findings (< 5% hallucination rate, "100% verification") and Evaluation Table E2 (< 3% hallucination rate, 95% alignment).
   - Omission of degree-to-radian conversion in orthogonal wind vector formulas ($u, v$).
   - Ambiguity in activity exposure scaling factors ($1.8\times$ vs. 5–8$\times$ physiological ventilation rate surge).
   - Citations [13], [14] missing from the literature comparison table, and [15] unreferenced in text.
   - LaTeX typesetting and compilation failures in two-column IEEE formats due to unescaped symbols and unformatted wide tables.

## Scope

### In Scope
- **Abstract (A-to-F)**: Complete formalization of Attention Getter, But, Cure, Development, Experiments, Findings.
- **Introduction**: Comprehensive six-part structure (Attention Getter, Background, Problem, Existing Limitations, Innovation, Contributions).
- **Related Work**: 50% AI Technology + 50% Domain Knowledge + 5-paper Article Summary Table + Synthesized Gap Analysis.
- **Deep Research**: 5 Core Mindsets, 3 Core Controversies, 10 Deep Understanding Questions.
- **Proposed Scheme (8 Modules)**: Specification of (1) User Scenario, (2) Query/Profile, (3) Planner ReAct, (4) Data Acquisition, (5) Analytics Engine, (6) Domain Knowledge RAG, (7) Decision/Recommendation, (8) Output/Interaction.
- **Overleaf Conference Draft**: Generation of two distinct editions—`paper_before_fix` (exposing all identified errors) and `paper_after_fix` (flawlessly compiled, mathematically and academically verified IEEE conference paper).

### Out of Scope
- Hardware micro-sensor fabrication (uses commercial Civil IoT / MOENV stations).
- Clinical trials on human subjects (uses validated retrospective datasets and synthetic physician-vetted benchmark queries).

## Success Criteria

| # | Criterion | Verification Method |
|---|---|---|
| SC-1 | Abstract strictly follows A-to-F academic narrative without contradictory metrics | Inspection of `specs/abstract/spec.md` & LaTeX draft |
| SC-2 | Introduction addresses all six components with empirical 2025 citations | Inspection of `specs/introduction/spec.md` |
| SC-3 | Related Work balances AI (50%) and Domain Knowledge (50%) with complete Summary Table | Inspection of `specs/related-work/spec.md` |
| SC-4 | Meteorological wind formulas include degree-to-radian conversion factor | Algorithmic code review in `design.md` |
| SC-5 | Overleaf paper compiles to clean PDF with 0 fatal LaTeX errors | PDF build verification |
| SC-6 | OpenSpec CLI validates change with zero schema errors | `openspec validate` test |

## Project Team & Course Information
- **Course**: 物聯網與智慧系統應用專題 (Topics on IoT and Smart System Applications)
- **Advisor**: Prof. Huan Chen (陳煥 教授)
- **Team Members**:
  - 7115093066 楊禾睿
  - 7115093063 徐崇皓
  - 7115064183 謝秉樺
  - 7115064202 譚人傑
