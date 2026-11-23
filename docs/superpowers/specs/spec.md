# Exchangent — 現行實作規格（As-Built Spec）

> **版本**：2026-11-19  
> **性質**：因在撰寫規格書前即開始開發工作，所以此規格書有結合目前完成程式碼反向整理的 As-Built 規格，描述**目前已實作**的行為、資料結構與 API 契約。另有一部分是待開發之功能，詳情請見目錄相關分頁。  
> **非本文件範疇**：Azure 雲端驗收、真實付費 API 呼叫結果、以及尚未完成的功能（詳見各章節末尾標示）。

---

## 目錄

1. [系統定位與核心原則](#1-系統定位與核心原則)
2. [技術棧與環境](#2-技術棧與環境)
3. [五步驟使用者流程（User Workflow）](#3-五步驟使用者流程)
4. [Session 與生命週期](#4-session-與生命週期)
5. [資料模型（Domain Models）](#5-資料模型)
6. [API 端點完整列表](#6-api-端點完整列表)
7. [SQLite 資料庫 Schema](#7-sqlite-資料庫-schema)
8. [前端元件與互動契約](#8-前端元件與互動契約)
9. [三態資格判定引擎](#9-三態資格判定引擎)
10. [AI 顧問訪談系統（Advisor Service）](#10-ai-顧問訪談系統)
11. [文件解析與分類](#11-文件解析與分類)
12. [探索排名與學校比較（Step 4 & 5）](#12-探索排名與學校比較)
13. [地理鄰近指標](#13-地理鄰近指標)
14. [語言成績對應機制](#14-語言成績對應機制)
15. [Azure 服務整合與設定](#15-azure-服務整合與設定)
16. [隱私邊界](#16-隱私邊界)
17. [限制與免責聲明（UI 展示要求）](#17-限制與免責聲明)

---

## 1. 系統定位與核心原則

現今許多大學學生都有想申請短期交換的念頭。然而校內許多交換資訊接散落各地，甚至需要一一對照上百間的學校資料，來確認學生是否符合申請資格。然而，確認後也無法有效保證這間學校的地理位置、生活花費、學校風格等適合自己，皆須人工查詢並且相當耗時。而Exchangent 的開發即為了解決此問題，是一個**本機單人使用的交換學校探索與比較輔助工具**，以協助申請者：

1. 整理母校交換簡章與合作校名單（PDF 解析）
2. 以 AI 訪談方式收集申請事實與個人偏好
3. 依據實際文件進行初步申請條件比對
4. 透過公開網頁研究對候選學校進行偏好排名
5. 深入比較最多 5 所學校的詳細情資，並支援帶來源的追問對話

### 核心設計原則

| 原則 | 實作方式 |
|------|---------|
| **以證據為本（Evidence-grounded）** | 每個資格判定、偏好匹配與問答回答，都必須對應到具體的文件頁碼或網頁 URL |
| **三態判定（Three-State Decision）** | 判定結果嚴格分為 `eligible` / `ineligible` / `unknown`；資料不完整時不會偽裝成符合 |
| **客觀事實與主觀偏好嚴格分流** | `ProfileFacts` 的欄位由確定性規則引擎處理，不被偏好文字影響；偏好只影響符合資格學校的排序 |
| **使用者擁有確認控制權** | 所有 AI 擷取的結果（偏好標籤、文件列、來源網址）都需要使用者確認才能影響後續邏輯 |
| **本機優先、隱私防護** | Session 資料存放本機 SQLite；個資（PII）在送往偏好模型前須先遮蔽 |
| **免費資源優先，不自動建立付費雲端服務** | `AZURE_ENABLED=0` 時系統仍可啟動；健康檢查不發出計費請求 |

---

## 2. 技術棧與環境

### 後端
- **語言**：Python 3.11–3.14（`pyproject.toml` 目前設定 `>=3.11,<3.15`）
- **框架**：FastAPI 0.115+、Uvicorn 0.30+
- **資料驗證**：Pydantic v2（`pydantic-settings` 管理環境設定）
- **本機儲存**：SQLite（路徑 `.local/exangent.sqlite`）、PDF 上傳目錄 `.local/uploads/`
- **HTTP 客戶端**：httpx、beautifulsoup4（頁面抓取）
- **PDF 讀取**：pypdf 5+（本機欄位讀取；Azure Document Intelligence 負責深度解析）
- **數值計算**：numpy 2+

### 前端
- **框架**：React 19 + TypeScript（Vite 7 建置）
- **UI 元件庫**：lucide-react（圖示）、bot-avatars、thinking-orbs（顧問 UI 動態效果）
- **測試**：Vitest 3 + Testing Library
- **API Proxy**：Vite 透過 `vite.config.ts` 將 `/api` 轉發至 `http://127.0.0.1:8000`

### Azure 服務（選用；需 `AZURE_ENABLED=1`）

| 服務 | 用途 |
|------|------|
| Azure Document Intelligence `prebuilt-layout` | PDF 版面與表格 OCR 解析 |
| Azure Language（NER + Text PII + Extractive Summary） | 訪談文字個資遮蔽、地名辨識、公開頁面摘要 |
| Azure OpenAI Chat Deployment | 偏好意圖解析、問答生成、繁體中文學校說明生成 |
| Azure OpenAI Embedding Deployment | 文件與頁面向量化，供 SQLite 本機 RAG 使用 |
| Azure Foundry Agent Service（`azure-ai-projects`） | 顧問訪談 Agent、Web Search 工具 |
| Foundry Web Search | 發現姊妹校官方頁面（依使用計費） |

---

## 3. 五步驟使用者流程

前端以 `workflow.ts` 中的 `deriveWorkflow()` 判定每個步驟的解鎖狀態（`complete` / `current` / `locked`）。

```
Step 1 (upload)   → 至少一份 PDF 解析完成
Step 2 (review)   → 至少一間學校被使用者確認儲存
Step 3 (interview)→ 訪談確認完成（confirmed_at ≠ null 且 confirmed_revision = summary_revision）
Step 4 (research) → Step 3 確認、文件與選校版本吻合
Step 5 (results)  → 在 Step 4 選擇了至少一所學校進行深入研究
```

### 步驟說明

| 步驟 | 標籤 | 核心動作 |
|------|------|---------|
| **Step 1** 上傳資料 | `upload` | 拖曳或選取 PDF（最多 5 份、每份 ≤ 10 MB、總頁數 ≤ 50 頁），後端解析並分類文件類型 |
| **Step 2** 選擇學校 | `review` | 瀏覽解析出的候選學校列表，逐列確認或剔除，儲存「已審查清單」 |
| **Step 3** 申請訪談 | `interview` | AI Agent 逐題收集主修、學位、出發年份、語言成績、個人偏好；最終確認摘要 |
| **Step 4** 學校比較 | `research` | 系統依確認的偏好啟動公開資料研究，產生帶估算與來源的探索排名；使用者選取最多 5 所深入研究的學校 |
| **Step 5** 深入探索 | `results` | 逐校解鎖詳細情資（課程、住宿、生活費、交通）；支援單校帶來源的追問對話 |

---

## 4. Session 與生命週期

- Session ID 為 UUID，儲存在瀏覽器 `sessionStorage`（鍵名：`exangent.sessionId`）
- **TTL**：24 小時（`SESSION_TTL_HOURS = 24`）
- 後端啟動時及每 60 秒執行一次過期清理（`_cleanup_expired_sessions`）
- 刪除 Session 時，所有關聯的 PDF 實體檔案、SQLite 資料列（CASCADE）一併清除
- 使用者點擊「刪除本次資料」觸發 `DELETE /api/sessions/{id}` 後，前端清除 `sessionStorage`

### Session 相關 API

| 方法 | 路徑 | 回應 |
|------|------|------|
| `POST` | `/api/sessions` | `{ id: string, expires_at: ISO8601 }` |
| `DELETE` | `/api/sessions/{id}` | `204 No Content` 或 `404` |

---

## 5. 資料模型

### ProfileFacts（申請者客觀事實）

```typescript
interface ProfileFacts {
  home_institution: string        // 母校名稱
  degree: string                  // 學位（學士 / 碩士 / 博士）
  year: number | null             // 目前年級
  departure_year: number | null   // 預計出發西元年（1000–9999）
  major: string                   // 主修科系
  grade: number | null            // GPA 數值
  grade_scale: string             // GPA 滿分制（如 "4.0"、"4.3"）
  language_tests: LanguageTest[]  // 語言測驗成績列表
  language_levels: LanguageLevel[] // 直接填報的能力等級（如 CEFR B2）
  nationality: string             // 國籍（選填，條件需要時要求）
  term: string                    // 申請學期（選填）
}
```

> **重要**：`ProfileFacts` 是唯一允許進入三態資格判定引擎的申請者資料來源。偏好文字、自由輸入都**不能影響**這些欄位的值，也不能放寬門檻。

### LanguageTest

```typescript
interface LanguageTest {
  exam: string                           // 考試名稱（TOEFL / IELTS / 多益 / 英檢...）
  score: number | null                   // 總分
  sections: Record<string, number>       // 各科分項成績（如 reading, speaking）
  taken_at: string | null                // 考試日期（ISO 8601）
  score_scale?: '0-120' | '1-6' | null  // 明確的分數區間
  reported_legacy_total?: number | null  // 舊制成績
}
```

### PreferenceFactor（使用者確認的軟性偏好）

```typescript
type PreferenceKey =
  | 'destination'       // 目的地偏好
  | 'regional_travel'   // 鄰近國家旅行
  | 'budget'            // 預算與生活費
  | 'course_interest'   // 課程興趣
  | 'lifestyle'         // 生活方式
  | 'transport'         // 交通需求
  | 'other'             // 其他

interface PreferenceFactor {
  key: PreferenceKey
  value: string           // 具體描述（如「附近國家」、「NT$15000/月以下」）
  evidence: string        // 擷取依據（原始文字片段）
  negated: boolean        // 否定語意（如「不想去東南亞」）
  confidence: number | null  // 模型信心值（0–1）
  confirmed: boolean      // 使用者已確認
}
```

> **警告**：偏好標籤必須由使用者明確確認（`confirmed: true`）後，才能被帶入 Step 4 的排序計算。未確認的標籤不影響任何結果。

### Requirement（申請條件）

條件支援葉節點（leaf）與群組（`all_of` / `any_of`）兩種結構：

```python
# 支援的 field
field: 'home_institution' | 'grade' | 'language' | 'major' |
       'nationality' | 'term' | 'degree' | 'year' | 'unparsed'

# 支援的 operator
operator: 'gte' | 'eq' | 'in' | 'not_in' | 'unparsed'

# 條件分類
home_rule_classification: 'eligibility' | 'administrative' | 'unresolved'
```

每個條件必須帶有 `evidence`，包含 `kind`（`home_pdf` / `host_web`）、`title`、`excerpt`，以及 `page`（頁碼）或 `url`（網址）之一。

> **危險**：`geo_reference` 類型的 Evidence 不能用於資格條件（Requirement）；地理資料只能作為軟性偏好排序的輔助訊號。

### Evidence（來源引用）

```python
kind: 'home_pdf' | 'host_web' | 'geo_reference'
title: str
excerpt: str
page: int | None     # PDF 頁碼
url: str | None      # 官方網頁 URL
observed_at: str | None
source_version: str | None
source_sha256: str | None
```

---

## 6. API 端點完整列表

所有路徑綁定 `127.0.0.1`；前端透過 Vite proxy 轉發。

### Session
| 方法 | 路徑 | 說明 |
|------|------|------|
| `POST` | `/api/sessions` | 建立新 Session，回傳 `{ id, expires_at }` |
| `DELETE` | `/api/sessions/{id}` | 刪除 Session 及所有關聯資料 |

### 健康檢查
| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/api/health` | 回傳 `{ status, process, azure }`；Azure 只驗證設定值存在，不計費 |

### 文件（Documents）
| 方法 | 路徑 | 說明 |
|------|------|------|
| `POST` | `/api/sessions/{id}/documents` | 上傳 PDF（`multipart/form-data`） |
| `GET` | `/api/sessions/{id}/documents` | 列出本次 Session 的所有文件 |
| `GET` | `/api/sessions/{id}/documents/{doc_id}` | 取得單份文件詳情 |
| `GET` | `/api/sessions/{id}/documents/{doc_id}/file` | 下載原始 PDF |
| `PUT` | `/api/sessions/{id}/documents/{doc_id}/review` | 儲存使用者核對後的候選清單與母校規則 |
| `PUT` | `/api/sessions/{id}/documents/{doc_id}/classification` | 手動設定文件類型 |
| `PUT` | `/api/sessions/{id}/documents/{doc_id}/school-links` | 設定文件頁碼與學校的對應關係 |
| `POST` | `/api/sessions/{id}/documents/{doc_id}/reprocess` | 重新解析文件 |

**上傳限制**（前端與後端均檢查）：
- 單檔最大：10 MB（`MAX_PDF_SIZE_BYTES = 10 * 1024 * 1024`）
- 每 Session 最多：5 份文件（`MAX_DOCUMENTS_PER_SESSION = 5`）
- 每 Session 最多：50 頁（`MAX_PAGES_PER_SESSION = 50`）

### 顧問訪談（Advisor）
| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/api/sessions/{id}/advisor` | 取得目前訪談狀態（`AdvisorResponse`） |
| `POST` | `/api/sessions/{id}/advisor/turns` | 送出答案或動作 |
| `POST` | `/api/sessions/{id}/advisor/turns/abandon` | 放棄目前待處理的回合 |
| `POST` | `/api/sessions/{id}/advisor/continue` | 繼續訪談（進入 follow_up 追問階段） |
| `PUT` | `/api/sessions/{id}/advisor/summary` | 確認並送出申請摘要 |
| `PATCH` | `/api/sessions/{id}/advisor/facts` | 在 Step 3 表單中修改個別欄位 |
| `DELETE` | `/api/sessions/{id}/advisor/preferences/{key}` | 刪除某個偏好標籤 |
| `POST` | `/api/sessions/{id}/advisor/language-preview` | 預覽語言成績的能力等級對應結果 |
| `POST` | `/api/sessions/{id}/advisor/research` | 啟動 Web 研究作業（Step 4 資料收集） |
| `GET` | `/api/sessions/{id}/advisor/research/{job_id}` | 查詢研究作業進度 |
| `PUT` | `/api/sessions/{id}/advisor/sources/{candidate_id}` | 確認或拒絕候選學校來源網頁 |
| `GET` | `/api/reference/language-comparison.pdf` | 下載語言成績對照表（2018 年版） |

**AdvisorTurnRequest 允許的動作**（互斥，只能選一）：

```typescript
{ answer: string }              // 回答目前問題（最多 4000 字元）
{ skip: true }                  // 跳過目前問題
{ revise_field, answer }        // 修改已回答的特定欄位
{ revise_preference_key, revise_field: 'preferences', answer }  // 修改偏好
{ retry: true }                 // 重試上次失敗的 Agent 請求
```

**AdvisorPhase 訪談階段**：

```
intake      → 收集主修、學位、出發年份等核心事實
review      → 核對已填寫事實與偏好
research    → 等待 Web 研究完成
follow_up   → 追問語言成績、缺漏事實
ready       → 訪談完成，可進入 Step 4
```

### 探索排名（Exploration）
| 方法 | 路徑 | 說明 |
|------|------|------|
| `POST` | `/api/sessions/{id}/exploration` | 啟動 Step 4 探索研究作業（202 Accepted） |
| `GET` | `/api/sessions/{id}/exploration/{job_id}` | 查詢作業進度 |
| `POST` | `/api/sessions/{id}/exploration/{job_id}/retry` | 重試失敗的作業 |
| `GET` | `/api/sessions/{id}/exploration/ranking` | 取得探索排名結果 |
| `PUT` | `/api/sessions/{id}/exploration/weights` | 更新偏好權重（0–5 整數），即時調整排序 |
| `GET` | `/api/sessions/{id}/exploration/selection` | 取得目前選校清單 |
| `PUT` | `/api/sessions/{id}/exploration/selection` | 儲存選校清單（最多 5 所） |
| `POST` | `/api/sessions/{id}/exploration/research-batch` | 啟動已選學校的批次深入研究 |
| `GET` | `/api/sessions/{id}/exploration/comparison` | 取得多校橫向比較資料 |
| `POST` | `/api/sessions/{id}/exploration/schools/{school_id}/research` | 對單一學校啟動深入研究 |
| `GET` | `/api/sessions/{id}/exploration/schools/{school_id}` | 取得單校詳情 |
| `POST` | `/api/sessions/{id}/exploration/schools/{school_id}/questions` | 對學校提問（單次 Q&A） |
| `GET` | `/api/sessions/{id}/exploration/schools/{school_id}/messages` | 取得學校對話歷史 |
| `POST` | `/api/sessions/{id}/exploration/schools/{school_id}/messages` | 發送訊息至學校對話 |

### 推薦（Recommendations）
| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/api/sessions/{id}/recommendations` | 取得三態資格判定結果（eligible / unknown / ineligible） |

### 問答（Chat）
| 方法 | 路徑 | 說明 |
|------|------|------|
| `POST` | `/api/sessions/{id}/questions` | 通用問答（非學校特定），回傳帶引用的回答 |

---

## 7. SQLite 資料庫 Schema

資料庫分為 **Session 私有資料**（隨 Session 刪除）與 **公開共用快取**（跨 Session 重用）。

### 私有 Session 資料表

| 資料表 | 說明 |
|--------|------|
| `sessions` | Session ID 與建立時間 |
| `documents` | 上傳文件詳情：解析狀態、頁數、文件類型、家規則草稿 |
| `candidates` | 從文件解析的候選學校列表（JSON 儲存） |
| `document_school_links` | 文件頁碼與學校 ID 的對應關係 |
| `private_document_sections` | 私有文件向量段落（home_rules / school_material） |
| `private_pdf_vectors` | 私有 PDF 內容的 Embedding 向量 |
| `profiles` | Session 學生資料（JSON 儲存） |
| `advisor_states` | 訪談狀態 JSON |
| `advisor_turns` | 訪談對話紀錄（PII 遮蔽後的內容） |
| `pending_advisor_turns` | 進行中的待處理回合（並行衝突保護） |
| `session_candidate_sources` | 學生確認 / 拒絕的候選校官方網頁紀錄 |
| `research_jobs` | Web 研究作業進度（Step 3 研究） |

### 公開共用快取資料表

| 資料表 | 說明 |
|--------|------|
| `shared_official_pages` | 抓取的官方學校網頁快取（跨 Session 共用） |
| `shared_page_vectors` | 官方頁面的 Embedding 向量 |

> 公開學校資料（`SchoolStore`）使用同一個 SQLite 檔案，但由獨立的 `school_store.py` 管理，不受 Session 刪除影響。

---

## 8. 前端元件與互動契約

### 主要元件

| 元件 | 說明 |
|------|------|
| `App.tsx` | 根元件，管理 Session 生命週期與 5 步驟頁面切換 |
| `AdvisorInterview.tsx` | AI 訪談對話介面，含問題氣泡、答案輸入與跳過功能 |
| `AdvisorFactsForm.tsx` | Step 3 下方的結構化事實修改表單 |
| `AdvisorSummaryMessage.tsx` | 訪談摘要確認卡片，含偏好標籤確認 |
| `DocumentReview.tsx` | PDF 解析結果的逐列核對介面 |
| `ExplorationRanking.tsx` | Step 4 探索排名清單，含偏好權重滑桿 |
| `ResearchProgress.tsx` | Step 4 研究進度時間軸 |
| `SchoolPicker.tsx` | 選校勾選介面（最多 5 所） |
| `SchoolComparison.tsx` | Step 5 多校橫向比較表格 |
| `SchoolDetail.tsx` | 單校詳情頁，含課程/住宿/費用/交通各節 |
| `SchoolResearchProgress.tsx` | 單校深入研究進度指示器 |

### 工作流程解鎖邏輯（`workflow.ts`）

步驟解鎖條件（嚴格依序）：

1. **upload** → 永遠可進入（預設步驟）
2. **review** → `documents` 中有狀態為 `review_required` / `needs_manual_review` / `reviewed` 的文件
3. **interview** → `reviewedCount >= 1`（至少一間學校被使用者確認）
4. **research** → `confirmed_at != null` 且 `confirmed_revision === summary_revision` 且 `pending_confirmation === false`
5. **results** → `selectedSchoolId != null` 且文件版本未變更（`researchDocumentsMatch !== false`）

---

## 9. 三態資格判定引擎

位於 `backend/src/exangent/domain/eligibility.py`，採**純粹確定性規則**，不涉及任何 AI 模型。

### 三態定義

| 狀態 | 條件 |
|------|------|
| `eligible` | 母校文件已核對、目標校來源已驗證、所有必填條件均為 `met`、無衝突 |
| `ineligible` | 至少一個必填強制條件（`mandatory=true`）為 `unmet` |
| `unknown` | 資料不完整、條件含 `unparsed`、目標校來源未驗證，或部分條件判定為 `unknown` |

### 支援的比較操作

| Operator | 適用 Field | 說明 |
|----------|-----------|------|
| `gte` | `grade`, `year`, `language`（score） | 大於等於 |
| `eq` | `degree`, `major`, `nationality`, `term` | 相等（大小寫不敏感） |
| `in` | `major`, `nationality` | 值在允許清單中 |
| `not_in` | `major`, `nationality` | 值不在排除清單中 |
| `unparsed` | 任何 | 標記為無法自動解析，永遠判定為 `unknown` |

### 語言條件判定規則

- 依考試名稱（大小寫不敏感）比對 `language_tests` 中的記錄
- 同時比對總分（`gte`）及各科分項最低分
- 多份同名考試中：有任一份 `met` 即通過；有 `unmet` 且無 `met` 則不通過；僅有 `unknown` 則維持 `unknown`
- **不進行跨考試自動換算**（TOEFL / IELTS / 多益等嚴格視為不同考試）

### 成績量表（Grade Scale）比對規則

- 比較量表時，使用精確的 `Decimal` 比對（如 `4.0` 和 `4.00` 相同）
- 量表不一致時直接判定為 `unknown`，不嘗試換算

---

## 10. AI 顧問訪談系統

### 訪談架構

```
使用者輸入
    ↓
[Azure Language]  → PII 遮蔽（姓名、電話、身分證號等）+ NER（地名辨識）
    ↓
遮蔽後文字
    ↓
[Azure Foundry Agent]  → 以自然語言理解提取申請事實與偏好標籤
    ↓
AdvisorService  → 驗證、儲存至 SQLite、推進訪談狀態
    ↓
回傳 AdvisorResponse（供前端顯示下一題或確認摘要）
```

### 訪談欄位（AdvisorSlot）

```
home_institution  → 母校名稱
degree            → 學位
year              → 目前年級
departure_year    → 預計出發西元年
major             → 主修科系
grade             → GPA 數值
grade_scale       → GPA 滿分制
language_tests    → 語言測驗成績
language_levels   → 直接填報的能力等級（如 CEFR B2）
nationality       → 國籍
term              → 申請學期
preferences       → 自由偏好（觸發偏好解析流程）
```

### 開場問題（實際使用的文字）

```
「可以介紹一下你的主修科系、學位，以及預計交換出發的西元年份嗎？
 也可補充其他申請資訊與交換偏好。無須提供姓名、電話或證件號碼。」
```

### 訪談狀態機

```
intake ──→ follow_up ──→ review ──→ [使用者確認] ──→ ready
  ↑              ↑
  └──(retry)─────┘
         ↓
      research（等待 Web 研究）
```

### 並行衝突保護

- 每個 Session 同時只能有一個待處理回合（`pending_advisor_turns` 資料表）
- `AdvisorVersionRequest` 包含 `expected_revision` 與 `expected_turn_count`，用於防止版本競態

---

## 11. 文件解析與分類

### 文件類型（DocumentType）

| 類型 | 說明 |
|------|------|
| `home_rules` | 母校交換簡章（包含申請條件、GPA 門檻等） |
| `school_catalog` | 合作校名額清單（含校名、名額、語言要求等） |
| `school_material` | 目標校自有資料（如官方課程手冊） |
| `other` | 無法分類 |

### 解析流程

1. 前端本地驗證（大小、格式、頁數限制）
2. 後端再次驗證（`validate_pdf()`）
3. Azure Document Intelligence `prebuilt-layout` 擷取版面（若 `AZURE_ENABLED=1`）
4. 本機自動分類（`classify_document()`）
5. 規則草稿生成（`draft_rules()`）——僅針對候選學校條件
6. 回傳解析結果，等待使用者核對確認

### 表格格式解析

- 解析出的候選學校資料儲存於 `candidates` 資料表
- 每個候選項包含：學校名稱、國家、交換方案、名額、語言要求原文、備注原文、來源頁碼
- 相同 PDF 中的重複學校（不同方案或名額）以獨立候選項記錄

---

## 12. 探索排名與學校比較

### Step 4 探索排名（ExplorationRanking）

排名模式：

| 模式 | 說明 |
|------|------|
| `preference_exploration` | 依確認偏好進行研究後的排名（標準模式） |
| `home_screened` | 無法研究時，僅依母校條件初篩的排名 |

**每所學校排名資料包含**：
- `rank`：綜合排名；`score`：0–1 分
- `home_status`：依母校文件的申請條件比對結果（`met` / `unmet` / `unknown`）
- `school_list_fit`：校名單中明列的條件（科系、學位、語言、備注）比對結果
- `preference_matches`：每個偏好標籤的匹配狀態與引用
- `monthly_cost`：生活費估算（含來源說明與幣別）
- `host_status`：目標校官方來源的驗證狀態
- `summary`：AI 生成的繁體中文學校介紹

**偏好權重**：每個偏好標籤可設 0–5 的整數權重，動態調整排序優先順序。

### Step 5 學校詳情（SchoolDetail）

各學校詳情包含以下分節：

- `overview`：學校基本資訊
- `courses`：課程相關資訊
- `housing`：住宿選項
- `living_cost`：生活費用（含 TWD 換算估算）
- `transport`：交通相關
- `student_life`：校園生活
- `programs`：各交換方案與申請條件
- `linked_materials`：關聯的母校 PDF 文件段落

**單校對話（School Conversation）**：每所學校維護獨立的對話歷史；每次問答附帶引用來源（`citations`）與 `insufficient_evidence` 旗標。

### 學費與生活費估算

- 若目標校提供實際費用資訊：直接引用，附來源頁面與擷取日期
- 若無直接資料：引用城市生活費指數作為參考估算，明確標示為「城市參考數據」
- 所有估算附帶估算範圍（`lower` / `upper`）、幣別與 TWD 換算（依 ECB 或台灣銀行匯率）

---

## 13. 地理鄰近指標

**資料來源**：Natural Earth Admin 0 Countries 1:50m v5.1.1  
**資料檔案**：`backend/src/exangent/data/country_adjacency.json`  
**資料 SHA-256**：`5fed433373581fa648920435f937d95f2d3c0200e067409c6478dcdf1b853139`

### 使用規則

- 地理相鄰資料**只能**用於 `regional_travel` 偏好的軟性排序訊號
- 相鄰國家數量作為「容易探索鄰近國家」的粗略代理指標
- **不代表**簽證可行性、交通路線可用性或實際旅費
- 若目標校所在國家不明確或邊界有爭議，此項不計分並說明原因

### 展示要求

UI 必須在地理鄰近指標旁附加標籤：
> 「依 Natural Earth v5.1.1 國界資料計算相鄰國家數，不代表簽證或交通可行性」

---

## 14. 語言成績對應機制

位於 `backend/src/exangent/domain/language_scores.py`。

- 支援 TOEFL iBT、IELTS、多益（TOEIC）、英檢（GEPT/CSEPT）、JLPT 等主流考試
- 對應至 CEFR 等級（A1–C2）
- 對應參考依據：`docs/2018language.pdf`（內建於 `/api/reference/language-comparison.pdf`）
- 若成績無法對應，回傳 `status: 'unknown'` 並說明原因
- 對應結果僅作為「語言能力說明」呈現，不用於放寬或替換資格條件中要求的具體考試

---

## 15. Azure 服務整合與設定

### 環境變數（`.env`）

| 變數名 | 用途 | 備註 |
|--------|------|------|
| `AZURE_ENABLED` | 設為 `true` 才啟用雲端功能 | 預設 `0` |
| `AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT` | PDF 解析服務端點 | Azure 功能必填 |
| `AZURE_DOCUMENT_INTELLIGENCE_KEY` | PDF 解析服務金鑰 | Azure 功能必填 |
| `AZURE_LANGUAGE_ENDPOINT` | Language 服務端點 | Azure 功能必填 |
| `AZURE_LANGUAGE_KEY` | Language 服務金鑰 | Azure 功能必填 |
| `AZURE_OPENAI_ENDPOINT` | OpenAI 資源端點 | Azure 功能必填 |
| `AZURE_OPENAI_KEY` | OpenAI 資源金鑰 | Azure 功能必填 |
| `AZURE_CHAT_DEPLOYMENT` | Chat 模型部署名稱 | Azure 功能必填 |
| `AZURE_EMBEDDING_DEPLOYMENT` | Embedding 模型部署名稱 | Azure 功能必填 |
| `AZURE_FOUNDRY_PROJECT_ENDPOINT` | Foundry 專案端點 | Agent/Web Search 必填 |
| `AZURE_FOUNDRY_CHAT_MODEL` | Foundry 連線模型（可選） | 格式：`<connection>/<model>` |

### `AZURE_ENABLED=0` 時的行為

- 系統正常啟動，前後端均可運行
- 文件解析退回到本機 pypdf 基本讀取
- 訪談 Agent 回傳 `agent_status: 'unavailable'`，以規則式問題引導
- 推薦與問答功能受限，部分步驟標示為「服務暫不可用」

---

## 16. 隱私邊界

| 資料類型 | 儲存位置 | 傳輸對象 | 保留期限 |
|----------|----------|----------|----------|
| Session 學生資料（ProfileFacts） | 本機 SQLite | 無 | Session 存在期間（≤ 24h） |
| 訪談原始文字（含 PII） | 本機 SQLite `advisor_turns.raw_text` | Azure Language（PII 遮蔽） | Session 存在期間 |
| PII 遮蔽後文字 | 本機 SQLite `advisor_turns.redacted_text` | Azure Foundry Agent | Session 存在期間 |
| 偏好標籤 | 本機 SQLite `advisor_states` | 無 | Session 存在期間 |
| 上傳 PDF | 本機 `.local/uploads/` | Azure Document Intelligence（啟用時） | Session 存在期間 |
| 公開學校網頁快取 | 本機 SQLite `shared_official_pages` | — | 跨 Session 保留 |
| Web Search 查詢 | 不儲存查詢本身 | Azure Foundry Web Search（啟用時） | — |

PII 遮蔽並非萬無一失。使用者在送出訪談文字前應檢閱；系統日誌不應記錄原始未遮蔽文字。Web Search 查詢只包含公開學校名稱與通用主題，不包含任何個人資料。

---

## 17. 限制與免責聲明

以下文字必須在 UI 明顯位置顯示：

> **Exchangent 提供的是申請前的整理與參考，不是母校或姊妹校的正式資格審查，也不保證交換名額或錄取結果。校方公告仍是最後確認依據；資料缺口、推估與已查證內容會分開呈現。**

### 功能狀態列表

| 功能 | 狀態 |
|------|------|
| 本機前後端基本流程 | ✅ 已實作 |
| SQLite Session 隔離與自動清理 | ✅ 已實作 |
| 三態資格判定引擎 | ✅ 已實作 |
| 語言成績 CEFR 對應 | ✅ 已實作 |
| 地理鄰近指標計算 | ✅ 已實作 |
| AI 訪談（含 Agent Fallback 規則模式） | ✅ 已實作 |
| 探索排名與生活費估算框架 | ✅ 已實作 |
| 多校比較與單校對話框架 | ✅ 已實作 |
| Azure Document Intelligence PDF 解析 | ⚠️ 需 `AZURE_ENABLED=1` 與有效設定 |
| Azure Language PII 遮蔽 / NER | ⚠️ 需 `AZURE_ENABLED=1` 與有效設定 |
| Azure OpenAI 偏好解析 / 問答生成 | ⚠️ 需 `AZURE_ENABLED=1` 與有效設定 |
| Azure Foundry Agent 訪談 | ⚠️ 需 Foundry 專案與 `DefaultAzureCredential` 設定 |
| Foundry Web Search（即時搜尋） | ⚠️ 需 Foundry 設定且**可能產生費用** |
| 真實 PDF 端到端驗收 | 🔲 待執行 |
| 多使用者 / 公開網路部署 | ❌ v1 不支援 |

---

*本文件根據 commit `ece1f66`（2026-11-19）之實際程式碼反向整理。*
