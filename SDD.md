# 課程拾光機 — 軟體設計規格書 (SDD)

版本：1.0｜日期：2026-12-13｜狀態：五階段需求確認完成，技術實作待驗證

## 1. 專案背景與目標

建立個人課程情報與學習管理平台，集中蒐集免費及政府補助課程，降低搜尋成本、避免錯過報名期限，並可分享唯讀課程資訊。網站不是招生或代辦報名平台，報名一律導向官方網站。主要使用者為台中地區在職醫院行政及圖書管理人員；不得推定具有教師、醫事專業證照或特定補助資格。

### 1.1 核心交付與限制

- 前端交付單一 `index.html`，包含 HTML、CSS、原生 JavaScript；可獨立開啟並操作基本功能。
- CSS 禁止 ID 選擇器；所有樣式使用 class 選擇器（含 class 偽類、偽元素及媒體查詢）；HTML id 可用於錨點及無障礙關聯。
- JavaScript 僅一個可執行 `<script>`，不使用外部 JS 套件、CDN、inline event 或動態執行字串；使用 `addEventListener()`。
- 不依賴外部字型或圖片；使用內嵌 SVG 或 CSS 粉筆插畫。無第三方追蹤。
- 不使用付費服務；免費額度不足時停止或降級，禁止自動升級及產生費用。
- 雲端同步、定時蒐集、任意網址擷取需要獨立服務；單一 HTML 指前端交付，不代表整套系統只需一個檔案。若嚴格只允許一個檔案且禁止外部服務，這三項無法完整達成。

## 2. 架構與資訊設計

```mermaid
flowchart TD
  A[首頁 Hero] --> B[課程來源 About]
  A --> C[學習領域 Skills]
  A --> D[課程總覽 Projects]
  A --> E[我的學習中心 Contact]
  C --> D
  D --> F[詳情與比較]
  E --> G[個人紀錄與設定]
  E --> H[推薦與問題回報]
  I[每日外部蒐集] --> J[正規化與資格檢查]
  J --> K[去重與待確認清單]
  K --> L[已確認課程資料]
  L --> D
```

### 2.1 建議免費架構（實作前須確認當時額度與使用條款）

| 層級 | 建議方案 | 限制與替代 |
|---|---|---|
| 前端 | GitHub Pages 或其他免費靜態 HTTPS 主機 | 本機檔案仍可操作離線功能；雲端登入需受支援的 HTTP(S) origin |
| 雲端資料與登入 | Supabase 免費方案候選；以 REST API + 原生 fetch 實作，不使用 SDK | 必須設定 Auth、RLS、資料表及免費額度；閒置、流量限制以實際政策為準 |
| 定時蒐集 | GitHub Actions 排程候選，每日台灣時間 07:00（UTC 23:00 前一日） | 排程可能延遲或停用；來源擷取程式為外部檔案，非 index.html 的一部分 |
| 本機備援 | IndexedDB 儲存資料與待處理佇列；LocalStorage 僅非敏感偏好 | 不保證 file:// 儲存跨瀏覽器一致；提供 JSON 備份 |
| 公開分享 | 分享官方網址或經核准的唯讀課程快照 | 不公開個人資格、收藏、報名或回報內容 |

以上為建議而非使用者指定供應商，未建立帳號、部署或驗證免費配額。若無免費可行服務，保留手動匯入與離線管理，不宣稱自動更新成功。雲端為個人資料主要儲存，本機為離線快取及回饋清單；公開唯讀分享不等於開放管理權限。

## 3. UI/UX 視覺規格

多彩粉筆黑板插畫風：炭黑底 #252827、暖白文字 #F3EBD6、粉筆黃 #EAD59A、薄荷綠 #A7D8CC、淡紫 #D6BBE8、粉紅 #E3A6B4、淡藍 #ADC8EA。使用手繪書本、燈泡、箭頭、星星及不規則框線；內文以清晰系統繁中字型為主，不以裝飾字體呈現大量資訊。色彩輔助狀態，必須附文字或圖示；正文對比至少 4.5:1，焦點明顯。支援鍵盤、Esc 關閉彈窗、焦點返回、減少動態效果偏好。

