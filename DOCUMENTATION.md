# 📚 wj-fe-monitor 完整文档

> 前端稳定性监控工具 - 企业级监控SDK解决方案

## 🎯 项目概述

wj-fe-monitor是一个企业级前端监控SDK，提供完整的前端稳定性监控解决方案。通过模块化的架构设计，支持多种前端框架和环境，帮助开发团队及时发现和解决前端异常，提升用户体验。

### 🌟 核心特性

- **🔍 全面错误监控**: JavaScript错误、资源加载错误、Promise异常
- **📊 性能指标监控**: FP、FCP、LCP、FID、CLS等核心Web指标
- **🌐 跨框架支持**: Vue、React、原生JavaScript、微信小程序
- **🚀 模块化架构**: 按需引入，轻量级设计
- **📱 多端适配**: 浏览器、微信小程序、移动端Web
- **🔧 高度可定制**: 丰富的配置选项和扩展接口

## 📖 快速开始

### 安装

```bash
# 浏览器监控
npm install wj-fe-monitor-browser

# Vue项目
npm install wj-fe-monitor-vue

# React项目  
npm install wj-fe-monitor-react

# 性能监控
npm install wj-fe-monitor-web-performance

# 微信小程序
npm install wj-fe-monitor-wx-mini-program
```

### 基础使用

#### 浏览器环境

```javascript
import { init } from 'wj-fe-monitor-browser';

// 初始化监控
init({
  dsn: 'https://your-monitor-server.com/errors/upload',
  apikey: 'your-api-key',
  maxBreadcrumbs: 20,
  silentConsole: true
});
```

#### Vue项目集成

```javascript
import Vue from 'vue';
import { MonitorVue } from 'wj-fe-monitor-vue';

Vue.use(MonitorVue);

// 在ErrorBoundary中使用
export default {
  errorCaptured(err, vm, info) {
    this.$monitor.errorBoundaryReport(err);
  }
};
```

#### React项目集成

```javascript
import { errorBoundaryReport } from 'wj-fe-monitor-react';

class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    errorBoundaryReport(error);
  }
}
```

## 🏗️ 架构设计

### 模块结构

```
wj-fe-monitor/
├── packages/
│   ├── browser/          # 浏览器环境核心监控
│   ├── core/             # 核心数据处理逻辑
│   ├── types/            # TypeScript类型定义
│   ├── utils/            # 工具函数库
│   ├── shared/           # 共享常量
│   ├── vue/              # Vue.js集成包
│   ├── react/            # React集成包
│   ├── web/              # Web环境统一入口
│   ├── web-performance/  # 性能监控
│   ├── wx-miniprogram/   # 微信小程序监控
│   └── wx-miniprogram-performance/ # 小程序性能监控
```

### 核心设计模式

#### 1. 代理模式 (Proxy Pattern)
通过重写原生API实现无侵入式监控：

```typescript
// XHR请求代理
replaceOld(XMLHttpRequest.prototype, 'send', function(originalSend) {
  return function(...args) {
    // 记录请求开始时间
    this._monitorStartTime = Date.now();
    
    // 监听请求完成
    this.addEventListener('loadend', () => {
      const duration = Date.now() - this._monitorStartTime;
      reportHttpData({
        url: this._monitorUrl,
        status: this.status,
        duration,
        method: this._monitorMethod
      });
    });
    
    return originalSend.apply(this, args);
  };
});
```

#### 2. 发布订阅模式 (Pub/Sub)
事件驱动的数据处理架构：

```typescript
// 事件订阅
subscribeEvent({
  type: EventTypes.ERROR,
  callback: (errorData) => {
    breadcrumb.push(errorData);
    transportData.send(errorData);
  }
});

// 事件触发
triggerHandlers(EventTypes.ERROR, errorEvent);
```

#### 3. 策略模式 (Strategy Pattern)
不同环境的差异化处理：

