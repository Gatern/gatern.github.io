# HARDCORE.md — Gatern · Hardcore Admin Theme

> 本文件是 **Hardcore** 项目的**权威项目文档 (authoritative project document)**。
> Hardcore 是 Gatern 平台下的一个子项目;本文件继承 `CLAUDE.md` 的全部平台级原则,
> 仅记录 Hardcore 的**差异、设计决策与治理规则**。两者冲突时,平台级原则以 `CLAUDE.md` 为准,
> Hardcore 范围内的具体规则以本文件为准。

-----

## 0. 文档元信息 (Document Meta)

|项目      |内容                                                           |
|--------|-------------------------------------------------------------|
|文档名称    |HARDCORE.md — Gatern · Hardcore Admin Theme                  |
|当前版本    |**v1.0** (Foundation / 地基定稿版)                                |
|父文档     |`CLAUDE.md`(平台级锚点,本文件继承其原则)                                  |
|状态      |🟢 架构、视觉系统、主题模式、本地化策略、组件契约均已定稿;尚未进入实现                         |
|依据来源    |实拆 `blend_tar.gz`、`adminx.tar`、`lara.tar`(分析于 2026-06);项目对话决策|
|WHMCS 版本|**8.12.1**(用户提供;明确**不升级**,只做二次开发)                            |
|维护者     |平台所有者 + Claude                                               |

### 0.1 标记图例 (Legend)

- ✅ **已确认事实 (Confirmed Fact)** — 来自实拆真实模板或用户明确陈述,附来源
- 🔒 **设计决策 (Design Decision · Locked)** — 已拍板,实现须遵守,变更需走变更记录
- 🔮 **未来计划 (Future Plan)** — 方向已认可,但不在当前阶段实现
- ❓ **开放问题 (Open Question)** — 尚无答案
- ⚠️ **待实现期核实 (Verify at Implementation)** — 需在测试环境确认,不阻塞规划

### 0.2 已废弃方向 (Superseded — 主动记录以防误读)

项目中途曾探讨将 Hardcore 设计为**独立运营平台**(凌驾 WHMCS/V2RaySocks 之上,含 Customer 360、节点/流量接管、独立后端与数据库)。该方向已被**明确撤回**。
当前阶段 Hardcore **仅是 WHMCS 后台主题**。独立平台属于远期可能性,见 §11 未来计划,不构成当前任何设计依据。此处记录是为避免未来翻阅历史时误解,而非遗漏。

-----

## 1. 项目愿景 (Project Vision)

🔒 Hardcore 是一套**全新的 WHMCS 后台主题 / 管理界面层**,目标:在**不改 WHMCS 核心、不替换业务逻辑**的前提下,
深度重塑 WHMCS 8.12.1 后台的视觉与信息层级,使其成为一个**冷静、现代、高可读、dark-first、Apple CarPlay 气质**的管理界面,
更贴合 Gatern 的个人运营习惯。

“重建 (rebuild)” 的确切含义:

- 不在 adminx 上打补丁,不直接拷贝 Lara;两者**仅作视觉与结构参考**。
- 以 WHMCS 官方 **blend 模板为兼容基线**。
- 建立干净、可维护、令牌驱动的主题架构,**尽量以 CSS 取代运行时 jQuery DOM hack**。
- 视觉与结构最终**超越 adminx 与 Lara**,但身份完全由 Hardcore 自己长出。

🔮 远期 Hardcore 可能逐步纳入更多运营数据或更深平台功能,但那不是当前阶段。

-----

## 2. 范围与非目标 (Scope & Non-Goals)

### 2.1 范围内 (In Scope) 🔒

- WHMCS admin 主题结构(`console/templates/hardcore/`)
- 仪表盘重设计(磁贴优先)
- 导航重设计(顶栏 + 上下文边栏)
- 布局系统(app-shell)
- 视觉系统(tokens / 组件)
- 卡片、磁贴、表格、表单等后台 UI 组件
- 可用性与信息层级优化
- 主题模式(Light / Dark / Auto)
- 三语本地化(EN / SC / TC)的 Hardcore 原生文案
- 仅在**确有必要**时引入一个**极薄的可选 addon**

### 2.2 非目标 (Non-Goals · 当前阶段明确不做) 🔒

