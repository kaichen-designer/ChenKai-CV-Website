# ChenKai CV Website - 逐行程式說明文件

## 📄 目錄
1. [HTML 結構說明](#html-結構說明)
2. [CSS 樣式說明](#css-樣式說明)
3. [JavaScript 功能說明](#javascript-功能說明)

---

## HTML 結構說明

### 1. 文件頭部（Head Section）

```html
<!DOCTYPE html>
```
**說明**：宣告這是 HTML5 文件

```html
<html lang="zh-Hant">
```
**說明**：設定網頁語言為繁體中文，有助於 SEO 和無障礙性

```html
<meta charset="UTF-8" />
```
**說明**：設定字元編碼為 UTF-8，確保中文正確顯示

```html
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
```
**說明**：額外的編碼宣告，確保瀏覽器正確解析中文

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes" />
```
**說明**：
- `width=device-width`：讓網頁寬度等於裝置寬度
- `initial-scale=1.0`：初始縮放比例為 100%
- `maximum-scale=5.0`：允許最大縮放 5 倍
- `user-scalable=yes`：允許使用者縮放（無障礙考量）

```html
<title>Chen Kai | Personal CV</title>
```
**說明**：瀏覽器標籤頁顯示的標題

```html
<link rel="preload" href="profile-photo.jpg.jpg" as="image" />
```
**說明**：預載入關鍵圖片，提升載入速度

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
```
**說明**：載入 Google Fonts 的 Inter 字體，包含多種字重（300-800）

---

### 2. 導覽列（Navbar）

```html
<header class="navbar">
```
**說明**：語義化標籤，表示頁面頂部導覽區域

```html
<a href="#profile" class="logo">ChenKai</a>
```
**說明**：Logo 連結，點擊會滾動到 Profile 區塊

```html
<nav class="nav-links">
```
**說明**：導覽連結容器，使用語義化 `<nav>` 標籤

```html
<a href="#profile">Profile</a>
<a href="#works">Portfolio</a>
<a href="#vision">Vision & Growth</a>
<a href="#contact">Get in Touch</a>
```
**說明**：四個主要區塊的導覽連結，使用錨點（#）連結

---

### 3. Profile 區域（個人簡介）

```html
<section id="profile" class="section">
```
**說明**：
- `id="profile"`：唯一識別碼，用於導覽連結
- `class="section"`：統一的區塊樣式類別

```html
<div class="section-header">
  <p class="eyebrow">PROFILE</p>
  <h2>個人簡介</h2>
</div>
```
**說明**：
- `eyebrow`：小標題樣式（英文大寫）
- `h2`：主要標題（中文）

```html
<div class="profile-layout">
```
**說明**：Profile 區域的左右分欄容器

```html
<div class="profile-left reveal-on-scroll">
```
**說明**：
- `profile-left`：左側區域（照片和簡介）
- `reveal-on-scroll`：滾動時淡入動畫的觸發類別

```html
<img 
  src="profile-photo.jpg.jpg" 
  alt="Chen Kai" 
  class="profile-photo" 
  width="400"
  height="533"
  fetchpriority="high"
  loading="eager"
/>
```
**說明**：
- `width`、`height`：預設尺寸，防止版面跳動
- `fetchpriority="high"`：高優先級載入
- `loading="eager"`：立即載入（不延遲）

```html
<div class="profile-accordion">
```
**說明**：收合式區塊容器（Accordion 手風琴效果）

```html
<div class="profile-accordion-item">
  <div class="profile-accordion-header">
```
**說明**：可點擊的標題區域，點擊後展開/收合內容

```html
<div class="profile-accordion-preview">
  <p class="profile-accordion-preview-text">...</p>
</div>
```
**說明**：收合時顯示的預覽文字

```html
<div class="profile-accordion-content">
```
**說明**：展開時顯示的完整內容

---

### 4. Portfolio 區域（作品集）

```html
<section id="works" class="section">
```
**說明**：作品集區塊，`id="works"` 對應導覽連結

```html
<div class="portfolio-item reveal-on-scroll" data-pdf="Cradle.pdf">
```
**說明**：
- `reveal-on-scroll`：滾動動畫
- `data-pdf="Cradle.pdf"`：自訂屬性，標記此作品有 PDF 檔案

```html
<div class="portfolio-image-wrapper">
  <img loading="lazy" decoding="async" />
```
**說明**：
- `loading="lazy"`：延遲載入，提升初始載入速度
- `decoding="async"`：非同步解碼，不阻塞渲染

```html
<div class="portfolio-overlay">
  <span class="portfolio-cta">View Case Study</span>
</div>
```
**說明**：Hover 時顯示的半透明遮罩層和文字

```html
<div class="portfolio-info">
  <h3 class="portfolio-title">生紅調酒</h3>
  <p class="portfolio-category">Product Design | 2023</p>
</div>
```
**說明**：作品標題和分類資訊

---

### 5. Vision 區域（願景與成長）

```html
<section id="vision" class="section">
```
**說明**：願景與成長區塊

```html
<div class="vision-cards">
  <div class="vision-card reveal-on-scroll">
```
**說明**：願景卡片容器，三張卡片並排顯示

```html
<div class="vision-accordion">
```
**說明**：收合式願景內容區塊

---

### 6. Contact 區域（聯絡資訊）

```html
<section id="contact" class="section">
```
**說明**：聯絡資訊區塊

```html
<div class="contact-grid">
```
**說明**：左右兩欄佈局（聯絡資訊 + 表單）

```html
<div class="contact-row">
  <i class="fa-solid fa-envelope"></i>
  <a href="mailto:kaichen1216@gmail.com">kaichen1216@gmail.com</a>
</div>
```
**說明**：
- `fa-solid fa-envelope`：Font Awesome 圖標
- `mailto:`：點擊開啟郵件程式

```html
<form class="contact-form reveal-on-scroll">
  <div class="field">
    <label for="name">姓名</label>
    <input id="name" type="text" required />
  </div>
```
**說明**：
- `for="name"`：標籤與輸入框關聯（無障礙性）
- `required`：必填欄位驗證

```html
<textarea id="message" rows="4" required></textarea>
```
**說明**：多行文字輸入框，會自動調整高度

---

### 7. 燈箱（Lightbox）

```html
<div class="portfolio-lightbox" id="portfolioLightbox">
  <img class="portfolio-lightbox-image" id="lightboxImage" />
  <iframe class="portfolio-lightbox-pdf" id="lightboxPdf" />
</div>
```
**說明**：
- 全螢幕遮罩層，顯示作品大圖或 PDF
- `iframe`：用於嵌入 PDF 文件

---

## CSS 樣式說明

### 1. CSS 變數系統（Design Tokens）

```css
:root {
  --bg: #FFFFFF;
```
**說明**：定義純白色背景變數，全站統一使用

```css
  --accent: #1A5AD7;
```
**說明**：專業暗藍色，用於按鈕、連結、強調元素

```css
  --spacing-xs: 8px;
  --spacing-sm: 16px;
  --spacing-md: 24px;
```
**說明**：8px 倍數間距系統，確保視覺一致性

```css
  --transition-fast: 0.2s ease;
  --transition-normal: 0.3s ease;
```
**說明**：統一的動畫過渡時間

---

### 2. 基礎樣式

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```
**說明**：所有元素使用 border-box 盒模型，padding 和 border 包含在寬度內

```css
html {
  scroll-behavior: smooth;
  scroll-padding-top: 100px;
}
```
**說明**：
- `scroll-behavior: smooth`：平滑滾動效果
- `scroll-padding-top: 100px`：為固定導覽列預留空間

```css
body {
  font-family: "Inter", "Roboto", system-ui, ...;
  -webkit-font-smoothing: antialiased;
}
```
**說明**：
- 字體優先順序：Inter → Roboto → 系統字體
- `antialiased`：字體平滑渲染（macOS）

---

### 3. 導覽列樣式

```css
.navbar {
  position: sticky;
  top: var(--spacing-sm);
```
**說明**：固定於頂部，距離頂部 16px

```css
  backdrop-filter: blur(20px) saturate(180%);
```
**說明**：磨砂玻璃效果，背景模糊 20px，飽和度 180%

```css
  border-radius: 999px;
```
**說明**：膠囊形狀（完全圓角）

```css
.navbar.scrolled {
  background: rgba(255, 255, 255, 0.9);
}
```
**說明**：滾動時背景更不透明（JavaScript 動態添加）

---

### 4. 左側裝飾線

```css
main::before {
  content: "";
  position: fixed;
  left: -30px;
```
**說明**：使用偽元素創建裝飾線，位置在左側 -30px

```css
  width: 3px;
  background: var(--accent);
  border-radius: 0 999px 999px 0;
```
**說明**：
- 3px 寬的細線
- 右側圓角（膠囊狀）

```css
.section::before {
  left: -60px;
```
**說明**：每個 section 也有裝飾線，位置更靠左（-60px）

---

### 5. 作品集樣式

```css
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
```
**說明**：響應式網格，每項最少 300px，自動適應容器寬度

```css
.portfolio-item {
  border-radius: 12px;
  overflow: hidden;
```
**說明**：12px 圓角，隱藏溢出內容

```css
.portfolio-item:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  transform: translateY(-2px);
}
```
**說明**：
- Hover 時顯示陰影
- 向上移動 2px（浮凸效果）
- 陰影自動遵循 `border-radius`

```css
.portfolio-image-wrapper img {
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
```
**說明**：圖片放大動畫，使用貝茲曲線緩動函數

```css
.portfolio-overlay {
  opacity: 0;
  transition: opacity 0.3s ease;
}
```
**說明**：預設透明，hover 時顯示

---

### 6. 收合式區塊（Accordion）

```css
.profile-accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}
```
**說明**：
- 收合時高度為 0
- 使用 `max-height` 實現平滑動畫

```css
.profile-accordion-item.active .profile-accordion-content {
  max-height: 2000px;
  opacity: 1;
}
```
**說明**：展開時設定最大高度（足夠大），顯示內容

```css
.profile-accordion-icon {
  transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
```
**說明**：向下箭頭圖標，展開時旋轉 180 度

---

### 7. 響應式設計

```css
@media (max-width: 768px) {
  .portfolio-grid {
    grid-template-columns: 1fr;
  }
```
**說明**：手機端改為單欄佈局

```css
  main::before {
    display: none;
  }
```
**說明**：手機端隱藏左側裝飾線

```css
  .contact-form input,
  .contact-form textarea {
    font-size: 16px;
  }
```
**說明**：16px 字體大小，防止 iOS 自動縮放

---

## JavaScript 功能說明

### 1. 年份顯示

```javascript
const yearSpan = document.getElementById("year");
if (yearSpan) {
  yearSpan.textContent = new Date().getFullYear().toString();
}
```
**說明**：
- 取得版權年份元素
- 動態設定為當前年份（2026）
- 使用 `if` 檢查元素是否存在（防錯）

---

### 2. 平滑滾動

```javascript
document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
```
**說明**：選取所有以 `#` 開頭的連結（錨點連結）

```javascript
  anchor.addEventListener("click", function (e) {
    const href = this.getAttribute("href");
```
**說明**：監聽點擊事件，取得連結的 href 屬性

```javascript
    if (href !== "#" && href.length > 1) {
      e.preventDefault();
```
**說明**：
- 排除空連結（`#`）
- `preventDefault()`：阻止預設跳轉行為

```javascript
      const offsetTop = target.offsetTop - 100;
      window.scrollTo({
        top: offsetTop,
        behavior: "smooth",
      });
```
**說明**：
- 計算目標位置，減去 100px（導覽列高度）
- 平滑滾動到目標位置

---

### 3. 照片載入檢測

```javascript
profilePhoto.addEventListener("load", () => {
  profilePhoto.classList.add("loaded");
  avatarContainer.classList.remove("no-image");
});
```
**說明**：
- 照片載入成功時，添加 `loaded` 類別
- 移除 `no-image` 類別（隱藏錯誤提示）

```javascript
profilePhoto.addEventListener("error", () => {
  avatarContainer.classList.add("no-image");
});
```
**說明**：載入失敗時顯示錯誤提示

```javascript
if (profilePhoto.complete && profilePhoto.naturalHeight !== 0) {
```
**說明**：檢查圖片是否已從快取載入

---

### 4. Scroll Reveal 動畫

```javascript
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("is-visible");
        observer.unobserve(entry.target);
      }
    });
  },
  {
    threshold: 0.12,
    rootMargin: "0px 0px -40px 0px",
  }
);
```
**說明**：
- 使用 IntersectionObserver API 監聽元素進入視窗
- `threshold: 0.12`：元素 12% 進入視窗時觸發
- `rootMargin: "0px 0px -40px 0px"`：底部提前 40px 觸發
- 觸發後添加 `is-visible` 類別，並停止監聽（性能優化）

---

### 5. 表單處理

```javascript
contactForm?.addEventListener("submit", (e) => {
  e.preventDefault();
```
**說明**：
- `?.`：可選鏈運算符，表單不存在時不執行
- 阻止表單預設提交行為

```javascript
  statusEl.textContent = "感謝您的訊息，我會儘快回覆！";
```
**說明**：顯示感謝訊息

```javascript
  setTimeout(() => {
    statusEl.textContent = "";
    contactForm.classList.remove("is-sent");
  }, 2600);
```
**說明**：2.6 秒後清除訊息，重置表單狀態

---

### 6. 自動調整文字區域高度

```javascript
function autoResizeTextarea() {
  messageTextarea.style.height = "auto";
  messageTextarea.style.height = `${messageTextarea.scrollHeight}px`;
}
```
**說明**：
- 先設為 `auto` 取得正確高度
- 再設為 `scrollHeight`（內容實際高度）

```javascript
messageTextarea.addEventListener("input", autoResizeTextarea);
```
**說明**：監聽輸入事件，每次輸入時自動調整高度

---

### 7. 收合式區塊功能

```javascript
profileAccordionItems.forEach((item) => {
  const header = item.querySelector(".profile-accordion-header");
  header.addEventListener("click", () => {
    item.classList.toggle("active");
  });
});
```
**說明**：
- 為每個收合區塊添加點擊事件
- `toggle("active")`：切換展開/收合狀態

---

### 8. 作品集燈箱功能

```javascript
portfolioItems.forEach((item) => {
  item.addEventListener("click", () => {
    const pdfFile = item.getAttribute("data-pdf");
```
**說明**：檢查作品是否有 `data-pdf` 屬性

```javascript
    if (pdfFile) {
      isPdfView = true;
      lightboxImage.style.display = "none";
      lightboxPdf.style.display = "block";
```
**說明**：有 PDF 時，隱藏圖片，顯示 PDF iframe

```javascript
      const pdfUrl = `${pdfFile}#page=1&zoom=page-fit&view=FitH&toolbar=1`;
      lightboxPdf.src = pdfUrl;
```
**說明**：
- `#page=1`：顯示第一頁
- `zoom=page-fit`：適應頁面大小
- `view=FitH`：適應寬度（Firefox）
- `toolbar=1`：顯示工具欄

```javascript
      lightbox.classList.add("active");
      document.body.style.overflow = "hidden";
```
**說明**：
- 顯示燈箱
- 禁止背景滾動

```javascript
    } else {
      // 顯示圖片模式
      const rect = img.getBoundingClientRect();
      originalImageData = {
        x: rect.left,
        y: rect.top,
        width: rect.width,
        height: rect.height,
      };
```
**說明**：儲存原始圖片位置和尺寸，用於關閉動畫

```javascript
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          lightboxImage.style.position = "";
          // ...
        });
      });
```
**說明**：使用雙重 `requestAnimationFrame` 確保動畫流暢

---

### 9. 關閉燈箱

```javascript
function closeLightbox() {
  if (isPdfView) {
    lightbox.classList.add("closing");
    setTimeout(() => {
      lightbox.classList.remove("active", "closing");
      lightboxPdf.src = "";
    }, 400);
```
**說明**：PDF 模式直接關閉，400ms 動畫時間

```javascript
  } else {
    // 圖片模式：縮小動畫
    lightboxImage.style.position = "fixed";
    lightboxImage.style.left = `${originalImageData.x}px`;
    // ...
```
**說明**：圖片模式恢復到原始位置和尺寸

```javascript
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape" && lightbox.classList.contains("active")) {
    closeLightbox();
  }
});
```
**說明**：ESC 鍵關閉燈箱

---

## 🎯 重點總結

### HTML 重點
- ✅ 語義化標籤（`<section>`、`<nav>`、`<header>`）
- ✅ 無障礙性（`alt`、`aria-label`、`for` 關聯）
- ✅ 性能優化（`loading="lazy"`、`preload`）
- ✅ 結構化資料（`data-pdf` 自訂屬性）

### CSS 重點
- ✅ CSS 變數系統（統一管理設計 tokens）
- ✅ 8px 倍數間距系統
- ✅ 響應式設計（三個主要斷點）
- ✅ 現代化效果（backdrop-filter、transform、transition）

### JavaScript 重點
- ✅ 原生 API（IntersectionObserver、requestAnimationFrame）
- ✅ 事件委派和防錯處理
- ✅ 性能優化（避免重複監聽、使用原生 API）
- ✅ 使用者體驗（平滑動畫、自動調整、鍵盤支援）

---

## 📚 學習要點

1. **設計系統**：CSS 變數統一管理顏色、間距、動畫
2. **性能優化**：圖片延遲載入、IntersectionObserver 替代 scroll 事件
3. **無障礙性**：語義化 HTML、ARIA 標籤、鍵盤支援
4. **響應式設計**：多斷點適配、觸控優化
5. **現代化技術**：CSS Grid、Flexbox、原生 JavaScript API