```typescript
// 数据上报策略
async send(data: ReportData) {
  if (isBrowserEnv) {
    return this.useImgUpload ? this.imgRequest(data) : this.xhrPost(data);
  }
  if (isWxMiniEnv) {
    return this.wxPost(data);
  }
}
```

## 🔧 核心模块详解

### 1. Browser Package - 浏览器监控核心

#### 功能概览
- **HTTP请求监控**: XHR和Fetch请求拦截
- **错误捕获**: JavaScript异常、资源加载失败
- **用户行为**: 点击事件、路由变化
- **控制台日志**: console方法重写

#### 核心实现

```typescript
// packages/browser/src/index.ts
export function init(options: InitOptions = {}): void {
  webInit(options);
}

function webInit(options: InitOptions): void {
  if (!('XMLHttpRequest' in _global) || options.disabled) return;
  
  initOptions(options);  // 初始化配置
  setupReplace();       // 设置API代理
}
```

#### 事件处理机制

```typescript
// packages/browser/src/handleEvents.ts
const HandleEvents = {
  // HTTP请求处理
  handleHttp(data: MonitorHttp, type: BreadCrumbTypes): void {
    const isError = data.status === 0 || data.status >= 400;
    const result = httpTransform(data);
    
    // 记录面包屑
    breadcrumb.push({
      type,
      data: result,
      level: isError ? Severity.Error : Severity.Info
    });
    
    // 错误数据上报
    if (isError) {
      transportData.send(result);
    }
  },

  // JavaScript错误处理
  handleError(errorEvent: ErrorEvent): void {
    const result = extractErrorStack(errorEvent.error, Severity.Normal);
    result.type = ErrorTypes.JAVASCRIPT_ERROR;
    
    breadcrumb.push({
      type: BreadCrumbTypes.CODE_ERROR,
      data: result,
      level: Severity.Error
    });
    
    transportData.send(result);
  }
};
```

### 2. Core Package - 数据处理中心

#### 数据流转流程
```
原始事件 → 数据转换 → 添加面包屑 → 数据验证 → 网络发送
```

#### TransportData - 数据发送管理

```typescript
// packages/core/src/transportData.ts
export class TransportData {
  private queue: Queue;
  
  async send(data: FinalReportType): Promise<void> {
    const result = await this.beforePost(data);
    if (!result) return;
    
    // 根据环境选择发送方式
    if (isBrowserEnv) {
      return this.useImgUpload ? 
        this.imgRequest(result, dsn) : 
        this.xhrPost(result, dsn);
    }
  }
  
  private async beforePost(data: FinalReportType): Promise<any> {
    // 生成错误ID，避免重复
    const errorId = createErrorId(data, this.apikey);
    if (!errorId) return false;
    
    data.errorId = errorId;
    
    // 用户自定义数据处理
    if (typeof this.beforeDataReport === 'function') {
      return await this.beforeDataReport(data);
    }
    
    return data;
  }
}
```

#### Breadcrumb - 用户行为轨迹

```typescript
// packages/core/src/breadcrumb.ts
export class Breadcrumb {
  private maxBreadcrumbs: number = 20;
  private stack: BreadcrumbData[] = [];
  
  push(data: BreadcrumbData): void {
    if (this.stack.length >= this.maxBreadcrumbs) {
      this.stack.shift(); // 超出限制，移除最早的数据
    }
    
    this.stack.push({
      ...data,
      time: getTimestamp()
    });
  }
  
  getStack(): BreadcrumbData[] {
    return this.stack;
  }
}
```

### 3. Web Performance Package - 性能监控

#### 核心性能指标

| 指标 | 全称 | 描述 | 重要性 |
|-----|-----|------|--------|
| FP | First Paint | 首次绘制 | 🔥🔥 |
| FCP | First Contentful Paint | 首次内容绘制 | 🔥🔥🔥 |
| LCP | Largest Contentful Paint | 最大内容绘制 | 🔥🔥🔥🔥 |
| FID | First Input Delay | 首次输入延迟 | 🔥🔥🔥 |
| CLS | Cumulative Layout Shift | 累积布局偏移 | 🔥🔥🔥 |

