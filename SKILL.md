---
name: gaokao-volunteer-advisor
description: 本地高考志愿深度咨询工作流。用于单个考生两阶段咨询：出分前基于兴趣、目标、城市、专业偏好生成第一版方向分析；出分和一分一段发布后，核验当年政策、招生计划、院校专业、行业热度和薪资参考，生成仅供参考的 Markdown/PDF 志愿咨询报告。Use when an operator needs a local Gaokao volunteer-advising workflow, staged report, questionnaire, evidence pack, or final QA.
---

# 高考志愿深度咨询工作流

## 使用边界

本 skill 供咨询人员、老师或家长在本地运行。不要让考生直接运行内部工作流。对外交付物只能是资料收集问卷和最终报告。

所有填报建议仅供信息整理和决策参考，不构成录取承诺、填报代理意见、法律意见或结果保证。最终志愿填报由考生及监护人自行核验、自主决定、自行承担结果。

## 对外交付报告边界

最终 Markdown/PDF 报告默认面向考生和家长阅读，必须是可直接交付的正文，不要写入内部工作痕迹。

- 不要在最终报告正文或附录中加入 `QA Checklist`、内部检查结果、Research Plan、Evidence Pack 标题、工具调用过程、内部 prompt、/deep research 任务、本地文件路径或平台元数据。
- QA 必须执行，但只作为内部交付前检查；如需向操作者汇报 QA 结果，只在对话回复或单独内部文件中说明，不进入考生/家长版最终报告。
- 证据来源附录可以保留，但要写成考生和家长能理解的来源说明；不要暴露内部追溯字段、工具名称或未脱敏资料。
- 报告中不要出现“操作者确认”等内部协作口径；对外统一写“经补充确认”“据已补充资料”或直接说明资料口径。

## 必须使用 /deep research 的场景

凡涉及外部事实、当年政策、招生计划、院校章程、专业组、选科要求、录取位次、行业热度、薪资参考和限制条件，必须调用 `/deep research` 或所在 Agent 环境中等价的联网研究/资料核验能力。不得凭模型记忆、旧资料或未经核验的临时搜索直接下结论。

## 研究预算和节流规则

`/deep research` 是核验工具，不是无限展开的审计 workflow。选定考生并读取问卷后，也必须控制研究范围，默认使用“小批量、阶段化、先合成后补查”的方式执行。

默认核验执行方式（重要，先读）：

- 本 skill 所说的“深核验”默认用所在 Agent 环境中的有限联网检索和页面读取能力在主流程直接完成，例如 `WebSearch` + `WebFetch` 或等价工具；不默认启动会自动 fan-out 的 deep-research workflow。
- 原因：deep-research 的 fan-out workflow 会把研究问题拆成上百条 claim，并对每条 claim 起独立子 agent 做三票对抗校验，单个考生实测可消耗约 30% 周额度；这与下方“并行子 agent 不超过 6 个、不对 100+ claim 三票校验”的上限直接冲突。
- 轻量核验做法：优先抓官方源（省考试院、教育部、院校官网、招生章程）直接读；官方源本身即权威，胜过让多个子 agent 互相 refute。只对少数互相矛盾或高风险的事实做 2–3 个来源交叉，不对普通事实逐条三票校验；来源冲突显式标注并降级为“待确认”。
- 只有操作者明确要求“全量深研 / 启动 deep research workflow”时，才允许启动 fan-out workflow，并仍受本节所有上限约束。
- 不要依赖 workflow 的 resume 省额度：resume 需要 args 与原始运行逐字节一致才命中缓存，格式稍有差异就会整轮重跑、反而翻倍消耗。要重试就重新发一次轻量搜索，不要 resume 重型 workflow。

硬性上限：

- Survey Intake、列考生名单、读取并整理问卷阶段：禁止调用 `/deep research`。
- Phase 1 出分前预分析：默认最多 4 个 `/deep research` 任务，最多 12 个来源；不得生成录取梯度、不得展开全量院校库。
- Phase 2 出分后精排：默认最多 8 个 `/deep research` 任务，最多 25 个来源；只研究该考生分数、位次、选科、城市和偏好约束下的候选池。
- Phase 1 和 Phase 2 默认都使用上述默认版研究预算，不主动进入全量审计。
- 最终 9 志愿复核是独立加强模式：只有考生或操作者在 Phase 2 报告后明确给出最多 9 个具体志愿项时，才对这 9 项逐项做更细核验。
- 默认不得启动数十或上百个子 agent；如工具允许控制并行度，单轮并行 research / 子 agent 不超过 6 个。
- 默认不得把普通陈述拆成 100+ claim 做逐条三票校验。三票校验只用于高风险事实：省考试院规则、招生计划、院校章程、专业组/专业代码、选科要求、体检/单科/语种/校区/学费等会直接影响填报的事实。
- Evidence Pack 必须压缩为结论级摘要；不要把完整网页、完整搜索日志、完整 agent 对话或大段原始 transcript 带入最终合成。