RWD：320–767px 單欄、768–1023px 雙欄、1024px 以上多欄（建議 3 欄）。手機導覽折疊、篩選抽屜、表格局部橫向捲動、比較區可橫滑且保留欄標題，頁面本身不得溢出。操作目標建議 44px；不依賴 hover。所有示意課程必須標示模擬，正式資料不得混入。

## 4. Hero 首頁主視覺

- 網站名稱：課程拾光機。
- 主標題：學習，不必只有一條路。
- 副標題：探索免費課程、政府補助與專業培訓資源，為自己的未來多畫一種可能。
- CTA：探索全部課程、免費與補助課程。兩者皆平滑捲動至課程總覽；前者重設使用者篩選（不取消硬性收錄規則），後者顯示免費/補助分組與費用篩選。因收錄範圍本身限免費/補助，兩者不應假裝有不同資料集合。
- 關鍵字搜尋：課名、機構、簡介、技能標籤、大綱；即時更新，建議 200ms debounce。
- 動態數據：收錄課程、免費與補助課程數、來源數；免費/補助總數可能與收錄數相同，建議另顯示免費與補助分項。只計有效公開課程，清楚標示統計口徑。
- 手機導覽開合、回到頂部、搜尋無結果提示。

## 5. About 平台與課程來源

主標題：少一點搜尋，多一點學習。

文案：集中彙整免費課程與政府補助培訓資訊，讓尋找課程不再耗費大量時間。

12 類來源皆需支援：

| ID | 來源 |
|---|---|
| labor | 勞動部在職訓練網／產業人才投資方案 |
| industry | 台灣就業通／職業訓練資源 |
| itri | 工研院產業學院 |
| cdri | 商業發展研究院 |
| government | 政府各部會 |
| university | 大專院校推廣教育 |
| iii | 資策會 |
| sme | 中小企業網路大學校 |
| mooc | 磨課師平台 |
| private | 民間教育訓練機構 |
| international | 國際線上學習平台 |
| community | 社群、研討會及工作坊 |

機構卡片預設精簡，可展開機構簡介、官方網址、收錄數、最後成功更新時間；可收藏來源。每類允許多個實際來源。網址須查證後才配置；尚未設定擷取器或更新失敗不得顯示為成功。記錄報名開始及截止時間，不混同上課日期。

## 6. Skills 學習領域

標題：探索學習領域。首頁插畫分類卡片，課程區提供完整篩選欄。

12 大分類，預設依個人興趣排序：AI 人工智慧與生成式 AI、數據分析與商業智慧、程式開發與資訊科技、數位辦公與自動化、語言與國際交流、醫療與健康照護、設計與影音創作、財務與理財、資訊安全、生活技能與興趣、行銷與電子商務、通識與自我成長。每堂課一個主要類別及多重技能標籤；分類可新增、改名、刪除（已使用時先移轉至其他分類）。

11 項篩選：領域、技能標籤、免費/補助類型、上課方式、縣市、報名狀態、上課日期區間、難易程度、平日/假日時段、開課機構、補助資格與身分限制。跨維度 AND、同維度多選 OR；日期區間以任一場次重疊判定。提供即時更新、分類數量、一鍵清除、排序、自訂分類、收藏領域、行事曆、儲存命名的常用篩選組合。清除篩選不得移除硬性收錄條件。

## 7. Projects 課程總覽

標題：課程總覽。預設依報名即將截止排序；未截止且開放報名優先，截止日期未知或隨時學習置後；其他排序支援最新收錄、興趣、實付金額及上課日期，未知值置後。

### 7.1 四種模式

卡片（名稱、來源、標籤、方式、日期、截止、費用、收藏與詳情）、清單（密集摘要）、表格（可排序欄位）、行事曆（月切換、報名開始/截止及上課事件、日期詳情）。共用搜尋、篩選及資料狀態。預設卡片模式為設計建議。

