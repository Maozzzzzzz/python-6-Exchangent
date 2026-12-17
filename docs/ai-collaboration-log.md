# Exchangent 期末專題 AI 協作紀錄

| 項目 | 說明 |
| --- | --- |
| 專題名稱 | Exchangent（交換學校探索與比較助理） |
| 課程 Repository | `python-6-Exchangent` |
| 紀錄作者與課程成員 | 蔡仁懋（`Maozzzzzzz`） |
| 協作時間範圍 | 前期開發（2026-11-03 – 2026-11-23，原 repo 實作回顧）＋ 課程 repo 整合、Azure 上線、驗證與收尾（2026-11-27 – 2026-12-17） |
| AI 協作環境 | Google Antigravity（Gemini 模型） |

---

## 一、Repository 背景、分工與紀錄範圍說明

### 1. 單一初始提交與公開存取說明

本專案最初是我與一位非本課程的課外合作同學，在獨立的原始 repository 中共同開發完成。考慮到課外同學並非本課程修課學生，經徵詢並尊重其意願後，對方希望不要將個人 Git 提交歷史公開給外部查閱，因此我們沒有使用 fork 方式匯入，而是為了符合課程命名規範另行建立本 repository（`python-6-Exchangent`），於 `2026-11-23` 以單一完整專案提交上傳（`545a0af`）。

針對原始 repository 的開發歷程與前期實作脈絡，我已請課外同學與我另外留存「前期實作與分工回顧」資料備查，可供助教需要時檢查核對。此外，本 repository 係為配合期末課程評分而暫時設為公開（public），待課程評分結束後將關閉或刪除公開存取，以避免專案構想外流或遭未授權使用。

### 2. 專題分工

- **系統分析與設計**：由我與課外合作同學共同構想與規劃整體產品定位、五步驟使用者流程、三態資格判定原則與資料邊界。
- **蔡仁懋（本課程成員，本紀錄署名者）**：負責 React + TypeScript 前端開發（`frontend/`）、互動式系統架構與資料流說明頁 HTML（`docs/diagrams/`）、Microsoft Azure 雲端服務申請與串接設定，以及本機端整合測試與簡報準備。
- **課外合作同學**：負責 Python FastAPI 後端架構、RAG／LLM 流程設計、規則引擎與核心後端自動化測試。

### 3. 紀錄結構與真實性說明

先前提及在開發前期與其他對話視窗討論前端與架構圖的聊天紀錄，因已刪除而未留存逐字對話檔。本文件不偽造遺失的對話內容，而是由以下三個真實來源組成：

1. **前期實作與分工回顧（2026-11-03 – 2026-11-23）**：依據舊 repository 留存並同步於本專案 `docs/` 內的規格書、實作計畫、驗收紀錄與現行程式碼整理而成。
2. **本機整合、環境除錯與 Azure 上線協作實錄（2026-11-27 – 2026-12-17）**：整理這段期間在 Antigravity 協作視窗中真實發生的環境排障、帳號權限排查、學生額度資源建立、架構盤點與簡報轉譯過程。
3. **收尾階段 AI 程式碼與架構頁檢視（2026-12-17）**：由 AI 直接檢視我負責的前端 React 元件與 HTML 說明頁現行實作，討論潛在維護問題與可行的改善方案。

---

## 二、前期實作與分工回顧（來源：舊 repo 實作紀錄與專案文件，2026-11-03 – 2026-11-23）

> 說明：本節整理自舊 repository 留存的 [superpowers/README.md](superpowers/README.md)、[superpowers/specs/spec.md](superpowers/specs/spec.md)、[acceptance/2026-11-16-frontend-workflow-ui.md](acceptance/2026-11-16-frontend-workflow-ui.md)、[acceptance/2026-11-17-step4-step5-fixtures.md](acceptance/2026-11-17-step4-step5-fixtures.md) 與 [acceptance/2026-11-17-document-step4-cost-step5-comparison.md](acceptance/2026-11-17-document-step4-cost-step5-comparison.md)，呈現前期實際落地的設計與分工產出，而非事後補寫的對話紀錄。

### 1. 共同系統分析與設計

