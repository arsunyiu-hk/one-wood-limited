# 🚀 發布到 GitHub Pages 完整指南

## 📦 準備發布

您的網站已經準備好發布！以下是完整的步驟。

---

## 方法一：使用 GitHub 網頁界面（最簡單）

### 步驟 1：下載項目文件

從 GenSpark 平台下載以下所有文件：

#### 必須下載的核心文件（9 個）
```
✅ index.html              (25 KB) - 首頁
✅ cases.html              (10 KB) - 案例列表
✅ logo.svg                (1 KB)  - Logo
✅ css/styles.css          (9 KB)  - 樣式表
✅ js/main.js              (4 KB)  - JavaScript
✅ cases/sierra-sea.html              (10 KB)
✅ cases/the-shining-heights.html     (11 KB)
✅ cases/urban-oasis-cafe.html        (11 KB)
✅ README.md               (10 KB) - 項目說明
```

#### 可選文件（推薦）
```
✅ .gitignore
✅ README-GITHUB.md
✅ DEPLOYMENT.md
✅ 其他文檔...
```

---

### 步驟 2：創建 GitHub Repository

1. **登入 GitHub**
   - 訪問 https://github.com/
   - 使用您的帳號登入

2. **創建新 Repository**
   - 點擊右上角 **"+"** → **"New repository"**
   - 填寫資訊：
     ```
     Repository name: one-wood-limited
     Description: One Wood Limited - 專業室內設計與木作工程公司官網
     ☑️ Public（必須選 Public 才能使用免費 GitHub Pages）
     ☑️ Add a README file（可選，我們有自己的 README）
     ```
   - 點擊 **"Create repository"**

---

### 步驟 3：上傳文件

#### 方法 A：拖放上傳（推薦）

1. 在 repository 頁面，點擊 **"uploading an existing file"** 連結
   - 或點擊 **"Add file"** → **"Upload files"**

2. **拖放文件**
   - 將所有文件和文件夾拖放到上傳區
   - ⚠️ **保持文件夾結構**：
     ```
     one-wood-limited/
     ├── index.html
     ├── cases.html
     ├── logo.svg
     ├── README.md
     ├── css/
     │   └── styles.css
     ├── js/
     │   └── main.js
     └── cases/
         ├── sierra-sea.html
         ├── the-shining-heights.html
         └── urban-oasis-cafe.html
     ```

3. **提交更改**
   - Commit message: `Initial commit - One Wood Limited website`
   - 點擊 **"Commit changes"**

#### 方法 B：逐個上傳

如果拖放不支援文件夾，需要：

1. **上傳根目錄文件**
   - Upload files → 選擇 `index.html`, `cases.html`, `logo.svg`, `README.md`
   - Commit

2. **創建 css 文件夾**
   - 點擊 **"Add file"** → **"Create new file"**
   - 文件名輸入：`css/styles.css`
   - 複製貼上 `styles.css` 的內容
   - Commit

3. **創建 js 文件夾**
   - 同上，創建 `js/main.js`

4. **創建 cases 文件夾**
   - 創建 `cases/sierra-sea.html`
   - 創建 `cases/the-shining-heights.html`
   - 創建 `cases/urban-oasis-cafe.html`

---

### 步驟 4：啟用 GitHub Pages

1. **進入 Settings**
   - 在 repository 頁面，點擊 **"Settings"**（齒輪圖標）

2. **找到 Pages 設置**
   - 左側選單點擊 **"Pages"**

3. **配置 Source**
   - **Source**: 選擇 `Deploy from a branch`
   - **Branch**: 選擇 `main`（或 `master`）
   - **Folder**: 選擇 `/ (root)`
   - 點擊 **"Save"**

4. **等待部署**
   - ⏳ 等待 1-3 分鐘
   - 刷新頁面
   - 看到綠色提示框：
     ```
     ✅ Your site is live at https://[您的用戶名].github.io/one-wood-limited/
     ```

---

### 步驟 5：測試網站

1. **訪問網站**
   - 點擊 GitHub Pages 提供的網址
   - 或訪問：`https://[您的GitHub用戶名].github.io/one-wood-limited/`

