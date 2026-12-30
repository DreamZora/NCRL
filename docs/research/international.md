# 跨境训练：向谁主张什么权利？ / Cross-border training: which claims against whom?

2026-12-29 · [NCRL §§0, 2, 4, 8–10, 18–21](../../LICENSE) · [平台默认授权 / Platform defaults](platforms.md)

**结论。** 假设同一集团的甲公司在一国建库，乙公司在另一国训练，丙公司在第三国提供模型服务。若乙错过第 20 条规定的公开期限，第 18 条使整个集团同时失去 NCRL 授权。但要求乙公开模型或向丙索赔时，仍要分别证明义务来源、行为和适用法上的责任。关联关系本身不能证明三家共同侵权。

**Conclusion.** Consider three companies in one group. A builds a corpus in one country, B trains in another, and C serves the model in a third. If B misses the §20 publication deadline, §18 excludes the whole group at once. To compel B to publish or recover damages from C, establish the basis of each obligation, the conduct and liability under applicable law separately. Affiliation alone does not prove joint infringement.

**核验路径。** 先查条约保护哪些材料和行为，再区分侵权与合同，最后核对证据、救济和判决能否跨境执行。

**Method.** Check which materials and acts the treaties cover, separate infringement from contract claims, then examine evidence, remedies and enforcement abroad.

## 建库时复制了什么？ / What was copied into the corpus?

程序的源代码和目标代码受文学作品保护，思想、方法本身不受版权保护。数据汇编因独创的选择或编排受保护，不因此取得每一条数据的版权。按第 0、2 条分别标明代码、原创标注、汇编结构及第三方材料的权利人和授权依据。[TRIPS 第 9–10 条](https://www.wto.org/english/docs_e/legal_e/27-trips_04_e.htm)；[《世界知识产权组织版权条约》（WCT）第 2、4、5 条](https://www.wipo.int/wipolex/en/text/295166)。

Source and object code receive literary-work protection. Copyright does not cover ideas or methods as such. Creative selection or arrangement can protect a compilation without conferring copyright in each entry. Under §§0 and 2, identify the rights holders and permission basis separately for code, original annotations, compilation structure and third-party material. [TRIPS Arts. 9–10](https://www.wto.org/english/docs_e/legal_e/27-trips_04_e.htm) · [WIPO Copyright Treaty (WCT) Arts. 2, 4–5](https://www.wipo.int/wipolex/en/text/295166).

把受保护作品存入电子介质属于复制。例外须符合特定情形、不与正常利用冲突、不无理损害权利人正当利益三项要求。条约没有统一裁定训练能否适用例外。第 19–20 条把公开模型写成获准利用输入材料的条件；不能仅凭作品入库就认定权重是改编作品。[《伯尔尼公约》第 9 条](https://www.wipo.int/wipolex/en/text/283698)；[WCT 第 1(4) 条议定声明、第 10 条](https://www.wipo.int/wipolex/en/text/295166)；[TRIPS 第 13 条](https://www.wto.org/english/docs_e/legal_e/27-trips_04_e.htm)。

Storing a protected work digitally constitutes reproduction. Exceptions must concern special cases, avoid conflict with normal exploitation and not unreasonably prejudice legitimate interests. The treaties do not settle whether a particular training use qualifies. Sections 19–20 condition permission to use inputs on publishing the model. Inclusion in a corpus does not by itself establish that weights are adaptations. [Berne Art. 9](https://www.wipo.int/wipolex/en/text/283698) · [WCT agreed statement on Art. 1(4) and Art. 10](https://www.wipo.int/wipolex/en/text/295166) · [TRIPS Art. 13](https://www.wto.org/english/docs_e/legal_e/27-trips_04_e.htm).

## 哪国法律管哪件事？ / Which law governs which issue?

符合条件的作品在来源国以外的公约成员国享有国民待遇，保护不以履行手续为前提。除公约另有规定外，保护范围和救济依请求保护国法律。第 2 条的全球授权指地域范围。合同选法另论：例如在欧盟两项条例适用时，合同原则上可选法，但双方不能据此改写版权侵权的准据法。[《伯尔尼公约》第 5 条](https://www.wipo.int/wipolex/en/text/283698)；[罗马 I 第 3 条](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32008R0593)；[罗马 II 第 8 条](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32007R0864)。

Qualifying works enjoy national treatment without formalities in Berne countries other than the country of origin. Subject to the Convention, the law of the country for which protection is sought governs protection and remedies. “Worldwide” in §2 describes geographic scope. Contract law is separate: where the EU regulations apply, parties may generally choose contract law but cannot thereby displace the law governing copyright infringement. [Berne Art. 5](https://www.wipo.int/wipolex/en/text/283698) · [Rome I Art. 3](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32008R0593) · [Rome II Art. 8](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32007R0864).

## 证据和救济 / Evidence and remedies

1. **交付前。** 对受控数据，让委托方和训练方各自的授权代表确认公开义务、期限和争议解决方式，保存条款版本及接受记录。另存控制关系和变更日期，用于确定第 18 条的排除时点。

   **Before delivery.** For controlled data, obtain separate confirmations of publication duties, deadlines and dispute procedures from authorized representatives of the commissioning party and trainer. Retain the terms and acceptance records. Document who controlled each entity and when to establish the effective date of exclusion under §18.

2. **处理时。** 保存第 4、19 条所涉的原始权利通知，记录每份样本用于哪次训练。发现电子权利管理信息被删除时保留前后版本；法定救济还取决于信息类型、知情程度及与侵权的联系。[WCT 第 12 条](https://www.wipo.int/wipolex/en/text/295166)。

   **During processing.** Keep the original rights notices covered by §§4 and 19 and record which samples went into each training run. Preserve both versions if electronic rights management information disappears. Statutory remedies depend on what was removed, knowledge and the link to infringement. [WCT Art. 12](https://www.wipo.int/wipolex/en/text/295166).

3. **争议时。** 用初步证据指明对方掌握的具体记录，按当地程序申请保全、调取、禁令或赔偿。法院可要求担保并保护机密；提交证据不等于向公众发布权重。[TRIPS 第 41–45、50 条](https://www.wto.org/english/docs_e/legal_e/27-trips_05_e.htm)。

   **In a dispute.** Support requests for specific records held by the other side with available evidence. Seek preservation, production, injunctions or damages under local procedure. Courts may require security and protect confidential information. Producing evidence is distinct from publishing weights. [TRIPS Arts. 41–45, 50](https://www.wto.org/english/docs_e/legal_e/27-trips_05_e.htm).

4. **起诉前查执行地。** 先定位资产、管辖法院及当地承认外国判决的依据。《海牙判决公约》排除以知识产权为诉讼标的的案件；知识产权仅是先决问题时不当然排除。[2019 年公约第 2(1)(m)、2(2) 条](https://www.hcch.net/en/instruments/conventions/full-text/?cid=137)。

   **Check enforcement before filing.** Locate assets, a competent court and a local basis for recognizing foreign judgments. The Hague Judgments Convention excludes intellectual property as the object of proceedings, but not merely because it arose as a preliminary question. [2019 Convention Arts. 2(1)(m), 2(2)](https://www.hcch.net/en/instruments/conventions/full-text/?cid=137).
