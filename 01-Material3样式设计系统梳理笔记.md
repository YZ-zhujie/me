# `ng2-qpson` 样式设计系统整理笔记（Material Design 3 架构指南）

> 本文档面向**系统梳理与笔记沉淀**，以 **Material Design 3 (M3)** 设计思想为主线，结合 `doc/design/样式系统/样式系统-V2/` 设计文档与 `projects/qpson-ngx/src/style/`、`projects/ng2-qp-market-network/src/{theme,styles}/` 等实际代码，逐层拆解整套样式系统的设计原理、Token 体系、组件落地方式与开发规范。

---

## 一、设计哲学与整体架构

### 1.1 这套样式系统要解决什么问题？

从 [样式系统大纲.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲.md) 与 [样式系统大纲-v2.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲-v2.md) 可以看出，本系统围绕 **6 个核心目标** 构建：

1. **设计与开发标准统一**：引入 **Material Design 3** 的通用语义语言（Color / Typography / Shape / Elevation / Spacing / Motion / Responsive）以及 **8pt / 4pt 网格原则**，消除设计师与前端对颜色、字号、圆角、间距的沟通偏差。
2. **多站点主题定制与亮/暗动态切换**：同一套业务组件库（`qpson-ngx`）支撑多个品牌站（QPMN、OEM、Pop-Print 等），通过抽离“主题变量层”实现发布期换肤与运行期 Light/Dark 切换。
3. **高频样式复用与打包零冗余**：把通用 Token 与组件样式骨架沉淀到公共库，结合 Less `@import (reference)` 实现跨组件按需提取、零重复 CSS 产物。
4. **第三方 UI 库视觉统一**：底层 UI 组件库为 **NG-ZORRO (`ng-zorro-antd`)**（注：系统**没有**使用 `@angular/material` 的 M3 主题或 MDC 组件），通过分层覆盖把 Ant Design 风格统一改造成 M3 视觉语言。
5. **响应式与跨端一致性**：统一浏览器基础表现、大/中/小三屏断点规则与布局策略，兼顾桌面端像素级锐利与移动端 `rem` 缩放。
6. **业务代码隔离与可维护性**：通过 BEM 命名规范、扁平化类选择器与覆盖层级约束，杜绝样式互相污染。

---

### 1.2 M3 三层 Token 思想如何映射到本系统六层架构？

Material Design 3 官方推荐 **三层 Design Token 架构**：

- **Reference Tokens（参考令牌）**：原始物理值字典（如具体色号 `#009ee2`、字体文件 `Poppins-Medium.otf`），不含业务含义。
- **System Tokens（系统语义令牌）**：赋予角色语义（如 `primary`、`on-primary`、`title-large`、`corner-medium`），决定视觉规律与换肤契约。
- **Component Tokens（组件令牌）**：将系统令牌绑定到具体组件结构与交互状态（如按钮高度、圆角、Hover 状态层透明度）。

本系统在此基础上，结合 Angular Monorepo 多应用结构，细化落地为 **六层样式架构**：

```mermaid
flowchart TD
    subgraph M3_REF["M3 Reference 层（物理原始字典）"]
        R1["应用主题字典\ncolor-palette.less / font-palette.less\n纯物理色阶 & 字体文件"]
    end

    subgraph M3_SYS["M3 System 层（语义设计令牌）"]
        S1["Layer 1A：应用主题变量层\nprojects/app/src/theme/\n:root CSS变量 --qp-sys-* / --qp-custom-*"]
        S2["Layer 1B：公共设计Token系统层\nprojects/qpson-ngx/src/style/system/\nLess桥接变量 @qp-system-* + 静态刻度与Mixin"]
    end

    subgraph M3_COMP["M3 Component 层（组件样式体系）"]
        C1["Layer 2：Foundation与标准组件骨架\nqpson-ngx/src/style/foundation/ & component/standard/\n纯净原生HTML组件骨架(Button / Card)"]
        C2["Layer 3：第三方UI库适配与预定义类\nqpson-ngx/src/style/component/ng-zorro/\n#qp.component.* Mixin + *-classes.less"]
    end

    subgraph APP_LAYER["应用装配与业务层"]
        A1["Layer 4：应用全局装配与微调\nprojects/app/src/styles/\nNG-ZORRO源码 + override + 默认全局样式"]
        A2["Layer 5：页面与业务组件样式\nprojects/app/src/app/**\nBEM命名 + @import reference 按需消费"]
    end

    R1 -->|"Less Map取值映射"| S1
    S1 -->|"运行时注入 :root"| S2
    S2 -->|"@import reference"| C1
    S2 -->|"@import reference"| C2
    C2 -->|"override/ng-zorro/index.less 统一导出"| A1
    S2 -->|"styles/index.less 全局引入"| A1
    S2 -.->|"业务组件按需引用"| A2
    A1 -->|"提供全局类名与覆写基础"| A2
```

---

### 1.3 架构核心巧思：为什么采用「CSS 变量 + Less 变量」双轨制？

这是本系统非常值得记入笔记的一个工程设计决策：

| 维度 | 承载载体 | 存放位置 | 适用模块 | 设计原因 |
| :--- | :--- | :--- | :--- | :--- |
| **动态可变维度**（随品牌/亮暗主题切换） | **原生 CSS 变量**（`:root { --qp-sys-* }`）+ `qpson-ngx` 中转 Less 变量（`@qp-system-*: var(--qp-sys-*)`） | 赋值在各应用 `src/theme/`；契约桥接在 `qpson-ngx/src/style/system/` | **Color（颜色）**<br>**Typography（排版）** | CSS 变量由浏览器运行时解析，切换亮/暗主题无需重新编译，即可瞬间重绘；加一层 `@qp-system-*` Less 桥接后，组件编码可享变量提示与集中治理。 |
| **静态结构维度**（全站统一的物理度量规范） | **纯 Less 变量 + Less Mixin** | `qpson-ngx/src/style/system/` | **Shape（圆角）**<br>**Spacing（间距）**<br>**Elevation（阴影）**<br>**Motion（动效）**<br>**Responsive（断点）** | 媒体查询 `@media` 无法直接使用 CSS 变量；圆角组合、动效模式、间距宏需要借助 Less Mixin 参数化封装，编译期展开最轻量。 |

---

## 二、目录结构与编译加载机制

### 2.1 三大核心目录职责对照

