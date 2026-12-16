# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案性質

給高一、高二學生準備大學申請入學備審資料的教材：用生成式 AI 規劃自主學習計畫，累積 108 課綱學習歷程成果。沒有建置工具、套件或測試；每個 HTML 都是單一、自足的頁面，CSS 與 JS 全部內嵌，可離線開啟。驗證方式就是用瀏覽器直接開檔，並檢查列印預覽。

## 檔案之間的關係

頁面依類型分資料夾放：入門指南在 `guide/`，範例計畫在 `plans/`，互動示範在 `demos/`。新增頁面放進對應資料夾，README 連結要帶資料夾路徑。

- `guide/ai-self-directed-learning-guide.html`：入門指南。內容整理自 Threads @chohsunlu 2026-02-02 的貼文。核心是一段「五項架構」的 AI 提示詞（學習計畫設計、學習意義與困難分析、成果呈現、主題設定、延伸建議）。
- `guide/responsible-ai-portfolio-guide.html`：演講整理頁，內容整理自 2026/12/16 成德高中演講。比較元智工管、清大工工、成大工資管的校系分則與審查資料準備指引，再分「多元表現」「學習歷程自述」「負責地用 AI」「我的第一步」四段說明。
- `plans/plan-*.html`：用這類提示詞產生的範例計畫，目前有經濟學（100 元午餐）、電機（LED 與電阻）、動漫文化（從動漫看日本校園文化）、生命科學（鹽分濃度對綠豆發芽的影響）、法律與政治（校園手機管理制度）、工業工程與管理（講義分裝流程改善）六份。生命科學、法律與政治是六個月計畫，其餘四份是三個月。每份都含 3 頁可填寫的成果報告模板。新增範例沿用 `plan-<領域>-<主題>.html` 命名。
- `demos/demo-*.html`：互動示範頁，類別與範例計畫不同。目前只有 `demos/demo-opq-self-statement.html`：虛構高中生小安分五次和 AI 對話，整理出學習歷程自述的 O（反思）、P（就讀動機）、Q（未來計畫）大綱，沒有可填寫的報告模板。新增示範沿用 `demo-<主題>.html` 命名。
- `README.md`（中文）與 `README.en.md`（英文）內容對應，頂端互相連結；新增或改名頁面時兩份都要更新內容表格。`.github/settings.yml` 記錄 repo 的 About 說明與 topics。

各 HTML 彼此沒有超連結，各自的 CSS 變數與配色也不同，不共用樣式。

## 各頁的實作重點

- **指南頁的提示詞產生器**：四個欄位（`duration`、`pages`、`topic`、`scope`）在 `input` 事件時，把 `#promptText` 原始範本中的 `【…】` 佔位字串替換掉。替換目標寫死在 script 的 `marks` 陣列，若修改 textarea 內的佔位文字，`marks` 必須同步修改，否則替換會失效。`#printPrompt` 是列印用的 textarea 副本。
- **經濟學、LED 頁的填寫欄位**：用 `contenteditable` 元素，不存 `localStorage`，頁面上已註明「填寫內容不會自動儲存」。列印按鈕呼叫 `window.print()`。
- **經濟學頁**：以 `section.sheet#page1`～`#page8` 分頁，每頁 footer 寫死「n / 8」。增刪頁面時要一併更新頁碼與頂端 `nav` 連結。另有 `#budget-range` 預算滑桿的互動長條圖。
- **LED 頁**：側欄目錄連到 `#s1` 之後的編號章節（01–10），報告模板在 `#s7`。
- **動漫頁**：填寫欄位是帶 `data-key` 的 `input`／`textarea`，內容與 12 週勾選進度存進 `localStorage`（key 前綴 `anime-school-study-v1:`）。改動欄位結構時若不相容，要換前綴版本。列印報告時 `printReport()` 會暫時在 `body` 加上 `report-only` class，只印報告範本。
- **生命科學頁**：主題章節 `#why`、`#schedule`、`#experiment` 等由頂端 `nav` 連結，報告模板在 `#report`。填寫欄位是帶 `data-field` 的 `input`／`textarea`，每個欄位對應一個 `data-print` 元素供列印顯示；內容與 9 項檢核表（`data-check`）存進 `localStorage`（key 前綴 `life-sci-study-v1:`）。`#printReport` 用 `report-only` class 只印報告，`#printAll` 印完整計畫，`#clearReport` 清除報告文字但保留檢核進度。圖表使用假設數據，頁面已註明。
- **法律與政治頁**：側欄目錄連到 `#topic`、`#why` 等 11 個章節，報告模板在 `#report`。報告欄位用 `contenteditable`，不儲存，頁面已註明。只有 7 項檢核表勾選存進 `localStorage`（key 為 `law-politics-self-study-checklist-v1`，存成布林陣列，依勾選框順序對應，增刪項目時要換 key 版本）。`#print-report` 用 `report-only` class 只印報告，`#print-all` 印完整計畫。
- **工業工程頁**：側欄目錄連到 `#intro`、`#why`、`#experiment` 等章節，報告模板在 `#report`。帶 `data-save` 的報告欄位與 12 週勾選進度存進 `localStorage`（key 前綴 `iem-self-learning-v1:`）。`#timeA`、`#timeB` 是改善率計算工具。`printReport()` 用 `report-only` class 只印報告，`downloadReport()` 把帶 `data-title` 的欄位匯出成 TXT。示範數據表與長條圖數值寫死在 HTML，改數據時兩處要一起改。
- **OPQ 示範頁**：內容全部寫在 script 的資料陣列裡，`M` 是 8 份素材（`s` 為第幾次對話才出現），`S` 是五次對話的訊息，`O` 是三段大綱（`src` 列出引用的素材 id）。改對話或素材時，`S` 訊息第三欄的素材 id 與 `O` 的 `src` 要對得上。網址 hash `#s1`～`#s5` 對應五次對話。支援深色模式 (`light-dark()`)，不存 `localStorage`。這頁從 Google Fonts 載入 Noto Sans TC，離線時退回系統字型。
- **演講整理頁**：每張投影片是一個帶 `id` 的 `section`（例如 `#u2-dept-req`），頂端 `nav.top` 只連到 `#intro` 與四段分隔頁 `#u2`、`#u1`、`#u5`、`#u6`。15 張網路貼文與表格截圖以 base64 JPEG 內嵌在 `img` 中，所以檔案約 1 MB。沒有 script、不存 `localStorage`，也沒有 `@media print` 規則。從 Google Fonts 載入 Noto Sans TC，離線時退回系統字型。
- 除了 OPQ 示範頁與演講整理頁，各頁都有 `@media print` 規則（A4、分頁控制），版面改動後要確認列印結果。經濟學、LED、動漫、法律與政治、工業工程頁在列印時會隱藏 footer；生命科學頁只在「列印三頁報告」時隱藏 footer。

## 內容慣例

- 語言為台灣繁體中文（`lang="zh-Hant-TW"` 或 `zh-Hant`），讀者是高中生。
- 每頁 footer 都有一行「本頁內容由作者與 ChatGPT、Claude 協作完成。© 2026 Cho-Hsun Lu (billy1125)，以 CC BY-NC-SA 4.0 授權。」新增頁面要加上同樣的聲明。授權全文在 `LICENSE`。
- 插圖都是 inline SVG 示意圖（演講整理頁的貼文截圖除外）。LED 頁註明「非實驗照片」，動漫頁註明「非動漫官方畫面或角色」，不要放入官方圖片。
- 頁面提醒學生：AI 不能代替自己產生實驗數據或學習心得。修改內容時保留這類提醒。
