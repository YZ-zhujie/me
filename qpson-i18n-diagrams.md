# `ng2-qpson` 多语言（i18n）Mermaid 架构图与时序图全集

> 本文沉淀了 `ng2-qpson` 多语言体系的 **7 张核心 Mermaid 图**，可直接复制到个人技术文档、架构评审 PPT 或面试白板笔记中使用。每张图下方均附有 **「关键要点」** 与 **「面试 30 秒口述话术」**。
>
> **配套文档**：
> - 全景理解与简历指南：[qpson-i18n-study-and-resume.md](file:///D:/project/me/支付/qpson-i18n-study-and-resume.md)
> - 核心源码逐行精读：[qpson-i18n-source-walkthrough.md](file:///D:/project/me/支付/qpson-i18n-source-walkthrough.md)

---

## 图 1：Monorepo 多语言全景四层架构图

展示构建前工具链、通用基础库、业务公共库与宿主业务应用之间的依赖方向与职责边界。

```mermaid
flowchart TB
    subgraph ToolLayer["1. 构建前工具链层 (仓库根 & .agents)"]
        CLI["package.json npm scripts\n--strict / --duplicate / --missing"]
        Runner["merge-i18n-runner.mjs\n合并引擎 + 质检引擎"]
        PathCheck["check-i18n-paths.mjs\n相对路径与落点巡检"]
    end

    subgraph BaseLib["2. 通用基础库层 (qp-ngx / qp-nzx)"]
        QpI18n["QpI18nService\n双端语言切换外观"]
        NzMap["LANGUAGE_ID_TO_NZ\nen_US / zh_Hans 映射表"]
    end

    subgraph BizLib["3. 业务公共库层 (qpson-ngx)"]
        SharedSrc["src/pre-combine/i18n/\ncommon / component / library"]
        PageTrans["with-page-translation.ts\nCoordinator + Guard + Provider"]
        ErrAdapters["HttpErrorHandlerService\nBusinessErrorHandlerService"]
    end

    subgraph HostApp["4. 业务宿主应用层 (oem / qpmn / pop-print)"]
        PreCombine["pre-combine/\nindex.mjs + app-common.mjs + 页面 index.mjs"]
        PublicOut["public/i18n/**/*.json\n构建前静态产物"]
        AppConfig["app.config.ts\n根 TranslateService + AppInitializer + Locale"]
        AppRoutes["app.routes.ts\nwithGlobalPageTranslation + providePageTranslation"]
        Pages["业务组件 / 模板\nTranslatePipe / TranslateDirective / instant()"]
    end

    CLI --> PreCombine
    Runner --> PreCombine
    SharedSrc --> PreCombine
    PathCheck -.静态校验.-> PreCombine
    PreCombine --> PublicOut

    PublicOut -->|HTTP 静态加载| AppConfig
    PublicOut -->|路由级按需加载| AppRoutes

    PageTrans --> AppConfig
    PageTrans --> AppRoutes
    QpI18n --> AppConfig
    NzMap --> AppConfig
    ErrAdapters --> AppConfig

    AppConfig --> Pages
    AppRoutes --> Pages
```

- **面试口述要点**：强调「四层单向依赖」——公共词条和路由懒加载框架都沉淀在公共库，业务应用只负责按需编排和挂载，做到一套机制同时支撑 OEM / QPMN / Pop-Print 三个站点。

---

## 图 2：源词条（JSON5）到静态产物（JSON）聚合拓扑图

直观展示「开发态按组件/领域拆细」如何通过 `pre-combine` 合并成「运行态全局 1 包 + 页面 1 包」。

```mermaid
flowchart LR
    subgraph Shared["公共词条源 (qpson-ngx/src/pre-combine/i18n)"]
        SC["common/*.json5\ncommon / common_error"]
        SComp1["component/composite-content-editor\ncomposite_content_editor"]
        SComp2["component/composite-preview\ncomposite_preview"]
        SComp3["component/photo-lib-list-oem\nphoto_lib_list"]
        SComp4["component/random-card-rule-editor\n扁平 Key 特例"]
        SLib["library/*\nfile_library / file_preview / folder / move_file"]
    end

    subgraph AppSrc["应用内词条源 (ng2-qpson-oem/pre-combine/i18n)"]
        ABase["app / button / form\napp / button / select / validation"]
        APage["oem-full-random-card-editor\n页面主词条 + 子组件词条"]
    end

    subgraph Scripts["预合并脚本"]
        MGlobal["app-common.mjs"]
        MLib["i18n/library/index.mjs"]
        MPage["oem-full-random-card-editor/index.mjs"]
    end

    subgraph Artifacts["静态产物 (public/i18n/)"]
        OutGlobal["public/i18n/{lang}.json\n全局包 (首屏加载 1 次)"]
        OutLib["public/i18n/library/file-library/{lang}.json\n文件库领域包"]
        OutPage["public/i18n/.../oem-full-random-card-editor/{lang}.json\n复杂编辑页独立包 (进页加载 1 次)"]
    end

    ABase --> MGlobal
    SC --> MGlobal
    SComp1 --> MGlobal
    SComp3 --> MGlobal
    MGlobal --> OutGlobal

    SLib --> MLib
    MLib --> OutLib

    APage --> MPage
    SComp1 --> MPage
    SComp2 --> MPage
    SComp4 --> MPage
    SLib --> MPage
    MPage --> OutPage
```

- **关键注意点**：图中能一眼看出 `composite-content-editor` 同时进了 `app-common.mjs` 和页面 `index.mjs`——这是实际代码里的冗余点，复盘时可主动指出「已在全局包合入的高频组件无需在页面脚本重复引入」。

---

## 图 3：预合并与质量门禁引擎流程图（`merge-i18n-runner.mjs`）

拆解命令行触发合并后，脚本扫描、叶子展平、重复检测、落盘与跨语言漏翻对账的完整执行流。

```mermaid
flowchart TD
    Start(["执行 npm run debug:app,i18n[:strict|:duplicate|:missing]"]) --> Scan["pre-combine/index.mjs\n递归扫描全部非自身 *.mjs 并排序"]
    Scan --> LoopScript{"逐个 import 执行脚本"}
    LoopScript -->|每个脚本调用 runMerge| InitLang["初始化 langKeyMap = {}"]
    InitLang --> LoopLang{"遍历 languages\n[en_US, zh_Hans]"}

    LoopLang --> Resolve["解析 inputs 路径\n过滤不存在文件并转相对路径"]
    Resolve --> EmptyCheck{"safeInputs 为空?"}
    EmptyCheck -->|是| SkipWarn["打印警告并跳过该语言"] --> LoopLang
    EmptyCheck -->|否| NeedCheck{"开启 --strict 或 --duplicate?"}

    NeedCheck -->|否| Merge["调用 mergeJsonc 深度合并\n后者覆盖前者 / arrayMerge: replace"]
    NeedCheck -->|是| Analyze["analyzeLanguageKeys\nparseJson5 + extractLeafEntries 展平叶子路径"]

    Analyze --> CheckEmpty{"存在空值占位 Key?"}
    CheckEmpty -->|是且开启 --missing| FailEmpty(["抛错中断合并"])
    CheckEmpty -->|否或仅警告| CheckDup{"存在同语言重复 Key?"}

    CheckDup -->|是且开启 --duplicate| FailDup(["抛错中断合并"])
    CheckDup -->|否或仅警告| Merge

    Merge --> WriteOut["mkdirSync + 写入 public/i18n/.../{lang}.json"]
    WriteOut --> LoopLang

    LoopLang -->|全部语言处理完毕| NeedCross{"开启 --strict 或 --missing?"}
    NeedCross -->|否| Done(["脚本完成"])
    NeedCross -->|是| CrossCheck["checkMissingTranslations\n求所有语言 validKeys 并集 unionKeys\n逐语言求差集"]

    CrossCheck --> HasMissing{"存在缺失 Key 且开启 --missing?"}
    HasMissing -->|是| FailMissing(["抛错中断构建"])
    HasMissing -->|否| Done
```

- **面试口述要点**：用「**展平叶子路径 + Map 查重 + 集合并集差集对账**」三个数据结构关键词，15 秒就能把质检引擎的核心算法讲透。

---

## 图 4：应用启动首屏无闪烁预加载时序图

展示 `ng2-qpson-oem` 应用启动时，Angular Locale、Ng-Zorro、`TranslateService` 与 `HttpBackend` 的协同启动顺序。

```mermaid
sequenceDiagram
    autonumber
    participant Boot as Angular Bootstrap
    participant Locale as registerLocaleData & NzI18n
    participant Init as provideAppInitializer
    participant TS as Root TranslateService
    participant Loader as TranslateHttpLoader (useHttpBackend: true)
    participant Net as 静态资源 public/i18n/
    participant RootCmp as AppComponent 首屏渲染

    Boot->>Locale: 模块加载阶段 registerLocaleData(en) & registerLocaleData(zh)
    Boot->>Locale: provideNzI18n(LANGUAGE_ID_TO_NZ[AppContext.getLanguage()])
    Boot->>Init: 执行所有 AppInitializer
    Init->>TS: addLangs(['en_US', 'zh_Hans'])
    Init->>TS: setFallbackLang(lang)
    Init->>TS: return translate.use(lang)
    Note over Boot,Init: 返回 Observable 使 Angular 阻塞启动等待首包就绪
    TS->>Loader: getTranslation('zh_Hans')
    Loader->>Net: GET i18n/zh_Hans.json (直连 HttpBackend，绕过业务拦截器)
    Net-->>Loader: 200 OK (全局词条 JSON)
    Loader-->>TS: 写入 Root 翻译缓存并 emit
    TS-->>Init: Observable 发出首个值
    Init-->>Boot: 初始化完成放行
    Boot->>RootCmp: 渲染根组件 (translate.instant 与管道均零闪烁)
```

- **对比坑点**：如果 `provideAppInitializer` 里忘了写 `return`（例如当前 `ng2-qp-market-network` 和 `ng2-pop-print` 中的写法），第 6 步不会阻塞第 12 步，页面会在 JSON 返回前先渲染，出现原始 Key 闪烁。

---

## 图 5：路由级局部翻译「无闪烁懒加载」核心时序图

这是整套多语言架构**含金量最高**的一张时序图，对应 [with-page-translation.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/language/with-page-translation.ts)。

```mermaid
sequenceDiagram
    autonumber
    participant Router as Angular Router
    participant Shell as 顶层壳路由 (withGlobalPageTranslation)
    participant Guard as pageTranslationGuard (CanActivateChildFn)
    participant EnvInj as 子路由 EnvironmentInjector
    participant EnvInit as provideEnvironmentInitializer
    participant ChildTS as Child TranslateService
    participant Coord as PageTranslationCoordinator (Root 单例)
    participant Net as 静态资源 (HttpBackend)
    participant Page as 业务页面组件

    Router->>Shell: 导航至 /full-random-card
    Router->>EnvInj: 为目标路由创建独立 EnvironmentInjector
    EnvInj->>ChildTS: 实例化 provideChildTranslateService (继承 Root 全局词条)
    EnvInj->>EnvInit: 同步执行路由环境初始化器
    EnvInit->>ChildTS: childTranslate.use(currentLang || fallbackLang || 'zh')
    ChildTS->>Net: GET i18n/.../oem-full-random-card-editor/zh_Hans.json
    EnvInit->>Coord: coordinator.register(loadTaskPromise)
    Note over Coord: pendingLoads.add(task)，并在 task.finally() 自动清理

    Shell->>Guard: 激活子路由前触发 canActivateChild
    Guard->>Coord: await coordinator.waitAll()
    Note over Guard,Coord: 等待所有已注册的局部翻译 Promise 完成

    alt 静态 JSON 加载成功
        Net-->>ChildTS: 200 OK (写入本页局部词条表)
        ChildTS-->>Coord: loadTaskPromise resolve(true)
    else 静态 JSON 404 或网络异常
        Net-->>ChildTS: Error
        ChildTS-->>Coord: catchError 捕获并打印 warn，兜底 resolve(true)
    end

    Coord-->>Guard: waitAll() 返回 true
    Guard-->>Router: 允许激活子路由
    Router->>Page: 实例化并渲染页面组件 (本页词条与全局词条均已就绪)
```

- **面试口述要点**：重点解释「为什么不用每个路由都写 `resolve`」——因为通过全局单例 `PageTranslationCoordinator` 把**分散在子路由的注册动作**与**收敛在根路由的阻塞守卫**解耦了，业务路由只需要一行 `providePageTranslation('i18n/...')`，同时还天然支持嵌套多级路由并发等待。

---

## 图 6：运行时多级 DI 词条查找链与动态语言切换联动图

展示组件内翻译 Key 的「就近查找 + 向上兜底」机制，以及点击语言切换器后的双端同步流程。

```mermaid
flowchart TB
    subgraph Trigger["用户操作: LanguageSwitchComponent"]
        Btn["点击切换按钮 (en_US / zh_Hans)"]
        Facade["QpI18nService.changeLanguage(lang)"]
    end

    subgraph DualSync["双端同步更新"]
        NzI18n["NzI18nService.setLocale(languageIdMapToNz[lang])\n更新 Ant Design 日期/分页/空态等内置文案"]
        RootTS["Root TranslateService.use(lang)\n加载并切换全局包 i18n/{lang}.json"]
    end

    subgraph Lookup["组件运行期词条查找链 (Hierarchical DI)"]
        Cmp["业务页面组件\n{{ 'key' | translate }} / translate.instant('key')"]
        ChildTS["Route Child TranslateService\n查找本页局部词条表"]
        HitChild{"命中局部 Key?"}
        RootLookup["回退查找 Root TranslateService\n全局词条表 (button / common / validation / common_error)"]
        HitRoot{"命中全局 Key?"}
        DoneText["返回插值后的目标文案"]
        FallbackKey["返回原始 Key 字符串 (兜底不崩)"]
    end

    Btn --> Facade
    Facade --> NzI18n
    Facade --> RootTS

    Cmp --> ChildTS
    ChildTS --> HitChild
    HitChild -->|是| DoneText
    HitChild -->|否| RootLookup
    RootLookup --> HitRoot
    HitRoot -->|是| DoneText
    HitRoot -->|否| FallbackKey
```

- **面试延伸点**：画完这张图后可以主动补充一个深入思考——当页面停留在已激活的子路由上，点击 `QpI18nService.changeLanguage()` 切换语言时，如何确保子路由的 `Child TranslateService` 也同步切到新语言？（答：可利用 `@ngx-translate` 的 `extend: true` 配置或监听 Root `onLangChange` 触发子服务同步 `use(newLang)`，目前项目中 `QpI18nService` 仅监听打印了 `onLangChange`，这是后续可优化的真实点。）

---

## 图 7：全局 HTTP / 业务错误体系多语言联动流程图

展示后端接口异常如何经过拦截器与错误处理器，最终变成带动态参数的国际化弹窗/通知。

```mermaid
flowchart LR
    API["业务 API 请求失败"] --> Inter["errorInterceptor"]
    Inter -->|HTTP 协议错误| HttpErr["HttpErrorHandlerService.handleError()"]
    Inter -->|业务状态错误| BizErr["BusinessErrorHandlerService.handleError()"]

    subgraph HttpPipe["HTTP 错误国际化管道"]
        Map["查 HTTP_STATUS_MAP\n0/-1 -> network_unavailable\n404 -> system_error\n504 -> network_connection_timeout"]
        Opts["合并 HTTP_ERROR_OPTIONS.globalParams\n如 supportmail + status"]
        HTrans["translate.instant(titleKey / contentKey, params)"]
        HNotice["QpNotificationService.error()"]
        Map --> Opts --> HTrans --> HNotice
    end

    subgraph BizPipe["业务错误国际化管道"]
        BCfg["查路由级 BUSINESS_ERROR_CONFIG[error.code]"]
        HasKey{"存在 languageKey 且翻译命中?"}
        BTrans["translate.instant(config.languageKey)\n覆盖 title / message 等字段"]
        BDefault["使用默认配置或后端 error.message"]
        BNotice["QpNotificationService.template()"]
        BCfg --> HasKey
        HasKey -->|是| BTrans --> BNotice
        HasKey -->|否| BDefault --> BNotice
    end

    HttpErr --> Map
    BizErr --> BCfg
```

- **面试口述要点**：通过 `HTTP_ERROR_OPTIONS` 注入应用级参数（如 `supportmail`），让公共库 `qpson-ngx` 的同一套 `common_error` 词条模板在 OEM、QPMN、Pop-Print 三个不同品牌站点里自动渲染各自专属的客服邮箱，实现了「模板下沉共享，品牌参数上层注入」。
