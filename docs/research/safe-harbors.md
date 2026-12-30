# Does a 30-day cure keep the license alive? / 30 日内补救，授权就不中断吗？

2026-12-29 · [NCRL 1.0 — Draft 5, §§8, 18, 21](../../LICENSE) · [Platform defaults / 平台默认授权](platforms.md)

**No. Protect independent users from the outset; do not give a platform 30 more days to train.** MITNC-1.1 distinguishes conduct that never triggers exclusion from two ways to regain rights. Neither cure rule keeps the original grant running throughout a violation.

**不是。应从一开始就保护独立用户，不给平台额外 30 天继续训练。** MITNC-1.1 把本来就不触发排除的行为与两种事后恢复机制分开。两种补救规则都不保证违规期间原授权持续有效。

## What the upstream texts say / 原文核对

We compared the operative clauses by asking who is protected, when rights stop, what starts each clock and which rights return.

逐条核对四个问题：保护谁、何时失权、从哪一天起算、恢复哪些权利。

**Safe harbors.** [MITNC-1.1 §2(b)][mit] identifies circumstances that do not by themselves trigger exclusion. Examples include releasing equivalent unrestricted weights, narrow safeguards and a conditional noncommercial test window of up to 90 consecutive days per model family. That window concerns testing, not remediation.

**安全港。** [MITNC-1.1 第 2(b) 条][mit]列举了本身不触发排除的情形，例如公开等效且不受限的权重、采取特定的有限防护措施，以及符合条件的每个模型家族一次、最多连续 90 天的非商业测试。测试期不是整改期。

**Independent users.** [MITNC-1.1 §2(d)][mit] lets eligible independent users send material to any AI service for their own non-excluded purposes. The service may perform only session inference, transient prompt caching and legally required security and abuse logging for that user. A separate good-faith rule covers dealings absent public announcement, actual knowledge or written notice of exclusion. The service gains no training permission from the submission.

**独立用户。** [MITNC-1.1 第 2(d) 条][mit]允许具备资格的独立用户为自身未被排除的目的，将材料交给任意 AI 服务。服务方仅可为该用户进行会话推理、短暂提示词缓存，以及法律要求的安全与滥用日志记录。另有善意往来规则，适用于未公开宣布对方被排除、且当事人不实际知情也未收到书面通知的情况。提交材料不赋予服务方训练权限。

## Two clocks, different outcomes / 两个 30 日时钟

1. **Individual breach — deadline to fix.** Under [MITNC-1.1 §2(e)][mit], a breach of §1 or §2 terminates the breaching party’s rights. A non-excluded licensee that remedies an unintentional breach within 30 days of written notice is reinstated. Example: a distributor accidentally omits the license, receives written notice on day 0 and fully corrects the omission on day 8. Reinstatement follows correction; the rule does not authorize continued noncompliant distribution until day 30.

   **个体违约——限期补正。** 按 [MITNC-1.1 第 2(e) 条][mit]，违反第 1 条或第 2 条即终止违约方的权利。未被排除者在收到书面通知后 30 日内纠正非故意违约，可恢复授权。例如，分发者误漏许可证，第 0 天收到书面通知，第 8 天彻底补正，此时即可恢复；不能据此继续违规分发到第 30 天。

2. **Group exclusion — time to demonstrate correction.** Under [MITNC-1.1 §2(e)][mit], exclusion takes effect immediately. The group must maintain publicly verifiable correction of **all** triggering conduct for **30 consecutive days**. If exclusion begins on day 0 but verifiable correction begins only on day 8, the earliest return is day 38, assuming no interruption or separate unresolved termination. Prior compliant acts stay compliant; restoration does not erase past claims. Section 2(e) has a distinct exit rule for the limited intermediaries in §2(a)(B).

   **集团排除——持续证明已整改。** 按 [MITNC-1.1 第 2(e) 条][mit]，排除立即生效。集团须纠正**全部**触发行为，并将公众可核验的整改状态维持**连续 30 日**。若第 0 天被排除，第 8 天才开始达到可核验的整改状态，期间未中断且无其他未解除的终止事由，最早第 38 天起恢复。此前合规行为不受追溯影响，既往责任也不因恢复而消失。第 2(e) 条对第 2(a)(B) 项特定中介另设退出规则。