```text
projects/
├── qpson-ngx/src/style/                     # 【公共基建层】跨应用复用的 M3 样式核心
│   ├── system/                              # 7大设计系统 Token & Mixin（汇总入口 system/index.less）
│   │   ├── color/                           #   颜色桥接变量（primary/secondary/tertiary/background/surface/outline/icon/state/custom）
│   │   ├── typography/                      #   排版桥接变量（display/headline/title/body/label）
│   │   ├── elevation/                       #   海拔阴影 Level 0~5
│   │   ├── shape/                           #   7级圆角值 & 对称/非对称/形变 Mixin
│   │   ├── spacing/                         #   8pt 间距阶梯 0~13 & gap/padding/margin 布局宏
│   │   ├── motion/                          #   16档时长、7条缓动曲线 & 4种动效过渡模式
│   │   └── responsive/                      #   大中小屏断点变量 & .respond-to-* 媒体查询宏
│   ├── foundation/                          # 【预留】基础布局、交互状态层、手势规范
│   ├── component/
│   │   ├── standard/                        #   纯原生 HTML 组件骨架（button / card）
│   │   └── ng-zorro/                        #   NG-ZORRO 的 M3 适配（button / modal / dialog / business-dialogs / radio / checkbox / switch / Notification / tooltip）
│   └── default/
│       └── bootstrap/container.less         #   Bootstrap 5 响应式容器子集
│
└── ng2-qp-market-network/src/               # 【应用层】（ng2-qpson-oem 结构一致）
    ├── theme/                               # Layer 1A：应用主题层（独立打包为 theme-default-light/dark）
    │   ├── common/poppins/                  #   Poppins 字体文件 + font-palette.less + font.less
    │   └── default/
    │       ├── light/variable/              #   亮色物理色板 color-palette.less + 语义映射 color.less + typography.less
    │       └── dark/variable/               #   暗色物理色板 color-palette.less + 语义映射 color.less + typography.less
    ├── styles.less                          # 全局样式总入口（仅导入 ./styles/index.less）
    └── styles/                              # Layer 4：应用全局装配与微调层
        ├── index.less                       #   编排全局加载顺序
        ├── icon.less & icons/               #   6套自定义 iconfont 图标库
        ├── override/ng-zorro/               #   NG-ZORRO 变量覆写(color.less) + 局部微调(ant-card) + 导入 qpson-ngx 预设类
        └── component/                       #   Bootstrap 容器、body/img/scrollbar 基础样式、项目级微调
```

---

### 2.2 `angular.json` 多 Bundle 装配与加载顺序

