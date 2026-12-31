# Material Design 3 前端样式系统 — 简历撰写与面试深挖指南

> 基于 `ng2-qpson` Monorepo 真实技术架构（Angular 21 + NG-ZORRO 21 + Less + CSS Custom Properties）提炼，所有技术方案与数据均与项目源码对齐，确保**简历敢写、面试能答深、经得起追问**。

---

## 一、简历核心卖点提炼（先立人设）

这个项目在简历上最值钱的不是“写了 CSS 样式”，而是以下 **4 个工程含金量维度**：

1. **设计系统架构能力**：基于 **Material Design 3 (M3)** 三层 Design Token 模型（`Reference → System → Component`），从 0 到 1 搭建企业级 Monorepo 跨应用样式基建，而非零散写业务 CSS。
2. **现代 CSS + 预处理器混合架构设计**：精准拆分 **CSS Custom Properties（运行时换肤/亮暗主题）** 与 **Less 变量/Mixin（编译期媒体查询、结构宏与参数化封装）** 的边界。
3. **打包性能与工程化治理**：利用 Less `@import (reference)` 向下静默传染机制 + `&:extend(... all)` 选择器合并，解决 Angular 视图封装下的样式重复打包痛点；通过 `angular.json` 多 Bundle 独立构建预置亮/暗双主题。
4. **第三方组件库深度适配与平滑演进**：在不引入 `@angular/material` 重依赖的前提下，用 M3 设计语言（含 **State Layer 状态层**、8pt 网格、物理动效）系统性重塑 **NG-ZORRO (Ant Design)**，并兼顾老业务渐进式迁移。

---

## 二、可直接套用的简历文案（按目标岗位三选一）

### 版本 A：中高级前端工程师（精简干练，适合放进某段项目经历的 3–4 条要点）

> **项目/模块名称**：企业级 Monorepo 前端样式设计系统建设（基于 Material Design 3）
> **技术栈**：Angular 21、NG-ZORRO (Ant Design)、Less、CSS Custom Properties、Bootstrap Grid

- **M3 设计系统架构搭建**：参考 **Material Design 3** 三层 Design Token 理念，在公共库 `qpson-ngx` 与多业务应用间搭建六层样式架构，落地 **Color、Typography、Shape、Elevation、Spacing（8pt 原则）、Motion、Responsive** 七大设计系统（覆盖 30+ 语义色彩角色、75 个排版 Token、16 档物理动效时长与 7 条贝塞尔曲线、Level 0–5 双层复合阴影），打通设计与研发统一视觉标准。
- **CSS 变量 + Less 双轨主题方案**：采用“物理色板字典 → `:root` CSS 语义变量 → Less 桥接层”模式，结合 `angular.json` 独立样式 Bundle 配置（`theme-default-light` / `theme-default-dark`），实现多站点（QPMN / OEM 等）品牌主题解耦与亮/暗模式扩展能力；静态度量（圆角、间距、断点、动效）沉淀为 Less Mixin，兼顾运行时灵活性与编译期能力。
- **NG-ZORRO 深度 M3 化改造与打包优化**：制定「Less 变量覆写 → 全局预定义类/控件覆写 → `:host ::ng-deep` 限域」三层覆盖规范，基于 `#qp.component.*` 命名空间封装 Button（18 种形态×尺寸变体）、Modal/Dialog（8 档规范尺寸，联动封装弹窗服务）、Radio/Checkbox/Switch 等高频组件，落地 M3 **State Layer 状态层**（Hover 8% / Active 16% 蒙层与光晕、`color-mix()` 动态混色、Loading 态 `scale(0)` 保宽防抖动）；全面推行 `@import (reference)` 与 `&:extend` 合并公共基础规则，消除 Angular 组件封装带来的公共样式冗余打包。
- **响应式体系与样式工程规范**：对标 NG-ZORRO 24 栅格与 Bootstrap 5 断点，制定大/中屏 `px` 固定内容宽 + 小屏 `rem` 等比缩放的三屏适配方案及 Less 媒体查询宏；沉淀 BEM 命名规范、元素扁平定位规范及 Stylelint 基础约束，降低多业务线协作维护成本。

