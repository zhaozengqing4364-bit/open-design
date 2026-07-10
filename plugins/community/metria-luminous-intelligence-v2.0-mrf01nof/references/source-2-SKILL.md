---
name: metria-luminous-intelligence-v2
description: Apply the registered Metria Luminous Intelligence V2.0 design system to enterprise products, CRM, dashboards, Agent workspaces, workflows, admin tools and brand artifacts.
---

# Metria Luminous Intelligence V2.0

## 使用前

1. 完整读取根目录 `DESIGN.md`。
2. 加载 `system/variables.css`；`system/variables.dark.css` 只用于兼容检查，不作为新产物默认入口。
3. 识别当前用户、对象、权限、任务、事实依据、下一步、风险与审计记录。
4. 选择与任务匹配的页面模式和一个 Signature Moment。

## 设计步骤

1. 用晴空蓝白画布与白色表面组织通透、连续的主要工作区。
2. 用蓝墨建立文字和关键数字，不把深色铺成命令层、Agent 舞台或固定壳层。
3. 用澄澈蓝表示主交互、Focus、选择、链接、实时数据与 AI 执行。
4. 用鲜薄荷表示完成、协作、增长、已验证和健康状态；风险与异常依靠文字、图标和位置表达。
5. 让对象、证据、异常、下一步动作和下钻形成闭环。
6. 缺少对象、角色或配置时，在当前流程内选择或快速新建并自动关联。
7. 为 AI 行为补齐范围、阶段、来源、成本或置信度、审批、接管、撤销、失败和审计。

## 组件选择

- 通用任务：Button、Input、Card、Data Grid、Drawer、Dialog。
- 对象页：Verified Object Header + Intelligent Inspector。
- Dashboard：Brand Focal Zone + Signal Metric + 异常队列 + 对象列表。
- AI 或自动化：Contextual Action + Agent Run Stage + Evidence Thread。
- 高风险写入：Approval Gate。
- 快速操作：Luminous Command Surface。

## 不可违背

- 不写七个注册色值之外的固定 CSS 颜色。
- 默认高明度 Light-first；命令、Agent Run、专注、安全确认和 Inspector 也优先使用蓝白或薄荷浅表面。
- 控件圆角为 6px、面板为 8px、边界为 1px；不做卡片套卡片。
- 不用默认组件库皮肤、四 KPI 模板 Dashboard、大面积深色工作面、随机渐变、发光轮廓、光球或机器人插画。
- 不显示私有推理；高风险 AI 不自动执行。
- 不让用户离开当前任务去别的模块补资料。

## 验证

- 检查 Default、Hover、Focus、Pressed、Selected、Loading、Error、Disabled、Read-only、Empty、Stale、Permission、Offline。
- 检查 Keyboard、Focus Return、320px、200% Zoom、Reduced Motion。
- 检查移除 Logo 后仍可通过蓝白层级、蓝墨秩序、澄澈蓝操作、鲜薄荷完成信号、排版与状态表达识别 Metria。
- 检查所有数据和指标有来源、周期、新鲜度与下钻，不伪造统计数字。
