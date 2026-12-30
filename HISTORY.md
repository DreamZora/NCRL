# NCRL 演进记录 / Design history

## 2026-12-30 · NCRL 1.0 Draft 5 / 草案 5

[Current license / 现行草案](LICENSE) · [中文参考译本](LICENSE.zh-CN.md)

**Optional Conditional Schedules.** Draft 4 allowed ordinary additional permissions to be removed and unapproved restrictions to be ignored. That would let a recipient separate a tool exception from its intended reciprocal obligation. Draft 5 §§0, 2, 7 and 10 allow holders to elect a conditional exception, an additional duty or both. A valid election travels intact with the specified material. Without one, ordinary output rules are unchanged.

**可选条件性附约。** 草案 4 允许移除普通额外许可、忽略未获授权的限制，工具豁免与配套义务可能因此分离。草案 5 第 0、2、7、10 条允许权利人选用条件性豁免、附加义务或两者并用。有效选用的条款须完整随指定材料传递。未选用时普通输出规则不变。

**Two decisions.** A holder’s [election](schedules/election.md) does not establish a user’s contractual assent (§9). The optional [ODS-1.0](schedules/output-disclosure.md) pairs compliant output freedom with an immediate publication promise for violation-period outputs. Sections 8, 12, 18 and 21 address new duties after termination, limits on disclosure, group eligibility and independent users. No grace period or permission to continue generation was added. [Examples](docs/schedule-examples.md) · [Legal risks](docs/research/additional-terms.md)

**两项决定。** 权利人[选用](schedules/election.md)不代表用户已同意合同（第 9 条）。可选的 [ODS-1.0](schedules/output-disclosure.md)将合规产物自由许可与违规期产物立即公开承诺配套。第 8、12、18、21 条协调终止后的新增义务、披露界限、集团资格与独立用户保护。没有新增宽限期或继续生成的权限。[示例](docs/schedule-examples.md) · [法律风险](docs/research/additional-terms.md)

**Adoption:** `LicenseRef-NCRL-1.0-draft.5`. Obtain authority to move to Draft 5; §14 prevents automatic upgrades and retroactive elections. Record the Schedule and its version separately.

**采用标识：** `LicenseRef-NCRL-1.0-draft.5`。须取得切换到草案 5 的权限；第 14 条不允许自动升级或追溯选用。另行记录附约和版本。

## 2026-12-30 · DGPL → NCRL · 1.0 Draft 4 / 草案 4

[NCRL Draft 4 archive / 更名后的草案 4 存档](versions/NCRL-1.0-draft.4/LICENSE) · [中文存档](versions/NCRL-1.0-draft.4/LICENSE.zh-CN.md)

DGPL was renamed **No-Capture Reciprocal License (NCRL)**. The name reflects the two central rules: conduct-based exclusion and reciprocal model publication. The renamed text retained **1.0 Draft 4** with the identifier `LicenseRef-NCRL-1.0-draft.4`. The substantive terms did not change. Existing grants retain their original text and identifier (§14).

DGPL 更名为**反攫取互惠许可证（NCRL）**。新名称体现两项核心规则：按行为排除，以及训练后公开模型的互惠义务。更名后沿用 **1.0 第 4 号草案**，标识符为 `LicenseRef-NCRL-1.0-draft.4`。实质条款不变，既有授权沿用原文本和标识符（第 14 条）。

## 2026-12-29 · DGPL 1.0 Draft 4 / 草案 4

[DGPL Draft 4 archive / 更名前的草案 4 存档](versions/1.0-draft.4/LICENSE) · [中文存档](versions/1.0-draft.4/LICENSE.zh-CN.md) · [Safe harbors and restoration / 安全港与恢复](docs/research/safe-harbors.md)

**No grace period for platform breaches.** Under §§8 and 18(b)(4), even a breach outside training by an operator, a processor acting for it or an affiliate of either triggers immediate group exclusion. No individual reinstatement, silence or pending notice allows continued use. Section 21(d) still protects independent users.

**平台违约不设宽限期。** 依第 8 条和第 18(b)(4) 条，运营者、代其行事的处理方或任一方的关联实体违约，即使与训练无关，也立即触发集团排除。不得以单独恢复、许可人沉默或通知尚未送达为由继续使用。独立用户仍受第 21(d) 条保护。

**Restoration.** Stopping the violation is only the first step. The entire group must complete remediation and maintain publicly verifiable compliance for 30 consecutive days. A new trigger or interruption resets the count. Only the narrow permission to fulfill prior disclosure and notice duties survives. Before the rename, this draft used `LicenseRef-DGPL-1.0-draft.4`.

**恢复授权。** 停止违规只是第一步。全集团须完成整改，并连续 30 日维持可公开核验的合规状态。再次触发排除或核验中断，计时归零。期间仅保留履行既有公开和通知义务必需的有限许可。更名前的草案标识符为 `LicenseRef-DGPL-1.0-draft.4`。

## 2026-12-29 · 1.0 Draft 3 / 草案 3

[Draft 3 archive / 草案 3 存档](versions/1.0-draft.3/LICENSE) · [中文存档](versions/1.0-draft.3/LICENSE.zh-CN.md)

