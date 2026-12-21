# JD Store

[繁體中文](README.md) | [English](README.en.md)

使用 Ruby on Rails 開發的電子商務網站，包含購物車、訂單管理系統及管理員後台。

這是我第一個從零開始獨立開發的全端專案。

---

## 線上展示

目前已停止服務。

請參考 [YouTube 操作影片](https://www.youtube.com/watch?v=wQBasrAbekg)，了解完整的使用者購物流程與管理員訂單管理功能。

---

## 技術架構

### 後端
- Ruby on Rails
- SQLite3（開發／測試）、PostgreSQL（正式環境）

### 前端
- HTML / CSS / JavaScript / Tailwind CSS

### 身分驗證與業務邏輯
- Devise（使用者身分驗證）
- AASM（訂單狀態機）

### 其他技術
- i18n（英文／繁體中文）
- Action Mailer + SendGrid（電子郵件通知，已設定 SPF/DKIM）
- Amazon S3（商品圖片儲存）
- Cloudflare（網域、CDN、SendGrid DNS 驗證）
- Render（部署）
- Git / GitHub

---

## 功能介紹

### 使用者功能
- 使用者註冊及登入／登出
- 商品瀏覽
- Session 購物車系統
- 動態更新購物車商品數量
- 結帳與建立訂單
- 訂單紀錄與進度查詢

### 管理員功能
- 商品管理（CRUD）
- 訂單管理（查看及更新訂單狀態）

### 訂單系統
- 使用 AASM 狀態機管理訂單生命週期

### 訂單狀態機圖

<img width="599" height="420" alt="訂單狀態機圖" src="https://github.com/user-attachments/assets/ee95a71f-aee9-4c6c-98f2-20c6322575d2" />

### 系統功能
- 多語系支援（英文／繁體中文）
- 使用 Amazon S3 上傳及儲存商品圖片
- 使用 Action Mailer + SendGrid 發送電子郵件通知（已設定 SPF/DKIM）

---

## 開發學習成果

- 使用 Rails MVC 架構建立全端電子商務應用程式
- 設計商品、購物車及訂單管理的 RESTful 流程
- 使用 AASM 實作訂單狀態機
- 設計資料庫關聯（User / Order / Product）
- 使用 Devise 實作使用者身分驗證
- 整合 Amazon S3 進行商品圖片上傳與儲存
- 設定 SendGrid SPF/DKIM，改善正式環境電子郵件寄送
- 使用 Cloudflare 管理網域、CDN 及電子郵件 DNS 驗證
- 管理不同環境的資料庫設定（SQLite3 → PostgreSQL）
- 使用 Render 部署應用程式

---

## 未來改進方向

- 將 Session 購物車改為持久化購物車系統
- 整合金流服務（Stripe）
- 新增商品搜尋與篩選功能

---

## 操作畫面

### 使用者操作流程

* 首頁

<img width="1920" height="1080" alt="首頁" src="https://github.com/user-attachments/assets/719abeca-1ae8-41f8-adc0-82c76b966660" />

* 商品頁面

<img width="1920" height="1080" alt="商品頁面" src="https://github.com/user-attachments/assets/4e2b4b7f-2f86-4dd0-b2c2-391acb2b3e55" />

* 購物車頁面

<img width="1920" height="1080" alt="購物車頁面" src="https://github.com/user-attachments/assets/a19df5f2-623a-4162-b24f-50d6f51e8853" />

* 結帳頁面

<img width="1920" height="1080" alt="結帳頁面" src="https://github.com/user-attachments/assets/a8a609e4-a54b-439a-9831-dcffeccc7fdc" />

### 管理員後台

* 商品管理

<img width="1920" height="1080" alt="管理員商品管理" src="https://github.com/user-attachments/assets/ce3fcbda-0036-4008-bfc7-60205e62e3fa" />

* 訂單管理

<img width="1920" height="1080" alt="管理員訂單管理" src="https://github.com/user-attachments/assets/4dc42c1b-4abf-432e-9dd7-391a0e016072" />

---

## 安裝與執行（本機環境）

**注意：** 本專案最初於 macOS 環境開發，尚未確認 Windows 相容性。

```bash
git clone https://github.com/tsuyunoha/jdstore20260507.git
cd jdstore20260507
bundle install
rails db:create # 選擇性執行（SQLite3 會自動建立資料庫檔案）
rails db:migrate
rails db:seed
bin/dev
```

啟動伺服器後，開啟：

http://localhost:3000

## 開發環境

Ruby 版本：3.2.2  
Rails 版本：8.1.3

資料庫：
- 開發環境：SQLite3（本機測試）
- 正式環境：PostgreSQL（部署於 Render）

---

## 聯絡資訊

- GitHub：https://github.com/tsuyunoha
