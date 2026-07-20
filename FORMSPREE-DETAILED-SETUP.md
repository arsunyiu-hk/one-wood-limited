# 📧 Formspree 詳細設置指南（圖文步驟）

> **目標**: 讓網站聯絡表單將訊息發送到 `arsunyiu@gmail.com`

---

## 🎯 完整設置流程

### 第一部分：註冊與驗證（首次使用）

#### 步驟 1：註冊 Formspree 帳號
1. 訪問 https://formspree.io/
2. 點擊右上角 **"Sign Up"**（註冊）
3. 填寫註冊資訊：
   ```
   Email: arsunyiu@gmail.com
   Password: [設置一個安全的密碼]
   ```
4. 點擊 **"Create Account"**

#### 步驟 2：驗證郵箱
1. 檢查 `arsunyiu@gmail.com` 收件箱
2. 找到主旨為 **"Verify your Formspree email"** 的郵件
3. 點擊郵件中的 **"Verify Email Address"** 按鈕
4. 看到確認頁面後，表示驗證成功 ✅

---

### 第二部分：創建表單

#### 步驟 3：創建新表單
1. 登入 Formspree Dashboard
2. 左側選單點擊 **"MY FIRST PROJECT"**
3. 點擊 **"+ Add New"** 按鈕
4. 選擇 **"Form"**（不是 Poll 或 Sheet）
5. 輸入表單名稱：
   ```
   One Wood Contact Form
   ```
6. 點擊 **"Create"**

#### 步驟 4：獲取表單端點 URL
創建成功後，您會看到表單頁面：

1. 點擊 **"Integration"** 標籤頁
2. 在 **"FORM ENDPOINT"** 區域，您會看到：
   ```
   https://formspree.io/f/[您的表單ID]
   ```
   例如：`https://formspree.io/f/mjgnrwzw`
3. 點擊 **"Copy"** 按鈕複製此 URL
4. **記下這個 URL**，稍後需要更新到 HTML 代碼中

---

### 第三部分：配置表單設置 ⚠️（非常重要！）

#### 步驟 5：設置通知郵箱

> ⚠️ **這是最重要的步驟！如果不設置，您將收不到郵件！**

1. 在表單頁面，點擊 **"Settings"** 標籤頁
2. 找到 **"Notification Emails"** 區域
3. 在輸入框中輸入：
   ```
   arsunyiu@gmail.com
   ```
4. 點擊 **"Add Email"** 或 按 Enter 鍵
5. 確認郵箱顯示在列表中 ✅

**為什麼需要這一步？**
- Formspree 不會自動發送到您的註冊郵箱
- 必須明確添加接收郵箱才會收到通知
- 可以添加多個郵箱（例如：團隊成員）

---

#### 步驟 6：啟用垃圾郵件過濾（建議）

在 **"Settings"** 標籤頁：

1. 找到 **"Spam Filtering"** 區域
2. 選擇其中一種方式：

   **選項 A：Honeypot**（推薦，無需額外設置）
   - 點擊 **"Enable Honeypot"**
   - 這是一個隱藏欄位，機器人會自動填寫並被攔截
   - 對用戶完全透明

   **選項 B：reCAPTCHA**（更強防護，需要 Google 帳號）
   - 點擊 **"Enable reCAPTCHA"**
   - 需要在 Google reCAPTCHA 註冊並獲取 Site Key
   - 用戶提交表單時需要勾選「我不是機器人」

**建議**：先使用 Honeypot，如果收到垃圾郵件再升級到 reCAPTCHA

---

#### 步驟 7：設置自動回覆（可選）

讓訪客提交後立即收到確認郵件：

1. 在 **"Settings"** 標籤頁
2. 找到 **"Autoresponder"** 區域
3. 點擊 **"Enable Autoresponder"**
4. 自訂回覆內容：

   **建議內容**：
   ```
   主旨：感謝您的查詢 - One Wood Limited

   內容：
   您好，

   感謝您聯絡 One Wood Limited！

   我們已收到您的查詢，我們的團隊會在 24 小時內回覆您。

   如有緊急事項，歡迎直接致電或 WhatsApp 聯絡我們：
   電話：+852 2668 9712
   WhatsApp：+852 9555 5124

   祝好！
   One Wood Limited 團隊
   ```

5. 點擊 **"Save"**

---

#### 步驟 8：自訂郵件模板（可選）

調整您收到的通知郵件格式：