2. **測試功能**
   - [ ] 首頁正常顯示
   - [ ] 導航選單可點擊
   - [ ] 3 個案例卡片顯示
   - [ ] 點擊案例進入詳情頁
   - [ ] 圖片燈箱功能正常
   - [ ] 表單可以提交
   - [ ] 手機版響應式正常

3. **測試表單**
   - 填寫測試資料並提交
   - 檢查 `arsunyiu@gmail.com` 是否收到郵件
   - 檢查 Formspree Dashboard 是否有記錄

---

## 方法二：使用 Git 命令行（進階）

### 前置條件

1. **安裝 Git**
   - Windows: https://git-scm.com/download/win
   - Mac: `brew install git`
   - Linux: `sudo apt-get install git`

2. **配置 Git**
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

---

### 步驟 1：在本地準備項目

1. **下載所有文件到本地文件夾**
   ```
   one-wood-limited/
   ├── index.html
   ├── cases.html
   ├── logo.svg
   ├── css/styles.css
   ├── js/main.js
   └── cases/...
   ```

2. **打開終端機**
   - Windows: Git Bash 或 CMD
   - Mac/Linux: Terminal

3. **進入項目目錄**
   ```bash
   cd /path/to/one-wood-limited
   ```

---

### 步驟 2：初始化 Git Repository

```bash
# 初始化 Git
git init

# 添加所有文件
git add .

# 查看要提交的文件
git status

# 提交
git commit -m "Initial commit - One Wood Limited website"
```

---

### 步驟 3：連接到 GitHub

1. **在 GitHub 創建空的 repository**（步驟同上）

2. **連接本地 repository 到 GitHub**
   ```bash
   # 添加遠程 repository（替換 [您的用戶名]）
   git remote add origin https://github.com/[您的用戶名]/one-wood-limited.git
   
   # 檢查連接
   git remote -v
   ```

---

### 步驟 4：推送到 GitHub

```bash
# 重命名分支為 main
git branch -M main

# 推送到 GitHub
git push -u origin main
```

**如果需要輸入帳號密碼**：
- Username: 您的 GitHub 用戶名
- Password: 使用 Personal Access Token（不是登入密碼）

**如何獲取 Personal Access Token**：
1. GitHub → Settings → Developer settings
2. Personal access tokens → Tokens (classic)
3. Generate new token → 選擇 `repo` 權限
4. 複製 token 並保存（只顯示一次）

---

### 步驟 5：啟用 GitHub Pages

同「方法一 - 步驟 4」

---

## 方法三：使用 GitHub Desktop（圖形介面）

### 步驟 1：安裝 GitHub Desktop

- 下載：https://desktop.github.com/
- 安裝並登入您的 GitHub 帳號

### 步驟 2：創建 Repository

1. 點擊 **"File"** → **"New repository"**
2. 填寫：
   - Name: `one-wood-limited`
   - Local path: 選擇您的項目文件夾
   - Initialize with README: ❌ 不勾選（我們有自己的）
3. 點擊 **"Create repository"**

### 步驟 3：添加文件

1. 將所有項目文件複製到 repository 文件夾
2. GitHub Desktop 會自動偵測變更
3. 在左側看到所有新增的文件

### 步驟 4：提交並推送

1. 在左下角輸入 Commit message：
   ```
   Initial commit - One Wood Limited website
   ```
2. 點擊 **"Commit to main"**
3. 點擊 **"Publish repository"**
4. 確認設置：
   - ☑️ Name: one-wood-limited
   - ☑️ Description: 專業室內設計...
   - ☑️ Keep this code private: ❌ 不勾選（要用 GitHub Pages）
5. 點擊 **"Publish Repository"**

### 步驟 5：啟用 GitHub Pages

同「方法一 - 步驟 4」

---

## 🔄 更新網站（日後使用）

### 使用網頁界面

1. 在 GitHub repository 中找到要修改的文件
2. 點擊文件 → 點擊鉛筆圖標（Edit）
3. 修改內容
4. 點擊 **"Commit changes"**
5. 等待 1-2 分鐘，網站自動更新

### 使用 Git 命令行

```bash
# 修改文件後

# 查看變更
git status

# 添加變更
git add .

# 提交
git commit -m "Update contact information"

# 推送
git push origin main
```

### 使用 GitHub Desktop

