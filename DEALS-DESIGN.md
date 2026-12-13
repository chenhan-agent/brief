---
version: 1.0
name: Brief Deals Page Design Specification
description: Site-specific visual system, card hierarchy, promo-code interaction, Threads/LINE sharing, 860px breakpoint, and acceptance scenarios for threads-taiwan-deals.html.
---

# Brief 優惠頁設計規格（DEALS-DESIGN）

> **前置必讀**：本頁所有實作與改版均須同時遵守通用易用性與驗收標準 [DESIGN.md](./DESIGN.md)。本文件僅記錄優惠情報看板（`threads-taiwan-deals.html` ＋ `deals-data.js`）專屬的視覺系統、元件結構、互動決策與驗收情境。

---

## 1. 現行視覺風格：Warm Linen Editorial Cards

### 1.1 主客層次與色票（Figure-Ground Tokens）
透過「暖亞麻紙底 → 內凹柔和控制項 → 抬升純白內容卡片」讓優惠內容成為唯一視覺主角，避免外圍框線與篩選膠囊搶戲：

```yaml
# Surface Hierarchy (Canvas -> Recessed Chrome -> White Content Hero)
bg: "#f3f0e9"            # 暖亞麻紙感頁面底色
chrome: "#e8e3d9"        # 內凹柔和控制項底色（文字大小切換軌、未選取分類膠囊）
chrome-hover: "#dfd9cd"  # 控制項 hover 底色
surface: "#ffffff"       # 純白優惠卡片、搜尋框、詳情面板、選取態膠囊
surface-tint: "#f8f6f1"  # 卡片主操作柔和底色、引述區塊、折扣碼底色

# High-Contrast Ink & Borders (WCAG AA+)
ink: "#181613"           # 主標題、選取態邊框、詳情抽屜主按鈕
ink-body: "#35312c"      # 正文深炭色
ink-muted: "#5c564d"     # 次要時間與來源
border: "#e5dfd3"        # 卡片與搜尋框細線
border-hover: "#cbc2b3"  # Hover 框線與折扣碼虛線框

# Editorial Accent
accent: "#b03516"        # 朱紅主強調色（焦點框、已收藏、hover 主色）
accent-hover: "#8f280e"  # 深朱紅 hover
accent-bg: "#fcf2ed"     # 折扣重點暖底色
accent-ink: "#8f280e"    # 折扣重點高對比文字

# Soft Semantic Category Palettes (No hard borders)
cat-steam-bg: "#ebf6ef"   # Steam 淡綠底 / ink #125934
cat-toy-bg: "#faedf3"     # 玩具與主機淡粉底 / ink #8f1d4e
cat-flight-bg: "#edf1fe"  # 機票航空淡藍底 / ink #2f2a8f
cat-hotel-bg: "#fdf3e6"   # 飯店住宿淡杏底 / ink #874308
cat-tech-bg: "#eaf5f4"    # 3C 與家電淡青底 / ink #0c5754
```

### 1.2 嚴格四字級與四段縮放
採用零外部中文字型的系統字體堆疊（`-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang TC", "Noto Sans TC", "Microsoft JhengHei", sans-serif` 與系統 Monospace），全頁只使用以下四個字級 token：

| Token | 基準值（100%） | 字重 | 用途 |
| :--- | :--- | :--- | :--- |
| `--t-display` | `1.5rem` 手機 / `2.125rem` 桌機 | `800` | 頁首 H1 |
| `--t-title` | `1.25rem`（`20px`） | `700` | 卡片與詳情標題 |
| `--t-body` | `1.0625rem`（`17px`） | `400 / 700` | 正文、折扣重點區塊、搜尋框、主按鈕 |
| `--t-meta` | `0.9375rem`（`15px`） | `500–700` | 導覽列、分類膠囊、日期、次要按鈕、折扣碼（全站無小於 15px 的字） |

- **頁內四段縮放**：提供 `標準 (100%)`、`大 (130%)`、`特大 (160%)`、`200%` 四段切換，儲存於 `localStorage['brief_deals_scale']`，於 `<head>` 同步還原（並在 `≥ 160%` 時於 `<html>` 標記 `data-large-scale="true"`）。
- **等寬數字**：日期、筆數與價格皆套用 `font-variant-numeric: tabular-nums`。

---

## 2. 響應式斷點與版面結構（`860px` Breakpoint）