1. 在 **"Settings"** 標籤頁
2. 找到 **"Email Template"** 區域
3. 點擊 **"Edit Template"**
4. 自訂郵件主旨和內容
5. 可以使用變數：
   ```
   {{name}}    - 訪客姓名
   {{phone}}   - 電話號碼
   {{type}}    - 項目類型
   {{message}} - 需求描述
   ```

**範例模板**：
```
主旨：[One Wood] 新客戶查詢 - {{name}}

客戶資訊：
姓名：{{name}}
電話：{{phone}}
項目類型：{{type}}

需求描述：
{{message}}

---
提交時間：{{submission_date}}
```

---

### 第四部分：更新網站代碼

#### 步驟 9：更新 HTML 表單端點

如果您的表單 ID 與代碼中的不同，需要更新：

1. 打開 `index.html` 文件
2. 找到第 780 行（大約位置）：
   ```html
   <form id="leadForm" action="https://formspree.io/f/xeoqgbew" method="POST">
   ```
3. 替換為您在步驟 4 複製的 URL：
   ```html
   <form id="leadForm" action="https://formspree.io/f/[您的ID]" method="POST">
   ```
4. 保存文件並重新部署網站

---

### 第五部分：測試表單

#### 步驟 10：測試表單功能

部署網站後，立即測試：

1. **訪問網站** → 滾動到聯絡區域
2. **填寫測試資料**：
   ```
   姓名：測試用戶
   電話：+852 1234 5678
   項目類型：測試
   需求描述：這是一個測試訊息，請忽略。
   ```
3. **點擊「送出查詢」**
4. **檢查結果**：
   - ✅ 網頁顯示：「✅ 已成功送出！我們會盡快回覆您。」
   - ✅ 表單自動清空
   - ✅ 瀏覽器 Console（F12）無錯誤訊息

#### 步驟 11：確認收到郵件

1. **檢查 `arsunyiu@gmail.com` 收件箱**
   - 如果沒有，檢查垃圾郵件箱
   - 郵件主旨應該是：「One Wood Limited - 新的客戶查詢」

2. **檢查郵件內容**：
   ```
   姓名：測試用戶
   電話 / WhatsApp：+852 1234 5678
   項目類型：測試
   需求描述：這是一個測試訊息，請忽略。
   ```

3. **如果收到自動回覆郵件**（如果啟用了）：
   - 檢查測試用的郵箱
   - 應該收到確認郵件

#### 步驟 12：在 Formspree Dashboard 確認

1. 登入 Formspree Dashboard
2. 點擊您的表單
3. 點擊 **"Submissions"** 標籤頁
4. 應該看到測試提交記錄：
   ```
   測試用戶 | +852 1234 5678 | 剛剛
   ```

---

## ✅ 設置檢查清單

完成以下所有項目，確保表單正常運作：

### Formspree 帳號
- [ ] 已註冊 Formspree 帳號（使用 arsunyiu@gmail.com）
- [ ] 已驗證郵箱（點擊驗證連結）
- [ ] 可以登入 Formspree Dashboard

### 表單創建
- [ ] 已創建表單「One Wood Contact Form」
- [ ] 已複製表單端點 URL
- [ ] 已更新到 HTML 代碼中（如果需要）

### 表單設置（Settings）
- [ ] ✅ **已添加通知郵箱**：arsunyiu@gmail.com（最重要！）
- [ ] 已啟用垃圾郵件過濾（Honeypot 或 reCAPTCHA）
- [ ] （可選）已設置自動回覆郵件
- [ ] （可選）已自訂郵件模板

### 測試確認
- [ ] 已部署網站到線上
- [ ] 已測試提交表單
- [ ] 網頁顯示成功訊息
- [ ] 已在 arsunyiu@gmail.com 收到測試郵件
- [ ] 已在 Formspree Dashboard 看到提交記錄

---

## 📊 Formspree Dashboard 導覽

登入後，您會看到：

### 左側選單
- **MY FIRST PROJECT** - 您的項目
  - **xeoqgbew**（或您的表單名稱）- 點擊進入表單管理

### 表單頁面標籤頁
1. **Integration** - 獲取表單端點 URL，查看集成代碼範例
2. **Submissions** - 查看所有表單提交記錄，可匯出 CSV
3. **Settings** - 配置通知郵箱、垃圾郵件過濾、自動回覆
4. **Workflow** - 設置自動化工作流程（付費功能）
5. **Rules** - 設置表單驗證規則（付費功能）