---

### 版本 B：资深前端 / 前端基础设施负责人（突出架构决策、抽象能力与跨团队推进）

> **主导项目**：多业务线前端 M3 Design System 基建设计与落地（覆盖 QPMN、OEM 等多产品站）

- **架构分层与边界设计**：针对多站点视觉割裂、历史 M2 色表混乱及 NG-ZORRO 默认样式难以贴合品牌诉求的痛点，主导设计基于 **Material Design 3** 的六层样式体系（`Theme 主题字典层 → System 通用令牌层 → Foundation/Standard 骨架层 → NG-ZORRO 适配层 → App 全局装配层 → Page BEM 业务层`），通过 `stylePreprocessorOptions.includePaths` 实现 Monorepo 跨项目零相对路径消费。
- **混合 Token 引擎与换肤机制**：解耦动态主题维度（Color / Typography 走 `:root` CSS 变量，支持亮暗模式 Tone 反转与 Brand/Plain 双字体族分离）与静态物理维度（8pt Spacing 14 档阶梯、7 级 Shape 圆角、双层 `scrim/shadow` Elevation、M3 物理动效模式及三屏断点 Mixin），在保证运行时换肤扩展性的同时，规避 CSS 变量无法用于 `@media` 及复合 Mixin 的局限。
- **组件覆写体系与构建体积治理**：建立“命名空间原子 Mixin (`#qp.component.*`) + 预定义组合类 (`*-classes.less`) + 业务弹窗服务（`QpBusinessModalService` / `QpFullScreenModalService`）”联动方案，实现渐进式替换不破坏存量页面；深度运用 Less `@import (reference)` 向下静默传染机制与 `&:extend(... all)` 合并多变体公共样式，避免组件级样式膨胀。
- **跨职能标准与文档体系**：梳理 M2→M3 色彩角色收编映射、三屏栅格与 Flex 布局选型原则、NG-ZORRO 三级覆写红线及 BEM 区块拆分规范，输出完整 V2 样式系统设计文档并推动在核心业务站落地。

---

### 版本 C：独立项目经历完整结构（适合把样式系统单列为一个重点项目）

- **项目背景**：公司 Monorepo 下包含多个面向不同客户的定制印刷电商平台（QPMN、OEM、Pop-Print 等）及公共组件库 `qpson-ngx`（75+ 公共组件）。历史样式存在色值硬编码、设计稿（M2/M3 过渡）与开发标准不统一、NG-ZORRO 原生视觉难以定制、多站换肤困难及跨组件样式重复打包等问题。
- **核心职责**：负责整体样式系统 V2（Material Design 3）架构设计、核心 Token 与组件覆写代码实现、跨应用装配接入及团队规范文档建设。
- **核心成果**：
  1. 沉淀完整 **7 大 M3 基础设计系统**（Color / Typography / Shape / Elevation / Spacing / Motion / Responsive）与双色板（Light / Dark）主题变量契约；
  2. 完成 Button、Modal/Dialog/BusinessDialog、Radio、Checkbox、Switch、FractionInput 等核心控件的 M3 视觉与交互态（State Layer / Loading 防抖 / 无障碍 Focus 光晕）统一改造，并与公共弹窗/按钮指令服务联动；
  3. 落地 QPMN 与 OEM 两大核心站点接入，形成 `Theme → System → Component → Override → BEM Page` 标准化研发闭环，沉淀 20+ 篇体系化样式架构与使用规范文档。

---

## 三、真实量化数据速查表（写简历防虚浮、随时可自证）

