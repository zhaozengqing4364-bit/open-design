# Metria Luminous Intelligence V2.0｜衡序·曜智

这是已注册设计系统 `user:metria-luminous-intelligence-v2-0` 的增强包。本项目在原有 brand extraction 结果上增量更新，不创建第二个设计系统。

## 快速使用

```html
<link rel="stylesheet" href="system/variables.css">
```

默认只加载浅色令牌。`.dark` 与 `system/variables.dark.css` 仅作为历史兼容入口，新产品不以深色页面作为默认表达。

## 入口文件

| 文件 | 用途 |
| --- | --- |
| `DESIGN.md` | 语义、组件、页面、AI、运动与验证契约 |
| `BRAND.md` | 面向品牌与内容团队的简洁指南 |
| `SKILL.md` | 供设计与实现 Agent 使用的执行规范 |
| `brand.json` | Open Design 注册与预览的结构化品牌数据 |
| `system/variables.css` | 浅色令牌与 `.dark` 映射，含兼容别名 |
| `system/variables.dark.css` | 历史深色兼容令牌，不作为默认入口 |
| `system/kit.css` | 浅深色组件包共享样式 |
| `system/kit.js` | Agent 状态、证据展开、审批和表单演示 |
| `system/tokens.default.json` | 标准密度结构化令牌 |
| `system/tokens.dark.json` | 深色兼容语义令牌 |
| `system/tokens.compact.json` | 紧凑密度令牌 |
| `system/theme.json` | 组件库桥接配置 |
| `system/kit.html` | 浅色组件契约与状态示例 |
| `system/kit.dark.html` | 深色兼容检查页 |
| `system/index.html` | 设计系统总览与文件导航 |
| `system/artifacts/` | Landing、Deck、Poster、Email、Newsletter、Form 预览 |
| `source_examples/` | 从本地参考包保留的真实截图和源示例 |

## 令牌策略

当前唯一方向为 `Lucid Momentum｜明晰动势`，色彩主题为 `Bright Current｜晴川蓝绿`。固定 CSS 色值只有七个：`#F7FAFF`、`#FFFFFF`、`#24344D`、`#63728A`、`#DCE6F1`、`#2F6FED`、`#27B890`。Hover、Pressed、弱表面、边界和阴影通过 `color-mix()` 派生。

默认采用高明度 Light-first 工作面；命令、Agent Run、专注、安全确认和 Inspector 也优先采用浅蓝或薄荷浅表面。蓝墨只用于文字与精密结构，不铺成大面积背景。控件圆角 `6px`、独立面板 `8px`、边界 `1px`；间距以 `2px` 光学校准和 `4px` 生产节奏组织。

## 校验

运行项包括：JSON 语法、CSS 括号与色值白名单、HTML 结构、品牌预览、最终注册、关键组件清单、中文可见文案与 Reduced Motion。

## 证据限制

本轮依据粘贴的 DESIGN.md、本地 Token/组件文档与 CRM 截图完成。源包没有独立 Logo、字体文件或可复用线上品牌资产，因此没有生成替代 Logo，也没有伪造字体文件。

## Provenance

Formalized by Open Design from candidate 5f72f422-41de-4b1b-9aee-d23152eb38f6.
