# 設計文件

## 概述

本專案實作一個基於 MCP (Model Context Protocol) 的天氣查詢伺服器。伺服器使用 TypeScript 開發，透過 STDIO 傳輸層與客戶端通訊，提供一個 `get_weather` 工具來查詢城市的模擬天氣數據。

整體架構採用事件驅動模式，當客戶端透過標準輸入發送工具請求時，伺服器解析請求、執行對應的工具處理邏輯，並將結果透過標準輸出回傳給客戶端。

## 架構

### 系統架構圖

```mermaid
graph TB
    Client[MCP 客戶端] -->|STDIN| Transport[StdioServerTransport]
    Transport -->|請求| Server[MCP Server]
    Server -->|工具調用| Handler[Tool Handler]
    Handler -->|模擬數據| Generator[Weather Data Generator]
    Generator -->|天氣數據| Handler
    Handler -->|回應| Server
    Server -->|回應| Transport
    Transport -->|STDOUT| Client
```

### 架構說明

1. **傳輸層 (Transport Layer)**: 使用 `StdioServerTransport` 處理標準輸入輸出通訊
2. **伺服器層 (Server Layer)**: MCP Server 實例，負責協議處理和工具路由
3. **處理層 (Handler Layer)**: 工具處理器，執行具體的業務邏輯
4. **數據層 (Data Layer)**: 天氣數據產生器，提供模擬數據

## 元件與介面

### 1. MCP Server 實例

**職責**: 
- 初始化伺服器配置
- 註冊可用工具
- 處理工具請求路由

**介面**:
```typescript
interface ServerConfig {
  name: string;
  version: string;
}

function createServer(config: ServerConfig): Server
```

### 2. STDIO 傳輸層

**職責**:
- 建立標準輸入輸出通訊通道
- 序列化和反序列化訊息
- 管理連接生命週期

**介面**:
```typescript
class StdioServerTransport {
  constructor();
  connect(server: Server): Promise<void>;
}
```

### 3. 工具定義

**職責**:
- 定義工具元數據（名稱、描述）
- 定義輸入參數結構描述
- 驗證輸入參數

**介面**:
```typescript
interface ToolDefinition {
  name: string;
  description: string;
  inputSchema: {
    type: "object";
    properties: {
      [key: string]: {
        type: string;
        description: string;
      };
    };
    required: string[];
  };
}
```

### 4. 工具處理器

**職責**:
- 接收並驗證工具請求
- 執行工具邏輯
- 格式化並回傳結果

**介面**:
```typescript
interface ToolRequest {
  name: string;
  arguments: {
    city?: string;
  };
}

interface ToolResponse {
  content: Array<{
    type: "text";
    text: string;
  }>;
}

function handleToolCall(request: ToolRequest): Promise<ToolResponse>
```

### 5. 天氣數據產生器

**職責**:
- 產生模擬的天氣數據
- 格式化天氣資訊

**介面**:
```typescript
interface WeatherData {
  city: string;
  temperature: number;
  condition: string;
  humidity: number;
}

function generateWeatherData(city: string): WeatherData
function formatWeatherData(data: WeatherData): string
```

## 資料模型

### WeatherData

表示城市的天氣資訊。

```typescript
interface WeatherData {
  city: string;          // 城市名稱
  temperature: number;   // 溫度（攝氏度）
  condition: string;     // 天氣狀況（例如：晴天、多雲、雨天）
  humidity: number;      // 濕度百分比（0-100）
}
```

### ToolRequest

表示客戶端發送的工具請求。

```typescript
interface ToolRequest {
  name: string;          // 工具名稱
  arguments: {           // 工具參數
    city?: string;       // 城市名稱（可選，因為需要驗證）
  };
}
```

### ToolResponse

表示伺服器回傳的工具回應。

```typescript
interface ToolResponse {
  content: Array<{
    type: "text";        // 內容類型
    text: string;        // 回應文字
  }>;
}
```

## 正確性屬性

*屬性是一種特徵或行為，應該在系統的所有有效執行中保持為真——本質上是關於系統應該做什麼的正式陳述。屬性作為人類可讀規範和機器可驗證正確性保證之間的橋樑。*


### 屬性 1: 有效輸入產生完整天氣數據

*對於任何* 非空的城市名稱字串，當呼叫 get_weather 工具時，回傳的文字應該包含該城市名稱、溫度數值、天氣狀況描述和濕度百分比。

**驗證需求: 3.2, 3.3, 3.4**

