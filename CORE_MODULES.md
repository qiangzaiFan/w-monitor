# 🔧 核心模块详细文档

> 深入解析wj-fe-monitor各核心模块的实现原理和使用方法

## 📋 目录

1. [Browser Package - 浏览器监控核心](#browser-package)
2. [Core Package - 数据处理中心](#core-package)
3. [Utils Package - 工具函数库](#utils-package)
4. [Types Package - 类型定义](#types-package)
5. [Shared Package - 共享常量](#shared-package)
6. [Web Performance Package - 性能监控](#web-performance-package)
7. [Framework Integration - 框架集成](#framework-integration)

---

## 🌐 Browser Package

### 📦 模块概述

Browser Package是wj-fe-monitor的核心监控模块，负责在浏览器环境中捕获各类前端异常和用户行为。通过无侵入式的API代理机制，实现对原生API的监控和数据采集。

### 🎯 功能特性

- ✅ **HTTP请求监控**: XHR和Fetch请求的完整生命周期追踪
- ✅ **JavaScript错误捕获**: 运行时错误、语法错误、自定义错误
- ✅ **资源加载监控**: 图片、CSS、JS等静态资源加载失败
- ✅ **用户行为追踪**: 点击事件、路由变化、控制台操作
- ✅ **Promise异常**: 未捕获的Promise拒绝
- ✅ **路由变化**: Hash和History模式的路由变更

### 🔧 核心实现

#### 1. 初始化流程

```typescript
// packages/browser/src/index.ts
export function init(options: InitOptions = {}): void {
  webInit(options);
}

function webInit(options: InitOptions): void {
  // 环境检查
  if (!('XMLHttpRequest' in _global) || options.disabled) return;
  
  // 初始化核心配置
  initOptions(options);
  
  // 设置API代理
  setupReplace();
}
```

#### 2. API代理机制

```typescript
// packages/browser/src/replace.ts
export function addReplaceHandler(handler: ReplaceHandler): void {
  if (!subscribeEvent(handler)) return;
  replace(handler.type as EventTypes);
}

function replace(type: EventTypes): void {
  switch (type) {
    case EventTypes.XHR:
      xhrReplace();      // XHR代理
      break;
    case EventTypes.FETCH:
      fetchReplace();    // Fetch代理
      break;
    case EventTypes.ERROR:
      listenError();     // 错误监听
      break;
    case EventTypes.CONSOLE:
      consoleReplace();  // 控制台代理
      break;
    case EventTypes.HISTORY:
      historyReplace();  // History代理
      break;
    case EventTypes.UNHANDLEDREJECTION:
      unhandledrejectionReplace(); // Promise异常
      break;
    case EventTypes.DOM:
      domReplace();      // DOM事件代理
      break;
    case EventTypes.HASHCHANGE:
      listenHashchange(); // Hash变化监听
      break;
  }
}
```

#### 3. XHR请求代理详解

```typescript
// XHR open方法代理
replaceOld(originalXhrProto, 'open', (originalOpen: voidFun): voidFun => {
  return function (this: MonitorXMLHttpRequest, ...args: any[]): void {
    // 记录请求基本信息
    this.monitor_xhr = {
      method: variableTypeDetection.isString(args[0]) ? args[0].toUpperCase() : args[0],
      url: args[1],
      sTime: getTimestamp(),
      type: HttpTypes.XHR,
    };
    
    originalOpen.apply(this, args);
  };
});

// XHR send方法代理
replaceOld(originalXhrProto, 'send', (originalSend: voidFun): voidFun => {
  return function (this: MonitorXMLHttpRequest, ...args: any[]): void {
    const { method, url } = this.monitor_xhr;
    
    // 设置TraceId（用于链路追踪）
    setTraceId(url, (headerFieldName: string, traceId: string) => {
      this.monitor_xhr.traceId = traceId;
      this.setRequestHeader(headerFieldName, traceId);
    });
    
    // 请求发送前钩子
    options.beforeAppAjaxSend && options.beforeAppAjaxSend({ method, url }, this);
    
    // 监听请求完成
    on(this, 'loadend', function (this: MonitorXMLHttpRequest) {
      if (shouldFilterUrl(url)) return;
      
      const { responseType, response, status } = this;
      this.monitor_xhr.reqData = args[0];
      
      const eTime = getTimestamp();
      this.monitor_xhr.time = this.monitor_xhr.sTime;
      this.monitor_xhr.status = status;
      this.monitor_xhr.elapsedTime = eTime - this.monitor_xhr.sTime;
      
      // 处理响应数据
      if (['', 'json', 'text'].indexOf(responseType) !== -1) {
        this.monitor_xhr.responseText = 
          typeof response === 'object' ? JSON.stringify(response) : response;
      }
      
      // 触发事件处理
      triggerHandlers(EventTypes.XHR, this.monitor_xhr);
    });
    
    originalSend.apply(this, args);
  };
});
```

#### 4. Fetch请求代理详解

```typescript
replaceOld(_global, EventTypes.FETCH, (originalFetch: voidFun) => {
  return function (url: string, config: Partial<Request> = {}): Promise<Response> {
    const sTime = getTimestamp();
    const method = (config && config.method) || 'GET';
    
    let handlerData: MonitorHttp = {
      type: HttpTypes.FETCH,
      method,
      reqData: config && config.body,
      url,
    };
    
    // 设置TraceId
    const headers = new Headers(config.headers || {});
    setTraceId(url, (headerFieldName: string, traceId: string) => {
      handlerData.traceId = traceId;
      headers.set(headerFieldName, traceId);
    });
    
    options.beforeAppAjaxSend && options.beforeAppAjaxSend({ method, url }, headers);
    
    config = { ...config, headers };
    
    return originalFetch.apply(_global, [url, config]).then(
      (res: Response) => {
        const tempRes = res.clone();
        const eTime = getTimestamp();
        
        handlerData = {
          ...handlerData,
          elapsedTime: eTime - sTime,
          status: tempRes.status,
          time: sTime,
        };
        
        // 处理响应体
        tempRes.text().then((data) => {
          if (shouldFilterUrl(url)) return;
          handlerData.responseText = tempRes.status > HttpCodes.UNAUTHORIZED && data;
          triggerHandlers(EventTypes.FETCH, handlerData);
        });
        
        return res;
      },
      (err: Error) => {
        const eTime = getTimestamp();
        
        if (shouldFilterUrl(url)) throw err;
        
        handlerData = {
          ...handlerData,
          elapsedTime: eTime - sTime,
          status: 0,
          time: sTime,
        };
        
        triggerHandlers(EventTypes.FETCH, handlerData);
        throw err;
      }
    );
  };
});
```

### 📊 事件处理机制

#### 1. 错误事件处理

```typescript
// packages/browser/src/handleEvents.ts
const HandleEvents = {
  /**
   * 处理JavaScript运行时错误
   */
  handleError(errorEvent: ErrorEvent): void {
    const target = errorEvent.target as ResourceErrorTarget;
    
    // 区分资源加载错误和代码错误
    if (target.localName) {
      // 资源加载错误处理
      const data = resourceTransform(errorEvent.target as ResourceErrorTarget);
      breadcrumb.push({
        type: BreadCrumbTypes.RESOURCE,
        category: breadcrumb.getCategory(BreadCrumbTypes.RESOURCE),
        data,
        level: Severity.Error,
      });
      return transportData.send(data);
    }
    
    // 代码错误处理
    const { message, filename, lineno, colno, error } = errorEvent;
    let result: ReportDataType;
    
    if (error && isError(error)) {
      result = extractErrorStack(error, Severity.Normal);
    } else {
      result = this.handleNotErrorInstance(message, filename, lineno, colno);
    }
    
    result.type = ErrorTypes.JAVASCRIPT_ERROR;
    
    // 记录面包屑
    breadcrumb.push({
      type: BreadCrumbTypes.CODE_ERROR,
      category: breadcrumb.getCategory(BreadCrumbTypes.CODE_ERROR),
      data: { ...result },
      level: Severity.Error,
    });
    
    // 发送错误数据
    transportData.send(result);
  },

  /**
   * 处理Promise未捕获异常
   */
  handleUnhandleRejection(ev: PromiseRejectionEvent): void {
    let data: ReportDataType = {
      type: ErrorTypes.PROMISE_ERROR,
      message: unknownToString(ev.reason),
      url: getLocationHref(),
      name: ev.type,
      time: getTimestamp(),
      level: Severity.Low,
    };
    
    if (isError(ev.reason)) {
      data = {
        ...data,
        ...extractErrorStack(ev.reason, Severity.Low),
      };
    }
    
    breadcrumb.push({
      type: BreadCrumbTypes.UNHANDLEDREJECTION,
      category: breadcrumb.getCategory(BreadCrumbTypes.UNHANDLEDREJECTION),
      data: { ...data },
      level: Severity.Error,
    });
    
    transportData.send(data);
  },

  /**
   * 处理HTTP请求错误
   */
  handleHttp(data: MonitorHttp, type: BreadCrumbTypes): void {
    const isError = data.status === 0 || data.status === HttpCodes.BAD_REQUEST || data.status > HttpCodes.UNAUTHORIZED;
    const result = httpTransform(data);
    
    // 记录请求面包屑
    breadcrumb.push({
      type,
      category: breadcrumb.getCategory(type),
      data: { ...result },
      level: Severity.Info,
      time: data.time,
    });
    
    // 错误请求额外处理
    if (isError) {
      breadcrumb.push({
        type,
        category: breadcrumb.getCategory(BreadCrumbTypes.CODE_ERROR),
        data: { ...result },
        level: Severity.Error,
        time: data.time,
      });
      transportData.send(result);
    }
  }
};
```

#### 2. 路由变化处理

```typescript
/**
 * History API变化处理
 */
handleHistory(data: Replace.IRouter): void {
  const { from, to } = data;
  const { relative: parsedFrom } = parseUrlToObj(from);
  const { relative: parsedTo } = parseUrlToObj(to);
  
  breadcrumb.push({
    type: BreadCrumbTypes.ROUTE,
    category: breadcrumb.getCategory(BreadCrumbTypes.ROUTE),
    data: {
      from: parsedFrom ? parsedFrom : '/',
      to: parsedTo ? parsedTo : '/',
    },
    level: Severity.Info,
  });
  
  // 触发用户自定义回调
  const { onRouteChange } = options;
  if (onRouteChange) {
    onRouteChange(from, to);
  }
},

/**
 * Hash变化处理
 */
handleHashchange(data: HashChangeEvent): void {
  const { oldURL, newURL } = data;
  const { relative: from } = parseUrlToObj(oldURL);
  const { relative: to } = parseUrlToObj(newURL);
  
  breadcrumb.push({
    type: BreadCrumbTypes.ROUTE,
    category: breadcrumb.getCategory(BreadCrumbTypes.ROUTE),
    data: { from, to },
    level: Severity.Info,
  });
  
  const { onRouteChange } = options;
  if (onRouteChange) {
    onRouteChange(from, to);
  }
}
```

#### 3. 用户交互追踪

```typescript
/**
 * DOM点击事件处理
 */
function domReplace(): void {
  if (!('document' in _global)) return;
  
  // 使用节流避免频繁触发
  const clickThrottle = throttle(triggerHandlers, options.throttleDelayTime);
  
  on(
    _global.document,
    'click',
    function (this: Element) {
      clickThrottle(EventTypes.DOM, {
        category: 'click',
        data: this, // 点击的DOM元素
      });
    },
    true // 使用捕获阶段
  );
}

// 点击事件处理
callback: (data) => {
  const htmlString = htmlElementAsString(data.data.activeElement as HTMLElement);
  if (htmlString) {
    breadcrumb.push({
      type: BreadCrumbTypes.CLICK,
      category: breadcrumb.getCategory(BreadCrumbTypes.CLICK),
      data: htmlString, // HTML字符串表示
      level: Severity.Info,
    });
  }
}
```

### 🛠️ 工具方法

#### 1. HTML元素序列化

```typescript
/**
 * 将DOM元素转换为可读的字符串表示
 */
export function htmlElementAsString(element: HTMLElement): string {
  const tagName = element.tagName.toLowerCase();
  
  if (element.id) {
    return `<${tagName} id="${element.id}">`;
  }
  
  if (element.className) {
    return `<${tagName} class="${element.className}">`;
  }
  
  const innerText = element.textContent;
  if (innerText) {
    return `<${tagName}>${innerText.substring(0, 50)}</${tagName}>`;
  }
  
  return `<${tagName}>`;
}
```

#### 2. URL解析

```typescript
/**
 * 解析URL获取相对路径
 */
export function parseUrlToObj(url: string): {
  relative?: string;
  absolute?: string;
} {
  if (!url) {
    return {};
  }
  
  // 处理hash URL
  const hashIndex = url.indexOf('#');
  let hash = '';
  if (hashIndex !== -1) {
    hash = url.substring(hashIndex);
    url = url.substring(0, hashIndex);
  }
  
  // 处理查询参数
  const queryIndex = url.indexOf('?');
  let query = '';
  if (queryIndex !== -1) {
    query = url.substring(queryIndex);
    url = url.substring(0, queryIndex);
  }
  
  // 获取相对路径
  const relative = url.replace(/https?:\/\/[^\/]+/, '') || '/';
  
  return {
    relative,
    absolute: url,
  };
}
```

---

## ⚙️ Core Package

### 📦 模块概述

Core Package是wj-fe-monitor的数据处理中心，负责数据的转换、验证、缓存和发送。采用发布订阅模式，实现模块间的松耦合通信。

### 🎯 核心功能

- ✅ **数据转换**: 原始数据标准化处理
- ✅ **面包屑管理**: 用户行为轨迹记录
- ✅ **数据验证**: 数据完整性和有效性校验
- ✅ **队列管理**: 异步数据缓存和发送
- ✅ **错误去重**: 避免重复错误数据上报
- ✅ **配置管理**: 统一的配置中心

### 🔧 核心组件

#### 1. TransportData - 数据传输管理

```typescript
// packages/core/src/transportData.ts
export class TransportData {
  queue: Queue;
  beforeDataReport: unknown = null;
  backTrackerId: unknown = null;
  configReportXhr: unknown = null;
  configReportUrl: unknown = null;
  configReportWxRequest: unknown = null;
  useImgUpload = false;
  apikey = '';
  trackKey = '';
  errorDsn = '';
  trackDsn = '';
  
  constructor() {
    this.queue = new Queue();
  }
  
  /**
   * 核心发送方法
   */
  async send(data: FinalReportType) {
    let dsn = '';
    
    // 区分错误数据和埋点数据
    if (isReportDataType(data)) {
      dsn = this.errorDsn;
      if (isEmpty(dsn)) {
        logger.error('dsn为空，没有传入监控错误上报的dsn地址，请在init中传入');
        return;
      }
    } else {
      dsn = this.trackDsn;
      if (isEmpty(dsn)) {
        logger.error('trackDsn为空，没有传入埋点上报的dsn地址，请在init中传入');
        return;
      }
    }
    
    // 数据预处理
    const result = await this.beforePost(data);
    if (!result) return;
    
    // URL自定义处理
    if (typeof this.configReportUrl === 'function') {
      dsn = this.configReportUrl(result, dsn);
      if (!dsn) return;
    }
    
    // 根据环境选择发送方式
    if (isBrowserEnv) {
      return this.useImgUpload ? this.imgRequest(result, dsn) : this.xhrPost(result, dsn);
    }
    if (isWxMiniEnv) {
      return this.wxPost(result, dsn);
    }
  }
  
  /**
   * 数据预处理
   */
  async beforePost(data: FinalReportType) {
    // 错误数据生成唯一ID
    if (isReportDataType(data)) {
      const errorId = createErrorId(data, this.apikey);
      if (!errorId) return false; // 重复错误
      data.errorId = errorId;
    }
    
    // 构建传输数据格式
    let transportData = this.getTransportData(data);
    
    // 用户自定义处理
    if (typeof this.beforeDataReport === 'function') {
      transportData = await this.beforeDataReport(transportData);
      if (!transportData) return false;
    }
    
    return transportData;
  }
  
  /**
   * 构建传输数据格式
   */
  getTransportData(data: FinalReportType): TransportDataType {
    return {
      authInfo: this.getAuthInfo(),      // 认证信息
      breadcrumb: breadcrumb.getStack(), // 面包屑数据
      data,                              // 核心数据
      record: this.getRecord(),          // 录屏数据
      deviceInfo: this.getDeviceInfo(),  // 设备信息
    };
  }
}
```

#### 2. Breadcrumb - 面包屑管理

```typescript
// packages/core/src/breadcrumb.ts
export class Breadcrumb {
  private maxBreadcrumbs: number = 20;
  private stack: BreadcrumbData[] = [];
  
  /**
   * 添加面包屑
   */
  push(data: BreadcrumbData): void {
    // 超出限制时移除最早的数据
    if (this.stack.length >= this.maxBreadcrumbs) {
      this.stack.shift();
    }
    
    this.stack.push({
      ...data,
      time: getTimestamp()
    });
  }
  
  /**
   * 获取面包屑栈
   */
  getStack(): BreadcrumbData[] {
    return this.stack;
  }
  
  /**
   * 获取分类
   */
  getCategory(type: BreadCrumbTypes): string {
    switch (type) {
      case BreadCrumbTypes.XHR:
      case BreadCrumbTypes.FETCH:
        return 'http';
      case BreadCrumbTypes.CLICK:
        return 'user';
      case BreadCrumbTypes.ROUTE:
        return 'route';
      case BreadCrumbTypes.CONSOLE:
        return 'debug';
      default:
        return 'custom';
    }
  }
  
  /**
   * 清空面包屑
   */
  clear(): void {
    this.stack = [];
  }
}
```

#### 3. Options - 配置管理

```typescript
// packages/core/src/options.ts
export class Options {
  // 浏览器配置
  beforeAppAjaxSend: Function = () => {};
  enableTraceId: Boolean;
  filterXhrUrlRegExp: RegExp;
  includeHttpUrlTraceIdRegExp: RegExp;
  traceIdFieldName = 'Trace-Id';
  throttleDelayTime = 0;
  maxDuplicateCount = 2;
  onRouteChange?: Function;
  
  // 微信小程序配置
  appOnLaunch: Function = () => {};
  appOnShow: Function = () => {};
  appOnHide: Function = () => {};
  pageOnUnload: Function = () => {};
  pageOnShow: Function = () => {};
  pageOnHide: Function = () => {};
  onPageNotFound: Function = () => {};
  onShareAppMessage: Function = () => {};
  onShareTimeline: Function = () => {};
  onTabItemTap: Function = () => {};
  wxNavigateToMiniProgram: Function;
  triggerWxEvent: Function = () => {};
  
  /**
   * 绑定配置
   */
  bindOptions(options: InitOptions = {}): void {
    const {
      beforeAppAjaxSend,
      enableTraceId,
      filterXhrUrlRegExp,
      traceIdFieldName,
      throttleDelayTime,
      includeHttpUrlTraceIdRegExp,
      maxDuplicateCount,
      onRouteChange,
      // ... 其他配置
    } = options;
    
    // 验证并设置配置
    validateOption(beforeAppAjaxSend, 'beforeAppAjaxSend', 'function') &&
      (this.beforeAppAjaxSend = beforeAppAjaxSend);
      
    validateOption(enableTraceId, 'enableTraceId', 'boolean') &&
      (this.enableTraceId = enableTraceId);
      
    validateOption(throttleDelayTime, 'throttleDelayTime', 'number') &&
      (this.throttleDelayTime = throttleDelayTime);
      
    validateOption(maxDuplicateCount, 'maxDuplicateCount', 'number') &&
      (this.maxDuplicateCount = maxDuplicateCount);
      
    toStringValidateOption(filterXhrUrlRegExp, 'filterXhrUrlRegExp', '[object RegExp]') &&
      (this.filterXhrUrlRegExp = filterXhrUrlRegExp);
      
    validateOption(onRouteChange, 'onRouteChange', 'function') &&
      (this.onRouteChange = onRouteChange);
  }
}
```

#### 4. Subscribe - 事件订阅系统

```typescript
// packages/core/src/subscribe.ts
const handlers: { [key in EventTypes]?: ReplaceCallback[] } = {};

/**
 * 订阅事件
 */
export function subscribeEvent(handler: ReplaceHandler): boolean {
  if (!handler || getFlag(handler.type)) return false;
  
  setFlag(handler.type, true);
  handlers[handler.type] = handlers[handler.type] || [];
  handlers[handler.type].push(handler.callback);
  
  return true;
}

/**
 * 触发事件
 */
export function triggerHandlers(type: EventTypes | WxEvents, data: any): void {
  if (!type || !handlers[type]) return;
  
  handlers[type].forEach((callback) => {
    nativeTryCatch(
      () => {
        callback(data);
      },
      (e: Error) => {
        logger.error(
          `重写事件triggerHandlers的回调函数发生错误\nType:${type}\nName: ${getFunctionName(
            callback,
          )}\nError: ${e}`,
        );
      },
    );
  });
}
```

#### 5. ErrorId - 错误去重机制

```typescript
// packages/core/src/errorId.ts
/**
 * 生成错误唯一ID
 */
export function createErrorId(data: ReportDataType, apikey: string): string | boolean {
  let id: string;
  
  // 基于错误信息生成ID
  if (data.type === ErrorTypes.JAVASCRIPT_ERROR) {
    id = `${data.type}-${data.message}-${apikey}`;
    if (data.stack && data.stack.length) {
      id += `-${JSON.stringify(data.stack[0])}`;
    }
  } else if (data.type === ErrorTypes.PROMISE_ERROR) {
    id = `${data.type}-${data.message}-${apikey}`;
  } else {
    id = `${data.type}-${data.message}-${data.url}-${apikey}`;
  }
  
  const errorId = hashCode(id).toString();
  
  // 检查是否重复
  if (_support.errorMap.has(errorId)) {
    const count = _support.errorMap.get(errorId);
    if (count >= options.maxDuplicateCount) {
      return false; // 超过重复限制，不再上报
    }
    _support.errorMap.set(errorId, count + 1);
  } else {
    _support.errorMap.set(errorId, 1);
  }
  
  return errorId;
}
```

---

## 🛠️ Utils Package

### 📦 模块概述

Utils Package提供了wj-fe-monitor所需的各种工具函数，包括类型判断、错误处理、队列管理、性能优化等功能。这些工具函数被其他模块广泛使用，是整个SDK的基础支撑。

### 🎯 功能分类

### 1. 类型判断工具

```typescript
// packages/utils/src/is.ts
/**
 * 类型判断工具集合
 */
export const variableTypeDetection = {
  isString: (obj: any): obj is string => typeof obj === 'string',
  isNumber: (obj: any): obj is number => typeof obj === 'number',
  isBoolean: (obj: any): obj is boolean => typeof obj === 'boolean',
  isFunction: (obj: any): obj is Function => typeof obj === 'function',
  isNull: (obj: any): obj is null => obj === null,
  isUndefined: (obj: any): obj is undefined => obj === undefined,
  isObject: (obj: any): obj is Record<string, any> => typeof obj === 'object' && obj !== null,
  isArray: (obj: any): obj is any[] => Array.isArray(obj),
  isDate: (obj: any): obj is Date => obj instanceof Date,
  isError: (obj: any): obj is Error => obj instanceof Error,
  isSymbol: (obj: any): obj is symbol => typeof obj === 'symbol',
};

/**
 * 判断是否为错误对象
 */
export function isError(error: any): boolean {
  switch (Object.prototype.toString.call(error)) {
    case '[object Error]':
    case '[object Exception]':
    case '[object DOMException]':
      return true;
    default:
      return error instanceof Error;
  }
}

/**
 * 判断是否为HTTP错误状态码
 */
export function isHttpFail(code: number): boolean {
  return code === 0 || code === HttpCodes.BAD_REQUEST || code >= HttpCodes.UNAUTHORIZED;
}
```

### 2. 错误处理工具

```typescript
// packages/utils/src/exception.ts
/**
 * 提取错误堆栈信息
 */
export function extractErrorStack(error: Error, level: Severity): ReportDataType {
  const { name, message, stack } = error;
  
  const result: ReportDataType = {
    type: ErrorTypes.JAVASCRIPT_ERROR,
    name,
    message,
    url: getLocationHref(),
    level,
    time: getTimestamp(),
    stack: []
  };
  
  if (stack) {
    const stackFrames = parseStackFrames(stack);
    result.stack = stackFrames;
  }
  
  return result;
}

/**
 * 解析错误堆栈字符串
 */
function parseStackFrames(stack: string): any[] {
  const frames = [];
  const lines = stack.split('\n');
  
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i].trim();
    
    // 跳过空行和错误消息行
    if (!line || i === 0) continue;
    
    const frame = parseStackFrame(line);
    if (frame) {
      frames.push(frame);
    }
  }
  
  return frames;
}

/**
 * 解析单个堆栈帧
 */
function parseStackFrame(line: string): any {
  // Chrome格式: at functionName (url:line:col)
  const chromeMatch = line.match(/at\s+(.*?)\s+\((.*?):(\d+):(\d+)\)/);
  if (chromeMatch) {
    return {
      func: chromeMatch[1] || 'anonymous',
      url: chromeMatch[2],
      line: parseInt(chromeMatch[3], 10),
      col: parseInt(chromeMatch[4], 10)
    };
  }
  
  // Firefox格式: functionName@url:line:col
  const firefoxMatch = line.match(/(.*?)@(.*?):(\d+):(\d+)/);
  if (firefoxMatch) {
    return {
      func: firefoxMatch[1] || 'anonymous',
      url: firefoxMatch[2],
      line: parseInt(firefoxMatch[3], 10),
      col: parseInt(firefoxMatch[4], 10)
    };
  }
  
  return null;
}
```

### 3. 队列管理工具

```typescript
// packages/utils/src/queue.ts
/**
 * 异步队列管理
 */
export class Queue {
  private queue: Array<() => void> = [];
  private isFlushPending = false;
  
  /**
   * 添加函数到队列
   */
  addFn(fn: () => void): void {
    this.queue.push(fn);
    
    if (!this.isFlushPending) {
      this.isFlushPending = true;
      
      // 使用Promise确保异步执行
      Promise.resolve().then(() => this.flushQueue());
    }
  }
  
  /**
   * 执行队列中的所有函数
   */
  private flushQueue(): void {
    this.isFlushPending = false;
    
    const copies = this.queue.slice(0);
    this.queue.length = 0;
    
    for (let i = 0; i < copies.length; i++) {
      try {
        copies[i]();
      } catch (error) {
        logger.error('队列执行错误:', error);
      }
    }
  }
  
  /**
   * 清空队列
   */
  clear(): void {
    this.queue.length = 0;
    this.isFlushPending = false;
  }
  
  /**
   * 获取队列长度
   */
  getLength(): number {
    return this.queue.length;
  }
}
```

### 4. 浏览器环境工具

```typescript
// packages/utils/src/browser.ts
/**
 * 获取当前页面URL
 */
export function getLocationHref(): string {
  if (typeof document === 'undefined' || typeof document.location === 'undefined') {
    return '';
  }
  return document.location.href;
}

/**
 * 获取时间戳
 */
export function getTimestamp(): number {
  return Date.now();
}

/**
 * 生成UUID
 */
export function generateUUID(): string {
  let d = new Date().getTime();
  const uuid = 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function (c) {
    const r = (d + Math.random() * 16) % 16 | 0;
    d = Math.floor(d / 16);
    return (c === 'x' ? r : (r & 0x3) | 0x8).toString(16);
  });
  return uuid;
}

/**
 * 节流函数
 */
export function throttle<T extends (...args: any[]) => any>(
  func: T,
  wait: number,
  options?: { leading?: boolean; trailing?: boolean }
): T {
  let timeout: ReturnType<typeof setTimeout> | null = null;
  let previous = 0;
  
  return function (this: any, ...args: Parameters<T>) {
    const now = Date.now();
    
    if (!previous && options?.leading === false) {
      previous = now;
    }
    
    const remaining = wait - (now - previous);
    
    if (remaining <= 0 || remaining > wait) {
      if (timeout) {
        clearTimeout(timeout);
        timeout = null;
      }
      
      previous = now;
      func.apply(this, args);
    } else if (!timeout && options?.trailing !== false) {
      timeout = setTimeout(() => {
        previous = options?.leading === false ? 0 : Date.now();
        timeout = null;
        func.apply(this, args);
      }, remaining);
    }
  } as T;
}

/**
 * 防抖函数
 */
export function debounce<T extends (...args: any[]) => any>(
  func: T,
  wait: number,
  immediate?: boolean
): T {
  let timeout: ReturnType<typeof setTimeout> | null = null;
  
  return function (this: any, ...args: Parameters<T>) {
    const later = () => {
      timeout = null;
      if (!immediate) func.apply(this, args);
    };
    
    const callNow = immediate && !timeout;
    
    if (timeout) clearTimeout(timeout);
    timeout = setTimeout(later, wait);
    
    if (callNow) func.apply(this, args);
  } as T;
}
```

### 5. 全局变量管理

```typescript
// packages/utils/src/global.ts
/**
 * 全局变量管理
 */
export const _global = getGlobal();

/**
 * 获取全局对象
 */
function getGlobal(): any {
  if (typeof window !== 'undefined') {
    return window;
  }
  if (typeof global !== 'undefined') {
    return global;
  }
  if (typeof self !== 'undefined') {
    return self;
  }
  return {};
}

/**
 * 全局支持对象
 */
export const _support = getGlobalSupport();

function getGlobalSupport(): any {
  const global = getGlobal();
  
  if (!global.__WJ_FE_MONITOR__) {
    global.__WJ_FE_MONITOR__ = {
      // 全局配置
      options: undefined,
      
      // 数据传输实例
      transportData: undefined,
      
      // 面包屑实例
      breadcrumb: undefined,
      
      // 错误去重映射
      errorMap: new Map(),
      
      // 设备信息
      deviceInfo: undefined,
      
      // 录屏数据
      record: [],
      
      // 全局标志
      flag: {}
    };
  }
  
  return global.__WJ_FE_MONITOR__;
}

/**
 * 设置全局标志
 */
export function setFlag(key: string, value: boolean): void {
  _support.flag[key] = value;
}

/**
   * 获取全局标志
   */
export function getFlag(key: string): boolean {
  return _support.flag[key] || false;
}
```

### 6. 配置验证工具

```typescript
// packages/utils/src/helpers.ts
/**
 * 配置项验证
 */
export function validateOption(target: any, targetName: string, expectType: string): boolean {
  if (target === undefined || target === null) return false;
  
  const actualType = Object.prototype.toString.call(target).slice(8, -1).toLowerCase();
  
  if (actualType === expectType) {
    return true;
  }
  
  logger.error(`${targetName}期望${expectType}类型，实际值为${actualType}类型`);
  return false;
}

/**
 * 字符串验证（处理正则表达式）
 */
export function toStringValidateOption(target: any, targetName: string, expectType: string): boolean {
  if (target === undefined || target === null) return false;
  
  const actualType = Object.prototype.toString.call(target);
  
  if (actualType === expectType) {
    return true;
  }
  
  logger.error(`${targetName}期望${expectType}类型，实际值为${actualType}类型`);
  return false;
}

/**
 * 静默执行函数
 */
export function silentConsoleScope(callback: () => void): void {
  const originalSilent = _support.options?.silentConsole;
  _support.options.silentConsole = true;
  
  try {
    callback();
  } finally {
    _support.options.silentConsole = originalSilent;
  }
}

/**
 * 安全的try-catch执行
 */
export function nativeTryCatch<T>(fn: () => T, errorFn?: (error: Error) => void): T | null {
  try {
    return fn();
  } catch (error) {
    if (errorFn) {
      errorFn(error as Error);
    }
    return null;
  }
}
```

---

## 📋 Types Package

### 📦 模块概述

Types Package定义了wj-fe-monitor中使用的所有TypeScript类型和接口，为整个项目提供类型安全保障。通过统一的类型定义，确保各模块之间的数据格式一致性。

### 🎯 类型分类

#### 1. 基础类型定义

```typescript
// packages/types/src/common.ts
/**
 * 错误级别枚举
 */
export enum Severity {
  Silent = 'silent',
  Error = 'error',
  Warn = 'warn',
  Info = 'info',
  Debug = 'debug',
}

/**
 * HTTP方法枚举
 */
export enum EMethods {
  Get = 'GET',
  Post = 'POST',
  Put = 'PUT',
  Delete = 'DELETE',
}

/**
 * HTTP状态码
 */
export enum HttpCodes {
  BAD_REQUEST = 400,
  UNAUTHORIZED = 401,
  FORBIDDEN = 403,
  NOT_FOUND = 404,
  INTERNAL_SERVER_ERROR = 500,
  BAD_GATEWAY = 502,
  SERVICE_UNAVAILABLE = 503,
}

/**
 * 设备信息接口
 */
export interface DeviceInfo {
  // 浏览器信息
  userAgent?: string;
  // 屏幕信息
  screen?: {
    width: number;
    height: number;
    colorDepth: number;
    pixelDepth: number;
  };
  // 语言信息
  language?: string;
  // 平台信息
  platform?: string;
  // 网络信息
  connection?: {
    effectiveType: string;
    downlink: number;
    rtt: number;
  };
}
```

#### 2. 错误相关类型

```typescript
// packages/types/src/track.ts
/**
 * 错误类型枚举
 */
export enum ErrorTypes {
  JAVASCRIPT_ERROR = 'javascript_error',
  RESOURCE_ERROR = 'resource_error',
  PROMISE_ERROR = 'promise_error',
  HTTP_ERROR = 'http_error',
  VUE_ERROR = 'vue_error',
  REACT_ERROR = 'react_error',
  CUSTOM_ERROR = 'custom_error',
}

/**
 * 错误数据接口
 */
export interface ReportDataType {
  // 错误类型
  type: ErrorTypes;
  // 错误消息
  message: string;
  // 错误名称
  name: string;
  // 错误级别
  level: Severity;
  // 时间戳
  time: number;
  // 页面URL
  url: string;
  // 堆栈信息
  stack?: Array<{
    url: string;
    func: string;
    args: string;
    line: number;
    col: number;
  }>;
  // 错误ID（用于去重）
  errorId?: string;
  // 自定义数据
  customData?: any;
}

/**
 * 资源错误目标
 */
export interface ResourceErrorTarget {
  src?: string;
  tagName?: string;
  id?: string;
  className?: string;
  name?: string;
  localName?: string;
  // 其他属性
  [key: string]: any;
}
```

#### 3. HTTP监控类型

```typescript
// packages/types/src/transportData.ts
/**
 * HTTP请求类型
 */
export enum HttpTypes {
  XHR = 'xhr',
  FETCH = 'fetch',
}

/**
 * HTTP监控数据
 */
export interface MonitorHttp {
  // 请求类型
  type: HttpTypes;
  // 请求方法
  method: string;
  // 请求URL
  url: string;
  // 请求数据
  reqData?: any;
  // 响应数据
  responseText?: any;
  // 响应状态
  status: number;
  // 请求时间
  time: number;
  // 耗时
  elapsedTime: number;
  // TraceId
  traceId?: string;
}

/**
 * 增强XMLHttpRequest
 */
export interface MonitorXMLHttpRequest extends XMLHttpRequest {
  monitor_xhr: {
    method: string;
    url: string;
    sTime: number;
    type: HttpTypes;
    status?: number;
    elapsedTime?: number;
    responseText?: string;
    reqData?: any;
    traceId?: string;
  };
}
```

#### 4. 面包屑类型

```typescript
// packages/types/src/breadcrumb.ts
/**
 * 面包屑类型枚举
 */
export enum BreadCrumbTypes {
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
  REACT = 'react',
}

/**
 * 面包屑数据接口
 */
export interface BreadcrumbData {
  // 面包屑类型
  type: BreadCrumbTypes;
  // 分类
  category: string;
  // 数据
  data: any;
  // 级别
  level: Severity;
  // 时间戳
  time: number;
}
```

#### 5. 配置类型

```typescript
// packages/types/src/options.ts
/**
 * 初始化配置接口
 */
export interface InitOptions {
  // 基础配置
  dsn?: string;                    // 错误上报地址
  trackDsn?: string;               // 埋点上报地址
  apikey?: string;                 // API密钥
  trackKey?: string;               // 埋点密钥
  disabled?: boolean;                // 是否禁用
  debug?: boolean;                 // 调试模式
  
  // 功能开关
  silentConsole?: boolean;           // 静默控制台
  silentXhr?: boolean;               // 静默XHR
  silentFetch?: boolean;             // 静默Fetch
  silentRoute?: boolean;             // 静默路由
  
  // 数据配置
  maxBreadcrumbs?: number;           // 最大面包屑数量
  throttleDelayTime?: number;        // 节流延迟
  maxDuplicateCount?: number;        // 最大重复数
  
  // 过滤配置
  filterXhrUrlRegExp?: RegExp;       // XHR过滤正则
  includeHttpUrlTraceIdRegExp?: RegExp; // TraceId正则
  
  // 回调函数
  beforeDataReport?: (data: any) => Promise<any>;
  beforeAppAjaxSend?: (config: any, xhr: any) => void;
  configReportXhr?: (xhr: XMLHttpRequest, data: any) => void;
  configReportUrl?: (data: any, dsn: string) => string;
  backTrackerId?: () => string | number;
  onRouteChange?: (from: string, to: string) => void;
  
  // 微信小程序配置
  appOnLaunch?: (options: any) => void;
  appOnShow?: (options: any) => void;
  appOnHide?: () => void;
  pageOnUnload?: () => void;
  pageOnShow?: () => void;
  pageOnHide?: () => void;
  onPageNotFound?: (options: any) => void;
  onShareAppMessage?: (options: any) => void;
  onShareTimeline?: (options: any) => void;
  onTabItemTap?: (options: any) => void;
  wxNavigateToMiniProgram?: (options: any) => any;
  triggerWxEvent?: (event: any, data: any) => void;
  
  // 上报配置
  useImgUpload?: boolean;            // 使用图片上报
  configReportWxRequest?: (data: any) => any;
}
```

#### 6. 传输数据类型

```typescript
/**
 * 认证信息
 */
export interface AuthInfo {
  trackerId: string;          // 追踪ID
  sdkVersion: string;         // SDK版本
  sdkName: string;          // SDK名称
  apikey?: string;           // API密钥
  trackKey?: string;         // 埋点密钥
}

/**
 * 传输数据格式
 */
export interface TransportDataType {
  authInfo: AuthInfo;                    // 认证信息
  breadcrumb: BreadcrumbData[];          // 面包屑数据
  data: any;                             // 核心数据
  record: any[];                         // 录屏数据
  deviceInfo: DeviceInfo;                // 设备信息
}

/**
 * 最终上报数据类型
 */
export type FinalReportType = ReportDataType | any;
```

---

## 🚀 Web Performance Package

### 📦 模块概述

Web Performance Package专门用于监控Web应用的性能指标，实现了Google提出的Core Web Vitals标准，包括FP、FCP、LCP、FID、CLS等关键性能指标。

### 🎯 监控指标

| 指标 | 全称 | 描述 | 优秀值 | 需改进值 | 差值 |
|-----|-----|------|--------|----------|------|
| FP | First Paint | 首次绘制 | ≤1s | ≤3s | >3s |
| FCP | First Contentful Paint | 首次内容绘制 | ≤1s | ≤3s | >3s |
| LCP | Largest Contentful Paint | 最大内容绘制 | ≤2.5s | ≤4s | >4s |
| FID | First Input Delay | 首次输入延迟 | ≤100ms | ≤300ms | >300ms |
| CLS | Cumulative Layout Shift | 累积布局偏移 | ≤0.1 | ≤0.25 | >0.25 |
| TTI | Time to Interactive | 可交互时间 | ≤3.8s | ≤7.3s | >7.3s |

### 🔧 核心实现

#### 1. 主类结构

```typescript
// packages/web-performance/src/index.ts
export class WebVitals implements IWebVitals {
  private immediately: boolean;
  private metricsStore: MetricsStore;
  private reporter: ReturnType<typeof createReporter>;
  
  constructor(config: IConfig) {
    const {
      appId,
      version,
      reportCallback,
      immediately = false,
      isCustomEvent = false,
      logFpsCount = 5,
      apiConfig = {},
      hashHistory = true,
      excludeRemotePath = [],
      maxWaitCCPDuration = 30 * 1000,
      scoreConfig = {},
    } = config;
    
    this.immediately = immediately;
    
    // 生成会话ID
    const sessionId = generateUniqueID();
    window.__monitor_sessionId__ = sessionId;
    
    // 创建报告器
    reporter = createReporter(sessionId, appId, version, reportCallback);
    
    // 创建指标存储
    metricsStore = new MetricsStore();
    
    // 初始化各性能指标监控
    this.initMetrics();
  }
  
  private initMetrics(): void {
    // 基础信息监控
    initPageInfo(metricsStore, reporter, this.immediately);
    initNetworkInfo(metricsStore, reporter, this.immediately);
    initDeviceInfo(metricsStore, reporter, this.immediately);
    
    // 核心Web指标
    initCLS(metricsStore, reporter, this.immediately, scoreConfig);
    initLCP(metricsStore, reporter, this.immediately, scoreConfig);
    
    // 自定义内容绘制指标
    this.initCustomMetrics();
    
    // 性能指标
    this.initPerformanceMetrics();
  }
}
```

#### 2. LCP (Largest Contentful Paint) 监控

```typescript
// packages/web-performance/src/metrics/getLCP.ts
export const initLCP = (
  store: MetricsStore,
  report: Report,
  immediately = false,
  scoreConfig = {}
): void => {
  
  const entryHandler = (entry: PerformanceEntry): void => {
    const value = entry.startTime;
    
    // 计算评分
    const rating = value <= 2500 ? 'good' : value <= 4000 ? 'needs-improvement' : 'poor';
    const score = rating === 'good' ? 100 : rating === 'needs-improvement' ? 50 : 0;
    
    const metrics: IMetric = {
      name: 'LCP',
      value,
      rating,
      score,
      // 额外信息
      entries: [entry],
      navigationType: getNavigationType(),
    };
    
    // 存储指标
    store.set('LCP', metrics);
    
    // 立即上报或等待统一上报
    if (immediately) {
      report(metrics);
    }
  };
  
  // 使用PerformanceObserver监听LCP
  observe('largest-contentful-paint', entryHandler);
};

/**
 * PerformanceObserver监听封装
 */
function observe(type: string, callback: PerformanceEntryHandler): void {
  try {
    if (PerformanceObserver) {
      const observer = new PerformanceObserver((list) => {
        const entries = list.getEntries();
        entries.forEach(callback);
      });
      
      observer.observe({ type, buffered: true });
      
      // 清理函数
      addCleanup(() => observer.disconnect());
    }
  } catch (error) {
    logger.error(`监听${type}失败:`, error);
  }
}
```

#### 3. CLS (Cumulative Layout Shift) 监控

```typescript
// packages/web-performance/src/metrics/getCLS.ts
export const initCLS = (
  store: MetricsStore,
  report: Report,
  immediately = false,
  scoreConfig = {}
): void => {
  let clsValue = 0;
  let clsEntries: PerformanceEntry[] = [];
  let sessionValue = 0;
  let sessionEntries: PerformanceEntry[] = [];
  
  const entryHandler = (entry: PerformanceEntry): void => {
    // 只计算不预期的布局偏移
    if (!entry.hadRecentInput) {
      const firstSessionEntry = sessionEntries[0];
      const lastSessionEntry = sessionEntries[sessionEntries.length - 1];
      
      // 如果当前条目与上一个条目间隔超过1秒，或者会话值超过当前CLS值的5%，
      // 则开始新的会话
      if (sessionValue &&
          entry.startTime - lastSessionEntry.startTime > 1000 ||
          entry.startTime - firstSessionEntry.startTime > 5000) {
        sessionValue = 0;
        sessionEntries = [];
      }
      
      // 累加当前会话值
      sessionValue += entry.value;
      sessionEntries.push(entry);
      
      // 如果当前会话值大于CLS值，则更新CLS值
      if (sessionValue > clsValue) {
        clsValue = sessionValue;
        clsEntries = [...sessionEntries];
        
        // 计算评分
        const rating = clsValue <= 0.1 ? 'good' : clsValue <= 0.25 ? 'needs-improvement' : 'poor';
        const score = rating === 'good' ? 100 : rating === 'needs-improvement' ? 50 : 0;
        
        const metrics: IMetric = {
          name: 'CLS',
          value: clsValue,
          rating,
          score,
          entries: clsEntries,
          navigationType: getNavigationType(),
        };
        
        store.set('CLS', metrics);
        
        if (immediately) {
          report(metrics);
        }
      }
    }
  };
  
  observe('layout-shift', entryHandler);
};
```

#### 4. FID (First Input Delay) 监控

```typescript
// packages/web-performance/src/metrics/getFID.ts
export const initFID = (
  store: MetricsStore,
  report: Report,
  immediately = false,
  scoreConfig = {}
): void => {
  const entryHandler = (entry: PerformanceEntry): void => {
    const value = entry.processingStart - entry.startTime;
    
    // 只报告第一个输入延迟
    const rating = value <= 100 ? 'good' : value <= 300 ? 'needs-improvement' : 'poor';
    const score = rating === 'good' ? 100 : rating === 'needs-improvement' ? 50 : 0;
    
    const metrics: IMetric = {
      name: 'FID',
      value,
      rating,
      score,
      entries: [entry],
      navigationType: getNavigationType(),
    };
    
    store.set('FID', metrics);
    
    if (immediately) {
      report(metrics);
    }
    
    // FID只需要监听一次
    disconnect();
  };
  
  observe('first-input', entryHandler);
};
```

#### 5. 自定义性能标记

```typescript
/**
 * 设置自定义性能标记
 */
setStartMark(markName: string): void {
  setMark(`${markName}_start`);
}

setEndMark(markName: string): void {
  setMark(`${markName}_end`);
  
  if (hasMark(`${markName}_start`)) {
    // 计算持续时间
    const value = measure(`${markName}Metrics`, markName);
    this.clearMark(markName);
    
    const metrics = {
      name: `${markName}Metrics`,
      value,
      rating: 'custom',
      score: 100,
    };
    
    metricsStore.set(`${markName}Metrics`, metrics);
    
    if (this.immediately) {
      reporter(metrics);
    }
  }
}
```

---

## 🔗 Framework Integration

### 📦 Vue集成包

#### 1. 插件实现

```typescript
// packages/vue/src/index.ts
const MonitorVue = {
  install(Vue: VueInstance): void {
    if (getFlag(EventTypes.VUE) || !Vue || !Vue.config) return;
    
    setFlag(EventTypes.VUE, true);
    
    // 重写Vue错误处理
    Vue.config.errorHandler = function (err: Error, vm: ViewModel, info: string): void {
      handleVueError.apply(null, [err, vm, info, Severity.Normal, Severity.Error, Vue]);
      
      // 保持原有错误处理
      if (hasConsole && !Vue.config.silent) {
        silentConsoleScope(() => {
          console.error('Error in ' + info + ': "' + err.toString() + '"', vm);
          console.error(err);
        });
      }
    };
  },
};
```

#### 2. Vue错误处理

```typescript
// packages/vue/src/helper.ts
export function handleVueError(
  err: Error,
  vm: ViewModel,
  info: string,
  level: Severity,
  parentLevel: Severity,
  Vue: VueInstance
): void {
  const componentName = formatComponentName(vm, false);
  const propsData = vm.$options && vm.$options.propsData;
  
  // 构建错误数据
  const data: ReportDataType = {
    type: ErrorTypes.VUE_ERROR,
    name: err.name || 'VueError',
    message: err.message,
    url: getLocationHref(),
    level,
    time: getTimestamp(),
    stack: [],
    customData: {
      componentName,
      propsData,
      lifecycleHook: info,
      vueVersion: Vue.version,
    },
  };
  
  // 提取堆栈信息
  if (err.stack) {
    data.stack = parseStackFrames(err.stack);
  }
  
  // 记录面包屑
  breadcrumb.push({
    type: BreadCrumbTypes.VUE,
    category: breadcrumb.getCategory(BreadCrumbTypes.VUE),
    data: `${componentName}: ${err.message}`,
    level: parentLevel,
  });
  
  // 发送错误数据
  transportData.send(data);
}
```

### 📦 React集成包

#### 1. Error Boundary集成

```typescript
// packages/react/src/index.ts
/**
 * 收集React ErrorBoundary中的错误对象
 * 需要用户手动在componentDidCatch中设置
 */
export function errorBoundaryReport(ex: any): void {
  if (!isError(ex)) {
    console.warn('传入的react error不是一个object Error');
    return;
  }
  
  // 提取错误堆栈
  const error = extractErrorStack(ex, Severity.Normal) as ReportDataType;
  error.type = ErrorTypes.REACT_ERROR;
  
  // 记录面包屑
  breadcrumb.push({
    type: BreadCrumbTypes.REACT,
    category: breadcrumb.getCategory(BreadCrumbTypes.REACT),
    data: `${error.name}: ${error.message}`,
    level: Severity.fromString(error.level),
  });
  
  // 发送错误数据
  transportData.send(error);
}
```

#### 2. 使用示例

```typescript
// React组件中使用
class ErrorBoundary extends React.Component<Props, State> {
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // 使用wj-fe-monitor上报错误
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
```

### 📦 微信小程序集成包

#### 1. 小程序初始化

```typescript
// packages/wx-miniprogram/src/index.ts
export function init(options: InitOptions = {}) {
  // 环境检查
  if (!isWxMiniEnv) return;
  
  // 初始化核心配置
  initOptions(options);
  
  // 设置小程序特有的事件代理
  setupReplace();
  
  // 扩展wx对象
  Object.assign(wx, {
    monitorLog: log,
    SDK_NAME,
    SDK_VERSION
  });
}
```

#### 2. 小程序生命周期监控

```typescript
// packages/wx-miniprogram/src/handleWxEvents.ts
/**
 * 重写App生命周期
 */
export function replaceApp() {
  const originalApp = App;
  
  App = function (appOptions: any): void {
    const originalOnLaunch = appOptions.onLaunch;
    const originalOnShow = appOptions.onShow;
    const originalOnHide = appOptions.onHide;
    const originalOnError = appOptions.onError;
    const originalOnPageNotFound = appOptions.onPageNotFound;
    
    // 应用启动
    appOptions.onLaunch = function (options: any): void {
      breadcrumb.push({
        type: WxEventTypes.APP_ON_LAUNCH,
        category: 'app',
        data: options,
        level: Severity.Info,
      });
      
      options.onAppLaunch && options.onAppLaunch(options);
      originalOnLaunch && originalOnLaunch.call(this, options);
    };
    
    // 应用显示
    appOptions.onShow = function (options: any): void {
      breadcrumb.push({
        type: WxEventTypes.APP_ON_SHOW,
        category: 'app',
        data: options,
        level: Severity.Info,
      });
      
      options.onAppShow && options.onAppShow(options);
      originalOnShow && originalOnShow.call(this, options);
    };
    
    // 应用错误
    appOptions.onError = function (error: string): void {
      const errorData: ReportDataType = {
        type: ErrorTypes.JAVASCRIPT_ERROR,
        name: 'AppError',
        message: error,
        url: getCurrentPageUrl(),
        level: Severity.Error,
        time: getTimestamp(),
        stack: []
      };
      
      breadcrumb.push({
        type: WxEventTypes.APP_ON_ERROR,
        category: 'app',
        data: error,
        level: Severity.Error,
      });
      
      transportData.send(errorData);
      originalOnError && originalOnError.call(this, error);
    };
    
    return originalApp(appOptions);
  };
}
```

---

## 💡 设计模式总结

### 🎯 代理模式 (Proxy Pattern)

**应用场景**: API重写和监控
**实现方式**: 通过`replaceOld`函数重写原生API

```typescript
function replaceOld(source: any, name: string, replacement: (original: any) => any): void {
  const original = source[name];
  const wrapped = replacement(original);
  
  if (wrapped === original) return;
  
  source[name] = wrapped;
}
```

### 📢 发布订阅模式 (Pub/Sub)

**应用场景**: 模块间通信
**实现方式**: 事件驱动的消息传递

```typescript
const handlers: { [key: string]: Function[] } = {};

function subscribe(event: string, handler: Function): void {
  handlers[event] = handlers[event] || [];
  handlers[event].push(handler);
}

function publish(event: string, data: any): void {
  if (handlers[event]) {
    handlers[event].forEach(handler => handler(data));
  }
}
```

### 🏭 工厂模式 (Factory Pattern)

**应用场景**: 性能指标创建
**实现方式**: 根据不同类型创建对应的指标对象

```typescript
function createMetric(name: string, value: number): IMetric {
  const rating = getRating(name, value);
  const score = getScore(rating);
  
  return {
    name,
    value,
    rating,
    score
  };
}
```

### 🔧 策略模式 (Strategy Pattern)

**应用场景**: 数据上报方式选择
**实现方式**: 根据环境选择不同的上报策略

```typescript
function sendData(data: any, strategy: string): void {
  const strategies = {
    img: (data) => imgRequest(data),
    xhr: (data) => xhrRequest(data),
    wx: (data) => wxRequest(data)
  };
  
  strategies[strategy](data);
}
```

### 🧵 单例模式 (Singleton Pattern)

**应用场景**: 全局配置管理
**实现方式**: 确保全局只有一个实例

```typescript
const instance = _support.transportData || (_support.transportData = new TransportData());
```

---

## 📈 性能优化策略

### 1. 异步处理

```typescript
// 使用Promise确保异步执行
Promise.resolve().then(() => this.flushQueue());

// 使用requestIdleCallback在空闲时处理
if (window.requestIdleCallback) {
  requestIdleCallback(() => this.processData());
} else {
  setTimeout(() => this.processData(), 0);
}
```

### 2. 节流和防抖

```typescript
// 节流避免频繁触发
const clickThrottle = throttle(triggerHandlers, options.throttleDelayTime);

// 防抖减少重复操作
const resizeDebounce = debounce(reportSize, 300);
```

### 3. 数据缓存

```typescript
// 错误去重缓存
const errorMap = new Map<string, number>();

function createErrorId(data: ReportDataType): string {
  const id = generateErrorId(data);
  
  if (errorMap.has(id)) {
    const count = errorMap.get(id);
    if (count >= maxDuplicateCount) {
      return false; // 超过限制，不再上报
    }
    errorMap.set(id, count + 1);
  } else {
    errorMap.set(id, 1);
  }
  
  return id;
}
```

### 4. 内存管理

```typescript
// 限制面包屑数量
if (this.stack.length >= this.maxBreadcrumbs) {
  this.stack.shift(); // 移除最早的数据
}

// 及时清理引用
img.onload = img.onerror = () => {
  img = null; // 释放内存
};
```

---

这个详细文档涵盖了wj-fe-monitor的核心模块实现原理、设计模式应用和性能优化策略。通过深入理解这些核心模块，你可以：

1. **掌握监控SDK的核心技术**: 学会API代理、错误处理、数据管理等关键技术
2. **理解设计模式应用**: 了解如何在实际项目中应用各种设计模式
3. **学习性能优化技巧**: 掌握异步处理、节流防抖、内存管理等优化方法
4. **扩展自定义功能**: 基于现有架构开发自定义监控功能

需要我详细解释某个特定模块或设计模式的实现细节吗？