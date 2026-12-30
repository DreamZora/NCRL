# Delivery and evidence / 交付与取证

[NCRL 1.0 — Draft 5](../LICENSE) · [中文参考译本](../LICENSE.zh-CN.md) · [Research / 研究依据](research/README.md)

**Ordinary users do not need to perform the checks below.** Under §21(d), using any host, collaboration tool or assistant for your own work does not make you responsible for the platform’s actions. These checks are for providers, trainers, distributors and rights holders acting in those roles.

**普通用户无须执行以下核查。** 按第 21(d) 条，为自身工作使用任何托管平台、协作工具或助手，不会让您为平台行为负责。以下核查适用于提供服务、开展训练、向他人分发或主张权利的主体。

**Use two delivery paths.** For a corpus you control, obtain documented assent before sending it directly for training (§19(b)). For a model package owed to the public, allow free downloads without sign-in, approval or additional terms (§20(c)). Never put the public release behind the first path.

**分开两条交付路径。** 定向交付受控训练语料前，先取得可留存的明确同意（第 19(b) 条）。应向公众公开的模型包须免费、免登录、免审批且不附加条款（第 20(c) 条）。不能用第一条路径拦住公开下载。

## Optional project terms / 项目可选附约

**Default:** use the [Draft 5 license](../LICENSE) alone. No Schedule is active. Ordinary output follows §0. Choosing the [election form](../schedules/election.md) does not change the SPDX reference: use `LicenseRef-NCRL-1.0-draft.5` and identify the elected Schedule separately.

**默认路径：** 仅采用[第 5 号草案](../LICENSE)，不启用附约。普通输出适用第 0 条。使用[选用声明表](../schedules/election.md)不改变 SPDX 引用；仍用 `LicenseRef-NCRL-1.0-draft.5`，另列附约名称和版本。

1. **Define the change.** Choose an exception, an additional duty or both. Record the exact grant, the holder’s authority, who and what is affected, the objective trigger, when it ends and what survives. Do not amend the base text or weaken §§18–21. See the [three examples](schedule-examples.md).

   **确定变化。** 选择豁免、附加义务或两者并用。明确具体授权、权利人的权限、涉及的主体和对象、客观触发条件、结束时点和存续内容。不要改写许可正文或削弱第 18–21 条。参见[三类示例](schedule-examples.md)。

2. **Publish Part A.** For the [output option](../schedules/output-disclosure.md), name the tool, exact release, paths and output classes. Elect **ODS-1.0 A–F together**. Supply the completed notice, full Schedule and license before use, including in source, binary and contractor deliveries. Keep them together downstream. Do not silently change a URL’s contents. A different version requires a new election and, for changed promises, fresh assent (§14).

   **公开 A 部分。** 选用[产物附约](../schedules/output-disclosure.md)时，列明工具、确切版本、路径与产物类别，**完整选用 ODS-1.0 A–F 项**。使用前提供填妥的声明、附约全文及许可证，覆盖源码、二进制包和委托交付，并由下游一并保留。不能悄悄替换链接内容。变更版本须重新选用；承诺有变的还须重新取得同意（第 14 条）。

3. **Obtain Part B where needed.** Before enabling a tool for ODS-covered acts, show all texts and explain the consequences, especially disclosure of internal work unrelated to the breach and new obligations after automatic termination. Obtain separate authorized signatures or express, unselected-by-default assent. Keep authority, parties, versions, exact screens, questions, replies and time-stamped evidence privately. A CI token, a download, §19(b) acceptance and §21(c) opt-in are not substitutes. Without agreement, do not rely on the conditional permissions in ODS A or presume an independent-output promise.

   **需要订约时取得 B 部分。** 开放适用 ODS 的工具操作前，展示全部文本并说明后果，尤其是与具体违规无关的内部成果也须公开、自动终止后仍会新增义务。取得有权代表另行签署或默认未选中的主动确认。非公开保存权限、双方身份、版本、实际展示页面、问答与带时间的凭据。CI 令牌、下载、第 19(b) 条的接受和第 21(c) 条的主动同意都不能替代。未订约的，不得依赖 ODS A 项的附条件权限，也不能推定存在公开独立产物的承诺。

