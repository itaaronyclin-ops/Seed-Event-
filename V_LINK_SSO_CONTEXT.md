# V-Link SSO 系統開發者上下文 (Developer Context)

## 1. 系統架構概要
*   **技術棧:** Google Apps Script (GAS) 作為後端，Vanilla JS 作為前端。
*   **角色:** 
    *   **CAS (Central Authentication Service):** 由 sso_service.js 運作，管理 QR_Sessions (臨時登入) 與 AGCODE_Bindings (帳號關聯)。
    *   **Client (被登入端):** 交通事故管理系統 (`app.js`)，負責顯示 QR 並輪詢。
    *   **Authorizer (授權端):** 簽到系統 App，負責將使用者 AGCODE 寫入指定的 qrToken Session。

## 2. 核心 API 行為 (Action List)
所有請求均透過 doGet/doPost 轉發至 `handleRequest(e)`：
1.  `init_session`: 生成一個 UUID 作為 `qrToken`，並在 QR_Sessions 表格建立 PENDING 紀錄。
2.  `poll_session`: 根據 qrToken 與 system 查詢 Session 狀態。
    *   `authorized`: 已授權且已綁定，回傳 agcode 與本地帳號。
    *   `unbound`: 已授權但尚未建立 system 專屬綁定。
    *   `pending`: 使用者尚未掃描。
3.  `authorize`: 變更 Session 狀態為 AUTHORIZED 或 `BINDING_COMPLETE`。支援自動解析封裝參數。
4.  `get_user_data`: 根據 agcode 取得所有系統的綁定狀態與日誌。
5.  `remove_user_binding`: 解除特定系統的靈魂綁定。

## 3. 重要資料字典 (Data Schema)
*   **AGCODE:** 使用者的全域不變識別碼 (Root Identity)。
*   **System ID:** 字串 (如 `traffic`)，用於隔離不同系統的帳號空間。
*   **Binding:** 單一 AGCODE 與 單一 System ID 對應到一個 `Local Account`。

## 4. 登入邏輯流程圖 (Mermaid)
```mermaid
sequenceDiagram
    participant App as 交通系統 (Client)
    participant SSO as V-Link SSO (GAS)
    participant Phone as 簽到 App (Authorizer)
    
    App->>SSO: action=init_session
    SSO-->>App: return qrToken
    App->>App: 顯示 QR (含授權 URL)
    Note over App: 開始輪詢 poll_session
    
    Phone->>SSO: 掃描 QR & action=authorize (帶入 AGCODE)
    SSO->>SSO: 更新 Session 狀態 & 檢查寫入權限
    
    App->>SSO: action=poll_session
    SSO-->>App: status=authorized, account=xxx
    App->>App: 執行本地登入邏輯
```

## 5. 開發注意事項 (Implementation Notes for AI)
*   **CORS:** GAS 回傳內容需設定為 ContentService.MimeType.JSON 以利前端跨域呼叫。
*   **二階段綁定:** 若偵測到 `unbound`，Client 端必須呼叫本地 API 驗證帳密後，再發起帶有 agcode_ref 的二次掃碼。
*   **URL 解析:** SSO 腳本具備自動解讀 App 傳來的複雜封裝 URL (包含 qrToken 解析) 的容錯邏輯。