#### 性能指标采集

```typescript
// packages/web-performance/src/metrics/getLCP.ts
export const initLCP = (store: MetricsStore, report: Report, immediately = false): void => {
  const entryHandler = (entry: PerformanceEntry): void => {
    const value = entry.startTime;
    const rating = value <= 2500 ? 'good' : value <= 4000 ? 'needs-improvement' : 'poor';
    
    const metrics = {
      name: 'LCP',
      value,
      rating,
      score: rating === 'good' ? 100 : rating === 'needs-improvement' ? 50 : 0
    };
    
    store.set('LCP', metrics);
    
    if (immediately) {
      report(metrics);
    }
  };
  
  // 使用PerformanceObserver监听LCP
  observe('largest-contentful-paint', entryHandler);
};
```

## 📋 API参考文档

### 初始化配置

```typescript
interface InitOptions {
  // 基础配置
  dsn: string;                    // 数据上报地址
  apikey: string;                   // API密钥
  disabled?: boolean;               // 是否禁用监控
  debug?: boolean;                  // 调试模式
  
  // 功能开关
  silentConsole?: boolean;          // 静默控制台
  silentXhr?: boolean;              // 静默XHR监控
  silentFetch?: boolean;            // 静默Fetch监控
  silentRoute?: boolean;            // 静默路由监控
  
  // 数据配置
  maxBreadcrumbs?: number;          // 最大面包屑数量
  throttleDelayTime?: number;       // 节流延迟时间
  maxDuplicateCount?: number;         // 最大重复错误数
  
  // 过滤配置
  filterXhrUrlRegExp?: RegExp;      // XHR URL过滤正则
  includeHttpUrlTraceIdRegExp?: RegExp; // 包含TraceId的URL正则
  
  // 回调函数
  beforeDataReport?: (data: any) => Promise<any>; // 数据上报前处理
  onRouteChange?: (from: string, to: string) => void; // 路由变化回调
  
  // 微信小程序配置
  appOnLaunch?: (options: any) => void;
  appOnShow?: (options: any) => void;
  appOnHide?: () => void;
}
```

### 方法API

#### 1. 基础方法

```typescript
// 初始化监控
init(options: InitOptions): void

// 手动上报错误
log(error: Error | string, level?: Severity): void

// 手动上报自定义事件
track(eventName: string, data?: any): void
```

#### 2. 性能监控

```typescript
// WebVitals类
class WebVitals {
  constructor(config: IConfig);
  
  // 获取当前指标
  getCurrentMetrics(): IMetricsObj;
  
  // 设置自定义性能标记
  setStartMark(markName: string): void;
  setEndMark(markName: string): void;
  
  // 自定义内容绘制
  customContentfulPaint(): void;
}
```

#### 3. Vue专用API

```typescript
// Vue插件
MonitorVue.install(Vue: VueInstance): void

// 错误边界报告
errorBoundaryReport(error: Error): void
```

#### 4. React专用API

```typescript
// ErrorBoundary错误报告
errorBoundaryReport(error: Error): void
```

## 🚀 高级功能

### 1. 自定义性能指标

```javascript
import { WebVitals } from 'wj-fe-monitor-web-performance';

const vitals = new WebVitals({
  appId: 'your-app-id',
  version: '1.0.0',
  reportCallback: (metrics) => {
    console.log('性能指标:', metrics);
  }
});

// 设置自定义性能标记
vitals.setStartMark('api-call');
// ... API调用
vitals.setEndMark('api-call');
```

### 2. 错误过滤和处理

