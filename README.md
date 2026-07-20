# One Wood Limited — 官方網站

> 溫暖極簡・永續木作・Design & Build

---

## 🚀 快速部署

### GitHub Pages 免費部署（推薦）

本項目已完整配置，可直接部署到 GitHub Pages：

1. **上傳文件** - 將所有文件上傳到 GitHub repository
2. **啟用 Pages** - Settings → Pages → Source 選擇 `main` branch
3. **訪問網站** - `https://[你的用戶名].github.io/[repo名稱]/`

📖 **詳細步驟**：請參閱 [DEPLOYMENT.md](./DEPLOYMENT.md)  
📦 **文件打包**：請參閱 [DOWNLOAD-GUIDE.md](./DOWNLOAD-GUIDE.md)

**優勢**：
- ✅ 完全免費，無限流量
- ✅ 自動 HTTPS 加密
- ✅ 全球 CDN 加速
- ✅ Git 版本控制
- ✅ 支援自訂網域

---

## 🎯 專案概述

One Wood Limited 官方網站，專注於展示公司的設計理念、案例作品與聯絡資訊。網站以「溫暖極簡（Warm Minimalism）」為視覺基調，融入原木質感與永續綠色調，呼應公司核心價值。

**核心定位**：
- 成立於 2004 年，擁有 20 年專業經驗
- 專注永續材料（FSC、低 VOC、E0/E1 板材）
- 提供住宅與商業空間的 Design & Build 整合服務
- 450+ 完成項目

---

## ✨ 已完成功能

### 1. **品牌識別**
- ✅ 自訂 Logo（SVG 格式，融合樹木年輪與木作元素）
- ✅ 統一視覺系統（米白底、胡桃木色、森林綠 CTA）
- ✅ 木紋材質背景（低透明度鋪底）

### 2. **網站頁面**
- ✅ **首頁（index.html）**：
  - Hero 區塊（品牌宣言 + 數據展示）
  - 關於我們（三大核心價值）
  - 服務範疇（設計、工程、木作）
  - 精選案例（3 個代表案例）
  - 團隊介紹（3 位核心成員）
  - 聯絡表單（含地址、電話、WhatsApp）

- ✅ **案例列表頁（cases.html）**：
  - 展示 **3 個精選案例**（2 住宅 + 1 商業）
  - Sierra Sea（溫潤日系海景住宅）— 主推案例
  - 大角咀 亮賢居（綠色裝修住宅）
  - 旺角 Urban Oasis Café（商業空間）
  - 卡片式佈局，hover 動畫效果
  - 快速瀏覽案例資訊（面積、工期、年份）

- ✅ **Sierra Sea 案例詳情頁（cases/sierra-sea.html）**：
  - **10 張 AI 生成圖片**（nano-banana-2 模型）
  - **溫潤日系 Japandi 風格**概念圖
  - **完整圖片燈箱功能**：
    - 點擊任意圖片放大瀏覽
    - 鍵盤導航（左右鍵切換、ESC 關閉）
    - 觸控手勢支援
    - 圖片計數器顯示
  - 項目資訊卡片（面積、格局、工期、風格）
  - 設計亮點說明
  - CTA 按鈕（預約諮詢、致電）

- ✅ **大角咀 亮賢居案例詳情頁（cases/the-shining-heights.html）**：
  - **9 張 AI 生成圖片**（nano-banana-2 模型）
  - **綠色裝修住宅**風格（FSC / 低 VOC / E0 板材）
  - **完整圖片燈箱功能**
  - 項目資訊卡片
  - 綠色裝修亮點說明
  - CTA 按鈕

- ✅ **旺角 Urban Oasis Café 案例詳情頁（cases/urban-oasis-cafe.html）**：
  - **9 張 AI 生成圖片**（nano-banana-2 模型）
  - **商業空間設計**（動線優化 / 品牌整合 / ROI 導向）
  - **完整圖片燈箱功能**
  - 項目資訊卡片（含 +25% ROI 數據）
  - 商業設計亮點說明
  - CTA 按鈕

### 3. **技術實現**
- ✅ **CSS 系統（css/styles.css）**：
  - CSS Variables（顏色、字型、間距）
  - 完整響應式設計（桌面/平板/手機）
  - 動畫系統（滾動觸發、hover 效果）
  - 燈箱樣式（毛玻璃背景、平滑動畫）

