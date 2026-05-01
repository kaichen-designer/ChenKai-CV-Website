# ChenKai CV Website - 程式重點與特色說明

## 📋 專案概述

這是一個**純前端個人履歷作品集網站**，使用 HTML、CSS、JavaScript 開發，部署於 GitHub Pages。網站採用現代化的設計系統和互動體驗，展現設計師的專業形象。

---

## 🎨 **一、整體架構與設計系統**

### 1.1 HTML 結構（index.html）

**四大主要區塊：**
- `#profile` - 個人簡介與技能區
- `#works` - 作品集展示區
- `#vision` - 願景與成長區
- `#contact` - 聯絡資訊與表單區

**語義化標籤：**
- 使用 `<section>` 區分主要內容區塊
- 使用 `<nav>` 建立導覽列
- 使用 `<header>`、`<main>`、`<footer>` 建立頁面結構
- 使用 `aria-label` 提升無障礙性

### 1.2 CSS 設計系統（style.css）

**CSS 變數系統（Design Tokens）：**
```css
:root {
  --bg: #FFFFFF;              /* 純白背景 */
  --text: #2D2D2D;            /* 深碳灰文字 */
  --accent: #1A5AD7;          /* 專業暗藍色 */
  --spacing-xs: 8px;          /* 8px 倍數間距系統 */
  --transition-fast: 0.2s ease; /* 統一的過渡動畫 */
}
```

**設計特色：**
- ✅ **統一配色系統**：純白背景、深碳灰文字、暗藍色強調
- ✅ **8px 倍數間距系統**：確保視覺一致性
- ✅ **無區塊底框設計**：減少分區切割感，使用左側細膠囊裝飾線
- ✅ **專業無襯線字體**：使用 Google Fonts 的 Inter 字體

---

## ⚡ **二、核心 JavaScript 功能（script.js）**

### 2.1 平滑滾動導航
```javascript
// 點擊導覽連結時平滑滾動到對應區塊
// 自動計算固定導覽列的高度偏移
window.scrollTo({ top: offsetTop, behavior: "smooth" });
```

### 2.2 Scroll Reveal 動畫
```javascript
// 使用 IntersectionObserver API 實現滾動時的元素淡入動畫
// 當元素進入視窗 12% 時觸發動畫
const observer = new IntersectionObserver(/* ... */, {
  threshold: 0.12,
  rootMargin: "0px 0px -40px 0px"
});
```

**特色：**
- 性能優化：使用原生 API，無需額外套件
- 漸進增強：不支援的瀏覽器自動顯示內容

### 2.3 收合式區塊（Accordion）

**三種收合式區塊：**
1. **Profile Accordion** - 學歷、工作經驗、得獎經歷、技能
2. **Vision Accordion** - Strategic Objectives、IDP
3. **Content Items** - 其他可摺疊內容

**功能特點：**
- 點擊標題展開/收合內容
- 收合時顯示預覽文字
- 線性動畫過渡（cubic-bezier）
- 圖標旋轉動畫

### 2.4 作品集燈箱（Lightbox）

**雙模式顯示：**
- **圖片模式**：顯示作品縮圖的大圖
- **PDF 模式**：使用 `<iframe>` 嵌入 PDF 文件

**PDF 顯示優化：**
```javascript
// 自動適應視窗大小，完整顯示首頁
const pdfUrl = `${pdfFile}#page=1#zoom=page-fit#view=FitH#toolbar=1`;
```

**互動功能：**
- 點擊作品縮圖開啟燈箱
- ESC 鍵或點擊關閉按鈕關閉
- 平滑的縮放動畫（scale transform）

### 2.5 自動調整文字區域高度
```javascript
// 訊息欄隨文字輸入自動增加高度，寬度固定
messageTextarea.style.height = `${messageTextarea.scrollHeight}px`;
```

### 2.6 表單處理
- 前端表單驗證
- 提交後顯示感謝訊息
- 自動清空表單欄位
- 2.6 秒後重置狀態

### 2.7 照片載入檢測
```javascript
// 檢測照片是否成功載入
// 失敗時顯示提示訊息
profilePhoto.addEventListener("error", () => {
  avatarContainer.classList.add("no-image");
});
```

---

## 🎯 **三、視覺設計特色**

### 3.1 導覽列（Navbar）

**技術實現：**
- `position: sticky` - 固定於頂部
- `backdrop-filter: blur(20px)` - 磨砂玻璃效果
- `border-radius: 999px` - 膠囊形狀
- 滾動時背景透明度增加

### 3.2 左側裝飾線

**設計概念：**
- 細膠囊狀垂直線條（3px 寬）
- 位置：`left: -30px`（更靠左）
- 顏色：暗藍色（`#1A5AD7`）
- 透明度：0.4（桌面端）

