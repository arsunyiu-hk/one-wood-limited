# 📧 Formspree 表單設置指南

## 🎯 功能說明

網站聯絡表單現已配置為使用 **Formspree** 服務，當訪客提交表單時，您將在 **arsunyiu@gmail.com** 收到郵件通知。

---

## ✅ 已完成的設置

### 1. HTML 表單更新
- ✅ 添加 `action="https://formspree.io/f/xeoqgbew"`
- ✅ 添加 `method="POST"`
- ✅ 設置隱藏欄位：
  - `_subject`: 郵件主旨為「One Wood Limited - 新的客戶查詢」
  - `_replyto`: 回覆地址設為 `arsunyiu@gmail.com`
  - `_next`: 提交後返回網站聯絡區

### 2. JavaScript 表單處理
- ✅ 使用 `fetch()` API 提交表單
- ✅ 顯示載入狀態（「發送中...」）
- ✅ 顯示成功/失敗訊息
- ✅ 表單驗證（姓名、電話必填）

---

## 🚀 啟用步驟（首次使用需要）

### 步驟 1：訪問 Formspree 網站
1. 前往 https://formspree.io/
2. 點擊 **"Sign Up"** 註冊免費帳號
3. 使用 **arsunyiu@gmail.com** 註冊

### 步驟 2：驗證郵箱
1. 檢查 **arsunyiu@gmail.com** 收件箱
2. 點擊 Formspree 發送的驗證連結
3. 完成郵箱驗證

### 步驟 3：創建並配置表單
1. 登入 Formspree Dashboard
2. 點擊 **"+ Add New"** 創建新表單
3. 選擇 **"Form"** 類型
4. 輸入表單名稱：`One Wood Contact Form`
5. 創建後，系統會生成一個表單端點 ID（例如：`xeoqgbew`）

### 步驟 4：配置表單設置（重要！）
創建表單後，點擊表單進入設置頁面：

#### Integration 標籤頁
- 📋 **複製表單端點 URL**：`https://formspree.io/f/[您的ID]`
- 這個 URL 需要填入 HTML 中的 `action` 屬性

#### Settings 標籤頁（必須配置）
1. **Notification Emails** - 設置接收郵箱
   - 輸入：`arsunyiu@gmail.com`
   - 點擊 "Add Email"
   - ✅ 確認郵箱已添加

2. **Email Template**（可選）
   - 自訂接收郵件的格式
   - 可以修改主旨、內容排版

3. **Spam Filtering**（建議啟用）
   - 啟用 Honeypot（防機器人）
   - 或啟用 reCAPTCHA（更強防護）

4. **Autoresponder**（可選）
   - 啟用後，訪客提交表單會收到自動回覆郵件
   - 可自訂回覆內容

#### Submissions 標籤頁
- 查看所有表單提交記錄
- 可以匯出為 CSV

---

## 📝 如何更改接收郵箱

### 方法 A：在 Formspree Dashboard 修改
1. 登入 https://formspree.io/
2. 選擇您的表單
3. Settings → Notification Emails
4. 添加或修改接收郵箱

### 方法 B：修改 HTML 代碼
編輯 `index.html` 中的隱藏欄位：
```html
<input type="hidden" name="_replyto" value="新的郵箱地址@example.com" />
```

---

## 📊 表單欄位說明

當訪客提交表單時，您將收到包含以下資訊的郵件：

| 欄位名稱 | 說明 | 必填 |
|---------|------|------|
| **name** | 訪客姓名 | ✅ 是 |
| **phone** | 電話 / WhatsApp | ✅ 是 |
| **type** | 項目類型（住宅/商舖/辦公室） | ❌ 否 |
| **message** | 需求描述（風格、面積、預算、工期等） | ❌ 否 |

---

## 📧 郵件範例

當有人提交表單後，您會收到類似這樣的郵件：

```
主旨：One Wood Limited - 新的客戶查詢

姓名：陳小姐
電話 / WhatsApp：+852 9123 4567
項目類型：住宅
需求描述：
想要 Japandi 風格的 3 房單位裝修，
面積約 700 sq.ft，預算 $500,000，
希望在 3 個月內完工。

---
此郵件由 Formspree.io 自動發送
回覆此郵件將發送至：arsunyiu@gmail.com
```

---

## 🔧 進階設置（可選）

### 1. 添加自動回覆郵件
在 Formspree Dashboard：
1. Forms → 選擇您的表單
2. Settings → Autoresponder
3. 啟用並編輯自動回覆內容

### 2. 設置垃圾郵件過濾
在 Formspree Dashboard：
1. Settings → Spam Filter
2. 啟用 reCAPTCHA 或 Honeypot

### 3. 整合 Webhook
將表單數據自動發送到其他系統：
1. Settings → Webhooks
2. 添加 Webhook URL（例如：Slack、Discord、CRM）

---

## 🆓 Formspree 免費方案限制

**免費方案包含**：
- ✅ 每月 50 次表單提交
- ✅ 無限表單數量
- ✅ 郵件通知
- ✅ 基本垃圾郵件過濾
- ✅ 文件上傳（最多 10MB）

**如果需要更多**：
- 升級到付費方案（$10/月起）
- 或使用其他表單服務（EmailJS、Netlify Forms）

---

## 🔄 替代方案

如果不想使用 Formspree，可以考慮：

### 方案 1：EmailJS（免費 200 封/月）
1. 註冊 https://www.emailjs.com/
2. 設置郵件模板
3. 修改 HTML 和 JS 代碼

### 方案 2：Netlify Forms（如果部署到 Netlify）
1. 在表單添加 `data-netlify="true"`
2. 部署到 Netlify
3. 在 Netlify Dashboard 查看提交

### 方案 3：Google Forms（最簡單）
1. 創建 Google 表單
2. 使用 iframe 嵌入網站
3. 在 Google Sheets 查看提交

---

## ✅ 測試表單

部署後，請測試表單功能：

1. **訪問網站** → 聯絡區域
2. **填寫表單**：
   - 姓名：測試用戶
   - 電話：+852 1234 5678
   - 項目類型：測試
   - 需求描述：這是一個測試訊息
3. **點擊「送出查詢」**
4. **檢查**：
   - ✅ 頁面顯示「✅ 已成功送出！」
   - ✅ 表單自動清空
   - ✅ 在 `arsunyiu@gmail.com` 收到郵件

---

## ❓ 常見問題

### Q1: 為什麼沒有收到郵件？
**A**: 
1. 檢查垃圾郵件箱
2. 確認 Formspree 郵箱已驗證
3. 檢查表單端點 ID 是否正確
4. 查看瀏覽器 Console 是否有錯誤

### Q2: 表單提交後顯示錯誤？
**A**: 
1. 確認網站已部署（不能在本地文件測試）
2. 檢查網絡連接
3. 確認 Formspree 服務正常運作

### Q3: 可以改變郵件格式嗎？
**A**: 
可以！在 Formspree Dashboard → Settings → Email Template 中自訂。

### Q4: 如何追蹤表單提交記錄？
**A**: 
登入 Formspree Dashboard 可以查看所有提交記錄。

---

## 📞 技術支援

**Formspree 文檔**: https://help.formspree.io/  
**Formspree 狀態**: https://status.formspree.io/

---

## 🎉 完成！

您的聯絡表單現已完全配置好，訪客提交查詢後，您將自動在 **arsunyiu@gmail.com** 收到通知！

如有任何問題，請參考上方的常見問題或聯繫 Formspree 支援。

---

**最後更新**: 2026-03-11