**The user chooses the tool; the provider answers for its processing.** Draft 2 required an uploader to review settings and stop transfers after incompatible changes. That penalized a user who asked for a code review when the platform silently changed its defaults.

**用户选工具，平台对自己的处理行为负责。** 草案 2 要求上传者检查设置，并在条款冲突时停止传输。结果是用户只想让助手审查代码，却可能因平台擅改默认设置而违约。

- **§§2, 8, 18(e), 21(d).** An eligible independent user may use any platform for ordinary work. No audit, opt-out, migration or cure is required. The protection does not cover acting as a proxy for an excluded party, nor does it waive duties for the user's own releases or commissioned training.

  **第 2、8、18(e)、21(d) 条。** 具备资格的独立用户可在任何平台正常工作，无须审查、退出、迁移或补救。代被排除方行事不受此保护；用户自己的分发和委托训练义务不变。

- **§§9, 21(a), (c), (f).** The provider needs its own authority for processing from collection onward. Ordinary service processing does not cover independent reuse. A public download, crawler or intermediary cannot replace the required opt-in for a provider’s training.

  **第 9、21(a)、(c)、(f) 条。** 提供方从收集起就须自行确认处理依据。正常服务权限不包括自行再利用。平台为自身模型训练，不得以公开下载、爬虫或中间人代替所需的主动同意。

- **§§8, 18(c), (f).** Retain the existing deadlines. Immediate group exclusion is followed by 30 consecutive days of verifiable correction before requalification. A first-notice cure under §8 is separate. Neither permits continued training during exclusion.

  **第 8、18(c)、(f) 条。** 保留原有期限。集团立即被排除，全面整改达到可核验状态并持续 30 日后才恢复资格。第 8 条首次通知后的补救另计。两者都不允许在排除期间继续训练。

Draft 3 used `LicenseRef-DGPL-1.0-draft.3` for newly authorized revisions. Section 14 left existing grants unchanged.

草案 3 中，新获授权的修订版本使用 `LicenseRef-DGPL-1.0-draft.3`。依第 14 条，既有授权不自动变更。

## 2026-12-29 · 1.0 Draft 2 / 草案 2

[Draft 2 archive / 草案 2 存档](versions/1.0-draft.2/LICENSE) · [中文存档](versions/1.0-draft.2/LICENSE.zh-CN.md) · [Platform research / 平台调研](docs/research/platforms.md)

**An upload is not an opt-in.** Draft 1 distinguished independent rights but did not address providers that treat an account default as a right to train. Comparing repository grants with AI interaction settings showed that opting out of one channel could leave another active.

**上传不等于主动同意训练。** 草案 1 区分了独立取得的权利，但没有处理服务商将账户默认状态视作训练许可的问题。比对仓库内容授权和 AI 交互设置后发现，退出其中一条渠道不一定关闭另一条。

- **§§2, 7, 10, 19, 21.** General terms, preselected settings, silence and failure to opt out cannot establish DGPL training permission. Platform reuse requires separate, verifiable, prior opt-in. Uploaders cannot grant upstream rights merely by holding an account. Training publication duties remain in force.

  **第 2、7、10、19、21 条。** 通用条款、预选设置、沉默和未退出均不能构成 DGPL 训练授权。平台再利用须事先取得单独、主动、可核验的同意。上传者不能凭账户身份代授上游权利，模型公开义务仍然有效。

- **§18(b)(3), (d), (f).** Running or relying on a default training scheme independently disqualifies the entire group. Proof of a completed run is unnecessary. Correction must cover existing accounts and previously collected material, not just new signups.

  **第 18(b)(3)、(d)、(f) 条。** 实施或依赖默认训练安排可独立触发整个集团同时失去资格，无须证明已有训练完成。整改须覆盖既有账户和已收集的材料，不能只改新用户设置。

- **§21(d)–(e).** Draft 2 required uploaders to check terms and stop incompatible transfers. Draft 3 removed that duty. An outside contract cannot confer DGPL eligibility. Whether it grants separate rights is a question for applicable law.

  **第 21(d)–(e) 条。** 草案 2 要求上传者检查条款、停止不相容的传输。草案 3 已删除这项义务。外部合同不能赋予 DGPL 资格；能否另行产生权利由适用法决定。

**Migration.** Only rights holders with the necessary authority can adopt `LicenseRef-DGPL-1.0-draft.2`. Record the affected revisions. Existing grants do not change automatically (§14).

**迁移。** 仅有相应权限的权利人可采用 `LicenseRef-DGPL-1.0-draft.2`。须记录适用的修订版本。既有授权不会自动变更（第 14 条）。

## 2026-12-29 · 1.0 草案 1 / Draft 1

以下按决策顺序记录第一份草案的形成过程。中间方案没有作为独立版本发布。[草案 1 存档](versions/1.0-draft.1/LICENSE) · [中文存档](versions/1.0-draft.1/LICENSE.zh-CN.md) · [研究依据](docs/research/README.md)