4. **Map each output.** Record the entity, tool version, job or order, generation timestamp and zone, output, complete §1 source and release location. Secure contractor delivery rights in advance. Match each generation against the actual violation period, not a discovery or notice date. Stop unauthorized runs immediately; even a later unauthorized run triggers the agreed duty. Do not run the tool again under the narrow §8 permission.

   **逐项对应产物。** 记录实体、工具版本、任务或委托单、生成时间及时区、产物、完整的第 1 条对应源材料及公开地址。事先落实承包方交付权限。按实际违规期间逐项匹配，不按发现或通知日期。立即停止未经授权的任务；失权后违规生成仍触发约定义务。不得借第 8 条有限许可再次运行工具。

5. **Release and verify.** ODS D requires immediate, free public access, not a 30-day publication window. Check the download as an anonymous recipient and verify the sources against the exact build. Publish what is lawful now, identify gaps without revealing secrets and seek clearance (§12). Keep releases available after recovery. Before adoption, have counsel review [authority, proportionality, privacy, survival and remedies](research/additional-terms.md).

   **公开并核验。** ODS D 项要求立即免费公开，不设 30 日发布期。以匿名接收方身份检查下载，按实际构建核对源材料。立即公开合法部分，在不泄密的前提下说明缺口并寻求授权（第 12 条）。恢复后继续提供下载。采用前请律师核验[权限、比例性、隐私、存续和救济](research/additional-terms.md)。

## 1. Clear the inputs / 核实输入材料的权利

Keep a record for each release. A project name or root license alone does not establish the rights in contributions, issues, pull requests, scraped records or bundled dependencies. Resolve missing permissions before including the affected material.

每次发布都保留以下记录。项目名或根目录许可证不能证明贡献、议题、合并请求、抓取记录及随附依赖的权属。先补足授权，再纳入相关材料。

| Record / 记录 | Minimum information / 必填信息 |
| --- | --- |
| Scope / 范围 | Paths, revisions, dataset splits, excluded contents / 路径、修订版本、数据分区、排除项 |
| Authority / 权限 | Rights holder, contributor grant, third-party terms, earlier releases under other licenses / 权利人、贡献授权、第三方条款、此前以其他许可发布的版本 |
| Publication / 公开 | Base and derivative rights, data restrictions, privacy review of weights and manifest, permission to publish the required package / 基座及衍生成果权限、数据限制、权重和清单的隐私审查、发布完整包的权限 |
| Delivery / 交付 | Actual provider, recipient, accepted license text, authority, time zone, addresses, declared training parties / 实际交付方、接收方、确认的许可全文、签署权限、时间及时区、地址、申报的训练参与方 |

### Provider duties at intake / 平台接收材料时的义务

For each source, identify the provider and processors, the basis for copying or extraction, the requested purpose and the retention period. Preserve supplied rights information. Separate service storage from training inputs. The provider must resolve any gap in its permission rather than requiring users to opt out or relocate.

逐项确定服务提供方和处理方、复制或提取的授权依据、用户请求的目的及保存期限。保留随附权利信息，将服务存储与训练输入隔离。提供方须自行解决权限缺口，不得要求用户通过退出训练或迁移来解决。

