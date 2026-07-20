# 🔧 Formspree 故障排除指南

## ⚠️ 當前錯誤

您看到的錯誤訊息：
```
❌ 提交失敗，請直接致電或 WhatsApp 聯絡我們。
```

這表示表單提交到 Formspree 時被拒絕了。

---

## 🔍 可能的原因

### 原因 1：Formspree 表單端點未啟用（最常見）

**症狀**：
- 第一次提交時失敗
- Formspree Dashboard 沒有看到提交記錄

**解決方法**：

#### 步驟 A：確認表單端點是否存在
1. 訪問 https://formspree.io/ 並登入
2. 使用 **arsunyiu@gmail.com** 登入
3. 查看左側選單的項目列表
4. 確認是否有表單端點：`xeoqgbew`

#### 步驟 B：如果表單不存在，需要創建新表單
1. 點擊 **"+ Add New"**
2. 選擇 **"Form"**
3. 輸入名稱：`One Wood Contact Form`
4. 點擊 **"Create"**

#### 步驟 C：獲取新的表單端點
1. 創建後，點擊表單進入管理頁面
2. 點擊 **"Integration"** 標籤頁
3. 複製 **FORM ENDPOINT** 的 URL：
   ```
   https://formspree.io/f/[您的新ID]
   ```
   例如：`https://formspree.io/f/mjgnrwzw`

#### 步驟 D：配置通知郵箱（重要！）
1. 點擊 **"Settings"** 標籤頁
2. 找到 **"Notification Emails"** 區域
3. 輸入：`arsunyiu@gmail.com`
4. 點擊 **"Add Email"**
5. 確認郵箱已添加到列表中 ✅

#### 步驟 E：更新 HTML 代碼
如果您的表單 ID 與 `xeoqgbew` 不同：

1. 打開 `index.html` 文件
2. 找到第 780 行：
   ```html
   <form id="leadForm" action="https://formspree.io/f/xeoqgbew" method="POST">
   ```
3. 替換為您的新 URL：
   ```html
   <form id="leadForm" action="https://formspree.io/f/[您的新ID]" method="POST">
   ```
4. 保存並重新部署網站

---

### 原因 2：表單端點存在但未驗證郵箱

**症狀**：
- Formspree 帳號有黃色警告
- Dashboard 提示「Please verify your email」

**解決方法**：
1. 檢查 `arsunyiu@gmail.com` 收件箱
2. 找到 Formspree 的驗證郵件
3. 點擊 **"Verify Email Address"**
4. 完成驗證後重試

---

### 原因 3：CORS 或網絡問題

**症狀**：
- 瀏覽器 Console 顯示 CORS 錯誤
- 網絡請求被攔截

**解決方法**：

#### 檢查瀏覽器 Console
1. 按 **F12** 打開開發者工具
2. 點擊 **"Console"** 標籤頁
3. 重新提交表單
4. 查看錯誤訊息

**常見錯誤**：
```
Access to fetch at 'https://formspree.io/f/xeoqgbew' from origin 'https://kimiqojk.gensparkspace.com' has been blocked by CORS policy
```

**解決**：
- 這通常表示 Formspree 表單未正確配置
- 確認您已登入 Formspree 並創建了表單

---

### 原因 4：達到免費方案限制

**症狀**：
- 本月已提交超過 50 次
- Formspree Dashboard 顯示「Limit reached」

**解決方法**：
1. 升級到付費方案（$10/月）
2. 等到下個月 1 號重置
3. 改用其他表單服務

**檢查用量**：
1. 登入 Formspree Dashboard
2. 右上角顯示：`XX / 50 submissions this month`

---

## 🧪 測試步驟

### 測試 1：檢查表單端點

在瀏覽器訪問：
```
https://formspree.io/f/xeoqgbew
```

**預期結果**：
- ✅ 顯示 Formspree 頁面（表示端點有效）
- ❌ 顯示 404 錯誤（表示端點不存在，需要創建新表單）

---

### 測試 2：使用 curl 測試（進階）

在終端機執行：
```bash
curl -X POST https://formspree.io/f/xeoqgbew \
  -H "Content-Type: application/json" \
  -d '{"name":"測試","phone":"12345678","type":"測試","message":"測試訊息"}'
```

**預期結果**：
- ✅ 返回 `{"ok": true}` - 表單正常
- ❌ 返回錯誤訊息 - 表單有問題

---

### 測試 3：檢查 JavaScript Console

1. 打開網站
2. 按 **F12** 打開開發者工具
3. 點擊 **"Console"** 標籤頁
4. 填寫並提交表單
5. 查看錯誤訊息

**常見錯誤**：
```javascript
// 錯誤 1：網絡請求失敗
Failed to fetch

// 錯誤 2：CORS 錯誤
Access to fetch ... has been blocked by CORS policy

// 錯誤 3：表單端點不存在
404 Not Found

// 錯誤 4：驗證失敗
403 Forbidden
```

---

## 🔄 完整重置指南

如果以上都無法解決，請完整重置表單：

### 步驟 1：創建全新表單

