# questionnaire-link-tester

通过浏览器实际打开问卷答题链接并模拟答题，核验线上问卷逻辑是否与题目文档、方程式规则一致。

## 能力

- 跳转 / 显示隐藏：触发选项后目标题是否出现、无关题是否隐藏、跳转是否到位。
- 终止甄别：终止访问选项是否正确提前结束、不计入结果。
- 赋值 / 默认勾选：条件触发后默认勾选、赋值选项是否落地。
- 配额 / 互斥 / 必答：互斥选项、必答题、配额限制是否正确拦截。

## 与离线校验技能的分工

- `questionnaire-logic-check`：离线对照规则表校验写法语法、题号选项存在性、冲突。
- 本技能：在真实链接上答题，端到端验证规则是否生效。

## 目录结构

```
questionnaire-link-tester/
├── SKILL.md                      # 工作流、四类核验维度、红线、交付模板
├── references/
│   ├── equation-rules.md         # 方程式规则依据
│   ├── parsing.md                # 文档字段识别与题型归一化
│   └── test-cases.md             # 用例推导、题型作答要点、缺陷分级
└── scripts/
    └── extract_docs.py           # 解析题目/规则表为结构化 JSON
```

## 安装（接入其他 Agent 环境）

1. `git clone <仓库地址>`
2. 将 `questionnaire-link-tester` 放入目标环境技能目录（`.user_skills/` 或 `.skills/`）
3. `pip install openpyxl`（读 Excel 题目文档用）；浏览器答题由内置浏览器技能驱动

## 输入

- 问卷链接 URL（必选）
- 问卷题目文档（Excel/Word/PDF）
- 逻辑规则表 Excel（可选）；模拟受访者甄别信息（可选）

## 规则来源

CEM Pro 方程式规则，接口文档：https://cempro.cn/docs/index.html
