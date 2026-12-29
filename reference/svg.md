# SVG 容器与绘图原语 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

- SVG 容器的 `children` 可放 `svg-*` 可绘制图形（含 `svg-use`）、`svg-defs` 定义、`repeat` 或上述容器内别名（不支持 HTML 节点、图标、`script`、`foreignObject`、图片/外部引用或嵌套 `svg`）；SVG 内 `repeat.template` 只能包含可绘制图形节点（不能生成 defs/gradient/符号定义）；`svg-g` 可嵌套可绘制图形或 `svg-defs`；`svg-defs` 只能放渐变/裁剪/符号（1–40 个）；渐变只能放 `svg-stop`（1–20 个）；`svg-clipPath` 与 `svg-symbol` 只能放可绘制图形（symbol 支持 repeat，不能放 `svg-use`/`svg-defs`）。

- 白名单属性（v0.13）：坐标/尺寸 `x/y/cx/cy/r/rx/ry/x1/y1/x2/y2/width/height`、`points`、`d`、`viewBox`、`fill`、`stroke`、`strokeWidth`、`strokeDasharray`、`strokeLinecap`、`strokeLinejoin`、`opacity`、`fillOpacity`、`strokeOpacity`、`transform`、`rotate`（角度，默认绕图形中心）、`rotateX` / `rotateY`、`clipPath`（本地 `"url(#clipId)"` 或绑定）、`dashFlow`（可绘制图形/箭头专用虚线流动）、`text`、`fontSize`、`fontWeight`、`fontFamily`、`textAnchor`、`dominantBaseline`、`headSize`、`dashed`、`columns`、`rows`、`label`、`preserveAspectRatio`、`transition`、`drag`、`onHover`、`onHoverOut`、`onClick`（或 `action`）、`visibleWhen`；`svg` 容器另支持 `zoom` 与 `pan`；定义类节点字段：渐变 `id/x1/y1/x2/y2/gradientUnits/spreadMethod`、`stop` 的 `offset/stopColor/stopOpacity`、`clipPath` 的 `id`、`symbol` 的 `id/viewBox`、`use` 的 `ref/x/y/width/height` 等。**所有属性都做白名单与范围校验**：未知字段、`href`/`style`/`class`、`onLoad` 等任意事件、外部 `url(...)` 都会被拒绝（只允许本地 `url(#id)` 且必须引用已定义的渐变/裁剪；`stopColor` 不允许 url）；`opacity` 等透明度 0–1，`strokeWidth` 0–100，`fontSize` 1–400，网格 `columns/rows` 1–100，`rotate` ±3600。

- 声明式 SVG 不支持 script、滤镜（filter）、mask、pattern、marker、SMIL/逐帧动画和参数化专业组件（chip / pinout / register / waveform / state-machine 等）；v0.13 的本地受限渐变/裁剪/符号复用（`svg-defs`）与 `dashFlow` 虚线流动、动态 `path/points` 已支持，复杂场景用 `assets/*.svg` 静态图或本地 HTML 沙箱组件，不要编造不存在的节点名。

## 共用属性字典

每个节点只允许其专属字段及该节点明确列出的共用属性编号，不能把所有共用字段套到任意节点。描述完全一致的字段只写一次。事件具体语义见 [svg-interaction.md](svg-interaction.md) / [state-actions.md](state-actions.md)。