- **五步驟狀態流**：確立「Step 1 上傳資料 → Step 2 選擇學校 → Step 3 申請訪談 → Step 4 學校比較 → Step 5 深入探索」的操作流程，並定義工作階段 24 小時過期與一鍵刪除私有資料機制。
- **證據與控制權邊界**：規定所有資格比對必須對應具體 PDF 頁碼或官方網頁 URL；資格狀態嚴格區分 `eligible`、`ineligible` 與 `unknown`（三態判定）；申請者客觀事實與主觀偏好嚴格分流，且不讓 AI 模型自行決定錄取資格或新增合作校。
- **本機優先原則**：採本機 SQLite 保存工作階段資料與 RAG 向量，在 `AZURE_ENABLED=0` 時仍可完整啟動介面並執行固定資料測試。

### 2. React 前端實作（蔡仁懋負責）

- **流程控制與狀態同步**：在 [frontend/src/workflow.ts](../frontend/src/workflow.ts) 與 [frontend/src/App.tsx](../frontend/src/App.tsx) 實作五步驟鎖定／完成狀態判定（`deriveWorkflow`）、文件修訂版本追蹤（`documentRevisionSignature`）與多請求防競態機制。
- **型別化 API 客戶端**：在 [frontend/src/api/client.ts](../frontend/src/api/client.ts) 定義與後端對齊的資料介面（`ProfileFacts`、`AdvisorResponse`、`ExplorationRankingResponse`、`SchoolDetailResponse` 等）及統一錯誤結構 `ApiFailure`。
- **五步驟互動元件**：
  - 上傳與審核：[DocumentReview.tsx](../frontend/src/components/DocumentReview.tsx)、`SchoolPicker.tsx`（多檔上傳佇列、大小與總頁數上限提示、檔案角色分類修正、逐列核對與原廠 PDF 頁碼預覽）。
  - 訪談與事實確認：[AdvisorInterview.tsx](../frontend/src/components/AdvisorInterview.tsx)、`AdvisorFactsForm.tsx`、`AdvisorAgentMessage.tsx`、`AdvisorSummaryMessage.tsx`（單題問答、略過、逐欄修正、摘要版本核對）。
  - 比較、詳情與問答：`ExplorationRanking.tsx`、[SchoolComparison.tsx](../frontend/src/components/SchoolComparison.tsx)、[SchoolDetail.tsx](../frontend/src/components/SchoolDetail.tsx)、`Chat.tsx`（偏好權重調整、最多五校選取、比較表、單校分主題摘要與附引用問答）。
- **跨裝置排版與前端測試**：依驗收文件紀錄，完成桌面（1280×720）與手機（375px／390px）無水平溢位排版、手機端 PDF 原文切換、比較表鍵盤焦點與橫向捲動支援，並搭配 16 個 Vitest 前端測試檔（`frontend/tests/`）與 production build 檢查。

### 3. 互動式系統與資料流說明頁（蔡仁懋負責）

- 製作系統架構圖 [exangent-system-architecture.html](diagrams/exangent-system-architecture.html)（含 `.svg` 版本）與使用者流程圖 [exangent-user-flow.html](diagrams/exangent-user-flow.html)（含 `.svg` 版本），將前後端責任與資料邊界視覺化。
- 製作可離線開啟的單檔技術指南 [exangent-ai-technology-guide.html](diagrams/exangent-ai-technology-guide.html)，以 Step 1–5 為主軸，整合 6 張內嵌互動圖與各步驟使用的 React、FastAPI、SQLite 及 Azure AI 服務說明，供展示與技術說明使用。

### 4. 後端、RAG 與自動化測試體系（課外合作同學負責，前後端對接）

- 完成 Python FastAPI 後端分層模組（`backend/src/exangent/` 共 78 個 `.py` 檔），包含 4 組 Azure 服務 adapter、本機 SQLite 向量儲存與餘弦相似度檢索、引用與禁言驗證器，以及確定性三態資格與生活費換算規則。
- 建立 `backend/tests/` 共 30 個測試檔（合計 813 個 `pytest` 固定資料測試案例），在零雲端費用前提下覆蓋 PDF 驗證、PII／NER 契約、跨 Session 公開快取共用與私有資料隔離、排序與無證據拒答等情境。

---

## 三、AI 協作歷程總覽（2026-11-27 – 2026-12-17）