| 维度 | 项目真实数据 | 简历表达建议 |
| :--- | :--- | :--- |
| **覆盖系统模块** | 7 大 M3 基础系统（Color / Typography / Shape / Elevation / Spacing / Motion / Responsive） | “完整落地 Material 3 七大基础设计系统” |
| **Token 规模** | Color 30+ 语义角色（含 Light/Dark 色板）；Typography 5 族 × 3 档 × 5 维 = 75 个变量；Spacing 14 档（0–128px）；Motion 16 档时长 + 7 条缓动曲线 + 4 种模式；Shape 7 级圆角；Elevation 6 级（0–5） | “沉淀 150+ 标准化 Design Tokens 与布局/动效/断点 Mixin” |
| **组件覆写规模** | 7 组 NG-ZORRO 适配（18 个 Button 变体类、5 档 Modal + 2 档 Dialog + Business Dialog、全局 Radio/Checkbox/Switch）+ 原生 Standard 骨架 + `qpson-ngx` 75 个公共组件底座 | “封装 18 种按钮变体类、8 档模态/提示框规范及全站表单选择控件 M3 覆写” |
| **架构层级与文档** | 6 层样式架构；`doc/design/样式系统/样式系统-V2/` 20+ 篇设计规范文档 | “设计六层样式架构，输出完整的设计-研发统一规范文档” |

---

## 四、面试官高频深挖 Q&A（提前背熟，稳拿高分）

### Q1：你们技术栈是 Angular + NG-ZORRO，为什么按 Material Design 3 设计，而不是直接用 `@angular/material` 或 Ant Design 默认风格？

> **高分回答思路**：
> 1. **业务与存量约束**：公司业务偏复杂 B 端后台与电商工作台，已经深度依赖 **NG-ZORRO** 的表单、表格、模态框、日期等企业级组件以及二次封装库（`qp-nzx` / `qpson-ngx`），全量迁移到 `@angular/material` 成本极高且部分 B 端复杂组件能力不如 NG-ZORRO 丰富。
> 2. **为什么选 M3 设计思想**：设计团队需要一套逻辑严密、跨端一致、天然支持多品牌换肤和亮暗模式的现代设计语言。**Material 3 的本质是 Design Token 语义系统（角色化色彩、层级化排版、物理动效、状态层、8pt 网格），它与具体 UI 框架是解耦的**。
> 3. **落地策略**：我们采取“**M3 设计语言为魂，NG-ZORRO 组件能力为骨**”的方案——保留 NG-ZORRO 交互内核，通过 Token 体系 + 分层覆写将其视觉与微交互升级为 M3 风格，同时避免引入双 UI 库造成的包体积膨胀和交互割裂。

---

### Q2：为什么采用「CSS 变量 + Less 变量」双轨制？为什么不全部用 CSS 变量，或者全部用 Less 变量？

> **高分回答思路**：
> 两者解决的是不同生命周期的问题，各取所长：
> - **必须用 CSS 变量（`--qp-sys-*`）的场景**：**颜色（Color）与字体排版（Typography）**属于会随“品牌站主题”或“Light/Dark 模式”在浏览器运行时动态变化的维度。如果用纯 Less 变量，编译后色值就写死了，无法做到运行时零重新编译换肤。
> - **为什么在 CSS 变量外再包一层 `@qp-system-*` Less 桥接变量**：统一契约命名空间、IDE 自动补全与静态检查更友好，且未来如果底层 CSS 变量名调整，只需改 `qpson-ngx` 桥接层一处。
> - **更适合用 Less 变量 + Mixin 的场景**：
>   1. **Responsive 断点**：CSS 规范中 `@media (max-width: var(--xxx))` 是**不合法**的，媒体查询断点必须使用 Less 变量 + `.respond-to-sm(@rules)` Mixin 编译展开；
>   2. **Motion / Shape / Spacing 复合模式**：如非对称圆角、动效进出场模式、Gap/Padding 宏需要组合多条 CSS 属性，Less Mixin 封装复用体验远好于纯 CSS 变量。

---

### Q3：Angular 组件开启了 ViewEncapsulation（视图封装），上百个组件都引入公共 Less 文件，怎么防止样式被重复打包？

