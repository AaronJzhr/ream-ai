# 协议基础与安全边界 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

## 1. 渲染模式与结构

- **预览**（`mode=preview`）：渲染 Markdown、公式、代码高亮、表格、本地图片与交互组件
- **编辑**（`mode=edit`）：Milkdown 实时渲染单页反向编辑，已支持行内源码纯文本与 HTML 块
- **源码**（`mode=source`）：纯文本 Markdown 源码编辑

- **声明式 UI**（围栏 `ream-ui`，declarative）：同一围栏块里写 { "type": "card", ... } 的受限 JSON；由宿主 React 用 --ui-* 设计 token 渲染；包含基础 UI、复合节点（tabs/accordion/table/quiz）、SVG 图形节点（12 种基础绘图 + svg-defs/linearGradient/radialGradient/stop/clipPath/symbol/use 共 45 种节点；svg 子节点接受无 svg- 前缀别名）与 repeat 循环；v0.13 支持统一动态绑定（min/max/step/disabled/尺寸/布局/文本等，字段不支持绑定时明确拒绝）、受限表达式与数据操作（append/concat/slice/removeAt/setAt/setProp/map/filter/sort/join/split/history）、derived 派生状态、条件动作 when / if-else / batch 原子批量 / clock 统一逻辑时钟、状态路径更新、timers/tick、transition、SVG 单轴/XY 拖拽（delta 相对位移或 absolute 指针 SVG 局部坐标）、画布平移、指针锚点缩放、本地受限渐变/裁剪/符号复用/虚线流动；禁止 script/foreignObject/外部资源/任意 JS 与任意事件
- **本地 HTML 沙箱组件**（围栏 `ream-ui`，local-html）：同一围栏块里写 { "component": "目录名", "props": {...} }；读取文档同目录 components/<id>/manifest.json + index.html，在 sandbox="allow-scripts" 的隔离 iframe 中运行

- 围栏：使用 `ream-ui` 围栏包裹合法 JSON（双引号、无注释、无尾随逗号）。

- 根节点通常用 `card`；顶层可带 `state` 初始状态对象、`derived` 派生状态对象（值 → 受限表达式字符串）、`timers` 定时器数组、`clock` 统一逻辑时钟对象。

- 不能同时写 `component` 和 `type`。

- 声明式节点分为基础 UI、复合节点（`tabs` / `accordion` / `table` / `quiz`）、`repeat` 循环、12 种 SVG 绘图节点：`svg`（容器，必填 `viewBox`，4 个数字且宽高 > 0）、`svg-rect`、`svg-circle`、`svg-ellipse`、`svg-line`、`svg-polyline`、`svg-polygon`、`svg-path`、`svg-text`、`svg-g`（分组）、`svg-arrow`（便捷箭头，头部自动生成）、`svg-grid`（辅助网格），以及 v0.13 的 7 种本地定义/复用节点：`svg-defs`、`svg-linearGradient`、`svg-radialGradient`、`svg-stop`、`svg-clipPath`、`svg-symbol`、`svg-use`。**推荐使用 `svg-*` 规范名**；在 `svg` / `svg-g` 的子节点里也接受容器内别名：`rect` / `circle` / `ellipse` / `line` / `polyline` / `polygon` / `path` / `text` / `g` / `arrow` / `grid`（校验前会自动归一化；在卡片等其他容器里 `text` / `grid` 仍是正文和布局节点）。

- 限制：最多 800 个静态节点、嵌套 ≤ 30 层；定时器 ≤ 12 个、间隔 50–60000ms；repeat 最多 500 项、模板最多 50 个节点；表达式最多 600 字符；本地 HTML 组件名 ≤ 80 字符、manifest ≤ 131072 字节、html ≤ 4194304 字节。