| Situation / 情形 | Who must act? / 谁负责？ |
| --- | --- |
| A user pastes code into an assistant with training on by default / 用户把代码粘贴给默认开启训练的助手 | No user breach or cure. The default triggers §18(b)(3) for the provider’s group, which cannot rely on NCRL even for inference.<br>用户未违约，无须补救。默认政策触发第 18(b)(3) 条，提供方集团即便仅做推理也不能依赖 NCRL。 |
| An eligible platform hosts or backs up a project / 有资格的平台托管或备份项目 | Process only as needed for the request. Delegate only to eligible processors. Delete unneeded copies; isolate any copies the law requires retaining.<br>仅为完成请求而处理，只能委托具备资格的处理方。删除不再需要的副本，隔离依法须留存的副本。 |
| The platform changes its policy after upload / 上传后平台改了政策 | Users need not monitor or migrate. The provider must stop processing it lacks permission for. A default training claim triggers exclusion; changing one account setting cannot cure it.<br>用户无须监控或迁移。提供方须停止缺乏授权的处理。主张默认训练权会触发排除，改一个账户的设置不能解除排除。 |
| A host collects public copies through an affiliate for its own model / 托管方通过关联实体收集公开副本训练自有模型 | Public access does not bypass §21(c). Verify the separate opt-in before collection. Apply §§19–20 to training.<br>公开访问不绕过第 21(c) 条。收集前核实单独主动同意。训练适用第 19–20 条。 |
| A user orders fine-tuning / 用户委托微调 | Both trainer and commissioning party must meet §§19–20. No separate platform reuse occurs if the trainer acts only on the order. Adding inputs to a shared training pool requires §21(c) as well.<br>训练方与委托方均应遵守第 19–20 条。仅按委托代训不属于平台再利用。转入共用训练池还须遵守第 21(c) 条。 |

**For rights holders evaluating a separate grant.** [GitHub’s standard terms A.14, D.3–D.5, E and J.3][github] distinguish the uploader’s own content from underlying third-party works. Opting out for future AI inputs and outputs does not switch off D.4. This matters when assessing the provider’s legal basis, not whether the user kept NCRL rights. [Platform analysis](research/platforms.md)

**权利人评估独立授权时。** [GitHub 标准条款 A.14、D.3–D.5、E、J.3][github]区分上传者自己的内容与其他人创作的底层作品。对未来 AI 输入输出选择退出不会关闭 D.4 的授权。这关系到如何判断提供方的法律依据，不决定用户能否保留 NCRL 权利。[平台研究](research/platforms.md)

## 2. Signal a reservation / 让挖掘权利保留可被识别

At public download endpoints you control, retain the written reservation and supply a machine-readable signal (§§2, 4). One option under the [TDMRep community report, §6.2][tdm] is this HTTP response header:

在您可控制的公开下载端点保留文字声明，并发送机器可读信号（第 2、4 条）。[TDMRep 社区报告第 6.2 节][tdm]给出的一种做法是在 HTTP 响应中加入：

```http
tdm-reservation: 1
```

Check the final GET and HEAD responses for raw files, archives, mirrors and CDN URLs you control. Save time-stamped headers, the corresponding license text and a sample response. A repository file cannot set a hosting platform’s HTTP headers. The signal reserves rights; it does not block downloads or override mandatory exceptions. See the [EU analysis](research/eu.md).

检查您控制的原始文件、压缩包、镜像和 CDN 最终网址的 GET 与 HEAD 响应。保存带时间的响应头、对应许可文本和响应样本。仓库中的文件无法直接设置托管平台的响应头。该信号表达权利保留，不能拦截下载或排除强制性例外。详见[欧盟研究](research/eu.md)。

## 3. Record assent for directed delivery / 定向交付时留存确认

**Two decisions, different signers.** Under §19(b), a training recipient accepts the license. Under §21(c), rights holders decide separately whether an eligible service may reuse their material for training. An intake form for the first decision cannot supply the second.

**两项决定，签署角色不同。** 第 19(b) 条是训练接收方接受许可。第 21(c) 条是权利人另行决定是否允许有资格的服务商将其材料转作训练。前一种签收表不能替代后一种决定。

Show the full license before transfer. Highlight group exclusion, publication even for internal use, platform defaults, deadlines, termination and liability terms (§§8, 12, 15–21). Allow questions and keep the actual notice and answers. Ask each commissioning entity, trainer and recipient to identify its authorized signatory. Do not assume one signature binds every affiliate. See [U.S. contract formation](research/us.md) and [mainland Chinese standard terms](research/china.md).

交付前展示许可全文，突出集团排除、内部训练也须公开、平台默认设置、期限、终止及责任条款（第 8、12、15–21 条）。提供提问渠道，保留实际展示内容和答复。委托方、训练方和接收方分别说明签署权限，不把一方签字视作全集团承诺。参见[美国的合同成立问题](research/us.md)及[中国大陆的格式条款要求](research/china.md)。

