# No-Capture Reciprocal License (NCRL)

**English** · [简体中文](README.zh-CN.md) · 1.0 — Draft 12

> What you take from the commons, you must give back to the commons.<br>
> 取之于众，必还于众。

**Choose your tools freely. A platform must answer for what it does with your data.** A closed model can assist with an NCRL project. Inference alone does not trigger a weight release; training under NCRL carries reciprocal duties.

[License (controlling text)](LICENSE) · [Chinese reference translation](LICENSE.zh-CN.md) · [Delivery and evidence guide](docs/implementation.md)

NCRL is a standalone draft derived from AGPLv3. It keeps the network source requirement and adds training obligations and a conduct-based No Capture rule. Eligible recipients may use, modify, commercialize and redistribute the released model under the same NCRL version. Because eligibility is restricted, NCRL is **source-available** and does not meet [§5 of the Open Source Definition](https://opensource.org/osd).

## Can an independent model stay closed?

> Closed source is a choice. Reciprocity is the price of building upon the commons.<br>
> 闭源是自由选择，互惠是利用公共成果的代价。

**Yes.** The independent model safe harbor (§19(d)) applies version by version. An independently trained model can remain proprietary when it answers requests or retrieves project context without learning from it. Common ownership, shared infrastructure or hosting on the same platform does not extend one model’s release duty to another. Group exclusion affects permission to use NCRL material, not which models must be published.

For example, **Model A** proposes a patch to an NCRL project. With the required permissions, the provider uses the accepted patch and related test feedback to train **Model B** under NCRL. B must be released with its Model Source, even if used only internally. A does not have to be released merely for answering the request. An unrelated **Model C** in the same group can also stay closed.

The safe harbor does not cover a model that is itself Covered Material or a result covered by §19(c), including through merging, distillation or synthetic training inputs. If B requires A’s weights as its base, those weights must be available under compatible terms (§20(a)). That does not relicense A. If you cannot meet this requirement, do not start that training under NCRL (§12).

## Can I still use my repository host or AI assistant?

**Yes, even if the provider is excluded.** Eligible users acting independently may upload, sync, fork, collaborate or ask for assistance. You do not have to audit the platform, opt out, negotiate terms or move your project. A provider's defaults, later policy changes or unauthorized training do not put you in breach (§21(d)).

This protects your choice of tool. Your own redistribution, network service, training or commissioning of training still carries its usual obligations. Deliberately supplying a training corpus to an excluded party is not ordinary use.

## Can we prototype without publishing every revision?

> Make adoption easy, contribution natural, and capture costly.<br>
> 让采用变得容易，让回馈成为自然，让攫取付出代价。

**Yes. What matters is the role of the modified version, not the number of runs.** Internal commercial R&D can include feasibility studies, prototyping, debugging and validation. Under §22(a)–(b), distinguish these cases:

- **Testing the tool.** Running a modified compiler 1,000 times in a continuous integration (CI) job solely to compare its correctness or speed does not trigger §22. Neither does a temporary trial to explore a design.
- **Relying on the tool.** When the team depends on that compiler for routine builds or release checks, this is Routine Operational Adoption. Unless §7(e) applies, publish its complete Corresponding Source **before the first run in that role**, even if testing continues and the product never ships.
- **Adopting a result.** Suppose you tested 50 revisions without adopting any as a routine tool. If revision 37 alone produced the design you commit to volume production, publish that version’s source before the handoff. You need not publish the other 49 revisions or the independent design itself.

Duration, headcount and automation do not settle the question. A live commercial service still triggers §22, and distribution, remote interaction and model training have independent requirements even during development.

## Can a project set conditional terms?

**Yes. No Schedule applies by default.** Under §7, rights holders can elect a conditional exception, an additional obligation or both. For example, a project can waive the network source offer for an isolated test server or require a version notice in distributed source packages.

Under §7(e), all necessary rights holders can expressly waive §22 publication for specified versions used solely in the licensee’s own internal operations. List the eligible users, operations, conditions and duration. Contractors must be expressly included and meet §2. This exception cannot cover external commercial services, volume production or final delivery. It does not waive distribution, network, training or platform duties. Publish before continuing after expiry or moving to a non-exempt use.

1. Complete the [election notice](schedules/election.md) for the component, versions, acts, scope and triggers. Distribute the notice and fixed Schedule with the [license](LICENSE). Downstream distributors must preserve both.
2. License conditions apply when you rely on the grant. Contractual promises need their own valid, provable assent (§9), not necessarily a separate document. A download or automated build alone is not assent.

[Schedule examples](docs/schedule-examples.md) · [Implementation](docs/implementation.md) · [Enforceability and legal review](docs/research/additional-terms.md)

## When does a breach affect the whole group?

**An isolated mistake normally affects only the party and Work involved (§8).** If a distributor accidentally omits a required notice or a team inadvertently misses a §22 source release, the party in breach must immediately stop using the affected Work and its modifications under NCRL. It must fully cure before any reinstatement. This alone does not exclude affiliates or terminate rights in unrelated projects. Knowingly continuing unauthorized use can trigger group exclusion.

**Group exclusion requires one of five grounds (§18(b)).** The same tests apply to platforms and other organizations:

1. **Unequal access.** A member uses public third-party works to train, adapt or commission a general-purpose or foundation model. For that model, a related version or a successor, any member then materially restricts lawful research for public users while exempting privileged versions, or offers capabilities to selected users while withholding substantially equivalent capabilities from the public on published, reasonably accessible, nondiscriminatory terms. Section 18(c) provides narrow exceptions, including legal requirements and proportionate safeguards.
2. **Failure to release a model.** A member misses a required model release, omits or withdraws required Model Source, or evades those duties (§§19–20). An isolated accidental notice error that does not impair access or use is not enough.
3. **Training by default.** A member runs a platform that claims or enables reuse of third-party content for training by default, or relies on such a default to collect, supply or train on that content. The policy alone can trigger exclusion, even before training and even if individual users can opt out. Merely using the service does not exclude its customers.
4. **Unauthorized training or reuse.** A member trains, commissions training, supplies training inputs or engages in Platform Reuse without the required permissions, acceptance or opt-ins (§§19–21). This includes unauthorized reuse of Covered Interaction Data.
5. **Deliberate or systematic evasion.** Examples include knowingly refusing to supply source, systematically withholding it, concealing data provenance, routing work through affiliates to evade obligations, or passing off production as testing.

Parents, subsidiaries and entities under common or contractual control lose permission for existing and future copies together. New affiliates are excluded upon joining. Successors continuing the triggering business and their groups are also excluded. A spin-off does not restore eligibility. Independent contractors are affected only for acts on the group’s behalf. Exclusion determines eligibility, not joint liability.

**An excluded group must immediately stop all uses that depend on NCRL, across all Works.** No notice is required. There is no grace period or provisional reinstatement. Only acts strictly necessary for required disclosures, notices and data remediation remain permitted (§8).

The 30 days start only when **full correction is publicly verifiable across the group**. Stopping use alone does not start the clock. A new trigger or interruption resets the count. Rights lost for that conduct return only after 30 uninterrupted days (§18(f)). This waiting period does not apply to an ordinary §8 breach. [How the two 30-day periods work](docs/research/safe-harbors.md)

## Can a platform treat an upload as permission to train?

**No.** Under §21, publishing a repository, accepting general terms, staying silent or leaving a preselected box checked does not authorize training. An eligible platform needs a separate, voluntary, recorded opt-in from those authorized for each affected part **before** collecting it for training. A maintainer cannot authorize reuse of someone else’s work merely by forking it. Opt-in does not waive model publication.

For private interactions, the provider also needs each contributing user’s separate opt-in. A user’s consent cannot replace project permissions, or vice versa. Only the portions traceable to the work count as Covered Interaction Data, not the entire chat (§0). Providers must keep service copies separate from training inputs and exclude data they cannot clear (§21(g)). [Platform duties and independent rights](docs/research/platforms.md)

## What must you publish, and when?

| Scenario | Obligation |
| --- | --- |
| Users interact remotely with a version you modified | Prominently offer every remote user free access to that version’s Corresponding Source (§13). |
| You rely on a modified version in a routine workflow (including R&D), provide a live commercial service with it, or commit the version or its direct result to volume production or final delivery | Publish the complete Corresponding Source of each adopted version under the same NCRL draft **before** its first non-exempt Productive Use. Keep it freely available throughout use and for at least three years from the later of that first use and complete publication (§22). |
| You use the software as a tool on unrelated data, or perform inference, retrieval or evaluation without using those steps to train a model | No model release for that act alone. Other terms still apply (§19). |
| You train, fine-tune or distill a model under §19, including through synthetic examples | Publish before the first production use, sharing outside the training team, remote service or use to start another run, whichever comes first. Internal production counts (§20). |
| A covered training run is experimental, continues for months or ends without deployment | Publish the latest state every 30 days from the first covered update. For a completed, stopped or abandoned run, publish the final state within 30 days of the last parameter update. Earlier triggers still apply (§20). |
| You merge or convert a covered model without training | Publish within 30 days of creation, or sooner if an earlier trigger applies (§20). |

**An API, paper or LoRA adapter alone is insufficient.** For covered models, include editable weights, required base weights, code, configuration, a training manifest and all redistributable data subject to §20(d). Keep private conversations and confidential information out of public releases. Provide safe descriptions and lawful substitutes sufficient to reconstruct a substantially equivalent dataset.

Keep model downloads free and ungated for at least three years from publication and throughout any longer use, distribution or service by you. When serving a covered model, identify its version and link to its public Model Source (§13).

## Adopt the draft

Use NCRL only for material you have the right to license. Copy [LICENSE](LICENSE) intact, identify covered files, versions and third-party exceptions in a manifest, and add this notice to the relevant files or data cards:

```text
Copyright (c) <year> <rights holder>
SPDX-License-Identifier: LicenseRef-NCRL-1.0-draft.12
Licensed under NCRL 1.0 — Draft 12. See LICENSE, especially sections 7–10 and 18–22.
No platform training permission by default. See LICENSE section 21.
Text and data mining rights reserved, subject to LICENSE and applicable law.
```

This is a [custom license reference](https://github.com/spdx/spdx-spec/blob/v2.3/chapters/SPDX-license-expressions.md), not an AGPL add-on. Do not relicense GPL/AGPL-only code as NCRL or offer an alternative grant that bypasses the conditions.

Use a machine-readable mining reservation on public download endpoints you control (§4). For directed delivery of training inputs, obtain and record express acceptance before transfer (§19). Downloads under §§20 and 22 must remain ungated.

The [delivery guide](docs/implementation.md) and [election form](schedules/election.md) use Draft 6. For a new Draft 12 election, use the identifier above and the current [license](LICENSE); earlier grants do not automatically change (§14).

## Research and history

[Research methods and license comparison](docs/research/README.md) · [Design history](HISTORY.md)

[International treaties](docs/research/international.md) · [United States](docs/research/us.md) · [Mainland China](docs/research/china.md) · [European Union](docs/research/eu.md)

**Enforcement limits.** Lack of NCRL permission does not make every use unlawful. Check statutory exceptions, independent grants and platform terms before alleging infringement or breach. Have counsel in the relevant jurisdictions review §§7–10, 18–22, any proposed Schedule and the delivery process before adoption.
