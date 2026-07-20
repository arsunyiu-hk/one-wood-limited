# 📦 完整文件清單

## ✅ 網站核心文件（必須上傳）

### 根目錄（3 個文件）
```
✅ index.html           25 KB    首頁（英雄區、關於、服務、案例、團隊、聯絡）
✅ cases.html           10 KB    案例列表頁（3 個精選案例）
✅ logo.svg             1 KB     One Wood Limited Logo（SVG 矢量圖）
```

### CSS 樣式文件夾（1 個文件）
```
css/
✅ styles.css           9 KB     主樣式表（變數、佈局、響應式、動畫、燈箱）
```

### JavaScript 文件夾（1 個文件）
```
js/
✅ main.js              4 KB     主腳本（選單、滾動動畫、燈箱、表單驗證）
```

### 案例詳情頁文件夾（3 個文件）
```
cases/
✅ sierra-sea.html              10 KB    Sierra Sea - Japandi 風格（10 張圖）
✅ the-shining-heights.html     11 KB    大角咀 亮賢居 - 現代豪華（9 張圖）
✅ urban-oasis-cafe.html        11 KB    旺角 Urban Oasis Café - 商業空間（9 張圖）
```

---

## 📄 GitHub 配置文件（推薦上傳）

```
✅ .gitignore               207 B    Git 忽略規則
✅ README-GITHUB.md         4 KB     GitHub 專用 README（上傳後改名為 README.md）
✅ DEPLOYMENT.md            5 KB     GitHub Pages 部署完整指南
✅ DOWNLOAD-GUIDE.md        3 KB     文件下載與打包指南
✅ DEPLOY-CHECKLIST.md      6 KB     部署步驟清單（本文件）
```

---

## 📊 項目統計

### 文件數量
- **核心文件**: 9 個（HTML × 5，CSS × 1，JS × 1，SVG × 1）
- **配置文件**: 5 個（可選）
- **總計**: 14 個文件

### 文件大小
- **核心文件總大小**: ~81 KB
- **配置文件總大小**: ~18 KB
- **項目總大小**: ~99 KB（不含外部圖片）

### 圖片資源
- **總圖片數**: 28 張 AI 生成圖（外部 CDN 託管）
- **Sierra Sea**: 10 張（Japandi 風格，1365×768px）
- **大角咀 亮賢居**: 9 張（現代豪華，1365×768px）
- **Urban Oasis Café**: 9 張（商業空間，1365×768px）
- **團隊頭像**: 3 張 Q 版頭像（1024×1024px）
- **英雄區背景**: 1 張木系室內設計圖

---

## 📂 上傳後的文件夾結構

```
one-wood-limited/
│
├── 📄 index.html                      ← 首頁
├── 📄 cases.html                      ← 案例列表
├── 🖼️ logo.svg                        ← Logo
├── 📄 .gitignore                      ← Git 配置
├── 📄 README.md                       ← 項目說明（從 README-GITHUB.md 改名）
├── 📄 DEPLOYMENT.md                   ← 部署指南
├── 📄 DOWNLOAD-GUIDE.md               ← 下載指南
├── 📄 DEPLOY-CHECKLIST.md             ← 本文件
│
├── 📁 css/
│   └── 📄 styles.css                  ← 主樣式表
│
├── 📁 js/
│   └── 📄 main.js                     ← 主腳本
│
└── 📁 cases/
    ├── 📄 sierra-sea.html             ← Sierra Sea 詳情
    ├── 📄 the-shining-heights.html    ← 大角咀 亮賢居詳情
    └── 📄 urban-oasis-cafe.html       ← Urban Oasis Café 詳情
```

---

## ✅ 上傳前檢查清單

### 文件完整性
- [ ] 所有 9 個核心文件已準備
- [ ] 文件夾結構正確（css/、js/、cases/）
- [ ] 文件大小正常（不是 0 KB）
- [ ] 文件編碼為 UTF-8

### 文件內容
- [ ] HTML 文件可以用瀏覽器打開
- [ ] CSS 文件包含樣式代碼
- [ ] JS 文件包含腳本代碼
- [ ] SVG Logo 可以顯示

### 本地測試（可選）
- [ ] 雙擊 `index.html` 可在瀏覽器中打開
- [ ] 導航選單可點擊
- [ ] 案例卡片可顯示（外部圖片可能載入失敗，正常）
- [ ] 文件路徑正確（css/、js/、cases/）

---

## 🚀 上傳到 GitHub

### 準備工作
1. ✅ 已有 GitHub 賬號
2. ✅ 所有文件已下載並整理好
3. ✅ 文件夾結構符合上方示意圖

### 上傳步驟（簡化版）
1. 創建新 repository：`one-wood-limited`
2. 上傳所有文件（保持文件夾結構）
3. Settings → Pages → Source 選擇 `main` branch
4. 等待 1-3 分鐘
5. 訪問網站：`https://[你的用戶名].github.io/one-wood-limited/`

### 詳細步驟
📖 請參閱 [DEPLOYMENT.md](./DEPLOYMENT.md)

---

## 🎯 部署後測試

訪問您的網站，檢查：

### 首頁功能
- [ ] 英雄區背景圖正常
- [ ] 導航選單點擊正常
- [ ] 3 個案例卡片顯示
- [ ] 團隊成員頭像顯示
- [ ] 聯絡表單可見
- [ ] Footer 年份自動更新

### 案例列表
- [ ] 3 個案例卡片顯示
- [ ] 封面圖片正常
- [ ] Hover 效果正常
- [ ] 點擊進入詳情頁

### 案例詳情頁
- [ ] 圖片網格顯示正常
- [ ] 點擊圖片開啟燈箱
- [ ] 左右箭頭切換圖片
- [ ] ESC 鍵關閉燈箱
- [ ] 圖片計數器正確

### 響應式設計
- [ ] 手機版（< 768px）
- [ ] 平板版（768-1024px）
- [ ] 桌面版（> 1024px）

---

## 📞 獲取幫助

### 如果遇到問題
1. 檢查 GitHub repository 的 "Actions" 頁面
2. 確認所有文件已正確上傳
3. 查看瀏覽器 Console（F12）是否有錯誤
4. 參考 [DEPLOYMENT.md](./DEPLOYMENT.md) 的常見問題解答

### 聯絡資訊
- **GitHub Issues**: 在 repository 中提交 issue
- **檢查文檔**: README.md、DEPLOYMENT.md
- **清除緩存**: Ctrl+F5 強制刷新頁面

---

## 🎉 恭喜！

完成部署後，您將擁有：
- ✅ 一個專業的公司官網
- ✅ 免費的 HTTPS 託管
- ✅ 全球 CDN 加速
- ✅ 完整的案例展示系統
- ✅ 響應式設計支援所有設備

**網站網址**: `https://[你的GitHub用戶名].github.io/one-wood-limited/`

---

**準備好了嗎？開始上傳文件吧！🚀**