---

## 🆓 免費方案限制

**Formspree 免費方案包含**：
- ✅ 每月 50 次表單提交
- ✅ 無限表單數量
- ✅ 郵件通知
- ✅ 基本垃圾郵件過濾（Honeypot）
- ✅ 文件上傳（最多 10MB）
- ✅ 查看提交記錄（保留 30 天）

**如果超過 50 次/月**：
- 表單會停止接收新提交
- 需要升級到付費方案
- **Gold Plan**: $10/月（250 次提交）
- **Platinum Plan**: $40/月（1,000 次提交）

**監控用量**：
- Dashboard 右上角顯示當前用量
- 例如：「15 / 50 submissions this month」

---

## ❓ 常見問題與解決

### Q1: 沒有收到郵件？

**檢查清單**：
1. ✅ 確認在 Settings → Notification Emails 添加了 `arsunyiu@gmail.com`
2. ✅ 檢查 Gmail 垃圾郵件箱
3. ✅ 確認 Formspree 郵箱已驗證（登入後右上角不應該有黃色警告）
4. ✅ 在 Formspree Dashboard → Submissions 查看是否有提交記錄
5. ✅ 確認網站已部署到線上（不能用本地文件測試）

**解決方法**：
- 重新添加通知郵箱
- 重新發送驗證郵件
- 聯絡 Formspree 支援：support@formspree.io

---

### Q2: 表單提交後顯示錯誤？

**常見原因**：
1. **網站在本地文件測試** - Formspree 必須在已部署的網站上使用
2. **表單端點 ID 錯誤** - 檢查 HTML 中的 `action` URL
3. **網絡問題** - 檢查瀏覽器 Console（F12）的錯誤訊息
4. **Formspree 服務中斷** - 訪問 https://status.formspree.io/ 確認

**解決方法**：
- 部署到 GitHub Pages、Netlify 或其他託管服務
- 確認表單端點 URL 正確
- 檢查瀏覽器 Console 錯誤訊息
- 等待 Formspree 服務恢復

---

### Q3: 收到大量垃圾郵件？

**解決方法**：
1. 啟用 **reCAPTCHA**（Settings → Spam Filtering）
2. 在 **Rules** 中設置過濾規則（付費功能）
3. 手動標記垃圾提交（Submissions → Mark as Spam）

---

### Q4: 想改變郵件格式？

**操作方法**：
1. Settings → Email Template
2. 點擊 "Edit Template"
3. 自訂主旨和內容
4. 使用變數顯示表單欄位：`{{欄位名稱}}`
5. 點擊 "Save"

---

### Q5: 如何匯出提交記錄？

**操作方法**：
1. 點擊 Submissions 標籤頁
2. 點擊右上角 **"Export"** 按鈕
3. 選擇 **"Export as CSV"**
4. 下載 CSV 文件，可在 Excel 或 Google Sheets 中打開

---

### Q6: 免費方案用完了怎麼辦？

**選項**：
1. **升級到付費方案** - $10/月起
2. **等到下個月重置** - 每月 1 號重置為 50 次
3. **改用其他服務** - EmailJS、Google Forms、Netlify Forms

---

## 📞 獲取幫助

**Formspree 支援**：
- 📧 Email: support@formspree.io
- 📖 文檔: https://help.formspree.io/
- 💬 社群: https://community.formspree.io/
- 📊 服務狀態: https://status.formspree.io/

**項目文檔**：
- [FORMSPREE-SETUP.md](./FORMSPREE-SETUP.md) - 基礎設置指南
- [FORM-QUICK-REFERENCE.md](./FORM-QUICK-REFERENCE.md) - 快速參考卡

---

## 🎉 恭喜！

完成以上步驟後，您的聯絡表單已完全配置好！

**當訪客提交查詢時**：
1. ✅ 訪客在網站看到成功訊息
2. ✅ 您在 `arsunyiu@gmail.com` 收到通知郵件
3. ✅ 訪客收到自動回覆郵件（如果啟用）
4. ✅ 記錄保存在 Formspree Dashboard

**下一步**：
- 分享網站給客戶
- 監控表單提交用量
- 定期檢查 Submissions 記錄
- 根據需要調整郵件模板

---

**最後更新**: 2026-03-11  
**版本**: 2.0（詳細圖文版）