**Sample acknowledgment for counsel to adapt.** Use the actual release manifest and attach the accepted license. This is not a condition for accessing a public model package.

**供律师调整的确认书示例。** 应附实际交付清单和被接受的许可全文。此确认书不用于限制公众获取模型包。

> I am authorized to act for **[legal entity and registration jurisdiction]**. For **[materials and revisions]** supplied by **[provider]** to **[recipient]**, I accept the attached NCRL 1.0 — Draft 5 on behalf of that entity. We have reviewed the participating entities and control relationships against §18. We understand that exclusion affects all affiliates, that internal training counts, and that noncompliance can terminate permission. We undertake to satisfy §§19–21 for training under this grant, including timely public release and continued availability. We will not proceed under this grant if we cannot meet these duties.
>
> 本人获 **[实体全称及注册地]** 授权。对于 **[交付方]** 向 **[接收方]** 交付的 **[材料及版本]**，本人代表该实体接受所附 NCRL 1.0 第 5 号草案。我们已按第 18 条核对参与主体及控制关系，了解排除及于全部关联实体、内部训练也触发公开义务，且不合规可能导致授权终止。我们承诺对依本授权开展的训练履行第 19–21 条，包括及时公开并持续提供下载。若无法履行，我们不会依据本授权开展该活动。
>
> **Signatory, capacity, signature, date and time zone / 签署人、权限依据、签名、日期时间及时区：** __________

For a separate negotiated data agreement, resolve signatory authority, permitted verification, confidentiality, proportionate remedies, governing law and forum with local counsel. Only §7-authorized terms may supplement downstream grants (§10). Keep private evidence access-limited and only for a lawful, necessary period.

另签数据交付协议时，与当地律师确定代表权限、核验范围、保密、适度救济、准据法和争议解决地。仅可按第 7 条授权的范围补充下游授权（第 10 条）。内部证据应限定访问权限，只在合法且必要的期限内保存。

### Optional platform reuse / 平台再利用的单独选择

Present the following separately, **off by default**, before collecting training inputs. Refusal must leave the underlying non-training service available. An unchecked box, an incomplete scope or missing authority means no reuse under NCRL.

下列选项须在收集训练输入前**单独展示、默认关闭**。拒绝不影响原有非训练服务。未选中、范围不完整或授权权限不足，均不得依 NCRL 再利用。

> ☐ I authorize **[provider and named recipients, including affiliates]** to reuse **[identified material and revisions under my authority]** for **[training purpose, model or family]** from **[start]** to **[end]**, subject to NCRL 1.0 — Draft 5. I can withdraw at **[control]**. This does not waive publication duties.
>
> ☐ 我同意 **[提供方及列明的接收方，含关联实体]** 于 **[开始日期]** 至 **[结束日期]** 依据 NCRL 1.0 第 5 号草案，将 **[我有权许可的材料及版本]** 再用于 **[训练目的、模型或模型家族]**。我可通过 **[入口]** 撤回。此选择不免除公开义务。

Record one decision per scope and authorized party, with the terms shown, authority and timestamp. Use one language version of the same control. Obtain a new choice before expanding scope. Make withdrawal as easy as opting in, stop further reuse including retained copies, and promptly notify recipients to stop too. Retain evidence securely and provide relevant proof on reasonable request by the affected licensor.

按授权范围和有权主体分别保存决定、展示的条款、权限依据和时间。实际界面按语言展示同一个控件。扩大范围前重新确认。撤回应与同意同样便捷；撤回后停止后续再利用，包括利用留存副本，并及时通知接收方一并停止。安全保存证据，并在有关许可人提出合理请求时提供相关证明。

## 4. Test release deadlines / 验算公开时点

Suppose the first covered update is at **day 0**. These examples apply §20(b) to the same run. Each release must include the §20(a) components for that version, with free public access for at least three years and throughout any longer use, distribution or service by the publisher.

