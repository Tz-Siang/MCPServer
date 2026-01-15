# 需求文件

## 簡介

本專案旨在建立一個基本的 MCP (Model Context Protocol) Server，使用 TypeScript 實作，透過 STDIO 進行通訊。該伺服器將提供一個天氣查詢工具，能夠根據城市名稱回傳模擬的天氣數據。

## 術語表

- **MCP_Server**: Model Context Protocol 伺服器，負責處理工具請求並回傳結果
- **Tool**: MCP 協議中的工具定義，包含名稱、描述和輸入結構描述
- **STDIO_Transport**: 標準輸入輸出傳輸層，用於程序間通訊
- **Weather_Tool**: 天氣查詢工具，接收城市名稱並回傳天氣數據
- **Tool_Handler**: 工具處理器，負責執行工具邏輯並回傳結果

## 需求

### 需求 1: 伺服器初始化與傳輸層

**使用者故事:** 作為開發者，我想要初始化一個 MCP Server 實例並設定 STDIO 傳輸層，以便能夠透過標準輸入輸出與客戶端通訊。

#### 驗收標準

1. THE MCP_Server SHALL 使用 TypeScript 實作
2. THE MCP_Server SHALL 在 Node.js v20 環境中運行
3. WHEN 伺服器啟動時，THE MCP_Server SHALL 建立 StdioServerTransport 實例
4. WHEN 傳輸層建立後，THE MCP_Server SHALL 將其連接到伺服器實例
5. THE MCP_Server SHALL 包含伺服器名稱和版本資訊

### 需求 2: 天氣工具註冊

**使用者故事:** 作為開發者，我想要註冊一個天氣查詢工具到 MCP Server，以便客戶端能夠發現和使用該工具。

#### 驗收標準

1. THE Weather_Tool SHALL 命名為 "get_weather"
2. THE Weather_Tool SHALL 包含描述："取得指定城市的天氣資訊"
3. THE Weather_Tool SHALL 定義 inputSchema，使用 JSON Schema 格式
4. THE inputSchema SHALL 要求一個必填的 city 屬性，類型為 string
5. THE inputSchema SHALL 包含 city 屬性的描述："要查詢天氣的城市名稱"

### 需求 3: 工具請求處理

**使用者故事:** 作為使用者，我想要透過 get_weather 工具查詢城市天氣，以便獲得該城市的天氣資訊。

#### 驗收標準

1. WHEN 接收到 get_weather 工具請求時，THE Tool_Handler SHALL 驗證請求參數
2. WHEN city 參數存在且為非空字串時，THE Tool_Handler SHALL 產生模擬天氣數據
3. THE 模擬天氣數據 SHALL 包含城市名稱、溫度（攝氏度）、天氣狀況描述和濕度百分比
4. THE Tool_Handler SHALL 以文字格式回傳天氣數據，包含所有欄位資訊

### 需求 4: 輸入驗證與錯誤處理

**使用者故事:** 作為開發者，我想要驗證輸入參數並處理錯誤情況，以便提供清晰的錯誤訊息給使用者。

#### 驗收標準

1. WHEN city 參數缺失時，THE Tool_Handler SHALL 回傳錯誤訊息："缺少必要參數: city"
2. WHEN city 參數為空字串時，THE Tool_Handler SHALL 回傳錯誤訊息："城市名稱不能為空"
3. IF 工具處理過程中發生錯誤，THEN THE Tool_Handler SHALL 回傳包含錯誤描述的訊息
4. THE 錯誤訊息 SHALL 使用中文表達

### 需求 5: 專案結構與依賴

**使用者故事:** 作為開發者，我想要有清晰的專案結構和完整的依賴定義，以便能夠快速建置和執行專案。

#### 驗收標準

1. THE 專案 SHALL 包含主要檔案 index.ts 於根目錄或 src 目錄
2. THE 專案 SHALL 包含 package.json 檔案，定義專案元數據
3. THE package.json SHALL 包含 @modelcontextprotocol/sdk 作為依賴項
4. THE package.json SHALL 定義 build script 用於編譯 TypeScript
5. THE package.json SHALL 定義 start script 用於執行編譯後的程式
6. THE 專案 SHALL 包含 tsconfig.json 檔案，配置 TypeScript 編譯選項
