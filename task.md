# 執行任務 Tasks — 真相大白 互動網頁

> 依建議順序拆解，每個任務標示預估時數與完成判準。全部完成後即可交付單一 `index.html`。

---

## 里程碑 M1 — 骨架與設計系統（預估 2h）

### T1.1 建立 `index.html` 基礎骨架
- [ ] HTML5 doctype、`lang="zh-Hant"`、viewport meta（`width=device-width, initial-scale=1, viewport-fit=cover`）。
- [ ] 引入 Google Fonts `Noto Sans TC`。
- [ ] 建立 `<style>`、`<script>` 區塊預留。
- **判準**：手機瀏覽器開啟顯示空白頁，無 console 錯誤。

### T1.2 建立 CSS 設計系統
- [ ] 定義 CSS 變數：主色、字級、間距、圓角、陰影。
- [ ] 定義通用 class：`.btn`、`.card`、`.stage`。
- [ ] Mobile-first media query 斷點（480 / 768）。
- **判準**：可在 DevTools 切換三種裝置寬度無破版。

### T1.3 建立全螢幕舞台（Stage）容器
- [ ] `.stage` 佔滿 `100dvh`，安全區域 `env(safe-area-inset-*)`。
- [ ] 淡入/淡出切換動畫（CSS keyframe）。
- **判準**：能以 JS 切換兩個假舞台，有過場動畫。

---

## 里程碑 M2 — 主畫面 Hub（預估 2h）

### T2.1 繪製 4×4 拼圖板
- [ ] 用 CSS Grid 或 inline SVG 繪製 16 塊拼圖（含凸凹）。
- [ ] 預設暗色、未收集狀態。
- **判準**：手機上比例正確、對齊中央。

### T2.2 拼圖塊狀態與點擊
- [ ] 每塊帶 `data-level` 屬性（1–13）。
- [ ] 點擊觸發進入對應關卡。
- [ ] 已完成關卡的拼圖顯示金光。
- **判準**：點擊任一拼圖塊能 console 印出關卡編號。

### T2.3 進度條與標題
- [ ] 上方顯示「真相大白 — 尋回失落的幸福拼圖」。
- [ ] 下方顯示 `已拾回 X / 13` 進度文字。
- **判準**：關卡狀態改變後，進度同步更新。

### T2.4 `localStorage` 進度儲存
- [ ] 遊戲狀態物件 `{ completed: [1,2,...] }`。
- [ ] 載入時還原；每關通過後寫入。
- [ ] 重玩按鈕可清空。
- **判準**：重新整理後已完成的拼圖仍亮。

---

## 里程碑 M3 — 關卡框架（預估 2h）

### T3.1 關卡資料結構
- [ ] 以 JS 陣列定義 13 關：`{ id, title, subtitle, body, interaction, pieceIndex }`。
- [ ] 文案全部來自 PDF（見 plan.md）。
- **判準**：`LEVELS.length === 13`。

### T3.2 關卡渲染引擎
- [ ] `renderLevel(id)` 根據 `interaction` 類型渲染不同 UI。
- [ ] 通用「完成」按鈕顯示條件：互動完成後才啟用。
- **判準**：可手動切換到任一關卡並回到 Hub。

### T3.3 關卡過場與拼圖吸附動畫
- [ ] 通關後：拼圖塊從關卡畫面飛回 Hub 對應位置。
- [ ] 附加金色光芒粒子（CSS）。
- **判準**：動畫流暢、手機無卡頓。

---

## 里程碑 M4 — 13 關實作（預估 5–7h）

> 每關 20–40 分鐘。互動類型建議封裝成 8–10 種共用元件。

### T4.1 互動元件庫
- [ ] `click-reveal`（點擊揭露）
- [ ] `drag-drop`（拖曳配對）
- [ ] `multi-choice`（選擇題）
- [ ] `sequence-tap`（依序點擊節點）
- [ ] `torch-light`（手電筒拖曳照亮）
- [ ] `coin-insert`（連續投幣）
- [ ] `mask-peel`（面具翻開）
- [ ] `chain-break`（鎖鏈斷裂）
- [ ] `plug-connect`（插頭連接）
- [ ] `prayer-agree`（逐句同意禱告）

