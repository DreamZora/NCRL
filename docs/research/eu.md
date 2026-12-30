# 欧盟法：如何保留训练相关权利？ / EU law: How can rights be reserved for training?

2026-12-29 · [NCRL §§0, 2, 4, 12, 18–21](../../LICENSE) · [平台默认授权 / Platform defaults](platforms.md)

**结论。** 对公开上网的材料，应让爬虫在取得内容时就能识别权利保留。即使保留有效，也要查训练者是否需要 NCRL 授权。欧盟要求部分模型提供者公布训练内容摘要；公开完整模型的要求来自 NCRL。

**Conclusion.** Make rights reservations detectable by crawlers when they retrieve public material. Even an effective reservation leaves a further question: did the trainer need an NCRL grant? EU law requires some model providers to publish a training content summary. NCRL requires release of the complete model.

**核验路径。** 先区分程序与数据库权利，再查文本与数据挖掘（TDM）例外，对照《人工智能法》修订后文本，最后检验公开义务和救济。

**Method.** Separate software and database rights, test the text and data mining (TDM) exceptions, check the amended AI Act, then assess publication duties and remedies.

## 复制哪些内容需要授权？ / Which copies need permission?

[软件指令第 1、4–6、8 条][software]保护程序表达，不保护抽象思想。合同不能取消法定范围内的必要备份、观察测试或为互操作而反编译的权利。要区分把代码复制进训练集和仅运行工具。

The [Software Directive, Arts. 1, 4–6 and 8][software] protects expression, not abstract ideas. Contracts cannot override the statutory safeguards for necessary backups, observation and testing, or decompilation for interoperability. Distinguish copying code into a corpus from simply running a tool.

[数据库指令第 3、6–8、11、15 条][db]分别保护独创的选择编排和对获取、核验或呈现内容的实质投入。主张特殊数据库权须核对权利人资格及提取、再利用规模。合法用户通常能利用公开数据库的非实质部分，但反复、系统提取并损害正常利用可另论。NCRL 第 19 条不设用量门槛，不能降低法定门槛。

The [Database Directive, Arts. 3, 6–8, 11 and 15][db] distinguishes original selection or arrangement from substantial investment in obtaining, verifying or presenting content. Check eligibility for the separate database right and the extent of extraction or reuse. Lawful users can generally use insubstantial parts of a public database, though repeated, systematic extraction interfering with normal exploitation can change that result. NCRL §19 sets no minimum input share but cannot lower statutory thresholds.

## 爬虫访问时能读到什么？ / What can the crawler detect?

[数字单一市场版权指令第 2–4、7 条及序言第 18 段][dsm]区分两种例外。符合资格的研究组织和文化遗产机构为科研对合法访问的材料进行挖掘，适用第 3 条时不能以合同排除；须核查控制企业能否优先取得研究成果。第 4 条一般例外也要求合法访问，但允许权利人适当明示保留。第 4 条列入了程序复制、改编权，第 3 条未列入，不能混用。

The [DSM Copyright Directive, Arts. 2–4 and 7 and recital 18][dsm] distinguishes two exceptions. Contracts cannot override Art. 3 where qualifying research organisations or cultural heritage institutions mine lawfully accessed material for scientific research. Check whether a controlling enterprise enjoys preferential access to research results. The general Art. 4 exception also requires lawful access but permits an appropriate express reservation. Art. 4 lists software reproduction and adaptation rights; Art. 3 does not.

按 NCRL 第 2、4 条，在可控的公开下载端点传递机器可读的保留声明，例如按 [TDMRep §6.2][tdm] 设置 `tdm-reservation: 1`，并记录原始文件、压缩包等各个网址的响应与时间。[德国著作权法第 44b(3) 条][de]明确要求在线保留可机读。[C‑250/25 总法律顾问意见第 148–150 段][opinion]关注访问时能否可靠识别；这不是法院判决。不能假定单靠仓库文字或任一协议就能在各国生效。

Under NCRL §§2 and 4, send a machine-readable reservation on public download endpoints you control, for example `tdm-reservation: 1` under [TDMRep §6.2][tdm]. Record dated responses for each URL, including raw files and archives. [German Copyright Act §44b(3)][de] expressly requires machine-readable online reservations. The [Advocate General’s opinion in C‑250/25, paras. 148–150][opinion] emphasises reliable detection at access time. It is not a judgment. Do not assume repository text or any single protocol suffices in every country.