| 日期 | 階段主題 | 主要協作內容與成果 |
| --- | --- | --- |
| 2026-11-27 | Windows 11 Demo 環境建置與指令轉換 | 修正文件內的佔位路徑與 bash 語法，改為 Windows PowerShell 指令；解決系統預設 Python 3.11.9 與專案要求（`>=3.12,<3.15`）衝突，改以本機 Python 3.14.6 建立 `backend/.venv`。 |
| 2026-11-29 | 後端啟動除錯與前後端聯調 | 針對 `127.0.0.1:8000/api/health` 回報 `ERR_CONNECTION_REFUSED` 進行診斷，查出 Windows 缺少 `tzdata` 套件導致 `ZoneInfo("Asia/Taipei")` 於載入階段閃退，補裝 `tzdata` 後成功同時啟動 FastAPI 與 Vite 前端。 |
| 2026-11-29 – 2026-11-30 | Azure 認證分流分析與 Foundry 403 排障 | 梳理 API Key 與 `DefaultAzureCredential` 兩種認證模式；在測試 Step 3 訪談時遇到「Foundry 專案權限不足」，確認 Azure Language 已先通過，403 係跨帳號連入隊友 Foundry 專案缺乏 `Foundry User`（舊稱 `Azure AI User`）RBAC 角色所致。 |
| 2026-11-30 – 2026-12-03 | 切換個人 `Azure for Students` 額度與上線驗證 | 釐清為何個人訂閱費用顯示 `0.00` 以及 Azure Portal Copilot 與 OpenAI API 的差異；依學生訂閱允許區域政策於 `japaneast` 建立 4 組自有服務並部署 `gpt-4.1-mini` 與 `text-embedding-3-small`，完成本機 `.env` 設定與 `/api/health` 預檢通過。 |
| 2026-11-30 – 2026-12-17 | 架構盤點、測試梳理、簡報講稿與收尾檢視 | 整理 repo 中 Azure 四大服務與 Python 模組分工、盤點 813 個後端與 16 個前端固定測資運作方式、產出簡報對聽眾說明文稿，並對我負責的 React 前端與 HTML 架構說明頁進行實地程式碼檢視與本文件撰寫。 |

---

## 四、代表性人機協作對話實錄（去敏精選）

以下精選這段期間 6 組真實往返過程（已移除所有金鑰、訂閱編號與本機個人路徑），呈現「人類提問與決策 → AI 檢查與診斷 → 驗證落地」的協作模式：