如果预计会超过上述任一上限，必须先停下来向操作者报告：

- 当前已完成什么；
- 还缺哪些事实；
- 为什么需要扩大研究；
- 预计新增多少 `/deep research` 任务、来源或子 agent。

只有操作者明确同意“扩大研究范围”后，才可以继续。否则按当前证据生成阶段性报告，并把未核验部分写入“待确认 / 出分后复核 / 人工复核清单”。

Phase 2 推荐顺序：

1. 先核验省份规则、分数位次和一分一段。
2. 再形成一个有限候选池，候选院校/专业组默认不超过 20 个。
3. 只对候选池中的重点项做章程、专业限制、计划人数和风险复核。
4. 输出 `冲 / 稳 / 保` 时，每档优先给少量高质量候选，不追求穷尽所有可能院校。

最终 9 志愿复核规则：

- 触发条件：Phase 2 报告交付后，考生或操作者明确提供最多 9 个拟填报志愿项；每项至少包含院校、专业组或专业方向、批次，能提供代码时必须使用代码。
- 默认上限：最多 9 个志愿项；最多 9 个 `/deep research` 任务；最多 30 个来源；单轮并行 research / 子 agent 不超过 6 个。
- 核验重点：院校专业组代码、专业代码、当年招生计划人数、选科要求、学费、校区、中外合作、招生章程录取规则、体检/单科/语种限制、转专业或专业分流、名称相近专业风险。
- 输出形式：只输出这 9 项的逐项复核表、风险等级、需要考生在志愿系统或院校官网再次确认的事项、是否建议保留/调整/替换；仍不得写成录取承诺。
- 不把最终 9 志愿复核倒推扩展为全量院校审计；如某项资料无法核验，标为“待人工确认”，不要继续无限扩张检索。

## 证据包复用（同省同方向跨考生复用）

同一省份、同一大方向（如“湖北 · 医学”）的省份规则、选科要求、体检限制、专业培养路径、行业薪资区间、院校层级等事实，对所有同类考生通用，不应每个考生重新研究。

- 研究前先检查资料根目录下的 `evidence_packs/<省份>-<方向>/`（如 `evidence_packs/湖北-医学/`）是否已有可复用的证据包。
- 已有且仍在时效内：直接复用其中的通用结论，本考生只补充个性化研究（兴趣方向细分、城市、预算、路径倾向等），显著降低额度占用。
- 没有或已过时：本次研究完成后，把“同省同方向通用、且不含考生个人信息”的结论级证据沉淀回该目录，供后续同类考生复用。
- 证据包必须标注采集日期与适用年份；跨年或遇到政策更新时，对受影响条目重新核验，不得直接沿用旧政策当作当年结论。
- 证据包是内部材料，按隐私要求只保留脱敏的来源与结论；不写入对外交付报告，对外只保留考生可读的来源说明。

## 输入

默认优先读取 `templates/tencent-survey-created-links.md` 中记录的腾讯问卷 ID，并调用 `tencent-survey.list_answers` 调阅 Phase 1 / Phase 2 已回收问卷。只有腾讯问卷不可用、操作者明确提供本地文件，或需要离线复核时，才接收腾讯问卷导出的 Excel / CSV，或已经按 `templates/tencent-export-mapping.md` 整理后的标准 intake。`templates/student-questionnaire.md` 只作为内部 fallback 或手工整理资料时使用，不再优先直接发给考生填写。

资料收集模板：

- Phase 1 对外收集：`templates/tencent-questionnaire-phase1.md`
- Phase 2 对外补充：`templates/tencent-questionnaire-phase2.md`
- 腾讯问卷导出映射：`templates/tencent-export-mapping.md`
- Phase 1 发送话术：`templates/send-to-student-phase1.md`
- Phase 2 发送话术：`templates/send-to-student-phase2.md`
- 已创建问卷链接：`templates/tencent-survey-created-links.md`
- 内部 fallback：`templates/student-questionnaire.md`

收到资料后先判断阶段：

- Phase 1 出分前预分析：考生姓名、省份、科类或选科、兴趣方向、城市偏好、专业偏好、家庭约束、是否接受民办或中外合作、分数不理想时的取舍优先级和不能接受的底线。报考年份默认当前高考届次，不要向考生收集。
- Phase 2 出分后精排：在 Phase 1 信息基础上，用考生姓名匹配资料，并补充分数、位次、一分一段和目标批次。考生可选填已有招生计划截图或关注来源；当年招生计划主要由 skill 通过 /deep research 查询和核验，不要求考生先提供。Phase 2 问卷只收集客观数据（分数、位次、一分一段、目标批次、招生计划线索）；偏好变化、取舍优先级、家长与考生分歧等主观信息已前移到 Phase 1 出分前情景化收集，不在 Phase 2 重复询问，合并 intake 时这些字段取自 Phase 1。

