# 🚀 GitHub Pages 部署指南

## 方法一：通過 GitHub 網頁界面上傳（最簡單）

### 步驟 1：創建新的 Repository
1. 登入您的 GitHub 賬號
2. 點擊右上角的 **"+"** → **"New repository"**
3. 填寫以下資訊：
   - **Repository name**: `one-wood-limited`（或任何您喜歡的名稱）
   - **Description**: `One Wood Limited - 專業室內設計與木作工程公司官網`
   - **Public** ✅（必須選 Public 才能使用免費的 GitHub Pages）
   - ✅ 勾選 **"Add a README file"**
4. 點擊 **"Create repository"**

---

### 步驟 2：上傳網站文件

#### 方法 A：直接上傳（推薦）
1. 在新建的 repository 頁面，點擊 **"Add file"** → **"Upload files"**
2. 將以下文件和文件夾**拖放**到上傳區域：
   ```
   📁 整個項目結構：
   ├── index.html           ← 首頁
   ├── cases.html           ← 案例列表
   ├── logo.svg             ← Logo
   ├── css/
   │   └── styles.css       ← 樣式表
   ├── js/
   │   └── main.js          ← JavaScript
   └── cases/
       ├── sierra-sea.html
       ├── the-shining-heights.html
       └── urban-oasis-cafe.html
   ```
3. 在底部填寫 commit 訊息：`Initial commit - One Wood Limited website`
4. 點擊 **"Commit changes"**

---

### 步驟 3：啟用 GitHub Pages
1. 在 repository 頁面，點擊 **"Settings"**（設定）
2. 左側選單點擊 **"Pages"**
3. 在 **"Build and deployment"** 區域：
   - **Source**: 選擇 `Deploy from a branch`
   - **Branch**: 選擇 `main` → 文件夾選擇 `/ (root)`
   - 點擊 **"Save"**
4. 等待 1-2 分鐘，頁面上方會顯示您的網站網址：
   ```
   🌐 Your site is live at https://[你的用戶名].github.io/one-wood-limited/
   ```

---

## 方法二：使用 Git 命令行（進階）

### 前置準備
確保已安裝 Git：
```bash
git --version
```

### 部署步驟
```bash
# 1. 下載項目文件到本地（從 GenSpark 平台下載）

# 2. 初始化 Git repository
cd one-wood-limited
git init

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Initial commit - One Wood Limited website"

# 5. 連接到 GitHub repository
git remote add origin https://github.com/[你的用戶名]/one-wood-limited.git

# 6. 推送到 GitHub
git branch -M main
git push -u origin main
```

然後按照「方法一 - 步驟 3」啟用 GitHub Pages。

---

## 📦 需要上傳的完整文件列表

確保上傳以下所有文件：

### 根目錄文件（共 3 個）
- ✅ `index.html` (25 KB)
- ✅ `cases.html` (10 KB)
- ✅ `logo.svg` (1 KB)

### css/ 文件夾（1 個文件）
- ✅ `css/styles.css` (9 KB)

### js/ 文件夾（1 個文件）
- ✅ `js/main.js` (4 KB)

### cases/ 文件夾（3 個文件）
- ✅ `cases/sierra-sea.html` (10 KB)
- ✅ `cases/the-shining-heights.html` (11 KB)
- ✅ `cases/urban-oasis-cafe.html` (11 KB)

**總計：9 個文件，約 81 KB**

---

## ✅ 部署後檢查清單

訪問您的網站後，檢查以下功能：

- [ ] 首頁正常顯示
- [ ] 導航選單可以點擊
- [ ] 3 個案例卡片顯示正確
- [ ] 點擊案例進入詳情頁
- [ ] 圖片燈箱功能正常（點擊圖片放大）
- [ ] 手機版響應式布局正常
- [ ] 聯絡表單顯示正常
- [ ] Logo 和所有圖片載入正常

---

## 🔧 常見問題

### Q1: 為什麼我的網站顯示 404？
**A**: 等待 1-5 分鐘讓 GitHub Pages 完成部署，然後刷新頁面。

### Q2: CSS 樣式沒有載入？
**A**: 確認文件夾結構正確：
- `css/styles.css` 必須在 css 文件夾內
- `index.html` 中的引用路徑必須是 `<link rel="stylesheet" href="css/styles.css">`

### Q3: 案例詳情頁顯示 404？
**A**: 確認 `cases/` 文件夾內有 3 個 HTML 文件，並且文件名正確。

### Q4: 如何更新網站內容？
**A**: 
1. 在 GitHub repository 中找到要修改的文件
2. 點擊文件 → 點擊鉛筆圖標（Edit）
3. 修改內容 → 點擊 "Commit changes"
4. 等待 1-2 分鐘，網站自動更新

### Q5: 可以使用自訂網域嗎？
**A**: 可以！在 GitHub Pages 設定中：
1. 點擊 Settings → Pages
2. 在 "Custom domain" 輸入您的網域（例如：`www.onewood.com.hk`）
3. 在您的網域 DNS 設定中添加 CNAME 記錄指向 `[你的用戶名].github.io`

---

## 🎉 完成！

您的網站現在已經：
- ✅ 完全免費託管
- ✅ 自動 HTTPS 加密
- ✅ 全球 CDN 加速
- ✅ 無限流量
- ✅ 自動備份（Git 版本控制）

**網站網址格式**：
```
https://[你的GitHub用戶名].github.io/[repository名稱]/
```

例如：
```
https://johnsmith.github.io/one-wood-limited/
```

---

## 📞 需要幫助？

如果遇到任何問題，請：
1. 檢查 GitHub repository 的 "Actions" 頁面查看部署狀態
2. 確認所有文件都已正確上傳
3. 查看瀏覽器開發者工具的 Console 是否有錯誤訊息

祝您部署順利！🚀
