---
name: academic-talk-organizer
description: Organize supplied research into an audience-specific academic briefing or adapt a starting deck, with editable template-based slides, timed speaker notes, evidence mapping, rehearsal questions and rendered previews.
---

# 学术汇报内容组织

适用于已有论文、报告、图表或起始演示文件，需要为组会、答辩或评审生成或改编演示稿的任务。阅读 /input/case.json 和实际 task.md，以原始 output_contract、实际文件和案例指令为准。工作文件放在 /app/work，提交产物放在 /app/output。相对脚本路径以本 Skill 目录为基准，Harbor 安装目录通常为 /skills/weekly-skill。

## 五项处理接口

Agent 可按接口名调用，例如“用 audience 接口为现有答辩稿确定背景和术语铺垫”。这些接口读写同一份工作计划，供后续阶段复用。完整汇报按表中顺序执行。单项任务读取相应参考文件，使用已给出的上游结果；缺少关键前提时，只补齐本项所需字段，标明待确认事项。

| 接口 | 输入 | 输出到工作计划 | 参考 |
| --- | --- | --- | --- |
| `report_goal` 报告目标 | 任务、听众、时长、页数、材料边界 | `goal`、`success_criteria`、`slide_count`、`duration_seconds`、`qa_reserve_seconds`、`claim_ceiling` | [报告目标](references/report-goal.md) |
| `audience` 听众适配 | 听众角色、先验线索、目标与预算 | `audience`、`audience_profile`，含先验、关注点、质疑、背景秒数、术语和证据深度 | [听众适配](references/audience.md) |
| `narrative` 叙事顺序 | 目标、听众、候选内容与模板 | 有序 `pages[]`，含 `role`、`seconds`、`transition`、`selection_reason`，以及 `deferred_content` | [叙事顺序](references/narrative.md) |
| `key_message` 逐页重点 | 逐页计划、原始材料、证据定位、版式 | `pages[].claim`、`evidence`、`visual`、`notes`，材料不足时填 `unverified_reason` | [逐页重点](references/key-message.md) |
| `qa_prep` 问答准备 | 听众质疑、成稿页序、主张、证据和局限 | `qa[]`，含 `slide`、`question`、`answer`、`boundary`、`evidence`，按需给出 `backup` | [问答准备](references/qa-prep.md) |

五项接口将分析写入工作计划。传给 deck.py 时沿用其既有字段和类型，额外分析字段供 Agent 编排、复核与生成案例要求的材料。最终 result.json 按案例原始输出契约组织。

## 完整运行

1. **查验输入。** 定位全部给定材料、规定的 PPTX/POTX 模板与起始稿，读取资源清单（若提供 environment/resources.yaml）。明确新建或修改、目标听众、语言、页数如何计算、时长是否含问答、强制内容、素材及修改范围。先在 result.json 保存真实的进行中状态、原始 case_id 与契约字段，后续逐步补齐。记录未找到的文件或相互冲突的要求，按题意优先级处理。
2. **运行五项接口。** 按上表更新同一份工作计划，按[交付验收](references/acceptance.md)配置来源锚点和问答绑定，并将 evidence_policy 设为 checked。完成核心页的证据复核后，回看目标是否仍能达成；发现证据缺口时，下调措辞或调整页序，再据此完成问答。
3. **生成可编辑文件。** 阅读 [模板与导出](references/production.md)。先检查母版、版式和起始页。以实际模板为基础创建，或在实际起始稿的副本上按范围修改。用 scripts/deck.py 的 inspect 获取版式与 shape ID，再用 build 或平台工具生产幻灯片。优先用原生文本、表格、图表、备注及公式对象。原始科研图像保持清晰，附出处及图注。重新打开输出，核对模板关联、页序、现有对象和逐页备注。
4. **对照与彩排。** 将逐页主张、正文要点、数字、公式、图表和讲稿映射到材料，生成案例要求的映射表和问答稿。逐页将 PPTX 实际内容与计划比对。进行真实 Office 渲染，逐页检查图轴、字号、符号、溢出、裁切和缺字。发现问题后修改源 PPTX、重新导出并复查。保留源与模板标识、修改前后及实际渲染验证记录。
5. **完成交付。** 按[交付验收](references/acceptance.md)检查证据锚点、成稿与输出契约。输出真实 PPTX、真实 PDF/PNG 预览、页级证据和问答材料。按原始字段名、层级、类型和路径填写 result.json。保存 case_id、实际产物、状态、来源、未决事项和变更记录，按契约放置或引用这些信息。逐个检查路径和文件可读性。材料缺失、证据不足、执行失败、无法渲染分别注明，保留已完成的可用部分。时间紧时优先完成模板原生 PPTX、必需页的主张与证据、实际渲染及结果契约。

科学结论来自实际给定材料，术语、数据、比较口径与结论强度均以原始出处为准。查看 [虚构示例](examples/README.md) 了解可重复的调用及验收。
