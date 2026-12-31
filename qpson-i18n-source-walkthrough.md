# `ng2-qpson` 多语言（i18n）核心源码逐行精读笔记

> 本文对 `ng2-qpson` 多语言体系中最核心的 **6 个源码模块** 进行逐行拆解，重点标注 **设计意图、关键代码细节、隐藏边界条件与可改进点**，帮你把“知道大概原理”升级为“能精确讲出代码实现”。
>
> **配套文档**：
> - 全景理解与简历指南：[qpson-i18n-study-and-resume.md](file:///D:/project/me/支付/qpson-i18n-study-and-resume.md)
> - 架构图与时序图集：[qpson-i18n-diagrams.md](file:///D:/project/me/支付/qpson-i18n-diagrams.md)

---

## 模块一：路由级无闪烁懒加载核心 —— `with-page-translation.ts`

- **源码位置**：[projects/qpson-ngx/src/lib/language/with-page-translation.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/language/with-page-translation.ts)（全文件仅 84 行，面试必背级核心代码）

### 1. 全局异步状态协调器（L14–L30）

```ts
@Injectable({ providedIn: 'root' })
class PageTranslationCoordinator {
  private pendingLoads = new Set<Promise<unknown>>();

  register(task: Promise<unknown>): void {
    this.pendingLoads.add(task);
    // 无论成功或失败，任务一结束就自动清理自身
    task.finally(() => this.pendingLoads.delete(task));
  }

  async waitAll(): Promise<boolean> {
    if (this.pendingLoads.size === 0) return true;
    await Promise.all(Array.from(this.pendingLoads));
    return true;
  }
}
```

- **逐行精读**：
  - `providedIn: 'root'`：刻意设为**根单例**且不 `export`（模块私有类），充当「下层子路由初始化器」和「顶层路由守卫」之间的唯一桥梁。
  - `Set<Promise<unknown>>`：支持同一导航周期内存在**多级嵌套路由**同时注册各自局部翻译（例如父布局路由 + 子页面路由各自挂了一个 `providePageTranslation`），`waitAll()` 会用 `Promise.all` 并发等待它们全部结束。
  - `task.finally(() => this.pendingLoads.delete(task))`：非常关键的内存防泄漏写法，保证任务无论成功还是失败都会自动移除，不会让陈旧 Promise 滞留在集合中。
  - `if (this.pendingLoads.size === 0) return true`：快速通道，对没有局部翻译的普通路由零额外开销。

### 2. 业务路由提供者工厂（L36–L64）

```ts
export function providePageTranslation(prefix: string): EnvironmentProviders {
  return makeEnvironmentProviders([
    provideChildTranslateService({
      loader: provideTranslateHttpLoader({
        prefix,
        useHttpBackend: true,
      }),
    }),
    provideEnvironmentInitializer(() => {
      const childTranslate = inject(TranslateService);
      const coordinator = inject(PageTranslationCoordinator);
      const targetLang = childTranslate.currentLang() || childTranslate.fallbackLang() || 'zh';

      const loadTask = firstValueFrom(
        childTranslate.use(targetLang).pipe(
          map(() => true),
          catchError((err) => {
            console.warn(`[i18n] 局部翻译加载失败 (${prefix}${targetLang}.json):`, err);
            return of(true);
          }),
        ),
      );

      coordinator.register(loadTask);
    }),
  ]);
}
```

- **逐行精读**：
  - `makeEnvironmentProviders([...])`：Angular 现代 standalone API，强类型约束该函数**只能**用于路由级或应用级 `EnvironmentInjector` 的 `providers`，不能误放进组件 `providers` 数组（编译期就能报错防误用）。
  - `provideChildTranslateService`：在当前路由作用域创建一个**子 `TranslateService` 实例**，使用独立的 `HttpLoader` 加载 `prefix + targetLang + '.json'`；同时利用 `@ngx-translate` 机制自动继承父级（Root）词条表。
  - `useHttpBackend: true`：直接走底层 `HttpBackend`，完全跳过全局业务拦截器，杜绝循环依赖和鉴权拦截。
  - `provideEnvironmentInitializer`：取代早期 `ENVIRONMENT_INITIALIZER` Token 的新 API。路由 `EnvironmentInjector` 实例化时会自动执行该回调：
    - `inject(TranslateService)` 注入的是**当前路由刚刚创建的 Child 实例**（就近注入原则）。
    - `inject(PageTranslationCoordinator)` 向上查找到 **Root 单例协调器**。
    - `firstValueFrom(...)` 将 RxJS Observable 转为 Promise 注册给协调器。
    - `catchError(() => of(true))`：关键容错设计——即使静态 JSON 文件丢了（404）或网络抖动，也转为成功信号，避免路由永久卡死白屏。
- **隐藏坑点（L47）**：
  - `const targetLang = childTranslate.currentLang() || childTranslate.fallbackLang() || 'zh';`
  - 注意兜底硬编码的是 `'zh'`，而项目实际文件名是 `zh_Hans.json` / `en_US.json`。因此宿主应用务必在 `app.config.ts` 中正确配置 `fallbackLang` 并完成初始化，否则一旦前两项为空会错请求 `zh.json`。

### 3. 全局路由守卫与包装函数（L69–L84）

```ts
export const pageTranslationGuard: CanActivateChildFn = () => {
  return inject(PageTranslationCoordinator).waitAll();
};

export function withGlobalPageTranslation(routes: Routes): Routes {
  return [
    {
      path: '',
      canActivateChild: [pageTranslationGuard],
      children: routes,
    },
  ];
}
```

- **逐行精读**：
  - `withGlobalPageTranslation(routes)`：在 `app.config.ts` 的 `provideRouter(withGlobalPageTranslation(routes))` 中包裹一次即可生效。
  - **为什么用 `canActivateChild` 而不是在每个路由写 `resolve`？**
    - 对比旧文件 [projects/ng2-qpson-oem/src/app/common/helpers/with-page-translation.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/common/helpers/with-page-translation.ts#L1-L35)：旧方案要求把 `providers` 和 `resolve` 展开进每一个路由对象，且强依赖应用私有 `AppContext.getLanguage()`，无法抽到公共库。
    - 新方案通过顶层无路径壳路由的 `canActivateChild` 统一拦截所有子路由激活，配合 `PageTranslationCoordinator`，业务路由只需写 `providers: [providePageTranslation('i18n/...')]`，极简且零耦合。

---

## 模块二：构建前合并与质检引擎 —— `merge-i18n-runner.mjs`

- **源码位置**：[merge-i18n-runner.mjs](file:///d:/project/ng2-qpson/merge-i18n-runner.mjs)（248 行）

### 1. 基础配置与 CLI / 环境变量开关（L8–L22）

```js
export const baseMergeParams = {
  indent: 2,
  pretty: true,
  arrayMerge: 'replace',
  quiet: true,
};

const argv = process.argv.slice(2);
const isGlobalStrict = argv.includes('--strict') || process.env.I18N_STRICT === 'true';
const isCheckDisabled = argv.includes('--no-check') || process.env.I18N_CHECK === 'false';
const isCheckDuplicate = argv.includes('--duplicate') || process.env.I18N_DUPLICATE === 'true';
const isCheckMissing = argv.includes('--missing') || process.env.I18N_MISSING === 'true';

const supportLanguages = ['en_US', 'zh_Hans'];
```

- **设计细节**：
  - 同时支持 **命令行参数**（本地开发方便）与 **环境变量**（CI/CD 流水线方便）。
  - `arrayMerge: 'replace'`：如果词条里有数组，后文件直接整体替换前文件数组，而不是拼接造成重复项。
- **源码细节发现**：
  - `isCheckDisabled` / `enableCheck` 在 L143 解构后**实际上没有在后续条件分支里使用**；当前决定是否执行质检的真正条件是 L182 的 `if (strictDuplicate || isGlobalStrict)` 和 L245 的 `if (strictMissing || isGlobalStrict)`。
  - **额外注意一个微妙的逻辑关联（L182 vs L245）**：
    - 观察 L182：`langKeyMap[lang] = allValidKeys;` 只有在 `if (strictDuplicate || isGlobalStrict)` 块内才被赋值！
    - 如果用户**只传 `--missing` 而没传 `--strict` 或 `--duplicate`**，`langKeyMap[lang]` 会一直保持空 `Set()`，导致 L245 的 `checkMissingTranslations` 里 `unionKeys` 为空，实际上不会检出缺失 Key！
    - **结论与优化点**：在源码中应该把 L182 的条件改为 `if (strictDuplicate || strictMissing || isGlobalStrict)`（在面试中说出这种读源码发现的真实逻辑缺陷，会非常惊艳！）。

### 2. JSON5 解析与叶子路径展平（L38–L62）

```js
function parseJson5(content) {
  return new Function(`return (${content})`)();
}

function extractLeafEntries(obj, prefix = '', result = { validKeys: [], emptyKeys: [] }) {
  if (obj && typeof obj === 'object' && !Array.isArray(obj)) {
    for (const [k, v] of Object.entries(obj)) {
      const fullKey = prefix ? `${prefix}.${k}` : k;
      extractLeafEntries(v, fullKey, result);
    }
  } else if (prefix) {
    const isEmpty = obj === null || obj === undefined || (typeof obj === 'string' && obj.trim() === '');
    if (isEmpty) {
      result.emptyKeys.push(prefix);
    } else {
      result.validKeys.push(prefix);
    }
  }
  return result;
}
```

- **逐行精读**：
  - `parseJson5`：轻量零额外依赖地利用 JS 表达式求值解析 JSON5（支持注释、单引号、无引号 Key、尾随逗号）。*安全角度思考：仅适用于受信任的本地构建期代码仓库，若用于不可信输入应替换为 `json5` 库解析。*
  - `extractLeafEntries`：核心递归算法。遇到普通对象继续下钻并用 `.` 拼接路径；遇到叶子值（字符串、数字、布尔、数组或 null）停止下钻，并按 `isEmpty` 分类收集到 `validKeys` 或 `emptyKeys`。

### 3. 单语言查重与空值检测（L67–L102）

```js
function analyzeLanguageKeys(relFiles, cwd) {
  const seen = new Map(); // key -> 首次出现的文件路径
  const duplicates = [];
  const emptyEntries = [];
  const validKeys = new Set();
  // ...逐个文件解析并检查 seen.has(key)
}
```

- **设计亮点**：
  - 用 `Map` 记录 `key -> firstFile`，发现冲突时不仅报“有重复 Key”，还能精准打印树形定位：`首次定义: xxx.json5` vs `冲突覆盖: yyy.json5`，极大降低排查成本。
  - 空值也会写入 `seen`，确保如果后文件用有效值覆盖了前文件的空值，既能报告空值占位又能识别重复定义。

### 4. 跨语言并集差集漏翻检测（L107–L135）

```js
function checkMissingTranslations(moduleName, langKeyMap, strictMissing = false) {
  const langs = Object.keys(langKeyMap);
  if (langs.length < 2) return;

  const unionKeys = new Set();
  for (const keySet of Object.values(langKeyMap)) {
    for (const key of keySet) unionKeys.add(key);
  }

  for (const lang of langs) {
    const currentSet = langKeyMap[lang];
    const missingKeys = [...unionKeys].filter((k) => !currentSet.has(k));
    // ...输出缺失列表，strictMissing 为 true 时 throw Error
  }
}
```

- **设计亮点**：
  - 不是「拿英文当基准去比中文」（那样中文多加了英文没加就查不出来），而是**取所有语言有效 Key 的并集 `unionKeys`**，再对每种语言双向求差集。无论漏翻的是英文、中文还是未来新增的第三种语言，都能 100% 检出。

### 5. `runMerge` 路径解析与 `mtime` 缓存注释（L148–L242）

- `HERE = path.dirname(fileURLToPath(callerUrl))`：巧妙利用 ESM 的 `import.meta.url`，让子脚本不管从哪个工作目录执行，相对路径永远锚定在子脚本自身所在目录。
- `projectRelDir`（L155–L161）：自动识别 `projects/<app>` 作为默认 `PROJECT_DIR`，当子脚本省略 `out` 时自动输出到 `projects/<app>/public/i18n/${MODULE}/${lang}.json`。
- L215–L222 有一段被注释掉的 `fs.utimesSync` 代码，注释解释了一个很经典的工程坑：`@gradientedge/merge-jsonc` 会对比输入文件和输出文件的 `mtime`（修改时间），当通过 `git checkout` 回退代码时，旧源文件 `mtime` 可能早于现有输出 JSON，会被误判为 `up_to_date` 而跳过合并。

---

## 模块三：应用调度入口 —— `pre-combine/index.mjs`

- **源码位置**：[projects/ng2-qpson-oem/pre-combine/index.mjs](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/pre-combine/index.mjs)（41 行）

```js
const scripts = findAllMjsFiles(currentDir).sort();

for (const fullPath of scripts) {
  const mod = await import(pathToFileURL(fullPath).href);
  if (typeof mod.default === 'function') {
    await mod.default();
  }
}
```

- **逐行精读**：
  - `fullPath !== currentFile`：排除自身防止无限递归。
  - `.sort()`：按字典序稳定排序，保证在不同操作系统（Windows / Linux）下执行顺序一致。
  - `pathToFileURL(fullPath).href`：**Windows 兼容性关键细节**——Node ESM 的动态 `import()` 在 Windows 上不接受 `D:\...` 盘符绝对路径，必须转为 `file:///D:/...` URL。
  - 兼容两种子脚本写法：顶层直接执行 `runMerge(...)`（当前项目主流）或导出 `export default async function() {}`。

---

## 模块四：应用根初始化 —— `app.config.ts`

- **源码位置**：[projects/ng2-qpson-oem/src/app/app.config.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/app.config.ts#L34-L86)

```ts
registerLocaleData(en);
// 这里如果使用zh_Hans，会导致ng-zorro的Date组件找不到locale而无法使用(NG0701: Missing locale data for the locale "zh-cn".)
registerLocaleData(zh);

// ...
provideRouter(
  withGlobalPageTranslation(routes),
  withComponentInputBinding(),
  withInMemoryScrolling({ scrollPositionRestoration: 'enabled' }),
),
provideNzI18n(LANGUAGE_ID_TO_NZ[AppContext.getLanguage()]),

provideTranslateService({
  lang: 'zh_Hans',
  fallbackLang: 'zh_Hans',
  loader: provideTranslateHttpLoader({
    resources: [{ prefix: 'i18n/', suffix: '.json' }],
    useHttpBackend: true,
  }),
}),
provideAppInitializer(() => {
  const translate = inject(TranslateService);
  translate.addLangs(AppContext.supportLanguages);
  translate.setFallbackLang(AppContext.getLanguage());
  // 在应用启动前完成关键语言的加载，杜绝 Key 闪烁
  return translate.use(AppContext.getLanguage());
}),
```

- **关键点对照（与 `ng2-qp-market-network` / `ng2-pop-print` 对比）**：
  1. `registerLocaleData(zh)` 是避坑 `NG0701` 的正确姿势，另两个应用里目前仍是 `zh_Hans`（潜在 Bug）。
  2. `provideAppInitializer` 必须 **`return`** `translate.use(...)` 才会让 Angular 等待异步加载完成；另两个应用里少了 `return`，存在首屏闪烁风险。
  3. `HTTP_ERROR_OPTIONS`（L114–L121）将 `AppContext.supportEmail` 作为 `globalParams.supportmail` 注入，供全局错误翻译模板 `{{supportmail}}` 自动填充。

---

## 模块五：语言切换与 UI 库联动 —— `QpI18nService` & `language-id-map.ts`

- **源码位置**：
  - [projects/qp-ngx/src/lib/language/i18n.service.ts](file:///d:/project/ng2-qpson/projects/qp-ngx/src/lib/language/i18n.service.ts)（41 行）
  - [projects/qp-nzx/src/lib/core/i18n/language-id-map.ts](file:///d:/project/ng2-qpson/projects/qp-nzx/src/lib/core/i18n/language-id-map.ts)（17 行）
  - 消费组件：[language-switch.component.ts](file:///d:/project/ng2-qpson/projects/ng2-qpson-oem/src/app/common/components/language-switch/language-switch.component.ts)（40 行）

```ts
export type SupportLanguageLocalId = 'en_US' | 'zh_Hans';

const languageIdMapToNz: Record<SupportLanguageLocalId, any> = {
  en_US: en_US,
  zh_Hans: zh_CN,
};

@Injectable({ providedIn: 'root' })
export class QpI18nService {
  private translate = inject(TranslateService);
  private nzI18nService = inject(NzI18nService);

  changeLanguage(lang: SupportLanguageLocalId) {
    if (lang == this.currentLanguage()) return;
    this.nzI18nService.setLocale(languageIdMapToNz[lang]);
    this.translate.use(lang);
  }

  currentLanguage(): SupportLanguageLocalId {
    return this.translate.currentLang() as SupportLanguageLocalId;
  }
}
```

- **逐行精读与可优化点**：
  - **优点**：外观模式（Facade），业务按钮只需调 `i18nService.changeLanguage(lang)`，不用关心底层还要同步切 `NzI18nService`；前置 `if (lang == this.currentLanguage()) return` 避免重复触发无意义重载。
  - **可优化点**：
    1. `languageIdMapToNz` 在 `qp-ngx` 中重复定义了一份，且类型为 `any`，可复用 `qp-nzx` 里的强类型 `LANGUAGE_ID_TO_NZ`（注意 `qp-ngx` 与 `qp-nzx` 依赖方向）。
    2. 切换后尚未持久化到 `localStorage`，刷新页面后会回到 `AppContext.getLanguage()` 的默认值。
    3. 当前在 `LanguageSwitchComponent` 中用 `translate.getCurrentLang()` 判断高亮按钮，在 Angular Signal 化改造中可优先读取响应式信号 `translate.currentLang()`。

---

## 模块六：错误处理多语言与路径巡检脚本

### 1. HTTP 错误多语言（[http-error-handler.service.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/http-error-handler.service.ts#L139-L185)）

```ts
const defaultCfg = this.DEFAULT_ERROR_MAP[response.status];
const externalCfg = this.options?.statusConfigs?.[response.status];
const rawGlobal = this.options?.globalParams;
const resolvedGlobalParams = typeof rawGlobal === 'function' ? rawGlobal() : rawGlobal || {};

const baseParams = { status: response.status, ...resolvedGlobalParams };
const config = defaultCfg || externalCfg ? { ...defaultCfg, ...externalCfg } : undefined;

if (config) {
  const titleParams = { ...baseParams, ...config.getTitleParams?.(response) };
  const contentParams = { ...baseParams, ...config.getContentParams?.(response) };
  title = this.translate.instant(config.titleKey, titleParams);
  content = this.translate.instant(config.contentKey, contentParams);
}
```

- **设计亮点**：**三层配置合并（默认映射 + 应用级状态码覆写 + 动态函数参数）**。
  - `globalParams` 同时支持静态对象和惰性求值函数 `() => Record<string, any>`（适合运行时可能变化的上下文参数）。
  - 单个状态码还能通过 `getTitleParams(response)` / `getContentParams(response)` 从报错响应体里动态提取字段注入多语言插值。

### 2. 业务错误多语言（[business-error-handler.service.ts](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/error-handle/business-error-handler.service.ts#L86-L132)）

```ts
if (config?.languageKey && this.hasTranslation(config.languageKey)) {
  const configWithI18n = this.translateService.instant(config.languageKey);
  finalConfig = { ...finalConfig, ...configWithI18n };
}
```

- **精巧之处**：`hasTranslation(key)` 通过 `translateService.instant(key) !== key` 判断词条是否已加载，且 `instant(config.languageKey)` 支持直接返回一个**嵌套对象**（包含 `{ title, message }`），一键展开合并进 `finalConfig`；若未配置或未翻译，平滑降级到 `finalConfig` 默认值与后端 `error.message`。

### 3. 路径静态巡检（[check-i18n-paths.mjs](file:///d:/project/ng2-qpson/.agents/skills/qpson-i18n/scripts/check-i18n-paths.mjs)）

核心做了 4 道检查（L46–L108）：
1. **检查 `runMerge` 导入路径**：正则提取 `import { runMerge } from '...'`，`path.resolve(dir, importPath)` 校验目标文件真实存在。
2. **检查 `inputs(...)` 双语源文件**：提取数组内所有路径模板，分别把 `${lang}` 替换为 `en_US` 和 `zh_Hans`，逐一验证 `fs.existsSync`。
3. **检查 `out(...)` 防路径逃逸**：计算 `path.relative(expectedOutRoot, resolvedOut)`，只要结果以 `..` 开头或为绝对路径，说明 `../` 层级写错导致产物落到了 `projects/<app>/public/i18n/` 之外，立即报错拦截。
4. **扫描历史误生成目录**：遍历 `pre-combine/` 树，检查是否存在 `public/i18n` 子目录并输出警告（专门兜底历史上因为少写 `../` 残留下来的错位文件夹）。
