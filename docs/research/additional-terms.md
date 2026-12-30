# Can a tool licensor demand source for independent output? / 工具许可人能要求公开独立产物的源码吗？

2026-12-30 · [NCRL 1.0 — Draft 5, §§0, 7–9](../../LICENSE) · [Implementation / 实施指南](../implementation.md)

**Separate the election from the promise.** A rights holder can designate an additional term under §7. That identifies the offer; it does not prove that the user agreed to publish its own work. For the optional output clause, establish a separately enforceable agreement with the entity whose outputs are at issue. Without that evidence, do not assume a right to demand independent source code.

**区分权利人的选择与使用方的承诺。** 权利人可依第 7 条指定附加条款。这能说明提出了哪些条件，不能证明使用方已承诺公开自己的作品。采用可选产物条款时，须证明与有关产物的责任主体另行达成了可执行的协议。缺少这项证据，不应推定有权要求交出独立源码。

## Trace the rights before use / 使用前查明权利来源

A compiler may insert a protected runtime fragment or emit none of its own code. Check the actual files and the scope of any exemption. In neither case does running the tool transfer authorship or copyright in the user's inputs or outputs to the tool maker. A promise to release independent code is distinct from a condition on copying the tool. The Ninth Circuit required a connection to an exclusive right for an infringement claim in the software case below. [17 USC §§102–103, 106][us] · [§201][ownership] · [Ninth Circuit 09-15932, pp. 15–17][nexus]

编译器可能写入受保护的运行库片段，也可能完全不写入自身代码。须核对实际文件和豁免范围。两种情况下，运行工具本身均不会将用户输入或产物的作者身份、著作权转给工具开发者。承诺公开独立代码与获准复制工具的条件有别。美国第九巡回法院在下列软件案中要求侵权主张与著作权专有权相关。[美国版权法第 102–103、106 条][us]、[第 201 条][ownership]；[第九巡回 09-15932，第 15–17 页][nexus]。

For commissioned work, verify who may publish and license each component and deliver its source. In mainland China, absent a clear agreement, copyright in a commissioned work generally belongs to its creator as contractor. A contract with the customer alone cannot supply the missing rights. [Copyright Law, arts. 19, 29][cn]

委托开发时，逐项确认谁能公开、授予许可并交付对应源码。在中国大陆，委托作品权属未明确约定时，著作权一般归受托人。仅与委托方签约不能补足缺失的权限。[《著作权法》第 19、29 条][cn]。

## What to prove / 如何证明

1. **Assent.** Before use, show the fixed texts and completed scope together. Highlight immediate publication of all in-scope outputs during a violation, including unrelated internal builds, outsourced builds and new builds after termination. Obtain an authorized signature or a separate affirmative action clearly linked to that promise. Retain authority, identity, time, versions, exact display, explanations and response. Do not infer assent from a download, an automated job or a group relationship. [Ninth Circuit 20-16900, pp. 11–13][assent] · [SPC Contract Interpretation, art. 10][spc]

   **同意。** 使用前同时展示固定版本的全部文本和填妥的适用范围。醒目说明违规期内须立即公开范围内的所有产物，包括与违规无关的内部构建、委托生成及终止后新生成的产物。取得有权代表的签名或与该承诺明确关联的单独主动确认。保存权限依据、身份、时间、版本、实际展示内容、说明及答复。不能仅凭下载、自动化任务或集团关系推定同意。[第九巡回 20-16900，第 11–13 页][assent]；[最高法合同编通则解释第 10 条][spc]。

2. **Timing and attribution.** Link the actual violation, cessation, completed cure and restoration of both rights and eligibility to dated build records. Keep the tool version, inputs, job owner, commissioning instructions, generation time, resulting files, corresponding source and publication evidence. A notice date or a shared build server alone proves neither the start time nor who commissioned a build.

   **时间与归属。** 将实际违规、停止违规、完成补救以及权利与资格均恢复的时间，与构建记录对应。保存工具版本、输入、任务归属、委托指令、生成时刻、产物、对应源码及公开证据。仅凭通知日期或共用构建服务器，不能确定违规起点或委托主体。

