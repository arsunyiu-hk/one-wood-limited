# 📧 表單郵件設置 - 快速參考

## ✅ 已完成配置

### 接收郵箱
```
arsunyiu@gmail.com
```

### 表單服務
```
Formspree (免費方案)
端點 ID: xeoqgbew
```

---

## 🚀 首次使用（重要！）

### 必須完成的 3 步驟

#### 1️⃣ 註冊 Formspree
- 訪問：https://formspree.io/
- 使用 **arsunyiu@gmail.com** 註冊
- 免費方案：每月 50 次提交

#### 2️⃣ 驗證郵箱
- 檢查 **arsunyiu@gmail.com** 收件箱
- 點擊 Formspree 驗證連結
- ⚠️ **未驗證前表單無法使用**

#### 3️⃣ 創建並配置表單
- 登入 Formspree Dashboard
- 點擊 **"+ Add New"** → 選擇 **"Form"**
- 輸入名稱：`One Wood Contact Form`
- **重要**：創建後進入 **Settings** 標籤頁：
  1. **Notification Emails** → 添加 `arsunyiu@gmail.com`
  2. **Spam Filtering** → 啟用 Honeypot 或 reCAPTCHA
  3. **複製表單端點 URL** 並更新到 HTML 代碼中

---

## 📋 表單欄位

訪客提交時會包含：

| 欄位 | 說明 | 必填 |
|------|------|------|
| 姓名 | name | ✅ |
| 電話 | phone | ✅ |
| 項目類型 | type | ❌ |
| 需求描述 | message | ❌ |

---

## 🧪 測試表單

部署後立即測試：

1. 訪問網站聯絡區
2. 填寫測試資料
3. 點擊「送出查詢」
4. 檢查：
   - ✅ 頁面顯示成功訊息
   - ✅ 表單自動清空
   - ✅ 收到郵件（檢查垃圾郵件箱）

---

## 📧 郵件示例

```
主旨：One Wood Limited - 新的客戶查詢

姓名：陳小姐
電話 / WhatsApp：+852 9123 4567
項目類型：住宅
需求描述：想要 Japandi 風格，3 房，700 sq.ft，預算 $500,000

---
回覆此郵件將發送至：arsunyiu@gmail.com
```

---

## 🔧 如何修改接收郵箱

### 方法 1：Formspree Dashboard
1. 登入 https://formspree.io/
2. Forms → 選擇表單
3. Settings → Notification Emails
4. 添加/修改郵箱

### 方法 2：修改代碼
編輯 `index.html` 第 799 行：
```html
<input type="hidden" name="_replyto" value="新郵箱@example.com" />
```

---

## ⚠️ 免費方案限制

- **每月 50 次提交**
- **超過後**: 升級到付費方案（$10/月）
- **或**: 改用其他服務（EmailJS、Google Forms）

---

## 💡 進階功能（可選）

在 Formspree Dashboard 設置：

1. **自動回覆** - 訪客提交後自動發送確認郵件
2. **垃圾郵件過濾** - 啟用 reCAPTCHA
3. **Webhook 整合** - 連接到 Slack/Discord/CRM
4. **文件上傳** - 讓訪客上傳圖片/文件

---

## ❓ 遇到問題？

### 沒收到郵件
- ✅ 檢查垃圾郵件箱
- ✅ 確認郵箱已驗證
- ✅ 查看 Formspree Dashboard 的提交記錄

### 表單顯示錯誤
- ✅ 確認網站已部署（不能在本地測試）
- ✅ 檢查瀏覽器 Console
- ✅ 確認 Formspree 服務正常

---

## 📞 資源連結

- **Formspree 註冊**: https://formspree.io/
- **幫助文檔**: https://help.formspree.io/
- **服務狀態**: https://status.formspree.io/
- **完整指南**: 參閱 [FORMSPREE-SETUP.md](./FORMSPREE-SETUP.md)

---

## 🎯 下一步

1. ✅ 部署網站
2. ✅ 註冊並驗證 Formspree
3. ✅ 測試表單功能
4. ✅ 在手機上測試
5. ✅ 通知團隊成員

---

**設置完成後，您將在 `arsunyiu@gmail.com` 即時收到客戶查詢！** 📬
