# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案性質

給高一、高二學生準備大學申請入學備審資料的教材：用生成式 AI 規劃自主學習計畫，累積 108 課綱學習歷程成果。沒有建置工具、套件或測試；每個 HTML 都是單一、自足的頁面，CSS 與 JS 全部內嵌，可離線開啟。驗證方式就是用瀏覽器直接開檔，並檢查列印預覽。

## 檔案之間的關係

- `ai-self-directed-learning-guide.html`：入門指南。內容整理自 Threads @chohsunlu 2026-02-02 的貼文。核心是一段「五項架構」的 AI 提示詞（學習計畫設計、學習意義與困難分析、成果呈現、主題設定、延伸建議）。
- `plan-*.html`：用這類提示詞產生的範例計畫，目前有經濟學（100 元午餐）、電機（LED 與電阻）、動漫文化（從動漫看日本校園文化）三份。每份都含 3 頁可填寫的成果報告模板。新增範例沿用 `plan-<領域>-<主題>.html` 命名。
- `README.md`（中文）與 `README.en.md`（英文）內容對應，頂端互相連結；新增或改名頁面時兩份都要更新內容表格。`.github/settings.yml` 記錄 repo 的 About 說明與 topics。

各 HTML 彼此沒有超連結，各自的 CSS 變數與配色也不同，不共用樣式。

## 各頁的實作重點

- **指南頁的提示詞產生器**：四個欄位（`duration`、`pages`、`topic`、`scope`）在 `input` 事件時，把 `#promptText` 原始範本中的 `【…】` 佔位字串替換掉。替換目標寫死在 script 的 `marks` 陣列，若修改 textarea 內的佔位文字，`marks` 必須同步修改，否則替換會失效。`#printPrompt` 是列印用的 textarea 副本。
- **經濟學、LED 頁的填寫欄位**：用 `contenteditable` 元素，不存 `localStorage`，頁面上已註明「填寫內容不會自動儲存」。列印按鈕呼叫 `window.print()`。
- **經濟學頁**：以 `section.sheet#page1`～`#page8` 分頁，每頁 footer 寫死「n / 8」。增刪頁面時要一併更新頁碼與頂端 `nav` 連結。另有 `#budget-range` 預算滑桿的互動長條圖。
- **LED 頁**：側欄目錄連到 `#s1` 之後的編號章節（01–10），報告模板在 `#s7`。
- **動漫頁**：填寫欄位是帶 `data-key` 的 `input`／`textarea`，內容與 12 週勾選進度存進 `localStorage`（key 前綴 `anime-school-study-v1:`）。改動欄位結構時若不相容，要換前綴版本。列印報告時 `printReport()` 會暫時在 `body` 加上 `report-only` class，只印報告範本。
- 各頁都有 `@media print` 規則（A4、分頁控制），版面改動後要確認列印結果。經濟學、LED、動漫頁在列印時會隱藏 footer。

## 內容慣例

- 語言為台灣繁體中文（`lang="zh-Hant-TW"` 或 `zh-Hant`），讀者是高中生。
- 每頁 footer 都有一行「本頁內容由作者與 ChatGPT、Claude 協作完成。© 2026 Cho-Hsun Lu (billy1125)，以 CC BY-NC-SA 4.0 授權。」新增頁面要加上同樣的聲明。授權全文在 `LICENSE`。
- 插圖都是 inline SVG 示意圖。LED 頁註明「非實驗照片」，動漫頁註明「非動漫官方畫面或角色」，不要放入官方圖片。
- 頁面提醒學生：AI 不能代替自己產生實驗數據或學習心得。修改內容時保留這類提醒。
