# SVG 本地定义与复用 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

**v0.13.0 实测兼容性说明**：svg-use.ref 请用不带 # 的 id，例如 "host"；渐变/裁剪仍用 url(#id)。上游原文件保留历史写法，本模块以实际校验行为为准。

- SVG 本地定义、裁剪、符号复用与虚线流动（v0.13）：定义统一放 `svg-defs`（在 `svg` 的 children 中）；渐变引用 `fill/stroke: "url(#g1)"` 或绑定对象；裁剪引用 `clipPath: "url(#c1)"` 或绑定对象；符号用 `svg-symbol` 定义 `id`，在可见处用 `{ "type":"svg-use", "ref":"s1", "x":..., "y":..., "width":..., "height":... }` 复用，事件/拖拽/过渡写在 `svg-use` 上；id 必须字母开头、≤64 字符、同组件唯一；禁止外部 url、filter、mask、pattern；定义容器内节点不直接渲染交互。`dashFlow`: `{ "duration": 800, "distance": 20, "reverse": false, "easing": "linear", "running": true }`（`running` 可写 state/expr 绑定），给虚线描边加 CSS `stroke-dashoffset` 流动动画，仅可绘制图形/箭头支持，纯视觉不推进逻辑时间；`prefers-reduced-motion` 时自动停止。

#### `svg-defs`（SVG 绘图）
SVG 本地定义容器：放渐变（svg-linearGradient/svg-radialGradient）、裁剪（svg-clipPath）与可复用符号（svg-symbol），不直接绘制；引用只用本地 url(#id) 或 svg-use.ref="#id"，禁止外部资源

  - `children`（nodes（必填））：定义节点数组：svg-linearGradient / svg-radialGradient / svg-clipPath / svg-symbol，至少 1 个

#### `svg-linearGradient`（SVG 绘图）
受限线性渐变定义（必须放在 svg-defs 内，仅本地使用）：通过 fill/stroke: "url(#渐变id)" 引用；至少 1 个 svg-stop

  - `id`（string（必填））：渐变唯一 id（字母开头，仅字母数字 _ -，≤64 字符）
  - `x1`（any（必填））：起点 x，支持数字（0–1 或用户坐标）或百分比字符串 "0%"
  - `y1`（any（必填））：起点 y
  - `x2`（any（必填））：终点 x
  - `y2`（any（必填））：终点 y
  - `gradientUnits`（string）：可选：objectBoundingBox（默认）或 userSpaceOnUse；可选值：`objectBoundingBox` / `userSpaceOnUse`
  - `spreadMethod`（string）：可选：pad（默认）/reflect/repeat；可选值：`pad` / `reflect` / `repeat`
  - `children`（nodes（必填））：svg-stop 数组（1–20 个）

#### `svg-radialGradient`（SVG 绘图）
受限径向渐变定义（必须放在 svg-defs 内，仅本地使用）：通过 fill/stroke: "url(#渐变id)" 引用；至少 1 个 svg-stop

  - `id`（string（必填））：渐变唯一 id（字母开头，≤64 字符）
  - `cx`（any）：圆心 x（默认 0.5 或 "50%"）
  - `cy`（any）：圆心 y
  - `r`（any）：半径
  - `fx`（any）：焦点 x，可选
  - `fy`（any）：焦点 y，可选
  - `gradientUnits`（string）：可选：objectBoundingBox（默认）或 userSpaceOnUse；可选值：`objectBoundingBox` / `userSpaceOnUse`
  - `spreadMethod`（string）：可选：pad（默认）/reflect/repeat；可选值：`pad` / `reflect` / `repeat`
  - `children`（nodes（必填））：svg-stop 数组（1–20 个）

#### `svg-stop`（SVG 绘图）
渐变色标（只能作为 svg-linearGradient / svg-radialGradient 的子节点）

  - `offset`（any）：色标位置：0–1 数字或百分比字符串 "0%"–"100%"
  - `stopColor`（any）：颜色（#rgb/#rrggbb/#rrggbbaa、rgb()/hsl()、颜色名、var(--ui-*)，不允许 url()），支持状态/表达式绑定
  - `stopOpacity`（any）：透明度 0–1，支持绑定

#### `svg-clipPath`（SVG 绘图）
受限裁剪区域定义（必须放在 svg-defs 内，仅本地使用）：图形等通过 clipPath: "url(#裁剪id)" 引用；裁剪形状不直接渲染

  - `id`（string（必填））：裁剪唯一 id（字母开头，≤64 字符）
  - `children`（nodes（必填））：裁剪形状数组（1–100 个可绘制图形；不能放 svg-use/svg-defs）

#### `svg-symbol`（SVG 绘图）
可复用局部图形符号定义（必须放在 svg-defs 内）：定义一次图形，通过 svg-use 引用；符号内不能嵌套 svg-defs/svg-use 防止递归；符号内节点不直接响应事件，交互写在 svg-use 或普通图形上

  - `id`（string（必填））：符号唯一 id（字母开头，≤64 字符）
  - `viewBox`（string）：可选：符号自身坐标系 "minX minY width height"（宽高必须 >0）
  - `children`（nodes（必填））：符号内容图形节点数组（1–200 个；支持 repeat；不能放 svg-defs/svg-use）

#### `svg-use`（SVG 绘图）
复用 svg-symbol：在可见位置引用一个本地符号，可设置 x/y/width/height、填充描边、透明度、变换、裁剪、过渡、事件与拖拽

  - `ref`（string（必填））：要引用的 svg-symbol id：写 "symbolId"（不带 #）（必须存在于同一个 svg-defs 中）
  - `x`（any）：放置 x（默认 0，可绑定）
  - `y`（any）：放置 y（默认 0，可绑定）
  - `width`（any）：可选宽度（正数），可绑定
  - `height`（any）：可选高度（正数），可绑定
  - `fill`（any）：填充色/本地渐变/绑定，可选
  - `stroke`（any）：描边色/本地渐变/绑定，可选
  - `strokeWidth`（any）：线宽 0–100，可绑定
  - `opacity`（any）：透明度 0–1，可绑定
  - `fillOpacity`（any）：填充透明度 0–1，可绑定
  - `strokeOpacity`（any）：描边透明度 0–1，可绑定
  - `transform`（any）：变换字符串，可绑定
  - `rotate`（any）：旋转角度（度），可绑定
  - `rotateX`（any）：旋转中心 x（可选）
  - `rotateY`（any）：旋转中心 y（可选）
  - `clipPath`（any）：可选：裁剪引用 "url(#clipId)" 或绑定
  - `onClick`（actions）：可选：点击实例执行白名单动作（含 if/batch/clock）
  - `onHover`（actions）：可选：指针移入实例时执行白名单动作
  - `onHoverOut`（actions）：可选：指针移出实例时执行白名单动作
  - `transition`（any）：可选：CSS 过渡动画对象
  - `drag`（any）：可选：受控拖拽对象（单轴或 XY、delta 或 absolute）