### 7.2 十一項互動

1. 詳情：顯示完整 19 項使用者指定欄位，未知資訊標示未公布。
2. 收藏：可獨立於報名及完成狀態切換。
3. 比較：選擇 2–3 門（暫定上限），左右並排比較費用、補助資格、時間、地點、時數、大綱；色彩標示客觀差異，不將較長時數等主觀指標直接判為優勢。
4. 分享：複製課名、摘要、官方網址；不包含個人資料。剪貼簿不可用時顯示可手動複製文字。
5. ICS：匯出報名期限或上課場次；唯一 UID、正確時區及文字跳脫，日期未知不可虛構。可加入 VALARM，是否生效由行事曆軟體決定。
6. 歷史：已完成與已報名保留；外部課程刪除不得清除個人紀錄。
7. 去重：依官方課程 ID／網址及正規化名稱、機構、場次比對。
8. 逾期：一般列表自動隱藏已截止且無收藏、未報名、未完成課程；保留歷史及管理檢視。
9. CSV 匯出：目前篩選結果，UTF-8 BOM，防試算表公式注入。
10. 新上架：暫定首次收錄 7 日內標示 NEW，不以更新時間重新標示。
11. 衝突：將新標記已報名的場次與既有已報名場次比較，若 startA < endB 且 startB < endA 提醒；不阻止使用者自行確認，無時間資料顯示無法判斷。

### 7.3 管理功能

個人管理者可新增、編輯、刪除；JSON/CSV 批次匯入（預覽、驗證、重複提示、錯誤列報告）；完整 JSON 備份還原；待確認清單（接受、修正、拒絕）；貼上官方網址交由外部擷取器；批次編輯刪除（勾選、預覽、確認）。刪除採可復原軟刪除，保護已報名與完成紀錄。管理頁面不得因公開唯讀分享而開放寫入。

## 8. Contact 我的學習中心

主標題：我的學習中心。模組：課程推薦、問題回報、個人學習中心、個人偏好與通知設定、FAQ；不需公開管理者聯絡資訊。

推薦欄位：課程網址（必填，僅 HTTP(S)）、名稱、來源、推薦說明、建議分類、費用補助資訊。提交後加入本機待確認清單，不宣稱已寄送或已公開。問題回報類型：連結失效、報名/上課日期錯誤、費用/補助錯誤、重複課程、其他資訊錯誤、其他問題；關聯課程及補充說明。表單須基本驗證、字數限制、明確成功/失敗提示；本機回報預設不跨裝置同步，可匯出備份。

個人學習中心七項：我的收藏、已報名、已完成、已隱藏、即將上課與報名截止、收藏來源、常用篩選組合。收藏為布林值；進度為 none/registered/completed；隱藏獨立，可取消。所有狀態皆不代表官方報名成功，需由使用者自行標記。

設定：身分資格、可上課時段、通知開關、偏好分類、資料同步狀態、備份/還原。網站通知中心針對已收藏且尚未報名、未隱藏課程於截止前 7 天、1 天及當日提醒；每個門檻每課只建立一次提醒，可標已讀。開啟網站時重新計算，不聲稱關閉頁面仍能通知。若錯過門檻，顯示目前最接近的有效提醒，不補發過時提醒。ICS 可選擇匯出至外部行事曆。不需 Email、LINE 或付費推播。

FAQ：免費與補助差異、資格與報名以官方為準、資料更新失敗處理、個人資料可見性、如何收藏/匯入/備份、網站提醒限制。

## 9. 硬性收錄規則與資格判斷

僅收錄完全免費或有明確政府補助方案的課程（不含一般商業折扣）。免費試看但主要課程需付費不視為免費；選修證書費用另行揭露。實體必須位於台中市，且所有必須到場場次均在假日或平日下班後；暫定平日 17:30 起，假日為週六日與已驗證國定假日，門檻可在設定修改。線上直播及錄播不限制地區或時段。混成課程有必須到場場次者遵守實體規則。未知資訊進待確認，不直接發布。

