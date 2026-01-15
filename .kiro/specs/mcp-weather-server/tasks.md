# 實作計畫: MCP Weather Server

## 概述

本實作計畫將 MCP Weather Server 設計轉換為可執行的開發任務。採用 TDD 開發模式，優先建立測試框架，然後逐步實作核心功能。每個任務都建立在前一個任務的基礎上，確保程式碼持續整合且可運行。

## 任務清單

- [ ] 1. 建立專案結構與配置
  - 建立 package.json，包含專案元數據和依賴項（@modelcontextprotocol/sdk, typescript, @types/node）
  - 建立 tsconfig.json，配置 TypeScript 編譯選項（target: ES2020, module: commonjs, outDir: dist）
  - 建立 src 目錄和 src/index.ts 主檔案
  - 新增 build 和 start scripts 到 package.json
  - _需求: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

- [ ] 2. 設定測試框架
  - 安裝測試依賴項（jest, @types/jest, ts-jest, fast-check）
  - 建立 jest.config.js 配置檔案
  - 建立 src/__tests__ 目錄
  - 新增 test script 到 package.json
  - _需求: 測試基礎設施_

- [ ] 3. 定義資料模型與介面
  - [ ] 3.1 建立 src/types.ts 定義 TypeScript 介面
    - 定義 WeatherData 介面（city, temperature, condition, humidity）
    - 定義 ToolRequest 介面（name, arguments）
    - 定義 ToolResponse 介面（content 陣列）
    - _需求: 資料模型定義_

  - [ ] 3.2 撰寫資料模型的單元測試
    - 測試 WeatherData 物件建立
    - 測試型別約束
    - _需求: 資料模型驗證_

- [ ] 4. 實作天氣數據產生器
  - [ ] 4.1 建立 src/weather.ts 實作天氣數據邏輯
    - 實作 generateWeatherData(city: string): WeatherData 函式
    - 產生隨機溫度（15-35°C）、天氣狀況（晴天/多雲/雨天）、濕度（40-90%）
    - 實作 formatWeatherData(data: WeatherData): string 函式
    - 格式化輸出包含所有欄位的中文描述
    - _需求: 3.2, 3.3, 3.4_

  - [ ] 4.2 撰寫天氣數據產生器的屬性測試
    - **屬性 1: 有效輸入產生完整天氣數據**
    - **驗證需求: 3.2, 3.3, 3.4**
    - 使用 fast-check 產生隨機城市名稱
    - 驗證回傳文字包含城市、溫度、天氣狀況、濕度
    - 最少 100 次迭代
    - 標籤: `Feature: mcp-weather-server, Property 1: 有效輸入產生完整天氣數據`

  - [ ] 4.3 撰寫格式化函式的單元測試
    - 測試特定城市（如「台北」）的格式化輸出
    - 驗證輸出格式符合預期
    - _需求: 3.4_

- [ ] 5. 實作參數驗證邏輯
  - [ ] 5.1 建立 src/validation.ts 實作驗證函式
    - 實作 validateCity(city?: string): { valid: boolean; error?: string } 函式
    - 檢查 city 參數是否存在
    - 檢查 city 是否為非空字串（排除空白字元）
    - 回傳中文錯誤訊息
    - _需求: 3.1, 4.1, 4.2, 4.4_

  - [ ] 5.2 撰寫參數驗證的單元測試
    - 測試缺少 city 參數的情況
    - 測試空字串的情況（邊界情況）
    - 測試僅包含空白字元的情況（邊界情況）
    - 測試有效城市名稱的情況
    - 驗證錯誤訊息為中文
    - _需求: 4.1, 4.2, 4.4_

- [ ] 6. 實作工具處理器
  - [ ] 6.1 建立 src/handler.ts 實作工具處理邏輯
    - 實作 handleToolCall(request: ToolRequest): Promise<ToolResponse> 函式
    - 整合參數驗證邏輯
    - 整合天氣數據產生器
    - 實作錯誤處理（try-catch）
    - 確保所有錯誤訊息使用中文
    - _需求: 3.1, 3.2, 4.3, 4.4_

  - [ ] 6.2 撰寫工具處理器的屬性測試
    - **屬性 2: 參數驗證一致性**
    - **驗證需求: 3.1**
    - 產生隨機工具請求（有效和無效參數）
    - 驗證參數驗證在業務邏輯之前執行
    - 最少 100 次迭代
    - 標籤: `Feature: mcp-weather-server, Property 2: 參數驗證一致性`

  - [ ] 6.3 撰寫錯誤處理的屬性測試
    - **屬性 3: 錯誤處理完整性**
    - **驗證需求: 4.3, 4.4**
    - 產生各種會導致錯誤的輸入
    - 驗證所有錯誤都被捕獲並回傳中文錯誤訊息
    - 最少 100 次迭代
    - 標籤: `Feature: mcp-weather-server, Property 3: 錯誤處理完整性`

  - [ ] 6.4 撰寫工具處理器的單元測試
    - 測試成功處理有效請求
    - 測試處理異常不會導致崩潰
    - _需求: 3.1, 3.2, 4.3_

- [ ] 7. 檢查點 - 確保所有測試通過
  - 執行所有單元測試和屬性測試
  - 確認測試覆蓋率達標
  - 如有問題請詢問使用者

- [ ] 8. 實作 MCP Server 主程式
  - [ ] 8.1 在 src/index.ts 實作伺服器初始化
    - 匯入 @modelcontextprotocol/sdk 的 Server 和 StdioServerTransport
    - 建立 Server 實例，配置名稱（"mcp-weather-server"）和版本（"1.0.0"）
    - 註冊 get_weather 工具定義（名稱、描述、inputSchema）
    - 設定工具請求處理器，呼叫 handleToolCall
    - 建立 StdioServerTransport 實例
    - 連接傳輸層到伺服器
    - 啟動伺服器
    - _需求: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ] 8.2 撰寫伺服器初始化的單元測試
    - 測試伺服器配置正確（名稱、版本）
    - 測試工具定義符合 MCP 規範
    - 測試 inputSchema 結構正確
    - _需求: 1.5, 2.1, 2.2, 2.3, 2.4, 2.5_

- [ ] 9. 整合測試與最終驗證
  - [ ] 9.1 撰寫整合測試
    - 測試完整的請求-回應流程
    - 測試多個連續請求的處理
    - 測試錯誤恢復機制
    - _需求: 所有功能需求_

  - [ ] 9.2 建立 README.md 文件
    - 說明專案用途
    - 提供安裝步驟（npm install）
    - 提供建置步驟（npm run build）
    - 提供執行步驟（npm start）
    - 提供測試步驟（npm test）
    - 包含使用範例
    - _需求: 專案文件_

- [ ] 10. 最終檢查點
  - 執行完整測試套件
  - 驗證建置流程正常
  - 確認所有需求都已實作
  - 如有問題請詢問使用者

## 注意事項

- 每個任務都參照特定需求以確保可追溯性
- 檢查點確保增量驗證
- 屬性測試驗證通用正確性屬性
- 單元測試驗證特定範例和邊界情況
- 遵循 TDD 開發模式：先寫測試，再實作功能