- ❌ 不做独立运营平台
- ❌ 不接管 V2RaySocks / Xboard / 节点 / 流量数据
- ❌ 不设计 Customer 360
- ❌ 不替换 WHMCS 业务逻辑(计费/发票/支付/客户仍以 WHMCS 为唯一权威)
- ❌ 不修改任何 WHMCS 核心 PHP 文件
- ❌ 不引入用户可选强调色 / 不做随意配色自定义
- ❌ 不为 EN/SC/TC 以外的语言做设计

-----

## 3. 已确认的 WHMCS 后台事实 (Confirmed Findings)

✅ 以下全部来自实拆 `blend / adminx / lara`(2026-06),为后续实现的事实依据。

### 3.1 模板机制

- ✅ admin 模板路径:`console/templates/<name>/`。
- ✅ 每个管理员可**单独选择**后台模板 → 这是 Hardcore 的**灰度与回滚手段**(测试账号切 Hardcore,生产其他人不受影响,切回即回滚)。
- ✅ blend 模板文件(2025-01 版)是完整文件契约的权威清单(见 §4.1)。

### 3.2 外壳层 (A 层,可安全重建)

✅ 由模板控制、可重写、零业务风险:
`header.tpl` `footer.tpl` `nav.tpl` `sidebar.tpl` `homepage.tpl` `includes.tpl`
`intellisearch-results.tpl` `internal-error.tpl` `generate-password.tpl` `authconfirm.tpl`
`client-paymethods.tpl` `client-paymethods-rows.tpl` `clientssummary.tpl` `viewticket.tpl`
`viewticketcustomfields.tpl` `systemhealthandupdates.tpl` `affiliates/*`,以及 `css/ js/ images/ img/ fonts/`。

### 3.3 内容区 (B 层,核心控制)

- ✅ 内容区主体 HTML 在 `header.tpl` 打开、`footer.tpl` 关闭之间,**由核心 PHP 硬编码生成**,模板碰不到。
- ✅ 只能以两种方式改造:① CSS 覆盖;② JS 结构性搬运。

### 3.4 模板契约变量(stock 实际消费)

- ✅ 全局:`$charset $pagetitle $template $versionHash $datepickerformat $csrfToken $jquerycode $jscode $globalAdminWarningMsg $sidebar $minsidebar $phoneNumberInputStyle $contentAreaClasses $isCustomHeader $_ADMINLANG`
- ✅ Hook 注入口(渲染但不可自创内容):`$headoutput` `$headeroutput` `$footeroutput`
- ✅ 静态助手:`\WHMCS\View\Asset::fontCssInclude()`、`WebHelper::getBaseUrl()`、`AdminServiceProvider::getAdminRouteBase()`、`routePath('...')`、`{lang key='...'}`
- ✅ 首页:`$infobox $addons_html $widgets $hiddenWidgets $homepagePromotionCarousel $staticWidgets $sortableWidgets $generateInvoices $creditCardCapture`
- ✅ includes:`$admin_notes $clientLimitNotification`

### 3.5 导航架构

- ✅ **两套独立导航**:`nav.tpl`(顶部)+ `sidebar.tpl`(左侧上下文,按 `$sidebar` 取值分支:home/clients/orders/billing/support/reports/utilities/logs/addonmodules)。
- ✅ 导航**完全硬编码**,WHMCS **不提供**通用数据驱动导航树。
- ✅ 必须**原样保留**的动态接口:
  - 权限闸 `{if in_array("...", $admin_perms)}`
  - addon 菜单 `{foreach from=$addon_modules key=module item=displayname}`(addon 进入导航的唯一通道)
  - 工单计数 `{foreach $menuticketstatuses as $status}`
  - hook 边栏注入 `{foreach $sidebaroutput as $output}`

### 3.6 Widget 系统

- ✅ Widget 为对象,模板侧契约:`getId()` `getTitle()` `getColumnSize()` `showWrapper()` `render()`。
- ✅ 首页遍历 `$staticWidgets` / `$sortableWidgets` 调 `->render()`,套 Bootstrap `.panel` 外壳,默认 **Masonry.js** 瀑布流。
- ✅ 自定义磁贴的官方、无 addon 路径 = 写自己的 widget 类;⚠️ 其基类/注册签名待对照 8.12.1 文档核实。

### 3.7 运行时硬契约(必须保留)