## 能从法定摘要看出什么？ / What does the statutory summary show?

按[《人工智能法》合并文本第 2、53、111(3)、113(b) 条][act]，向欧盟市场投放通用人工智能模型的境内外提供者，原则上自 2025-08-02 起须制定版权合规政策，利用先进技术识别并尊重权利保留，按 AI 办公室模板公布充分详细的训练内容摘要。此前投放的模型最迟须于 2027-08-02 合规。即便无系统性风险的模型符合自由开源豁免条件，也只免第 53(1)(a)、(b) 项，仍须遵守 (c)、(d)。

Under the [consolidated AI Act, Arts. 2, 53, 111(3) and 113(b)][act], providers placing general-purpose AI models on the EU market, including providers established abroad, generally must adopt a copyright policy, use state-of-the-art technologies to identify and respect reservations, and publish a sufficiently detailed training content summary using the AI Office template. These duties apply from 2 August 2025; earlier models must comply by 2 August 2027. Even the qualifying free and open-source exception for models without systemic risk covers only Art. 53(1)(a) and (b), not (c) and (d).

[自愿实践守则][code]的版权措施 1.3 涉及 `robots.txt` 和[其他合适的机器可读协议][protocols]。可将提供者公布的爬虫信息与访问记录比对。按[《人工智能法》序言第 107–108 段][scope]，摘要并非逐件核查；仅列出某个数据集不能证明使用了其中某一版本的代码。

Copyright measure 1.3 of the [voluntary Code of Practice][code] covers `robots.txt` and [other appropriate machine-readable protocols][protocols]. Compare the provider’s crawler disclosures with access records. As [AI Act recitals 107–108][scope] explain, a summary is not a work-by-work audit. Naming a dataset does not prove that a particular code revision in it was used.

## 公开与追责 / Publication and enforcement

对训练和公开两个阶段，分别核查[《通用数据保护条例》第 5、6、9 条][gdpr]规定的合法依据、数据最小化及特殊类别限制。[欧洲数据保护委员会意见 28/2024][edpb]建议逐案评估模型匿名性。按 NCRL 第 12、19、20 条，不能分享原始数据时，应说明如何构建实质等效的数据集；若权重本身无法合法公开，就不要依据 NCRL 开训。

Assess legal basis, data minimisation and special-category restrictions separately for training and publication under [GDPR Arts. 5, 6 and 9][gdpr]. [EDPB Opinion 28/2024][edpb] calls for a case-specific assessment of model anonymity. Under NCRL §§12, 19 and 20, explain how to build a substantially equivalent dataset when original data cannot be shared. If the weights themselves cannot lawfully be published, do not begin training under NCRL.

[欧盟法院 C‑666/18 第 49 段][judgment]支持对违反软件知识产权许可条款的行为适用知识产权救济，但未裁定法院必须强制公开模型。NCRL 第 18 条排除整个集团的授权资格。对各实体应分别举证控制关系、复制行为及时间，按相应成员国实施[执法指令第 6、7、11 条][enforcement]的法律申请证据出示、保全或禁令。

[CJEU case C‑666/18, para. 49][judgment] supports IP enforcement for breaches of software licence terms concerning the holder’s IP rights. It did not mandate model disclosure. Section 18 excludes the group from NCRL grants. Establish control, copying and timing for each entity and seek production or preservation of evidence or an injunction under the relevant Member State’s law implementing [Enforcement Directive Arts. 6, 7 and 11][enforcement].

[software]: https://eur-lex.europa.eu/eli/dir/2009/24/oj/eng
[db]: https://eur-lex.europa.eu/eli/dir/1996/9/oj/eng
[dsm]: https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng
[tdm]: https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/
[de]: https://www.gesetze-im-internet.de/urhg/__44b.html
[opinion]: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A62025CC0250
[act]: https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng
[code]: https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai
[protocols]: https://digital-strategy.ec.europa.eu/en/faqs/stakeholder-consultation-ai-and-copyright-compliance
[scope]: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
[gdpr]: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
[edpb]: https://www.edpb.europa.eu/system/files/documents/2024-12/edpb_opinion_202428_ai-models_en.pdf
[judgment]: https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A62018CJ0666
[enforcement]: https://eur-lex.europa.eu/eli/dir/2004/48/oj/eng