## Questions for local counsel / 交由当地律师核验

**Will a court compel publication?** Test the hardest case: a minor breach triggers immediate disclosure of valuable internal software unrelated to that breach. Check the governing law, forum, consideration where required, survival after termination, proportionality, possible penalty or copyright misuse defenses and available remedies. A New York decision examines disproportionate **monetary** damages; it does not decide whether a nonmonetary release obligation is a penalty. [NY Court of Appeals, 2005 NY Slip Op 02565][ny] · [U.S. analysis](us.md)

**法院会判令公开吗？** 用最严苛的情形检验：轻微违约触发立即公开与该违约无关的高价值内部软件。核对准据法、争议解决地、当地是否要求对价、终止后存续、比例性、惩罚性条款或版权滥用抗辩及可获救济。纽约州判例讨论的是过高的**金钱**赔偿，并未认定非金钱公开义务是否构成惩罚。[纽约州上诉法院 2005 NY Slip Op 02565][ny]；[美国法分析](us.md)。

**Could the term fail despite a signature?** In mainland China, insufficient notice may prevent incorporation; an unreasonably burdensome standard term may be void. Impossibility or excessive cost may defeat specific performance. In EU consumer contracts, non-negotiated terms creating a significant imbalance contrary to good faith may not bind the consumer. Check business contracts under the relevant national law separately. [Civil Code, arts. 496–498, 580][civil] · [Directive 93/13/EEC, arts. 3–6][fair]

**签字后条款仍可能失效吗？** 在中国大陆，提示不足可能导致条款未纳入合同，不合理加重责任的格式条款可能无效。无法履行或履行费用过高等情形可能阻却强制履行。在欧盟消费者合同中，未经个别协商、违反诚信要求且造成显著失衡的条款可能不约束消费者。企业间合同另查相应国家法律。[《民法典》第 496–498、580 条][civil]；[第 93/13/EEC 号指令第 3–6 条][fair]。

**Can the complete release be lawful?** Clear third-party licenses, confidentiality, trade secrets, personal data and applicable statutory exceptions before adopting the clause or running affected jobs. If clearance is impossible, avoid those jobs. If a conflict surfaces later, do not disclose unlawfully or treat a partial release as full compliance. Seek advice immediately on lawful publication and the remaining obligation. [GDPR, arts. 5–6][gdpr] · [Trade Secrets Directive, art. 4(3)][secrets] · [Mainland China](china.md)

**能否合法完整公开？** 选用条款或执行有关任务前，核查第三方许可、保密义务、商业秘密、个人信息和法定例外。无法清理权利冲突时，避免执行相关任务。事后才发现冲突，不得违法披露，也不能将部分公开当作完整履约。立即请律师评估合法公开方式和剩余义务。[《通用数据保护条例》第 5–6 条][gdpr]；[商业秘密指令第 4(3) 条][secrets]；[中国大陆法分析](china.md)。

[us]: https://www.copyright.gov/title17/92chap1.html#102
[ownership]: https://www.copyright.gov/title17/92chap2.html#201
[nexus]: https://cdn.ca9.uscourts.gov/datastore/opinions/2011/02/17/09-15932.pdf#page=15
[cn]: https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html
[assent]: https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/05/20-16900.pdf#page=11
[spc]: https://www.court.gov.cn/fabu/xiangqing/419382.html
[ny]: https://www.nycourts.gov/Reporter/3dseries/2005/2005_02565.htm
[civil]: https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/bgt/art/2023/art_60fb3863b7364b759123a42d1df568ca.html
[fair]: https://eur-lex.europa.eu/eli/dir/1993/13/2022-05-28/eng/pdf#page=2
[gdpr]: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
[secrets]: https://eur-lex.europa.eu/eli/dir/2016/943/oj/eng/
