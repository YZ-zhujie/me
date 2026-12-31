# `ng2-qpson` 多语言（i18n）深度理解、结构设计与简历编写指南

> 本文严格基于当前 `ng2-qpson` Monorepo 实时源码梳理，目标是帮助你**彻底吃透这套「JSON5 分层源词条 + 构建前预合并 + Angular 路由级无闪烁懒加载」的多语言体系**，并沉淀为可直接用于**简历撰写**与**中高级前端面试**的完整知识库。
>
> **配套文档**：
> - 架构图与时序图集（可直接复用进技术文档/面试白板）：[qpson-i18n-diagrams.md](file:///D:/project/me/支付/qpson-i18n-diagrams.md)
> - 核心源码逐行精读笔记（`merge-i18n-runner.mjs`、`with-page-translation.ts` 等）：[qpson-i18n-source-walkthrough.md](file:///D:/project/me/支付/qpson-i18n-source-walkthrough.md)

---

## 一、全局视角：这套多语言系统解决了什么问题？

在多应用 Angular Monorepo（包含 `ng2-qpson-oem`、`ng2-qp-market-network`、`ng2-pop-print` 等业务宿主应用以及 `qpson-ngx`、`qp-ngx`、`qp-nzx` 公共库）中，多语言面临四个典型工程难题：

1. **包体积 vs 请求数的矛盾**：
   - 如果每个应用把所有页面和公共组件词条打成一个大 JSON，随着页面增长首屏体积会不断膨胀，且公共组件词条需要在多个应用间重复维护。
   - 如果把每个组件拆成独立的运行时 JSON，一个复杂编辑器页面引入 6~8 个共享组件时，进页面会瞬间并发 7~9 个 HTTP 请求（请求瀑布流）。
2. **异步加载导致的 UI 闪烁**：
   - `@ngx-translate/core` 是运行时通过 HTTP 异步加载 JSON 的，如果应用启动或路由跳转时不协调等待，用户会看到原始 Key（如 `composite_content_editor.add_image`）一闪而过，且组件 `ngOnInit` 里同步调用 `translate.instant()` 会拿到未翻译的 Key。
3. **多人协作与跨应用复用的质量隐患**：
   - 公共组件词条合入业务应用时容易产生 Key 命名冲突、后引入文件静默覆盖前文件、新增英文 Key 却漏翻中文、留下空字符串占位、深层相对路径写错输出到错误目录。
4. **外围体系割裂**：
   - UI 组件库（`ng-zorro-antd`）、Angular 内置管道 Locale（日期/数字）、全局 HTTP 报错、业务错误码提示，如果不统一收口，语言切换时会出现「一半中文、一半英文」或 `NG0701` 运行时报错。

### 核心解法总览

本项目采用 **「开发态拆细复用 + 构建前静态聚合质检 + 运行时分层懒加载协调」** 的四层架构：

```mermaid
flowchart TD
    subgraph L1["Layer 1: 构建前工具链层 (仓库根目录 & .agents)"]
        T1["merge-i18n-runner.mjs (JSON5 合并与质检引擎)"]
        T2["package.json (debug:*:i18n / :strict / :duplicate / :missing)"]
        T3["check-i18n-paths.mjs (相对路径与产物落点静态巡检)"]
    end

    subgraph L2["Layer 2: 通用基础库层 (qp-ngx / qp-nzx)"]
        B1["QpI18nService (TranslateService + NzI18nService 外观切换)"]
        B2["LANGUAGE_ID_TO_NZ / toNzLocale (语言 ID 到 Ng-Zorro 映射)"]
    end

    subgraph L3["Layer 3: 业务公共库层 (qpson-ngx)"]
        S1["src/pre-combine/i18n/ (common / component / library 共享词条源)"]
        S2["with-page-translation.ts (providePageTranslation + Coordinator + Guard)"]
        S3["HttpErrorHandlerService / BusinessErrorHandlerService (错误翻译适配)"]
    end

    subgraph L4["Layer 4: 业务宿主应用层 (ng2-qpson-oem / ng2-qp-market-network / ng2-pop-print)"]
        A1["pre-combine/index.mjs + app-common.mjs + 页面 index.mjs"]
        A2["public/i18n/**/*.json (构建前生成的静态多语言产物)"]
        A3["app.config.ts (根初始化 / provideAppInitializer / Locale / NzI18n)"]
        A4["app.routes.ts (withGlobalPageTranslation + providePageTranslation)"]
    end

    S1 --> A1
    T1 --> A1
    T2 --> A1
    T3 -.巡检.-> A1
    A1 --> A2
    A2 --> A3
    A2 --> A4
    S2 --> A3
    S2 --> A4
    B1 --> A3
    B2 --> A3
    S3 --> A3
```

### 关键源码地图

| 层级 | 核心文件 | 职责说明 |
| :--- | :--- | :--- |
| 合并与质检引擎 | [merge-i18n-runner.mjs](file:///d:/project/ng2-qpson/merge-i18n-runner.mjs) | 基于 `@gradientedge/merge-jsonc` 深度合并 JSON5；内置叶子展平、重复 Key 覆盖拦截、空值检测与跨语言漏翻比对 |
| 路径静态巡检 | [check-i18n-paths.mjs](file:///d:/project/ng2-qpson/.agents/skills/qpson-i18n/scripts/check-i18n-paths.mjs) | 扫描所有应用的 `pre-combine/**/*.mjs`，校验 `runMerge` 导入、`inputs` 双语文件存在性与 `out` 路径防逃逸 |
| 路由级懒加载核心 | [with-page-translation.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/language/with-page-translation.ts) | 封装 `PageTranslationCoordinator`、`providePageTranslation`、`pageTranslationGuard`、`withGlobalPageTranslation` |
| 语言切换外观服务 | [i18n.service.ts](file:///d:/project/ng2-qpson/projects/qp-ngx/src/lib/language/i18n.service.ts) | `QpI18nService`，对外提供统一 `changeLanguage()`，同步切换 `NzI18nService` 与 `TranslateService` |
| UI 语言包映射 | [language-id-map.ts](file:///d:/project/ng2-qpson/projects/qp-nzx/src/lib/core/i18n/language-id-map.ts) | 将应用层语言 ID（`en_US` / `zh_Hans`）映射为 `ng-zorro-antd` 的 `en_US` / `zh_CN` 语言对象 |
| 应用预合并调度 | [projects/ng2-qpson-oem/pre-combine/index.mjs](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/pre-combine/index.mjs) | 自动递归发现并按字典序执行 `pre-combine/` 下所有子 `.mjs` 脚本（约定优于配置） |
| 应用全局合并配置 | [projects/ng2-qpson-oem/pre-combine/app-common.mjs](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/pre-combine/app-common.mjs) | 将 `app` / `button` / `form` 与 `qpson-ngx` 公共词条合并至 `public/i18n/{lang}.json` |
| 页面按需合并范例 | [oem-full-random-card-editor/index.mjs](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/pre-combine/i18n/product/store-product/page/oem-full-random-card-editor/index.mjs) | 将页面私有词条、子组件词条与多个 `qpson-ngx` 组件/文件库词条聚合成单个页面 JSON |
| 应用启动装配标杆 | [projects/ng2-qpson-oem/src/app/app.config.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/app.config.ts) | 展示 `registerLocaleData(zh)`、`provideNzI18n`、`useHttpBackend: true`、`provideAppInitializer` 阻塞预加载 |
| 路由装配范例 | [projects/ng2-qpson-oem/src/app/app.routes.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/app.routes.ts) | 展示如何通过 `providePageTranslation('i18n/...')` 给独立路由挂载局部翻译 |
| 错误处理国际化 | [http-error-handler.service.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/http-error-handler.service.ts) / [http-error.type.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/http-error.type.ts) / [business-error-handler.service.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/business-error-handler.service.ts) | HTTP 状态码自动映射 `common_error.*` + 注入 `HTTP_ERROR_OPTIONS`；业务错误按 `languageKey` 自动翻译弹窗 |

---

## 二、目录拓扑与「四段同构」路径设计

### 1. 目录结构全貌（以 `ng2-qpson-oem` 为标杆）

```text
ng2-qpson/
├── merge-i18n-runner.mjs                               # 根目录统一合并引擎
├── package.json                                        # 各应用 i18n CLI 入口
└── projects/
    ├── qpson-ngx/src/pre-combine/i18n/                 # 【跨应用公共词条源】
    │   ├── common/{en_US,zh_Hans}.json5                #   common, common_error
    │   ├── component/                                  #   共享业务组件词条
    │   │   ├── composite-content-editor/               #   composite_content_editor
    │   │   ├── composite-preview/                      #   composite_preview
    │   │   ├── photo-lib-list-oem/                     #   photo_lib_list
    │   │   └── random-card-rule-editor/                #   (历史扁平特例)
    │   └── library/                                    #   文件库领域词条
    │       ├── file-library/                           #   file_library
    │       ├── file-preview/                           #   file_preview
    │       ├── folder/                                 #   folder
    │       └── move-file/                              #   move_file
    │
    └── ng2-qpson-oem/
        ├── pre-combine/                                # 【应用编排与私有词条源】
        │   ├── index.mjs                               #   自动扫描调度器
        │   ├── app-common.mjs                          #   全局语言包合并脚本
        │   └── i18n/
        │       ├── app/{en_US,zh_Hans}.json5           #   app 命名空间
        │       ├── button/{en_US,zh_Hans}.json5        #   button, select 命名空间
        │       ├── form/{en_US,zh_Hans}.json5          #   validation 命名空间
        │       ├── library/index.mjs                   #   文件库领域包脚本
        │       └── product/store-product/page/
        │           └── oem-full-random-card-editor/    #   镜像页面路由目录
        │               ├── index.mjs
        │               ├── {en_US,zh_Hans}.json5
        │               └── component-heade-and-footer/
        │                   └── {en_US,zh_Hans}.json5
        │
        └── public/i18n/                                # 【构建前静态输出产物】
            ├── {en_US,zh_Hans}.json                    #   全局公共包
            ├── library/file-library/{en_US,zh_Hans}.json
            └── product/store-product/page/
                └── oem-full-random-card-editor/
                    └── {en_US,zh_Hans}.json            #   单页独立包
```

### 2. 四段路径同构不变式（Invariant）

`angular.json` 将每个应用的 `projects/<app>/public` 原样拷贝到构建产物根目录，因此以下 4 处路径必须严格对齐：

| 阶段 | 路径格式 | 示例 |
| :--- | :--- | :--- |
| 1. 源脚本位置 | `projects/<app>/pre-combine/i18n/<rel-path>/index.mjs` | `.../pre-combine/i18n/product/store-product/page/oem-full-random-card-editor/index.mjs` |
| 2. 合并产物 `out` | `projects/<app>/public/i18n/<rel-path>/${lang}.json` | `.../public/i18n/product/store-product/page/oem-full-random-card-editor/zh_Hans.json` |
| 3. 路由声明 `prefix` | `providePageTranslation('i18n/<rel-path>/')` | `providePageTranslation('i18n/product/store-product/page/oem-full-random-card-editor/')` |
| 4. 运行时 HTTP URL | `<baseHref>i18n/<rel-path>/${lang}.json` | `/qpson-oem/i18n/product/store-product/page/oem-full-random-card-editor/zh_Hans.json` |

### 3. 相对路径 `../` 深度计算公式

所有 `.mjs` 脚本内的路径均以**当前脚本所在目录**为基准。设脚本位于 `projects/<app>/pre-combine/<rest>`，其中 `<rest>` 目录深度为 `N`（不含文件名）：
- 引入仓库根 `merge-i18n-runner.mjs`：**`N + 3`** 个 `../`
- 引入 `projects/qpson-ngx/src/pre-combine/i18n/...`：**`N + 2`** 个 `../`
- 输出到 `projects/<app>/public/i18n/...`：**`N + 1`** 个 `../`

---

## 三、词条数据 Schema 与命名空间设计

### 1. 分层存放与命名空间决策表

| 词条归属场景 | 存放位置 | 顶层命名空间要求 | 合并目标 |
| :--- | :--- | :--- | :--- |
| 跨应用通用操作/错误 | `qpson-ngx/src/pre-combine/i18n/common/` | **强制命名空间**（`common`、`common_error`） | 各应用 `app-common.mjs` -> `public/i18n/{lang}.json` |
| 跨应用共享组件 | `qpson-ngx/src/pre-combine/i18n/component/<name>/` | **强制蛇形组件名**（如 `composite_content_editor`） | 高频入 `app-common.mjs`，低频按需入页面 `index.mjs` |
| 跨应用领域模块 | `qpson-ngx/src/pre-combine/i18n/library/<name>/` | **强制领域名**（`file_library`、`folder` 等） | 消费页 `index.mjs` 或 `i18n/library/index.mjs` |
| 应用全局基础词条 | `<app>/pre-combine/i18n/{app,button,form}/` | **领域名**（`app`、`button`、`select`、`validation`） | 应用 `app-common.mjs` -> `public/i18n/{lang}.json` |
| 业务页面私有词条 | `<app>/pre-combine/i18n/<module>/<page>/` | 独立路由包内可顶层扁平，或按子模块分组 | 该页 `index.mjs` -> `public/i18n/<module>/<page>/{lang}.json` |

### 2. 合并产物的实际 Key 结构对比

- **全局包 `public/i18n/zh_Hans.json`**（`ng2-qpson-oem` 实测顶层 Keys）：
  `["app", "button", "select", "validation", "common_error", "common", "composite_content_editor", "photo_lib_list"]`
- **领域包 `public/i18n/library/file-library/zh_Hans.json`**：
  `["file_preview", "folder", "move_file", "file_library"]`
- **复杂页面包 `public/i18n/product/store-product/page/oem-full-random-card-editor/zh_Hans.json`**：
  混合了「页面自身扁平 Key (`card_rarity_title` 等) + 页面子组件扁平 Key (`proceed_to_design` 等) + 共享组件/文件库命名空间块 (`composite_content_editor`, `composite_preview`, `file_preview`, `folder`, `move_file`, `file_library`) + 历史特例扁平组件 (`random-card-rule-editor`)」。

### 3. 合并覆盖规则与插值规范
- **覆盖优先级**：`inputs(lang)` 数组中**靠后的文件会覆盖靠前文件的同名叶子 Key**，数组类型使用 `arrayMerge: 'replace'` 整数组替换。这使得业务应用在必要时可以通过把私有覆写文件放在数组末尾，微调共享组件的个别文案。
- **插值规范**：使用双花括号 `{{ varName }}`，例如 `'添加{{childLibName}}图片'` / `'Add {{childLibName}} image'`（英文务必注意占位符前后空格，避免拼接粘连）。

---

## 四、运行时核心机制深度解析

### 1. 为什么不用 `@angular/localize` 而选 `@ngx-translate/core`？

| 维度 | Angular 官方 `@angular/localize` | 本项目方案（`@ngx-translate/core` + 预合并） |
| :--- | :--- | :--- |
| 翻译时机 | 编译期替换（每种语言独立构建一套 bundle） | 运行时按需加载 JSON（一套构建产物支持多语言） |
| 语言切换 | 必须整页刷新并重定向至不同子路径（如 `/zh/`、`/en/`） | 内存热切换，无整页刷新，联动 `NzI18nService` 即时生效 |
| CI/CD 成本 | 构建时长与部署体积随语言数倍增 | 仅构建一次应用，多语言只增加轻量静态 JSON |
| 原生短板与补齐 | 天然无闪烁、编译期校验完整 | 通过 `provideAppInitializer` + `PageTranslationCoordinator` 解决闪烁；通过 `merge-i18n-runner` 质检补齐静态校验 |

### 2. 应用启动阶段防闪烁 + HTTP 旁路隔离
在 [ng2-qpson-oem/src/app/app.config.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/app.config.ts#L62-L86) 中有两个关键工程细节：
1. **`useHttpBackend: true`**：
   - `provideTranslateHttpLoader` 绕过 `HttpClient` 的全局拦截器链（`errorInterceptor`、`loggingInterceptor`、`mockInterceptor`），直连底层 `HttpBackend`。
   - **彻底杜绝循环依赖**：`errorInterceptor` 依赖 `HttpErrorHandlerService`，而 `HttpErrorHandlerService` 又注入了 `TranslateService`；如果语言请求走普通 `HttpClient`，启动阶段会形成环形依赖，且未登录页请求静态 JSON 容易被鉴权拦截器误伤。
2. **`provideAppInitializer` 必须 `return translate.use(...)`**：
   - Angular 启动器会等待 `provideAppInitializer` 返回的 Observable/Promise 完成后才渲染根组件，保证首屏任何地方调用 `translate.instant()` 或 `| translate` 都不闪烁原始 Key。

### 3. 路由级「无闪烁懒加载」三件套原理
核心在 [with-page-translation.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/language/with-page-translation.ts)（仅 84 行），巧妙借用了 Angular **层级 DI（Hierarchical DI）** 与 **路由激活生命周期**：

1. **`providePageTranslation(prefix)`（挂在目标路由 `providers`）**：
   - 注册 `provideChildTranslateService(...)`：创建一个**路由级隔离的子 `TranslateService`**。组件注入 `TranslateService` 时优先查子服务（本页词条），查不到会自动向上回退到 Root 服务（全局词条 `button.*`、`common_error.*` 等）。
   - 注册 `provideEnvironmentInitializer(...)`：路由 `EnvironmentInjector` 一创建就立刻触发 `childTranslate.use(targetLang)`，把对应的 `Promise` 登记进全局单例 `PageTranslationCoordinator`。
   - 内置 `catchError(() => of(true))`：容错兜底，哪怕局部 JSON 404 也只打印 `console.warn`，绝不阻塞路由导致白屏。
2. **`withGlobalPageTranslation(routes)`（包在 `provideRouter` 外层）**：
   - 在所有业务路由外部自动套一层空路径父路由，统一挂载 `canActivateChild: [pageTranslationGuard]`。
3. **`pageTranslationGuard`**：
   - 在目标子组件激活渲染前执行 `inject(PageTranslationCoordinator).waitAll()`，等待所有在途的局部翻译 `Promise` 全部 resolve 后放行。

> **架构演进对比**：早期各应用曾各自维护局部 [src/app/common/helpers/with-page-translation.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/common/helpers/with-page-translation.ts)（基于路由 `resolve` 且强耦合各自应用的 `AppContext`）。重构后通过「`Coordinator` + 全局 `CanActivateChildFn`」下沉到 `qpson-ngx`，业务路由从样板代码收敛为一行声明式 `providePageTranslation('i18n/...')`。

### 4. 三大外围体系联动
- **UI 组件库联动**：[QpI18nService](file:///d:/project/ng2-qpson/projects/qp-ngx/src/lib/language/i18n.service.ts) 作为 Facade（外观服务），切换语言时同步更新 `NzI18nService.setLocale(languageIdMapToNz[lang])` 与 `TranslateService.use(lang)`。
- **HTTP 错误国际化**：[HttpErrorHandlerService](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/http-error-handler.service.ts#L139-L185) 结合 [HTTP_STATUS_MAP](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/http-error.type.ts#L21-L38)，自动把状态码 `0 / -1 / 404 / 504` 映射为 `common_error.*`，并自动合并各应用通过 `HTTP_ERROR_OPTIONS` 提供的全局参数（如 `supportmail`）做动态插值。
- **业务错误国际化**：[BusinessErrorHandlerService](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/business-error-handler.service.ts#L76-L97) 读取路由级 `BUSINESS_ERROR_CONFIG`，若错误码配置了 `languageKey` 且翻译存在，则将翻译结果对象直接覆盖到弹窗的 `title / message` 配置上。

---

## 五、当前仓库现状对比、真实踩坑与演进方向

> 面试时能够客观说出「当前线上项目的真实不一致点、踩过的坑、以及下一步优化思路」，极具资深工程师说服力。

### 1. 三个业务应用接入现状对比

| 维度 | `ng2-qpson-oem`（标杆） | `ng2-qp-market-network` | `ng2-pop-print` |
| :--- | :--- | :--- | :--- |
| 默认语言 (`AppContext`) | `zh_Hans` | `en_US` | `en_US` |
| Angular Locale 注册 | `registerLocaleData(zh)`（正确） | `registerLocaleData(zh_Hans)`（隐患） | `registerLocaleData(zh_Hans)`（隐患） |
| Ng-Zorro 初始化 | `LANGUAGE_ID_TO_NZ[AppContext.getLanguage()]`（动态） | `provideNzI18n(en_US)`（写死） | `provideNzI18n(en_US)`（写死） |
| `provideAppInitializer` | **`return translate.use(...)`**（真正阻塞） | 未 `return`（存在首屏闪烁风险） | 未 `return` 且写死 `'en_US'` |
| 路由级全局守卫 | 已接入 `withGlobalPageTranslation` | 已接入 `withGlobalPageTranslation` | 尚未包裹 `withGlobalPageTranslation` |
| `app-common.mjs` 含公共组件 | `common` + `composite-content-editor` + `photo-lib-list-oem` | 仅 `common` | 仅 `common` |

### 2. 五个真实踩坑点
1. **`registerLocaleData(zh)` 不可写成 `zh_Hans`**：`ng-zorro-antd` 的 `zh_CN` 内部依赖 Angular 注册的 `"zh"` locale 数据，如果引入 `locales/zh-Hans`，使用日期选择器时会直接报 `NG0701: Missing locale data for the locale "zh-cn"`。
2. **深层 `index.mjs` 少写 `../` 导致产物逃逸**：仓库里已真实遗留过历史错位目录（如 `projects/ng2-qpson-oem/pre-combine/i18n/product/public/...` 与 `projects/qpson-ngx/src/public/i18n/...`），每次改动脚本必须跑 `check-i18n-paths.mjs`。
3. **默认合并命令不做质检**：`merge-i18n-runner.mjs` 仅在显式传 `--strict` / `--duplicate` / `--missing` 时才运行质量校验（源码里的 `enableCheck` 变量目前未参与分支判断），容易漏掉重复 Key 或单语漏翻。
4. **`providePageTranslation` 的硬编码回退 `'zh'`**：`childTranslate.currentLang() || childTranslate.fallbackLang() || 'zh'`，如果宿主未配置 `fallbackLang` 为 `'zh_Hans'` 或 `'en_US'`，极端情况下会错误请求 `zh.json`。
5. **注意区分历史/废弃方案**：`qpson-ngx` 中的 [MultiLanguageService](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/service/language/multi-language.service.ts) 已标记 `@deprecated`；各应用残存的 `src/app/common/helpers/with-page-translation.ts` 已被公共库版本取代；[LanguageValueProxyService](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/proxy/language-value/language-value-proxy.config.ts) 是后端白标动态数据接口，不属于前端静态 UI 词条体系。

### 3. 下一步架构演进建议（面试加分项）
1. **统一底座封装**：在 `qpson-ngx` 抽离 `provideQpsonI18n()`，统一封装 `registerLocaleData(zh)`、`provideNzI18n`、`provideTranslateService`、`provideAppInitializer`（带 `return`），消除三应用配置漂移。
2. **运行时切换语言增强**：将 `AppContext.getLanguage()` 接入 `localStorage` / Cookie / URL 参数持久化；解决切换语言时已激活子路由的局部 `ChildTranslateService` 联动重载问题。
3. **CI/Git Hook 自动化门禁**：将 `check-i18n-paths.mjs` 与 `merge-i18n-runner --duplicate --missing` 接入 `pre-commit` 与 CI `prebuild` 阶段，杜绝改源忘合并或带病上线。
4. **TypeScript 类型安全**：在 `merge-i18n-runner.mjs` 生成 JSON 产物时顺带导出 `.d.ts` 词条 Key 联合类型，消除 `translate.instant('magic.key')` 的拼写隐患。

---

## 六、简历写法模板（按定位选用）

### 模板 A：精简版（放进项目核心职责，2 条 bullet）
- **Monorepo 多语言工程化体系**：基于 `@ngx-translate/core` 与 Node 预合并引擎构建「JSON5 分层维护 + 构建期按需聚合 + 路由级懒加载」国际化方案，实现公共组件库词条跨应用复用，将运行时请求收敛为「全局 1 次 + 路由级 1 次」，并落地重复 Key、空值占位、跨语言漏翻与路径逃逸四维静态质检。
- **无闪烁加载与全链路联动**：基于 Angular `provideChildTranslateService`、`provideEnvironmentInitializer` 与全局 `canActivateChild` 守卫设计路由级翻译协调机制，配合 `provideAppInitializer` 阻塞预加载与 `useHttpBackend: true` 旁路策略彻底消除首屏与切页 Key 闪烁，并打通 `ng-zorro-antd` Locale 及全局 HTTP/业务错误码多语言插值。

### 模板 B：专项亮点版（适合中高级前端岗位，STAR 结构）
- **项目背景**：多应用 Angular Monorepo（OEM / QPMN / Pop-Print）共用 `qpson-ngx` 业务组件库，面临单大语言包首屏体积膨胀、组件拆分引发运行时 HTTP 请求瀑布流、异步加载闪烁及多人协作易漏翻/Key 覆盖等问题。
- **架构落地**：
  1. **分层词条与构建期预合并**：采用 JSON5 按「跨应用公共库 / 应用全局 / 页面私有」分层维护并强制命名空间隔离；基于 Node 自动扫描调度器与 `@gradientedge/merge-jsonc` 实现按页面依赖静态拼装，内置叶子展平扫描、重复 Key 覆盖阻断（`--duplicate`）、跨语言并集差集漏翻拦截（`--missing`）及路径静态巡检脚本。
  2. **路由级无闪烁懒加载框架**：封装 `providePageTranslation` 与 `withGlobalPageTranslation`，借助 Angular 层级 DI 隔离页面词条作用域（未命中自动回退全局词条），通过全局单例 `PageTranslationCoordinator` 桥接 `provideEnvironmentInitializer` 与 `CanActivateChildFn` 守卫，实现多任务并发等待与 404 容错不阻塞。
  3. **全链路集成**：封装 `QpI18nService` 同步切换业务翻译与 `ng-zorro-antd` 语言包（解决 `zh_Hans` 与 `zh` Locale 冲突引发的 `NG0701` 异常）；对接 `HttpErrorHandlerService` / `BusinessErrorHandlerService` 实现错误码到多语言模板及动态参数的自动映射。

---

## 七、面试高频连环追问与标准回答思路

1. **为什么不用 `@angular/localize` 而选 `@ngx-translate/core`？**
   - 对比「编译期多产物构建 vs 运行时单产物热切换」，重点说明 Monorepo 多应用多语言下 CI 成本和无刷新切换诉求，并补充如何用预合并质检 + 启动/路由阻塞来补齐 `@ngx-translate` 的天然短板。
2. **`provideTranslateHttpLoader` 为什么要开 `useHttpBackend: true`？**
   - 绕过全局 `HttpInterceptor` 链，既避免静态 JSON 在未登录页被鉴权/错误拦截器误伤，又从结构上切断了 `errorInterceptor -> HttpErrorHandlerService -> TranslateService -> HttpClient -> errorInterceptor` 的循环依赖。
3. **路由懒加载局部翻译是怎么做到「既不闪烁、又不写重复样板代码、还不因 404 白屏」的？**
   - 完整讲清 `providePageTranslation`（`provideChildTranslateService` + `provideEnvironmentInitializer` 注册 Promise + `catchError(() => of(true))`）与顶层 `withGlobalPageTranslation`（`canActivateChild` 调 `coordinator.waitAll()`）的协作时序。
4. **公共组件词条在多个应用复用，怎么避免 Key 冲突和重复打包？**
   - 顶层强制组件蛇形命名空间；高频全站组件进 `app-common.mjs`（全局包），低频特定页面组件进页面 `index.mjs`（避免两边重复引入）；合并期开启 `--duplicate` 精确报错冲突来源文件。
5. **切换语言时遇到过什么真实的框架坑？**
   - 讲 `registerLocaleData(zh)` vs `zh_Hans` 导致 `ng-zorro` 日期组件抛 `NG0701`，以及 `provideAppInitializer` 忘记 `return` 导致首屏异步不阻塞而闪 Key，细节越真实越有杀伤力。
6. **如果由你主导下一版重构，会怎么演进？**
   - 给出「抽离公共 `provideQpsonI18n()` 消除三应用配置漂移 + 持久化与子路由切语联动 + 合并质检接入 Git Hook/CI + 自动生成 `.d.ts` Key 类型安全」四点演进规划。

---

## 八、2 小时动手吃透清单

1. **读源码**：结合 [qpson-i18n-source-walkthrough.md](file:///D:/project/me/支付/qpson-i18n-source-walkthrough.md) 逐行读完 5 个核心文件（总计不到 500 行）。
2. **做实验**（在 `ng2-qpson` 根目录执行，改完用 `git checkout` 还原）：
   ```cmd
   node .agents/skills/qpson-i18n/scripts/check-i18n-paths.mjs
   npm run debug:qpson-oem,i18n:strict
   ```
   尝试故意删掉某个 `en_US.json5` 中的一个 Key，再执行 `npm run debug:qpson-oem,i18n:missing` 观察中断报错。
3. **抓包验证**：启动 `ng2-qpson-oem`，打开 DevTools Network 面板，确认首屏先请求 `i18n/zh_Hans.json`，跳转 `/full-random-card` 时再按需加载该页专属 JSON，且页面无任何 Key 闪烁。
4. **白板复述**：对照 [qpson-i18n-diagrams.md](file:///D:/project/me/支付/qpson-i18n-diagrams.md) 的架构图与时序图，在 2 分钟内脱稿讲清楚整套链路。