身分限制為硬性規則：僅限教師、學生、特定證照、特定產業或特定雇主等與已知身分不符者排除；不推定醫院行政人員具教師、醫師、護理師等資格。在職身分不等於符合所有補助資格；年齡、投保狀態、國籍、額度等未確認條件應列待確認，不可自動判為符合。報名資格與補助資格分開檢查：若僅能自費參加且無可取得的政府補助，不收錄；完全免費且報名資格符合者可收錄。國際課程同樣檢查地域限制。

```mermaid
flowchart TD
  A[取得課程] --> B{免費或政府補助}
  B -->|否| X[排除]
  B -->|不明| U[待確認]
  B -->|是| C{身分資格符合}
  C -->|否| X
  C -->|不明| U
  C -->|是| D{需到場}
  D -->|否| E[去重與資料驗證]
  D -->|是| F{台中且所有必到場次符合時段}
  D -->|不明| U
  F -->|否| X
  F -->|不明| U
  F -->|是| E
  E --> G{完整且可信}
  G -->|是| H[納入課程]
  G -->|否| U
```

## 10. 資料模型與 JSON Schema

使用者指定 19 項課程欄位：name、source、category（含 tags）、description、mode、location、classdate、classtime、registration、deadline、fee、subsidy、actual、eligibility、duration、link、updated、teacher、syllabus。實作正規化如下，保留所有資訊。日期採 ISO 8601，台灣時區 Asia/Taipei；國際課程保留原始時區並轉換。金額用原幣別，不假造匯率；未知用 null，不以 0 代替。日期型截止以來源當地日終為界，明確截止時間優先。

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Course",
  "type": "object",
  "required": ["id", "name", "sourceId", "categoryId", "tags", "mode", "link", "createdAt", "updatedAt", "reviewStatus"],
  "properties": {
    "id": {"type":"string","minLength":1},
    "name": {"type":"string","minLength":1},
    "sourceId": {"type":"string"},
    "externalId": {"type":["string","null"]},
    "organizer": {"type":["string","null"]},
    "categoryId": {"type":"string"},
    "tags": {"type":"array","items":{"type":"string"},"uniqueItems":true},
    "description": {"type":["string","null"]},
    "mode": {"enum":["onsite","live","recorded","hybrid","unknown"]},
    "location": {"type":["object","null"],"properties":{"city":{"type":["string","null"]},"address":{"type":["string","null"]}}},
    "sessions": {"type":"array","items":{"type":"object","required":["start","end","attendance"],"properties":{"start":{"type":["string","null"],"format":"date-time"},"end":{"type":["string","null"],"format":"date-time"},"attendance":{"enum":["onsite_required","online","optional","unknown"]},"timeZone":{"type":"string"},"city":{"type":["string","null"]}}}},
    "scheduleText": {"type":["string","null"]},
    "registrationStart": {"type":["string","null"]},
    "registrationEnd": {"type":["string","null"]},
    "registrationTimeZone": {"type":["string","null"]},
    "registrationPolicy": {"enum":["fixed","rolling","unknown"]},
    "feeType": {"enum":["free","government_subsidized","unknown","paid"]},
    "currency": {"type":["string","null"]},
    "originalFee": {"type":["number","null"],"minimum":0},
    "subsidyPercent": {"type":["number","null"],"minimum":0,"maximum":100},
    "subsidyAmount": {"type":["number","null"],"minimum":0},
    "actualFee": {"type":["number","null"],"minimum":0},
    "upfrontFee": {"type":["number","null"],"minimum":0},
    "feeNotes": {"type":["string","null"]},
    "eligibility": {"type":"object","properties":{"registration":{"type":["string","null"]},"subsidy":{"type":["string","null"]},"match":{"enum":["eligible","ineligible","unknown"]},"reason":{"type":["string","null"]}}},
    "durationHours": {"type":["number","null"],"minimum":0},
    "link": {"type":"string","format":"uri"},
    "teacher": {"type":["string","null"]},
    "syllabus": {"type":["string","null"]},
    "level": {"enum":["beginner","basic","advanced","unknown"]},
    "createdAt": {"type":"string","format":"date-time"},
    "updatedAt": {"type":"string","format":"date-time"},
    "sourceCheckedAt": {"type":["string","null"],"format":"date-time"},
    "reviewStatus": {"enum":["pending","approved","excluded","archived"]},
    "reviewReason": {"type":["string","null"]},
    "deletedAt": {"type":["string","null"],"format":"date-time"},
    "version": {"type":"integer","minimum":1}
  }
}
```

原生 JS 以自訂驗證器實作上述 schema 與跨欄位條件，不能只宣稱已支援 JSON Schema。所有正規化欄位在匯入時補齊預設 null/unknown 或驗證拒絕。

| 實體 | 核心欄位 |
|---|---|
| sources | id, type, name, officialUrl, description, enabled, lastAttemptAt, lastSuccessAt, lastError |
| categories | id, name, order, color, archivedAt |
| userCourseState | ownerId, courseId, favorite, progress, hidden, updatedAt, version |
| userPreferences | ownerId, eligibilityProfile, weekdayStart, interests, notificationEnabled |
| favoriteSources / favoriteCategories | ownerId, sourceId 或 categoryId |
| filterPresets | id, ownerId, name, filters, updatedAt |
| reminders | ownerId, courseId, deadlineKey, offsetDays, readAt；複合唯一鍵 |
| feedback（本機） | id, type, courseId, url, name, source, note, category, fee, createdAt, status |
| ingestionRuns | id, sourceId, startedAt, endedAt, status, fetched, accepted, excluded, pending, errors |

## 11. 自動蒐集、去重與更新

每日一次外部排程；也可手動觸發管理端工作。每個來源獨立 adapter，優先官方 API、RSS、公開資料，再評估允許的 HTML 擷取；遵守網站條款、robots 規則及速率限制，不繞過登入、驗證碼或封鎖。來源未經確認前不得聲稱全數可擷取。對使用者貼上的 URL，外部服務須限制協定、允許來源、阻擋私有網路及重新導向至內網（SSRF 防護），限制大小與逾時；不執行網頁內腳本。

```mermaid
flowchart TD
  A[每日排程或手動觸發] --> B[逐來源擷取]
  B --> C{成功}
  C -->|否| D[記錄錯誤並保留舊資料]
  C -->|是| E[正規化與驗證]
  E --> F[資格和時間篩選]
  F --> G[去重及版本比較]
  G --> H[核准或待確認]
  H --> I[雲端更新]
  I --> J[前端同步]