```javascript
init({
  beforeDataReport: async (data) => {
    // 过滤掉测试环境的错误
    if (window.location.hostname === 'localhost') {
      return false;
    }
    
    // 添加自定义信息
    data.userInfo = {
      userId: getCurrentUserId(),
      userName: getCurrentUserName()
    };
    
    return data;
  },
  
  // 过滤特定URL的XHR请求
  filterXhrUrlRegExp: /\/api\/health|\/api\/metrics/,
  
  // 路由变化监听
  onRouteChange: (from, to) => {
    console.log(`页面跳转: ${from} → ${to}`);
  }
});
```

### 3. TraceId集成

```javascript
init({
  enableTraceId: true,
  traceIdFieldName: 'X-Trace-Id',
  includeHttpUrlTraceIdRegExp: /\/api\/.*\/important/
});
```

## 📊 数据格式说明

### 错误数据格式

```typescript
interface ReportDataType {
  // 基础信息
  type: ErrorTypes;           // 错误类型
  message: string;           // 错误消息
  url: string;                // 发生页面URL
  name: string;               // 错误名称
  level: Severity;           // 错误级别
  time: number;              // 时间戳
  
  // 堆栈信息
  stack?: Array<{
    url: string;             // 文件URL
    func: string;            // 函数名
    line: number;           // 行号
    col: number;            // 列号
  }>;
  
  // 额外信息
  errorId?: string;          // 错误ID
  breadcrumb?: BreadcrumbData[]; // 用户行为轨迹
}
```

### 性能数据格式

```typescript
interface IMetricsObj {
  FP?: IMetric;
  FCP?: IMetric;
  LCP?: IMetric;
  FID?: IMetric;
  CLS?: IMetric;
  navigationTiming?: INavigationTiming;
  networkInfo?: INetworkInformation;
  deviceInfo?: IDeviceInformation;
}

interface IMetric {
  name: string;
  value: number;        // 指标值（毫秒）
  rating: 'good' | 'needs-improvement' | 'poor';
  score: number;        // 评分（0-100）
}
```

## 🔧 部署和配置

### 1. 服务器端部署

```bash
# 克隆项目
git clone https://github.com/your-org/wj-fe-monitor.git

# 安装依赖
pnpm install

# 构建所有包
pnpm run build

# 启动示例服务器
pnpm run demo
```

### 2. 配置示例

```javascript
// 生产环境配置
const monitorConfig = {
  dsn: 'https://monitor.your-company.com/errors/upload',
  apikey: process.env.MONITOR_API_KEY,
  maxBreadcrumbs: 50,
  throttleDelayTime: 1000,
  silentConsole: true,
  
  // 性能监控
  enablePerformance: true,
  performanceConfig: {
    immediately: false,
    logFpsCount: 10
  },
  
  // 错误过滤
  beforeDataReport: async (data) => {
    // 添加版本信息
    data.appVersion = process.env.APP_VERSION;
    data.environment = process.env.NODE_ENV;
    
    // 过滤掉已知错误
    if (data.message && data.message.includes('ResizeObserver loop limit exceeded')) {
      return false;
    }
    
    return data;
  }
};

// 初始化监控
if (process.env.NODE_ENV === 'production') {
  init(monitorConfig);
}
```

### 3. 监控服务端API

#### 错误上报接口
```http
POST /errors/upload
Content-Type: application/json

{
  "authInfo": {
    "trackerId": "user-123",
    "sdkVersion": "1.0.0",
    "sdkName": "wj-fe-monitor-browser",
    "apikey": "your-api-key"
  },
  "breadcrumb": [...],
  "data": {
    "type": "javascript_error",
    "message": "TypeError: Cannot read property 'name' of undefined",
    "url": "https://your-app.com/page",
    "stack": [...],
    "errorId": "error-unique-id"
  },
  "deviceInfo": {...},
  "record": [...]
}
```

#### 性能上报接口
```http
POST /metrics/upload
Content-Type: application/json

{
  "authInfo": {...},
  "metrics": {
    "LCP": {
      "name": "LCP",
      "value": 2500,
      "rating": "good",
      "score": 100
    },
    "FID": {
      "name": "FID",
      "value": 100,
      "rating": "needs-improvement",
      "score": 50
    }
  }
}
```

