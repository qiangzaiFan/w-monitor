# 📖 API接口文档

> wj-fe-monitor完整的API参考和使用指南

## 📋 目录

1. [初始化API](#初始化api)
2. [配置选项](#配置选项)
3. [核心方法](#核心方法)
4. [框架专用API](#框架专用api)
5. [性能监控API](#性能监控api)
6. [数据类型](#数据类型)
7. [事件回调](#事件回调)
8. [错误处理](#错误处理)

---

## 🚀 初始化API

### `init(options)`

初始化监控SDK，配置监控参数。

#### 参数

| 参数 | 类型 | 必需 | 默认值 | 描述 |
|-----|------|------|--------|------|
| `options` | `InitOptions` | 是 | `{}` | 配置选项对象 |

#### 使用示例

```typescript
import { init } from 'wj-fe-monitor-browser';

// 基础初始化
init({
  dsn: 'https://your-monitor-server.com/errors/upload',
  apikey: 'your-api-key'
});

// 完整配置初始化
init({
  dsn: 'https://monitor.example.com/errors',
  apikey: 'prod-api-key-123',
  debug: false,
  maxBreadcrumbs: 50,
  throttleDelayTime: 1000,
  beforeDataReport: async (data) => {
    // 自定义数据处理
    data.userId = getCurrentUserId();
    return data;
  },
  onRouteChange: (from, to) => {
    console.log(`Route changed: ${from} → ${to}`);
  }
});
```

---

## ⚙️ 配置选项

### `InitOptions` 接口

```typescript
interface InitOptions {
  // ===== 基础配置 =====
  /** 错误上报地址 */
  dsn?: string;
  /** 埋点上报地址 */
  trackDsn?: string;
  /** API密钥 */
  apikey?: string;
  /** 埋点密钥 */
  trackKey?: string;
  /** 是否禁用监控 */
  disabled?: boolean;
  /** 调试模式 */
  debug?: boolean;
  
  // ===== 功能开关 =====
  /** 静默控制台 */
  silentConsole?: boolean;
  /** 静默XHR监控 */
  silentXhr?: boolean;
  /** 静默Fetch监控 */
  silentFetch?: boolean;
  /** 静默路由监控 */
  silentRoute?: boolean;
  
  // ===== 数据配置 =====
  /** 最大面包屑数量 */
  maxBreadcrumbs?: number;
  /** 节流延迟时间 */
  throttleDelayTime?: number;
  /** 最大重复错误数 */
  maxDuplicateCount?: number;
  
  // ===== 过滤配置 =====
  /** XHR URL过滤正则 */
  filterXhrUrlRegExp?: RegExp;
  /** 包含TraceId的URL正则 */
  includeHttpUrlTraceIdRegExp?: RegExp;
  /** TraceId字段名 */
  traceIdFieldName?: string;
  /** 是否启用TraceId */
  enableTraceId?: boolean;
  
  // ===== 上报配置 =====
  /** 使用图片上报 */
  useImgUpload?: boolean;
  
  // ===== 回调函数 =====
  /** 数据上报前处理 */
  beforeDataReport?: (data: any) => Promise<any>;
  /** XHR请求发送前处理 */
  beforeAppAjaxSend?: (config: any, xhr: any) => void;
  /** XHR配置 */
  configReportXhr?: (xhr: XMLHttpRequest, data: any) => void;
  /** 上报URL配置 */
  configReportUrl?: (data: any, dsn: string) => string;
  /** 追踪ID生成函数 */
  backTrackerId?: () => string | number;
  /** 路由变化回调 */
  onRouteChange?: (from: string, to: string) => void;
  
  // ===== 微信小程序配置 =====
  /** 小程序启动 */
  appOnLaunch?: (options: any) => void;
  /** 小程序显示 */
  appOnShow?: (options: any) => void;
  /** 小程序隐藏 */
  appOnHide?: () => void;
  /** 页面卸载 */
  pageOnUnload?: () => void;
  /** 页面显示 */
  pageOnShow?: () => void;
  /** 页面隐藏 */
  pageOnHide?: () => void;
  /** 页面未找到 */
  onPageNotFound?: (options: any) => void;
  /** 分享 */
  onShareAppMessage?: (options: any) => void;
  /** 分享到朋友圈 */
  onShareTimeline?: (options: any) => void;
  /** Tab点击 */
  onTabItemTap?: (options: any) => void;
  /** 跳转小程序 */
  wxNavigateToMiniProgram?: (options: any) => any;
  /** 触发事件 */
  triggerWxEvent?: (event: any, data: any) => void;
  
  // ===== 微信小程序上报配置 =====
  /** 微信小程序请求配置 */
  configReportWxRequest?: (data: any) => any;
}
```

### 配置示例

#### 基础配置

```typescript
const basicConfig = {
  dsn: 'https://monitor.example.com/errors',
  apikey: 'your-api-key',
  debug: false
};
```

#### 生产环境配置

```typescript
const prodConfig = {
  dsn: 'https://monitor.prod.com/errors',
  apikey: process.env.MONITOR_API_KEY,
  debug: false,
  silentConsole: true,
  maxBreadcrumbs: 100,
  throttleDelayTime: 2000,
  maxDuplicateCount: 3,
  
  // 过滤配置
  filterXhrUrlRegExp: /\/api\/health|\/api\/metrics/,
  enableTraceId: true,
  includeHttpUrlTraceIdRegExp: /\/api\/v\d+\//,
  traceIdFieldName: 'X-Request-ID',
  
  // 数据预处理
  beforeDataReport: async (data) => {
    // 添加用户信息
    data.userInfo = {
      userId: getUserId(),
      userName: getUserName(),
      timestamp: Date.now()
    };
    
    // 过滤敏感信息
    if (data.message && data.message.includes('password')) {
      return false;
    }
    
    return data;
  },
  
  // 路由变化监听
  onRouteChange: (from, to) => {
    analytics.track('route_change', { from, to });
  }
};
```

#### 开发环境配置

```typescript
const devConfig = {
  dsn: '', // 开发环境不上报
  debug: true,
  silentConsole: false,
  maxBreadcrumbs: 20,
  throttleDelayTime: 0, // 开发环境不节流
  
  beforeDataReport: async (data) => {
    console.log('Monitor Data:', data);
    return false; // 开发环境不上报
  }
};
```

---

## 🔧 核心方法

### `log(error, level?)`

手动上报错误信息。

#### 参数

| 参数 | 类型 | 必需 | 默认值 | 描述 |
|-----|------|------|--------|------|
| `error` | `Error \| string` | 是 | - | 错误对象或错误消息 |
| `level` | `Severity` | 否 | `Severity.Error` | 错误级别 |

#### 使用示例

```typescript
import { log, Severity } from 'wj-fe-monitor-browser';

// 上报字符串错误
log('用户操作失败');

// 上报Error对象
const error = new Error('网络请求超时');
log(error);

// 指定错误级别
log('警告信息', Severity.Warn);
```

### `track(eventName, data?)`

手动上报自定义事件。

#### 参数

| 参数 | 类型 | 必需 | 默认值 | 描述 |
|-----|------|------|--------|------|
| `eventName` | `string` | 是 | - | 事件名称 |
| `data` | `any` | 否 | `{}` | 事件数据 |

#### 使用示例

```typescript
import { track } from 'wj-fe-monitor-browser';

// 简单事件
track('button_click');

// 带数据的事件
track('purchase', {
  productId: '123',
  price: 99.99,
  currency: 'CNY'
});

// 复杂数据
track('user_action', {
  action: 'submit_form',
  formData: {
    name: '张三',
    email: 'zhangsan@example.com'
  },
  timestamp: Date.now()
});
```

---

## 🎯 框架专用API

### Vue.js集成

#### `MonitorVue`

Vue插件，用于集成Vue错误处理。

#### 使用方式

```typescript
import Vue from 'vue';
import { MonitorVue } from 'wj-fe-monitor-vue';

// 安装插件
Vue.use(MonitorVue);

// 在组件中使用
export default {
  methods: {
    handleError() {
      // 手动上报Vue相关错误
      this.$monitor.log('Vue组件错误');
    }
  }
};
```

#### Vue错误边界集成

```typescript
// Vue 2.x Error Boundary
export default {
  errorCaptured(err, vm, info) {
    // 自动集成，无需手动调用
    // 错误会被自动捕获和上报
    
    // 可以添加额外的错误处理
    console.error('Component error:', err);
    
    // 返回false阻止错误继续向上传播
    return false;
  }
};

// Vue 3.x Error Boundary
export default {
  errorCaptured(err, instance, info) {
    // 错误自动上报
    console.error('Vue 3 error:', err);
    return false;
  }
};
```

### React集成

#### `errorBoundaryReport(error)`

在React Error Boundary中上报错误。

#### 参数

| 参数 | 类型 | 必需 | 默认值 | 描述 |
|-----|------|------|--------|------|
| `error` | `Error` | 是 | - | 错误对象 |

#### 使用方式

```typescript
import React from 'react';
import { errorBoundaryReport } from 'wj-fe-monitor-react';

class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    // 上报错误
    errorBoundaryReport(error);
    
    // 可以添加额外的错误信息
    console.error('Error caught by boundary:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}

// 函数组件中使用（React 16.8+）
import { useEffect } from 'react';

function MyComponent() {
  useEffect(() => {
    const handleError = (event) => {
      errorBoundaryReport(event.error);
    };
    
    window.addEventListener('error', handleError);
    return () => window.removeEventListener('error', handleError);
  }, []);
  
  return <div>Component Content</div>;
}
```

---

## 📊 性能监控API

### `WebVitals` 类

性能监控核心类，用于收集和上报Web性能指标。

#### 构造函数

```typescript
import { WebVitals } from 'wj-fe-monitor-web-performance';

const vitals = new WebVitals({
  appId: 'your-app-id',           // 应用ID
  version: '1.0.0',               // 应用版本
  reportCallback: (metrics) => {  // 上报回调
    console.log('Performance metrics:', metrics);
  },
  immediately: false,              // 是否立即上报
  isCustomEvent: false,            // 是否使用自定义事件
  logFpsCount: 5,                  // FPS采样次数
  apiConfig: {},                   // API配置
  hashHistory: true,               // 是否hash路由
  excludeRemotePath: [],           // 排除的远程路径
  maxWaitCCPDuration: 30000,     // CCP最大等待时间
  scoreConfig: {}                  // 评分配置
});
```

#### 方法

##### `getCurrentMetrics()`

获取当前所有性能指标。

```typescript
const metrics = vitals.getCurrentMetrics();
console.log('Current metrics:', metrics);

// 返回示例
{
  FP: { name: 'FP', value: 1234, rating: 'good', score: 100 },
  FCP: { name: 'FCP', value: 1456, rating: 'good', score: 100 },
  LCP: { name: 'LCP', value: 2345, rating: 'needs-improvement', score: 50 },
  FID: { name: 'FID', value: 89, rating: 'good', score: 100 },
  CLS: { name: 'CLS', value: 0.05, rating: 'good', score: 100 }
}
```

##### `setStartMark(markName)`

设置自定义性能标记的开始点。

```typescript
// 标记API调用开始
vitals.setStartMark('api-call');
```

##### `setEndMark(markName)`

设置自定义性能标记的结束点，并计算持续时间。

```typescript
// 标记API调用结束，自动计算耗时
vitals.setEndMark('api-call');

// 可以在上报回调中获取自定义指标
// metrics 将包含: { name: 'api-callMetrics', value: 耗时, rating: 'custom' }
```

##### `clearMark(markName)`

清除指定的性能标记。

```typescript
// 清除标记
vitals.clearMark('api-call');
```

##### `customContentfulPaint()`

触发自定义内容绘制事件。

```typescript
// 当重要内容渲染完成后调用
renderImportantContent() {
  // 渲染逻辑...
  
  // 触发自定义内容绘制
  vitals.customContentfulPaint();
}
```

#### 性能指标详解

##### FP (First Paint)

首次绘制时间，衡量页面开始渲染的时间点。

```typescript
// 指标结构
{
  name: 'FP',
  value: 1234,        // 时间（毫秒）
  rating: 'good',     // 评级：good/needs-improvement/poor
  score: 100,         // 评分（0-100）
  entries: [...],     // 相关性能条目
  navigationType: 'navigate' // 导航类型
}
```

##### FCP (First Contentful Paint)

首次内容绘制时间，衡量用户首次看到内容的时间。

```typescript
// 优秀：≤1.8s，需改进：≤3s，差：>3s
{
  name: 'FCP',
  value: 1567,
  rating: 'good',
  score: 100
}
```

##### LCP (Largest Contentful Paint)

最大内容绘制时间，衡量主要内容加载完成的时间。

```typescript
// 优秀：≤2.5s，需改进：≤4s，差：>4s
{
  name: 'LCP',
  value: 2890,
  rating: 'needs-improvement',
  score: 50
}
```

##### FID (First Input Delay)

首次输入延迟，衡量用户首次交互的响应时间。

```typescript
// 优秀：≤100ms，需改进：≤300ms，差：>300ms
{
  name: 'FID',
  value: 45,
  rating: 'good',
  score: 100
}
```

##### CLS (Cumulative Layout Shift)

累积布局偏移，衡量页面视觉稳定性。

```typescript
// 优秀：≤0.1，需改进：≤0.25，差：>0.25
{
  name: 'CLS',
  value: 0.05,
  rating: 'good',
  score: 100
}
```

---

## 📋 数据类型

### 错误数据类型

#### `ReportDataType`

```typescript
interface ReportDataType {
  // 基础信息
  type: ErrorTypes;           // 错误类型
  message: string;            // 错误消息
  name: string;               // 错误名称
  level: Severity;            // 错误级别
  time: number;               // 时间戳
  url: string;                // 发生页面URL
  
  // 堆栈信息
  stack?: Array<{
    url: string;              // 文件URL
    func: string;             // 函数名
    args: string;             // 参数
    line: number;             // 行号
    col: number;              // 列号
  }>;
  
  // 额外信息
  errorId?: string;           // 错误ID（去重用）
  customData?: any;           // 自定义数据
}
```

#### 使用示例

```typescript
// 错误数据示例
{
  type: 'javascript_error',
  name: 'TypeError',
  message: "Cannot read property 'name' of undefined",
  level: 'error',
  time: 1640995200000,
  url: 'https://example.com/page',
  stack: [
    {
      url: 'https://example.com/app.js',
      func: 'handleClick',
      args: '',
      line: 123,
      col: 45
    }
  ],
  errorId: 'error-unique-id-123',
  customData: {
    userAction: 'button_click',
    formData: { /* ... */ }
  }
}
```

### HTTP监控数据类型

#### `MonitorHttp`

```typescript
interface MonitorHttp {
  // 请求信息
  type: HttpTypes;            // 请求类型（xhr/fetch）
  method: string;             // HTTP方法
  url: string;                // 请求URL
  reqData?: any;              // 请求数据
  
  // 响应信息
  status: number;             // 响应状态码
  responseText?: string;      // 响应文本
  elapsedTime: number;        // 耗时（毫秒）
  time: number;               // 请求时间戳
  
  // 链路追踪
  traceId?: string;           // 追踪ID
}
```

#### 使用示例

```typescript
// HTTP监控数据示例
{
  type: 'fetch',
  method: 'POST',
  url: 'https://api.example.com/users',
  reqData: { name: '张三', age: 25 },
  status: 200,
  responseText: '{"id": 123, "name": "张三"}',
  elapsedTime: 234,
  time: 1640995200000,
  traceId: 'trace-123-456'
}
```

### 面包屑数据类型

#### `BreadcrumbData`

```typescript
interface BreadcrumbData {
  // 基础信息
  type: BreadCrumbTypes;      // 面包屑类型
  category: string;           // 分类
  data: any;                  // 数据
  level: Severity;            // 级别
  time: number;               // 时间戳
}
```

#### 面包屑类型

```typescript
enum BreadCrumbTypes {
  // HTTP请求
  XHR = 'xhr',
  FETCH = 'fetch',
  
  // 用户交互
  CLICK = 'click',
  
  // 路由变化
  ROUTE = 'route',
  
  // 控制台
  CONSOLE = 'console',
  
  // 错误
  CODE_ERROR = 'code_error',
  RESOURCE = 'resource',
  UNHANDLEDREJECTION = 'unhandledrejection',
  
  // 框架相关
  VUE = 'vue',
  REACT = 'react'
}
```

---

## 🔄 事件回调

### `beforeDataReport(data)`

数据上报前的预处理回调。

#### 参数

| 参数 | 类型 | 描述 |
|-----|------|------|
| `data` | `any` | 待上报的数据 |

#### 返回值

- `Promise<any>` - 处理后的数据，返回`false`取消上报

#### 使用示例

```typescript
init({
  beforeDataReport: async (data) => {
    // 添加用户信息
    data.userInfo = {
      userId: getUserId(),
      userName: getUserName(),
      timestamp: Date.now()
    };
    
    // 过滤测试环境错误
    if (window.location.hostname === 'localhost') {
      return false;
    }
    
    // 过滤敏感信息
    if (data.message && data.message.includes('password')) {
      data.message = data.message.replace(/password=\w+/g, 'password=***');
    }
    
    // 添加业务上下文
    data.businessContext = {
      pageType: getPageType(),
      userType: getUserType(),
      experimentVariant: getExperimentVariant()
    };
    
    return data;
  }
});
```

### `onRouteChange(from, to)`

路由变化时的回调函数。

#### 参数

| 参数 | 类型 | 描述 |
|-----|------|------|
| `from` | `string` | 来源路由 |
| `to` | `string` | 目标路由 |

#### 使用示例

```typescript
init({
  onRouteChange: (from, to) => {
    // 记录用户行为
    analytics.track('route_change', {
      from,
      to,
      timestamp: Date.now()
    });
    
    // 性能分析
    if (to.includes('/product/')) {
      // 商品详情页，记录访问深度
      recordProductVisit(to);
    }
    
    // 错误统计
    if (from.includes('/checkout') && to.includes('/payment')) {
      // 结算到支付，记录转化率
      recordCheckoutConversion();
    }
  }
});
```

### `beforeAppAjaxSend(config, xhr)`

HTTP请求发送前的回调。

#### 参数

| 参数 | 类型 | 描述 |
|-----|------|------|
| `config` | `object` | 请求配置 `{ method, url }` |
| `xhr` | `XMLHttpRequest` | XHR实例 |

#### 使用示例

```typescript
init({
  beforeAppAjaxSend: (config, xhr) => {
    // 添加认证token
    const token = getAuthToken();
    if (token) {
      xhr.setRequestHeader('Authorization', `Bearer ${token}`);
    }
    
    // 添加请求ID
    const requestId = generateRequestId();
    xhr.setRequestHeader('X-Request-ID', requestId);
    
    // 添加用户信息
    const userInfo = getUserInfo();
    if (userInfo) {
      xhr.setRequestHeader('X-User-ID', userInfo.userId);
      xhr.setRequestHeader('X-User-Name', userInfo.userName);
    }
    
    // 添加环境信息
    xhr.setRequestHeader('X-App-Version', process.env.APP_VERSION);
    xhr.setRequestHeader('X-Environment', process.env.NODE_ENV);
  }
});
```

---

## ❌ 错误处理

### 错误级别

```typescript
enum Severity {
  Silent = 'silent',    // 静默
  Error = 'error',      // 错误
  Warn = 'warn',        // 警告
  Info = 'info',        // 信息
  Debug = 'debug'       // 调试
}
```

### 错误类型

```typescript
enum ErrorTypes {
  JAVASCRIPT_ERROR = 'javascript_error',      // JavaScript错误
  RESOURCE_ERROR = 'resource_error',          // 资源加载错误
  PROMISE_ERROR = 'promise_error',            // Promise错误
  HTTP_ERROR = 'http_error',                  // HTTP错误
  VUE_ERROR = 'vue_error',                    // Vue错误
  REACT_ERROR = 'react_error',                // React错误
  CUSTOM_ERROR = 'custom_error'               // 自定义错误
}
```

### 错误处理示例

#### 1. JavaScript运行时错误

```typescript
// 自动捕获和上报
try {
  riskyOperation();
} catch (error) {
  // 错误会被自动捕获和上报
  console.error('Operation failed:', error);
}
```

#### 2. Promise异常

```typescript
// Promise链中的错误
fetch('/api/data')
  .then(response => response.json())
  .then(data => {
    // 处理数据
  })
  .catch(error => {
    // 错误会被自动捕获和上报
    console.error('Fetch failed:', error);
  });

// 未捕获的Promise异常也会被自动上报
new Promise((resolve, reject) => {
  setTimeout(() => {
    reject(new Error('Async operation failed'));
  }, 1000);
});
```

#### 3. 资源加载错误

```typescript
// 图片加载错误
<img 
  src="/path/to/image.jpg" 
  onError={(e) => {
    // 错误会被自动捕获和上报
    console.error('Image failed to load');
  }}
/>

// 脚本加载错误
<script 
  src="/path/to/script.js"
  onerror="console.error('Script failed to load')"
></script>
```

#### 4. HTTP请求错误

```typescript
// XHR错误
const xhr = new XMLHttpRequest();
xhr.open('GET', '/api/data');
xhr.onerror = function() {
  // 错误会被自动捕获和上报
  console.error('XHR request failed');
};
xhr.send();

// Fetch错误
fetch('/api/data')
  .then(response => {
    if (!response.ok) {
      // HTTP错误状态码会被自动上报
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return response.json();
  });
```

#### 5. 自定义错误

```typescript
// 业务逻辑错误
function validateUserInput(input) {
  if (!input.email) {
    const error = new Error('Email is required');
    error.name = 'ValidationError';
    
    // 手动上报自定义错误
    log(error, Severity.Warn);
    return false;
  }
  
  if (!isValidEmail(input.email)) {
    const error = new Error('Invalid email format');
    error.name = 'ValidationError';
    
    log(error, Severity.Warn);
    return false;
  }
  
  return true;
}

// 手动上报业务错误
function handleBusinessError(errorCode, errorMessage) {
  const error = new Error(errorMessage);
  error.name = 'BusinessError';
  error.code = errorCode;
  
  log(error, Severity.Error);
}
```

---

## 📊 完整使用示例

### 1. 基础错误监控

```typescript
import { init, log } from 'wj-fe-monitor-browser';

// 初始化监控
init({
  dsn: 'https://monitor.example.com/errors',
  apikey: 'your-api-key'
});

// 应用代码
function riskyOperation() {
  try {
    // 可能出错的代码
    const result = JSON.parse(invalidJson);
  } catch (error) {
    // 错误会被自动捕获和上报
    // 也可以手动添加额外信息
    log(error);
  }
}
```

### 2. 性能监控集成

```typescript
import { init } from 'wj-fe-monitor-browser';
import { WebVitals } from 'wj-fe-monitor-web-performance';

// 初始化错误监控
init({
  dsn: 'https://monitor.example.com/errors',
  apikey: 'your-api-key'
});

// 初始化性能监控
const vitals = new WebVitals({
  appId: 'my-app',
  version: '1.0.0',
  immediately: false,
  reportCallback: (metrics) => {
    // 性能指标分析
    if (metrics.LCP && metrics.LCP.rating === 'poor') {
      console.warn('LCP性能较差，需要优化');
    }
    
    // 发送到分析平台
    analytics.track('performance_metrics', metrics);
  }
});

// 监控关键业务操作
function loadImportantData() {
  vitals.setStartMark('load-data');
  
  fetch('/api/important-data')
    .then(response => response.json())
    .then(data => {
      vitals.setEndMark('load-data');
      return data;
    });
}
```

### 3. Vue项目完整集成

```typescript
// main.js
import Vue from 'vue';
import App from './App.vue';
import { MonitorVue } from 'wj-fe-monitor-vue';
import { init } from 'wj-fe-monitor-browser';

// 初始化监控
init({
  dsn: process.env.VUE_APP_MONITOR_DSN,
  apikey: process.env.VUE_APP_MONITOR_API_KEY,
  debug: process.env.NODE_ENV === 'development',
  onRouteChange: (from, to) => {
    // 路由变化追踪
    console.log(`Route: ${from} → ${to}`);
  }
});

// 安装Vue插件
Vue.use(MonitorVue);

// 创建应用
new Vue({
  render: h => h(App),
  
  // 全局错误处理
  errorHandler(err, vm, info) {
    console.error('Global error:', err, info);
  }
}).$mount('#app');
```

### 4. React项目完整集成

```typescript
// App.jsx
import React from 'react';
import { init } from 'wj-fe-monitor-browser';
import { errorBoundaryReport } from 'wj-fe-monitor-react';

// 初始化监控
init({
  dsn: process.env.REACT_APP_MONITOR_DSN,
  apikey: process.env.REACT_APP_MONITOR_API_KEY,
  debug: process.env.NODE_ENV === 'development'
});

// 错误边界组件
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    // 上报错误
    errorBoundaryReport(error);
    
    // 额外处理
    console.error('Error caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}

// 主应用
function App() {
  return (
    <ErrorBoundary>
      <Router>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </Router>
    </ErrorBoundary>
  );
}
```

---

这份API文档涵盖了wj-fe-monitor的所有核心API、配置选项、数据类型和使用示例。通过这些API，你可以：

1. **灵活配置监控参数**: 根据不同环境配置合适的监控策略
2. **自定义错误处理**: 通过回调函数实现个性化的错误处理逻辑
3. **集成性能监控**: 使用WebVitals API监控和分析应用性能
4. **框架深度集成**: 在Vue和React项目中实现无缝的错误监控
5. **扩展监控功能**: 通过自定义事件和性能标记扩展监控能力

需要我详细解释某个特定API的使用方法或提供更多的使用示例吗？