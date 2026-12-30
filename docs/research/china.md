# 中国大陆：如何落实训练公开义务？ / Mainland China: enforcing model disclosure

2026-12-29 · [NCRL §§ 0, 2, 8–9, 12, 15–21](../../LICENSE) · [平台默认授权 / Platform defaults](platforms.md)

**先证明训练者复制了什么，再证明谁承诺了什么。** 以下按权利范围、合同成立、数据合规和诉讼证据核对成文法、司法解释及最高人民法院（最高法）的审判指导意见。集团排除、公开内容和期限是 NCRL 的设计，不是法定处罚。

**Identify what the trainer copied and who promised what.** This review checks legislation, judicial interpretations and Supreme People’s Court (SPC) guidance on rights, contract formation, data compliance and proof. Group exclusion, disclosure requirements and deadlines are NCRL terms, not statutory penalties.

## 训练复制与权重 / Training copies and weights

逐项记录代码、文档的权属及语料选择或编排的独创性。汇编享有著作权，不意味着对每条事实享有专有权。区分下载、入库复制、训练和输出，分别核查授权与例外。科研少量复制、研究软件设计原理等例外各有条件，不能推定大规模训练一律适用。[《著作权法》第 3、10、15、24、26、29 条][copyright]；[《计算机软件保护条例》第 6、17 条][software]。

Record who owns the code and text and what makes the selection or arrangement of the corpus original. Copyright in a compilation does not confer ownership of every fact. Assess downloads, storage copies, training and outputs separately. Exceptions for limited research copying or studying software design principles do not automatically cover bulk training. [Copyright Law, arts. 3, 10, 15, 24, 26, 29][copyright]; [Software Protection Regulations, arts. 6, 17][software].

最高法[法发〔2026〕10 号第 12、16 点][opinion]分别处理生成内容侵权、数据权益。[起草解读][commentary]明确，意见未统一认定未经许可使用作品训练大模型的性质。因此，第 19–20 条把公开模型作为获准复制等行为的条件，不预设权重是改编作品。经营者以不正当手段取得、使用其他经营者合法持有的数据，损害其权益并扰乱竞争秩序的，另查[《反不正当竞争法》第 13 条][competition]；单凭违反 NCRL 不足。

[SPC Opinion No. 10 of 2026, points 12 and 16][opinion] addresses infringing outputs and data rights. The [drafters’ commentary][commentary] confirms that the Opinion leaves unauthorized training on copyrighted works unresolved. Sections 19–20 therefore condition permission for acts such as copying on disclosure, without assuming weights are adaptations. Separately, [Anti-Unfair Competition Law, art. 13][competition] concerns improper acquisition or use of another business’s lawfully held data that harms its interests and disrupts competition. An NCRL breach alone is insufficient.

## 谁受约束 / Who is bound

第 18 条按控制关系同时排除全部关联实体。保存触发日的股权、表决权及控制协议证据。**没有许可资格不等于已侵权或负连带责任。** 合同原则上只约束当事人，连带责任须有法律或约定依据。分别查明各实体的行为、独立授权与签约权限。[《民法典》第 178、465 条][civil]。

Section 18 excludes all controlled and affiliated entities together. Preserve evidence of ownership, votes and control agreements at the trigger date. **Ineligibility alone proves neither infringement nor joint and several liability.** Contracts generally bind only their parties; joint and several liability requires a legal or contractual basis. Check each entity’s acts, independent permissions and signing authority. [Civil Code, arts. 178, 465][civil].

受控语料交付前，让委托方、训练方的授权代表分别确认具体版本。对终止、集团排除、内部训练也须公开及免责条款作醒目提示，应要求说明后果，保存展示页面、答复及确认时间。单有勾选或弹窗不足以证明已履行义务。提示不足致对方未注意或理解，可主张条款未纳入合同；不合理加重责任等格式条款可无效。造成对方人身损害，或因故意、重大过失造成对方财产损失，不得免责。[《民法典》第 496–498、506 条][civil]；[最高法合同编通则解释第 10 条][terms]。