不要因为 Phase 1 缺少分数、位次或一分一段而停下来；这些信息只在 Phase 2 才是 blocker。

## 腾讯问卷回收入口

调用本 skill 且操作者未指定具体考生时，先自主执行问卷回收检查，不要要求操作者手工导出问卷。

工具调用顺序：

- 任何本机 Codex 会话都可以调用操作者已安装的 `tencent-survey` skill 执行腾讯问卷所需操作，包括获取问卷详情、读取回答列表、创建问卷、更新题目和更新逻辑。
- 调用本 skill 的 agent 不得因为当前可见工具列表里没有直接暴露 `tencent-survey.list_answers`，就判定“无法操作腾讯问卷”或“需要安装连接器”。
- 优先使用当前会话可见的原生 MCP 工具 `tencent-survey.list_answers`。
- 如果原生工具不可见，不要去查找或安装“腾讯问卷连接器”；腾讯问卷能力来自本机已安装的 `tencent-survey` skill 和 `mcporter`。
- 原生工具不可见时，先执行 `mcporter list tencent-survey` 确认可用工具，再用 `mcporter call tencent-survey.list_answers --args '{"survey_id":12345678,"per_page":100,"last_answer_id":0}'` 这类命令调用；实际 `survey_id` 必须来自 `templates/tencent-survey-created-links.md`，不要使用示例 ID。
- 如果普通沙箱里出现 `fetch failed`、`ENOTFOUND wj.qq.com`、网络解析失败等错误，不要直接判定无法拉取；按当前运行环境的权限机制重试联网命令。
- 只有 `mcporter` 不存在、`mcporter list tencent-survey` 仍无 `list_answers`，或工具返回明确的鉴权失败、问卷不存在、权限不足时，才把它作为 blocker 告知操作者。

1. 读取 `templates/tencent-survey-created-links.md` 中的 Phase 1 / Phase 2 问卷 ID。
2. 使用 `tencent-survey.list_answers` 分别拉取两份问卷全部回答；`per_page=100`，按 `last_answer_id` 翻页，直到本次返回数量小于 `per_page`。
3. 从每条回答的题目标题 `考生姓名` 提取姓名；同时在内部记录阶段、提交时间、`answer_id`、是否同时存在 Phase 1 / Phase 2、关键缺口。
4. 先只向操作者列出已提交考生清单，例如：

| 考生姓名 | 已提交阶段 | 最近提交时间 | 状态 |
| --- | --- | --- | --- |
| 张三 | Phase 1 + Phase 2 | 2026-06-25 14:20 | 可进入 Phase 2 精排 |
| 李四 | Phase 1 | 2026-06-10 09:15 | 可生成 Phase 1 方向分析 |

5. 列表后只问一次：“你要分析哪位考生？”操作者给出姓名后，用同名 Phase 1 / Phase 2 回答合并成标准 intake，再继续执行分析。

如果操作者调用 skill 时已经给出考生姓名，直接按该姓名检索已回收问卷；匹配成功后先简要确认命中的阶段和提交时间，再继续分析，不要重复列全量清单。

姓名匹配规则：

- 优先精确匹配 `考生姓名`。
- 同名多份时，列出同名候选的阶段、提交时间和 `answer_id`，让操作者选择一次。
- Phase 2 已提交但找不到 Phase 1 时，可以进入资料整理，但必须标注“缺 Phase 1 偏好资料”；除非 Phase 2 信息已经足以分析，否则先输出一次性补充清单。
- 没有任何回收记录时，说明当前问卷暂无提交，并给出 `templates/tencent-survey-created-links.md` 里的发送链接。

展示规则：

- 不要默认打印完整原始问卷回答；选定考生后，只输出整理后的关键信息摘要和缺口。
- 不要向操作者展示腾讯问卷平台元数据，例如微信昵称、头像、OpenID、IP、UA、设备、城市定位等；仅在排错时可内部参考。
- `answer_id` 只用于同名候选区分和内部追溯，不写入对外交付报告。

## 执行默认值

默认直接推进，不要在中间反复请求确认。只有出现 blocker 时才停下来问一次；非关键缺失信息写入“不确定点/待补充资料”，继续生成当前阶段报告。

不要在 Research Plan、Evidence Pack、Report Draft、QA 之间等待操作者确认。除非操作者明确要求先暂停，否则按阶段一路完成到可交付草稿。

## 启动前检查

