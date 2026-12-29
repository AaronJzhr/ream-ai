# 状态、表达式、数据和动作 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

- 属性既可写静态值，也可写状态/表达式绑定对象（`{ "state": "led", "true": "#22c55e", "false": "#64748b" }`、`{ "state": "mode", "map": {...} }`，或 `{ "expr": "(odr >> (15 - i)) & 1", "true": "#6a57f2", "false": "var(--ui-surface-2)" }`）；绑定对象 `state` 与 `expr` 二选一，只允许 `state | expr` / `map` / `true` / `false`，文字类可再加 `prefix` / `suffix` / `digits`（数值/颜色类不接受 prefix/suffix）。SVG 中 `path.d` 与 `points` 也可写绑定对象表达式动态生成。v0.13 统一动态绑定：slider/input/progress 的 `min/max/step/value/unit/maxLength/placeholder/showValue/disabled`、button/icon/badge/alert 的 `variant/size/fullWidth/disabled/strokeWidth/text`、row/column/grid 的 `gap/wrap/columns`、divider.orientation、switch/checkbox 的 `checked/disabled`、select/segmented/tabs 的 `value/disabled`、statistic 的 `value/prefix/suffix` 等支持绑定；`iconPosition`、`inputType`、`align`、`justify`、`options`、`name` 等不支持动态绑定，写了绑定对象会被校验器明确拒绝。

- 状态绑定：控件用 `bind: "state键名"`；非控件用 `value` / `checked` 初始值。数组/对象可放在 state 中，被 `repeat.data`、`table.rows: { "state": "rows" }`、表达式下标/成员访问、`keys/values/contains/pick` 与 v0.13 数据函数使用。

- 动作白名单：`set` / `toggle` / `add` / `reset` / `tick` / `if` / `batch` / `clock`。set 写值（value 可为 { expr }；state 支持 a.b / items[0].x 局部状态路径）；toggle 翻转布尔；add 数字加减可带 min/max；reset 恢复初始 state（带 state 可重置键或路径）；tick 手动单步执行 timers 的 onTick（value 可选定时器下标；不能嵌套在任何 timers.onTick 内）；v0.13 复合动作——when：任何动作可带条件（布尔或 visibleWhen 条件对象/expr），false 静默跳过、求值失败记诊断并跳过；if：{ op:"if", when, then:[...], else?:[...] } 分支；batch：{ op:"batch", actions:[...] } 在草稿状态上顺序执行子动作，全部成功才一次性提交，任一失败/预算中止则整批回滚；clock：{ op:"clock", command:"play"|"pause"|"toggle"|"step"|"reset", value? } 控制统一逻辑时钟（step 可带正数 0–100000 或 {expr} 逻辑毫秒）；顺序动作数组逐个执行，后面的动作看到前面成功后的最新状态；复合嵌套深度 ≤4（含 tick/batch/if 递归），每次派发 ≤128 动作且共享动作表达式预算；动作表达式失败/返回 undefined/非有限数字时失败动作保留原状态并记录诊断

- 受限表达式（不是任意 JS）：可写在 `{ "expr": "..." }`、`visibleWhen.expr`、动作 `when.expr`、`derived` 值、`map/filter/sort` 子表达式和动作 `value: { "expr": "..." }` 中。支持数字/字符串/布尔/`null`、数组字面量 `[]`、对象字面量 `{ "key": value }`（表达式里键可不加引号，如 `{ start: 'RUN' }`）、成员/下标 `obj.key`、`arr[i]`、`arr.length`、算术 `+ - * / % **`、比较、逻辑 `&& ||`、位运算 `& | ^ ~ << >>`、三元 `?:`；基础函数白名单：`sin cos tan asin acos atan atan2 sqrt abs pow exp log log10 floor ceil round sign min max clamp lerp hypot sum avg average len format keys values contains pick range`；v0.13 数据函数（返回新值、不改原数组/对象）：`append(arr,...items)`、`concat(...arrs)`、`slice(arr|str,start,end?)`、`removeAt(arr,idx)`、`setAt(arr,idx,val)`、`setProp(obj,key,val)`、`map(arr,itemName,exprStr)`、`filter(arr,itemName,exprStr)`、`sort(arr,itemName,keyExprStr)`（按 keyExpr 计算数字或字符串键并稳定升序排序）、`join(arr,sep?,limit?)`、`split(str,sep?,limit?)`、`history(arr|undefined,value,limit?)`；常量 `pi/e`。表达式里可用 state、derived 和 repeat 局部变量（index/item）以及高阶函数子表达式里的 itemName；字符串拼接用 `+`；不使用 `eval` / `new Function`，禁止任意 JS/宿主访问；所有求值共享步数/次数预算，非有限结果抛 `EXPR_NONFINITE`。