- ✅ `header.tpl` 加载的 `js/vendor.min.js` + `js/scripts.min.js` 承载 jQuery / Bootstrap(弹窗/下拉)/ DataTables / Masonry / WHMCS 自身行为。
- ✅ `includes.tpl` 含核心 JS 依赖的弹窗:`#modalAjax`(全站 `open-modal` 目标)、`#modalMyNotes/#frmMyNotes`、`#clientLimitNotification`。
- ✅ 这些 JS 与弹窗结构/ID **必须保留**;`footer.tpl` 的版权行**不可移除**(license 要求)。
- ✅ **要砍的是 adminx 额外加的 DOM 黑魔法,绝非 WHMCS 自带核心 JS——后者必须留。**

-----

## 4. 主题与代码架构 (Theme Architecture)

### 4.1 P0-1 文件清单(与 blend 完全对等) 🔒

P0-1 原则:**先一字不差复制 blend 全套**,确保零报错跑通,作为基线(非终点)。不可省略任何文件。
完整结构见 §10 路线图所述;关键约束:`js/vendor.min.js` 与 `js/scripts.min.js` 在 P0 **沿用 blend 版本不动**。

### 4.2 目标目录结构 🔒

```
console/templates/hardcore/
├── *.tpl                            # 外壳与页面模板(逐步重写)
├── partials/                        # nav/topbar/sidebar/widget-card 等 {include} 拆块
├── css/
│   ├── tokens.css                   # ① 令牌层:唯一真相源(含 light/dark)
│   ├── base.css                     # ② 基础层:reset + app-shell (Grid)
│   ├── components.css               # ③ 组件层:tile/card/table/btn/form/modal 皮肤
│   ├── content.css                  # ④ 覆盖层:内容区 CSS-first 收编(按 $sidebar 分段)
│   ├── utilities.css                # ⑤ 工具层:原子辅助类
│   └── hardcore.css                 # 入口:@import ①~⑤
├── js/
│   ├── vendor.min.js  scripts.min.js  # ★WHMCS 核心,不动
│   ├── hc-theme.js                  # 主题模式切换与持久化
│   ├── hc-i18n.js                   # 语言解析与切换
│   └── hc-enhance.js                # 仅结构性 DOM 增强;声明式、幂等、无业务逻辑
├── lang/
│   ├── en.json                      # 基准语言;仅 Hardcore 原生字符串
│   ├── zh-CN.json
│   └── zh-TW.json
└── fonts/  images/  img/
```

### 4.3 CSS 五层级联 🔒

|层           |文件            |职责                     |依赖                 |
|------------|--------------|-----------------------|-------------------|
|① Tokens    |tokens.css    |设计决策唯一真相源              |无                  |
|② Base      |base.css      |reset、排版基线、app-shell 骨架|Tokens             |
|③ Components|components.css|可复用组件皮肤                |Tokens             |
|④ Content   |content.css   |收编 WHMCS 核心内容区         |Tokens + Components|
|⑤ Utilities |utilities.css |原子辅助类                  |Tokens             |

### 4.4 不可违反的架构纪律 🔒

1. 组件**只消费语义令牌**,绝不写死颜色/像素,绝不消费原始调色板。
1. WHMCS 核心 JS 必须在位;`hc-*.js` 只做增量。
1. 模板内**零硬编码英文**(WHMCS 原生 `$_ADMINLANG`/`{lang}` 除外)。
1. 主题/语言偏好读写走一个**薄抽象**(P0 落 localStorage),未来换 DB 只改一处。

-----

## 5. 设计系统治理 (Design System Governance)

### 5.0 治理原则 🔒

- **tokens 是唯一真相源**:任何颜色/间距/圆角/阴影/字阶只能来自 `tokens.css`。
- **双层令牌**:Primitive(原始调色板/刻度)→ Semantic(角色化、固定身份);组件只用 Semantic。
- **固定身份**:仅 1 个强调色 + 4 个状态色;**不暴露用户自定义配色**;主题只切 Light/Dark,不切配色。
- **dark-first**:dark 为主身份,light 为次;层级以表层亮度为主、阴影为辅。
- **实现前先定组件契约**(见 §8),再写 components.css。

### 5.1 令牌命名规范 🔒

- 统一前缀 `--hc-`(隔离 Bootstrap/WHMCS)。
- Primitive:`--hc-<category>-<scale>`;Semantic:`--hc-<category>-<role>[-<variant>]`。
- 切换 Light/Dark 仅重映射语义层取值,组件零改动。

