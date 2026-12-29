# 本地 HTML 沙箱 · v0.13.0

> 从同版本官方技术说明自动分模块。主入口：[AI.md](../AI.md)。运行时以实际校验器为准。

## 4. 本地 HTML 沙箱组件（复杂 SVG/Canvas/动画/仿真）

- 围栏 JSON：`{ "component": "组件目录名", "props": { ... } }`
- 文件位置：`<文档同级>/components/<组件目录名>/manifest.json` + `index.html`（单文件内联 CSS/JS）
- manifest 示例：`{ "id": "gpio-led", "name": "GPIO 输出小灯", "version": "1.0.0", "description": "说明", "height": 240, "props": { "pin": { "type": "number", "default": 13, "label": "GPIO 引脚" } } }`
- 组件通过 `window.__REAM_PROPS__`（兼容旧 `window.__MDTOOL_PROPS__`）读取合并后的 props；样式使用 `--ui-*` token（如 `--ui-background`、`--ui-surface`、`--ui-text`、`--ui-border`、`--ui-primary`、`--ui-accent`、`--ui-danger`、`--ui-radius`、`--ui-font-family`）或内联 CSS。
- 安全：sandbox: sandbox="allow-scripts"（绝不给 allow-same-origin）；csp: default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; font-src data:; media-src data: blob:; connect-src 'none'; frame-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'；themeSync: 宿主注入 --ui-* token；主题变化通过 postMessage({type:"ream:theme", tokens}) 同步（同时发旧 mdtool:theme 兼容），不重建 iframe；resize: 仅接受组件发来的 ream:resize（兼容旧 mdtool:resize）高度消息（80–1200）；localOnly: 只读取文档同目录 components/<id>/，不做联网组件库、全局组件库或 zip 管理页
- AI 输出 HTML 组件时必须同时给出 `manifest.json` 和 `index.html` 的完整内容；不能引用网络资源。
- 需要动态图时，可先考虑声明式 `svg-*` 与 state 绑定；若复杂动画、Canvas 或自定义逻辑确实需要 HTML 沙箱：在 `index.html` 里用内联 `<svg viewBox="...">` 或 `<canvas>` 画主体，按钮/开关/滑块通过 JS 改变 SVG/Canvas 的路径、颜色、文字、连线或波形，。如果交互的用途只是展示或切换文字，则保留该用途即可。
- 沙箱组件的最小结构：
  ```html
  <!doctype html><html><head><meta charset="utf-8"><style>
    /* 使用 var(--ui-surface)、var(--ui-text)、var(--ui-border)、var(--ui-accent) 等 --ui-* token */
    body{margin:0;font-family:var(--ui-font-family,system-ui);color:var(--ui-text,#1f2328);background:transparent}
  </style></head><body>
    <svg viewBox="0 0 480 260" role="img" aria-label="...">...</svg>
    <button type="button" id="toggle">按下按键</button>
    <script>
      var props = window.__REAM_PROPS__ || {};
      // 监听按钮/开关，更新 SVG 的 class、路径、文字、电压/状态读数
    </script>
  </body></html>
  ```