> **高分回答思路**（这是 Angular/Less 资深面试官超爱问的工程细节！）：
> 我们结合了两个核心机制：
> 1. **`@import (reference)` 静默导入 + 向下传染原则**：
>    - 全局唯一入口（`src/styles.less`）用普通 `@import`，输出 Reset、NG-ZORRO、`:root` 和全局预设类，全站只编一份；
>    - 所有业务组件 `.component.less` 及公共组件内部样式**一律强制 `@import (reference)`**。Less 的 `(reference)` 会向整棵依赖树静默传染，仅提取变量和实际调用的 Mixin，未使用的实体规则输出 **0 字节**，杜绝了“每个组件里拷贝一遍全局样式”的包体积爆炸。
> 2. **`&:extend(.qp-nzbutton-common-base all)` 选择器并集复用**：
>    - 比如我们有 `6 种形态 × 3 档尺寸 = 18` 个按钮预设类，如果每个类都用 Mixin 展开公共布局和 Loading 样式，编译出的 CSS 会重复 18 份；改用 `&:extend(... all)` 后，Less 会将 18 个选择器合并成逗号分隔的并集选择器，只保留一份公共声明体，大幅压缩最终 CSS 体积。

---

### Q4：NG-ZORRO 底层 Less 主题用了 `colorPalette()` 和 `fade()` 等编译期颜色函数，没法直接传 `var(--qp-sys-color-primary)`，你们怎么解决冲突的？

> **高分回答思路**（踩过真坑的实战感直接拉满！）：
> 确实，Less 编译器在编译阶段无法解析运行时 CSS 变量，直接把 `var(--qp-sys-color-primary)` 赋给 `@primary-color` 会在 `colorPalette()` 报错。我们采用**分治策略**：
> 1. **编译期基础基因对齐**：在应用的 `override/ng-zorro/color.less` 中，通过 Less 的延迟求值特性（放在 `ng-zorro-antd.less` 之后），用静态品牌主色 `@primary-color: #009ee2` 覆写 AntD 编译期基础色阶；
> 2. **运行时 M3 精细化覆盖**：对高频核心组件（Button、Modal、Dialog、Radio、Checkbox、Switch 等），在 `qpson-ngx/src/style/component/ng-zorro/` 中使用 CSS 变量桥接（`@qp-system-color-*` → `var(--qp-sys-color-*)`）进行规则级覆盖；
> 3. **运行时派生明暗色方案**：既然无法用 Less `lighten()`/`darken()` 运算 CSS 变量，我们在交互态改用三种纯运行时 CSS 技术：**伪元素半透明状态层（State Layer `opacity: 0.08/0.16`）**、**`filter: brightness(1.08/1.16)`**，以及现代 CSS **`color-mix(in srgb, var(--qp-sys-color-primary), #fff 8%)`**（例如在分数输入组件 `QpFractionInput` 中落地），从而让悬停/按压/禁用派生色也能随主题 CSS 变量自动联动。

---

### Q5：请具体讲讲 Material 3 的 Color 角色体系和 State Layer（状态层）在你们项目里是怎么落地的？

> **高分回答思路**：
> - **Color 三层解耦**：
>   - 第一层 `@brand-palette`（Less Map）只管物理色值（如 `blue-base: #009ee2`、`grey-800: #303030`），抽离业务语义；
>   - 第二层 `:root` 语义角色映射（`primary / on-primary / primary-container`、`secondary`、`tertiary`、`surface`、`outline / outline-variant`、`error / warning / success`、`shadow / scrim`）；暗色模式遵循 M3 Tone 原则——底布用深灰 `#1a1a1a/#242424/#303030` 替代纯黑，主色提亮到高明度低饱和（`#56c2ff`）、容器压暗（`#004d73`），保障暗底对比度与防眩光；
>   - 第三层 `qpson-ngx` 暴露 `@qp-system-color-*` 供所有公共组件与业务页消费。
> - **State Layer 落地细节**：
>   - M3 规范 Hover `8%`、Pressed/Focused `12%~16%`；
>   - Outlined 按钮用 `::after` 绝对定位铺满（`pointer-events: none`）控制 `opacity: 0 → 0.08 → 0.16`；
>   - Radio / Checkbox / Switch 关闭 AntD 默认波纹动画，用 `::before` 绘制外扩圆形（`32×32px`）或胶囊（`inset: -4px`）光晕，配合 `:active` 与 `:focus-visible` 呈现 `16%` 透明度反馈，既满足视觉一致性又满足键盘焦点可访问性（WCAG）。

---

### Q6：按钮组件覆写有哪些值得说的工程细节？