### 5.2 颜色 · 语义令牌取值 🔒

|Token                       |Dark(主)                |Light(次)               |用途       |
|----------------------------|-----------------------|-----------------------|---------|
|`--hc-color-surface-base`   |`#0B0E13`              |`#F4F6FA`              |页面最底背景   |
|`--hc-color-surface-raised` |`#151A22`              |`#FFFFFF`              |磁贴/卡片    |
|`--hc-color-surface-overlay`|`#1B2230`              |`#FFFFFF`              |弹窗/下拉    |
|`--hc-color-surface-input`  |`#0E1218`              |`#F7F9FC`              |表单输入(凹陷) |
|`--hc-color-surface-glass`  |`rgba(16,20,28,.72)`   |`rgba(255,255,255,.72)`|玻璃面板基底   |
|`--hc-color-border-subtle`  |`rgba(255,255,255,.07)`|`rgba(16,24,40,.08)`   |默认描边     |
|`--hc-color-border-strong`  |`rgba(255,255,255,.13)`|`rgba(16,24,40,.14)`   |强调描边     |
|`--hc-color-text-primary`   |`#EAEEF5`              |`#111722`              |正文/标题    |
|`--hc-color-text-secondary` |`#A4AEBF`              |`#4B5563`              |次要文本     |
|`--hc-color-text-muted`     |`#6C7686`              |`#8A93A2`              |弱化/占位    |
|`--hc-color-text-inverse`   |`#0B0E13`              |`#FFFFFF`              |强调色之上文字  |
|`--hc-color-accent`         |`#3EA6FF`              |`#1E7FE0`              |★唯一固定强调色 |
|`--hc-color-accent-hover`   |`#5CB4FF`              |`#1669C2`              |强调悬停     |
|`--hc-color-accent-soft`    |`rgba(62,166,255,.14)` |`rgba(30,127,224,.10)` |强调底纹/徽章背景|
|`--hc-color-focus-ring`     |`rgba(62,166,255,.50)` |`rgba(30,127,224,.40)` |焦点环      |
|`--hc-color-success`        |`#34D399`              |`#15A45C`              |成功/已付/在线 |
|`--hc-color-success-soft`   |`rgba(52,211,153,.14)` |`rgba(21,164,92,.12)`  |成功底纹     |
|`--hc-color-warning`        |`#F5B544`              |`#C77A09`              |待处理/告警   |
|`--hc-color-warning-soft`   |`rgba(245,181,68,.15)` |`rgba(199,122,9,.12)`  |告警底纹     |
|`--hc-color-danger`         |`#F87171`              |`#DC2626`              |失败/逾期/危险 |
|`--hc-color-danger-soft`    |`rgba(248,113,113,.14)`|`rgba(220,38,38,.10)`  |危险底纹     |
|`--hc-color-info`           |`#58B0FF`              |`#2563EB`              |中性提示     |
|`--hc-color-info-soft`      |`rgba(88,176,255,.14)` |`rgba(37,99,235,.10)`  |提示底纹     |

### 5.3 排版字阶(主题无关) 🔒

字族:

```
--hc-font-family-base: "Open Sans", -apple-system, BlinkMacSystemFont, "Segoe UI",
    "PingFang SC", "PingFang TC", "Microsoft YaHei", "Microsoft JhengHei",
    "Noto Sans CJK SC", "Noto Sans CJK TC", sans-serif
--hc-font-family-mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace
```

|Token               |rem  |px|用途       |
|--------------------|-----|--|---------|
|`--hc-font-size-100`|.75  |12|标注/表格次要  |
|`--hc-font-size-200`|.8125|13|密集正文/表格  |
|`--hc-font-size-300`|.875 |14|**正文默认** |
|`--hc-font-size-400`|1    |16|舒适正文     |
|`--hc-font-size-500`|1.125|18|小标题      |
|`--hc-font-size-600`|1.375|22|区块标题/磁贴数值|
|`--hc-font-size-700`|1.75 |28|页面标题     |
|`--hc-font-size-800`|2.25 |36|仪表盘主指标   |
|`--hc-font-size-900`|3    |48|超大统计(罕用) |