假定受许可约束的首次参数更新发生在**第 0 天**。下例对同一轮训练适用第 20(b) 条。每次均须公开该版本的第 20(a) 条全部材料，免费下载至少三年；发布方使用、分发或服务更久的，须覆盖全程。

| Event / 事件 | Deadline / 截止时间 |
| --- | --- |
| Training continues through day 65 / 持续训练至第 65 天 | Latest states on days 30 and 60 / 第 30、60 天各公开当时最新状态 |
| Final update on day 65, no further use / 第 65 天最后更新后未再使用 | Final state by day 95 / 最迟第 95 天公开末态 |
| Instead, internal production starts on day 70 / 若第 70 天起内部投产 | Before that deployment, not day 95 / 必须在此次投产前公开，不能等到第 95 天 |
| A separate conversion on day 72, no earlier trigger / 第 72 天另做转换，未提前触发 | Converted version by day 102 / 最迟第 102 天公开转换版 |

## 5. Investigate before alleging a breach / 提出主张前怎样取证

1. **Control.** Record ownership, board rights, agreements, beneficial control, the triggering date and later changes. Distinguish an affiliate from an unrelated provider working on one account.

   **控制关系。** 记录股权、董事任命权、协议、实际受益控制、触发日期和后续变化。区分关联实体与只服务一个项目的独立供应商。

2. **Conduct.** For §18(b)(1), establish the public training inputs and compare the same capabilities, dates and lawful research tasks across public and privileged versions using lawfully obtained evidence. Check each §18(c) exception. A single refused prompt proves neither asymmetry nor training.

   **行为。** 对第 18(b)(1) 条，先证实公开作品的训练用途，再用合法取得的证据，在相同日期、能力和合法研究任务下对比公众与优待版本，逐项排查第 18(c) 条例外。一次拒答既不能证明差别待遇，也不能证明训练。

3. **Missing release.** For §18(b)(2), connect the exact input revision to the run and its deadline. Preserve the model card, API version, publication listing and dated evidence of missing weights, scripts or links. Distinguish access from actual training. Ask for specific evidence and correction rather than presuming liability.

   **缺失公开。** 对第 18(b)(2) 条，将具体输入版本、训练任务和期限对应起来。保存模型卡、API 版本、公开清单以及缺失权重、脚本或链接的带日期证据。访问与实际训练分开证明；明确要求补证和补正，不预断责任。

4. **Platform defaults.** For §18(b)(3), capture the effective terms, plan, region, date, initial settings and opt-out path. Preserve evidence of handling for existing accounts and earlier inputs when assessing correction. A policy may establish exclusion without proving a specific act of copying or training.

   **平台默认安排。** 对第 18(b)(3) 条，记录实际生效条款、套餐、地区、日期、初始设置及退出路径。核查整改时保存既有账户与历史输入的处理证据。政策可以证明排除事由，却不能单独证明某次复制或训练。

5. **Other platform breaches.** Under §18(b)(4), record the specific breached condition, the operator, processor and affiliates involved, the instant exclusion took effect and when ordinary use stopped. A delayed notice does not defer exclusion.

   **平台其他违约。** 依据第 18(b)(4) 条，记录违反的具体条件、涉及的运营方、处理方及关联实体、排除生效时刻与实际停用时间。通知迟延不推迟排除。

6. **Restoration.** Record when full group-wide correction became publicly verifiable, independently of when use stopped. Restart the full 30 days after any new trigger or interruption, once those conditions are met again. No affiliate may resume early. Distinguish the [two 30-day periods](research/safe-harbors.md) under §§8 and 18(f). A compliant downstream recipient keeps its own rights. Review exceptions and remedies in the [country of protection](research/international.md) before escalating.

   **恢复。** 分别记录实际停用时间及全组完成整改且可公开核验的时间。若再触发或中断，重新满足全部条件后重新计算完整的 30 日。任何关联实体不得提前恢复。区分第 8 条与第 18(f) 条的[两个 30 日](research/safe-harbors.md)。合规且有资格的下游保留自身授权。采取进一步行动前核查[请求保护国](research/international.md)的例外与救济。

[github]: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content
[tdm]: https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/