## NCRL: no grace period / NCRL 不设宽限期

**Keep the two tests separate.** [AGPLv3 §8][agpl] provides for automatic termination, provisional reinstatement after violations cease and permanent reinstatement under specified conditions. [NCRL §8][ncrl] retains that structure only for breaches outside group exclusion, and requires full correction even for provisional reinstatement: each licensor’s first notice opens a 30-day route to permanent restoration upon full cure. The separate 60-day period for absence of reasonable notice runs from cessation, not from notice. Unlike MITNC’s individual rule, this first-notice route does not require showing that the error was unintentional.

**保留两套独立判断。** [AGPLv3 第 8 条][agpl]规定自动终止、停止违规后暂时恢复及满足条件后永久恢复。[NCRL 第 8 条][ncrl]仅对不触发集团排除的违约保留该结构，且暂时恢复也须先全面补救。按各许可人分别判断，收到其首次通知后 30 日内全面补救，可永久恢复来自该许可人的授权。另一条路径是停止违规后 60 日内未获合理通知，起点是停止违规，不是收到通知。与 MITNC 的个体补救规则不同，这条首次通知路径不要求证明错误并非故意。

**Protect the user; test the provider.** Under [NCRL §§18 and 21(d)][ncrl], ordinary independent use is not a breach merely because the chosen platform defaults to training. There is nothing for that user to cure. A platform’s own reuse is assessed separately. Section 18(c) limits only §18(b)(1), not default training or missed releases. Group eligibility returns only after §18(f)’s uninterrupted 30-day correction period. Neither a single account’s opt-out nor individual reinstatement under §8 shortens it.

**保护用户，单独审查平台。** 按 [NCRL 第 18 条和第 21(d) 条][ncrl]，独立用户正常使用服务，不会仅因所选平台默认开启训练而违约，用户无须补救。平台自行再利用材料则另行判断。第 18(c) 条仅限定第 18(b)(1) 项，不豁免默认训练或逾期公开。集团须按第 18(f) 条连续维持 30 日整改状态才可恢复资格。单个账户退出或依第 8 条恢复个体授权均不缩短该期限。

**Platform example.** Under [§§8 and 18(b)(4), (d), (f)][ncrl], a platform’s improper retention of service copies triggers immediate group exclusion even without training. Stopping intake on day 0 does not start the clock. If full correction first becomes publicly verifiable on day 8, rights lost for that conduct can return on day 38. If verification lapses on day 20 and resumes on day 23, the earliest return moves to day 53. No affiliate may resume separately. The limited §8 permission covers only what is strictly necessary for required disclosure and notices, including new duties under a surviving §7 agreement. It does not authorize another build.

**平台示例。** 按[第 8 条及第 18(b)(4)、(d)、(f) 条][ncrl]，平台违规留存服务副本，即使没有训练，也立即触发集团排除。第 0 天停止收集并不启动计时。若全组在第 8 天完成整改且首次可由公众核验，因该行为失去的权利最早在第 38 天恢复。若第 20 天核验中断，第 23 天才恢复可核验状态，最早恢复日就变为第 53 天。任何关联实体均不能单独提前恢复。第 8 条仅保留履行公开和通知义务所严格必需的权限，含第 7 条存续协议下新产生的义务，不允许重新构建。

[mit]: https://raw.githubusercontent.com/the-shop/mitnc/8dea197056e82416279401cd7223d6ff8ad0f198/LICENSE
[agpl]: https://spdx.org/licenses/AGPL-3.0-only.html
[ncrl]: ../../LICENSE