```

同來源 externalId 優先，其次 canonical URL（僅移除已知追蹤參數，不移除課程識別參數），再以名稱＋機構＋場次比對；跨來源疑似重複進待確認，不自動合併不同梯次。更新不可覆寫個人狀態；保留人工修正與來源差異供確認。來源消失不立即刪除，標為待確認；擷取失敗保留最後成功資料及時間。費用差額需依官方補助計算條件；若先繳全額再核銷，分別顯示先付與預估實付，不保證核銷成功。

報名狀態：尚未開放、開放報名、即將截止（7 日內）、截止、隨時學習、尚未公布。依截止時間和開始時間判斷，不以抓取時間代替。官方停辦或額滿可用額外來源狀態覆寫可報名顯示。

## 12. 前端 JavaScript 與插槽規範

單一 state 管理 courses、sources、categories、userStates、filters、view、compareIds、settings、sync、feedback。資料存取層封裝本機及雲端，禁止各 UI 自行直接寫資料庫。渲染以安全 DOM API、textContent 為主。使用事件委派及 data-action；搜尋與篩選統一走 selectVisibleCourses，切換模式不改篩選。初始化：載入設定 → 離線快取 → 渲染 → 驗證登入與同步 → 刷新提醒。

每個模組必須同時具有成對 HTML/CSS/JS 註解插槽，名稱固定大寫；建議順序 BASE、NAV、HERO、ABOUT、SKILLS、PROJECTS、CONTACT、ADMIN、DIALOGS、STORAGE、SYNC、UTILS、INIT（無 UI 的模組可保留空 HTML 插槽註解）。範例：

```html
<!-- SECTION:HERO-START -->
<section class="hero" aria-labelledby="hero-heading">
  <h1 class="hero-title" id="hero-heading">學習，不必只有一條路。</h1>
  <button class="hero-cta" type="button" data-action="explore">探索全部課程</button>