> **高分回答思路**：
> 1. **18 变体结构化管理**：按 `styling`（`filled / outlined / text` + 3 种 `danger`）和 `size`（`small 24px / medium 36px / large 40px`）二维正交拆文件，对外统一生成 `.qp-nzbtn-{styling}-{size}`。
> 2. **Loading 态防宽度抖动**：常规做法加 Loading 图标会导致按钮突然撑宽或文案消失缩窄。我们在 `.qp-nzbutton-common-base` 中让 `.ant-btn-loading` 下的文本子节点 `transform: scale(0)`（视觉隐藏但保留原占位宽度），再把 Loading 图标 `position: absolute` 居中，并压制同时存在 `disabled` 时的灰化覆盖，点击异步按钮体验非常丝滑。
> 3. **与异步防重指令解耦配合**：配合基础库 `qp-nzx` 的 `QpButtonDirective`，自动托管 `nzLoading` 生命周期，业务侧零样板代码。

---

### Q7：Monorepo 里既有新站点又有老站点、老页面，如何保证引入 M3 样式系统时不把存量页面改炸？

> **高分回答思路**（体现大型项目落地思维）：
> 1. **分应用隔离接入**：`angular.json` 按项目独立配置样式入口与 `theme-default-light` Bundle，核心新站（QPMN / OEM）先行接入 V2，老站（如 `qpson-builder`、`qpson-property-form`）保持原 `.min.css` 不受影响。
> 2. **组件覆写区分“侵入式”与“渐进式”**：
>    - 对全局视觉一致且无破坏性的原子控件（Radio / Checkbox / Switch）直接覆写 `.ant-*` 全局生效；
>    - 对尺寸与布局影响较大的按钮和弹窗，采用**显式挂载类**（`.qp-nzbtn-*`、`.qp-nzmodal-modal-*`，或通过 `QpBusinessModalService` / `QpFullScreenModalService` 自动挂 `nzClassName`），确保新页面默认 M3、老页面不被意外撑破。
> 3. **局部覆写红线**：规定严禁裸写 `::ng-deep`，非全局特例必须收敛在 `:host ::ng-deep` 内；页面外层要求唯一 BEM 命名空间隔离。

---

### Q8（加分反思题）：如果让你继续演进这套样式系统，下一步会重点优化什么？

> **高分回答思路**（把项目现存改进空间转化为**前瞻性架构规划**，展现成熟度）：
> 1. **公共主题基线下沉与多站减重**：目前 QPMN 与 OEM 的 `src/theme/` 存在重复维护，下一步可抽离通用 Base Theme 至 `qpson-ngx`，各站点仅覆写差异色板，并将 V1 过渡站（如 `ng2-pop-print`）统一升级至 V2。
> 2. **运行时暗黑模式闭环**：完善 `ThemeService`（基于 `data-theme="dark"` 或动态 `<link>` 切换预编译的 `theme-default-dark` Bundle），同时统一 Light 与 Dark 的完整 Token Contract，并把 Elevation/Shape 等也按需暴露为 CSS 变量，结合 `color-mix()` 消灭残留硬编码派生色。
> 3. **高频组件补齐与自动化守护**：补全 Input、Select、Table、Tabs、Chip、Tooltip 等 M3 覆写；在 `.stylelintrc.json` 中补充自定义规则（限制业务层硬编码 Hex、禁止非 `:host` 的 `::ng-deep`、禁止滥用 `!important`），通过 CI 自动化卡点提升全仓 Token 渗透率。

---

## 五、写简历前建议核对的个人贡献边界

- 如果你是**主导设计者**：重点使用**版本 B / C**，强调“六层架构设计”、“CSS 变量 + Less 双轨取舍”、“制定 M3 规范与团队推广”。
- 如果你是**核心参与/业务落地者**：重点使用**版本 A**，把动词从“主导架构设计”微调为“**参与基于 Material Design 3 的样式系统建设与落地**”，重点讲清你负责的具体模块（例如某些 M3 组件覆写、弹窗/按钮体系接入、BEM 重构、响应式适配等），面试时切入自己最熟悉的代码细节即可稳操胜券。