- ✅ **JavaScript 功能（js/main.js）**：
  - 手機選單切換
  - **圖片燈箱（Lightbox）**：
    - 鍵盤導航（Left/Right/ESC）
    - 觸控手勢
    - 圖片預載
    - 滾動鎖定
  - 滾動動畫（Reveal on scroll）
  - 表單驗證（示範用）
  - 平滑滾動

### 4. **聯絡資訊**
- ✅ 電話：+852 2668 9712
- ✅ WhatsApp：+852 9555 5124
- ✅ Email：info@onewoodltd.com
- ✅ 地址：沙田火炭坳背灣街38-40號華衛工貿中心14樓1401A室

---

## 📁 檔案結構

```
/
├── index.html              # 首頁
├── cases.html              # 案例列表頁
├── logo.svg                # 公司 Logo（SVG）
├── css/
│   └── styles.css          # 全域樣式系統（8.7KB）
├── js/
│   └── main.js             # 互動功能（含燈箱）（4KB）
├── cases/
│   └── sierra-sea.html     # Sierra Sea 案例詳情頁（主推）
└── README.md               # 專案說明文檔
```

**總計**：
- 頁面數：5 頁（首頁 + 案例列表 + **3 個詳情頁**）
- 案例數：3 個（2 住宅 + 1 商業）
  - **Sierra Sea**（主推，含 10 張 AI 圖 + 燈箱）✅
  - **大角咀 亮賢居**（綠色裝修，含 9 張 AI 圖 + 燈箱）✅
  - **旺角 Urban Oasis Café**（商業空間，含 9 張 AI 圖 + 燈箱）✅
- 總圖片數：**28 張**（全部 AI 生成，nano-banana-2 模型）

---

## 🚀 使用方式

### 方式一：直接開啟
在專案資料夾中，雙擊 `index.html` 即可在瀏覽器預覽（推薦使用 Chrome/Edge）。

### 方式二：本地伺服器
```bash
# Python
python -m http.server 8000

# Node.js
npx http-server -p 8000
```
然後開啟 `http://localhost:8000`

### 方式三：部署上線
前往 **Publish 標籤頁**，點擊「發布」按鈕即可一鍵部署上線。

---

## 🎨 設計特色

### 視覺風格
- **色彩系統**：米白底（#fbfaf7）+ 胡桃木色（#7a5a3a）+ 森林綠（#1f5b45）
- **字體系統**：系統無襯線字體（PingFang TC / Noto Sans TC / Microsoft JhengHei）
- **材質細節**：木紋背景紋理（低透明度）
- **動畫效果**：滾動觸發進場動畫、hover 浮起效果

### 響應式設計
- **桌面版**（> 980px）：雙欄佈局、完整導航
- **平板版**（768px - 980px）：單欄佈局、簡化導航
- **手機版**（< 768px）：抽屜式選單、堆疊佈局

### 圖片燈箱功能
- ✅ 點擊任意案例圖片可放大瀏覽
- ✅ 鍵盤操作：← → 切換圖片、ESC 關閉
- ✅ 觸控手勢支援（滑動切換）
- ✅ 圖片計數器（例如：3 / 10）
- ✅ 毛玻璃背景效果
- ✅ 平滑動畫過渡

---

## 📊 Sierra Sea 案例特色

**主推案例**：Sierra Sea（溫潤日系海景住宅）

**AI 圖片生成規格**：
- 模型：nano-banana-2（Gemini 3.1 Flash Image）
- 數量：10 張
- 比例：16:9（2752×1536px）
- 風格：Japandi / 溫潤日系 / Muji 風格
- 場景：客廳、飯廳、廚房、主臥、書房、玄關、浴室、走廊、海景角落、木作細節

**設計亮點**：
- 淺色橡木主材 + 米白/奶油色調牆面
- 隱藏式收納與無把手設計
- 大面窗景引入自然光與海景視野
- 低飽和度色彩與柔和間接照明
- 符合 FSC 永續材料與低 VOC 環保標準

---

## 🔗 功能 URI 列表