字重:regular 400 / medium 500 / semibold 600 / bold 700(标题偏好 500–600)。
行高:tight 1.2 / snug 1.35 / normal 1.5 / relaxed 1.7。
字距:tight -0.01em / normal 0 / wide 0.04em(全大写小标签)。

### 5.4 间距刻度(8 基准 + 4 半步) 🔒

`0`=0 · `1`=4 · `2`=8 · `3`=12 · `4`=16 · `5`=20 · `6`=24 · `7`=32 · `8`=40 · `9`=48 · `10`=64 · `11`=80 · `12`=96(px;令牌名 `--hc-space-N`)。

### 5.5 圆角刻度(偏大,CarPlay) 🔒

`--hc-radius-sm`=6 · `-md`=10 · `-lg`=14 · `-tile`=20 · `-pill`=999 · `-full`=50%(px)。

### 5.6 层级与表层体系 🔒

|级别         |表层                     |阴影      |描边           |场景       |
|-----------|-----------------------|--------|-------------|---------|
|elevation-0|surface-base           |无       |无            |页面背景     |
|elevation-1|surface-raised         |shadow-1|border-subtle|磁贴/卡片(静止)|
|elevation-2|surface-raised(+亮)     |shadow-2|border-strong|悬停/弹出    |
|elevation-3|surface-overlay + glass|shadow-3|border-strong|弹窗/下拉    |

### 5.7 阴影 / 玻璃 / 动效 / 层叠 / 布局 🔒

阴影:

|Token          |Dark                         |Light                           |
|---------------|-----------------------------|--------------------------------|
|`--hc-shadow-1`|`0 1px 2px rgba(0,0,0,.40)`  |`0 1px 2px rgba(16,24,40,.06)`  |
|`--hc-shadow-2`|`0 6px 20px rgba(0,0,0,.45)` |`0 6px 20px rgba(16,24,40,.10)` |
|`--hc-shadow-3`|`0 16px 48px rgba(0,0,0,.55)`|`0 16px 48px rgba(16,24,40,.16)`|

玻璃:`--hc-blur-panel: blur(16px) saturate(150%)` · `--hc-blur-overlay: blur(24px) saturate(150%)`
动效:`--hc-duration-fast:120ms / base:200ms / slow:320ms`;`--hc-ease-standard:cubic-bezier(.2,0,.2,1) / ease-emphasized:cubic-bezier(.2,0,0,1)`(reduced-motion 全关)
层叠序:`sidebar:100 / topbar:200 / dropdown:1000 / modal-backdrop:1040 / modal:1050 / toast:1100 / tooltip:1200`(modal 段对齐 Bootstrap)
布局:`topbar-h:56 / sidebar-w:248 / sidebar-w-min:64 / content-max-w:1440 / tile-min-w:248`(px)
断点:`sm:576 / md:768 / lg:992 / xl:1200 / xxl:1440`(对齐 WHMCS 所用 Bootstrap;⚠️ 实现期核实其版本)

### 5.8 CarPlay 视觉语言(固定身份) 🔒

- 暗色优先;底色用近黑而非纯黑;整体冷静、克制。
- 层级靠表层亮度三级(base/raised/overlay),阴影辅助。
- 大圆角磁贴为仪表盘主单元;间距充裕。
- 高对比正文;次要信息靠 muted 而非多色。
- 克制配色:1 强调色 + 4 状态色,无彩虹、无自定义。
- 玻璃有节制:仅 topbar / modal / 下拉,不铺满磁贴。
- 图标领衔导航;仪表盘优先;低噪(少边框,靠间距与层级)。
- 动效冷静、短时长、尊重 reduced-motion。
- 排版沿用 WHMCS 已加载的 Open Sans,零新增依赖。

-----

## 6. 主题模式架构 (Theme Mode) 🔒

- **机制**:`<html data-theme="light|dark">`;语义令牌在 `:root[data-theme=...]` 两组下分别赋值,组件零感知。
- **三态模型**:偏好 preference ∈ `{light,dark,auto}`(存 `localStorage["hc.theme"]`)→ 生效值 effective ∈ `{light,dark}`(写 `data-theme`)。
- **Auto 规则**:仅按浏览器本地时间(默认 `19:00–07:00 → dark`,边界为单一常量);**无地理、无定位、不使用 prefers-color-scheme**。重算时机:加载 + visibilitychange + 低频定时,到点自动翻转无需刷新。
- **防闪烁 (FOUC)**:`header.tpl` `<head>` 顶部放一段**极小内联同步脚本**,在样式表生效前读 `hc.theme`(auto 则按时间算)并设 `data-theme`。这是唯一允许的内联阻塞脚本。
- **切换不刷新**:改 localStorage + 改属性;过渡交给 CSS transition(reduced-motion 时关)。
- **P0 约束**:不动数据库;偏好仅 localStorage;读写封装在薄抽象,未来可迁 DB。