- 派生状态 `derived`：如 `"derived": { "iMa": "u / r * 1000", "nextTable": "{ start: { IDLE: 'RUN' }, RUN: 'RUN' }", "evens": "filter(nums, 'v', 'v % 2 == 0')" }`；按依赖自动求值，不能与 state 重名，禁止循环依赖；单个派生失败只影响该键及依赖它的键。

- 循环 `repeat`：`{ "type": "repeat", "count": 20, "index": "i", "template": [ { "type": "svg-rect", "y": { "expr": "20 + i * 9" }, ... } ] }`；`count` 与 `data` 二选一（`data` 可为状态键名字符串或 `{state}/{expr}` 绑定，数组或对象按值遍历）；`template` 与 `children` 二选一（单节点或 1–50 个节点数组）；`index` 默认 `i`，`item` 默认 `item`；最多 500 项。SVG 内 repeat 的 template 只能是可绘制图形节点（不能是 defs/渐变/裁剪/符号定义）。

- 条件与批量动作（v0.13）：任意动作可加 `"when": { "state":"ready", "equals":true }` 或 `{ "expr":"count > 0" }`（也可布尔）；false 静默跳过；求值失败记录诊断并跳过该动作。`if`：`{ "op":"if", "when": {...}, "then": [动作...], "else": [动作...] }`（then 必填，else 可选）。`batch`：`{ "op":"batch", "actions":[ ... ] }` 在草稿状态上顺序执行，全部成功才一次提交，任一子动作失败/条件求值失败/预算中止则**整批回滚**到批量前状态。普通动作数组是顺序语义：后面动作看到前面成功后的最新状态，单个普通动作失败只跳过它并保留之前已成功的修改。复合动作（if/batch 嵌套，以及 tick 递归）总深度 ≤4，含子动作每次派发总数 ≤128。状态字段 `state` 支持局部路径：`"a.b"`、`"items[0].x"`、`"items[2]"`（对象缺失自动创建，数组中间容器/下标越界失败；`reset` 缺失初始值时只支持对象属性删除）。

- 文本绑定：字符串/数字/布尔，或 `{ "state": "键名", "map": {...}, "true": "...", "false": "...", "prefix": "...", "suffix": "...", "digits": 2 }`，或 `{ "expr": "...", ... }`。

- 条件显隐：`"visibleWhen": { "state": "键名", "equals": ..., "notEquals": ..., "in": [...], "truthy": true/false, "falsy": true/false }` 或 `{ "expr": "mode > i" }`；动作 `when` 也接受布尔值。

#### `repeat`（逻辑 / 循环）
循环渲染：按数量 count 或数据源 data 重复渲染 template（或 children）；可在普通容器或 svg 容器中使用（在 svg 内 template 必须是 svg-* 图形节点）；每个实例通过 index/item 局部变量可在 {expr} 中计算坐标、内容等；局部变量只读

  - `count`（any）：重复次数（0–500 整数），数字或 { state } / { expr } 绑定；与 data 二选一
  - `data`（any）：数据源：数组或对象（对象按值遍历）；状态键名字符串或 { state } / { expr } 绑定；与 count 二选一
  - `template`（nodes（必填））：要重复的节点模板：一个节点对象或 1–50 个节点数组（SVG 容器内 repeat 的 template 只能是 svg-* 节点）
  - `children`（nodes）：template 的别名（与 template 二选一，不能同时写）
  - `index`（string）：当前下标局部变量名，默认 "i"（不能与 item 同名或使用保留字）
  - `item`（string）：当前项局部变量名，默认 "item"（data 模式下为当前值，count 模式下等于 i）