| 頁面 | 路徑 | 說明 |
|------|------|------|
| 首頁 | `/index.html` | 公司介紹、服務、精選案例、團隊、聯絡 |
| 案例列表 | `/cases.html` | 展示 10 個案例（8 住宅 + 1 商業 + 1 工業風） |
| Sierra Sea 詳情 | `/cases/sierra-sea.html` | 主推案例，含 10 張 AI 圖 + 燈箱功能 |
| Logo | `/logo.svg` | SVG 格式公司 Logo |
| 樣式表 | `/css/styles.css` | 全域 CSS 系統 |
| 腳本 | `/js/main.js` | 互動功能（燈箱、選單、動畫） |

**錨點連結**：
- `#about` — 關於我們
- `#services` — 服務範疇
- `#cases` — 精選案例
- `#team` — 團隊介紹
- `#contact` — 聯絡我們

---

## 🔧 建議下一步開發

### 1. **案例詳情頁補完**（優先度：高）
目前僅完成 Sierra Sea 案例詳情頁，建議補充另外 2 個案例：
- **大角咀 亮賢居**（綠色裝修住宅）
- **旺角 Urban Oasis Café**（商業空間設計）

**方式**：可複製 `sierra-sea.html` 作為模板，修改內容與圖片即可。

### 2. **圖片替換**（優先度：高）
- Sierra Sea 目前使用 AI 生成概念圖
- 建議替換為實際案例照片以提升可信度
- 每個案例建議準備 5-10 張高品質照片

### 3. **表單功能串接**（優先度：中）
目前聯絡表單為前端示範，建議串接：
- Email API（例如：SendGrid、Mailgun）
- WhatsApp Business API
- CRM 系統（例如：HubSpot、Zoho CRM）

### 4. **SEO 優化**（優先度：中）
- 新增 `sitemap.xml`
- 新增 `robots.txt`
- 整合 Google Analytics
- 優化 meta tags（Open Graph、Twitter Card）
- 新增結構化資料（Schema.org）

### 5. **進階功能**（優先度：低）
- 案例篩選功能（住宅/商業、風格、坪數）
- 圖片懶載入（Lazy Loading）
- 多語言支援（中文/英文切換）
- 部落格/新聞區塊
- 客戶評價區塊

---

## 📞 聯絡資訊

**One Wood Limited**  
沙田火炭坳背灣街38-40號華衛工貿中心14樓1401A室

- **電話**：+852 2668 9712
- **WhatsApp**：+852 9555 5124
- **Email**：info@onewoodltd.com

---

## 📄 版權與授權

- **網站內容**：© 2026 One Wood Limited
- **Logo**：自行設計（SVG 格式）
- **圖片來源**：
  - Sierra Sea 案例：AI 生成（nano-banana-2）
  - 其他示意圖：來自 Wikimedia Commons、PxHere（CC 授權）
- **程式碼**：靜態網站模板，可自由修改與部署

---

## 🎉 專案完成狀態

✅ **Sierra Sea 案例頁已完成**，包含：
- 10 張溫潤日系 AI 概念圖
- 完整圖片燈箱功能（鍵盤/觸控支援）
- 響應式佈局
- 項目資訊卡片
- CTA 按鈕

✅ **網站基礎結構完成**，可直接部署上線。

---

---

## 📋 案例清單

### 已完成詳情頁
1. ✅ **Sierra Sea**（溫潤日系海景住宅）
   - 10 張 AI 概念圖（nano-banana-2）
   - 完整燈箱功能
   - 詳細項目資訊

2. ✅ **大角咀 亮賢居**（綠色裝修住宅）
   - 9 張 AI 概念圖（nano-banana-2）
   - 完整燈箱功能
   - FSC / 低 VOC / E0 材料策略

3. ✅ **旺角 Urban Oasis Café**（商業空間設計）
   - 9 張 AI 概念圖（nano-banana-2）
   - 完整燈箱功能
   - 動線優化 / 品牌整合 / ROI 導向

---

**最後更新**：2026-03-09  
**專案狀態**：✅ 可部署上線  
**案例數量**：3 個精選案例（**全部已完成詳情頁**）  
**總圖片數**：28 張（10 + 9 + 9）