开始前必须检查 `templates/tencent-questionnaire-phase1.md`、`templates/tencent-questionnaire-phase2.md`、`templates/tencent-export-mapping.md`、`templates/send-to-student-phase1.md`、`templates/send-to-student-phase2.md`、`templates/tencent-survey-created-links.md`、`templates/student-questionnaire.md`、`templates/deep-research-prompts.md`、`templates/report-template.md` 和 `templates/qa-checklist.md` 是否存在。模板缺失时，不得静默当作完整 skill 继续执行；只能基于本文件已有 inline minimum rules 输出 package 缺口清单，或生成最低 intake/research/report/QA outline，并明确说明最终咨询交付需要先补齐缺失模板。

inline minimum checklist：

- minimum Phase 1 intake fields：考生姓名、省份、科类或选科、兴趣方向、城市偏好、专业偏好、民办/中外合作接受度、分数不理想时的取舍优先级和底线。
- minimum Phase 2 intake fields：考生姓名、省份、年份、科类或选科、分数、位次、一分一段、目标批次。招生计划由 /deep research 核验，考生提供的招生计划截图或关注来源只作为线索。
- minimum /deep research areas：省份规则、分数定位、招生计划、院校专业、行业薪资、风险专项。
- minimum report sections：使用边界与免责声明、阶段说明、规则核验、专业/城市/路径分析、候选池、风险清单、证据来源。
- minimum QA checks：来源、仅供参考、无录取承诺、最终责任自负、隐私检查。

## 执行流程

1. Survey Intake：优先调用腾讯问卷回收入口列出考生清单；操作者指定姓名后，按 `templates/tencent-export-mapping.md` 把该考生 Phase 1 / Phase 2 回答合并为标准 intake，并判断当前阶段。只有在线问卷不可用时，才读取导出的 Excel / CSV、映射后的标准 intake 或内部 fallback 资料。
2. Completeness Check：只对当前阶段 blocker 停止；其他缺失信息标注为不确定点。
3. Research Plan：按 `templates/deep-research-prompts.md` 生成当前阶段 /deep research 任务，并严格执行“研究预算和节流规则”；超预算前必须先停下来问操作者。
4. Evidence Pack：整理来源、日期、适用范围、冲突信息和待确认事项。
5. Candidate Pool：Phase 1 形成专业/城市/院校关注池；Phase 2 形成 `冲 / 稳 / 保` 候选院校与专业方向。
6. Deep Planning Analysis：分析城市、专业路径、行业薪资、读研、考公、出国、预算和约束。
7. Report Draft：按 `templates/report-template.md` 写当前阶段报告。
8. Final 9 Review：仅当 Phase 2 报告后收到考生或操作者提供的最多 9 个拟填报志愿项时执行加强核验；否则跳过。
9. QA：按 `templates/qa-checklist.md` 检查后才能交付；QA 结果只作内部检查，不写入最终 Markdown/PDF 报告。

## 停止条件

当前阶段 blocker 缺失时，先输出一次性补问信息，不生成当前阶段最终建议。

Phase 1 blocker：考生姓名、省份、科类或选科、兴趣方向、城市偏好、专业偏好全部缺到无法判断。

Phase 2 blocker：分数、位次、一分一段或目标批次缺失；当年招生计划不是考生问卷 blocker，但如果 /deep research 无法核验当年招生计划，则不能生成最终精排建议。

当年省份规则、招生计划或院校章程无法核验时，只输出资料缺口清单，不生成最终建议。

来源冲突时，不得自行合并成确定结论；即使其中一个来源优先级更高，也必须显式记录冲突、说明各来源口径，并将相关结论降级为待人工确认，直到官方后续文件、院校正式答复或志愿填报系统信息消除冲突。

## 报告语言要求

使用“建议”“风险”“待确认”“仅供参考”。禁止使用“必上”“稳录”“保录”“保证录取”“绝对推荐”等承诺词。

Phase 1 不输出录取概率、同位分结论或 `冲 / 稳 / 保` 录取梯度；只输出方向分析、候选关注池、待出分后复核清单。

Phase 2 的每个 `冲 / 稳 / 保` 项都必须包含推荐理由、关键证据、主要风险、复核动作和证据来源。

## 隐私要求

除考生姓名用于资料对应外，不要要求身份证号、准考证号、手机号、详细住址等非必要隐私。样例和公开文档只能使用匿名数据。不要把内部 prompt、/deep research 任务、evidence pack、本地文件路径或未脱敏资料暴露给考生、家长或老师。

腾讯问卷回收数据中的微信昵称、头像、OpenID、IP、UA、设备、定位城市、提交环境等平台元数据，不得进入标准 intake、报告、样例、发送话术或对外材料。只有提交时间、阶段和 `answer_id` 可用于内部排查、去重和同名区分。
