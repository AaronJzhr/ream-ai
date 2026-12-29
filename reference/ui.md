# 布局、文本、控件、复合节点 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

- 复合节点：`tabs` / `accordion` / `table` / `quiz` 由宿主直接提供结构和交互；`tabs` / `accordion` / `quiz` 的内部状态会自动保存在组件 state 中（键形如 `root.0:tab`、`root.0:acc:0`、`root.0:quiz:sel`），不需要手写 bind；`reset` 动作会连同这些内部状态一起复位。

#### `card`（布局）
带细边框和轻微阴影的卡片容器，是整个声明式组件的常用根节点

  - `title`（text）：卡片标题（支持状态绑定文本）
  - `description`（text）：卡片副标题 / 说明
  - `children`（nodes）：卡片内容子节点数组

#### `row`（布局）
横向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 8 或 "12px"、"8px 16px"，支持状态/表达式绑定
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline（静态）
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly（静态）
  - `wrap`（boolean）：是否允许换行，支持布尔绑定

#### `column`（布局）
纵向弹性布局容器

  - `children`（nodes）：子节点数组
  - `gap`（any）：间距，如 10 或 "12px"，支持绑定
  - `align`（string）：交叉轴对齐：start/center/end/stretch/baseline（静态）
  - `justify`（string）：主轴对齐：start/center/end/between/around/evenly（静态）
  - `wrap`（boolean）：是否允许换行，支持布尔绑定

#### `grid`（布局）
等宽网格布局容器

  - `children`（nodes）：子节点数组
  - `columns`（number）：列数，1–6，默认 2，支持数值/表达式绑定
  - `gap`（any）：间距，如 10 或 "12px"，支持绑定

#### `divider`（布局）
分割线（横向或纵向）

  - `orientation`（string）：horizontal（默认）或 vertical，支持状态/表达式绑定；可选值：`horizontal` / `vertical`

#### `title`（文本）
小标题文本

  - `text`（text）：标题文字（也兼容 title/label 字段）

#### `text`（文本）
正文文本

  - `text`（text）：正文文字（支持状态绑定文本）

#### `label`（文本）
字段标签 / 小号粗文本

  - `text`（text）：标签文字

#### `caption`（文本）
辅助说明小字

  - `text`（text）：说明文字

#### `badge`（状态）
胶囊状态标签

  - `text`（text）：标签文字（支持状态绑定文本）
  - `variant`（string）：default/secondary/outline/success/warning/danger/accent，支持状态/表达式绑定；可选值：`default` / `secondary` / `outline` / `success` / `warning` / `danger` / `accent`

#### `icon`（基础动作）
Lucide 线性图标；只允许 docs/generated/ream-icons.json 中列出的静态图标名

  - `name`（iconName（必填））：图标名（kebab-case，例如 "cpu"、"circuit-board"）
  - `size`（size）：xs/sm/md/lg，默认 md，支持状态/表达式绑定；可选值：`xs` / `sm` / `md` / `lg`
  - `color`（iconColor）：语义色（静态，不支持动态绑定）；可选值：`default` / `muted` / `primary` / `accent` / `success` / `warning` / `danger`
  - `strokeWidth`（number）：线宽 1–3，默认 1.75，支持数值/表达式绑定
  - `label`（text）：无障碍名称；不写则视为装饰图标（aria-hidden）

#### `button`（基础动作）
可点击按钮，通过 onClick/action 执行白名单动作

  - `text`（text）：按钮文字（支持状态绑定文本）
  - `variant`（string）：default/secondary/outline/ghost/destructive，支持状态/表达式绑定；可选值：`default` / `secondary` / `outline` / `ghost` / `destructive`
  - `size`（size）：sm/md/lg，默认 md，支持状态/表达式绑定；可选值：`sm` / `md` / `lg`
  - `icon`（iconName）：可选：图标名（如 "power"，静态）
  - `color`（iconColor）：可选：按钮图标语义色（静态）；可选值：`default` / `muted` / `primary` / `accent` / `success` / `warning` / `danger`
  - `strokeWidth`（number）：可选：按钮图标线宽 1–3，支持数值/表达式绑定
  - `iconPosition`（string）：图标位置 left（默认）或 right（静态，不支持动态绑定）；可选值：`left` / `right`
  - `fullWidth`（boolean）：是否占满整行，支持布尔绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定（{ state } / { expr }）
  - `onClick`（actions）：点击执行的动作为动作对象或动作数组（也兼容 action）

