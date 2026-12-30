# Does a default setting authorize training? / 平台默认开启就能训练吗？

2026-12-29 · [NCRL 1.0 — Draft 6, §§2, 18–21](../../LICENSE) · [Delivery and evidence / 交付与取证](../implementation.md)

**Under NCRL, no.** Draft 1 left independent permissions intact without specifying what a platform could infer from a default. Draft 2 separated a provider’s reuse of material obtained through its service from independent training under §§19–20. For the former, §21 requires a separate, affirmative, verifiable choice by someone with authority. Silence, public visibility, a preselected setting or failure to opt out cannot supply that choice. Under §18(b)(3), putting such a default into effect can disqualify the provider’s group before any training takes place. That test is distinct from whether a separate contract is enforceable.

**仅凭默认设置，不能依据 NCRL 训练。** 草案 1 保留了独立授权，但没有具体说明平台能否依据默认设置推定许可。草案 2 区分平台将提供服务时取得的材料转作训练与第 19–20 条下的独立训练。前者须依第 21 条取得有权授权者单独、主动、可核验的选择。沉默、公开可见、预先勾选或未退出均不能替代。按第 18(b)(3) 条，实施这类默认安排就可能使提供方整个集团在训练开始前丧失资格。该判断与另一份合同能否执行是两个问题。

**Draft 3 moves the check to the provider.** Under §21(d), an independent user may choose any service without auditing its settings, even when the provider is excluded. The provider cannot rely on the user’s permission. Section 21(f) conditions its own copying or extraction from intake, not just from the first training run. A user who actually commissions training remains responsible under §§19–20. [User protection and restoration](safe-harbors.md)

**草案 3 将核验义务移交提供方。** 按第 21(d) 条，独立用户可以选择任何服务，无须审查设置，即便提供方已被排除。提供方不可借用用户的授权。第 21(f) 条从接收材料时的复制或提取就约束提供方，不必等到首次训练。实际委托训练的用户仍须按第 19–20 条承担义务。[用户保护与资格恢复](safe-harbors.md)

## Trace the permission to the material / 追溯每份材料的授权

We compared a platform’s account control with its actual contract, then checked the rules on authority, scope and assent. Consider a maintainer who forks a library, writes a patch and pastes both into an assistant. The maintainer may control the patch without having authority to license the library for additional purposes. Even a deliberate click does not establish that authority.

我们先把平台的账户开关与合同逐项对照，再查授权权限、范围和同意规则。假设维护者复刻一个库，写了补丁，再将两者一起粘贴给助手。维护者可能有权许可补丁，却无权为上游库追加用途。即使亲手点击同意，也不能据此证明有授权权限。

### One platform, two distinct permissions / 同一平台，两套授权

**Repository content.** Under [GitHub’s standard terms, effective 2026-04-27, A.14 and D.3–D.5][github], “Your Content” includes modifications to a fork or clone but excludes the underlying content others created. D.4 expressly includes training by GitHub and its affiliates. D.5 concerns other users’ platform rights, including viewing and forking public content. D.3 makes termination on removal subject to a fork exception. Check who originally posted each part and under which terms; removing the original repository does not establish that all grants ended.

**仓库内容。** 按 [GitHub 自 2026-04-27 生效的标准条款 A.14、D.3–D.5][github]，用户内容包含其对复刻或克隆项目所作的修改，不包含他人创作的底层内容。D.4 明列平台及关联方训练用途。D.5 处理其他用户的站内权利，包括查看和复刻公开内容。D.3 对移除内容后授权终止的规则设有已被复刻的例外。应查清各部分最初是谁按哪版条款提交的；删除原仓库不能证明所有授权均已终止。

**AI interactions.** The [individual Copilot settings guide][setting] describes an opt-out for affected plans. Under [E.3 and J.1–J.3][ai], the standard individual terms allow training on AI inputs and outputs unless the user opts out. Opting out affects those interactions prospectively, not the D.4–D.8 grants. Private repository material submitted to an AI feature may enter that input channel. Check the actual plan: J.3 does not govern use under a customer or volume licensing agreement. Neither a setting nor a contract clause proves that a particular revision was actually used in training.

**AI 交互。** [Copilot 个人设置说明][setting]列出了适用方案的退出方式。依 [E.3、J.1–J.3][ai]，适用标准个人条款时，除非用户退出，平台可将 AI 输入和输出用于训练。退出只对今后的此类交互生效，不影响 D.4–D.8 的授权。私有仓库内容提交给 AI 功能后，可能进入这条输入渠道。还要核对实际订阅合同：适用客户协议或批量许可协议的使用不由 J.3 管辖。设置和合同条文本身都不能证明某一具体版本确实参与了训练。

