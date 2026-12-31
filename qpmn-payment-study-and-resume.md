# QPMN 跨境支付深度解析与简历编写指南（PayPalCard & Airwallex）

> 本文严格基于当前 `qpmn-site` 仓库实时代码梳理，目标是让你**彻底吃透当前 PayPalCard 与 Airwallex 两条跨境支付链路**（架构、数据流、风控边界、源码细节、潜在优化点），并直接提供**可直接写进简历的多版本文案**与**面试高频追问标准回答**。

---

## 一、全局视角：当前支付系统的四层架构

`qpmn-site` 并未把支付逻辑写死在单个页面里，而是抽象出了一套覆盖 **8 种支付通道**（`PayPal`、`PaypalCard`、`Airwallex`、`Stripe`、`BankTransfer`、`WeChat`、`Alipay`、`None`）的四层解耦体系：

```mermaid
flowchart TD
    subgraph L1["1. 业务入口层（4 大页面场景）"]
        P1["打样单结算页<br/>check-out"]
        P2["合单结算页<br/>combine-order/payment-manager"]
        P3["订单详情继续支付<br/>order-detail / standard-order-detail"]
        P4["支付结果回跳页<br/>payment/standard complete & cancel"]
    end

    subgraph L2["2. 准入风控与视图决策层"]
        R1["货币/国家合规校验<br/>CurrencyRules"]
        R2["支付列表可见性过滤<br/>createPaymentMethodList"]
        R3["详情页状态匹配管道<br/>ConcreatePageViewConfig (Matcher + Handler)"]
    end

    subgraph L3["3. 统一支付门面与策略层"]
        S0["PaymentService<br/>paymentFormValidate / goToPayment"]
        SF["PaymentStrategyFactory<br/>strategyMap 路由分发"]
        S1["PaypalCardPaymentStrategy<br/>外跳托管收银台模式"]
        S2["AirwallexPaymentStrategy<br/>延迟意图 + 内嵌 SDK 模式"]
    end

    subgraph L4["4. 底层通信与通道执行层"]
        API["PayPalRestService<br/>POST api/orders/payment/v2<br/>GET orderApproved*Callback"]
        EB["EventBus 事件总线<br/>FORM_VALIDATE / PAYMENT"]
        DIR["AirwallexDeferredPaymentDirective<br/>+ AirwallexLoaderFactory + Modal"]
    end

    P1 --> R1
    P1 --> R2
    P2 --> R1
    P3 --> R3
    P1 --> S0
    P2 --> S0
    P3 --> S0
    P3 --> DIR
    S0 --> SF
    SF --> S1
    SF --> S2
    S1 --> API
    S2 --> API
    S2 <--> EB
    EB <--> DIR
    P4 --> API
```

### 关键源码地图

