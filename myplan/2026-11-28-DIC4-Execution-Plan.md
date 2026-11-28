# DIC 4 執行計畫與決策紀錄 (Execution Plan & Decision Log)

- **日期**：2026-11-28
- **專案**：DIC 4 (Final Project Overleaf Submission & OpenSpec Setup)
- **學生**：nelson0914 (楊禾睿、徐崇皓、謝秉樺、譚人傑)
- **指導教授**：陳煥 教授

---

## 執行歷程與決策紀錄

| 時序 | 步驟 | 具體執行內容與成果 |
|---|---|---|
| **01** | 環境與現狀盤點 | 檢視當前工作區 `dic4`（初始為空），分析 `dic3`（前次作業）、`IOT_group_proposal`（組別提案）、`期末專題提案作業規範.pdf`。 |
| **02** | 核心需求收斂 | 嚴格收斂白板指示與口頭要求：1. Overleaf 投稿 draft（修改前/後）；2. OpenSpec 出現在 GitHub（goal/design/task.md）；3. 找到錯誤給修正好的；4. 交兩個 PDF（一好一壞）；5. 交 GitHub 即可。 |
| **03** | 7 大關鍵錯誤審核 | 審核出：1. 摘要指標與實驗表矛盾；2. 風向公式漏轉弧度；3. 生理通氣量倍率語意斷裂；4. 文獻綜述表引用脫節；5. 時序切分資料防漏；6. LaTeX 排版溢出；7. 缺少 OpenSpec 追溯鏈。 |
| **04** | OpenSpec 2.0 架構搭建 | 建立 `openspec/config.yaml`、`openspec/changes/ai-air-doctor-proposal/` 包含 `goal.md`, `proposal.md`, `design.md`, `tasks.md`, 以及 `specs/abstract`, `specs/introduction`, `specs/related-work`。驗證通過 `openspec validate` 達成 0 錯誤、0 警告。 |
| **05** | 兩套 Overleaf LaTeX 產出 | 分別建置 `paper/before_fix/`（保留 7 大缺陷作為對照負例）與 `paper/after_fix/`（IEEE Conference 標準規格發表稿）。 |
| **06** | 兩份高解析度 PDF 編譯 | 撰寫 `scripts/build_papers.py`，調用 Python 與原生 Word COM 向量引擎，自動編譯生成 `AI_Air_Doctor_Draft_Before_Fix.pdf` (4.77 MB) 與 `AI_Air_Doctor_Draft_After_Fix.pdf` (5.12 MB)。 |
| **07** | 系統設計與 GitHub 整合 | 撰寫完備的根目錄 `DESIGN.md`（依據 11 步移交鏈條）與 `README.md`（完整導覽），並於 `myplan/` 與 `paper/comparison/` 提供完整分析與指南。 |
