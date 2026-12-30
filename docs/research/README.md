# From network source to model release / 从网络源码到训练公开

2026-12-30 · [NCRL 1.0 — Draft 5](../../LICENSE) · [Design history / 演进记录](../../HISTORY.md)

**What if a team trains privately and never releases anything?** AGPLv3’s network provision does not reach that situation by itself. NCRL attaches publication duties to permission to copy, adapt or extract protected training inputs. Enforcement depends on whether that step requires permission, whether the condition holds, who made a promise and what relief a court can grant.

**核心问题：团队只在内网训练，从未对外发布，凭什么要求公开模型？**
AGPLv3 的网络条款不足以覆盖这种情形。NCRL 把公开义务放在为训练而复制、改编、提取受保护材料的授权中。能否执行，取决于这一步是否需要授权、条件是否有效、谁作出了承诺，以及法院可以给予什么救济。

## Research trail / 调研路径

We first compared grants, triggers and downstream rights in the two licenses below. We then followed the chain from corpus construction through training and deployment to remedies, checking treaties, legislation and decisions for both support and limits. The linked notes distinguish binding texts, case-specific holdings, advisory materials and policy choices.

先比对下面两份许可的授权、触发条件和下游权利，再沿着「建库 → 训练 → 部署 → 主张救济」查条约、成文法和裁判。对有争议的环节，分别找支持和限制主张的材料。下表链接到逐条证据；条文、裁判、非约束性意见和草案的政策选择分开处理。

| Record / 研究记录 | Question / 核查的问题 | Drafting consequence / 对草案的影响 |
| --- | --- | --- |
| [Conditional Schedules / 条件性附约](additional-terms.md) | Does an output promise follow automatically from tool use?<br>使用工具就自动承担产物公开承诺吗？ | §§0, 7–10: Distinguish the election, license conditions and affirmative contract assent.<br>区分权利人选用、许可条件和合同明示同意。 |
| [Safe harbors / 安全港](safe-harbors.md) | Is ordinary use a breach? When do the two 30-day periods start?<br>正常使用是否违约？两个 30 日分别何时起算？ | §§8, 18, 21: Protect users from the outset. Distinguish individual restoration from group eligibility.<br>用户自始受保护，个体恢复授权与集团恢复资格分开判断。 |
| [Platform defaults / 平台默认授权](platforms.md) | Can an account setting stand in for a rights holder’s decision?<br>账户开关能代替权利人的决定吗？ | §§10, 18(b)(3), 21: Separate group eligibility, opt-in and external contracts.<br>分开判断集团资格、主动同意和外部合同。 |
| [Treaties / 国际条约](international.md) | Which works or compilations qualify, and who faces a cross-border claim?<br>作品、事实、汇编如何区分？跨境向谁追责？ | §§0, 2, 17: Limit the grant to actual rights and preserve local law.<br>限定权利范围，保留当地法。 |
| [United States / 美国](us.md) | Why did two training cases differ, and when is a condition only a promise?<br>两起训练复制案件为何结论相反？许可条件何时只是合同义务？ | §§2, 9, 19: Separate copying, weights and assent.<br>区分复制、权重与签约。 |
| [Mainland China / 中国大陆](china.md) | What remains unsettled, and how should terms be presented and proved?<br>哪些问题最高法尚未定论？交付前怎样提示、说明和留证？ | §§15–19: Preserve mandatory protections and obtain express acceptance for directed delivery.<br>保留强制保护，定向交付前明确接受。 |
| [European Union / 欧盟](eu.md) | How can mining rights be reserved, and what does a training summary prove?<br>挖掘权如何保留？训练摘要能证明什么？ | §§2, 4, 12, 20: Signal reservations and check privacy and release rights.<br>机读保留、隐私与可公开性审查。 |

## Deriving the license from AGPLv3 / 逐条派生 AGPLv3

Reading the [19 November 2007 AGPLv3 text][agpl], we separated who receives source from what triggers the duty. Sections 0 and 2 do not automatically cover ordinary output. Section 13 concerns remote users of a modified version. A local training run may have no such users. Even when it does, the program’s corresponding source need not include the trained model.

核对 [AGPLv3 正文，2007-11-19][agpl] 时，将「必须交给谁」与「什么时候触发」分开。第 0、2 条不把一般输出当然纳入许可；第 13 条针对修改版的远程交互用户。只在本地训练、从未分发程序的团队，未必有任何这类用户。即使存在这类用户，对应源码也未必包括训练所得模型。