### 實錄 1（2026-11-27）：修正跨平台啟動路徑與 Python 版本差異
- **情境與問題**：我照著 [README.md](../README.md) 貼上 `cd /path/to/Exangent` 與 `cp .env.example .env` 時，PowerShell 出現找不到路徑錯誤，詢問該如何處理。
- **AI 診斷與行動**：AI 檢查目前工作目錄與電腦環境，指出 `/path/to/Exangent` 為範例佔位路徑且 `.env` 已存在；同時發現系統預設 `python` 指向 3.11.9，不符合 `backend/pyproject.toml` 要求的 `>=3.12,<3.15`，進一步查出本機已安裝 Python 3.14.6，並將啟動指令改寫為 Windows PowerShell 可直接執行的 `.venv\Scripts\` 形式。
- **驗證結果與人機分工**：我依調整後指令順利建立 `backend/.venv` 與 `frontend/node_modules`，避免在環境版本與路徑格式上反覆試錯。

### 實錄 2（2026-11-29）：從 `ERR_CONNECTION_REFUSED` 追查 Windows `tzdata` 閃退問題
- **情境與問題**：我更新 `.env` 後在瀏覽器開啟 `127.0.0.1:8000/api/health` 出現「127.0.0.1 拒絕連線」，原本懷疑是不是使用隊友的 `.env` 造成失敗。
- **AI 診斷與行動**：AI 直接在終端機嘗試載入後端 `exangent.api.main:app`，捕捉到未預期的啟動失敗追蹤：`exchange_rates.py` 與 `living_cost.py` 使用 `ZoneInfo("Asia/Taipei")`，但 Windows Python 未內建系統時區資料庫且 `pyproject.toml` 未列入 `tzdata`，造成 `ZoneInfoNotFoundError` 閃退。AI 給出補裝 `tzdata` 並以 `uvicorn` 重啟的指令。
- **驗證結果與人機分工**：安裝 `tzdata-2026.6` 後後端成功啟動並顯示 `Application startup complete.`；隨後啟動前端 `npm run dev` 進入頁面實測，排除對 `.env` 的誤判。

### 實錄 3（2026-11-30）：Step 3 訪談觸發「Foundry 專案權限不足」403 錯誤診斷
- **情境與問題**：前後端連通後，在 Step 3 訪談對話框輸入測試自介，系統回報「Foundry 專案權限不足，請確認帳號的 Agent 權限後重試」。
- **AI 診斷與行動**：AI 檢索 `services/advisor.py` 與 `adapters/azure/foundry_agent.py`，確認 `language_analyzer.analyze()`（Azure Language PII／NER）在進入 Agent 前已經執行通過，而 `403` 專屬於 `DefaultAzureCredential()` 存取 Foundry 專案權限不足。AI 查核 Microsoft Learn RBAC 文件後指出，僅有一般管理角色仍可能缺少資料平面權限，必須指派 `Foundry User`（舊稱 `Azure AI User`），並提供「請隊友加 IAM 權限」或「改建自己的 Foundry 專案」兩個解方。
- **驗證結果與人機分工**：透過診斷釐清認證邊界後，我決定改為全部使用自己的 `Azure for Students` 額度，確保專案權限與資源管理完全自主。

### 實錄 4（2026-11-30 – 2026-12-03）：釐清學生額度與 Copilot 差異，完成 4 組自有資源切換
- **情境與問題**：我在 Azure Portal 看見帳單為 `0.00`，並誤以為頁面上的 Copilot 按鈕就是 OpenAI 服務，詢問原因並希望將整個系統全部改為消耗自己的學生額度。
- **AI 診斷與行動**：AI 說明帳務歸屬取決於 `.env` 中資源所在的訂閱、解釋 Azure Portal Copilot 管理助手與開發用 Azure OpenAI API 的差異，並查明 `Azure for Students` 受「Allowed resource deployment regions」政策限制。待我在允許區域 `japaneast` 建立 4 組服務並部署 `gpt-4.1-mini` 與 `text-embedding-3-small` 後，AI 協助將完整設定更新至本機未進版控的 `.env`（保留於本機，不上傳 Git），並以預檢模組驗證設定完整度。
- **驗證結果與人機分工**：重啟後端後開啟 `/api/health`，確認 4 組服務與 8 項能力皆為 `configured: true`（`configuration_status: "complete"`），隨後進入實際介面測試流程。

### 實錄 5（2026-11-30 – 2026-12-08）：系統架構、測資盤點與簡報說明稿轉譯
- **情境與問題**：為了準備期末簡報與掌握全專案運作方式，我請 AI 詳細說明本專案如何使用 Microsoft Azure 與 Python，以及 repo 內有哪些測資與驗證流程，並產出適合對簡報聽眾介紹的文章。
- **AI 診斷與行動**：AI 掃描 `backend/src/exangent/` 與 `docs/` 文件，完整對應 Document Intelligence、Language、Foundry Agent／Web Search 與 OpenAI Chat／Embeddings 在五步驟中的角色；盤點出 4 類測資（示範 PDF、動態生成樣本、813 個後端 `pytest` 固定測資與 16 個前端 Vitest 測資）與三層驗證機制，並撰寫強調「AI 負責語意與搜尋、規則引擎與使用者掌握資格決定權」的簡報講稿。
- **驗證結果與人機分工**：我審閱確認敘述沒有超出實際實作範圍（不宣稱 AI 決定錄取、區分固定測資與雲端實測），直接作為簡報講述素材。

### 實錄 6（2026-12-17）：收尾階段前端程式碼與架構說明頁實地檢視
- **情境與問題**：進入期末收尾並準備提交 AI 協作資料時，我希望除了環境與 Azure 串接外，也請 AI 檢視我負責的 React 前端程式碼與互動式 HTML 架構說明頁，找出目前實作中真實存在的維護風險與改善方向。
- **AI 診斷與行動**：AI 實地閱讀 `frontend/src/` 多個核心元件與 `docs/diagrams/` 檔案後，提出涵蓋狀態管理、檔案拆分、錯誤處理與 HTML 資源載入效能的 6 項具體檢視意見（詳見第五節），並與我討論確認寫入本協作文件。
- **驗證結果與人機分工**：確認檢視內容皆對應現行檔案與行號，確保技術紀錄精準且可受助教檢驗。

---

## 五、收尾階段 AI 程式碼與架構頁檢視（React 前端與 HTML 說明頁）

以下整理 `2026-12-17` AI 實際檢視我負責模組後，提出的現況評估、潛在問題與建議解方：

### 1. 五步驟狀態機與工作階段管理（[workflow.ts](../frontend/src/workflow.ts)、[App.tsx](../frontend/src/App.tsx)）
- **現有實作亮點**：`deriveWorkflow()` 以純函式集中計算 5 個步驟的 `complete` / `current` / `locked` 狀態，搭配 `documentRevisionSignature()` 防止文件編輯後仍沿用舊研究結果；`App.tsx` 使用 `sessionEpoch` ref 避免切換或刪除 Session 時舊請求覆寫畫面，並在切換步驟前透過 `factsDirty` 阻擋未存檔遺失。
- **發現的潛在問題**：`App.tsx`（共 604 行）同時承擔 Session 初始化／清除、7 組 `sessionStorage` 鍵名操作、錯誤轉換與五步驟狀態傳遞；且第 154 行 `openStep` 函式未以 `useCallback` 穩定化，使第 187 行傳給子元件的 `openHomeSupplement` 在每次重繪時更新參考。
- **AI 建議解方**：將 `sessionStorage` 的 7 個鍵名集中封裝到 `sessionStorageKeys.ts` 輔助函式避免散落各處與漏清；將 Session 狀態與 API 動作抽離為 `useExangentSession` 自訂 Hook 降低 `App.tsx` 複雜度，並用 `useCallback` 穩定化 `openStep` 參考。

### 2. 多檔 PDF 上傳與訪談確認防呆（[DocumentReview.tsx](../frontend/src/components/DocumentReview.tsx)、[AdvisorInterview.tsx](../frontend/src/components/AdvisorInterview.tsx)）
- **現有實作亮點**：`DocumentReview.tsx` 在本地端建立上傳佇列與預估耗時顯示，並將 404／409／413／422／503 映射為具體中文指引；`AdvisorInterview.tsx` 第 89–114 行在「確認摘要」前實作四重防呆（未完成修正、未儲存事實、未填必填語言檢定、輸入框有未送出文字）。
- **發現的潛在問題**：`DocumentReview.tsx` 第 131–134 行將 `onUploadStateChange` 放入 `useEffect` 依賴陣列，若父層傳入非穩定函式參考容易觸發不必要通知；此外批次上傳佇列中單檔發生暫時性 503 或網路錯誤時，目前缺少就地重試單檔的按鈕。
- **AI 建議解方**：維持父層回呼穩定性或於內部以 ref 比對狀態變化後再觸發通知，並在上傳失敗的佇列項目補上「重試此檔案」動作，減少使用者重選全部檔案的成本。

### 3. 跨校比較表與來源去重（[SchoolComparison.tsx](../frontend/src/components/SchoolComparison.tsx)、[SchoolDetail.tsx](../frontend/src/components/SchoolDetail.tsx)）
- **現有實作亮點**：`SchoolComparison.tsx` 為橫向捲動表格加上 `role="region"`、`aria-label` 與 `tabIndex={0}` 支援鍵盤操作，並透過 `includes_housing === true` 嚴格過濾掉不含房租的部分預算；`SchoolDetail.tsx` 的 `sameSource()` 與 `addFooterSource()` 依 ID、文件頁碼與 URL 三層去重並合併補充摘錄。
- **發現的潛在問題**：`SchoolComparison.tsx` 第 12–21 行的 `schoolListCheckLabel()` 以中文正規表示式（如 `/未列語言限制|語言不限/`）比對後端回傳的 `check.reason` 字串來決定標籤文字，屬於前端與後端提示文案的隱性耦合，一旦後端調整措辭就會退回顯示「語言符合」或「科系符合」。
- **AI 建議解方**：後續可與後端約定結構化欄位（例如 `reason_code: 'unrestricted' | 'matched' | 'unmatched' | 'unknown'`），讓前端直接依列舉代碼顯示標籤，避免依賴自然語言字串比對。

### 4. API 客戶端模組化（[client.ts](../frontend/src/api/client.ts)）
- **現有實作亮點**：完整定義所有領域型別與 `ApiFailure` 判別聯集（`network` / `http` / `invalid_response` / `storage`），清楚區分各種通訊與解析異常。
- **發現的潛在問題**：單一檔案已成長至 1,147 行，所有型別介面與五個步驟的 HTTP 請求函式集中在同一檔案，不利多人協作與單一模組閱讀。
- **AI 建議解方**：依功能邊界拆分為 `frontend/src/api/types.ts`、`session.ts`、`documents.ts`、`advisor.ts` 與 `exploration.ts`，並由 `client.ts` 統一 re-export，可在不改動既有元件匯入路徑下改善維護性。

### 5. 互動式技術說明頁載入效能與檔案體積（[exangent-ai-technology-guide.html](diagrams/exangent-ai-technology-guide.html)）
- **現有實作亮點**：為達成「單一 HTML 檔離線瀏覽」，已透過 `IntersectionObserver` 延遲掛載 `<iframe data-diagram>` 並在載入後立即 `delete vault[key]` 釋放記憶體，同時偵測捲動區塊同步導覽列狀態。
- **發現的潛在問題**：頁面將 6 份獨立 Archify HTML（每份皆內嵌相同字型 base64 與互動器程式碼）打包在 `#diagram-data` JSON 中，使單一檔案體積達約 6.48 MB（`6,480,616` bytes）；另外第 267 行的 `window.addEventListener("resize", () => frames.forEach(fitFrame))` 未加節流或防抖（debounce），在拖曳瀏覽器視窗時會連續觸發多份 iframe 重算高度。
- **AI 建議解方**：若未來不需單檔寄送，可改為外部靜態檔案或共用圖表腳本以大幅縮減重複體積；在保留單檔離線特性下，也建議先為 `resize` 監聽器加上約 100–150 ms 的 debounce 以減少連續重排。