- **S1** `fill`（any）：填充色：颜色字符串（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、none/transparent/currentColor）、var(--ui-*) 变量、本地渐变引用 "url(#gradientId)"，或状态/表达式绑定对象 { state|expr, true, false, map? }
- **S2** `stroke`（any）：描边色（同 fill 规则，支持本地渐变 url(#gradientId) 与状态/表达式绑定）
- **S3** `strokeWidth`（any）：线宽 0–100，数字或状态/表达式绑定
- **S4** `strokeDasharray`（any）：虚线样式，如 "5 4" 或 "none"，也支持绑定
- **S5** `strokeLinecap`（any）：线端样式 butt/round/square，也支持绑定
- **S6** `strokeLinejoin`（any）：拐角样式 miter/round/bevel，也支持绑定
- **S7** `opacity`（any）：整体透明度 0–1，数字或状态/表达式绑定
- **S8** `fillOpacity`（any）：填充透明度 0–1，数字或状态/表达式绑定
- **S9** `strokeOpacity`（any）：描边透明度 0–1，数字或状态/表达式绑定
- **S10** `transform`（any）：SVG transform：只允许 translate/scale/rotate/skewX/skewY/matrix，如 "translate(10,20) rotate(30)"；也支持绑定
- **S11** `rotate`（any）：旋转角度（度，-3600–3600，支持状态/表达式绑定）；默认绕图形中心旋转
- **S12** `rotateX`（any）：旋转中心 x（可选，数字或状态/表达式绑定；不写时自动取图形中心）
- **S13** `rotateY`（any）：旋转中心 y（可选，数字或状态/表达式绑定；不写时自动取图形中心）
- **S14** `clipPath`（any）：可选：本地裁剪引用 "url(#clipId)"（引用 svg-defs 中的 svg-clipPath）或状态/表达式绑定对象
- **S15** `transition`（any）：可选：CSS 过渡动画对象 { duration: 1–5000(ms), easing?, delay?, properties? }；纯视觉过渡，不参与逻辑时钟
- **S16** `drag`（any）：可选受控拖拽：兼容单轴 { state, axis?: "x"|"y", min?, max?, step?, speed?, mode?: "delta"|"absolute" }；XY 双轴 { axis: "xy", xState, yState, xMin?, xMax?, yMin?, yMax?, xStep?, yStep?, speed?, mode? }；delta 按相对位移（起点锚定），absolute 写入指针 SVG 局部坐标
- **S17** `onHover`（actions）：可选：指针移入图形时执行白名单动作（支持条件、if/batch/clock）
- **S18** `onHoverOut`（actions）：可选：指针移出图形时执行白名单动作
- **S19** `onClick`（actions）：可选：点击图形执行白名单动作 set/toggle/add/reset/tick/if/batch/clock（也支持 action）；禁止任意 JS/其他事件
- **S20** `dashFlow`（any）：可选虚线流动动画（纯视觉，独立于逻辑时钟）：{ duration?: 1–10000ms（默认 800）, distance?: 1–500（默认 20，虚线偏移距离）, reverse?: boolean, easing?: linear/ease/ease-in/ease-out/ease-in-out, running?: boolean 或状态/表达式绑定 }
- **S21** `y1`（any）：起点 y
- **S22** `x2`（any）：终点 x
- **S23** `y2`（any）：终点 y
- **S24** `rotateX`（any）：旋转中心 x（可选）
- **S25** `rotateY`（any）：旋转中心 y（可选）
- **S26** `clipPath`（any）：可选：裁剪引用 "url(#clipId)" 或绑定
- **S27** `onHover`（actions）：可选：指针移入时执行白名单动作
- **S28** `onHoverOut`（actions）：可选：指针移出时执行白名单动作
- **S29** `transition`（any）：可选：CSS 过渡动画对象
- **S30** `drag`（any）：可选：受控拖拽对象（单轴或 XY、delta 或 absolute）

## 节点专属字段

#### `svg`（SVG 绘图）
SVG 绘图容器：viewBox 必填（4 个数字，宽高必须 >0），children 可放 SVG 图形节点、svg-defs 定义和 repeat（也接受容器内别名）；响应式缩放并跟随 --ui-* 主题变量；支持滚轮缩放（默认中心/可选指针锚点）与画布平移；禁止 script/foreignObject/style/外部资源/任意事件（局部定义 id 与本地渐变/裁剪引用除外）

  - `viewBox`（string（必填））：坐标系，4 个数字字符串，如 "0 0 320 200"（宽高必须 >0）
  - `label`（text）：无障碍说明（aria-label），可选
  - `preserveAspectRatio`（string）：默认 "xMidYMid meet"；可选 none / xMidYMid meet / xMinYMin slice 等
  - `zoom`（any）：可选滚轮缩放：{ state: 缩放状态键, min?, max?, step?, anchor?: "center"|"pointer" }；anchor=pointer 时还必须写 centerX/centerY（保存 viewBox 中心的状态路径），以鼠标所在 SVG 局部坐标为中心缩放；默认 anchor=center 围绕当前视图中心缩放
  - `pan`（any）：可选画布平移：{ xState, yState, speed?, minX?, maxX?, minY?, maxY? }，拖动 SVG 背景时按 SVG 局部坐标反向修改 viewBox 中心（与 anchor=pointer 的 zoom 组合时需共享同一对 centerX/centerY 状态）
  - `children`（nodes（必填））：SVG 子节点数组（图形节点、svg-defs、svg-use、repeat 循环或容器内别名；repeat 的 template 只能是可绘制图形节点，不能生成 defs）

本节点无共用属性引用。

#### `svg-rect`（SVG 绘图）
矩形（芯片外壳、模块框、寄存器位格等）

  - `x`（any）：左上角 x（数字或绑定）
  - `y`（any）：左上角 y
  - `width`（any）：宽
  - `height`（any）：高
  - `rx`（any）：圆角半径 x，可选
  - `ry`（any）：圆角半径 y，可选

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-circle`（SVG 绘图）
圆形（LED、节点、定位点等）；颜色/半径可绑定状态

  - `cx`（any）：圆心 x
  - `cy`（any）：圆心 y
  - `r`（any）：半径

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-ellipse`（SVG 绘图）
椭圆

  - `cx`（any）：中心 x
  - `cy`（any）：中心 y
  - `rx`（any）：水平半径
  - `ry`（any）：垂直半径

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-line`（SVG 绘图）
直线（连线、引脚、分割线）；颜色/虚线/流动效果可绑定状态

  - `x1`（any）：起点 x

共用属性（仅本节点支持以下编号）： S21 y1, S22 x2, S23 y2, S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-polyline`（SVG 绘图）
折线（连线路径、波形折线）；points 支持状态/表达式绑定

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持 { state } / { expr } 动态绑定（如 "0,0 10,10 " 表达式拼接）

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-polygon`（SVG 绘图）
多边形（MOS 管、箭头头部、芯片定位缺口等）；points 支持动态绑定

  - `points`（any（必填））：点列表："x,y x,y ..." 字符串、[x,y] 数组或数字数组，也支持 { state } / { expr } 动态绑定

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-path`（SVG 绘图）
任意路径（芯片定位缺口、自定义符号、曲线）；d 支持状态/表达式动态生成，只允许 SVG path 命令与数字，必须以 M/m 开头

  - `d`（any（必填））：SVG path d 属性：静态字符串（必须以 M/m 开头）或 { state } / { expr } 动态路径表达式，如 "M10 10 H60 V40 Z"

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick, S20 dashFlow

#### `svg-text`（SVG 绘图）
SVG 图中文字标注；text 支持状态绑定文本；fontFamily 可写字体族或 var(--ui-font-family)

  - `x`（any）：文字 x（数字或绑定）
  - `y`（any）：文字 y（基线位置，数字或绑定）
  - `text`（text（必填））：文字内容（字符串/数字/布尔或状态绑定对象，支持 prefix/suffix）
  - `fontSize`（any）：字号 1–400，默认 13，支持绑定
  - `fontWeight`（any）：字重 100–900 或 normal/bold/bolder/lighter，支持绑定
  - `fontFamily`（any）：字体族，如 "Microsoft YaHei" 或 var(--ui-font-family)，支持绑定
  - `textAnchor`（any）：水平对齐：start（默认）/middle/end，支持绑定
  - `dominantBaseline`（any）：垂直对齐：auto/alphabetic/middle/central/hanging 等，支持绑定

共用属性（仅本节点支持以下编号）： S1 fill, S2 stroke, S3 strokeWidth, S4 strokeDasharray, S5 strokeLinecap, S6 strokeLinejoin, S7 opacity, S8 fillOpacity, S9 strokeOpacity, S10 transform, S11 rotate, S12 rotateX, S13 rotateY, S14 clipPath, S15 transition, S16 drag, S17 onHover, S18 onHoverOut, S19 onClick

#### `svg-g`（SVG 绘图）
SVG 图形分组：children 放多个 svg-* 图形，可统一 fill/stroke/strokeWidth/opacity/transform/rotate，可整体绑定点击动作

  - `children`（nodes（必填））：分组内的 SVG 子节点数组（只能是 svg-* 节点或容器内别名）
  - `fill`（any）：整组填充色，可绑定
  - `stroke`（any）：整组描边色，可绑定
  - `strokeWidth`（any）：整组线宽 0–100，可绑定
  - `strokeDasharray`（any）：整组虚线样式，如 "5 4"，可绑定
  - `opacity`（any）：整组透明度 0–1，可绑定
  - `transform`（any）：整组变换，如 "translate(20,10)"，可绑定
  - `rotate`（any）：整组旋转角度（度），可绑定
  - `rotateX`（any）：整组旋转中心 x（可选）
  - `rotateY`（any）：整组旋转中心 y（可选）
  - `clipPath`（any）：可选：整组裁剪引用 "url(#clipId)" 或状态/表达式绑定
  - `onClick`（actions）：可选：点击整组执行白名单动作（含条件/if/batch/clock）
  - `onHover`（actions）：可选：指针移入整组时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出整组时执行白名单动作
  - `transition`（any）：可选：CSS 过渡动画对象 { duration, easing?, delay?, properties? }
  - `drag`（any）：可选：受控拖拽对象（单轴 state/axis x|y 或 XY xState/yState；mode delta|absolute；详见协议说明）

本节点无共用属性引用。

#### `svg-arrow`（SVG 绘图）
便捷箭头组件：从 (x1,y1) 指向 (x2,y2)，自动生成箭头头部；颜色/坐标/旋转可绑定状态

  - `x1`（any）：起点 x（数字或绑定）
  - `stroke`（any）：箭头颜色（颜色字符串/var(--ui-*)/本地渐变 url(#id)/绑定对象）
  - `color`（any）：stroke 的别名（箭头颜色）
  - `strokeWidth`（any）：线宽 0–100，默认 2，可绑定
  - `strokeDasharray`（any）：虚线样式，如 "5 4"，可绑定
  - `opacity`（any）：透明度 0–1，可绑定
  - `headSize`（any）：箭头头部大小 1–200，默认 10，可绑定
  - `dashed`（boolean）：是否虚线（5 4）
  - `transform`（any）：变换字符串（translate/scale/rotate/skewX/skewY/matrix），可绑定
  - `rotate`（any）：旋转角度（度），可绑定；默认绕中点旋转
  - `onClick`（actions）：可选点击动作（白名单 set/toggle/add/reset/tick/if/batch/clock）

共用属性（仅本节点支持以下编号）： S21 y1, S22 x2, S23 y2, S24 rotateX, S25 rotateY, S26 clipPath, S27 onHover, S28 onHoverOut, S29 transition, S30 drag, S20 dashFlow

#### `svg-grid`（SVG 绘图）
绘图辅助网格：在 svg 内画竖线/横线背景，可配合 svg-line/polyline 画波形或坐标图

  - `x`（any）：网格左上 x，默认 0（数字或绑定）
  - `y`（any）：网格左上 y，默认 0
  - `width`（any）：网格宽度 0–100000，默认 320
  - `height`（any）：网格高度 0–100000，默认 200
  - `columns`（any）：列数（整数 1–100，默认 10）
  - `rows`（any）：行数（整数 1–100，默认 8）
  - `stroke`（any）：网格线颜色（颜色/var(--ui-*)/绑定），默认 var(--ui-border-strong)
  - `strokeWidth`（any）：网格线宽 0–100，默认 1
  - `opacity`（any）：网格透明度 0–1，默认 0.45
  - `transform`（any）：网格变换字符串，可绑定
  - `rotate`（any）：网格旋转角度（度），可绑定

共用属性（仅本节点支持以下编号）： S24 rotateX, S25 rotateY, S26 clipPath, S29 transition, S30 drag, S27 onHover, S28 onHoverOut
