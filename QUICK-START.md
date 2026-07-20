# 🚀 5 分鐘快速部署指南

> **目標**: 將 One Wood Limited 網站部署到 GitHub Pages

---

## 📋 您需要什麼

- ✅ GitHub 賬號（您已有 ✓）
- ✅ 瀏覽器（Chrome、Firefox、Safari、Edge）
- ✅ 5-10 分鐘時間

---

## 🎯 三步驟部署

### 步驟 1️⃣：下載項目文件（2 分鐘）

#### 方法 A：一鍵下載（如果可用）
- 在 GenSpark 平台尋找 **"Export"** 或 **"Download Project"** 按鈕
- 點擊下載 ZIP 文件
- 解壓縮到桌面

#### 方法 B：手動下載
1. 點擊 **"File Explorer"** 標籤
2. 選擇所有文件（Ctrl+A 或 Cmd+A）
3. 右鍵 → **"Download"**
4. 確保下載了這 9 個核心文件：
   ```
   ✅ index.html
   ✅ cases.html
   ✅ logo.svg
   ✅ css/styles.css
   ✅ js/main.js
   ✅ cases/sierra-sea.html
   ✅ cases/the-shining-heights.html
   ✅ cases/urban-oasis-cafe.html
   ```

---

### 步驟 2️⃣：上傳到 GitHub（2 分鐘）

1. **訪問 GitHub**: https://github.com/
2. **點擊右上角 "+" → "New repository"**
3. **填寫資訊**:
   ```
   Repository name: one-wood-limited
   ☑️ Public
   ☑️ Add a README file
   ```
4. **點擊 "Create repository"**
5. **上傳文件**:
   - 點擊 **"uploading an existing file"** 連結
   - 或點擊 **"Add file" → "Upload files"**
   - **拖放所有文件到上傳區**
   - ⚠️ **重要**: 保持文件夾結構（css/、js/、cases/）
   - Commit message: `Initial commit`
   - 點擊 **"Commit changes"**

---

### 步驟 3️⃣：啟用 GitHub Pages（1 分鐘）

1. 點擊 **"Settings"**（repository 頁面右上角）
2. 左側選單點擊 **"Pages"**
3. **Source** 選擇 `Deploy from a branch`
4. **Branch** 選擇 `main`，文件夾選擇 `/ (root)`
5. 點擊 **"Save"**
6. ⏳ **等待 1-3 分鐘**
7. 🎉 刷新頁面，看到綠色提示：
   ```
   ✅ Your site is live at https://[你的用戶名].github.io/one-wood-limited/
   ```

---

## ✅ 完成！

**您的網站網址**:
```
https://[你的GitHub用戶名].github.io/one-wood-limited/
```

**例如**: 如果您的 GitHub 用戶名是 `johnsmith`，網址就是：
```
https://johnsmith.github.io/one-wood-limited/
```

---

## 🧪 測試網站

點擊網址，檢查：
- [ ] 首頁正常顯示
- [ ] 點擊案例卡片可進入詳情頁
- [ ] 點擊圖片可開啟燈箱（放大瀏覽）
- [ ] 手機版布局正常

---

## ❓ 遇到問題？

### 問題 1: 顯示 404
**解決**: 等待 3-5 分鐘，GitHub Pages 需要時間部署

### 問題 2: CSS 樣式沒有載入
**解決**: 
- 確認 `css/styles.css` 在正確位置
- 檢查 Settings → Pages 是否已啟用
- 清除瀏覽器緩存（Ctrl+F5）

### 問題 3: 案例詳情頁 404
**解決**: 
- 確認 `cases/` 文件夾包含 3 個 HTML 文件
- 檢查文件名是否正確

---

## 📚 更多資訊

- **完整部署指南**: [DEPLOYMENT.md](./DEPLOYMENT.md)
- **文件下載指南**: [DOWNLOAD-GUIDE.md](./DOWNLOAD-GUIDE.md)
- **完整文件清單**: [FILE-LIST.md](./FILE-LIST.md)
- **部署清單**: [DEPLOY-CHECKLIST.md](./DEPLOY-CHECKLIST.md)

---

## 🎊 恭喜！

您已成功部署專業的公司官網：
- ✅ **免費託管** - 零成本
- ✅ **HTTPS 加密** - 安全可靠
- ✅ **全球 CDN** - 快速訪問
- ✅ **專業設計** - 3 個精選案例 + 28 張圖
- ✅ **響應式設計** - 手機/平板/桌面完美適配

**分享您的網站吧！** 🚀

---

**需要幫助？** 查看 [DEPLOYMENT.md](./DEPLOYMENT.md) 獲取詳細指南！