</section>
<!-- SECTION:HERO-END -->
```

```css
/* CSS:HERO-START */
.hero { padding: 2rem; }
.hero-title { color: #F3EBD6; }
.hero-cta:focus-visible { outline: 2px solid #EAD59A; }
/* CSS:HERO-END */
```

```javascript
/* JS:HERO-START */
function initHero() {
  document.querySelector('.hero-cta')?.addEventListener('click', () => {
    document.querySelector('.projects')?.scrollIntoView({behavior:
      matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth'});
  });
}
/* JS:HERO-END */
```

實際文件只有一個 script，以上分段僅示意。建議函式：normalizeCourse、validateCourse、evaluateEligibility、evaluateSchedule、deduplicateCourses、getRegistrationStatus、selectVisibleCourses、sortCourses、renderCourses、renderCalendar、detectConflicts、exportICS、importCourses、exportBackup、restoreBackup、syncChanges、refreshReminders、initApp。所有錯誤有可讀提示及重試，不使用假成功。

## 13. 儲存、權限與安全

雲端個人模式：只允許本人登入及管理；雲端認證使用受支援的 Auth 流程、HTTPS、後端列級安全（RLS）限制 ownerId；外部排程憑證只存伺服器/CI secrets，前端不得包含 service role 或私人 API key。公開快照僅含核准的非私人課程欄位，須明確產生，不公開整個資料庫。前端隱藏管理按鈕不算授權。

同步：雲端為主，本機離線佇列使用唯一操作 ID、版本及 updatedAt；重試需冪等。版本衝突提示選擇保留本機或雲端，不靜默覆寫。登出清除敏感快取與 session；失敗時保留待同步資料並提示處理方式。若使用瀏覽器保存登入 token，需告知 XSS 風險，避免不可信 HTML 注入。URL 驗證、CSV 公式注入防護、匯入檔大小限制（暫定 10 MB）、資料結構驗證、輸出跳脫；不收集身分證字號、醫院內部資料或不必要敏感資料。

備份含 schemaVersion、exportedAt、課程、分類、來源、個人紀錄、偏好及本機回饋；不包含密碼、token、API secrets。還原前預覽數量、備份現況、選擇合併/覆蓋、交易式提交或失敗回滾。公開分享唯讀，不包含身分條件細節及學習紀錄。

## 14. 開發階段

P0：單一 HTML 骨架、五區、設計系統、RWD、模擬資料（明確標示）、搜尋篩選及四種檢視。
P1：詳情、收藏、比較、行事曆、ICS、CSV、學習中心、通知、衝突偵測、本機管理與備份、資格規則。
P2：免費雲端服務驗證、登入與 RLS、同步及唯讀分享；未配置時顯示離線模式。
P3：逐一驗證 12 類來源的實際網站及擷取權限，部署可用 adapter、每日排程、待確認與 URL 擷取、失敗監控。

完整目標包含 P0–P3；分期不等於刪除需求。外部服務未完成時不得宣稱完整驗收。

## 15. 驗收測試

| 編號 | 測試 | 預期 |
|---|---|---|
| T01 | 靜態檔案檢查 | 單一 index.html、1 script、無 CSS ID 選擇器、外部 JS/CDN/inline event；成對插槽齊全 |
| T02 | 320px、768px、1440px | 無整頁橫向溢出，選單及篩選正常 |
| T03 | 鍵盤操作、減少動態 | 可搜尋、開關彈窗及返回焦點 |
| T04 | 搜尋 Power BI 並套免費篩選 | 結果、數量及四種檢視一致 |
| T05 | 台中週六免費實體 | 資格符合且資料完整則收錄 |
| T06 | 台北實體或台中平日 14:00 | 排除 |
| T07 | 台中平日 18:00、資格符合 | 收錄 |
| T08 | 免費線上平日白天 | 資格符合則收錄，不限制地區時段 |
| T09 | 混成有必到台北場次 | 排除 |
| T10 | 僅限教師、使用者不符合 | 排除 |
| T11 | 政府補助投保條件未確認 | 待確認，不發布 |
| T12 | 一般商業折扣課程 | 排除 |
| T13 | 原價 6000、政府補助 80% 且無其他限制 | 實付 1200；若先繳款則另顯示先付金額 |
| T14 | 缺費用或必要場次 | 待確認，不填假資料 |
| T15 | 同 ID 更新課程 | 不新增重複、不覆寫個人狀態 |
| T16 | 同名不同日期梯次 | 不誤合併 |
| T17 | 收藏後標記已報名及完成 | 收藏保留、紀錄正常 |
| T18 | 兩已報名場次時間重疊 | 顯示衝突；首尾相接不算重疊 |
| T19 | 截止前 7、1、0 日 | 未報名收藏課程提醒一次；已報名不提醒 |
| T20 | 無收藏且逾期 | 一般列表隱藏，管理仍可查 |
| T21 | ICS 匯入行事曆 | 時區、事件與截止正確 |
| T22 | CSV 欄位含逗號、引號、公式 | 正確跳脫且公式不執行 |
| T23 | 無效 JSON 或 CSV | 顯示錯誤，不破壞現有資料 |
| T24 | 備份後還原 | 資料、偏好與歷史一致，無憑證 |
| T25 | 回報與推薦表單 | 驗證後進本機清單，不對外送出 |
| T26 | 非本人嘗試讀寫私人資料 | 後端拒絕，公開快照無個人資料 |
| T27 | 離線編輯後恢復網路 | 同步不重複，衝突可處理 |
| T28 | 來源擷取失敗 | 保留舊資料，顯示錯誤及最後成功時間 |
| T29 | URL 擷取服務未配置或不允許 | 明確提示並提供手動輸入，不假裝成功 |
| T30 | 免費服務額度到達 | 停止相關工作或降級，不產生付費 |

## 16. 給 AI 開發工具的執行指令

依本 SDD 逐階段實作。第一階段輸出完整可開啟的 index.html，不輸出拆分的前端 CSS/JS，不引入外部套件。先完成真實可操作的本機功能及驗收，再透過獨立外部服務完成雲端和自動蒐集。保留所有插槽及既有功能，後續修改不可無故重寫其他區塊。未知資料用 null/unknown，範例資料明確標示，禁止虛構官方課程、網址、補助、成功更新、通知或權限。交付時列出已完成項目、尚未配置服務、測試結果及未通過項目；不得以介面按鈕代替實際功能。

## 17. 暫定決策與待驗證事項

- 17:30 下班門檻、國定假日定義、每日 07:00、NEW 7 天、比較最多 3 門、預設卡片、10 MB 匯入限制，均為可調整的設計預設，非使用者逐項指定。
- 尚未取得完整個人補助資格（投保、特定計畫條件等）；採三態資格判斷，不符合排除、未知待確認。
- 雲端資料與本機回饋分離，符合本次選擇；公開分享採唯讀快照或官方連結，未指定登入方式與供應商最終選擇。
- 免費服務現行額度、各來源官方網址、API、擷取許可、排程可用性尚未實測；以下為實作查核入口而非已驗證承諾。
- 本文件為規格，不是已完成網頁或已部署的蒐集服務。

參考入口：
- MDN Web Docs: https://developer.mozilla.org/
- W3C WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/
- JSON Schema: https://json-schema.org/
- GitHub Actions: https://docs.github.com/actions
- Supabase 文件與價格: https://supabase.com/docs 、 https://supabase.com/pricing
- iCalendar RFC 5545: https://www.rfc-editor.org/rfc/rfc5545
