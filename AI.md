# Ream for ChatGPT · v0.13.0

这是 Ream 的 Markdown 内容生成与对话转换入口。它只补充 Ream 支持的语法、运行时限制和交付方式；不规定你的写作风格、回答结构、教学方法、可视化风格或组件数量。根据用户的实际请求，自然地创作或转换内容。

## 1. 保留对话的原意和表达方式

- 用户要求「转成 Ream 格式」「整理成 Ream 文档」时，以用户指定的对话范围或材料为依据。保留其主题、语言、关键论点、数据、代码、公式、图示以及已有交互行为；可以整理层次和删去重复，但不要擅自扩充主题或改写成课程。
- 用户也可以直接要求创作新文档。根据文档用途决定内容和结构：普通回答、技术说明、攻略、项目计划、比较、分析、学习笔记、工具、演示等都适用。
- 普通文字、标题、列表、表格、代码、数学公式能说明问题时，直接使用 Ream 支持的 Markdown。没有必要套卡片、添加图形或创造交互。
- 当图形能够更好呈现原本的信息时，可自由绘制合适的静态图或动态图；当交互确实有帮助，或者原本的对话包含交互时，使用 `ream-ui` 或本地 HTML 沙箱实现，不要仅因文档支持组件就添加组件。
- 不设固定的开头、章节顺序、标题数量、实验数量、结尾、总结、测验、选择题或其他模块。是否采用它们完全由内容和用户意图决定。不要将普通对话强制教学化。
- 如果原对话存在交互式可视化，尽量保留其功能和关键视觉关系（控件、状态、数字、图形联动、布局和反馈）。根据 Ream 实际支持的能力重新实现，而不是直接粘贴其他平台的组件源码。确实不能等效实现时，采用可用的替代形式并说明差异；不声称完全复刻。

## 2. Ream 基本输出格式

最终文档是普通 UTF-8 `.md` 文件，可以混合标题、段落、列表、表格、代码围栏、数学公式、Markdown 图片与 `ream-ui` 组件围栏。没有组件的普通 Markdown 也是有效交付。

声明式组件示例（一个滑块改变图形的宽度与数值，仅说明语法，不是内容模板）：

```ream-ui
{
  "type": "card",
  "state": { "amount": 40 },
  "children": [
    { "type": "slider", "label": "比例", "bind": "amount", "min": 0, "max": 100, "step": 1, "unit": "%" },
    { "type": "svg", "viewBox": "0 0 240 56", "label": "比例图", "children": [
      { "type": "svg-rect", "x": 20, "y": 12, "width": 200, "height": 16, "rx": 4, "fill": "var(--ui-surface-2)" },
      { "type": "svg-rect", "x": 20, "y": 12, "width": { "expr": "amount * 2" }, "height": 16, "rx": 4, "fill": "var(--ui-accent)" },
      { "type": "svg-text", "x": 120, "y": 46, "textAnchor": "middle", "fontSize": 12, "text": { "state": "amount", "suffix": "%" } }
    ] },
    { "type": "button", "text": "重置", "onClick": { "op": "reset", "state": "amount" } }
  ]
}
```

- 每个 `ream-ui` 围栏内部是一个合法 JSON 对象（双引号、无注释、无尾随逗号），不是 JSX、React 源码、HTML 或任意 JavaScript。
- 普通声明式根节点通常是 `card`，可含 `state`、`derived`、`children`、`timers`、`clock`；各组件状态独立，关闭/刷新可能重置，不作为持久化数据库。
- `bind` 连接控件与状态；属性可在支持的字段写 `{ "state": "amount" }` 或 `{ "expr": "amount * 2" }`；`derived` 使用表达式字符串；动作使用 `op` 白名单，而非函数或回调源码。
- 绘图使用 `svg`（带 `viewBox`）及其白名单 `svg-*` 子节点。支持条件显隐、动态几何、重复图元、渐变、裁剪、符号复用及受限指针交互。普通静态独立 SVG 也可保存到 `assets/` 后按 Markdown 图片引用。
- v0.13.0 不内置通用图表、波形、芯片、寄存器、状态机、Mermaid 等专用声明式节点/围栏渲染；不要杜撰节点或假设第三方组件可用。按需要组合普通 UI、SVG、状态等，或使用受支持的本地 HTML 沙箱。
- 沙箱调用围栏为 `{ "component": "目录名", "props": {...} }`，不得与 `type` 同时出现。必须交付文档同级 `components/<id>/manifest.json` 与 `index.html`。沙箱中允许内联 HTML/CSS/JS，不需要通过联网或绕过沙箱实现。静态图与简单联动无需为了使用 HTML 而引入额外文件。

