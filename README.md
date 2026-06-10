# Gaokao Volunteer Advisor Skill

一个用于中国高考志愿咨询场景的本地 Agent skill。它把考生资料收集、两阶段分析、资料核验、报告生成和交付前 QA 固化成可复用流程。

本项目只提供工作流、模板和报告结构，不提供录取承诺，也不替代考生及监护人的最终志愿填报决策。

## 适用场景

- Phase 1：出分前，基于兴趣方向、城市偏好、专业偏好、家庭约束和风险底线生成方向分析。
- Phase 2：出分后，结合分数、位次、一分一段、目标批次和当年招生信息生成更细的志愿建议。
- Final 9 Review：在 Phase 2 之后，对考生最终提出的最多 9 个志愿项做逐项复核。

## 核心特点

- 默认使用有限检索和官方来源核验，避免把单个考生分析扩展成高 token 消耗的全量审计。
- 支持同省同方向 `evidence_packs/` 复用，减少重复收集通用政策和专业资料。
- 支持腾讯问卷资料回收流程，也保留 Excel / CSV / Markdown fallback。
- 报告默认带“仅供参考、不作录取承诺、最终自主决定”的责任边界。
- 样例使用匿名数据，公开仓库不应包含真实考生资料、问卷凭证或业务链接。

## 安装

把本仓库克隆到支持本地 skill 的 Agent 目录中，例如：

```bash
git clone https://github.com/<owner>/gaokao-volunteer-advisor-skill.git ~/.codex/skills/gaokao-volunteer-advisor
```

Claude Desktop 或其他兼容 Agent 可按其 skill 目录规范安装，只要仓库根目录中的 `SKILL.md` 能被识别即可。

## 腾讯问卷配置

本仓库不包含任何腾讯问卷凭证或真实问卷链接。使用前需要：

1. 安装并配置你自己的 `tencent-survey` skill 或等价问卷读取工具。
2. 按 `templates/tencent-questionnaire-phase1.md` 和 `templates/tencent-questionnaire-phase2.md` 创建问卷。
3. 复制 `templates/tencent-survey-created-links.md`，把其中的 `<PHASE1_SURVEY_ID>`、`<PHASE1_HASH>`、`<PHASE2_SURVEY_ID>`、`<PHASE2_HASH>` 替换为你自己的问卷信息。

不要把真实问卷 ID、投放链接、API Key、Token 或学生资料提交到公开仓库。

## 目录

- `SKILL.md`：Agent 执行入口和完整工作流规则。
- `templates/`：问卷、发送话术、研究任务、报告模板和 QA 清单。
- `docs/`：方法论、免责声明和数据源优先级。
- `examples/`：匿名样例，供测试和演示使用。

## 责任边界

所有输出仅供信息整理和志愿决策参考，不构成录取承诺、填报代理意见、法律意见或结果保证。最终志愿填报由考生及监护人自行核验、自主决定、自行承担结果。

## 隐私

真实考生资料建议放在 Git 忽略的 `private/`、`student_submissions/`、`evidence_packs/` 或 `reports/` 目录中。不要收集或保存身份证号、准考证号、手机号、详细住址等非必要隐私信息。