Before delivering a controlled corpus, obtain separate acceptance of the exact version from authorized representatives of the commissioning party and trainer. Highlight termination, group exclusion, disclosure even for internal training, and disclaimers. Explain consequences on request and keep the screens, responses and timestamps. A checkbox or pop-up alone does not prove compliance. If inadequate notice or explanation prevents awareness or understanding, the recipient may contest incorporation. Unreasonably burdensome standard terms may be void. Liability cannot be disclaimed for personal injury or for property loss caused intentionally or by gross negligence. [Civil Code, arts. 496–498, 506][civil]; [SPC Contract Interpretation, art. 10][terms].

## 能训练不等于能公开 / Training and disclosure require separate checks

向境内公众提供生成式人工智能服务，须核验数据、基础模型来源及知识产权与个人信息合规；不向境内公众提供此类服务的内部研发不适用[《生成式人工智能服务管理暂行办法》第 2、7 条][genai]所述监管要求，仍须遵守其他适用法律。处理合法公开的个人信息应限于合理范围，尊重明确拒绝；对个人权益有重大影响的，须依法取得同意。向公众披露须另核依据；依同意公开须取得单独同意。第 20 条清单不得泄露个人信息，受限数据用合规说明或替代方案；仍无法合法履行就不要依 NCRL 开训。[《个人信息保护法》第 13、25、27 条][pipl]；[最高法意见第 6 点][opinion]。

Providers of generative AI services to the mainland public must check data and base-model provenance, IP and personal information compliance. Internal R&D not offering such services to that public falls outside the [Interim Measures, arts. 2, 7][genai], but other laws still apply. Process lawfully public personal information only within reasonable limits, respect express objections, and obtain consent as required for significant impacts on individual rights and interests. Public disclosure needs its own legal basis; if relying on consent, obtain separate consent. Keep personal information out of the public manifest, describe restricted data or supply lawful alternatives under § 20, and do not train under NCRL if compliance remains impossible. [Personal Information Protection Law, arts. 13, 25, 27][pipl]; [SPC Opinion, point 6][opinion].

## 证据与救济 / Evidence and remedies

保存原始版本、许可页面、访问日志、训练来源记录及发布状态。一次下载不证明训练；用输出举证应保留完整提示词、模型版本和重复测试结果。证据可能灭失或以后难以取得时可申请诉前证据保全。侵权可依法请求停止侵害、赔偿；有合同依据可请求履行，但法律或事实不能履行、费用过高等情形会限制强制公开。[民事证据规定第 14–15、93 条][evidence]；[最高法意见第 17–18 点][opinion]；[《著作权法》第 52–54、56–57 条][copyright]；[《民法典》第 577、580 条][civil]。

Preserve original releases, license pages, access logs, training provenance and publication records. A download alone does not prove training. For output evidence, retain complete prompts, model versions and repeated results. Seek pre-suit evidence preservation if proof may disappear or become hard to obtain. Infringement may justify cessation and damages. A contract may support a performance claim, but legal or practical impossibility or excessive cost can prevent compelled disclosure. [Civil Evidence Rules, arts. 14–15, 93][evidence]; [SPC Opinion, points 17–18][opinion]; [Copyright Law, arts. 52–54, 56–57][copyright]; [Civil Code, arts. 577, 580][civil].

[copyright]: https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html
[software]: https://tfs.mofcom.gov.cn/fgsjk/flfg/zscq/zzq/art/2024/art_d071637de09e4ca88b627f924a7280c3.html
[opinion]: https://www.court.gov.cn/zixun/xiangqing/511101.html
[commentary]: https://ipc.court.gov.cn/zh-cn/news/view-6039.html
[competition]: https://www.cnipa.gov.cn/art/2026/5/20/art_104_206437.html
[civil]: https://www.samr.gov.cn/zw/zfxxgk/fdzdgknr/bgt/art/2023/art_60fb3863b7364b759123a42d1df568ca.html
[terms]: https://www.court.gov.cn/fabu/xiangqing/419382.html
[genai]: https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm
[pipl]: https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm
[evidence]: https://www.court.gov.cn/fabu/xiangqing/212721.html