-----

## 7. 本地化策略 (Localization) 🔒

- **语言**:`en.json`(基准)、`zh-CN.json`、`zh-TW.json`;SC 与 TC 均**全量翻译、独立校对**(非机翻、非部分)。不为这三种以外语言做设计。
- **边界(最重要)**:Hardcore i18n **只管原生新增文案**;凡 WHMCS 已翻译的字符串,**一律走 `$_ADMINLANG`/`{lang}`,不重复造**(不干扰 WHMCS 原生语言系统)。
- **实现路径(P0 无 addon)**:客户端 i18n。模板用 `data-i18n="<key>"` 标记原生文本,`hc-i18n.js` 用当前语言字典解析;切换不刷新。
- **语言选择**:P0 用 `localStorage["hc.lang"]`(默认 `en`)。🔮 未来若模板能拿到管理员 WHMCS 语言变量,可让 Hardcore 跟随之(⚠️ 该变量是否暴露待核实)。
- **Key 命名**:小写点分层 — `common.save` / `nav.dashboard` / `theme.auto` / `dashboard.tile.revenue.title`。
- **SC ≠ TC**:用词体系不同(软件/軟體、登录/登入、默认/預設、在线/線上),两份独立维护。
- **布局容差**:min-width 而非 fixed-width;图标领衔;文本可换行或省略号 + `title` 兜底;CJK 字体栈已含 PingFang/YaHei/JhengHei/Noto CJK。

-----

## 8. 组件契约 (Component Contracts) 🔒

约定:值引用 §5 语义令牌(简写省略 `--hc-` 前缀);状态仅写与默认态的差异。

**原子 · interactive-base(所有可交互元素共享)**

- Focus:`outline: 2px solid focus-ring; outline-offset: 2px`
- Disabled:`opacity:.45; cursor:not-allowed`,禁用全部 hover/active
- 动效:`duration-base · ease-standard`;reduced-motion 时关

**原子 · nav-item(Topbar / Sidebar / Navigation 共用)**

- Text/Icon:`text-secondary` / `text-muted`;Radius/Spacing:`radius-md` / pad `space-2`↕`space-3`↔
- Hover:bg `accent-soft`,text `text-primary`
- Active:bg `accent-soft`,text/icon `accent`,左 3px `accent` 指示条
- Focus/Disabled:见 interactive-base