### 屬性 2: 參數驗證一致性

*對於任何* 工具請求，在執行業務邏輯之前，系統應該先驗證 city 參數是否存在且為非空字串。

**驗證需求: 3.1**

### 屬性 3: 錯誤處理完整性

*對於任何* 在工具處理過程中發生的錯誤（包括參數驗證失敗、處理異常等），系統應該捕獲該錯誤並回傳包含錯誤描述的中文訊息。

**驗證需求: 4.3, 4.4**

## 錯誤處理

### 錯誤類型

1. **參數缺失錯誤**
   - 觸發條件: 請求中未提供 city 參數
   - 處理方式: 回傳錯誤訊息「缺少必要參數: city」
   - 狀態: 不中斷伺服器運行

2. **參數驗證錯誤**
   - 觸發條件: city 參數為空字串或僅包含空白字元
   - 處理方式: 回傳錯誤訊息「城市名稱不能為空」
   - 狀態: 不中斷伺服器運行

3. **處理異常**
   - 觸發條件: 工具處理過程中發生未預期的錯誤
   - 處理方式: 捕獲異常，記錄錯誤詳情，回傳通用錯誤訊息
   - 狀態: 不中斷伺服器運行，繼續處理後續請求

### 錯誤處理流程

```mermaid
graph TD
    Start[接收工具請求] --> ValidateName{city 參數存在?}
    ValidateName -->|否| Error1[回傳: 缺少必要參數]
    ValidateName -->|是| ValidateEmpty{city 非空?}
    ValidateEmpty -->|否| Error2[回傳: 城市名稱不能為空]
    ValidateEmpty -->|是| Process[處理請求]
    Process --> Success{處理成功?}
    Success -->|是| Return[回傳天氣數據]
    Success -->|否| Error3[回傳: 錯誤描述]
    Error1 --> End[結束]
    Error2 --> End
    Error3 --> End
    Return --> End
```

### 錯誤訊息格式

所有錯誤訊息應該：
- 使用中文表達
- 清楚描述錯誤原因
- 提供足夠資訊以便除錯
- 不洩露敏感的系統內部資訊

## 測試策略

### 測試方法

本專案採用雙重測試方法：

1. **單元測試**: 驗證特定範例、邊界情況和錯誤條件
2. **屬性測試**: 驗證跨所有輸入的通用屬性

兩者互補且都是必要的，以實現全面覆蓋。

### 單元測試重點

單元測試應該專注於：
- **特定範例**: 
  - 伺服器初始化配置正確
  - 工具定義符合 MCP 規範
  - 特定城市（如「台北」）回傳預期格式的數據
  
- **邊界情況**:
  - 空字串城市名稱被正確拒絕
  - 僅包含空白字元的城市名稱被正確拒絕
  
- **錯誤條件**:
  - 缺少 city 參數時回傳正確錯誤訊息
  - 處理異常時不會導致伺服器崩潰

### 屬性測試配置

**測試框架**: 使用 fast-check（TypeScript 的屬性測試庫）

**配置要求**:
- 每個屬性測試最少執行 100 次迭代
- 每個測試必須標註對應的設計文件屬性
- 標籤格式: `Feature: mcp-weather-server, Property {編號}: {屬性文字}`

**屬性測試實作**:

1. **屬性 1 測試**: 
   - 產生隨機的非空城市名稱
   - 呼叫 get_weather 工具
   - 驗證回傳文字包含城市、溫度、天氣狀況、濕度
   - 標籤: `Feature: mcp-weather-server, Property 1: 有效輸入產生完整天氣數據`

2. **屬性 2 測試**:
   - 產生隨機的工具請求（包含有效和無效參數）
   - 驗證參數驗證邏輯在業務邏輯之前執行
   - 標籤: `Feature: mcp-weather-server, Property 2: 參數驗證一致性`

3. **屬性 3 測試**:
   - 產生各種會導致錯誤的輸入
   - 驗證所有錯誤都被捕獲並回傳中文錯誤訊息
   - 標籤: `Feature: mcp-weather-server, Property 3: 錯誤處理完整性`

### 測試覆蓋目標

- 核心功能: 100% 覆蓋
- 錯誤處理路徑: 100% 覆蓋
- 邊界情況: 完整覆蓋所有已知邊界

### 持續驗證

- 所有測試應該在程式碼變更後自動執行
- 屬性測試的隨機種子應該可重現，以便除錯
- 測試失敗時應該提供清晰的失敗訊息和重現步驟