#### `switch`（基础动作）
开关，绑定布尔状态

  - `label`（text）：左侧标签
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值或绑定默认值
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `checkbox`（基础动作）
复选框，绑定布尔状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（布尔）
  - `checked`（boolean）：未绑定时的初始值或绑定默认值
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `slider`（输入）
滑块，绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `min`（number）：最小值，默认 0，支持数值/表达式绑定
  - `max`（number）：最大值，默认 100，支持数值/表达式绑定
  - `step`（number）：步长，默认 1，支持数值/表达式绑定
  - `unit`（string）：数值后缀，如 "%" 或 " °C"，支持状态/表达式绑定
  - `showValue`（boolean）：是否显示当前值，默认 true，支持布尔绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：改变后的额外动作

#### `input`（输入）
单行输入框，绑定字符串或数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `inputType`（string）：text（默认）/number/password（静态，不支持动态绑定）；可选值：`text` / `number` / `password`
  - `placeholder`（string）：占位提示，支持状态/表达式绑定
  - `min`（number）：number 类型的最小值，支持绑定
  - `max`（number）：number 类型的最大值，支持绑定
  - `step`（number）：number 类型的步长，支持绑定
  - `maxLength`（number）：最大输入长度（1–100000），支持绑定
  - `unit`（string）：输入框右侧单位，支持绑定
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：输入后的额外动作

#### `select`（输入）
下拉选择框，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }（label 支持绑定文本；options 本身不支持绑定）
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：选择后的额外动作

#### `segmented`（输入）
分段选择器，绑定选中项的值

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名
  - `value`（any）：未绑定时的初始值，可写状态/表达式绑定作为默认值
  - `options`（options）：选项数组：字符串/数字/布尔，或 { label, value, disabled }（label 支持绑定文本）
  - `disabled`（boolean）：是否禁用，支持布尔绑定
  - `onChange`（actions）：切换后的额外动作

#### `progress`（状态）
进度条，可绑定数字状态

  - `label`（text）：标签文字
  - `bind`（string）：绑定的 state 键名（数字）
  - `value`（number）：当前值，默认 0，可写状态/表达式绑定
  - `max`（number）：最大值，默认 100，支持数值/表达式绑定
  - `showValue`（boolean）：是否显示百分比，默认 true，支持布尔绑定

#### `alert`（状态）
提示框，支持 info/success/warning/danger 四种语义

  - `variant`（string）：info（默认）/success/warning/danger，支持状态/表达式绑定；可选值：`info` / `success` / `warning` / `danger`
  - `title`（text）：标题
  - `text`（text）：正文（支持状态绑定文本）
  - `children`（nodes）：可选子节点

#### `statistic`（数据摘要）
统计数值展示卡片

  - `label`（text）：指标名称
  - `value`（any）：数值或绑定对象（也兼容 text 字段）
  - `bind`（string）：绑定的 state 键名（优先于 value）
  - `prefix`（string）：数值前缀，支持状态/表达式绑定
  - `suffix`（string）：数值后缀，如 " V"、" %"，支持状态/表达式绑定

#### `tabs`（复合节点）
标签页：点击切换显示不同子节点内容（内部状态用 path 键自动保存在组件 state 中，无需外部 state）

  - `tabs`（any（必填））：标签页数组：{ label: string|绑定文本, value?: string|number, children?: 节点数组 }；value 缺省用下标
  - `bind`（string）：可选：把当前标签的 value 绑定到外部 state 键名（不写则用内部状态）
  - `value`（any）：未绑定时的初始激活标签 value，可写状态/表达式绑定作为默认值
  - `onChange`（actions）：切换标签后的额外动作

#### `accordion`（复合节点）
折叠面板：点击标题展开/收起子节点内容

  - `items`（any（必填））：折叠项数组：{ title: string|绑定文本, children?: 节点数组, defaultOpen?: boolean }
  - `multiple`（boolean）：是否允许多项同时展开，默认 false（每次只展开一项）

#### `table`（复合节点）
声明式数据表格：表头对齐 + 行数据，支持状态绑定单元格

  - `headers`（any（必填））：表头数组：字符串或 { label: string, align?: "left"|"center"|"right" }
  - `rows`（any）：二维数组（每行单元格为字符串/数字/布尔或状态绑定文本对象），或数据绑定对象 { state: "rows" } / { expr: "[[...]]" }（表达式也可返回二维数组）
  - `caption`（text）：可选表格标题/说明

#### `quiz`（复合节点）
单项选择题：选择选项、提交判分、显示正确答案与解析，可重新作答

  - `question`（text（必填））：题干文字（支持状态绑定文本）
  - `options`（options（必填））：2–8 个字符串选项（按顺序自动标 A/B/C…）
  - `answer`（number（必填））：正确答案的 0 起始选项下标，如 0 表示 A
  - `explanation`（text）：可选：答对/答错后显示的解析文字