- **行動優先（`< 860px`）**：
  - 容器左右內距 `14px`，單欄卡片流（間距 `14px`）。
  - 頁首壓縮為精簡導覽列（`← Brief 簡報庫` ＋ 帶「文字大小」標籤的四段切換）＋主標＋單行更新狀態與摺疊「嚴選原則 ▾」，將首屏空間留給搜尋框、分類與第一張優惠卡片。
- **桌機強化（`≥ 860px`）**：
  - 最大容器寬度 `1080px`（左右內距 `32px`），雙欄等寬卡片網格（`gap: 20px`），卡片 hover 時呈現細膩陰影與 `-2px` 輕微抬升。
  - 卡片內額外顯示最多 2 行截斷的補充說明（`.deal-summary`）。

---

## 3. 優惠卡片資訊順序與操作層級

### 3.1 資訊掃讀順序（由上到下）
1. **分類與時間列**：無框柔色分類標籤（`cat-pill`）＋短日期與相對時間（`12/11 21:40 · 1 天前`）＋24 小時內「新」標記。
2. **品項標題（`h2`）**：可點擊開啟詳情，與下方折扣重點以 `8px` 緊密成組。
3. **折扣重點區塊（`.deal-highlight`）**：暖底深朱紅字（Steam 史低採淡綠底深綠字），讓具體折數與價格一眼跳出。
4. **補充說明與來源提示**（與核心賣點拉開 `10–14px`）：
   - 手機版不展開長段說明與多排折扣碼，只顯示來源通路與「含 N 組折扣碼」提示，讓「品項 → 折扣重點 → 看優惠詳情」可連續掃讀。
   - 桌機版顯示 2 行截斷摘要＋來源與折扣碼數量提示。
5. **底部操作列**（以 `1px` 淡線分隔）：
   - **主要操作**：**「看優惠詳情 ›」**，採暖淺底深字主按鈕（hover 轉深墨實心，避免列表出現大量純黑重磚）。
   - **次要操作**：無框輕量 Ghost 按鈕 **「收藏／已收藏」** 與 **「Threads 原文 ↗」**。

---

## 4. 搜尋、分類篩選與網址狀態

- **搜尋欄**：佔滿容器寬度，純白底＋細框，隨 `--scale` 同步放大，輸入時顯示 `44×44px` 清除鈕。即時全文比對標題、亮點、說明、引述、作者、來源、關鍵字與折扣碼。
- **七組可換行分類**：`全部`、`已收藏`、`Steam`、`玩具`、`機票`、`住宿`、`3C`，每顆附即時筆數；未選取採無框淺紙色膠囊，選取態採純白浮起＋深墨細框，維持低視覺噪音與明確辨識。
- **本機收藏與就地更新**：收藏清單存於 `localStorage['brief_deals_saved']`；切換分類或收藏時就地更新 DOM 屬性以保留鍵盤焦點。
- **URL 同步**：篩選類別、搜尋詞與開啟中的詳情同步至 `?cat=`、`?q=`、`?deal=`；另支援 `?now=` 模擬時間供測試相對時間計算。

---

## 5. 詳情抽屜、折扣碼與 Threads／LINE 分享

### 5.1 詳情抽屜行為（`#detailSheet`）
本頁詳情面板採**模態對話框**實作（`role="dialog" aria-modal="true"`），無論裝置與字級皆採單一容器統一捲動（`height: 100dvh; overflow-y: auto`），頂部保留精簡半透明毛玻璃固定列（分類標籤＋顯眼「關閉」鈕），正文、折扣碼、社群引述與底部操作列一起捲動，避免高字級下夾扁正文：
- **手機版（`< 860px`）**：滿版覆蓋視窗（`inset: 0; width: 100%`），由底部滑入。
- **桌機版（`≥ 860px`）**：維持右側滑出抽屜（預設寬度 `min(540px, 100vw)`）；當文字縮放切至 `160%` 或 `200%`（`html[data-large-scale="true"]`）時，仍維持右側抽屜形式，並將寬度加寬至最多 `min(680px, 100vw)`。
- **操作列配置**：抽屜內唯一實心深色主按鈕為 **「前往 Threads 原文 ↗」**；下方三個次要按鈕（`flex-wrap` 自適應換行）依序為 **「收藏／已收藏」**、**「LINE 分享」**、**「複製連結」**。

