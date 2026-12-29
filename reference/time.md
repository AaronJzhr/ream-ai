# 逻辑时钟、定时器与过渡 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

- 定时器与单步 `timers` / `tick`：顶层 `"timers": [ { "interval": 200, "runWhen": { "state": "running" }, "onTick": { "op": "toggle", "state": "led" } } ]`；`interval` 为 50–60000ms 或 `{state}/{expr}` 绑定；`runWhen` 可为布尔或条件对象（只写 `{state:"running"}` 按布尔真值判断，也支持 `{expr:"..."}`）；`onTick` 为动作对象/数组，**任何层级都不能再包含 `tick`**（包括 if/batch 分支内）；最多 12 个定时器；组件卸载/切换模式自动清理。按钮写 `onClick: { "op": "tick" }` 可手动单步执行所有定时器 `onTick`（忽略 `runWhen`），`{ "op": "tick", "value": 1 }` 或 `{ "expr": "..." }` 只执行指定 0 起始下标定时器。timers 是粗粒度 UI 回调，不是高精度硬件时钟。

- 统一逻辑时钟 `clock`（v0.13）：顶层 `"clock": { "time": "t", "running": "run", "dt": "dt", "speed": "speed", "interval": 16, "maxDelta": 100, "step": 16 }`；`time`（逻辑时间）与 `running`（运行开关）必填并在 `state` 声明；`dt/speed` 若写也必须在 state 中；`time/running/dt/speed` 不能指向同一个键；运行时用 `performance.now()` 实测 elapsed，按速度倍率缩放并 clamp `maxDelta`，先更新 `time`（与 `dt`），再推进其他模拟（如 timers/物理量）；`clock` 动作 `{ "op":"clock", "command":"play"|"pause"|"toggle"|"step"|"reset", "value"?: 正数或 {expr} }` 控制开始/暂停/切换/单步（step 默认用 clock.step 毫秒）/重置（清零 time/dt，不改 running）。逻辑模拟与视觉过渡分离：clock 驱动逻辑状态，`transition`/`dashFlow` 只是纯 CSS 视觉动画，不推进逻辑时间，三者不可互相替代。

- 过渡动画 `transition`（SVG 节点，纯视觉）：`{ "duration": 150, "easing": "ease", "delay": 0, "properties": ["fill", "stroke-width"] }`；duration/delay 毫秒，easing 为 linear/ease/ease-in/ease-out/ease-in-out；未写 properties 默认 all；常用于 LED 颜色、线路变色、透明度、transform 平滑变化。