以 [angular.json](file:///d:/project/ng2-qpson/angular.json#L483-L505)（QPMN / OEM）为例，样式从构建到浏览器生效经历如下链路：

```mermaid
flowchart LR
    B1["Bundle 1: theme-default-light\n(inject: true 默认注入)\n输出 :root 亮色与字体 CSS变量"]
    B2["Bundle 2: theme-default-dark\n(inject: false 预留按需加载)\n输出 :root 暗色与字体 CSS变量"]
    B3["Bundle 3: styles.less\n→ styles/index.less"]

    B3 --> S1["1. icon.less\n(6套自定义字体图标)"]
    S1 --> S2["2. ng-zorro-antd.less\n(Ant Design 完整Less源码)"]
    S2 --> S3["3. qpson-ngx/style/system/index.less\n(M3 通用系统Token)"]
    S3 --> S4["4. override/ng-zorro/index.less\n(color.less覆写Less变量 + ant-card +\n引入qpson-ngx 7组 *-classes.less)"]
    S4 --> S5["5. component/index.less\n(Bootstrap容器 + body/img/scrollbar)"]
```

两个关键配置要点：
1. **`stylePreprocessorOptions.includePaths: ["projects"]`**：所有 Less 文件可直接写 `'qpson-ngx/src/style/system/index.less'`，无需 `../../../../`。
2. **Less 延迟求值特性**：在 `styles/index.less` 中，`override/ng-zorro/color.less` 虽写在 `ng-zorro-antd.less` 之后，但 Less 对同名变量遵循“**最后声明生效（Lazy Evaluation）**”，因此 `@primary-color: #009ee2` 能直接改写编译期生成的全部 Ant Design 主色规则。

---

### 2.3 `@import (reference)` 静默引入与向下传染原则

依据 [样式文件引入说明.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式文件引入说明/样式文件引入说明.md)、[reference引入说明.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式文件引入说明/reference引入说明.md) 与 [reference嵌套机制.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式文件引入说明/reference嵌套机制.md)：

- **核心原理**：`@import (reference)` 给被导入文件加上“只读图纸滤镜”——允许读取其中的 `@变量`、调用 `.Mixin()` 或通过 `&:extend()` 按需唤醒选择器，但**绝不输出未使用的实体 CSS**。且 `(reference)` 会**向下传染整棵依赖树**。
- **使用铁律（输出溯源原则）**：
  - **全局入口文件**（如 `src/styles.less`、`styles/index.less`、`theme/*/index.less`）：使用**标准 `@import`**，确保 `:root` 变量、Reset、NG-ZORRO 样式和全局类真实输出一次。
  - **所有 Angular 组件样式文件**（`*.component.less`）及 `qpson-ngx` 内部公共样式库：一律使用 **`@import (reference)`**，避免公共样式在数百个组件封装包中被重复复制。

---

## 三、Material 3 七大基础设计系统（Design Tokens）详解

### 3.1 Color 颜色系统

#### （1）M3 颜色角色设计理念
依据 [Color颜色.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/Color颜色.md)，M3 不直接用“蓝色/灰色”命名样式，而是按**视觉职责（Role）**划分五个基础概念：
- **Primary / Secondary / Tertiary（主色 / 次要色 / 三级色）**：用于前景强调与交互权重分级。
- **Background / Surface（背景 / 表面）**：用于画布底层与大面积低干扰承载容器（卡片、面板、侧栏）。
- **Container（容器色）**：用于承载前景元素的填充底色（如浅色强调块、芯片容器），不用于文字/图标。
- **On-（前景色）**：配对显示在对应父颜色之上的文字与图标色（如 `on-primary` 配 `primary`），保障 WCAG 对比度。
- **Variant（变体色）**：同角色的弱化替代版本（如弱边框 `outline-variant`、次要文本变体）。

#### （2）本系统的三层颜色链路与完整角色表

本系统在 [light/variable/color-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/light/variable/color-palette.less) 中维护物理色板字典 `@brand-palette`，在 [light/variable/color.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/light/variable/color.less) 映射为 `:root` CSS 变量，最后在 `projects/qpson-ngx/src/style/system/color/*.less` 桥接为 `@qp-system-color-*`。

> **演进背景**：早期高保真设计稿参考过 Material 2 命名（见 [m2.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/m2.md) 的 `PrimaryVariant` / `Secondary Variant` / `gray variant2`），升级到 M3 体系时将这些角色系统性收编映射到了 `container`、`surface-variant`、`outline` 等语义中，并扩展了 B 端必需的 `warning`、`success`、`quaternary`、`icon` 四组角色。

| 角色分组 | CSS 变量（Theme 层） | Less 桥接变量（System 层） | Light 亮色值 | Dark 暗色值（M3 Tone 反转思路） | 典型应用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary 主色族** | `--qp-sys-color-primary` | `@qp-system-color-primary` | `#009ee2`（品牌蓝） | `#56c2ff`（Tone 80 提亮） | 主按钮、选中态边框、核心交互高亮 |
| | `--qp-sys-color-on-primary` | `@qp-system-color-on-primary` | `#ffffff` | `#303030` | 主按钮文字、Checkbox 勾选对勾 |
| | `--qp-sys-color-primary-container` | `@qp-system-color-primary-container` | `#1fbdff`（主色浅延） | `#004d73`（Tone 30 压暗） | 主色次级强调容器 |
| | `--qp-sys-color-on-primary-container` | *(待桥接)* | `#303030` | *(待对齐)* | 主容器上文字/图标 |
| **Secondary 次要色族** | `--qp-sys-color-secondary` | `@qp-system-color-secondary` | `#2157ea`（紫蓝） | `#b4c5ff` | 次要交互元素（如 Filter Chip） |
| | `--qp-sys-color-on-secondary` | `@qp-system-color-on-secondary` | `#ffffff` | `#303030` | 次要色上文字/图标 |
| | `--qp-sys-color-secondary-container` | `@qp-system-color-secondary-container` | `#b0e6ff`（冰蓝） | `#2a4190` | 次要容器底色 |
| | `--qp-sys-color-on-secondary-container` | *(待桥接)* | `#303030` | *(待对齐)* | 次容器上文字/图标 |
| **Tertiary 三级色族** | `--qp-sys-color-tertiary` | `@qp-system-color-tertiary` | `#ff1292`（品红） | `#ffb1cb` | 强对比点缀色、特殊营销/状态标记 |
| | `--qp-sys-color-on-tertiary` | `@qp-system-color-on-tertiary` | `#ffffff` | `#303030` | 三级色上文字/图标 |
| | `--qp-sys-color-tertiary-container` | `@qp-system-color-tertiary-container` | `#ffcaff`（浅粉） | `#8f004e` | 三级容器底色 |
| | `--qp-sys-color-on-tertiary-container` | *(待桥接)* | `#303030` | *(待对齐)* | 三级容器上文字/图标 |
| **Background 背景与文本族** | `--qp-sys-color-background` | `@qp-system-color-background` | `#ffffff` | *(Dark 用 surface)* | 页面底层画布、Switch 白色滑块 |
| | `--qp-sys-color-on-background` | `@qp-system-color-on-background` | `#303030` | *(Dark 用 on-surface `#e3e3e3`)* | 页面默认主文本（用深灰替代纯黑） |
| | `--qp-sys-color-background-variant` | `@qp-system-color-background-variant` | `#999999` | *(Dark 用 on-surface-variant `#939393`)* | 次要文本、副标题、辅助说明 |
| | `--qp-sys-color-background-container` | `@qp-system-color-background-container` | `#c1c1c1` | — | 最弱文本、Placeholder、禁用态文字、Switch 未激活轨道 |
| **Surface 表面族** | `--qp-sys-color-surface` | `@qp-system-color-surface` | `#f4f4f4` | `#303030`（容器 `#242424`） | 卡片/面板底色、禁用控件填充、关闭按钮 Hover 底色 |
| | `--qp-sys-color-surface-variant` | `@qp-system-color-surface-variant` | `#fcfcfc` | *(Dark 用 lowest `#1a1a1a`)* | 极浅表面容器底色 |
| **Outline 轮廓族** | `--qp-sys-color-outline` | `@qp-system-color-outline` | `#dcdcdc` | `#a8a8a8` | 强边框（未激活输入框/单复选框边框、全屏顶栏分割线） |
| | `--qp-sys-color-outline-variant` | `@qp-system-color-outline-variant` | `#f4f4f4` | `#494949` | 弱分割线、禁用轮廓按钮边框 |
| | `--qp-sys-color-outline-container` | `@qp-system-color-outline-container` | `#ffffff` | — | 轮廓型控件内部白底（Outlined 按钮禁用/单复选框未选底色） |
| **Icon 图标族** *(扩展)* | `--qp-sys-color-icon` | `@qp-system-color-icon` | `#303030` | — | 常规图标色 |
| | `--qp-sys-color-icon-variant` | `@qp-system-color-icon-variant` | `#808080` | — | 弱级图标色（输入框内嵌图标、分隔符） |
| **State 状态色** *(Error 为 M3 内置，其余扩展)* | `--qp-sys-color-error` / `on-error` | `@qp-system-color-error` / `on-error` | `#ed0014` / `#ffffff` | `#ffb4a9` / `#303030` | 错误提示、危险按钮、表单校验失败 |
| | `--qp-sys-color-warning` / `on-warning` | `@qp-system-color-warning` / `on-warning` | `#fbaf34` / `#ffffff` | `#ffb86f` / `#303030` | 非致命警示提示 |
| | `--qp-sys-color-success` / `on-success` | `@qp-system-color-success` / `on-success` | `#22b412` / `#ffffff` | `#7cdb63` / `#303030` | 成功反馈、Switch 激活态轨道 |
| **Custom 扩展色** | `--qp-custom-color-quaternary` / `on-quaternary` | `@qp-system-color-quaternary` / `on-quaternary` | `#e02e0b` / `#ffffff` | `#ffb4a3` / `#303030` | 业务特有四级色（深橙） |
| | `--qp-custom-color-shadow` | `@qp-system-color-shadow` | `rgba(0,0,0,0.16)` | `rgba(0,0,0,0.16)` | 海拔远景环境阴影 |
| | `--qp-custom-color-scrim` | `@qp-system-color-scrim` | `rgba(0,0,0,0.32)` | `rgba(0,0,0,0.32)` | 遮罩 / 海拔近景键光阴影 |

> **暗色模式配色规律（M3 核心思路）**：在 [dark/variable/color-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/dark/variable/color-palette.less) 中，严格遵循了 M3 暗色原则：不用纯黑 `#000000` 做底而是用深灰 `#1a1a1a / #242424 / #303030`；品牌色与状态色降低饱和度并提亮明度（如主蓝 `#009ee2` → `#56c2ff`、错误红 `#ed0014` → `#ffb4a9`），同时压暗 `container` 底色（`#004d73`），避免暗色背景下刺眼产生光晕效应。

---

### 3.2 Typography 文字排版系统

#### （1）M3 排版角色理念
M3 将界面中所有文字收敛为 **5 大语义角色族 × 3 档规格（Large / Medium / Small）= 15 个字阶**，每个字阶由 **5 个维度** 唯一确定：`font`（字体族）、`size`（字号）、`weight`（字重）、`line-height`（行高）、`tracking`（字间距），共 **75 个变量**。

同时在 [font-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font-palette.less) 中遵循 M3 的 **Brand / Plain 双字体解耦架构**：
- `@font-family-brand`：`'Poppins-Medium', Arial, Helvetica, sans-serif` → 专供 **Display / Headline** 展示与大标题；
- `@font-family-plain`：`'Poppins-Regular', Arial, Helvetica, sans-serif` → 专供 **Title / Body / Label** 严谨阅读与功能文案。

#### （2）15 档排版角色完整速查表

（源码位于 [font.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font.less)，桥接位于 `projects/qpson-ngx/src/style/system/typography/*.less`，变量格式为 `--qp-sys-{role}-{l|m|s}-{prop}` / `@qp-system-typography-{role}-{l|m|s}-{prop}`）

| 角色族 | 适用场景 | 规格 | 字体族 | 字号（M3基准） | 字重 | 行高（倍比规律） | 字距（设计意图） |
| :--- | :--- | :---: | :--- | :--- | :---: | :--- | :--- |
| **Display**<br>展示级 | 大屏看板、数据焦点数值、大促横幅 | `l` | Brand | `60px` *(M3: 57)* | `400` | `75px` (`1.25×`) | `0px`（大字紧凑防松散） |
| | | `m` | Brand | `44px` *(M3: 45)* | `400` | `55px` (`1.25×`) | `0px` |
| | | `s` | Brand | `36px` *(M3: 36)* | `400` | `45px` (`1.25×`) | `0px` |
| **Headline**<br>标题级 | 页面主标题、核心大块框架标题 | `l` | Brand | `32px` *(M3: 32)* | `400` | `40px` (`1.25×`) | `0px` |
| | | `m` | Brand | `28px` *(M3: 28)* | `400` | `35px` (`1.25×`) | `0px` |
| | | `s` | Brand | `24px` *(M3: 24)* | `500` | `30px` (`1.25×`) | `0px` |
| **Title**<br>次标题级 | 弹窗/卡片标题、表格表头、分组小标题 | `l` | Plain | `20px` *(M3: 22)* | `500` | `30px` (`1.5×`) | 适度微调拉开 *(见第六章备注)* |
| | | `m` | Plain | `16px` *(M3: 16)* | `500` | `24px` (`1.5×`) | 略微拉开降疲劳 |
| | | `s` | Plain | `14px` *(M3: 14)* | `500` | `21px` (`1.5×`) | 略微拉开降疲劳 |
| **Body**<br>正文级 | 长篇描述、输入框内容、校验提示、页脚 | `l` | Plain | `16px` *(M3: 16)* | `400` | `24px` (`1.5×`) | 略微拉开降疲劳 |
| | | `m` | Plain | `14px` *(M3: 14)* | `400` | `21px` (`1.5×`) | 略微拉开降疲劳 |
| | | `s` | Plain | `12px` *(M3: 12)* | `400` | `18px` (`1.5×`) | 小字拉大字距保清晰 |
| **Label**<br>标签/功能级 | 按钮文字、Tab 文案、导航标签、Badge 数字 | `l` | Plain | `14px` *(M3: 14)* | `500` | `21px` (`1.5×`) | 略微拉开 |
| | | `m` | Plain | `12px` *(M3: 12)* | `500` | `18px` (`1.5×`) | 小字拉大字距 |
| | | `s` | Plain | `10px` *(注释弃用)* | `500` | `15px` (`1.5×`) | 小字拉大字距 |

> **记忆规律（适合写笔记）**：
> - **行高倍比**：大字号展示/标题（Display & Headline）统一 **`1.25×`** 紧凑大气；阅读/功能文本（Title & Body & Label）统一 **`1.5×`** 舒适易读。
> - **字重分层**：同字号时用字重拉层次——例如 `Title M` (`16px/500`) vs `Body L` (`16px/400`)；`Title S` / `Label L` (`14px/500`) vs `Body M` (`14px/400`)。

---

### 3.3 Shape 形状与圆角系统

源码位于 [shape-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape-value.less) 与 [shape.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape.less)。

#### （1）M3 七级绝对圆角比例尺

M3 将全站所有圆角严格收敛为 7 档（步进符合 4pt 原则）：

| 级别 | Less 变量 | 数值 | 对称 Mixin | 典型组件场景 |
| :--- | :--- | :---: | :--- | :--- |
| **None** | `@qp-system-shape-corner-none` | `0px` | `.qp-shape-none()` | 贴边全屏容器、非对称形状的直角边 |
| **Extra Small** | `@qp-system-shape-corner-extra-small` | `4px` | `.qp-shape-extra-small()` | Button、Text Field 输入框、Checkbox、Tooltip、Snackbar |
| **Small** | `@qp-system-shape-corner-small` | `8px` | `.qp-shape-small()` | Modal、Dialog、Chip 标签、Rich Tooltip |
| **Medium** | `@qp-system-shape-corner-medium` | `12px` | `.qp-shape-medium()` | Card 标准内容卡片 |
| **Large** | `@qp-system-shape-corner-large` | `16px` | `.qp-shape-large()` | Navigation Drawer、大浮动卡片 |
| **Extra Large** | `@qp-system-shape-corner-extra-large` | `24px` *(M3 标准 28px)* | `.qp-shape-extra-large()` | Bottom Sheet 底部抽屉、大型 FAB |
| **Full** | `@qp-system-shape-corner-full` | `9999px` | `.qp-shape-full()` | 胶囊形按钮、Switch、Radio、圆角关闭图标（用 `9999px` 替代 `50%` 避免长方形变椭圆） |

#### （2）四种形状组合模式（Shape Patterns）
1. **对称圆角**：四角一致（`.qp-shape-*()`）。
2. **顶部突出非对称圆角**：用于底部抽屉/吸底面板（顶部大圆角、底部贴边直角，`.qp-shape-top-large()` / `.qp-shape-top-extra-large()`）。
3. **指向气泡非对称圆角**：三圆角 + 一角直角，表示消息/提示方向（`.qp-shape-bubble-left()` / `.qp-shape-bubble-right()`）。
4. **动态形变交互（Shape Morphing）**：M3 极具代表性的微交互——元素在选中/按压态时圆角平滑收缩，提供物理按压反馈：
   ```less
   // 默认 12px(medium) → 激活时平滑收缩为 8px(small)
   .qp-shape-morph-medium-to-small() {
     .qp-shape-medium();
     transition: border-radius 0.2s cubic-bezier(0.2, 0, 0, 1);
     &.is-active, &:active { .qp-shape-small(); }
   }
   ```

---

### 3.4 Elevation 海拔与阴影系统

源码位于 [elevation.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/elevation/elevation.less)。

M3 用 **Level 0 ~ Level 5** 描述元素在 Z 轴上离底布的物理高度。本系统每一级阴影均采用 **双层复合投影** 模拟真实光照：
- **第一层（近景键光阴影 Key Shadow）**：使用 `@qp-system-color-scrim`（`rgba(0,0,0,0.32)`），偏移小、轮廓锐利，刻画紧贴表面的接触感；
- **第二层（远景环境阴影 Ambient Shadow）**：使用 `@qp-system-color-shadow`（`rgba(0,0,0,0.16)`），模糊半径更大、扩散柔和，刻画抬升高度感。

| 海拔等级 | Less 变量 | 阴影定义（第一层 `scrim` + 第二层 `shadow`） | 典型组件场景 |
| :---: | :--- | :--- | :--- |
| **Level 0** | `@qp-system-elevation-level-0` | `none` | 页面基础画布、扁平/轮廓卡片 |
| **Level 1** | `@qp-system-elevation-level-1` | `0px 1px 2px 0px scrim, 0px 1px 3px 1px shadow` | Elevated 卡片默认态、Switch 未激活态 |
| **Level 2** | `@qp-system-elevation-level-2` | `0px 0px 2px -1px scrim, 0px 0px 8px 2px shadow` | FAB 默认态、**按钮/输入框 `focus-visible` 聚焦光晕**、滚动后顶栏 |
| **Level 3** | `@qp-system-elevation-level-3` | `0px 1px 3px 0px scrim, 0px 4px 8px 3px shadow` | Dialog 对话框、Bottom Sheet、FAB 悬停态 |
| **Level 4** | `@qp-system-elevation-level-4` | `0px 2px 3px 0px scrim, 0px 6px 10px 4px shadow` | 高亮交互过渡层级 |
| **Level 5** | `@qp-system-elevation-level-5` | `0px 4px 4px 0px scrim, 0px 8px 12px 6px shadow` | Navigation Drawer 侧边抽屉、最顶层模态弹窗 |

---

### 3.5 Spacing 间距系统（8pt / 4pt 网格原则）

源码位于 [spacing-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/spacing-value.less) 与 [spacing.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/spacing.less)。

#### （1）四段 14 档间距阶梯

严格遵循 **微观 4px 步进、宏观 8px/16px 步进** 形成一致的视觉韵律：

| 层级定位 | Less 变量与数值 | 典型用途 |
| :--- | :--- | :--- |
| **零间距** | `@md-system-spacing-0`: `0px` | 归零重置 |
| **微观间距**（4–12px） | `1`: `4px` / `2`: `8px` / `3`: `12px` | 按钮内图标与文字间距、紧凑组件内部元素间隔 |
| **宏观组件间距**（16–32px） | `4`: `16px` / `5`: `24px` / `6`: `32px` | **核心基准**：`16px` 卡片默认内边距与移动端安全边距、`24px` 桌面端弹窗区块间距 |
| **结构级区块间距**（40–64px） | `7`: `40px` / `8`: `48px` / `9`: `64px` | 页面不同业务大模块分隔、Modal 头/尾标准高度（`64px`） |
| **页面级超大留白**（80–128px） | `10`: `80px` / `11`: `96px` / `12`: `112px` / `13`: `128px` | 大屏稀疏排版、Hero Banner 上下留白 |

#### （2）三类语义化布局 Mixin
提倡现代 CSS 中优先用 Flex/Grid 的 `gap` 替代分散的 `margin`：
- **Gap 容器间距宏**：`.qp-gap-micro()` (`4px`) / `.qp-gap-small()` (`8px`) / `.qp-gap-base()` (`16px`) / `.qp-gap-large()` (`32px`) / `.qp-gap-section()` (`64px`)
- **Padding 内边距宏**：`.qp-padding-base()` (`16px`) / `.qp-padding-large()` (`24px`) / `.qp-padding-dialog()` (`24px 24px 16px 24px`，M3 对话框底部紧凑非对称留白)
- **Screen Margin 屏幕安全边距宏**：`.qp-screen-margin-mobile()` (`16px`) / `.qp-screen-margin-tablet()` (`24px`) / `.qp-screen-margin-desktop()` (`48px`)

---

### 3.6 Motion 动效物理系统

源码位于 [motion-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/motion-value.less) 与 [motion.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/motion.less)，几乎完整还原了官方 M3 Motion 物理体系：

#### （1）持续时间切片（16 档 Duration Tokens）
- **Short（短时长 50–200ms）**：`short1 (50ms)` / `short2 (100ms)` / `short3 (150ms)` / `short4 (200ms)` → Checkbox 勾选、Switch 切换、状态层显隐、退出动画。
- **Medium（中时长 250–400ms）**：`medium1 (250ms)` / `medium2 (300ms)` / `medium3 (350ms)` / `medium4 (400ms)` → 常规过渡、卡片展开、下拉菜单、Bottom Sheet。
- **Long（长时长 450–600ms）**：`long1 (450ms)` / `long2 (500ms)` / `long3 (550ms)` / `long4 (600ms)` → 屏幕级大过渡、路由切换、大弹窗入场。
- **Extra Long（超长时长 700–1000ms）**：`extra-long1 (700ms)` ~ `extra-long4 (1000ms)` → 品牌展示动画、引导页。

#### （2）物理缓动曲线（7 条 Easing Tokens）
| 曲线族 | 变量名 | 贝塞尔参数 | 物理语义与适用场景 |
| :--- | :--- | :--- | :--- |
| **Linear** | `@qp-system-motion-easing-linear` | `cubic-bezier(0, 0, 1, 1)` | **严禁用于位移**，仅用于透明度/颜色渐变 |
| **Standard** | `@qp-system-motion-easing-standard` | `cubic-bezier(0.2, 0, 0, 1)` | 日常屏幕内位移/形变（最常用） |
| | `...-standard-accelerate` | `cubic-bezier(0.3, 0, 1, 1)` | 元素加速退出屏幕（被抛出感） |
| | `...-standard-decelerate` | `cubic-bezier(0, 0, 0, 1)` | 元素减速进入屏幕（受摩擦停下） |
| **Emphasized** | `@qp-system-motion-easing-emphasized` | `cubic-bezier(0.2, 0, 0, 1)` | M3 强表现力弹性曲线 |
| | `...-emphasized-accelerate` | `cubic-bezier(0.3, 0, 0.8, 0.15)` | 强调型组件迅速退场 |
| | `...-emphasized-decelerate` | `cubic-bezier(0.05, 0.7, 0.1, 1)` | 强调型组件进场（起步快、长尾极其顺滑） |

#### （3）四种开箱即用的动效模式（Transition Patterns）
1. **Standard 标准过渡**（`.qp-transition-standard()`）：`medium2 (300ms)` + `standard`，适合按钮 Hover、颜色切换。
2. **Emphasized 强调进出场**：
   - 入场（`.qp-transition-emphasized-enter()`）：`long2 (500ms)` + `emphasized-decelerate`（展示细节）；
   - 退场（`.qp-transition-emphasized-exit()`）：`short4 (200ms)` + `emphasized-accelerate`（**入慢出快**，不阻挡用户操作）。
3. **Fade Through 淡入淡出贯穿**（`.qp-transition-fade-through-out/in()`）：旧内容 `100ms` 线性淡出 → 新内容延迟 `100ms` 后 `300ms` 淡入，防止同级页面切换时画面重影。
4. **Shared Axis 共享轴线位移**（`.qp-transition-shared-axis-x-enter()`）：`450ms` + `emphasized-decelerate`，配合 `translateX(30px) -> 0` + 透明度渐显，表达明确的前进/下一步流转。

---

### 3.7 Responsive 响应式与布局系统

源码位于 [breakpoint-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/responsive/breakpoint-value.less)、[breakpoint.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/responsive/breakpoint.less) 与 [container.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/default/bootstrap/container.less)，完整设计见 [响应式断点与媒体查询角色.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/通用样式系统/响应式断点与媒体查询角色.md) 与 [响应式布局.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/响应式布局.md)。

#### （1）三屏角色划分与断点对标

为了与 **NG-ZORRO 24 栅格** 及 **Bootstrap 5 响应式容器** 完全重合不冲突，系统采用 `576 / 768 / 992 / 1200 / 1400px` 断点阈值，归纳为三大屏幕角色：

| 屏幕角色 | 分辨率区间 | Less 断点与查询宏 | 栅格列数 & 水槽 | 内容宽度与单位策略 | 典型布局行为 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **小屏 (Mobile)** | `0px ~ 767px`<br>(`xs`, `sm`) | `@qp-system-screen-sm-max: 767px`<br>`.respond-to-sm(@rules)` | 6 列 / 4pt | **`rem` 优先**（`≤768px` 时 `html` 降为 `14px`），`sm` 宽 `540px`，等比缩放 | 多列折行为单列、隐藏复杂筛选器、Tab 转底部抽屉/汉堡菜单 |
| **中屏 (Tablet)** | `768px ~ 991px`<br>(`md`) | `@qp-system-screen-md-min: 768px`<br>`@qp-system-screen-md-max: 991px`<br>`.respond-to-md(@rules)` / `.respond-above-md(@rules)` | 12 列 / 4pt | **`px` 优先**，固定内容宽 `720px`，安全边距随屏幕伸缩 | 侧边栏收起为图标态、表单双列、卡片 2~3 列 |
| **大屏 (Desktop)** | `≥ 992px`<br>(`lg`, `xl`, `xxl`) | `@qp-system-screen-lg-min: 992px`<br>`.respond-to-lg(@rules)` | 24 列 / 8pt | **`px` 优先**，固定内容宽 `960 / 1140 / 1320px` 居中，安全边距自适应 | 侧栏全展开、多列企业级表格、限制 `max-width: 1320px` 防超宽行距 |

#### （2）布局方式选型原则（宏观 + 微观协同）
依据 [布局.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V1/布局/布局.md)：
- **宏观骨架 → 栅格布局**：使用 Bootstrap `.container` 控制最大内容宽 + NG-ZORRO `<div nz-row>` / `<div nz-col [nzXs]="24" [nzMd]="12" [nzLg]="8">` 划分页面大区块。
- **微观排布 → Flex 布局**：元素宽由内容决定，或需居中、两端对齐、等距分布时，在 `nz-col` 内部使用 Flex + `.qp-gap-*()`。
- **悬浮层叠 → 定位布局**：仅用于脱离文档流的返回顶部、角标、吸底栏，避免滥用 `absolute` 造成文档流塌陷。
- **自定义组件微调 → Less 媒体查询宏**：
  ```less
  .my-card {
    padding: @md-system-spacing-5;
    .respond-to-sm({
      padding: 1rem;
    });
  }
  ```

---

## 四、组件样式系统：M3 理念在 NG-ZORRO 上的落地模式

### 4.1 M3 State Layer（交互状态层）实现手法

Material 3 强调用**半透明状态层（State Layer）**统一表达悬停（`8%`）、聚焦/按压（`12%~16%`）反馈，而不是生硬地给每个组件单独配一套 Hover 色号。本系统在组件覆写中灵活运用了 4 种落地手法：

1. **内铺伪元素蒙层（Outlined 按钮）**：在 [ng-zorro/button/styling.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/styling.less#L90-L120) 中用 `::after { inset: 0; background-color: @tint-color; opacity: 0; pointer-events: none; }`，Hover 时 `opacity: 0.08`，Active 时 `opacity: 0.16`。
2. **亮度滤镜（Filled / Text 按钮）**：通过 `filter: brightness(1.08)`（Hover / Loading）与 `filter: brightness(1.16)`（Active）实现任意语义色（Primary / Error）无需手写派生色值的统一提亮反馈。
3. **外扩圆形/胶囊光晕（Radio / Checkbox / Switch）**：关闭 AntD 默认波纹动画，利用 `::before` 在控件背后绘制外扩光晕（Radio/Checkbox 为 `32×32px` 圆形，Switch 为 `inset: -4px` 胶囊），在 `:active` 与 `:focus-visible` 时显示 `opacity: 0.16`。
4. **现代 CSS `color-mix()` 动态混色（分数输入框）**：在 [qp-fraction-input.component.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/basic/input/qp-fraction-input/qp-fraction-input.component.less#L7-L10) 中用 `color-mix(in srgb, var(--qp-sys-color-primary), #ffffff 8% / 16%)` 实现 CSS 变量驱动的实时边框明暗变化。

---

### 4.2 双层封装模式：Mixin 命名空间 + 预设类 + `:extend` 瘦身

`projects/qpson-ngx/src/style/component/ng-zorro/` 下的每个组件都遵循非常规整的模块化结构：

- **样式原子与组合入口**：用 Less 命名空间 `#qp.component.<name>` 封装参数化 Mixin（例如 `#qp.component.nzbutton.styling(@styling, @size)`、`#qp.component.nzmodal.styling.modal(@size)`），内部拆分为 `styling.less`（色彩与状态层）和 `size.less`（尺寸与间距）。
- **编译体积优化**：在 [ng-zorro/button/button.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/button.less#L20-L27) 中，通过 `&:extend(.qp-nzbutton-common-base all)` 让 18 个按钮变体类共享同一份基础布局和 Loading 居中规则，输出为 CSS 并集选择器，避免重复膨胀。
- **对外暴露方式（两类组件采用不同策略）**：
  - **多变体/显式选型组件（Button / Modal / Dialog / Business Dialog）**：通过 `*-classes.less` 暴露带 `.qp-*` 前缀的预定义组合类，开发者在 HTML 或 Modal 服务中按需挂载，不破坏旧页面。
  - **全局统一表单控件（Radio / Checkbox / Switch）**：在 `*-classes.less` 中直接覆写 `.ant-radio`、`.ant-checkbox`、`.ant-switch`，实现全站自动 M3 化。

---

### 4.3 已落地核心组件设计规范与用法速查

#### （1）Button 按钮体系
- **文件**：[button.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/button.less)、[button-classes.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/button-classes.less)
- **6 种形态（Styling）**：`filled`（填充主按钮）、`outlined`（幽灵描边）、`text`（纯文本），以及对应的 3 种危险态 `filled-danger`、`outlined-danger`、`text-danger`。
- **3 档尺寸（Size）**：
  - `small`：高 `24px`，最小宽 `64px`，左右内边距 `8px`，图标 `16px`，间距 `4px`；
  - `medium`（默认）：高 `36px`，最小宽 `96px`，左右内边距 `16px`，图标 `20px`，间距 `4px`；
  - `large`：高 `40px`，最小宽 `128px`，左右内边距 `16px`，图标 `22px`，间距 `8px`。
- **精妙细节**：
  - 圆角统一 `4px`（`extra-small`），聚焦呈现 `elevation-level-2`；
  - **Loading 态保宽居中**：进入 `.ant-btn-loading` 时将文字 `transform: scale(0)` 视觉隐藏但保留占位宽度，把 Loading 图标绝对定位到正中心，彻底防止点击异步提交时按钮宽度抖动（与 `qp-nzx` 的 `QpButtonDirective` 完美搭配）。
- **HTML 用法**：
  ```html
  <button nz-button class="qp-nzbtn-filled-medium">Confirm</button>
  <button nz-button class="qp-nzbtn-outlined-medium">Cancel</button>
  <button nz-button class="qp-nzbtn-text-danger-small">Delete</button>
  ```

#### （2）Modal 模态框 / Dialog 提示框 / Business Dialog 业务框
- **文件**：[modal.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/modal/modal.less)、[dialog.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/dialog/dialog.less)、[business-dialog.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/business/business-dialogs/business-dialog.less)
- **统一视觉特征**：圆角 `8px`（`small`），头部/底部高 `64px` 无分割线，标题采用 `Title Large`，关闭图标全圆角且 Hover 浮现 `surface` 底色，Footer 自动右对齐（业务框居中）并自动给按钮套用 `#qp.component.nzbutton.styling('outlined'/'filled', 'medium')` 与 `16px` 间距。
- **预定义尺寸类清单**：

| 类型 | 预定义类名 | 宽度 | 内容区高度约束 | 对应封装服务 |
| :--- | :--- | :---: | :--- | :--- |
| **模态框** | `.qp-nzmodal-modal-extra-small` | `384px` | `min 88px ~ max 256px` | `QpBusinessModalService.extraSmall()` |
| | `.qp-nzmodal-modal-small` | `576px` | `min 88px ~ max 448px` | `QpBusinessModalService.small()` |
| | `.qp-nzmodal-modal-medium` | `768px` | `min 304px ~ max 640px` | `QpBusinessModalService.medium()` |
| | `.qp-nzmodal-modal-extra-large` | `80%` | 固定 `672px` | `NzModalService` 传 `nzClassName` |
| | `.qp-nzmodal-modal-fullscreen` | `100%` | `calc(100vh - 112px)`（头尾各 `56px`，圆角 `0`） | `QpFullScreenModalService.open()` |
| **提示框** | `.qp-nzmodal-dialog-extra-small` | `384px` | `min 88px ~ max 256px` | `NzModalService` 传 `nzClassName` |
| | `.qp-nzmodal-dialog-small` | `576px` | `min 88px ~ max 448px` | `NzModalService` 传 `nzClassName` |
| **业务框** | `.qp-business-business-dialogs` | `304px` | 整体高 `172px`（内容区 `64px`） | `NzModalService` 传 `nzClassName` |

#### （3）Selection Controls（Checkbox / Radio / Switch）
- **Checkbox**（[checkbox.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/checkbox/checkbox.less)）：`16×16px`、`4px` 圆角、半选态居中 `10×10px` 实心方块、按压/聚焦 `32×32px` 主色 `16%` 光晕、禁用态 `surface` 填充。
- **Radio**（[radio.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/radio/radio.less)）：外圈 `16×16px`、内圆点 `10×10px`、全圆角、按压/聚焦 `32×32px` 主色 `16%` 光晕。
- **Switch**（[switch.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/switch/switch.less)）：标准 `40×24px`（滑块 `18px`）/ 小号 `32×20px`（滑块 `14px`），关闭态 `background-container` 灰、开启态 `success` 绿、取消按压拉伸变形、外扩 `4px` `16%` 光晕。

#### （4）其余组件规划与进度全景
在 [样式系统大纲.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲.md) 与 [组件样式系统.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/组件样式系统/组件样式系统.md) 中，完整规划了 M3 全部 **24 类标准组件 + B 端补充组件（Table / Pagination / Tree / Skeleton / Empty）**：
- **已落地投入使用**：Button、Modal、Dialog、Business Dialog、Checkbox、Radio、Switch、Ant-Card 头部微调、自研 `QpFractionInput`；
- **骨架/半成品阶段**：原生 `component/standard/{button,card}`、`Notification`；
- **规划待补齐**：Text fields (Input/Select)、Tabs、Table、Pagination、Chips (Tag)、Tooltip、Snackbar/Message、Navigation bar、App bar、Menus、Date、Sliders 等。

---

## 五、工程开发规范速查

### 5.1 NG-ZORRO 覆盖三原则
依据 [第三方UI库样式覆盖.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/第三方UI库样式覆盖/第三方UI库样式覆盖.md)：
1. **第一优先（Less 变量定制）**：改主色、全局圆角、字号等基础基因，在 `override/ng-zorro/color.less` 中覆写 AntD Less 变量，不产生多余 CSS。
2. **第二优先（全局结构类名重写）**：针对浮层组件（Modal / Select / Tooltip / Message 挂载在 `.cdk-overlay-container` 下脱离组件树）或结构级改版，通过传入 `nzClassName` / `nzOverlayClassName` 在全局样式层（`qpson-ngx` 或 `styles/override/`）中统一覆写。
3. **最后妥协（局部穿透）**：仅限单页面特殊样式且不影响全局时，在组件内严格写成 `:host ::ng-deep .ant-xxx { ... }`，**禁止裸写无 `:host` 的 `::ng-deep`**。

### 5.2 BEM 命名、定位与禁令
依据 [样式命名规范.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式命名规范.md)、[元素定位规范.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/元素定位规范.md) 与 [通用样式系统.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/通用样式系统/通用样式系统.md)：
- **区块与 BEM 命名**：按功能区块拆分页面并赋予唯一命名空间前缀，遵循 `block__element--modifier`（如 `inventory__product` → `product__information`、`oem-step--completed`）。
- **扁平定位**：只通过唯一 Class 定位，禁止基于 HTML 标签名或深层级后代选择器定位，善用 Less 的 `&` 嵌套生成扁平 BEM 类名。
- **业务层三禁令**：
  1. 禁止在 HTML 模板写内联 `style="..."` 硬编码颜色、间距、排版；
  2. 业务页面与组件中禁止滥用 `!important`；
  3. 禁止绕过设计系统随意硬编码魔数色值与间距，优先消费 `@qp-system-*` / `@md-system-spacing-*` 与预设类名。

### 5.3 业务组件标准写法模板
```less
// 1. 通过 (reference) 静默引入公共 M3 Token，不产生任何冗余 CSS
@import (reference) 'qpson-ngx/src/style/system/index.less';

// 2. 唯一页面命名空间 + BEM 结构
.order-summary {
  background-color: @qp-system-color-background;
  border: 1px solid @qp-system-color-outline;
  border-radius: @qp-system-shape-corner-medium;
  padding: @md-system-spacing-4;

  &__title {
    color: @qp-system-color-on-background;
    font-family: @qp-system-typography-title-m-font;
    font-size: @qp-system-typography-title-m-size;
    font-weight: @qp-system-typography-title-m-weight;
    line-height: @qp-system-typography-title-m-line-height;
  }

  &__desc {
    color: @qp-system-color-background-variant;
    font-size: @qp-system-typography-body-m-size;
    margin-top: @md-system-spacing-2;
  }

  .respond-to-sm({
    padding: 1rem;
  });
}
```

---

## 六、附：翻阅源码写笔记时的现状备注

这套 M3 样式系统目前仍在**持续演进和推广落地中**，如果你在写笔记时对照源码查阅，下面几点背景能帮你快速理清“设计规范 vs 代码现状”的差异：

1. **多项目代际不同**：
   - `ng2-qp-market-network` 与 `ng2-qpson-oem` 已完整接入 **V2 (M3)** 体系；
   - `ng2-pop-print` 仍停留在 **V1 过渡态**（主题变量名为旧版 `--qp-primary-color` / `--qp-font-*`，未接入 `qpson-ngx` 样式类）；
   - `ng2-qpson-site`、`qpson-builder`、`qpson-property-form`、`ng2-best-practice` 仍使用预编译 `ng-zorro-antd.min.css`，尚未接入 M3 体系。
2. **亮/暗主题现状**：`angular.json` 已预编译了 `theme-default-light` / `theme-default-dark` 双产物，但运行时主题切换服务尚未开发；且源码中 `dark/variable/color.less` 沿用的是更贴近官方 M3 的 `surface-container / on-surface` 命名，与 `light/variable/color.less` 后来调整的 `background / background-variant` 命名尚未完全统一。
3. **写笔记时留意几处源码小笔误（别直接照抄进笔记）**：
   - `font.less` 中 Title/Body/Label 的 `--qp-sys-*-tracking` 误写成了 `16px / 32px`（实际应为 `0.1px~0.5px` 级，源码各处引用目前均已注释）；
   - `ng-zorro/button/size.less` 中误将 `@qp-system-typography-body-*-font`（字体族）写给了 `font-size`（本意应为 `*-size`）；
   - `system/{shape,spacing,motion}/index.less` 目前仅导出了 `*-value.less` 变量文件，未导出对应的 Mixin 文件（如需直接调用 `.qp-shape-*` / `.qp-gap-*` / `.qp-transition-*`，需显式引入 `shape.less` / `spacing.less` / `motion.less`）；
   - `shape.less` 中的非对称圆角 Mixin 目前少写了第 4 个角的值，`motion.less` 默认参数 `"all"` 多了引号；
   - `spacing-value.less` 的变量前缀是 `@md-system-spacing-*`，其余 6 大模块均为 `@qp-system-*`；`foundation/` 与 `ng-zorro/tooltip/` 目前为预留空目录。
