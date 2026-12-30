# 美国法：何时能要求公开模型？ / U.S. law: When can model disclosure be required?

2026-12-29 · [DGPL §§0, 2, 8–9, 18–21](../../LICENSE) · [平台默认授权 / Platform defaults](platforms.md)

**结论。** 如果团队依赖 DGPL 复制项目数据来训练模型，即使只在内部使用，也要按第 20 条公开模型。能否通过诉讼强制公开，取决于许可条件是否有效、有无可执行的合同承诺及法院能提供的救济。

**Conclusion.** A team relying on DGPL to copy project data for training must publish the model under §20 even for internal use. Whether a court will compel disclosure depends on the validity of the conditions, any enforceable contractual promises and the remedies available.

**核验路径。** 先查每次复制是否需要许可，再查行为人是否有资格、是否履行公开条件，最后区分侵权与违约救济。

**Method.** Check whether each copy requires permission, whether the actor qualifies and meets the disclosure conditions, and which remedies are available for infringement or breach of contract.

## 哪些行为需要许可？ / Which acts need permission?

**先确定受保护的内容。** [美国版权法第 101–103、106 条](https://www.copyright.gov/title17/92chap1.html#101)保护原创表达，包括符合独创性要求的数据选编，保护范围不因汇编而扩及事实本身。按第 106 条区分复制、改编和向公众分发，逐项核对代码、文档、标注的权属与其他授权。第 18 条排除的是取得 DGPL 授权的资格，不能凭此认定每次访问都侵权。

**Identify protected material first.** [17 U.S.C. §§101–103, 106](https://www.copyright.gov/title17/92chap1.html#101) protect original expression, including original selection or arrangement of data. Compiling facts does not confer rights in the facts themselves. Distinguish reproduction, adaptation and public distribution under §106. Check ownership and other grants for each piece of code, documentation and annotation. Section 18 excludes parties from DGPL grants; exclusion alone does not make every access an infringement.

**按用途分别判断合理使用。** [第 107 条](https://www.copyright.gov/title17/92chap1.html#107)要求权衡使用目的及性质、作品性质、取用部分的数量与重要性、潜在市场影响。[加州北区 3:24-cv-05417，第 9、31 页](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_24-cv-05417/pdf/USCOURTS-cand-3_24-cv-05417-0.pdf#page=9)认定案涉图书的训练复制属合理使用，却未将该结论扩及为常备书库获取的盗版副本。[第三巡回 25-2153，第 2、5、26–28 页](https://www.govinfo.gov/content/pkg/USCOURTS-ca3-25-02153/pdf/USCOURTS-ca3-25-02153-0.pdf#page=2)则认定，复制原创判例摘要训练用途相近、直接竞争的非生成式检索工具不属合理使用。两案都不能替代对具体项目的判断。

**Assess fair use for each purpose.** [Section 107](https://www.copyright.gov/title17/92chap1.html#107) weighs purpose and character, the nature of the work, the amount and significance taken, and potential market effects. [N.D. Cal. 3:24-cv-05417, pp. 9, 31](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_24-cv-05417/pdf/USCOURTS-cand-3_24-cv-05417-0.pdf#page=9) found fair use for the training copies of the books at issue but did not extend that finding to pirated copies acquired for a permanent library. [Third Circuit 25-2153, pp. 2, 5, 26–28](https://www.govinfo.gov/content/pkg/USCOURTS-ca3-25-02153/pdf/USCOURTS-ca3-25-02153-0.pdf#page=2) rejected fair use where original case headnotes were copied to train a directly competing, non-generative search tool serving a similar purpose. Neither resolves the facts of a particular project.

## 训练许可与公开义务 / Training permission and disclosure

**训练时复制与权重本身是两个问题。** [美国版权局训练报告预出版版，PDF 第 32–34 页](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf#page=32)认为，判断权重是否涉及复制权或改编权，要看其是否保留实质性的受保护表达。这是机构分析，不是裁判。第 19–20 条把按期公开权重、代码、可再分发的训练数据及其余数据的说明设为获准复制训练材料的条件，不推定模型是衍生作品。若某行为依法无须许可，第 2 条保留其自由。

**Training copies and the weights themselves raise different questions.** The [Copyright Office’s pre-publication training report, PDF pp. 32–34](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf#page=32) ties the reproduction and derivative-work questions for weights to whether they retain substantial protected expression. This is agency analysis, not a judgment. Sections 19–20 condition permission to copy inputs on timely publication of weights, code, redistributable training data and descriptions of the remaining data, without presuming the model is a derivative work. Section 2 preserves acts lawful without permission.

**条件的名称不能决定诉因。** [联邦巡回 2008-1001，第 III 节](https://www.cafc.uscourts.gov/opinions-orders/08-1001.pdf#page=12)认可特定软件修改、分发条件；[第九巡回 09-15932，第 15–17 页](https://cdn.ca9.uscourts.gov/datastore/opinions/2011/02/17/09-15932.pdf#page=15)要求违反的条件与版权专有权有关。法院是否会把未公开独立模型视作超出复制许可范围，仍未确定。如果公开义务只是合同承诺，主张违约须证明合同成立。仅有第 9 条和下载记录并不够。依第 19(b) 条定向交付训练材料前，向接收方的授权代表显著展示第 18–21 条，取得明确同意并留存版本、身份和时间。第 20 条的公开下载不得设置同意门槛。[第九巡回 20-16900，第 11–12 页](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/05/20-16900.pdf#page=11)

**Labels do not determine the claim.** [Federal Circuit 2008-1001, part III](https://www.cafc.uscourts.gov/opinions-orders/08-1001.pdf#page=12) upheld specific software modification and distribution conditions. [Ninth Circuit 09-15932, pp. 15–17](https://cdn.ca9.uscourts.gov/datastore/opinions/2011/02/17/09-15932.pdf#page=15) requires a connection between the breached condition and an exclusive copyright right. Whether withholding an independent model exceeds the scope of a copying license remains unsettled. If publication is only a contractual promise, a breach claim requires proof of contract formation. Section 9 and download records alone do not suffice. Before directed delivery under §19(b), display §§18–21 prominently to the recipient’s authorized representative, obtain express assent and record the version, identity and time. Do not gate public downloads under §20 on assent. [Ninth Circuit 20-16900, pp. 11–12](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/05/20-16900.pdf#page=11)

## 执行前要核实什么？ / What should be checked before enforcement?

**集团排除与竞争风险。** 保留控制关系、同日公开与优待版本的可比测试、例外事由及整改日期。若以第 18 条为由试图限制他人开发独立竞品，应评估[版权滥用抗辩](https://cdn.ca9.uscourts.gov/datastore/opinions/2011/09/28/10-15113.pdf#page=13)。各权利人应独立作决定；与竞争者约定集体拒绝交易另有[反垄断风险](https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/dealings-competitors/group-boycotts)。

**Group exclusion and competition risks.** Preserve evidence of control, comparable same-day tests of public and preferred versions, applicable exceptions and remediation dates. If §18 is invoked to restrict independent development of competing products, assess the [copyright misuse defense](https://cdn.ca9.uscourts.gov/datastore/opinions/2011/09/28/10-15113.pdf#page=13). Rights holders should decide independently; agreeing with competitors to boycott a party raises separate [antitrust concerns](https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/dealings-competitors/group-boycotts).

**证据、登记与救济。** 保留发布版本、贡献授权、训练清单、参数更新时间和部署记录，并记录到期时仍缺少哪些组件。下载日志不能单独证明训练。就法律所称的“美国作品”向联邦法院提起侵权诉讼，通常须等[登记决定](https://www.supremecourt.gov/opinions/18pdf/17-571_e29f.pdf)，仅提交申请不够。按[第 411–412 条](https://www.copyright.gov/title17/92chap4.html#411)，未发表时已开始的侵权通常须事前登记才有资格请求法定赔偿和律师费；首次发表后才开始的侵权，发表后三个月内登记可保留资格。仍可视情况请求[实际损失赔偿、不与其重复的侵权利润和禁令](https://www.copyright.gov/title17/92chap5.html#502)。第 8 条终止授权不等于法院必会判令公开模型。

**Evidence, registration and remedies.** Preserve releases, contributor grants, training manifests, parameter update times, deployment records and evidence of missing components at the deadline. Download logs alone do not prove training. A federal infringement suit over a statutory “United States work” generally requires a [registration decision](https://www.supremecourt.gov/opinions/18pdf/17-571_e29f.pdf), not just an application. Under [§§411–412](https://www.copyright.gov/title17/92chap4.html#411), for infringement beginning while a work is unpublished, registration generally must precede infringement to preserve eligibility for statutory damages and attorney’s fees. For infringement beginning after first publication, registration within three months of first publication can preserve eligibility. [Actual damages, nonduplicative profits attributable to infringement and injunctions](https://www.copyright.gov/title17/92chap5.html#502) may still be available. Termination under §8 does not guarantee a court order compelling model disclosure.
