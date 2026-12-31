# `ng2-qpson` 样式设计系统（Material Design 3）全面梳理报告

---

## 一、总体定位与架构全景

### 1.1 核心技术选型与定位

当前 `ng2-qpson` Monorepo 正在推行 **样式系统 V2**（设计文档位于 `doc/design/样式系统/样式系统-V2/`），其核心定位是：

- **设计规范来源**：以 **Material Design 3 (M3)** 为设计语言蓝本（参考 [样式系统大纲.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲.md) 与 [样式系统大纲-v2.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲-v2.md)），落地 **Color / Typography / Elevation / Shape / Spacing / Motion / Responsive** 七大设计系统。
- **实现技术栈**：**纯 Less (`^4.5.1`) + CSS Custom Properties (`--qp-sys-*` / `--qp-custom-*`) + NG-ZORRO (`ng-zorro-antd` `21.3.3`)** + Bootstrap `5.3.8` 响应容器子集。
- **关于 `@angular/material` 的澄清**：虽然 [package.json](file:///d:/project/ng2-qpson/package.json#L79) 安装了 `@angular/material@^21.2.14`，但全仓**并未使用** Angular Material 的 M3 主题引擎（`mat.theme()` / MDC 组件 / `--mat-sys-*`）；它仅在 `qpson-ngx` 的 3 个历史网格组件（`qp-grid`、`qp-virtual-grid`、`virtual-image-list`）中引入了 `MatGridListModule`。整套 M3 样式体系属于**基于 NG-ZORRO 二次定制的自研 M3 Design Token 架构**。

---

### 1.2 六层样式架构与编译加载链路

结合 [样式系统大纲-v2.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式系统大纲-v2.md) 与现代应用（`ng2-qp-market-network` / `ng2-qpson-oem`）的实际代码，当前系统划分为 **6 个层次**：

```mermaid
flowchart TD
    L1A["Layer 1A：应用主题变量层\nprojects/app/src/theme/\nCSS变量 --qp-sys-* / --qp-custom-* + Poppins字体"]
    L1B["Layer 1B：公共设计Token系统层\nprojects/qpson-ngx/src/style/system/\nLess桥接变量 @qp-system-* + 静态Scale/Mixin"]
    L2["Layer 2：Foundation与标准组件骨架层\nprojects/qpson-ngx/src/style/foundation/ & component/standard/\n原生HTML组件骨架(button/card)"]
    L3["Layer 3：第三方UI库适配与预定义类层\nprojects/qpson-ngx/src/style/component/ng-zorro/\n#qp.component.* Mixin + *-classes.less全局类"]
    L4["Layer 4：应用全局装配与微调层\nprojects/app/src/styles/\nicon + ng-zorro全量Less + override + component默认样式"]
    L5["Layer 5：页面与业务组件层\nprojects/app/src/app/** & qpson-ngx/src/lib/**\nBEM命名 + @import reference 按需读取Token"]

    L1A -->|"运行时注入 :root CSS变量"| L1B
    L1B -->|"@import reference 向下静默传染"| L2
    L1B -->|"@import reference 向下静默传染"| L3
    L3 -->|"override/ng-zorro/index.less 统一导出预定义类"| L4
    L1B -->|"styles/index.less 全局引入"| L4
    L1B -.->|"业务组件 @import reference 按需引用"| L5
    L4 -->|"全局类 .qp-nzbtn-* / .qp-nzmodal-* / .ant-*"| L5
```

#### 构建配置与加载顺序（以 `ng2-qp-market-network` / `ng2-qpson-oem` 为例）

在 [angular.json](file:///d:/project/ng2-qpson/angular.json#L483-L505) 中配置了两个关键机制：

1. **路径别名**：`stylePreprocessorOptions.includePaths: ["projects"]`，使得任意组件均可通过 `'qpson-ngx/src/style/...'` 绝对导入公共样式，避免深层相对路径。
2. **多 Bundle 入口顺序**：
   - **Bundle 1**：`src/theme/default/light/index.less` → 打包为 `theme-default-light`（`inject: true` 默认注入 `:root` 变量）。
   - **Bundle 2**：`src/theme/default/dark/index.less` → 打包为 `theme-default-dark`（`inject: false` 预编译不注入，预留动态切换）。
   - **Bundle 3**：`src/styles.less` → `src/styles/index.less`，按以下严格顺序装配全局样式：
     1. `./icon.less`（6 套自定义 iconfont）
     2. `../../../../node_modules/ng-zorro-antd/ng-zorro-antd.less`（完整 Ant Design Less 源码）
     3. `qpson-ngx/src/style/system/index.less`（公共 M3 Token 汇总入口）
     4. `./override/ng-zorro/index.less`（先覆写 AntD Less 变量 `color.less`、微调 `ant-card.less`，再引入 `qpson-ngx` 的 7 个 `*-classes.less` 预定义组件类）
     5. `./component/index.less`（Bootstrap 响应容器、`body.less`、`img.less`、`scrollbar.less`、局部 `modal.less`）

> [!NOTE]
> **关于 Less `@import (reference)` 工程机制**（参见 [reference嵌套机制.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式文件引入说明/reference嵌套机制.md)）：
> 系统要求所有业务组件与 `qpson-ngx` 内部组件在引用 Token/Mixin 文件时**必须使用 `@import (reference)`**。借助 Less 的“向下静默传染”特性，可确保每个 Angular 组件的封装样式中只输出自己调用的规则，避免公共样式在数百个组件中被重复打包。

---

## 二、多应用样式演进与落地现状

全仓 7 个应用与 4 个基础库目前处于**明显的三代并存阶段**：

| 项目 | 类型 | 样式代际 | NG-ZORRO 引入方式 | Theme CSS 变量 | 引入 `qpson-ngx` M3 系统 & 覆写类 | 业务组件 M3 Token 渗透率（`.less` 文件数） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ng2-qp-market-network` | 应用 | **V2 (M3)** | 源码 `ng-zorro-antd.less` | `--qp-sys-*` (Light/Dark) | 全部 7 组 `*-classes.less` | **0 / 45**（29 处硬编码色值；1 处 HTML 用 `.qp-nzbtn-*`） |
| `ng2-qpson-oem` | 应用 | **V2 (M3)** | 源码 `ng-zorro-antd.less` | `--qp-sys-*` (Light/Dark) | 全部 7 组 `*-classes.less` | **3 / 46**（30 处硬编码色值；3 处 HTML 用 `.qp-nzbtn-*`） |
| `ng2-pop-print` | 应用 | **V1 (过渡态)** | 源码 `ng-zorro-antd.less` | 旧 `--qp-primary-color` / `--qp-font-*` | **未引入** `system` 及全部 `*-classes.less` | **0 / 35**（26 处硬编码色值） |
| `ng2-qpson-site` | 应用 | **传统静态** | 预编译 `.min.css` | 无 | 无 | **0 / 4** |
| `qpson-builder` | 应用 | **传统静态** | 预编译 `.min.css` | 无 | 无 | **0 / 27** |
| `qpson-property-form` | 应用 | **传统静态** | 预编译 `.min.css` | 无 | 无 | **0 / 65** |
| `ng2-best-practice` | 示范应用 | **传统 + Sass** | 预编译 `.min.css` + `bootstrap-container.scss` | 无（独立 `variables.less`） | 无 | **0 / 49** |
| `qpson-ngx` | 核心公共库 | **V2 基础设施提供方** | 依赖宿主 | 提供 `src/style/**` | 定义并向外输出 | **10 / 64**（新组件 `qp-fraction-input`、`composite-random`、`store-product` 已接入；35 处仍硬编码） |
| `qp-nzx` / `qp-ngx` / `qp-stdx` | 底层基础库 | 无主题层 | 依赖宿主 | 无 | 无 | 少量独立组件 `.less`，未使用 M3 Token |

> [!WARNING]
> **跨应用样式断层风险**：`ng2-pop-print` 仍使用 V1 主题变量（`--qp-primary-color` 等）且未引入 `qpson-ngx` 的 `system` 和 7 组 `*-classes.less`，但该应用与 QPMN/OEM 共享 `qpson-ngx` 公共业务组件（例如 `QpBusinessModalService`、`QpFullScreenModalService`、`QpFractionInputComponent` 等）。在 `ng2-pop-print` 中使用这些组件时，会出现**CSS 变量缺失、模态框尺寸类与按钮样式完全失效**的问题。

---

## 三、Material 3 七大核心设计系统逐项拆解

公共汇总入口位于 [system/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/index.less#L1-L10)，严格限定仅汇总 7 大模块：`color`、`typography`、`responsive`、`elevation`、`motion`、`shape`、`spacing`。

---

### 3.1 Color 颜色系统

采用经典的 **三层 Token 映射** 模式：

```text
物理色板字典 (Reference Palette)          语义角色变量 (System CSS Vars)           公共库桥接变量 (Less Tokens)
@brand-palette[blue-base] (#009ee2)  -->  :root { --qp-sys-color-primary }   -->   @qp-system-color-primary: var(--qp-sys-color-primary)
```

- **物理色板定义**：[light/variable/color-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/light/variable/color-palette.less#L1-L40) 与 [dark/variable/color-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/dark/variable/color-palette.less#L1-L65)（`ng2-qp-market-network` 与 `ng2-qpson-oem` 内容完全一致）。
- **语义变量定义**：[light/variable/color.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/light/variable/color.less#L1-L107) 与 [dark/variable/color.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/dark/variable/color.less#L1-L147)。
- **Less 桥接层**：`projects/qpson-ngx/src/style/system/color/*.less`（早期采用 `#qp.system.color.primary()[value]` 命名空间返回写法，现已全部注释并扁平化重构为 `@qp-system-color-*` 变量）。

#### 完整颜色角色与 Light / Dark 映射总表

| 分类 | CSS 变量名 | `qpson-ngx` Less 桥接变量 | Light 色值（字典键） | Dark 色值（字典键） | 语义用途 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary 主色族** | `--qp-sys-color-primary` | `@qp-system-color-primary` | `#009ee2` (`blue-base`) | `#56c2ff` (`blue-base`) | 品牌主色、主按钮、核心交互 |
| | `--qp-sys-color-on-primary` | `@qp-system-color-on-primary` | `#ffffff` (`white`) | `#303030` (`black`) | 主色之上的文字/图标 |
| | `--qp-sys-color-primary-container` | `@qp-system-color-primary-container` | `#1fbdff` (`blue-light`) | `#004d73` (`blue-light`) | 主色容器/次级强调块 |
| | `--qp-sys-color-on-primary-container` | ❌ 未桥接 | `#303030` (`grey-800`) | ❌ Dark 未定义 | 主容器上的文字/图标 |
| **Secondary 次要色族** | `--qp-sys-color-secondary` | `@qp-system-color-secondary` | `#2157ea` (`blue-accent`) | `#b4c5ff` (`blue-accent`) | 次要交互强调色 |
| | `--qp-sys-color-on-secondary` | `@qp-system-color-on-secondary` | `#ffffff` (`white`) | `#303030` (`black`) | 次要色上的文字/图标 |
| | `--qp-sys-color-secondary-container` | `@qp-system-color-secondary-container` | `#b0e6ff` (`blue-pale`) | `#2a4190` (`blue-pale`) | 次要色容器底色 |
| | `--qp-sys-color-on-secondary-container` | ❌ 未桥接 | `#303030` (`grey-800`) | ❌ Dark 未定义 | 次容器上的文字/图标 |
| **Tertiary 三级色族** | `--qp-sys-color-tertiary` | `@qp-system-color-tertiary` | `#ff1292` (`pink-base`) | `#ffb1cb` (`pink-base`) | 强对比点缀色 |
| | `--qp-sys-color-on-tertiary` | `@qp-system-color-on-tertiary` | `#ffffff` (`white`) | `#303030` (`black`) | 三级色上的文字/图标 |
| | `--qp-sys-color-tertiary-container` | `@qp-system-color-tertiary-container` | `#ffcaff` (`pink-pale`) | `#8f004e` (`pink-pale`) | 三级色容器底色 |
| | `--qp-sys-color-on-tertiary-container` | ❌ 未桥接 | `#303030` (`grey-800`) | ❌ Dark 未定义 | 三级容器上的文字/图标 |
| **Background 背景与文本族** | `--qp-sys-color-background` | `@qp-system-color-background` | `#ffffff` (`white`) | ❌ Dark 未定义 | 页面底层画布色 |
| | `--qp-sys-color-on-background` | `@qp-system-color-on-background` | `#303030` (`grey-800`) | ❌ Dark 未定义 | 主文本色 |
| | `--qp-sys-color-background-variant` | `@qp-system-color-background-variant` | `#999999` (`grey-500`) | ❌ Dark 未定义 | 次要/辅助说明文本色 |
| | `--qp-sys-color-background-container` | `@qp-system-color-background-container` | `#c1c1c1` (`grey-300`) | ❌ Dark 未定义 | 最弱文本/禁用文本/Switch 轨道底色 |
| **Surface 表面族** | `--qp-sys-color-surface` | `@qp-system-color-surface` | `#f4f4f4` (`grey-100`) | `#303030` (`black`) | 卡片/面板底色、禁用态填充 |
| | `--qp-sys-color-surface-variant` | `@qp-system-color-surface-variant` | `#fcfcfc` (`grey-50`) | ❌ Dark 未定义 | 极浅表面容器色 |
| | `--qp-sys-color-surface-container-lowest` | ❌ 未桥接 | ❌ Light 未定义 | `#1a1a1a` (`grey-50`) | 仅 Dark 定义（旧 M3 命名） |
| | `--qp-sys-color-surface-container` | ❌ 未桥接 | ❌ Light 未定义 | `#242424` (`grey-100`) | 仅 Dark 定义（旧 M3 命名） |
| | `--qp-sys-color-on-surface` | ❌ 未桥接 | ❌ Light 未定义 | `#e3e3e3` (`grey-800`) | 仅 Dark 定义（旧 M3 命名） |
| | `--qp-sys-color-on-surface-variant` | ❌ 未桥接 | ❌ Light 未定义 | `#939393` (`grey-500`) | 仅 Dark 定义（旧 M3 命名） |
| **Outline 轮廓族** | `--qp-sys-color-outline` | `@qp-system-color-outline` | `#dcdcdc` (`grey-200`) | `#a8a8a8` (`grey-600`) | 强边框、输入框/复选框边框 |
| | `--qp-sys-color-outline-variant` | `@qp-system-color-outline-variant` | `#f4f4f4` (`grey-100`) | `#494949` (`grey-300`) | 弱分割线、禁用边框 |
| | `--qp-sys-color-outline-container` | `@qp-system-color-outline-container` | `#ffffff` (`white`) | ❌ Dark 未定义 | 轮廓控件内部白底 |
| **Icon 图标族** | `--qp-sys-color-icon` | `@qp-system-color-icon` | `#303030` (`grey-800`) | ❌ Dark 未定义 | 常规图标色 |
| | `--qp-sys-color-icon-variant` | `@qp-system-color-icon-variant` | `#808080` (`grey-600`) | ❌ Dark 未定义 | 弱级图标色（输入框内图标等） |
| **State 状态色族** | `--qp-sys-color-error` / `on-error` | `@qp-system-color-error` / `on-error` | `#ed0014` / `#ffffff` | `#ffb4a9` / `#303030` | 错误/危险态（M3 内置） |
| | `--qp-sys-color-warning` / `on-warning` | `@qp-system-color-warning` / `on-warning` | `#fbaf34` / `#ffffff` | `#ffb86f` / `#303030` | 警告态（业务扩展） |
| | `--qp-sys-color-success` / `on-success` | `@qp-system-color-success` / `on-success` | `#22b412` / `#ffffff` | `#7cdb63` / `#303030` | 成功态（业务扩展） |
| **Custom 扩展色** | `--qp-custom-color-quaternary` / `on-quaternary` | `@qp-system-color-quaternary` / `on-quaternary` | `#e02e0b` / `#ffffff` | `#ffb4a3` / `#303030` | 业务四级强调色 |
| | `--qp-custom-color-quaternary-container` | ❌ 未桥接 | ❌ Light 未定义 | `#731300` (`deep-orange-pale`) | 仅 Dark 定义 |
| | `--qp-custom-color-shadow` | `@qp-system-color-shadow` | `rgba(0, 0, 0, 0.16)` | `rgba(0, 0, 0, 0.16)` | 海拔阴影色 |
| | `--qp-custom-color-scrim` | `@qp-system-color-scrim` | `rgba(0, 0, 0, 0.32)` | `rgba(0, 0, 0, 0.32)` | 遮罩/近景阴影色 |

#### 与标准 Material 3 颜色规范的差异分析

1. **角色命名定制化**：官方 M3 已逐步弃用 `background` 并主推 5 级 `surface-container-lowest/low/default/high/highest` + `on-surface` + `on-surface-variant`；本系统 Light 主题基于原老设计稿（[m2.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/m2.md)）重新定义了 `background` 族承载文本层级（用 `background-variant` 表示次要文本、`background-container` 表示最弱/禁用文本），这与 M3 中 `container` 仅作填充底色不作文本色的原则（见 [Color颜色.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/Color颜色.md#L7)）存在一定语义背离。
2. **缺少标准 M3 角色**：未定义 `error-container / on-error-container`、`inverse-surface / inverse-on-surface / inverse-primary`、`surface-dim / surface-bright` 及 `fixed` 色系。
3. **扩展了业务实用色**：新增 `warning`、`success`、`quaternary`、`icon`、`outline-container`，更贴合 B 端/印刷电商业务需要。

---

### 3.2 Typography 排版系统

定义位于 [font-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font-palette.less) 与 [font.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font.less)，桥接位于 `projects/qpson-ngx/src/style/system/typography/*.less`。

- **双字体族解耦**（遵循 M3 Brand / Plain 分离理念）：
  - `@font-family-brand`: `'Poppins-Medium', Arial, Helvetica, sans-serif`（用于 Display / Headline）
  - `@font-family-plain`: `'Poppins-Regular', Arial, Helvetica, sans-serif`（用于 Title / Body / Label）
- **5 大角色族 × L/M/S × 5 维度 = 75 个 CSS/Less 变量**（格式 `--qp-sys-{role}-{l|m|s}-{font|size|weight|line-height|tracking}` / `@qp-system-typography-*`）：

| 角色 | 规格 | 字体族 | 当前 Size（M3 标准） | Weight | Line Height（倍比） | 当前 Tracking（M3 标准） |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- |
| **Display** | `l` | Brand | `60px` (`57px`) | `400` | `75px` (`1.25×`) | `0px` (`-0.25px`) |
| | `m` | Brand | `44px` (`45px`) | `400` | `55px` (`1.25×`) | `0px` (`0px`) |
| | `s` | Brand | `36px` (`36px`) | `400` | `45px` (`1.25×`) | `0px` (`0px`) |
| **Headline** | `l` | Brand | `32px` (`32px`) | `400` | `40px` (`1.25×`) | `0px` (`0px`) |
| | `m` | Brand | `28px` (`28px`) | `400` | `35px` (`1.25×`) | `0px` (`0px`) |
| | `s` | Brand | `24px` (`24px`) | `500` | `30px` (`1.25×`) | `0px` (`0px`) |
| **Title** | `l` | Plain | `20px` (`22px`) | `500` | `30px` (`1.5×`) | ⚠️ `16px` (`0px`) |
| | `m` | Plain | `16px` (`16px`) | `500` | `24px` (`1.5×`) | ⚠️ `16px` (`0.15px`) |
| | `s` | Plain | `14px` (`14px`) | `500` | `21px` (`1.5×`) | ⚠️ `16px` (`0.1px`) |
| **Body** | `l` | Plain | `16px` (`16px`) | `400` | `24px` (`1.5×`) | ⚠️ `16px` (`0.5px`) |
| | `m` | Plain | `14px` (`14px`) | `400` | `21px` (`1.5×`) | ⚠️ `16px` (`0.25px`) |
| | `s` | Plain | `12px` (`12px`) | `400` | `18px` (`1.5×`) | ⚠️ `32px` (`0.4px`) |
| **Label** | `l` | Plain | `14px` (`14px`) | `500` | `21px` (`1.5×`) | ⚠️ `16px` (`0.1px`) |
| | `m` | Plain | `12px` (`12px`) | `500` | `18px` (`1.5×`) | ⚠️ `32px` (`0.5px`) |
| | `s` | Plain | `10px` (`11px`, 注释弃用) | `500` | `15px` (`1.5×`) | ⚠️ `32px` (`0.5px`) |

---

### 3.3 Elevation 海拔与阴影系统

定义位于 [elevation.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/elevation/elevation.less#L1-L39)，完全以 **纯 Less 变量** 形式提供（**未定义 `:root` CSS 变量**），内部组合引用 `@qp-system-color-scrim`（近景键光阴影）与 `@qp-system-color-shadow`（远景环境阴影）：

| 层级 | Less 变量 | `box-shadow` 定义 | 设计场景 |
| :--- | :--- | :--- | :--- |
| Level 0 | `@qp-system-elevation-level-0` | `none` | 页面底布、扁平卡片 |
| Level 1 | `@qp-system-elevation-level-1` | `0px 1px 2px 0px scrim, 0px 1px 3px 1px shadow` | 可交互卡片默认态、Switch 未激活态 |
| Level 2 | `@qp-system-elevation-level-2` | `0px 0px 2px -1px scrim, 0px 0px 8px 2px shadow` | FAB 默认态、按钮/输入框 `focus-visible` 聚焦光晕、顶部栏滚动态 |
| Level 3 | `@qp-system-elevation-level-3` | `0px 1px 3px 0px scrim, 0px 4px 8px 3px shadow` | Dialog、Bottom Sheet、FAB Hover |
| Level 4 | `@qp-system-elevation-level-4` | `0px 2px 3px 0px scrim, 0px 6px 10px 4px shadow` | 高亮交互过渡层 |
| Level 5 | `@qp-system-elevation-level-5` | `0px 4px 4px 0px scrim, 0px 8px 12px 6px shadow` | Navigation Drawer、最顶层模态弹窗 |

> **与标准 M3 对照**：M3 强调“阴影 + Tonal Surface Tint（色相叠加）”共同表达海拔，尤其在深色模式下依赖表面亮度提升而非黑阴影；当前系统仅实现了双层阴影部分，未建立 `surface-tint` 叠加层。

---

### 3.4 Shape 形状与圆角系统

定义位于 [shape-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape-value.less) 与 [shape.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape.less)（同样为纯 Less 变量 + Mixin，无 `:root` CSS 变量）：

- **7 级圆角比例尺**：
  - `@qp-system-shape-corner-none`: `0px`
  - `@qp-system-shape-corner-extra-small`: `4px`（按钮、输入框、Tooltip、Snackbar）
  - `@qp-system-shape-corner-small`: `8px`（Chip、Dialog、Modal 弹窗）
  - `@qp-system-shape-corner-medium`: `12px`（Card 标准卡片）
  - `@qp-system-shape-corner-large`: `16px`（Navigation Drawer、大浮动卡片）
  - `@qp-system-shape-corner-extra-large`: `24px`（注释写 `28px`，实际为 `24px`，偏离 M3 标准 `28px`）
  - `@qp-system-shape-corner-full`: `9999px`（胶囊/全圆角、Switch、Radio、关闭按钮）
- **4 类形状 Mixin**：
  - 对称圆角：`.qp-shape-{none|extra-small|small|medium|large|extra-large|full}()`
  - 顶部突出非对称：`.qp-shape-top-large()`、`.qp-shape-top-extra-large()`（⚠️ 存在 3 值语法错误，见第六章）
  - 气泡指向型：`.qp-shape-bubble-right()`、`.qp-shape-bubble-left()`（⚠️ 存在 3 值语法错误）
  - 动态形变：`.qp-shape-morph-medium-to-small()`（常态 `12px` → 激活收缩为 `8px`）

---

### 3.5 Spacing 间距系统（8pt 原则）

定义位于 [spacing-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/spacing-value.less) 与 [spacing.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/spacing.less)：

- **14 档间距阶梯**（注意变量前缀为 `@md-system-spacing-*`，与其余模块的 `@qp-system-*` 不统一）：
  - **微观间距**：`0` (`0px`)、`1` (`4px`)、`2` (`8px`)、`3` (`12px`)
  - **宏观组件间距**：`4` (`16px`)、`5` (`24px`)、`6` (`32px`)
  - **结构级区块间距**：`7` (`40px`)、`8` (`48px`)、`9` (`64px`)
  - **页面级超大留白**：`10` (`80px`)、`11` (`96px`)、`12` (`112px`)、`13` (`128px`)
- **布局 Mixin**：
  - Gap：`.qp-gap-micro()` (`4px`)、`.qp-gap-small()` (`8px`)、`.qp-gap-base()` (`16px`)、`.qp-gap-large()` (`32px`)、`.qp-gap-section()` (`64px`)
  - Padding：`.qp-padding-base()` (`16px`)、`.qp-padding-large()` (`24px`)、`.qp-padding-dialog()` (`24px 24px 16px 24px`)
  - Screen Margin：`.qp-screen-margin-mobile()` (`16px`)、`.qp-screen-margin-tablet()` (`24px`)、`.qp-screen-margin-desktop()` (`48px`)

---

### 3.6 Motion 动效物理系统

定义位于 [motion-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/motion-value.less) 与 [motion.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/motion.less)，高度还原官方 M3 Motion 规范：

- **16 档 Duration Tokens**：
  - `short1~4`：`50ms / 100ms / 150ms / 200ms`
  - `medium1~4`：`250ms / 300ms / 350ms / 400ms`
  - `long1~4`：`450ms / 500ms / 550ms / 600ms`
  - `extra-long1~4`：`700ms / 800ms / 900ms / 1000ms`
- **7 条 Easing Tokens**：
  - `linear`: `cubic-bezier(0, 0, 1, 1)`
  - `standard` / `standard-accelerate` / `standard-decelerate`: `(0.2, 0, 0, 1)` / `(0.3, 0, 1, 1)` / `(0, 0, 0, 1)`
  - `emphasized` / `emphasized-accelerate` / `emphasized-decelerate`: `(0.2, 0, 0, 1)` / `(0.3, 0, 0.8, 0.15)` / `(0.05, 0.7, 0.1, 1)`
- **4 种 Transition Pattern Mixins**：
  - `.qp-transition-standard()`、`emphasized-enter()` / `emphasized-exit()`、`fade-through-out()` / `fade-through-in()`、`shared-axis-x-enter()`（配套 `@keyframes md-shared-axis-x-enter`）。

---

### 3.7 Responsive 响应式与断点系统

定义位于 [breakpoint-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/responsive/breakpoint-value.less) 与 [breakpoint.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/responsive/breakpoint.less)，设计规范见 [响应式断点与媒体查询角色.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/通用样式系统/响应式断点与媒体查询角色.md) 与 [响应式布局.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/响应式布局.md)：

| 屏幕角色 | 断点区间 | Less 变量与 Mixin | 栅格列数 & 水槽 | 单位与宽度策略 |
| :--- | :--- | :--- | :--- | :--- |
| **小屏 (Mobile)** | `0px ~ 767px` | `@qp-system-screen-sm-max: 767px`<br>`.respond-to-sm(@rules)` | 6 列 / 水槽 4pt（对应 `xs`/`sm`） | `rem` 优先（`body.less` 在 `≤768px` 设 `html { font-size: 14px }`），等比缩放 |
| **中屏 (Tablet)** | `768px ~ 991px` | `@qp-system-screen-md-min: 768px`<br>`@qp-system-screen-md-max: 991px`<br>`.respond-to-md(@rules)` / `.respond-above-md(@rules)` | 12 列 / 水槽 4pt（对应 `md`） | `px` 优先，固定内容宽度 `720px` |
| **大屏 (Desktop)** | `≥ 992px` | `@qp-system-screen-lg-min: 992px`<br>`.respond-to-lg(@rules)` | 24 列 / 水槽 8pt（对应 `lg`/`xl`/`xxl`） | `px` 优先，配合 [container.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/default/bootstrap/container.less) 限制最大宽度 `960 / 1140 / 1320px` |

> **与标准 M3 对比**：标准 M3 采用 Window Size Classes（Compact `<600dp`、Medium `600–839dp`、Expanded `840–1199dp`、Large `1200–1599dp`、Extra-large `≥1600dp`）；本系统为**无冲突兼容 NG-ZORRO 24 栅格与 Bootstrap 5 断点**，务实选择了 `576 / 768 / 992 / 1200 / 1400px` 体系。

---

## 四、组件样式体系与 NG-ZORRO 覆盖机制

### 4.1 三层覆盖策略

依据 [第三方UI库样式覆盖.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/第三方UI库样式覆盖/第三方UI库样式覆盖.md) 与实际落地，系统对 NG-ZORRO 采用三种手段：

1. **Less 编译期变量覆写**：在应用侧 `styles/override/ng-zorro/color.less` 覆写 `@primary-color: #009ee2` 等 AntD 全局变量（因 Less 变量延迟求值，置于 `ng-zorro-antd.less` 之后即可生效）。
2. **公共库预定义类 & 全局选择器覆写**：集中沉淀在 `projects/qpson-ngx/src/style/component/ng-zorro/`，通过“**Mixin 命名空间（`#qp.component.*`）+ 预定义类文件（`*-classes.less`）**”双层封装，再由宿主应用在 [override/ng-zorro/index.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/styles/override/ng-zorro/index.less#L1-L12) 中一次性引入。
3. **局部穿透覆写**：仅限特例场景使用 `:host ::ng-deep`。

---

### 4.2 已落地组件清单与实现细节

规划文档列出了 M3 全套 24 类组件，目前在 `projects/qpson-ngx/src/style/component/` 下**已落地 7 组 NG-ZORRO 适配 + 2 组标准组件骨架**：

| 组件 | 实现路径 | 暴露方式（Mixin / 全局类名） | 核心 M3 样式特征 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **Button 按钮** | `component/ng-zorro/button/` | `#qp.component.nzbutton.styling(@styling, @size)`<br>18 个预设类：`.qp-nzbtn-{filled\|outlined\|text\|filled-danger\|outlined-danger\|text-danger}-{small\|medium\|large}` | • 圆角 `4px` (`extra-small`)<br>• 尺寸：S `24px`/M `36px`/L `40px`<br>• Outlined 用 `::after` 实现 M3 State Layer（Hover `8%` / Active `16%`）；Filled/Text 用 `filter: brightness(1.08 / 1.16)`<br>• Focus 使用 `elevation-level-2`<br>• 内置 Loading 态文字缩 0 保宽 + 绝对居中 | ✅ 已在 QPMN/OEM 全局注入<br>⚠️ 存在字号 Bug（见 P0-1） |
| **Modal 模态框** | `component/ng-zorro/modal/` | `#qp.component.nzmodal.styling.modal(@size)`<br>5 个预设类：`.qp-nzmodal-modal-{fullscreen\|extra-small\|small\|medium\|extra-large}` | • 宽度：XS `384px` / S `576px` / M `768px` / XL `80%` / Fullscreen `100%`<br>• 圆角 `8px` (`small`)，头/尾高度 `64px`（Fullscreen `56px`），去边框<br>• Footer 自动套用 `nzbutton` `outlined`/`filled` medium<br>• 由 `QpBusinessModalService` / `QpFullScreenModalService` 自动挂类 | ✅ 稳定在线使用 |
| **Dialog 提示框** | `component/ng-zorro/dialog/` | `#qp.component.nzmodal.styling.dialog(@size)`<br>2 个预设类：`.qp-nzmodal-dialog-{extra-small\|small}` | • 宽度 XS `384px` / S `576px`，内容区 `padding: 0 24px`，自定义滚动条 | ✅ 已全局注入 |
| **Business Dialog 业务框** | `component/ng-zorro/business/business-dialogs/` | `#qp.component.business.styling.business-dialogs()`<br>1 个预设类：`.qp-business-business-dialogs` | • 固定 `304px × 172px`，圆角 `8px`，居中 Footer 按钮 | ✅ 已全局注入<br>⚠️ 存在双份重复文件 |
| **Checkbox 复选框** | `component/ng-zorro/checkbox/` | `#qp.component.nzcheckbox`<br>**直接全局覆写** `.ant-checkbox` / `.ant-checkbox-wrapper` | • `16×16px`、`4px` 圆角；关闭 AntD 波纹<br>• `::before` 实现 `32×32px` 圆形 `16%` 透明度按压/聚焦光晕（M3 State Layer） | ✅ 已全局注入 |
| **Radio 单选框** | `component/ng-zorro/radio/` | `#qp.component.nzradio`<br>**直接全局覆写** `.ant-radio` / `.ant-radio-wrapper` | • 外框 `16×16px`、内圆点 `10×10px`、`9999px` 圆角<br>• `::before` 实现 `32×32px` 圆形 `16%` 按压/聚焦光晕 | ✅ 已全局注入 |
| **Switch 开关** | `component/ng-zorro/switch/` | `#qp.component.nzswitch`<br>**直接全局覆写** `.ant-switch`（含 `.ant-switch-small`） | • M `40×24px`（滑块 `18px`）/ S `32×20px`（滑块 `14px`）<br>• 激活态采用 `--qp-sys-color-success` 绿，取消按压拉伸<br>• `::before` 实现外扩 `4px` `16%` 光晕 | ✅ 已全局注入<br>⚠️ 禁用色硬编码 |
| **Notification 通知框** | `component/ng-zorro/Notification/` | `#qp.component.notification.size(@size)` | • 仅定义 `xtra-small` (`400×200px`)，无 `*-classes.less`，未被宿主全局引入 | 🚧 半成品 + 拼写/大小写错误 |
| **Card 卡片（AntD微调）** | `styles/override/ng-zorro/ant-card/` | `.ant-card-head` 全局微调 | • 去除底部边框、`min-height: 48px` | 🚧 仅微调头部 |
| **Tooltip / Foundation** | `component/ng-zorro/tooltip/` & `foundation/` | 无 | • 全为空文件占位 | ⏳ 待建设 |
| **Standard 原生 Button/Card** | `component/standard/button/` & `card/` | `#qp.component.button` / `#qp.component.card` | • 原生 HTML 骨架，存在新旧两套目录；未在应用侧启用 | 🚧 停滞/存在失效引用 |

---

## 五、动态主题切换与字体/图标基建现状

1. **亮暗主题切换机制（仅完成构建端，运行时缺失）**：
   - 设计文档 [样式切换.md](file:///d:/project/ng2-qpson/doc/design/样式系统/样式系统-V2/样式切换.md) 规划通过 `data-theme="dark"` 动态切换 CSS 变量。
   - 实际 [angular.json](file:///d:/project/ng2-qpson/angular.json#L486-L497) 采取了**独立样式表 Bundle** 方案（`theme-default-light` `inject: true`，`theme-default-dark` `inject: false`），且两份主题均直接写入 `:root` 选择器。
   - **现状**：全仓未实现任何 `ThemeService` 或动态 `<link>` / `data-theme` 切换代码，且 Dark 主题变量名与 Light 不兼容（见 P1-2）。
2. **字体体系**：
   - `theme/common/poppins/` 内嵌 `Poppins-Regular/Medium/Bold.otf` 三份字重文件；同时 `styles/fonts/poppins/` 仍保留一份完全冗余的历史副本（未被当前 `styles/index.less` 引入）。
3. **图标体系**：
   - 应用侧通过 `styles/icon.less` 统一加载 6 套自研 iconfont（`qpmn`、`large-font-icon`、`button-icon`、`tips-image`、`link-icon`、`icon-font`），配合 `@ant-design/icons-angular` inline SVG 资产。

---

## 六、深度代码审计：问题清单与优化建议

### P0 — 明确 Bug 与构建/样式失效项（建议优先修复）

| 编号 | 位置 | 问题描述 | 修复建议 |
| :--- | :--- | :--- | :--- |
| **P0-1** | [button/size.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/size.less#L6-L41) | 按钮 S/M/L 三档均将 `font-family` 变量误赋给了 `font-size`：<br>`font-size: @qp-system-typography-body-m-font;`（L6）<br>`font-size: @qp-system-typography-body-l-font;`（L23, L41）<br>浏览器会因属性值非法直接丢弃整条 `font-size` 声明。 | 改为 `@qp-system-typography-body-m-size` / `@qp-system-typography-body-l-size`（或按 M3 按钮规范改用 `label-l-size` / `label-m-size`）。 |
| **P0-2** | [font.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font.less#L118-L214)（QPMN & OEM 同步存在） | Title / Body / Label 所有 `--qp-sys-*-tracking` 变量值为 **`16px`** 或 **`32px`**（应为 `0.16px` / `0.32px` 或 `0.016em` 级）。因字距过大完全不可用，全仓 7 处引用（`dialog.less`、`modal.less`、`modal/size.less`、`oem-*-editor`、`composite-editor-modal`）全部被迫注释。 | 与 UI 设计核对后修正为正确的 `px` 或 `em` 值（参考 M3：`0px` ~ `0.5px`），并恢复组件中注释的 `letter-spacing`。 |
| **P0-3** | [ng-zorro/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/index.less#L10) & [Notification/szie.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/Notification/szie.less) | 1. 磁盘目录/文件名为大写 `Notification/Notification.less`，但 `index.less` 导入路径为小写 `./notification/notification.less`，在 **Linux CI/CD 大小写敏感文件系统下将直接编译报错**。<br>2. 文件名拼写错误 `szie.less`，尺寸名拼写错误 `xtra-small`。 | 统一改为全小写 `notification/notification.less`、`size.less` 及 `extra-small`。 |
| **P0-4** | [shape/shape.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape.less#L40-L68) | 非对称圆角 Mixin 全为 **3 值写法**，与 CSS `border-radius` 四角顺时针规则冲突：<br>• `.qp-shape-top-large()`：`16px 0px 0px` → 实际仅左上角圆角，右上角变 `0px`。<br>• `.qp-shape-bubble-right()`：`12px 12px 12px` → 四角全圆角，无直角。<br>• `.qp-shape-bubble-left()`：`12px 12px 0px` → 右下角为 `0px` 而非左下角。<br>另 [shape-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/shape-value.less#L40-L42) 注释 `28px` 与实值 `24px` 矛盾。 | 补全 4 值写法（如 `top-large`: `@corner @corner 0px 0px`；`bubble-right`: `@m @m 0px @m`；`bubble-left`: `@m @m @m 0px`）；统一 `extra-large` 注释与数值。 |
| **P0-5** | [motion/motion.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/motion.less#L14-L36) | `.qp-transition-standard(@properties: "all")` 等 3 个 Mixin 默认参数带双引号，编译产出 `transition-property: "all";` 为非法 CSS。 | 去掉引号改为 `@properties: all`。 |
| **P0-6** | [standard/button/styling.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/standard/button/styling.less#L4-L51)、[standard/card/styling.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/standard/card/styling.less#L3-L7)、[qp-fraction-input.component.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/basic/input/qp-fraction-input/qp-fraction-input.component.less#L59-L94) | 1. `standard/button/styling.less` 与 `qp-fraction-input` 引用了**不存在的 CSS 变量**：`var(--qp-sys-elevation-level-2)`、`var(--qp-sys-shape-corner-extra-small)`、`var(--qp-sys-color-on-background-dark)`，导致阴影/圆角/禁用色静默失效。<br>2. `standard/card/styling.less` 仍调用已被注释的 `#qp.system.color.surface()[value]` 语法，且 L7 把 `@qp-card-border-color` 误赋给 `@styling-card-text-color`。 | 统一改为 `@import (reference) 'qpson-ngx/src/style/system/index.less'` 并使用 `@qp-system-*` 变量；或将 Elevation / Shape 也导出为 `:root` CSS 变量；修复 `card/styling.less`。 |

---

### P1 — 架构一致性与跨应用复用阻塞项

| 编号 | 位置 | 问题描述 | 优化建议 |
| :--- | :--- | :--- | :--- |
| **P1-1** | [motion/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/motion/index.less)、[shape/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/shape/index.less)、[spacing/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/index.less) | 三个子模块 `index.less` **仅导入了 `*-value.less`，未导入 `motion.less` / `shape.less` / `spacing.less`**。这导致业务组件通过 `@import (reference) 'qpson-ngx/src/style/system/index.less'` 引入总线时，无法调用 `.qp-shape-*`、`.qp-gap-*`、`.qp-padding-*`、`.qp-transition-*` Mixin（全仓统计使用次数均为 `0`）。 | 在各子模块 `index.less` 中补齐 `@import (reference) './shape.less'`、`./spacing.less`、`./motion.less`，打通单点总线入口。 |
| **P1-2** | [light/variable/color.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/light/variable/color.less) vs [dark/variable/color.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/default/dark/variable/color.less) | Light 与 Dark 两套 `:root` 变量 Schema 严重脱节：Dark 缺少 `--qp-sys-color-background*`、`surface-variant`、`outline-container`、`icon*`、`on-*-container` 等全部 Light 新增变量；Light 又缺少 Dark 中的 `surface-container*`、`on-surface*`。且 `qpson-ngx/src/style/system/color/` 未桥接 `on-*-container`。 | 制定单一权威的 Color Token Contract，同步重构 Dark 主题并补充 `ThemeService`（推荐使用 `[data-theme="dark"]` 或动态 `<link>` 切换）。 |
| **P1-3** | [ng2-pop-print/src/theme/](file:///d:/project/ng2-qpson/projects/ng2-pop-print/src/theme/default/light/variable/color.less) & [styles/index.less](file:///d:/project/ng2-qpson/projects/ng2-pop-print/src/styles/index.less) | `ng2-pop-print` 滞留在 V1 主题，未升级 `--qp-sys-*` 变量也未引入 `qpson-ngx` 的 7 组 `*-classes.less`，与 `qpson-ngx` 共享组件存在样式割裂。 | 将 `ng2-pop-print` 升级对齐至 V2 主题体系。 |
| **P1-4** | `ng2-qp-market-network` vs `ng2-qpson-oem` 的 `src/theme/` 与 `src/styles/` | 两个应用的 `theme/`（色板、颜色、字体）与 `styles/override/ng-zorro/color.less` **几乎 100% 文本拷贝冗余**，修改一处必须手动同步多份；同时 `override/ng-zorro/color.less` 仍硬编码 AntD 默认的 `@success-color: @green-6`、`@warning-color: @gold-6`、`@error-color: @red-5`、`@border-radius-base: 2px`、`@font-family: -apple-system...`，与 M3 品牌色/圆角/Poppins 字体未打通。 | 将公共基础主题（Poppins 字体定义、默认 QPMN 品牌色板、NG-ZORRO Less 变量基准映射）下沉至 `qpson-ngx/src/style/theme-base/`，各应用仅覆盖自身差异变量；将 `color.less` 中的状态色/圆角/字体对齐 M3 基准值。 |
| **P1-5** | [styles/component/ng-zorro/modal.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/styles/component/ng-zorro/modal.less#L1-L11) | 因 `styles/component/index.less` 加载顺序晚于 `styles/override/ng-zorro/index.less`，其中硬编码的 `.ant-modal-content .ant-modal-close nz-icon.ant-modal-close-icon { padding: 5px; &:hover { background-color: #dddddd; } }` 会覆盖 `qpson-ngx` 中基于 Token 的弹窗关闭按钮样式。 | 移除冗余的 `styles/component/ng-zorro/modal.less`，统一收敛由 `qpson-ngx` 控制。 |

---

### P2 — 工程规范、卫生与演进治理项

1. **变量前缀统一**：[spacing-value.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/system/spacing/spacing-value.less) 使用 `@md-system-spacing-*`，而其它 6 大系统均使用 `@qp-system-*`，建议提供 `@qp-system-spacing-*` 别名并逐步收敛。
2. **清理重复与死代码文件**：
   - `business/business-dialogs/` 下同时存在 [business-dialog.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/business/business-dialogs/business-dialog.less) 与 [Business-Dialogs.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/business/business-dialogs/Business-Dialogs.less)，应删除废弃版本。
   - [ng-zorro/button/styling.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/button/styling.less#L255-L300) 中 3 个 danger mixin 重复定义了两遍，且变量 `@styling-button-backgorund-color` 拼写错误。
   - [default/ng-zorro/index.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/default/ng-zorro/index.less) 引用了不存在的 `./modal/index.less`；`styles/component/standard/button.less` 引用了不存在的 `qpson-ngx/src/style/default/standard/button.less`。
   - `component/standard/button/` 内存在旧实验目录 `index/` 与新版 `button.less` 并存；`styles/fonts/poppins/` 与 `theme/common/poppins/` 重复存放 `.otf` 字体文件。
3. **`@font-face` 字重映射优化**：[font-palette.less](file:///d:/project/ng2-qpson/projects/ng2-qp-market-network/src/theme/common/poppins/font-palette.less#L2-L19) 将 3 个 `.otf` 文件拆成 `Poppins-Regular` / `Poppins-Medium` / `Poppins-Bold` 三个独立 `font-family`（均设 `font-weight: normal`），却在 `font.less` 中对 `Poppins-Regular` 施加 `font-weight: 500`，容易触发浏览器**伪粗体合成（faux-bold）**。建议合并为单一 `font-family: 'Poppins'`，分别声明 `font-weight: 400 / 500 / 700`。
4. **用 CSS `color-mix()` 替代硬编码派生色**：[switch.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/style/component/ng-zorro/switch/switch.less#L27-L28) 因 Less `lighten()` 不支持 CSS 变量而硬编码了 `#eaeaea` 和 `#84f178`；而 [qp-fraction-input.component.less](file:///d:/project/ng2-qpson/projects/qpson-ngx/src/lib/basic/input/qp-fraction-input/qp-fraction-input.component.less#L7-L10) 已验证现代 CSS `color-mix(in srgb, var(--qp-sys-color-...), #ffffff 16%)` 可行，统一采用 `color-mix()` 可确保暗黑/换肤时派生色自动联动。
5. **提升业务层落地与 Lint 守护**：目前业务页面硬编码 Hex 色值比例依然偏高（QPMN 29/45、OEM 30/46），且 [.stylelintrc.json](file:///d:/project/ng2-qpson/.stylelintrc.json) 的 `rules` 为空对象。建议补充基础 Stylelint 规则（禁止新增 `!important`、告警硬编码色值、限制非 `:host` 包裹的 `::ng-deep`），并持续补齐高频缺失组件覆写（**Input / Select / Table / Tabs / Tag(Chip) / Tooltip / Pagination**）。

---

## 七、建议演进路线图

```mermaid
flowchart LR
    P1["阶段一：止血修复\n修复P0的6类Bug\n打通system/index.less总线\n清理重复与断链文件"]
    P2["阶段二：跨应用统一\n下沉公共Theme基线到qpson-ngx\n对齐Light/Dark变量Contract\n升级ng2-pop-print至V2\n对齐NG-ZORRO color.less变量"]
    P3["阶段三：组件补齐与治理\n补全Input/Select/Table/Tabs/Tooltip等M3覆写\n落地ThemeService与data-theme切换\n补全Stylelint规则守护增量代码"]

    P1 --> P2 --> P3
```