## Why not declare every outside grant void? / 为什么不能一概宣告外部授权无效？

**United States.** The signed-writing requirement for transfers of copyright ownership does not generally extend to nonexclusive licenses. A court has inferred a license from the specific creation, delivery and intended use of commissioned software. Electronic form alone is not a defect. For online terms, the Ninth Circuit required reasonably conspicuous notice and unambiguous assent in a consumer case where actual knowledge was not shown. Preserve what the user saw and did, not just the current switch value. [17 USC §§101][us101], [204(a)][us204] · [15 USC §7001(a)–(b)][esign] · [Asset Marketing, pp. 11–17][implied] · [Berman, pp. 11–13][assent]

**美国。** 转让版权通常须书面签署，非独占许可一般不受这项要求限制。法院曾依据定制软件的创作、交付和预期用途推认许可。电子形式本身不是无效理由。涉及网络条款时，第九巡回法院在一宗未证明消费者实际知情的案件中要求有合理醒目的提示及明确的同意行为。应保存当时用户看到的内容和实际操作，不能只看当前开关值。[美国版权法第 101 条][us101]、[第 204(a) 条][us204]；[《美国法典》第 15 编第 7001(a)–(b) 条][esign]；[软件许可案第 11–17 页][implied]；[网络合同案第 11–13 页][assent]。

**Mainland China.** Check whether the rights holder clearly licensed the relevant acts. For standard terms materially affecting a party’s interests, assess notice, explanation on request, incorporation and validity separately. A checkbox or pop-up alone does not prove compliance; neither does its presence automatically invalidate an agreement. [Copyright Law, art. 29][cn] · [Civil Code, arts. 496–498][civil] · [SPC Contract Interpretation, art. 10][spc]

**中国大陆。** 先查著作权人是否明确许可相关行为。对于有重大利害关系的格式条款，分别审查是否履行提示、应要求说明的义务，条款是否纳入合同及是否有效。勾选或弹窗本身不足以证明已尽义务，也不意味着合同当然无效。[《著作权法》第 29 条][cn]；[《民法典》第 496–498 条][civil]；[最高法合同编通则解释第 10 条][spc]。

**European Union.** When personal data processing relies on consent, silence and pre-ticked boxes do not supply it. That rule neither determines copyright licensing nor rules out all other lawful bases for processing. Separately assess the text and data mining exceptions and any machine-readable reservation. [GDPR, recital 32 and arts. 4(11), 6–7][gdpr] · [DSM Directive, arts. 3–4 and 7][dsm]

**欧盟。** 若以同意为处理个人数据的依据，沉默和预先勾选不构成该项同意。这一规则不决定版权授权是否成立，也不排除处理个人数据的其他合法依据。文本与数据挖掘例外及机器可读的权利保留须另查。[《通用数据保护条例》序言第 32 段、第 4(11)、6–7 条][gdpr]；[数字单一市场版权指令第 3–4、7 条][dsm]。

**Cross-border decision.** Check the law of the country of protection for the copyright claim and determine the law governing the platform contract separately. If the rights holder has already made an effective independent grant, review its scope, duration and termination procedure. A new repository notice cannot by itself rescind it. The provider must establish its own legal basis; ordinary users need not negotiate a carve-out. [Berne Convention, art. 5(2)][berne] · [Cross-border analysis](international.md)

**跨境判断。** 版权主张核对请求保护国法律，平台合同另查准据法。若权利人已另行作出有效授权，应核查范围、期限和终止程序。仅靠更新仓库声明不能解除该授权。提供方须自行确认法律依据，普通用户无须协商条款豁免。[《伯尔尼公约》第 5(2) 条][berne]；[跨境分析](international.md)。

[github]: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#d-user-generated-content
[ai]: https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#j-ai-features-training-and-your-data
[setting]: https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies
[us101]: https://www.copyright.gov/title17/92chap1.html#101
[us204]: https://www.copyright.gov/title17/92chap2.html#204
[esign]: https://www.govinfo.gov/link/uscode/15/7001
[implied]: https://cdn.ca9.uscourts.gov/datastore/opinions/2008/09/08/0755217.pdf#page=11
[assent]: https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/05/20-16900.pdf#page=11
[cn]: https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html
[civil]: https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/bgt/art/2023/art_60fb3863b7364b759123a42d1df568ca.html
[spc]: https://www.court.gov.cn/fabu/xiangqing/419382.html
[gdpr]: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
[dsm]: https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng
[berne]: https://www.wipo.int/wipolex/en/text/283698