- 运行时预算：运行时预算（按实际渲染/执行计数）：每个声明式组件实际渲染节点 ≤ 2500 个（嵌套 repeat 展开后超限会截断并报 RENDER_NODE_BUDGET_EXCEEDED）；每次渲染表达式求值 ≤ 4000 次 / ≤ 300000 步；每次派发动作 ≤ 128 个、复合动作嵌套深度 ≤ 4（含 tick/if/batch 递归）、动作表达式 ≤ 256 次 / ≤ 120000 步；逻辑时钟 interval 16–2000ms、maxDelta 1–5000ms；数据操作数组 ≤ 500 项、对象 ≤ 60 键、字符串 ≤ 4000 字符、history ≤ 200、高阶函数遍历 ≤ 500 项；诊断最多保留 24 条、显示 8 条。

- 错误诊断与局部隔离：错误分四类：protocol（协议校验）、expression（表达式/派生语法与依赖）、runtime（运行时求值/动作/定时器等）、resource（预算超限）。错误卡/诊断面板包含 kind、code、message 与可选 path（如 $.children[0].text.expr、derived.bad、actions[0]、timers[0].interval）、property（如 expr、value、onMouseOver）；derived 单个派生失败只标记该键及其依赖，不影响无关派生；动作表达式失败/返回 undefined/非有限数字时保留原 state 并记录诊断；条件动作/if 分支失败只保留失败前已成功的修改；batch 批量中任一子动作失败则整批回滚到批量前状态；clock 无配置/非法速度/非法步长记录诊断不崩溃；组件渲染异常由局部 ErrorBoundary 隔离；嵌套 repeat 超过实际渲染节点预算时截断后续节点并报 RENDER_NODE_BUDGET_EXCEEDED，不拖垮整篇文档。常见错误码：INVALID_JSON / ROOT_NOT_OBJECT / COMPONENT_AND_TYPE / INVALID_TYPE；EXPR_SYNTAX / EXPR_UNKNOWN_VAR / EXPR_CYCLE / EXPR_EVAL / EXPR_NONFINITE / EXPR_BUDGET；ACTION_UNDEFINED_VALUE / ACTION_NONFINITE_VALUE / ACTION_INVALID_INCREMENT / ACTION_BUDGET_EXCEEDED / ACTION_DEPTH_EXCEEDED / ACTION_TICK_OUT_OF_RANGE；ACTION_INVALID_STATE_PATH / ACTION_MISSING_BRANCH / CLOCK_NOT_CONFIGURED / CLOCK_INVALID_SPEED / CLOCK_INVALID_STEP / CLOCK_INVALID_CONFIG；TIMER_INVALID_INTERVAL / RENDER_NODE_BUDGET_EXCEEDED / RENDER_EXCEPTION。

- 禁止：任意 JS 代码、eval、`new Function`、模板字符串执行、`formatter` 函数、网络请求、`__proto__` / `constructor` / `prototype` 等危险键。

## 6. 当前未支持（不要编造）

- 声明式 UI 在编辑模式目前仍显示 JSON 代码块，不渲染交互
- 声明式组件状态目前仅存于实例内存，不持久化，切模式/重新打开会重置
- 尚无声明式参数化专业组件（chip / pinout / register / waveform / state-machine / memory-layout 等）；需要时先用 svg 基础节点组合或 HTML 沙箱组件
- 声明式 SVG 不支持 script、滤镜（filter）、mask、pattern、marker、animate 等复杂特性；渐变/裁剪/符号只支持本地 svg-defs 受限定义，箭头用 svg-arrow、辅助网格用 svg-grid，复杂动画用 HTML 沙箱
- 逻辑时钟 clock 是基于 setInterval + performance.now 实测 elapsed 并使用 maxDelta 钳制的模拟时基，不是高精度硬件时钟；速度/暂停/单步只驱动逻辑状态，不等同于硬件计时或 CSS 过渡
- 尚无非声明式脚本/逻辑：所有逻辑只能使用受限表达式与数据操作、白名单动作（含 if/batch/clock）、repeat、timers 与派生状态组合
- 尚无专门的 state-machine / waveform / chart / memory-layout 参数化模板节点；可用对象字面量转移表 + pick + visibleWhen + timers 组合状态机，或用 SVG 基础节点 + repeat + derived 组合
- 尚无 Tree / Stepper / Timeline / Flashcards / Chart 等其他复合节点
- 尚无 Mermaid / WaveDrom / ECharts 围栏渲染（规划中）