| 层级 | 核心文件 | 职责说明 |
| :--- | :--- | :--- |
| 策略门面与工厂 | [payment.service.ts](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/payment.service.ts) / [payment-strategy.factory.ts](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/payment-strategy.factory.ts) / [payment-strategy.interface.ts](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/payment-strategy.interface.ts) | 定义泛型契约 `PaymentStrategy<T>`，屏蔽不同通道在表单校验与扣款上的差异 |
| PayPalCard 策略 | [paypal-card-payment.strategy.ts](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/strategy/paypal-card-payment.strategy.ts) | 构造带 `paymentMethod` 的回跳 URL、调后端拿 `paymentLink`、兼容 iframe 跳转、错误码分级提示 |
| Airwallex 策略 | [airwallex-payment.strategy.ts](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/strategy/airwallex-payment.strategy.ts) | 换取 `paymentId + clientSecret`、通过 EventBus 协调表单预校验与扣款确认、10 类错误码映射 |
| Airwallex 底层元件 | [airwallex-loader-factory.ts](file:///d:/project/qpmn-site/src/app/directives/airwallex-payment/airwallex-loader-factory.ts) / [airwallex-deferred-payment.directive.ts](file:///d:/project/qpmn-site/src/app/directives/airwallex-payment/airwallex-deferred-payment.directive.ts) / [airwallex-payment-modal.controller.ts](file:///d:/project/qpmn-site/src/app/components/airwallex-payment-modal/airwallex-payment-modal.controller.ts) | SDK 单例动态加载、官方 `card` 安全 iframe 挂载、骨架屏、实时校验、`element.confirm` 扣款与销毁回收 |
| 后端支付契约 | [payPal-rest-service.ts](file:///d:/project/qpmn-site/src/app/modules/main/rest/payPal/payPal-rest-service.ts) / [payPal-rest.service.config.ts](file:///d:/project/qpmn-site/src/app/modules/main/rest/payPal/payPal-rest.service.config.ts) / [payment.ts](file:///d:/project/qpmn-site/src/app/modules/main/model/domain/payment/payment.ts) | 统一走 `POST api/orders/payment/v2`，按通道返回不同凭据（`paymentLink` 或 `paymentId + clientSecret`） |
| 合规与状态匹配 | [currency-rules.ts](file:///d:/project/qpmn-site/src/app/modules/currency/currency-rules.ts) / [ConcreatePageViewConfig.ts](file:///d:/project/qpmn-site/src/app/pages/personal-center/order/order-detail/manager/ConcreatePageViewConfig.ts) / [PaymentMatcher.ts](file:///d:/project/qpmn-site/src/app/pages/personal-center/order/order-detail/manager/PaymentMatcher.ts) | 限制人民币（CNY）走跨境支付通道；按订单状态与支付方式动态决定详情页是否可继续支付及交互形态 |
| 结算页与回调页 | [check-out.controller.ts](file:///d:/project/qpmn-site/src/app/pages/check-out/check-out.controller.ts) / [payment-manager-page.controller.ts](file:///d:/project/qpmn-site/src/app/pages/personal-center/combine-order/checkout/payment-manager/payment-manager-page.controller.ts) / [payment-complete.controller.ts](file:///d:/project/qpmn-site/src/app/pages/payment/payment-complete/payment-complete.controller.ts) | 编排前置校验、隐私协议、二次确认、建单、拉起支付、回跳核销与 GA4 电商埋点 |

---

## 二、两条支付通道的本质差异（核心原理）

面试官最想听的不是“我调了个接口”，而是**两种主流跨境支付集成范式的工程差异**：

| 对比维度 | PayPalCard（重定向托管模式） | Airwallex（延迟意图 + 内嵌元件模式） |
| :--- | :--- | :--- |
| **设计范式** | **Redirect-Based（跳转托管）**：卡信息完全在 PayPal 托管页面采集 | **Deferred Intent + Embedded Element（延迟意图 + 嵌入式安全 iframe）**：站内无刷新输入卡信息，不触碰敏感卡号（符合 PCI-DSS 轻量合规） |
| **结算页 UI 形态** | 结算页无前端卡表单（模板中为占位空节点），点击支付后外跳 | 结算页直接挂载 `<airwallex-deferred-payment>`；订单详情继续支付复用同一指令放入 `airwallexPaymentModal` 弹窗 |
| **为什么叫 Deferred（延迟）** | 不涉及前端延迟意图 | 进入结算页时**业务订单和 PaymentIntent 尚未创建**，但需提前渲染卡片输入框；用户填完并点结算后，才依次「预校验 → 建业务单 → 换 PaymentIntent → 前端 confirm 扣款」 |
| **提交前表单校验** | `paymentFormValidate()` 直接 `resolve(true)` | 通过 `EventBus` 派发 `AIRWALLEX_FORM_VALIDATE(eventId)` 询问指令内 `scope.isValid`，**未填完整拦截在建单之前**，避免产生垃圾未支付订单 |
| **统一接口返回凭据** | `paymentLink`（外跳地址）+ `paymentOrderStatus` | `paymentId`（即 `intent_id`）+ `clientSecret`（客户端临时授权密钥） |
| **扣款确认机制** | **回跳同步核销**：网关带 `token` + `paymentMethod=PaypalCard` 跳回结果页，前端调 `orderApprovedCompletedCallback` 通知后端确认 | **前端 SDK 确认 + 异步通知**：前端调用 `element.confirm({ id, intent_id, client_secret, return_url })`，成功后带 **`autoNotify=true`** 跳结果页，跳过前端回调核销 |
| **详情页继续支付** | `PaypalMatcher` 命中 → 直接调 `paymentService.goToPayment()` 外跳 | `AirwallexMatcher` + `AirwallexHandler` 置 `airwallexDisable=false` → 弹出 `airwallexPaymentModal` 输卡扣款 |
| **0 元单 / 币种规则** | 结算页仍显示选项，但 0 元/打样单走 `None` 或免支付；CNY 币种被 `CurrencyRules` 拦截 | `createPaymentMethodList` 在 `needPay === false` 时直接隐藏 `Airwallex`；CNY 币种同样被 `CurrencyRules` 拦截 |

---

## 三、端到端完整流程拆解

### 1. PayPalCard 全链路流程

```mermaid
sequenceDiagram
    participant U as 用户（结算页 / 合单页 / 详情页）
    participant C as CheckOut / PaymentManager / OrderDetail
    participant S as PaypalCardPaymentStrategy
    participant API as 后端 PayPalRestService
    participant PP as PayPal 信用卡托管页
    participant CB as payment-complete / payment-cancel

    U->>C: 选择 PaypalCard 并点击支付
    C->>C: 参数校验 + CurrencyRules(禁止CNY) + 隐私协议 + 确认弹窗
    C->>API: 创建业务订单 (sampleOrder / createPartnerOrder)
    C->>S: paymentService.goToPayment('PaypalCard', params, isNeedPayment)
    S->>S: 拼接 cancelPath / completePath（附带 id, orderNumber, paymentMethod=PaypalCard）
    S->>API: POST api/orders/payment/v2 (approveNoSecret 固定为 false)
    alt paymentOrderStatus === "COMPLETED"
        API-->>S: 订单已完成
        S->>U: 直接跳订单详情页
    else 返回 paymentLink
        API-->>S: { paymentLink }
        S->>PP: 跳出支付（检测 window.self != top 兼容 iframe 外层跳转）
        PP-->>CB: 用户支付或取消，携带 token & paymentMethod 回跳
        CB->>CB: checkAuthorization 登录校验 + checkParameters 参数完备性校验
        CB->>API: GET orderApprovedCompletedCallback / CanceledCallback (token, paymentMethod)
        API-->>CB: 核销完成
        CB->>CB: 触发 GA4 trackPurchase 埋点 + 5s 倒计时跳回订单详情
    end
```

**关键实现细节（一定要记住）：**
1. **和普通 `PayPal` 策略的两个核心区别**：
   - `approveNoSecret` 强制传 `false`（不支持免密自动扣款）；
   - `cancelPath` 和 `completePath` 额外拼接了 **`paymentMethod`** 参数（如 `paymentMethod=PaypalCard`），因为后端的 `orderApprovedCompletedCallback` / `orderApprovedCanceledCallback` 需要靠 `paymentMethod` 区分走普通 PayPal 还是 PayPalCard 通道（见 [payPal-rest-service.ts#L34-L58](file:///d:/project/qpmn-site/src/app/modules/main/rest/payPal/payPal-rest-service.ts#L34-L58)）。
2. **多订单类型回跳路由**：
   - 打样单（`sampleOrder`）：`/payment/payment-complete/` & `/payment/payment-cancel/`，完成后回 `sample-order-detail/:id`（若 URL 含 `orderType=DropShippingOrder` 预生产订单，则跨应用跳转到 NG2 端 `/dashboard/drop-shipping/order-detail/:id`）；
   - 合单（`combineOrder`）：`/payment/standard-complete/` & `/payment/standard-cancel/`，完成后回 `standard-order-detail/:id`。
3. **三级错误码解析**：
   - `500240`：通用重试提示；
   - `500241`：免密/密码支付设置提示；
   - `500242`：深层解析 `errorParams.errorName === "UNPROCESSABLE_ENTITY"` 与 `issue === "TRANSACTION_REFUSED"`（银行卡拒付，提示检查卡片或余额）；
   - 失败弹窗点确认后仍引导跳转至订单详情页（因为此时业务订单已创建，避免用户重复下单）。

---

### 2. Airwallex 全链路流程

```mermaid
sequenceDiagram
    participant Page as 结算页 / 详情弹窗
    participant Loader as AirwallexLoaderFactory
    participant Dir as AirwallexDeferredPaymentDirective
    participant SDK as Airwallex Components SDK
    participant Strat as AirwallexPaymentStrategy
    participant API as 后端接口

    Page->>Dir: 渲染 <airwallex-deferred-payment>（先展示骨架屏）
    Dir->>Loader: airwallexLoader.load() 动态注入 script（单例 + 60s 超时）
    Loader-->>Dir: 返回 AirwallexComponentsSDK / Airwallex
    Dir->>SDK: Airwallex.init({ env: prod/demo, enabledElements: ['payments'] })
    Dir->>SDK: createElement('card', { style }) & mount('#airwallex-card-mount')
    SDK-->>Dir: on('ready') -> $timeout 置 ready=true（关闭骨架屏）
    SDK-->>Dir: on('change' / 'error') -> 实时同步 isValid & formError（控制按钮 disabled）

    Page->>Strat: 点击支付 -> paymentFormValidate('Airwallex', orderType, isNeedPayment)
    Strat->>Dir: EventBus: AIRWALLEX_FORM_VALIDATE (eventId)
    Dir-->>Strat: EventBus: AIRWALLEX_FORM_VALIDATE_COMPLETED (eventId, success)

    Page->>API: 预校验通过 -> 隐私/确认弹窗 -> 创建业务订单
    Page->>Strat: goToPayment('Airwallex', params, isNeedPayment)
    Strat->>API: POST api/orders/payment/v2
    API-->>Strat: 返回 { paymentId, clientSecret }
    Strat->>Dir: EventBus: AIRWALLEX_PAYMENT (intentId, clientSecret, returnUrl)
    Dir->>SDK: element.confirm({ id, intent_id, client_secret, return_url })
    SDK-->>Dir: Promise resolve (status: SUCCEEDED / REQUIRES_CAPTURE)
    Dir-->>Strat: EventBus: AIRWALLEX_PAYMENT_COMPLETED (success, sourceResp)
    Dir->>Page: 跳转 returnUrl（携带 autoNotify=true）
```

**关键实现细节（面试最能体现工程深度）：**
1. **SDK 单例动态加载与超时兜底**（[airwallex-loader-factory.ts](file:///d:/project/qpmn-site/src/app/directives/airwallex-payment/airwallex-loader-factory.ts)）：
   - 按需注入 `https://static.airwallex.com/components/sdk/v1/index.js`，不在首屏拖慢全站加载；
   - 通过 `loaded` + `loadingPromise` + `document.querySelector('script[src*="airwallex.com"]')` 防止重复注入；
   - 轮询 50ms 兼容不同全局挂载名（`AirwallexComponentsSDK` / `Airwallex`），配合 60s 超时 reject 与初始化失败多语言弹窗兜底。
2. **AngularJS 与第三方异步 SDK 的桥接**：
   - Airwallex SDK 的 `ready`/`change`/`error` 回调运行在 AngularJS 脏检查之外，因此统一用 `$timeout` 包裹回写 `scope.ready`、`scope.isValid`、`scope.formError`，确保父级按钮 `ng-disabled` 及时响应；
   - 指令 `$destroy` 生命周期内显式解绑两个 EventBus 监听并调用 `cardElement.destroy()`，防止 SPA 路由切换或反复开关弹窗导致 iframe 残留与内存泄漏。
3. **跨层级解耦（EventBus + 流水号 `eventId`）**：
   - `PaymentStrategy` 属于 Service 层，无法直接拿到指令内部的 `cardElement` 实例；
   - 通过 `EventBus` 双向事件（`AIRWALLEX_FORM_VALIDATE` ↔ `AIRWALLEX_FORM_VALIDATE_COMPLETED`、`AIRWALLEX_PAYMENT` ↔ `AIRWALLEX_PAYMENT_COMPLETED`）完成无耦合通信，与 `StripePaymentStrategy` 保持同一套通信规范。
4. **SDK 版本降级兼容与异常分级**：
   - 扣款时优先调用 `element.confirm(confirmParams)`，若不存在则降级调用 `window.Airwallex.confirmPaymentIntent` 或 `window.AirwallexComponentsSDK.confirmPaymentIntent`；
   - 后端换取凭据失败时，系统级异常（`401/404/504/-1/104000001`）直接透传给全局权限/错误处理层，业务级错误码（`500201`～`500304` 共 10 类）映射为多语言弹窗文案，且在结算页场景下点击确认后跳 `cancelPath`（详情页场景 `cancelPath` 为 `undefined`，留在详情页允许重试）。
5. **`autoNotify=true` 的设计意图**：
   - 支付结果页（[payment-complete.controller.ts#L102-L118](file:///d:/project/qpmn-site/src/app/pages/payment/payment-complete/payment-complete.controller.ts#L102-L118)）同时服务于 PayPal 类（前端回跳核销）和 Stripe/Airwallex 类（前端 SDK confirm + 后端 Webhook 异步入账）。传入 `autoNotify=true` 让结果页直接跳过 `paymentComplete` 接口调用，只做 GA4 埋点与倒计时回跳。
6. **详情页状态机驱动（Matcher + Handler）**：
   - 订单详情页通过 `ConcreatePageViewConfig` 遍历 10 组 `Matcher + Handler` 计算页面能力开关（`IPageViewConfig`）：
     - `PaymentMatcher` 判断 `orderStatusCode === 'Wait_For_Fulfilment'` 且支付方式在白名单中 → 打开「去支付」按钮；
     - `AirwallexMatcher` 命中 `AIRWALLEX` → `AirwallexHandler` 设置 `airwallexDisable = false` → 点击按钮打开 `airwallexPaymentModal`（静态遮罩、Esc 禁用防误关、支持 0 元/打样单免付判断、支付成功后刷新订单详情）。

---

## 四、当前代码里的真实可优化点（面试“技术反思”加分项）

> [!TIP]
> 面试官问“这套支付上线后回头看还有哪些可优化的地方？”时，能说出**具体代码级缺陷和改进方案**，可信度直接拉满：

1. **事件串扰隐患**：`AirwallexPaymentStrategy.onPaymentCompleted`（[airwallex-payment.strategy.ts#L103-L119](file:///d:/project/qpmn-site/src/app/modules/main/payment-strategies/strategy/airwallex-payment.strategy.ts#L103-L119)）不像 `onValidateCompleted` 那样校验 `data.data.eventId === eventId`；虽然用了具名回调修复了旧 `StripePaymentStrategy` 中 `removeEventListener(..., () => {}, this)` 匿名函数导致监听泄漏的 Bug，但仍应补上 `eventId` 校验。
2. **SDK 加载失败不可重试**：`AirwallexLoaderFactory` 在 `onerror` 或 60s 超时 reject 时没有重置 `loadingPromise = null`，导致弱网加载失败后用户不刷新页面无法二次触发加载。
3. **跳转控制权与弹窗刷新冲突**：`AirwallexDeferredPaymentDirective` 扣款成功后在指令内部直接执行 `window.location.href = data.returnUrl`（[airwallex-deferred-payment.directive.ts#L233-L235](file:///d:/project/qpmn-site/src/app/directives/airwallex-payment/airwallex-deferred-payment.directive.ts#L233-L235)），而订单详情模态框也监听成功后关闭弹窗并刷新详情，跳转控制权应收口回 Strategy 或由调用方决定。
4. **3DS（3D Secure）二次验证状态显式处理**：目前仅判断 `status === 'SUCCEEDED' || 'REQUIRES_CAPTURE'`，若卡组织触发 3DS 挑战（`REQUIRES_CUSTOMER_ACTION` / `next_action`），SDK 内部会拉起验证并跳转 `return_url`，但回调页目前直接信任 `autoNotify=true` 展示成功，**更严谨的做法是在结果页轮询后端订单支付状态接口**（代码里其实留了 `// TODO 查询订单支付状态信息(临时处理)` 和 `getPaymentInfo` 方法未启用）。
5. **异常防御与日志清理**：`PaypalCardPaymentStrategy` 失败分支直接访问 `error.data.data.code` 缺少空值保护（断网或 504 会抛空指针）；`check-out.controller.ts` 残留调试用 `console.log`；结果页倒计时 `$interval` 应在 `$scope.$on('$destroy')` 显式清理。

---

## 五、可直接写进简历的 3 个版本

请根据你的简历篇幅和目标岗位层级任选一版（所有技术名词和细节 100% 源自当前仓库，经得起逐行深挖）：

### 版本 1：精简版（作为 QPMN 项目中的一个亮点模块，2 条）
> - **多通道跨境支付架构落地（PayPalCard / Airwallex）**：基于策略模式（`PaymentStrategyFactory`）与状态匹配管道（`Matcher/Handler`），打通打样单结算、合单结算及订单详情继续支付全链路；结合货币合规规则（`CurrencyRules`）与 0 元/打样单免付判定，统一收口多渠道支付入口与结果回跳闭环（含 GA4 电商转化埋点）。
> - **Airwallex 嵌入式银行卡支付集成**：采用 Deferred Intent（延迟意图）模式集成 Airwallex Components SDK，封装按需单例加载器（防重注入 + 60s 超时）与安全 `card` 表单指令（骨架屏、实时校验、销毁回收），通过 EventBus 解耦提交前预校验与 `PaymentIntent` 扣款确认流程，避免未填卡先建单，并完成多版本 SDK 降级兼容、10 类后端错误码映射及中英文国际化。

### 版本 2：标准版（把跨境支付作为重点经历展开，适合中级前端）
> **跨境电商多通道支付模块（PayPalCard & Airwallex）**
> - **统一支付策略层建设**：在既有 8 通道支付体系中接入 `PayPalCard` 与 `Airwallex`，通过 `PaymentService` + `PaymentStrategyFactory` 抽象统一的 `paymentFormValidate` 与 `goToPayment` 契约，支撑打样单结算、合单结算、预生产单回跳及订单详情继续支付四大业务场景。
> - **PayPalCard 托管收银台闭环**：对接统一支付接口（`orders/payment/v2`）获取托管链接并兼容 iframe 外层跳转，设计带 `paymentMethod` 透传的 `complete/cancel` 回调链路，完成 URL 参数校验、后端核销回调、`500240/500241/500242`（含银行卡拒付子原因）分级提示及 GA4 购买转化埋点。
> - **Airwallex 延迟意图内嵌支付**：封装 SDK 动态单例加载器与 `<airwallex-deferred-payment>` 指令，将官方 `card` 安全 iframe 嵌入结算页与详情续付弹窗；利用 EventBus 解耦服务层策略与视图层卡片实例，在建单前完成卡信息预校验、建单后换取 `clientSecret` 发起 `element.confirm` 扣款，并借助 `$timeout` 桥接脏检查与 `$destroy` 生命周期销毁实例防止内存泄漏。
> - **风控准入与详情状态驱动**：集成 `CurrencyRules` 拦截人民币（CNY）走跨境通道；通过 `ConcreatePageViewConfig`（`Matcher + Handler` 责任链）动态控制待支付订单的续付入口与交互形态（外跳 vs 模态框），保障多渠道扩展零侵入。

### 版本 3：架构深挖版（突出设计取舍与稳定性治理，适合中高级前端）
> **多范式跨境支付中台化接入（Redirect 托管 + Deferred Intent 嵌入式）**
> - **双范式统一抽象**：针对**跳转托管型（PayPalCard）**与**站内嵌入式（Airwallex）**两种截然不同的支付交互范式，依托策略工厂与 EventBus 机制在前端收敛为统一的「预校验 → 建单 → 凭据换取 → 扣款/跳转 → 回调核销」生命周期，业务结算页无需感知底层通道差异。
> - **PCI 轻量合规与防垃圾订单设计**：Airwallex 通道采用官方隔离 iframe `card` 元件采集敏感卡信息，并采用「先渲染校验、后创建业务单与 `PaymentIntent`」的延迟意图方案；相比旧版嵌入式通道修复了 EventBus 匿名回调监听泄漏隐患，配合骨架屏、提交锁（防连点）与 `$destroy` 销毁回收保障交互稳定性。
> - **跨场景复盘与健壮性闭环**：覆盖打样单/合单/跨应用预生产单（NG1 → NG2）跳转、iframe 嵌套支付、0 元/打样单免付、CNY 合规限制、10+ 支付异常码多语言分级提示与订单详情页状态机驱动续付；针对弱网 SDK 加载失败重试、3DS 回调状态轮询核验等边界场景梳理演进优化方案。

---

## 六、面试官最常问的 6 个硬核问题（附答题要点）

1. **Q：为什么 Airwallex 不能一进结算页就创建 PaymentIntent，要做成 Deferred（延迟）模式？**
   - **答**：进结算页时用户还可能改地址、换物流、用优惠券导致金额变动，甚至直接离开不下单。如果提前创建业务订单和 `PaymentIntent`，会产生大量废弃订单和无效支付意图。延迟模式先把官方安全 `card` 框渲染出来做前端完整性校验，等用户点击确认结算并校验通过后，再建业务单 → 拿最新金额换 `paymentId + clientSecret` → 调 `element.confirm` 完成扣款。
2. **Q：为什么策略类（Service）和卡片表单指令（Directive）之间要用 EventBus 而不是直接互相引用？**
   - **答**：`AirwallexPaymentStrategy` 是无状态单例服务，服务于打样单结算页、合单结算页、详情页弹窗 3 个不同生命周期的视图，不能直接持有某个 DOM/指令引用。通过 EventBus 解耦后，Strategy 只管发 `AIRWALLEX_FORM_VALIDATE` / `AIRWALLEX_PAYMENT` 并等待对应 `COMPLETED` 事件，任何挂载了该指令的页面都能即插即用；同时在 `$destroy` 销毁监听与 `cardElement`，避免跨页残留。
3. **Q：PayPalCard 和普通 PayPal 在你们项目里怎么区分？后端回调怎么知道是哪个通道？**
   - **答**：虽然两者都走托管外跳 + `payment-complete/cancel` 回调页，但 `PaypalCardPaymentStrategy` 一方面强制关闭免密（`approveNoSecret = false`），另一方面在拼接 `returnUrl` / `cancelUrl` 时额外透传了 `paymentMethod=PaypalCard`；用户支付完成回跳后，回调页解析 URL 里的 `paymentMethod` 传给 `orderApprovedCompletedCallback`（缺省才默认 `'PayPal'`），后端据此路由到对应网关核销。
4. **Q：Airwallex 为什么跳结果页要带 `autoNotify=true`，而 PayPalCard 不带？**
   - **答**：PayPalCard 用户在外部网关授权后，需要前端回跳到结果页触发后端 `paymentComplete`（带 `token`）同步完成 Capture/核销；而 Airwallex 前端调用 `element.confirm` 时已经完成扣款确认，后端依赖 Webhook 异步通知入账，因此带 `autoNotify=true` 让结果页跳过同步核销接口，直接触发 GA4 埋点和倒计时跳转。（*可顺势补充优化点：严格来说结果页应轮询后端支付状态，避免 Webhook 延迟或 URL 被篡改。*）
5. **Q：前端接银行卡支付怎么保证安全合规（PCI-DSS）？**
   - **答**：无论是 PayPalCard 的跳转托管页，还是 Airwallex 的 `createElement('card')` 官方隔离 iframe，**用户的卡号、有效期、CVC 从头到尾都不经过我们自己的前端 JS 内存和业务服务器**，前端只拿到 `complete` 布尔态、`error` 文案以及后端下发的一次性 `clientSecret`，把合规范围降到最低（SAQ A 级别）。
6. **Q：在 AngularJS 老项目里接现代第三方异步 SDK 踩过什么坑？**
   - **答**：主要是三点：① SDK 事件回调（`ready`/`change`/`error`）不在 AngularJS digest cycle 内，必须用 `$timeout` 触发脏检查，否则父级确认按钮一直处于 disabled；② 多入口共用脚本不能重复插 `<script>`，需要单例 Promise + 轮询兜底 + 60s 超时；③ 弹窗反复打开关闭时必须在 `$destroy` 调用 `cardElement.destroy()` 并移除具名 EventBus 监听器（修复了早期 Stripe 策略里用匿名函数解绑失败的坑）。