### 5.2 折扣碼與誠實複製
- 折扣碼集中呈現於詳情內（虛線框等寬膠囊、`≥ 44px` 高、支援 `overflow-wrap: anywhere` 防止長碼在 `320px @ 200%` 溢位）。
- 點擊折扣碼或「複製連結」時，依序嘗試 `navigator.clipboard.writeText` 與 `document.execCommand('copy')`；僅在實際成功時顯示「已複製」Toast，若雙雙失敗則彈出底部**手動複製提示列**（`#manualCopyBar`，含預先選取的唯讀輸入框與關閉鈕）。

### 5.3 Threads 與 LINE 分享
- 所有外部原文連結皆指向對應 Threads 貼文（`target="_blank" rel="noopener"`）。
- **LINE 分享**採用 `https://social-plugins.line.me/lineit/share?url=...`，且分享目標網址自動帶入 `?deal=<id>&openExternalBrowser=1`，讓台灣使用者從 LINE 點開時自動跳出內建瀏覽器，避免 `localStorage` 與版面異常。

---

## 6. 資料與資源架構

- **資料分離**：所有優惠條目與更新時間集中於靜態檔 [deals-data.js](./deals-data.js)（`window.BRIEF_DEALS_META` 與 `window.BRIEF_DEALS`），零建置流程，本機 `file://` 與 Cloudflare Workers Assets 皆可直接運行。
- **圖示系統**：所有介面圖示使用 HTML 內嵌 SVG `<symbol>` Sprite，不依賴外部圖示 CDN，亦不用系統風格不一的 Emoji 作為 UI 圖示。
- **部署忽略**：[.assetsignore](./.assetsignore) 排除 `.git`、`.agents`、`node_modules`、`package*.json` 與 `wrangler.json`。

---

## 7. 本站專屬驗收情境（Deals Acceptance Scenarios）

維護或改版優惠頁時，除執行 [DESIGN.md](./DESIGN.md) 的通用檢核表外，須通過以下本站情境：

1. **`320×568 @ 100%` 窄手機清單**：零水平溢位、「文字大小」標籤可見、搜尋框滿寬且右緣可見、全部 7 個分類換行完整呈現；檢查最長標題卡片（如 PS5 / Switch 2、酷航促銷）與 5 組折扣碼卡片（蝦皮 1212）無破版。
2. **`320×568 @ 200%` 高縮放詳情閱讀**：切換至 `200%` 後開啟蝦皮 1212（含 5 組折扣碼）詳情，確認零水平溢位、正文與 5 組折扣碼及底部 4 顆操作鈕皆可順暢捲讀，頂部「關閉」鈕持續固定可見。
3. **`390×844 @ 100%` 手機首屏**：一進頁面即可看到搜尋欄、全部 7 個分類，以及第一張優惠卡片的標題、折扣重點與「看優惠詳情 ›」主按鈕；所有主要互動區 `≥ 44px`。
4. **`1280×800 @ 100%` 桌機雙欄**：雙欄白卡片對齊整齊、顯示 2 行摘要；開啟詳情時右側抽屜平滑展開，背景呈現微霧遮罩。
5. **焦點與誠實回饋**：
   - 鍵盤選取 `Steam` / `全部` 分類後焦點留在原分類鈕；
   - 卡片與詳情內切換「收藏」後焦點不遺失；
   - 在卡片「看優惠詳情」按 `Enter` 開啟詳情 → 焦點立即落在「關閉」鈕 → `Tab` / `Shift+Tab` 鎖定在抽屜內 → 抽屜內切換收藏後按 `Escape` 關閉 → 捲回並聚焦原卡片的「看優惠詳情」；
   - 複製成功顯示「已複製」Toast；模擬複製失敗時不顯示「已複製」，改顯示 `#manualCopyBar` 手動複製提示列。

---

## 8. 優惠頁內容與設計 Do's and Don'ts
- **Do**：每則優惠皆明確顯示精確發文時間與具體折扣幅度或價格（如史低 -90%、現折 $5,000）。
- **Do**：凡含優惠券代碼的情報，皆於 `deals-data.js` 的 `codes` 陣列提供結構化資料供一鍵複製。
- **Don't**：在嚴格 4 字級之外任意新增零散字體大小。
- **Don't**：收錄無具體折扣的生活流水帳、美妝服飾、日常消耗品或未經證實的促銷傳聞。
- **Don't**：在列表卡片放入高飽和重陰影、干擾性廣告橫幅或平台不一致的介面 Emoji。