**Why not append a rider?** Sections 7 and 10 allow recipients to remove unauthorized further restrictions and forbid imposing them. Group exclusion and private model publication are outside the permitted list. NCRL restates the rules under matching section numbers using new wording, without revising an original license document or reusing its preamble or instructions. Distinguish the AGPLv3 document notice from the [FSF FAQ on drafting a different license from GPL terms][faq]. The latter addresses the GPL, not blanket permission to edit the AGPL document.

**为何不用补丁？** 原版第 7 条容许移除未经允许的进一步限制，第 10 条禁止再加此类限制。排除整个集团和要求私人模型公开不在允许的附加条件清单内。NCRL 按原编号重写规则，不改写署名为原版的许可证文件，也不沿用原序言或使用说明。AGPLv3 的文档复制声明与 [FSF 关于另拟 GPL 派生许可的 FAQ][faq] 应分别阅读；后者讨论 GPL，不能当作可任意改动 AGPL 文档的授权。

| Sections / 条号 | Retained mechanism / 保留的机制 | NCRL change / NCRL 的改动 |
| --- | --- | --- |
| 0–2 | Corresponding source, private use, contractors / 对应源码、私用、委托处理 | Add data, models, eligibility and training conditions / 加入数据、模型、身份与训练条件 |
| 3–6 | Technical measures, notices, whole-work reciprocity, source delivery, installation / 技术措施、声明、整体同许可、源码交付、安装信息 | Add machine-readable reservations; physical delivery cannot replace publication / 增加机器可读保留；实物交付不能替代模型公开 |
| 7–10 | Additional terms, cure, acceptance, direct downstream grants / 附加条款、终止补救、接受、下游直接授权 | Preserve elected Schedules and §§18–21; distinguish assent from eligibility / 保留已选附约和第 18–21 条；区分同意与资格 |
| 11–12 | Patent grant and conflicting obligations / 专利授权及冲突义务 | Limit grants to eligible recipients; require clearance before training / 仅向有资格者授权；无法公开不得依此开训 |
| 13–14 | Network interaction and versioning / 网络交互、版本选择 | Link served models to releases; omit special GPLv3 combination permission and fix the version / 服务模型时加公开链接；删除 GPLv3 特别组合许可，锁定版本 |
| 15–17 | Warranty, liability and local effect / 担保、责任、属地适用 | Address mandatory rules and partial invalidity / 明确强制法与条款部分失效的处理 |

## What carries over from No Capture? / 从 No Capture 提取什么？

We compared [the earlier §2(a)][old] and [MITNC-1.1 §§1–2][nc] in the same upstream snapshot. The earlier test identified a party by name. Version 1.1 combines public third-party training inputs for general-purpose or foundation models with asymmetric research limits or selective access to frontier capabilities, subject to safe harbors. It also addresses agents, independent users, directed supply, reservations and 30 days of cure. Its §1 governs redistribution of certain artifacts without imposing universal publication for private training.

比对同一上游快照中的[旧版 §2(a)][old]与 [MITNC-1.1 §§1–2][nc]。旧版按身份列举，1.1 要求控制集团使用公开的第三方作品训练通用或基础模型，另有不对等研究限制或向少数人特供前沿能力，且不落在安全港内。1.1 也处理受托人、独立用户、禁止转供、权利保留和连续 30 天整改。其第 1 条使再分发的特定成果沿用条款，但没有要求所有私人训练都公开模型。

NCRL §18 uses conduct, extending selective access to general-purpose models or capability tiers without requiring a frontier ranking. Failure to meet NCRL publication duties is an independent ground. Exclusion follows control across the whole group, not departments. Independent providers are affected for delegated acts only; ordinary customers and passive investors are not controlled entities on that basis alone. Closed weights alone do not establish §18(b)(1). Check unequal treatment or an actual duty due under §18(b)(2).

NCRL 第 18 条采用行为测试，将特供判断扩展到通用模型或能力档位，不要求证明“前沿”排名；另设未履行本许可公开义务这一独立事由。整个集团同步排除，不按部门划分。独立服务商仅就代办行为受限，不能把普通客户或被动投资者当作受控实体。未公开权重本身并不足以证明第 18(b)(1) 条；须核查差别待遇或第 18(b)(2) 条下实际到期的义务。