|# |组件               |BG                                                                         |Text                                                                            |Border / Radius                                     |Elevation                   |Spacing                                                    |Hover / Active / Focus / Disabled                                                                                    |
|--|-----------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------|----------------------------|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
|1 |Dashboard Tiles  |surface-raised                                                             |标题 text-secondary · 主指标 text-primary · 趋势=状态色                                   |border-subtle / **radius-tile**                     |elevation-1                 |pad space-5~6 · gap space-5                                |H: elevation-2+border-strong+轻抬 · A(动作磁贴): scale(.99)+闪 accent-soft · F/D: 见原子                                       |
|2 |Dashboard Widgets|surface-raised                                                             |title text-primary · body text-secondary · tools text-muted                     |border-subtle / radius-lg                           |elevation-1                 |header space-4 · body space-4~5                            |H: tools→text-primary,refresh/hide hover accent · F/D: 控件原子;加载见#15                                                   |
|3 |Cards            |surface-raised                                                             |header text-primary · body text-secondary                                       |border-subtle / radius-lg                           |elevation-1                 |space-4~5                                                  |H(可点击): elevation-2 · A/F: 可点击时原子 · D: 原子                                                                            |
|4 |Tables           |容器 surface-raised                                                          |header text-muted(大写) · body text-secondary · 数字/金额 text-primary+mono 右对齐       |行底 border-subtle / 容器 radius-lg                     |elevation-1                 |comfortable pad space-3↕space-4↔ · compact space-2↕space-3↔|H(row): 叠 rgba(±,.03) · A/Selected: accent-soft+左 accent · F: 行/格 focus-ring · 状态用 Badge                             |
|5 |Forms / Inputs   |surface-input                                                              |值 text-primary · placeholder text-muted · label text-secondary · help text-muted|border-subtle / radius-md                           |无                           |pad space-2↕space-3↔ · 字段间 space-4                         |H: border-strong · A/F: border accent+focus-ring(3px) · D: bg surface-base,text-muted · Error: border/help danger    |
|6 |Buttons          |Primary: accent / Secondary: surface-raised / Ghost: 透明 / Danger: danger   |Primary/Danger: text-inverse · Secondary: text-primary · Ghost: text-secondary  |Secondary border-strong;其余无 / radius-md(toggle pill)|Primary shadow-1;余平         |pad space-2↕space-4↔ · 高≥44px · icon gap space-2           |H: Primary→accent-hover,Ghost→bg accent-soft+text-primary,Sec/Danger 提亮/加深 · A: scale(.98) · F/D: 原子                 |
|7 |Badges / Pills   |状态 *-soft;中性 surface-overlay                                               |对应状态色;中性 text-muted;强调 accent                                                   |无 / **radius-pill**                                 |无                           |pad space-1↕space-3↔ · font-size-100/200 medium            |静态无;可点击=原子                                                                                                           |
|8 |Modals           |Backdrop rgba(0,0,0,.5)+blur-overlay · Dialog surface-overlay(+glass)      |text-primary                                                                    |border-strong / radius-lg                           |elevation-3                 |header/footer space-4 · body space-5                       |Close text-muted→text-primary · F: 焦点陷阱+focus-ring · 保留 #modalAjax 结构                                                |
|9 |Dropdowns        |surface-overlay(+glass)                                                    |item text-secondary                                                             |border-strong / radius-lg                           |elevation-3                 |item pad space-2↕space-3↔ · 分隔 border-subtle               |H(item): accent-soft+text-primary · A(item): text accent · F/D: 原子;禁用项 text-muted                                    |
|10|Topbar           |surface-glass+blur-panel                                                   |brand text-primary · 项 text-secondary                                           |底 border-subtle / 无                                 |sticky;滚动加 shadow-1;z=topbar|高 topbar-h · pad↔space-4~5 · 项 gap space-3                 |导航项用 nav-item                                                                                                        |
|11|Sidebar          |surface-base                                                               |text-secondary / icon text-muted                                                |右 border-subtle / 项 radius-md                       |z=sidebar                   |项 pad space-2↕space-3↔ · 分组 gap space-4                    |展开 sidebar-w · 折叠 sidebar-w-min(仅图标+tooltip) · 用 nav-item                                                            |
|12|Navigation       |—                                                                          |—                                                                               |—                                                   |—                           |—                                                          |= nav-item 原子;激活以 accent 文本/图标+accent-soft 底+指示条,绝不重填充                                                               |
|13|Search           |input surface-input · results surface-overlay+glass                        |input text-primary,placeholder/icon text-muted · match accent                   |input border-subtle/radius-pill · results radius-lg |results elevation-3         |—                                                          |input F: border accent+focus-ring · result H: accent-soft+text-primary · 保留 intellisearch 契约 · Empty/Loading 见#14/#15|
|14|Empty States     |透明(承容器)                                                                    |标题 text-secondary · 说明 text-muted · icon text-muted                             |无 / 承容器                                             |无                           |pad space-7~8 居中 · 元素间 space-3                             |action 用 ghost/secondary;余无                                                                                          |
|15|Loading States   |Skeleton surface-raised+微光 rgba(±,.06) · Overlay surface-base/.6+blur-panel|inline text-muted                                                               |radius 承容器                                          |—                           |—                                                          |Spinner 描边 accent · reduced-motion 降级为静态 text-muted 占位                                                               |

-----

## 9. 工程规则 (Engineering Rules) 🔒

> 继承 `CLAUDE.md` §2 核心原则、§6 分系统规则、§7 生产变更协议、§8 响应格式;以下为 Hardcore 范围内的具体化与新增。

