# 金魚管家（Goldfish Butler）隱私權政策

開發者：Tsumo Works (積木工坊)（作者：Eric）｜套件名稱：`com.cropsevo.goldfishbutler`｜最後更新日期：2026-12-31

歡迎使用「金魚管家」（以下簡稱「本應用程式」）。本政策說明本應用程式如何處理、儲存與保護您的資料。

> **核心原則**：本應用程式無須註冊帳號、不設置開發者自建雲端資料庫、不含第三方廣告追蹤 SDK。您的所有待辦事項、金額紀錄、分類設定與單據照片皆儲存於手機本機。

## 一、資料類型與用途
- **待辦事項、繳費紀錄與自訂分類**：僅儲存於裝置本機 Room（SQLite）資料庫與本機 JSON 鏡像檔。
- **單據圖片與相機辨識（OCR）**：僅透過 Google ML Kit（中文文字辨識）進行影像文字擷取並保存於應用程式私有空間，不會上傳至開發者伺服器。
- **使用者自訂 Gemini API Key（選填）**：僅儲存於本機 `goldfish_ai_settings.xml`，並已明確排除於 Android 系統雲端備份與換機轉移之外。
- **AI 智慧文字解析**：僅在您自行輸入 Gemini API Key 並主動觸發解析／測試時，才會透過 HTTPS 將待解析文字傳送至 Google Gemini API（`generativelanguage.googleapis.com`）；未設定金鑰時完全使用本機規則解析。
- **通知與鬧鐘排程**：用於準時發送提醒通知、震動與響鈴，並於重開機後自動恢復既有排程。

## 二、權限說明
- `INTERNET` / `ACCESS_NETWORK_STATE`：用於呼叫使用者自訂金鑰之 Google Gemini API 與下載 ML Kit 中文辨識模型。
- `POST_NOTIFICATIONS`：用於顯示到期與繳費提醒通知。
- `SCHEDULE_EXACT_ALARM` / `SET_ALARM` / `WAKE_LOCK` / `VIBRATE` / `RECEIVE_BOOT_COMPLETED`：用於鬧鐘提醒與開機後重設排程。

## 三、第三方服務
- **Google ML Kit**：參閱 https://policies.google.com/privacy
- **Google Gemini API（選填）**：參閱 https://ai.google.dev/gemini-api/terms

## 四、資料匯出、備份與刪除
- 您可隨時透過 App 內「匯出／匯入 JSON 備份」自行保存資料。
- 可於 App 內刪除單筆事項、清空已完成項目、清除 API Key，或透過系統「清除儲存空間」／解除安裝永久刪除所有本機資料。

## 五、聯絡方式
- 工作室 / 開發者：**Tsumo Works (積木工坊)**（作者：Eric）
- 開發者聯絡信箱：**cropsapp9901@gmail.com**