### T4.2 逐關實作
- [ ] L1 開場：`click-reveal`
- [ ] L2 販賣機：`multi-choice` + ERROR 章
- [ ] L3 四份大禮：`sequence-tap`
- [ ] L4 禁果：`drag-drop`（明→暗色調轉換）
- [ ] L5 罪的迷思：`multi-choice` + `sequence-tap` 四症狀
- [ ] L6 心口不一：`drag-drop` 撕裂動畫
- [ ] L7 光照進黑暗：`torch-light`
- [ ] L8 花錢消災：`coin-insert`
- [ ] L9 假神面具：`mask-peel`
- [ ] L10 十字架：`chain-break`
- [ ] L11 接軌：`plug-connect`
- [ ] L12 決志禱告：`prayer-agree`
- [ ] L13 最後拼圖：`click-reveal`（中央拼圖歸位）

**每關判準**：手機上可完整互動、完成後自動回 Hub 並更新進度。

---

## 里程碑 M5 — 結局與分享（預估 1.5h）

### T5.1 結局頁
- [ ] 集滿 13 塊後觸發全拼圖發光動畫。
- [ ] 顯示祝福文字與三顆按鈕。
- **判準**：只在 13 關全通時出現。

### T5.2 見證卡下載
- [ ] 以 `<canvas>` 合成圖片（拼圖 + 祝福文字 + 日期）。
- [ ] 提供「儲存到相簿」下載 PNG。
- **判準**：手機 Safari / Chrome 皆能下載。

### T5.3 同工聯絡入口
- [ ] 檔頭常數區預留 `CONTACT_URL`（可填 LINE、mailto、表單）。
- [ ] 未設定時按鈕隱藏。
- **判準**：修改常數後按鈕正確顯示連結。

---

## 里程碑 M6 — 音效與細節（預估 1h）

### T6.1 音效
- [ ] Inline base64 短音效：拼圖吸附、光芒、按鈕。
- [ ] 右上角靜音切換按鈕（狀態存 `localStorage`）。
- **判準**：預設靜音；開啟後互動有聲音。

### T6.2 無障礙
- [ ] 所有互動元件有 `aria-label`。
- [ ] 鍵盤 Tab 順序合理。
- [ ] 文字對比 ≥ WCAG AA。
- **判準**：Lighthouse Accessibility ≥ 90。

### T6.3 載入優化
- [ ] 圖片使用 inline SVG 或壓縮後 base64。
- [ ] Hub 以外的關卡 lazy render。
- **判準**：Lighthouse Performance ≥ 85（手機模擬）。

---

## 里程碑 M7 — 測試與交付（預估 1h）

### T7.1 裝置測試
- [ ] iPhone Safari（直 / 橫）
- [ ] Android Chrome
- [ ] iPad
- [ ] Desktop Chrome / Edge
- **判準**：四種環境完整走完無破圖。

### T7.2 內容審閱
- [ ] 與 PDF 對照，每關文字一致。
- [ ] 請 1–2 位非信徒朋友試玩、記錄卡關處。
- **判準**：文案準確；可獨立操作完成。

### T7.3 交付
- [ ] 將 `index.html` 放入本資料夾。
- [ ] 撰寫簡短 `README`（開啟方式、同工可調整的常數）。
- **判準**：雙擊 `index.html` 即可播放。

---

## 總預估工時
**約 14–16 小時**（單人全職約 2 個工作天）。

## 風險與備案
| 風險 | 備案 |
|---|---|
| 動畫在低階手機卡頓 | 偵測 `prefers-reduced-motion`，降級為淡入淡出 |
| 單檔 HTML 過大 | 圖片外連（開 `assets/` 資料夾），放棄單檔限制 |
| 關卡互動過複雜 | 優先完成 L1/L2/L3/L12/L13，其餘關卡降級為純翻頁 |
| iOS Safari canvas 下載限制 | 改為「長按圖片儲存」提示 |