1. **不改任何 WHMCS 核心 PHP 文件**(重申 `CLAUDE.md` §6.3)。
1. **CSS-first**:能 CSS 解决就不写 JS;能 JS 声明式解决就不加 addon;addon 能不要就不要。
1. **尽量避免运行时 DOM hack**;必须用 JS 时:声明式、幂等、无业务逻辑,且列入清单。
1. **保留 WHMCS 运行时契约**:核心 JS(vendor/scripts)、`#modalAjax` 等弹窗结构/ID、DataTables/Masonry 钩子、版权行。
1. **保留 addon 兼容**:导航 `$addon_modules` 循环、边栏 `$sidebaroutput`、权限闸 `$admin_perms` 一律保留。
1. **最小改动 + 可回滚**:每步可独立上线;切回旧模板即回滚;用测试管理员账号灰度。
1. **tokens 唯一真相源 + 实现前先定组件契约**(见 §5、§8)。
1. **主题架构先于功能实现**:Light/Dark/Auto 与 i18n 框架在 P0 即就位,后续功能不得绕开。
1. ⚠️ adminx addon 若激活,其 `AdminAreaFooterOutput` hook 会全局注入 jQuery 并与 Hardcore 冲突 → **Hardcore 上线后停用 adminx addon**。

-----

## 10. 开发路线图 (Roadmap)

> 测试管理员账号灰度;每步独立可上线、切回旧模板即回滚。

**P0(当前阶段)** 🔒

- **P0-1** 与 blend 完全对等,跑通基线(原样复制 .tpl 与 js)。
- **P0-2** `header.tpl` 接入 `hardcore.css` + `<head>` 防闪烁内联脚本;保留 WHMCS 字体/FA/核心 JS。
- **P0-3** `tokens.css` 双层令牌(light+dark 当天双备)+ `base.css` app-shell 骨架。
- **P0-4** `hc-theme.js`:Light/Dark/Auto(按本地时间)+ localStorage + 无刷新切换。
- **P0-5** `hc-i18n.js` + `lang/en|zh-CN|zh-TW.json`:i18n 框架就位(先覆盖外壳新增文案)。
- **P0-6** `components.css`:tile/card/table/btn/form/modal 皮肤(覆盖 Bootstrap,不改 DOM)。
- **P0-7** `homepage.tpl`:CarPlay 磁贴仪表盘(widget 内容沿用;Masonry vs CSS Grid 待核实后定)。

**P1(下阶段)** 🔮

- `nav.tpl` / `sidebar.tpl` 重建(保全 §3.5 全部动态接口)。
- `content.css` 逐页收编(一次一页,验证表单提交不坏)。
- 自定义 widget(官方机制,⚠️ 接口待核实)。

**远期(Future)** 🔮

- 可选极薄 addon(仅当需要主题设置界面时)。
- 主题偏好迁 DB / 跟随 WHMCS 管理员语言。
- 更深的运营数据集成(独立平台方向,见 §0.2 / §11,非承诺)。

-----

## 11. 开放问题与待核实 (Open Questions & Verify Items)

|# |项                                          |类型   |阶段             |
|--|-------------------------------------------|-----|---------------|
|V1|`$contentAreaClasses` 运行时实际值(是否含页面标识)      |⚠️ 待核实|P0-7 进测试环境     |
|V2|Masonry 是否为当前后台首页硬依赖                       |⚠️ 待核实|P0-7           |
|V3|自定义 admin homepage widget 在 8.12.1 的基类/注册签名|⚠️ 待核实|P1 自定义 widget 前|
|V4|模板是否暴露”管理员当前 WHMCS 语言”变量                   |⚠️ 待核实|i18n 跟随时       |
|Q1|是否最终需要极薄 addon(取决于是否要主题设置界面)               |❓ 开放 |远期             |
|Q2|Hardcore 远期是否纳入更深运营功能                      |❓ 开放 |远期(见 §0.2)     |


> V1/V2 不阻塞当前架构与设计;按计划在实现期核实。

-----

## 12. 变更记录 (Changelog)

|版本  |日期        |变更摘要                                                                                                                                                                                   |
|----|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|v1.0|2026-06-07|初始地基定稿版。确立 Hardcore 为 WHMCS admin 主题(非独立平台);固化实拆 blend/adminx/lara 的确认事实;定稿主题/CSS 架构、设计系统(tokens 取值)、CarPlay 视觉语言、Light/Dark/Auto 主题模式、EN/SC/TC 本地化策略、15 组件契约、工程规则与 P0 路线图;记录废弃方向与待核实项。|

-----

*— End of HARDCORE.md v1.0 —*