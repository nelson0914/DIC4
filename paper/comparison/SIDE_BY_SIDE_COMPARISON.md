# Side-by-Side Comparison: Before Fix vs. After Fix

| 審核維度 / 章節 | 修改前初稿 (Paper Before Fix - 壞的) | 修改後標準稿 (Paper After Fix - 好的) | 改善效益與審核意義 |
|---|---|---|---|
| **Abstract (F) Findings** | 宣稱「達成 100% 來源可回溯驗證，降低幻覺率至 5% 以下」；與實驗表 E2 的 3% 產生數據矛盾；100% 宣稱過於絕對。 | 嚴格統一標竿：24h RMSE 提升 $>30\%$，醫學對齊率 $\ge 95\%$，醫療幻覺率壓制在 $<3\%$。標註為 Expected Outcomes。 | 消除論文自相矛盾，符合陳煥教授對 Proposal 預期指標之嚴謹規範。 |
| **Wind Vector Math (公式)** | $u = -ws \cdot \sin(wd)$, $v = -ws \cdot \cos(wd)$。<br>⚠️ $wd$ 為度數卻未轉弧度，電腦三角函數計算必然崩潰。 | 嚴格補足弧度轉換：<br>$\theta_{\text{rad}} = \theta_{\text{deg}} \times (\pi / 180)$<br>$u = -ws \cdot \sin(\theta_{\text{rad}})$<br>$v = -ws \cdot \cos(\theta_{\text{rad}})$ | 修復特徵工程致命數學 bug，確保 XGBoost/LSTM 風場輸入具備真實物理意義。 |
| **Physiological Dose (生理劑量)** | 內文提及通氣量激增 5～8 倍，但程式係數突然出現 1.8x，缺乏解釋，被審稿人視為斷裂。 | 建立積分劑量公式：$D_{\text{eff}} = C \cdot \omega_{\text{act}} \cdot (t / 60)$，解釋 5～8x 為瞬間通氣量，1.8x 為 30-60 分鐘有氧跑步之全天標準化有效劑量。 | 賦予運動強度加權嚴謹之呼吸生理學與環境毒理學解釋。 |
| **Related Work Citations** | 文獻綜述表漏列重要奠基論文 [13] (XGBoost) 與 [14] (SHAP)；文獻 [15] 在內文中完全未被引用。 | 正文與綜述表 100% 閉環映射：正式介紹 Patel et al. [15]，綜述表完整列出 [9], [10], [11], [12], [15]，並於文中引用 [13], [14]。 | 消除文獻斷裂，建立無懈可擊的文獻比對脈絡。 |
| **Research Gap Deduction** | 僅口頭提及研究缺口，推導較為鬆散。 | 建立形式化收斂公式：<br>$\text{Existing} \to \text{Limitations} \to \text{Gap} \to \text{AI Air Doctor}$，明確二分現狀並定位切入點。 | 強化論文學術故事線（Storyline）。 |
| **Algorithm Pseudocode** | Markdown 純文字表格，無行號，無標準變數作用域與型態標註。 | IEEE 標準 `algorithm` + `algorithmic` 浮動環境，包含嚴格行號（1～27 行）、輸入輸出與條件分支。 | 達到 IEEE / ACM 國際會議正式發表水準。 |
| **Table Layout in LaTeX** | 純 Markdown 表格，在 IEEE 雙欄排版下文字溢出邊界（Overfull hbox），版面崩潰。 | 使用 `table*` 跨雙欄環境搭配 `tabularx` 自動欄寬與 `booktabs` 三線表標準，排版美觀平整。 | 解決 Overleaf 常見排版溢出致命錯誤。 |
| **OpenSpec Traceability** | 無 OpenSpec 標籤，任務無工時與驗收標準。 | 完整導入 OpenSpec 2.0 結構：`proposal.md`, `design.md`, `tasks.md`, `specs/`，通過 `openspec validate` 0 錯誤。 | 達成白板與教授口頭最高要求。 |