1. 登入 https://formspree.io/
2. 點擊 **"+ Add New"** → **"Form"**
3. 名稱：`One Wood Contact Form v2`
4. 點擊 **"Create"**

### 步驟 2：配置新表單

1. **Integration** → 複製新的表單端點 URL
2. **Settings** → **Notification Emails** → 添加 `arsunyiu@gmail.com`
3. **Settings** → **Spam Filtering** → 啟用 Honeypot

### 步驟 3：更新網站代碼

編輯 `index.html`：
```html
<!-- 舊代碼 -->
<form id="leadForm" action="https://formspree.io/f/xeoqgbew" method="POST">

<!-- 新代碼 -->
<form id="leadForm" action="https://formspree.io/f/[您的新ID]" method="POST">
```

### 步驟 4：重新部署並測試

1. 保存文件
2. 部署到 GitHub Pages
3. 清除瀏覽器緩存（Ctrl+Shift+R）
4. 重新測試表單

---

## 📋 診斷檢查清單

逐一檢查以下項目：

### Formspree 帳號
- [ ] 已註冊 Formspree 帳號（arsunyiu@gmail.com）
- [ ] 已驗證郵箱（無黃色警告）
- [ ] 可以成功登入 Dashboard

### 表單配置
- [ ] 表單端點存在（在 Dashboard 能看到）
- [ ] 已添加通知郵箱（Settings → Notification Emails）
- [ ] 表單未達到用量限制（< 50 次/月）

### 網站代碼
- [ ] HTML 中的 action URL 正確
- [ ] 網站已部署到線上（不是本地文件）
- [ ] 表單欄位的 name 屬性正確

### 網絡環境
- [ ] 瀏覽器可以訪問 formspree.io
- [ ] 沒有廣告攔截器或防火牆阻擋
- [ ] Console 沒有 CORS 或網絡錯誤

---

## 🆘 仍然無法解決？

### 方案 A：使用測試表單

Formspree 提供測試端點，可以先測試功能：

```html
<form action="https://formspree.io/f/test" method="POST">
  <!-- 表單欄位 -->
</form>
```

**注意**：測試端點不會發送郵件，只用於測試連接

---

### 方案 B：改用其他表單服務

如果 Formspree 持續有問題，可以考慮：

#### 1. EmailJS（免費 200 封/月）
```javascript
// 優點：免費額度更多，支援更多自訂
// 缺點：需要額外的 JavaScript 配置
```
→ https://www.emailjs.com/

#### 2. Netlify Forms（如果部署在 Netlify）
```html
<!-- 只需添加一個屬性 -->
<form data-netlify="true">
```
→ https://www.netlify.com/products/forms/

#### 3. Google Forms
```html
<!-- 最簡單，但樣式有限 -->
<iframe src="[Google Form URL]"></iframe>
```
→ https://forms.google.com/

---

### 方案 C：直接連結到 Email / WhatsApp

如果表單持續有問題，可以改用直接連結：

```html
<!-- Email 連結 -->
<a href="mailto:arsunyiu@gmail.com?subject=客戶查詢&body=姓名：%0D%0A電話：%0D%0A需求：">
  Email 查詢
</a>

<!-- WhatsApp 連結 -->
<a href="https://wa.me/85295555124?text=您好，我想查詢...">
  WhatsApp 查詢
</a>
```

---

## 📞 聯絡 Formspree 支援

如果以上方法都無法解決：

**Formspree 支援團隊**：
- 📧 Email: support@formspree.io
- 💬 Help Center: https://help.formspree.io/
- 📊 服務狀態: https://status.formspree.io/

**提供以下資訊**：
1. 您的 Formspree 帳號郵箱：arsunyiu@gmail.com
2. 表單端點 ID：xeoqgbew
3. 網站 URL：https://kimiqojk.gensparkspace.com/
4. 錯誤訊息截圖
5. 瀏覽器 Console 的錯誤日誌

---

## ✅ 成功指標

當表單正常運作時，您會看到：

### 訪客端
1. ✅ 提交後顯示：「✅ 已成功送出！我們會盡快回覆您。」
2. ✅ 表單欄位自動清空
3. ✅ 按鈕變回「送出查詢」
4. ✅ Console 無錯誤訊息

### 您的郵箱
1. ✅ 在 arsunyiu@gmail.com 收到通知郵件
2. ✅ 郵件包含完整的表單資料
3. ✅ 可以直接回覆郵件給訪客

### Formspree Dashboard
1. ✅ Submissions 頁面看到新記錄
2. ✅ 用量計數器增加：`XX / 50 submissions`
3. ✅ 可以查看提交詳情

---

## 📚 相關文檔

- [FORMSPREE-DETAILED-SETUP.md](./FORMSPREE-DETAILED-SETUP.md) - 詳細設置指南
- [FORM-QUICK-REFERENCE.md](./FORM-QUICK-REFERENCE.md) - 快速參考
- [FORMSPREE-SETUP.md](./FORMSPREE-SETUP.md) - 基礎設置

---

**祝您順利解決問題！如需進一步協助，請參考上述文檔或聯絡 Formspree 支援。** 🚀