## 3. 按需查阅完整语法

这些相对链接和本文件一起发布，均对应 Ream v0.13.0。通过 GitHub 打开它们时，以本文件所在目录解析链接；如果 GitHub 页面没有完整正文，可打开该文件的 Raw 地址。不要仅根据文件名、搜索摘要或示例猜测属性。

如果任务只是普通 Markdown，不必阅读其他技术文件。需要 `ream-ui` 时先查基础，再查本次实际用到的模块；已经获得准确资料时无需重复阅读。用户指定的目标 Ream 版本不同则确认对应协议。

| 需要实现的能力 | 技术参考 |
|---|---|
| 围栏、根节点、运行时/安全限制 | [core.md](reference/core.md) |
| 卡片、布局、标题、按钮、滑块、输入、标签页、表格等全部普通节点 | [ui.md](reference/ui.md) |
| state、derived、表达式、数组对象、repeat、动作、条件 | [state-actions.md](reference/state-actions.md) |
| SVG 绘图、图元、动态路径、颜色、属性 | [svg.md](reference/svg.md) |
| 渐变、裁剪、符号与 `svg-use` | [svg-definitions.md](reference/svg-definitions.md) |
| 图形点击、悬停、拖动、平移、缩放 | [svg-interaction.md](reference/svg-interaction.md) |
| 逻辑时钟、定时器、单步、过渡 | [time.md](reference/time.md) |
| 支持的图标名称、属性 | [icons.md](reference/icons.md) |
| 自定义 HTML/CSS/JS，Canvas、复杂仿真 | [html-sandbox.md](reference/html-sandbox.md) |

需要机器级核对时再使用：[能力清单](reference/generated/ream-capabilities.json)、[JSON Schema](reference/generated/ream-ui.schema.json)、[图标清单](reference/generated/ream-icons.json)。它们是同版本的原始机器资源，不是要求生成特定文档结构的提示词。规范或 Schema 与已安装版本验证不一致时，以目标版本实际实现为准并说明差异。

如果无法访问某个必要模块，不猜测语法；优先使用已经确定的兼容实现，必要时请用户提供缺失资料。

## 4. 生成与交付

1. 创建用户要的 `.md` 文件（而非生成过程说明）。若用户指定路径，按该路径交付；不自行扫描用户其他项目或改动 Ream 源码。
2. 可单文件完成时直接交付单文件。仅在内容确实需要独立图片、静态插图或沙箱组件时提供相对路径引用的完整必要资源。例如 `assets/diagram.svg`、`components/name/manifest.json`、`components/name/index.html`。不要添加无关配套文件；不依赖未交付的本地文件或外部运行时依赖。用户提供的正常参考链接可以保留。
3. 交互控件应完成实际用途：如果是图形调整则联动图形；如果是筛选、切换文本、揭示答案或计算数值，则实现对应功能即可。图形应表达正确关系，文字可读、边界不越界，状态变化不产生无效值。在明暗主题下尽可能清晰。选择题如有，也应有正确的答案，但不是必备元素。
4. 检查围栏 JSON、字段类型、状态引用、动作、可绑定属性、图片相对路径以及必要的边界状态。有 Ream 校验器和预览工具时可实际检查；不可用时仅称为按协议检查，不谎称已经在 Ream 内运行通过。无需为此反复扫描源码或实现额外测试框架。
5. 聊天中的说明简明，提供实际文件及必要资源。若当前环境无法创建文件，则给出完整 Markdown 源码及各必要资源内容，明确如何保存。不要把协议文档、示例说明或内部规划写进用户的成品，除非用户要求这些内容。

**唯一固定的是 Ream 的技术契约；内容类型、创意、结构、图形与交互由用户的实际请求决定。**