### 3.3 作品集網格

**響應式網格系統：**
```css
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-lg);
}
```

**Hover 效果：**
- 圖片輕微放大（`scale(1.08)`）
- 半透明遮罩層
- "View Case Study" 文字顯示
- 圓角陰影（`border-radius: 12px`）

### 3.4 無區塊底框設計

**設計理念：**
- 移除所有 section 的背景框、邊框、陰影
- 使用留白和細線分隔內容
- 減少視覺切割感，呈現更流暢的頁面

---

## 📱 **四、響應式設計（Responsive Design）**

### 4.1 斷點系統

```css
/* 平板：768px - 1024px */
@media (min-width: 768px) and (max-width: 1024px) { /* ... */ }

/* 手機：最大 768px */
@media (max-width: 768px) { /* ... */ }

/* 小手機：最大 480px */
@media (max-width: 480px) { /* ... */ }
```

### 4.2 觸控優化

- 最小點擊區域：44px × 44px（iOS 標準）
- 移除 hover 效果（觸控設備）
- 使用 `:active` 狀態提供觸覺回饋
- 表單輸入字體大小：16px（防止 iOS 自動縮放）

### 4.3 手機端適配

- 導覽列改為垂直堆疊
- 作品集網格改為單欄
- Profile 區域改為垂直佈局
- 左側裝飾線自動隱藏

---

## ⚙️ **五、性能優化**

### 5.1 圖片優化

```html
<!-- 關鍵圖片預載入 -->
<link rel="preload" href="profile-photo.jpg.jpg" as="image" />

<!-- 延遲載入非關鍵圖片 -->
<img loading="lazy" decoding="async" />
```

### 5.2 CSS 優化

- 使用 CSS 變數減少重複代碼
- 合併重複的樣式定義
- 使用 `transform` 和 `opacity` 實現動畫（GPU 加速）

### 5.3 JavaScript 優化

- 使用事件委派減少監聽器
- IntersectionObserver 替代 scroll 事件
- 防抖（debounce）處理（如需要）

---

## 🔧 **六、特殊功能實現**

### 6.1 動態年份顯示
```javascript
// 自動更新版權年份
yearSpan.textContent = new Date().getFullYear().toString();
```

### 6.2 按鈕樣式保護
```css
/* 確保按鈕在特定區域內保持正常 hover 效果 */
.btn:hover {
  color: #FFFFFF !important;
  background: var(--accent-hover) !important;
}
```

### 6.3 照片區域 hover 效果移除
```css
/* 移除照片區域的所有 hover 效果 */
.profile-left.reveal-on-scroll:hover {
  box-shadow: none !important;
  transform: none !important;
}
```

---

## 📊 **七、程式碼統計**

- **HTML 行數**：約 623 行
- **CSS 行數**：約 2,607 行
- **JavaScript 行數**：約 382 行
- **總計**：約 3,612 行

**功能模組：**
- 39 個 JavaScript 函數/事件監聽器
- 57 個 accordion/lightbox/reveal 相關功能
- 完整的響應式斷點系統

---

## 🎓 **八、技術亮點總結**

### ✅ **現代化前端技術**
1. **CSS Grid & Flexbox** - 響應式佈局
2. **CSS Variables** - 設計系統管理
3. **IntersectionObserver API** - 性能優化的滾動動畫
4. **Backdrop Filter** - 磨砂玻璃效果
5. **CSS Transitions** - 流暢的動畫過渡

### ✅ **使用者體驗優化**
1. **平滑滾動** - 導覽體驗
2. **漸進式載入** - 圖片延遲載入
3. **觸控友好** - 44px 最小點擊區域
4. **無障礙設計** - 語義化 HTML、ARIA 標籤

### ✅ **設計系統**
1. **統一的間距系統** - 8px 倍數
2. **一致的配色方案** - CSS 變數管理
3. **專業的字體系統** - Inter 字體家族
4. **簡約的視覺語言** - 無多餘裝飾

---

## 🔗 **相關檔案**

- `index.html` - 主要 HTML 結構
- `style.css` - 樣式表（設計系統）
- `script.js` - JavaScript 互動功能
- `RESUME_SETUP.md` - 履歷 PDF 設定說明
- `PDF_SETUP.md` - 作品集 PDF 設定說明

---

## 📝 **總結**

這是一個**高度優化的現代化個人作品集網站**，展現了：
- 🎨 **專業的視覺設計** - 簡約、現代、一致
- ⚡ **流暢的使用者體驗** - 平滑動畫、響應式設計
- 🔧 **優良的程式碼品質** - 模組化、可維護、性能優化
- 📱 **完整的響應式支援** - 適配所有裝置

適合作為**設計師作品集**或**個人履歷網站**的參考範例。