Draft 2 adds a third, independent ground in §18(b)(3): claiming or enabling training reuse by default. This tests an operative policy, not the contents of any one training run. [Compare the platform terms and actual controls](platforms.md) before assessing a claim of independent permission.

草案 2 在第 18(b)(3) 条增加第三项独立事由：默认主张或启用训练再利用。此项审查生效中的政策，不要求先查出某轮训练的具体内容。对于另获授权的主张，先[比对平台条款与实际开关](platforms.md)。

Draft 3 adopts the independent-user principle of MITNC-1.1 §2(d) across platforms. Users do not have to police the service. Unlike MITNC’s limited session-processing provision, NCRL gives no ordinary service grant to an excluded provider. [The two 30-day provisions](safe-harbors.md) concern restoration, not user permission.

草案 3 将 MITNC-1.1 第 2(d) 条的独立用户保护扩展到各类平台。用户无须监督服务商。与 MITNC 允许有限会话处理的规定不同，NCRL 不授予被排除平台正常服务权限。[两个 30 日条款](safe-harbors.md)处理的是恢复资格和授权，不是用户使用许可。

Draft 4 extends immediate group exclusion to every NCRL breach by a platform operator, its acting processor or an affiliate of either. Section 8 cannot restore their rights provisionally. The [verification period](safe-harbors.md) begins only after complete, publicly verifiable correction.

草案 4 将集团即时排除扩展到平台运营者、代其行事的处理方或任一方关联实体的所有 NCRL 违约。不得依第 8 条暂时恢复其权利。只有全面整改且可公开核验后，[核验期](safe-harbors.md)才开始。

## Why make the output rule optional? / 为什么产物规则要单独选用？

The [GCC Runtime Library exception 3.1](https://spdx.org/licenses/GCC-exception-3.1.html) illustrates a narrow permission for combinations involving runtime material. That addresses rights in incorporated code. A demand for independent source, including an internal build with no tool code, needs a distinct basis. Draft 5 lets holders document the permissions and the separate promises in one fixed Schedule. Compare [the examples](../schedule-examples.md) with [the enforceability analysis](additional-terms.md).

[GCC 运行库例外 3.1](https://spdx.org/licenses/GCC-exception-3.1.html)展示了对包含运行库材料的组合授予有限许可的做法。它处理的是嵌入代码的权利。要求公开独立源码，包括完全不含工具代码的内部构建，则需另有依据。草案 5 允许权利人在固定附约内分别列出许可和独立承诺。参见[示例](../schedule-examples.md)和[可执行性分析](additional-terms.md)。

## Editable versus open / 可修改与开放的区别

The [Open Source AI Definition 1.0][ai] separates parameters, code and data information. Section 20 uses those categories and additionally requires legally redistributable training data. Keeping the same license preserves the exclusions but prevents universal use. Neither the [Open Source Definition][osd] nor the Open Source AI Definition is claimed.

[OSI 开源 AI 定义 1.0][ai]把参数、代码和数据信息分开。第 20 条据此设计可核验的交付清单，另要求提供可合法再分发的训练数据。选择同一许可延续排除规则，代价是不能承诺任何人都能自由使用，因而不能声称符合 [OSI 开源定义][osd]或开源 AI 定义。

**Still case-specific:** protection, the version actually used, local exceptions, the link to exclusive rights and availability of specific performance. Assent records and [delivery evidence](../implementation.md) can support facts but cannot predetermine a judgment.

**仍需个案确认：** 材料是否受保护、实际用了哪个版本、当地是否允许该使用、限制与专有权联系是否充分、是否能判令履行。下游接受记录和[交付证据](../implementation.md)可补强事实，不能提前决定裁判结果。

[agpl]: https://spdx.org/licenses/AGPL-3.0-only.html
[faq]: https://www.gnu.org/licenses/gpl-faq.html#ModifyGPL
[old]: https://raw.githubusercontent.com/the-shop/mitnc/8dea197056e82416279401cd7223d6ff8ad0f198/versions/MITNC-1.0/LICENSE
[nc]: https://raw.githubusercontent.com/the-shop/mitnc/8dea197056e82416279401cd7223d6ff8ad0f198/LICENSE
[ai]: https://opensource.org/ai/open-source-ai-definition
[osd]: https://opensource.org/osd