### 6. 互動圖 HTML 語系標記一致性（[exangent-system-architecture.html](diagrams/exangent-system-architecture.html)、[exangent-user-flow.html](diagrams/exangent-user-flow.html)）
- **現有實作亮點**：支援自動偵測明暗主題、SVG 縮放匯出與離線檢視，並在 `exangent-ai-technology-guide.html` 頁尾明確說明操作介面與圖內文字的語系分工。
- **發現的潛在問題**：兩份獨立匯出的架構／流程互動圖根節點皆為 `<html lang="en">`，但圖表內容實際主要為繁體中文，可能讓瀏覽器翻譯提示或螢幕閱讀器誤判主語系。
- **AI 建議解方**：在產生工具允許或於後處理腳本階段，區分外層說明語系與工具列語系屬性，提升協助工具辨識準確度。

---

## 六、資安去敏檢核與協作總結

### 1. 上傳前去敏檢核
- **零金鑰外洩**：本文件不包含任何 `.env` API 金鑰、Azure 訂用帳戶識別碼、個人信箱、聯絡電話或本機絕對路徑；實際金鑰與個人端點僅保留於受 `.gitignore` 忽略的本機 `.env`。
- **邊界誠實標示**：清楚區分「自動化固定資料測試（後端 813 個案例與前端 16 個測試檔）」、「舊 repo 留存的開發／驗收紀錄」與「本機接上真實 Azure 後的設定預檢與啟動驗證」，不把模擬測資成果混充為雲端全流程驗收。

### 2. 協作心得總結
在整個專題收尾階段，AI 扮演的角色並非直接替我們決定產品邏輯，而是快速協助我們打通跨作業系統差異（Windows PowerShell／Python 版本／`tzdata`）、釐清雲端多服務認證邊界（API Key 與 `DefaultAzureCredential` RBAC 權限）、反向盤點前後端架構與測資體系，並在最後提供客觀的程式碼與檔案體積檢視意見。透過明確的任務分工與人工把關驗證，人機協作確實顯著縮短了整合除錯與文件收斂的時間。