1. 修改文件後，GitHub Desktop 自動偵測
2. 輸入 Commit message
3. 點擊 **"Commit to main"**
4. 點擊 **"Push origin"**

---

## 🌐 自訂網域（可選）

如果您有自己的網域（例如：`onewood.com.hk`）：

### 步驟 1：在 GitHub Pages 設置

1. Settings → Pages
2. **Custom domain**: 輸入您的網域
3. ☑️ **Enforce HTTPS**
4. 點擊 **"Save"**

### 步驟 2：設置 DNS

在您的網域註冊商（例如：Cloudflare）：

1. 添加 CNAME 記錄：
   ```
   Type:   CNAME
   Name:   @  (或 www)
   Target: [您的用戶名].github.io
   TTL:    Auto
   ```

2. 等待 DNS 生效（5-30 分鐘）

3. 訪問您的自訂網域確認

---

## ✅ 發布檢查清單

### 文件準備
- [ ] 已下載所有 9 個核心文件
- [ ] 文件夾結構正確（css/、js/、cases/）
- [ ] 文件大小正常（非 0 KB）

### GitHub Repository
- [ ] 已創建 repository：one-wood-limited
- [ ] 已上傳所有文件
- [ ] 文件夾結構正確
- [ ] README.md 正確顯示

### GitHub Pages
- [ ] 已在 Settings → Pages 啟用
- [ ] Source 設為 main branch / (root)
- [ ] 已看到綠色成功提示
- [ ] 可以訪問網站網址

### Formspree 配置
- [ ] 已在 Formspree Dashboard 添加通知郵箱
- [ ] 表單端點更新為 xykrjwab
- [ ] 已測試表單提交
- [ ] 已收到測試郵件

### 測試確認
- [ ] 首頁、案例列表、3 個詳情頁都正常
- [ ] 圖片正常顯示
- [ ] 燈箱功能正常
- [ ] 表單可以提交
- [ ] 手機版響應式正常

---

## 📊 您的網站資訊

### 網站網址
```
https://[您的GitHub用戶名].github.io/one-wood-limited/
```

### Repository 網址
```
https://github.com/[您的GitHub用戶名]/one-wood-limited
```

### 聯絡資訊
- Email: info@onewood.com.hk → arsunyiu@gmail.com（表單接收）
- WhatsApp: +852 9555 5124
- 電話: +852 2668 9712
- 地址: 九龍紅磡黃埔邨德文街德文大廈E2鋪

---

## ❓ 常見問題

### Q: 網站顯示 404？
**A**: 
1. 確認 Settings → Pages 已啟用
2. 等待 3-5 分鐘讓 GitHub Pages 完成部署
3. 確認 Branch 選擇正確（main 或 master）

### Q: CSS 樣式沒有載入？
**A**: 
1. 確認 `css/styles.css` 在正確位置
2. 檢查 index.html 中的路徑：`<link rel="stylesheet" href="css/styles.css">`
3. 清除瀏覽器緩存（Ctrl+Shift+R）

### Q: 圖片無法顯示？
**A**: 
網站使用外部 CDN 圖片（GenSpark），這是正常的。圖片需要網絡連接才能顯示。

### Q: 表單提交失敗？
**A**: 
1. 確認已在 Formspree Dashboard 添加 arsunyiu@gmail.com
2. 確認表單 action 是 `https://formspree.io/f/xykrjwab`
3. 參考 [FORM-ERROR-QUICK-FIX.md](./FORM-ERROR-QUICK-FIX.md)

---

## 🎉 恭喜！

完成上述步驟後，您的網站就成功發布到 GitHub Pages 了！

**您現在擁有**：
- ✅ 專業的公司官網
- ✅ 免費的 HTTPS 託管
- ✅ 全球 CDN 加速
- ✅ 完整的案例展示
- ✅ 功能完善的聯絡表單

**分享您的網站**：
```
https://[您的GitHub用戶名].github.io/one-wood-limited/
```

---

## 📞 需要幫助？

- 📖 **GitHub Pages 文檔**: https://docs.github.com/en/pages
- 📖 **Git 教學**: https://git-scm.com/book/zh-tw/v2
- 🎬 **GitHub Desktop 教學**: https://docs.github.com/en/desktop

---

**祝您發布順利！** 🚀
