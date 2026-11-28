# Overleaf 論文投稿與 MCP (LaTeX) 配置指南

> **專案**：AI Air Doctor (DIC 4 期末專題)  
> **白板指示**：Overleaf 投稿 draft (Agent + overleaf MCP (latex))  

---

## 1. 投稿檔案打包架構

在 `paper/after_fix/` 目錄中，已準備好標準 IEEE Conference 格式之完整投稿套件：

- `main.tex`：論文主體（已修正所有公式、排版與指標矛盾）
- `references.bib`：完整 15 篇已核實文獻 BibTeX 庫
- `img/architecture.png`：系統 8 大模組總體架構圖
- `img/flowchart.png`：決策與反思流程圖
- `AI_Air_Doctor_Draft_After_Fix.pdf`：編譯完成之標準論文 PDF

---

## 2. 如何上傳至 Overleaf

### 方式 A：透過 Overleaf Web 介面直接上傳 ZIP
1. 將 `paper/after_fix/` 資料夾內容壓縮為 `AI_Air_Doctor_Overleaf_Package.zip`。
2. 登入 [Overleaf](https://www.overleaf.com/)。
3. 點選 **New Project** -> **Upload Project**，選擇該 zip 檔上傳。
4. Overleaf 會自動識別 `main.tex` 並即時編譯為雙欄 IEEE Conference 論文。

### 方式 B：透過 Overleaf Git 整合 (推薦)
1. 在 Overleaf 建立空白專案。
2. 在專案設定中獲取 Overleaf Git URL：`https://git.overleaf.com/<project_id>`。
3. 在本地執行：
   ```bash
   git remote add overleaf https://git.overleaf.com/<project_id>
   git push overleaf master
   ```

---

## 3. Overleaf MCP (Model Context Protocol) 整合

在支援 MCP 的開發環境中，Overleaf MCP 伺服器允許 AI Agent 直接讀取、編輯與編譯 Overleaf 雲端專案：

```json
{
  "mcpServers": {
    "overleaf": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-overleaf"],
      "env": {
        "OVERLEAF_PROJECT_ID": "<your_project_id>",
        "OVERLEAF_AUTH_COOKIE": "<your_cookie>"
      }
    }
  }
}
```

Agent 可透過 MCP 執行以下工具：
- `read_file`: 讀取雲端 `main.tex`
- `edit_file`: 即時修改特定章節或公式
- `compile`: 觸發雲端 LaTeX 編譯並取得報錯資訊（Linter feedback）
- `sync`: 與本地 GitHub 儲存庫保持雙向同步
