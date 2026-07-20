# 📦 文件下載與打包指南

## 方法一：使用 GenSpark 下載功能（推薦）

如果 GenSpark 平台提供下載功能：
1. 點擊 **"Export"** 或 **"Download"** 按鈕
2. 選擇 **"Download as ZIP"**
3. 解壓縮後直接上傳到 GitHub

---

## 方法二：手動下載每個文件

### 需要下載的文件清單（共 9 個文件）

#### 📁 根目錄（3 個文件）
- [ ] `index.html`
- [ ] `cases.html`
- [ ] `logo.svg`

#### 📁 css/ 文件夾（1 個文件）
- [ ] `css/styles.css`

#### 📁 js/ 文件夾（1 個文件）
- [ ] `js/main.js`

#### 📁 cases/ 文件夾（3 個文件）
- [ ] `cases/sierra-sea.html`
- [ ] `cases/the-shining-heights.html`
- [ ] `cases/urban-oasis-cafe.html`

#### 📁 GitHub 配置文件（可選）
- [ ] `.gitignore`
- [ ] `README-GITHUB.md`（上傳後改名為 `README.md`）
- [ ] `DEPLOYMENT.md`

---

## 方法三：使用 File Explorer 標籤頁

1. 在 GenSpark 介面點擊 **"File Explorer"** 標籤
2. 右鍵點擊文件 → **"Download"**
3. 或者全選文件 → **"Download Selected"**

---

## 📂 本地文件夾結構

下載後，在您的電腦上創建以下結構：

```
📁 one-wood-limited/
│
├── 📄 index.html
├── 📄 cases.html
├── 🖼️ logo.svg
├── 📄 .gitignore
├── 📄 README.md          ← 使用 README-GITHUB.md 的內容
├── 📄 DEPLOYMENT.md
│
├── 📁 css/
│   └── 📄 styles.css
│
├── 📁 js/
│   └── 📄 main.js
│
└── 📁 cases/
    ├── 📄 sierra-sea.html
    ├── 📄 the-shining-heights.html
    └── 📄 urban-oasis-cafe.html
```

---

## ✅ 檢查清單

下載完成後，確認：

### 文件完整性
- [ ] 所有 9 個核心文件都已下載
- [ ] 文件大小正確（不是 0 KB）
- [ ] 文件夾結構正確（css/、js/、cases/）

### 文件內容
- [ ] 用文本編輯器打開 `index.html` 確認內容完整
- [ ] 檢查 CSS 文件有樣式代碼
- [ ] 檢查 JS 文件有 JavaScript 代碼

### 本地測試
- [ ] 雙擊 `index.html` 在瀏覽器中打開
- [ ] 檢查是否正常顯示（可能缺少圖片，這是正常的）
- [ ] 點擊導航選單測試連結
- [ ] 點擊案例卡片測試

---

## 🚀 準備上傳到 GitHub

### 步驟 1：打包文件（ZIP）
1. 選中 `one-wood-limited` 文件夾內的**所有文件**
2. 右鍵 → **"壓縮"** 或 **"發送到 → 壓縮的文件夾"**
3. 生成 `one-wood-limited.zip`

### 步驟 2：上傳到 GitHub
按照 `DEPLOYMENT.md` 中的指南操作。

---

## 💡 快捷方式（如果支援）

如果 GenSpark 支援直接連接 GitHub：
1. 點擊 **"Publish"** 標籤
2. 選擇 **"Deploy to GitHub"**
3. 連接您的 GitHub 賬號
4. 選擇 repository
5. 一鍵部署 ✨

---

## ❓ 常見問題

### Q: 文件下載後亂碼？
**A**: 使用支援 UTF-8 的編輯器（VS Code、Sublime Text、Notepad++）。

### Q: 圖片無法顯示？
**A**: 圖片是外部連結（GenSpark CDN），需要網絡連接才能顯示，這是正常的。

### Q: 文件夾結構錯誤？
**A**: 確保：
- `styles.css` 在 `css/` 文件夾內
- `main.js` 在 `js/` 文件夾內  
- 3 個案例 HTML 在 `cases/` 文件夾內

---

準備好後，前往 GitHub 開始部署！🎉