These decisions shaped the first draft. The intermediate proposals were not separate releases. [Draft 1 archive](versions/1.0-draft.1/LICENSE) · [Chinese archive](versions/1.0-draft.1/LICENSE.zh-CN.md) · [Research](docs/research/README.md)

### 网络服务与训练分开 / Separate network service from training

最初考虑在 AGPLv3 后追加模型公开义务。核对原版第 0、2、7、10、13 条后发现两个缺口：私下训练可能没有远程用户，新增限制还可能被移除。改为沿用第 0–17 条结构另拟 DGPL，保留修改版网络源码义务，另以第 19–20 条约束依赖授权的训练复制。既有第三方授权保持独立。

The initial proposal appended a model disclosure duty to AGPLv3. Reviewing §§0, 2, 7, 10 and 13 exposed two gaps: private training may have no remote users, and added restrictions may be removable. DGPL now reworks §§0–17, retains network source access for modified versions, and separately conditions licensed training copies under §§19–20. Existing third-party grants remain independent.

### 从身份名单改为行为判定 / Replace named exclusions with conduct

比较 MITNC 两版后，舍弃具名排除方案。第 18(b)(1) 条把公开作品训练与差别待遇结合起来；第 18(b)(2) 条单独覆盖逾期、缺交、撤回或规避模型公开。不必先证明当事人经营通用模型业务，才能追究一次未履行的 DGPL 公开义务。

Comparing the two MITNC versions led to dropping the proposed named exclusion. Section 18(b)(1) combines training on public works with unequal treatment. Section 18(b)(2) separately addresses missed, incomplete, withdrawn or evaded releases. A failure to release under DGPL does not require proof that the trainer runs a general-purpose model business.

### 从单一法人扩至全部关联实体 / Extend exclusion to every affiliate

若甲建库、乙训练、丙对外提供差别服务，逐个法人判断可能漏掉拆分行为。第 18 条合并判断受控集团的行为，让全部关联实体同时失去新旧副本的授权资格。后来加入者、业务承继方及其集团也纳入；原成员不能靠拆分立即恢复。外部服务商仅在代办范围内被排除，除非其本身即为关联实体。

If A builds a corpus, B trains and C offers unequal access, entity-by-entity screening could miss the split. Section 18 assesses conduct across the controlled group. All affiliates simultaneously lose eligibility for old and new copies. Later affiliates, business successors and their groups are included. A spin-off cannot immediately restore eligibility. Outside providers are covered for delegated acts unless they are themselves affiliates.

### 让公开内容与期限可检验 / Make publication testable

“公开权重”无法处理只有适配器、缺少基座或持续训练不宣布完结的情形。第 20 条改为核对实际模型、训练和推理代码、数据说明与获取方式。规定首次投产等事件优先、持续训练每 30 天公开、无训练的合并与转换也有截止日，并设至少三年可用期。这些期限是草案的政策选择，不是各国法律统一要求。

“Release the weights” left gaps for adapters without bases and training that never formally ends. Section 20 now specifies the actual model, training and inference code, data information and access. First deployment and other triggers take priority, ongoing runs have 30-day publication intervals, merges and conversions have a deadline, and downloads must last at least three years. These are policy choices, not uniform legal requirements.

### 法域核验与冲突修订 / Jurisdictional review and conflict resolution

核对[国际条约](docs/research/international.md)、[美国](docs/research/us.md)、[中国大陆](docs/research/china.md)与[欧盟](docs/research/eu.md)法源后，将版权许可、单独承诺和法定例外分开。补充机器可读保留、隐私审查、定向交付的明确接受记录及部分失效处理。用三个反例检查条款能否同时履行：

Review of [treaties](docs/research/international.md), [U.S.](docs/research/us.md), [mainland Chinese](docs/research/china.md) and [EU](docs/research/eu.md) sources separated copyright permissions, express promises and statutory exceptions. The draft adds machine-readable reservations, privacy review, documented acceptance for directed delivery and partial invalidity rules. Three counterexamples tested whether the duties can coexist:

| 反例 / Counterexample | 处理 / Resolution |
| --- | --- |
| 排除后无法补交，永远无法恢复 / Exclusion makes cure impossible | §§8, 18(d)：只保留履行已有公开和通知义务所需权限。<br>Retain only the permission needed to meet outstanding disclosure and notice duties. |
| 训练材料须明示接受，但公开包不能设门槛 / Assent required, but downloads must be ungated | §§19(b), 20(c)：定向交付先确认，公众下载随附声明和清单。<br>Obtain assent for directed delivery; provide notices and a manifest for public downloads. |
| 原始数据受限却须公开，或以保密为由隐藏基座 / Data privacy conflicts with disclosure, or secrecy hides the base | §§12, 20(a)：受限数据提供足以重建等效数据集的说明；权重和必要基座不能以此替代。<br>Describe how to build an equivalent dataset for restricted inputs; no substitution for weights or required bases. |

第 14 条固定版本。后续修订应另编版本号并保留旧文本；仓库更新不会自动改变已经授出的许可。

Section 14 fixes the version. Future revisions should receive distinct identifiers and preserve earlier texts. Repository updates do not automatically change existing grants.
