# No-Capture Reciprocal License (NCRL)

**English** · [简体中文](README.zh-CN.md) · 1.0 — Draft 5

> What you take from the commons, you must give back to the commons.<br>
> 取之于众，必还于众。

**Choose your tools freely. A platform must answer for what it does with your data.** If you rely on NCRL to train a model, you must publish the complete model in editable form, even for internal use.

[License (controlling text)](LICENSE) · [Chinese reference translation](LICENSE.zh-CN.md) · [Delivery and evidence guide](docs/implementation.md)

NCRL is a standalone draft derived from AGPLv3. It keeps the network source requirement and adds training obligations and a conduct-based No Capture rule. Eligible recipients may use, modify, commercialize and redistribute the released model under the same NCRL version. Because eligibility is restricted, NCRL is **source-available** and does not meet [§5 of the Open Source Definition](https://opensource.org/osd).

## Can I still use my repository host or AI assistant?

**Yes, even if the provider is excluded.** Eligible users acting independently may upload, sync, fork, collaborate or ask for assistance. You do not have to audit the platform, opt out, negotiate terms or move your project. A provider's defaults, later policy changes or unauthorized training do not put you in breach (§21(d)).

This protects your choice of tool. Your own redistribution, network service, training or commissioning of training still carries its usual obligations. Deliberately supplying a training corpus to an excluded party is not ordinary use.

## Can a project set conditional terms?

**Yes. No Schedule applies by default.** A rights holder may elect a conditional exception, an additional obligation or both under §7. Without an election, §0 still governs ordinary output: using a tool does not by itself put the result under NCRL. Check for protected material in the result and apply the training rules independently.

1. Complete the [election notice](schedules/election.md) for the specific component, versions, acts, scope and triggers. Include it and the fixed Schedule alongside the unmodified [license](LICENSE). Downstream distributors must preserve both.
2. For contractual promises, obtain and record separate, valid assent **before** the affected acts (§9). Publishing a notice is not assent, and using a tool does not transfer copyright.

The optional [Output Disclosure Schedule (ODS-1.0)](schedules/output-disclosure.md) lets compliant users license specified outputs as they choose without releasing source merely for using the tool. A bound entity that violates NCRL must immediately publish each in-scope output generated during the violation period and its complete Corresponding Source, free of charge, licensing everything it can under this same draft. This includes private, automated and commissioned builds unrelated to the breach, even without tool code. The period runs from the actual violation until cessation, full cure and restoration of both rights and eligibility. Earlier compliant outputs are untouched; recovery does not erase accrued duties.

[Compiler and non-output examples](docs/schedule-examples.md) · [Implementation](docs/implementation.md) · [Enforceability and legal review](docs/research/additional-terms.md)

## Who is eligible?

Section 18 tests conduct across a group, without naming companies. Any one of four grounds excludes the whole group:

1. **Unequal access.** A member uses public third-party works to train, adapt or commission a general-purpose or foundation model. For that model, a related version or a successor, any member then materially restricts lawful research for public users while exempting privileged versions, or offers capabilities to selected users while withholding substantially equivalent capabilities from the public on published, reasonably accessible, nondiscriminatory terms. Section 18(c) provides narrow exceptions, including legal requirements and proportionate safeguards.
2. **Failure to publish.** A member misses a required NCRL release, omits or withdraws required materials, or evades those obligations. This applies to **all model types**. The exceptions above do not apply.
3. **Training by default.** A member runs a platform that claims or enables reuse of third-party content for training by default, or relies on such a default to collect, supply or train on that content. The policy alone can trigger exclusion, even before training and even if individual users can opt out. Merely using the service does not exclude its customers.
4. **Other platform breaches.** A platform operator, its processor acting for it or an affiliate of either exceeds an NCRL grant or breaches an NCRL condition, even unintentionally or outside training.

Parents, subsidiaries and entities under common or contractual control lose permission for existing and future copies together. New affiliates are excluded upon joining. Successors continuing the triggering business and their groups are also excluded. A spin-off does not restore eligibility. Independent contractors are affected only for acts on the group’s behalf. Exclusion determines eligibility, not joint liability.

**The platform and every affiliate must stop using the material under NCRL immediately.** No notice is required. There is no grace period or provisional reinstatement. Only acts strictly necessary for disclosure and notices remain permitted, including for duties arising after termination (§8).

The 30 days start **after full correction is publicly verifiable across the group**, not when the breach stops. A new trigger or interruption resets the count. Rights lost for that conduct return only after 30 uninterrupted days (§18(f)). [How the two 30-day periods work](docs/research/safe-harbors.md)

## Can a platform treat an upload as permission to train?

**No.** Under §21, publishing a repository, accepting general terms, staying silent or leaving a preselected box checked does not authorize training. An eligible platform needs a separate, voluntary, recorded opt-in from those authorized for each affected part **before** collecting it for training. A maintainer cannot authorize reuse of someone else’s work merely by forking it. Opt-in does not waive model publication.

From the first collection or copy requiring NCRL permission, the provider must establish its own eligibility, preserve rights information and separate service copies from training inputs. Ordinary processing is limited to the user's request. A provider cannot borrow a user's license. [Platform duties and independent rights](docs/research/platforms.md)

## What must you publish, and when?

| Scenario | Obligation |
| --- | --- |
| Users interact remotely with a version you modified | Prominently offer every remote user free access to that version’s Corresponding Source (§13). |
| You use the software as a tool on unrelated data, or perform inference, retrieval or evaluation without using those steps to train a model | No model release for that act alone. Other terms still apply (§19). |
| You pretrain, fine-tune or distill a model, including through synthetic examples | Publish before the first production use, sharing outside the training team, remote service or use to start another run, whichever comes first. Internal production counts (§20). |
| The run is experimental, continues for months or ends without deployment | Publish the latest state every 30 days from the first covered update. For a completed, stopped or abandoned run, publish the final state within 30 days of the last parameter update. Earlier triggers still apply (§20). |
| You merge or convert a covered model without training | Publish within 30 days of creation, or sooner if an earlier trigger applies (§20). |

**An API, paper or LoRA adapter alone is insufficient.** Include editable weights, required base weights, code, configuration, a training manifest, all lawfully redistributable training data and enough information to reconstruct a substantially equivalent dataset for the rest. If you cannot lawfully make the required base available, do not start training under NCRL.

Keep downloads free and ungated for at least three years from publication and throughout any longer use, distribution or service by you. When serving a covered model, identify its version and link to its public Model Source (§13).

## Adopt the draft

Use NCRL only for material you have the right to license. Copy [LICENSE](LICENSE) intact, identify covered files, versions and third-party exceptions in a manifest, and add this notice to the relevant files or data cards:

```text
Copyright (c) <year> <rights holder>
SPDX-License-Identifier: LicenseRef-NCRL-1.0-draft.5
Licensed under NCRL 1.0 — Draft 5. See LICENSE, especially sections 7–10 and 18–21.
No platform training permission by default. See LICENSE section 21.
Text and data mining rights reserved, subject to LICENSE and applicable law.
```

This is a [custom license reference](https://github.com/spdx/spdx-spec/blob/v2.3/chapters/SPDX-license-expressions.md), not an AGPL add-on. Do not relicense GPL/AGPL-only code as NCRL or offer an alternative grant that bypasses the conditions.

Use a machine-readable mining reservation on public download endpoints you control (§4). For directed delivery of training inputs, obtain and record express acceptance before transfer (§19). Public model downloads under §20 must remain ungated. See the [delivery and evidence guide](docs/implementation.md).

## Research and history

[Research methods and license comparison](docs/research/README.md) · [Design history](HISTORY.md)

[International treaties](docs/research/international.md) · [United States](docs/research/us.md) · [Mainland China](docs/research/china.md) · [European Union](docs/research/eu.md)

**Enforcement limits.** Lack of NCRL permission does not make every use unlawful. Check statutory exceptions, independent grants and platform terms before alleging infringement or breach. Have counsel in the relevant jurisdictions review §§7–10, 18–21, any proposed Schedule and the delivery process before adoption.