## 🧪 开发指南

### 1. 开发环境搭建

```bash
# 克隆项目
git clone https://github.com/your-org/wj-fe-monitor.git

# 安装pnpm
npm install -g pnpm

# 安装依赖
pnpm install

# 启动开发模式
pnpm run dev
```

### 2. 包结构开发

```bash
# 创建新包
pnpm create-package <package-name>

# 构建特定包
pnpm --filter <package-name> build

# 运行测试
pnpm --filter <package-name> test
```

### 3. 代码规范

```bash
# 代码检查
pnpm run wj-fe-lint-scan

# 自动修复
pnpm run wj-fe-lint-fix

# 提交前检查
pnpm run pre-commit
```

### 4. 贡献指南

#### 提交规范
- 使用[Conventional Commits](https://www.conventionalcommits.org/)
- 格式: `type(scope): description`

示例：
```bash
git commit -m "feat(browser): add custom event tracking"
git commit -m "fix(core): resolve data transmission issue"
git commit -m "docs(readme): update installation guide"
```

#### 开发流程
1. Fork项目到个人仓库
2. 创建功能分支: `git checkout -b feature/your-feature`
3. 提交代码: `git commit -m 'feat: add new feature'`
4. 推送分支: `git push origin feature/your-feature`
5. 创建Pull Request

## 📈 性能优化

### 1. 包大小优化

```javascript
// 按需引入
import { init } from 'wj-fe-monitor-browser';
// 而不是 import * as monitor from 'wj-fe-monitor-browser';

// 使用特定功能包
import { WebVitals } from 'wj-fe-monitor-web-performance';
// 而不是完整的监控包
```

### 2. 运行时性能

```javascript
// 合理配置节流时间
init({
  throttleDelayTime: 1000, // 1秒内相同错误只上报一次
  maxDuplicateCount: 2     // 相同错误最多上报2次
});

// 限制面包屑数量
init({
  maxBreadcrumbs: 20 // 避免内存溢出
});
```

### 3. 网络优化

```javascript
// 使用图片请求方式（跨域友好）
init({
  useImgUpload: true
});

// 批量上报
init({
  beforeDataReport: async (data) => {
    // 缓存多个错误一起上报
    errorCache.push(data);
    if (errorCache.length >= 5) {
      const batchData = errorCache.splice(0);
      return batchData;
    }
    return false; // 不上报
  }
});
```

## 🔍 调试和故障排查

### 1. 调试模式

```javascript
// 开启调试模式
init({
  debug: true,
  silentConsole: false
});
```

### 2. 常见问题

#### 问题1: 监控未生效
```javascript
// 检查初始化
console.log('Monitor initialized:', window.__WJ_FE_MONITOR__);

// 检查配置
console.log('Monitor config:', monitor.getConfig());
```

#### 问题2: 数据未上报
```javascript
// 检查网络请求
init({
  beforeDataReport: (data) => {
    console.log('Data to report:', data);
    return data;
  }
});
```

#### 问题3: 性能影响
```javascript
// 性能分析
init({
  throttleDelayTime: 0, // 关闭节流，查看是否影响性能
  debug: true
});
```

### 3. 日志级别

```typescript
enum Severity {
  Silent = 'silent',
  Error = 'error',
  Warn = 'warn',
  Info = 'info',
  Debug = 'debug'
}
```

## 📚 最佳实践

### 1. 环境配置

```javascript
// 环境区分配置
const getMonitorConfig = () => {
  const baseConfig = {
    apikey: process.env.MONITOR_API_KEY,
    maxBreadcrumbs: 50
  };
  
  switch (process.env.NODE_ENV) {
    case 'development':
      return {
        ...baseConfig,
        dsn: '', // 开发环境不上报
        debug: true,
        silentConsole: false
      };
      
    case 'testing':
      return {
        ...baseConfig,
        dsn: 'https://test-monitor.com/errors',
        throttleDelayTime: 0, // 测试环境不节流
        debug: true
      };
      
    case 'production':
      return {
        ...baseConfig,
        dsn: 'https://monitor.your-company.com/errors',
        throttleDelayTime: 1000,
        silentConsole: true,
        beforeDataReport: async (data) => {
          // 生产环境数据处理
          data.userInfo = await getUserInfo();
          return data;
        }
      };
      
    default:
      return baseConfig;
  }
};

init(getMonitorConfig());
```

### 2. 错误处理策略

```javascript
// 错误分类处理
init({
  beforeDataReport: async (data) => {
    // 分类处理
    switch (data.type) {
      case 'javascript_error':
        // JS错误，添加堆栈信息
        data.category = 'code_error';
        break;
        
      case 'resource_error':
        // 资源错误，添加资源信息
        data.category = 'resource_error';
        data.resourceInfo = getResourceInfo(data.url);
        break;
        
      case 'promise_error':
        // Promise错误，添加异步上下文
        data.category = 'async_error';
        data.asyncContext = getAsyncContext();
        break;
    }
    
    // 错误级别评估
    if (data.message.includes('TypeError')) {
      data.level = 'error';
    } else if (data.message.includes('Warning')) {
      data.level = 'warn';
    }
    
    return data;
  }
});
```

### 3. 性能监控集成

```javascript
// 性能指标和业务结合
import { WebVitals } from 'wj-fe-monitor-web-performance';

const vitals = new WebVitals({
  appId: 'your-app-id',
  version: '1.0.0',
  immediately: false, // 页面卸载时统一上报
  
  reportCallback: (metrics) => {
    // 性能指标分析
    if (metrics.LCP && metrics.LCP.rating === 'poor') {
      // LCP较差，触发性能优化建议
      suggestPerformanceOptimization(metrics);
    }
    
    // 性能数据与业务数据关联
    metrics.businessData = {
      pageType: getCurrentPageType(),
      userType: getCurrentUserType(),
      networkType: getNetworkType()
    };
    
    // 发送性能数据
    sendPerformanceMetrics(metrics);
  }
});

// 关键业务节点性能标记
const handleImportantAction = async () => {
  vitals.setStartMark('important-action');
  
  // 执行业务逻辑
  await performImportantAction();
  
  vitals.setEndMark('important-action');
};
```

## 📋 版本更新记录

### v2.0.0 (2024-01-15)
- 🆕 新增Web性能监控包
- 🆕 支持微信小程序性能监控
- 🔧 优化数据上报机制
- 🔧 提升错误栈解析准确性

### v1.5.0 (2023-12-01)
- 🆕 新增Vue 3支持
- 🆕 支持React Error Boundary
- 🔧 优化包大小，减少30%体积
- 🐛 修复内存泄漏问题

### v1.0.0 (2023-10-15)
- 🎉 首个稳定版本发布
- ✅ 完整的错误监控功能
- ✅ 支持Vue、React、原生JS
- ✅ 微信小程序监控支持

## 🤝 社区支持

### 获取帮助
- 📧 邮箱: support@wj-monitor.com
- 💬 微信群: 扫描项目README二维码
- 🐛 问题反馈: [GitHub Issues](https://github.com/your-org/wj-fe-monitor/issues)

### 参与贡献
- 🌟 给项目点个Star
- 🍴 Fork项目并提交PR
- 📖 完善文档和示例
- 🐛 报告Bug或提出功能建议

## 📄 许可证

MIT License - 详见 [LICENSE](../LICENSE) 文件

---

**🎯 总结**: wj-fe-monitor提供了完整的前端监控解决方案，从错误捕获到性能分析，从框架集成到环境适配，帮助开发团队构建稳定可靠的前端应用。通过模块化的架构设计，开发者可以根据项目需求灵活选择和配置监控功能，实现最佳的监控效果。