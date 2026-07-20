# ✅ GitHub Pages 部署清單

## 🎯 您需要的所有步驟

### 第一步：下載項目文件

#### 方法 A：從 GenSpark 平台下載（推薦）
1. 在當前頁面，尋找 **"File Explorer"** 或 **"Download"** 按鈕
2. 下載整個項目或逐個下載以下文件

#### 方法 B：從下方清單逐一複製

---

### 第二步：準備上傳到 GitHub

#### 📋 必須上傳的文件（9 個核心文件）

```
✅ 核心文件
├── index.html              (25 KB) - 首頁
├── cases.html              (10 KB) - 案例列表
└── logo.svg                (1 KB)  - Logo

✅ CSS 樣式
└── css/
    └── styles.css          (9 KB)

✅ JavaScript
└── js/
    └── main.js             (4 KB)

✅ 案例詳情頁
└── cases/
    ├── sierra-sea.html              (10 KB) - Sierra Sea 案例
    ├── the-shining-heights.html     (11 KB) - 大角咀 亮賢居
    └── urban-oasis-cafe.html        (11 KB) - Urban Oasis Café
```

#### 📄 可選文件（GitHub 優化）

```
✅ GitHub 配置
├── .gitignore              (207 B)   - Git 忽略文件
├── README-GITHUB.md        (2.4 KB)  - GitHub 專用說明
├── DEPLOYMENT.md           (3.3 KB)  - 部署指南
└── DOWNLOAD-GUIDE.md       (2.1 KB)  - 下載指南
```

---

### 第三步：創建 GitHub Repository

1. **登入 GitHub** → https://github.com/
2. **點擊右上角 "+" → "New repository"**
3. **填寫資訊**：
   ```
   Repository name: one-wood-limited
   Description: One Wood Limited - 專業室內設計與木作工程公司官網
   ☑️ Public
   ☑️ Add a README file
   ```
4. **點擊 "Create repository"**

---

### 第四步：上傳文件

#### 選項 A：網頁界面上傳（最簡單）

1. 在 repository 頁面點擊 **"Add file" → "Upload files"**
2. **拖放所有文件和文件夾**到上傳區
3. 確保保持文件夾結構：
   ```
   ✅ css/styles.css
   ✅ js/main.js
   ✅ cases/sierra-sea.html
   ✅ cases/the-shining-heights.html
   ✅ cases/urban-oasis-cafe.html
   ```
4. **Commit message**: `Initial commit - One Wood Limited website`
5. **點擊 "Commit changes"**

#### 選項 B：Git 命令行（進階）

```bash
# 在項目文件夾中
git init
git add .
git commit -m "Initial commit - One Wood Limited website"
git branch -M main
git remote add origin https://github.com/[你的用戶名]/one-wood-limited.git
git push -u origin main
```

---

### 第五步：啟用 GitHub Pages

1. 在 repository 頁面，點擊 **"Settings"**（設定）
2. 左側選單點擊 **"Pages"**
3. **Build and deployment** 區域：
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. **點擊 "Save"**
5. ⏳ **等待 1-3 分鐘**
6. 🎉 頁面上方會顯示：
   ```
   ✅ Your site is live at https://[你的用戶名].github.io/one-wood-limited/
   ```

---

### 第六步：測試網站

訪問您的網站並檢查：

#### 首頁 (index.html)
- [ ] 英雄區背景圖顯示（木系室內設計）
- [ ] 導航選單可點擊
- [ ] 3 個案例卡片正確顯示
- [ ] 團隊成員 Q 版頭像顯示
- [ ] 聯絡表單正常

#### 案例列表 (cases.html)
- [ ] 3 個案例卡片顯示
- [ ] 封面圖片正常載入
- [ ] 點擊可進入詳情頁

#### 案例詳情頁
- [ ] Sierra Sea - 10 張圖片正常顯示
- [ ] 大角咀 亮賢居 - 9 張圖片正常顯示
- [ ] Urban Oasis Café - 9 張圖片正常顯示
- [ ] **燈箱功能測試**：
  - [ ] 點擊圖片可放大
  - [ ] 左右箭頭切換圖片
  - [ ] 按 ESC 鍵關閉
  - [ ] 圖片計數器顯示正確

#### 響應式測試
- [ ] 手機版布局正常（< 768px）
- [ ] 平板版布局正常（768px - 1024px）
- [ ] 桌面版布局正常（> 1024px）

---

## 🎊 完成！

### 您的網站網址
```
🌐 https://[你的GitHub用戶名].github.io/one-wood-limited/
```

### 網站特色
- ✅ **3 個精選案例** + 28 張 AI 概念圖
- ✅ **完整燈箱功能** - 專業圖片瀏覽體驗
- ✅ **響應式設計** - 完美適配所有設備
- ✅ **免費託管** - GitHub Pages 零成本
- ✅ **全球 CDN** - 快速訪問
- ✅ **HTTPS 加密** - 安全可靠

---

## 📞 需要幫助？

### 常見問題

**Q: 網站顯示 404 錯誤**
- ✅ 檢查文件是否全部上傳
- ✅ 等待 3-5 分鐘讓 GitHub Pages 完成部署
- ✅ 確認 Settings → Pages 已啟用

**Q: CSS 樣式沒有載入**
- ✅ 確認 `css/styles.css` 在正確位置
- ✅ 檢查文件夾結構是否正確
- ✅ 清除瀏覽器緩存後重試

**Q: 圖片無法顯示**
- ✅ 圖片使用外部 CDN 連結（GenSpark），需要網絡連接
- ✅ 這是正常的，不影響網站功能
- ✅ 如需自託管圖片，可替換為本地圖片路徑

**Q: 案例詳情頁 404**
- ✅ 確認 `cases/` 文件夾包含 3 個 HTML 文件
- ✅ 檢查文件名拼寫是否正確
- ✅ 確保文件夾名稱為小寫 `cases`

---

## 🔄 更新網站內容

未來如需更新：

1. 在 GitHub 找到要修改的文件
2. 點擊文件 → 點擊鉛筆圖標（Edit）
3. 修改內容 → Commit changes
4. 等待 1-2 分鐘，網站自動更新

---

## 🎯 下一步建議

部署成功後，您可以：

1. ✅ **綁定自訂網域** - Settings → Pages → Custom domain
2. ✅ **設置 Google Analytics** - 追蹤網站流量
3. ✅ **添加 SEO 優化** - meta 標籤、sitemap.xml
4. ✅ **整合聯絡表單** - 連接到 Email 或 CRM
5. ✅ **替換 AI 圖片** - 使用真實案例照片

---

**祝您部署順利！🚀**

如有任何問題，請參閱 [DEPLOYMENT.md](./DEPLOYMENT.md) 獲取更詳細的指南。
