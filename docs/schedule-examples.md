# Conditional Schedules in practice / 条件性附约示例

Under [NCRL 1.0 — Draft 6 §7](../LICENSE), a rights holder can elect an exception, an additional obligation or both. These examples are fictional. To adopt a Schedule, issue [Part A](../schedules/election.md) with the fixed terms and license. Use Part B only for separate contractual promises.

依据 [NCRL 1.0 第 6 号草案第 7 条](../LICENSE)，权利人可选用豁免、附加义务或两者并用。以下示例均为虚构。实际选用时，须将[选用声明表 A 部分](../schedules/election.md)与固定版本的附约和许可证一并提供。仅涉及独立合同承诺时才用 B 部分。

## Exception only / 仅选豁免

A holder may waive the §13 source offer for a modified demo server while it runs on an isolated test network accessible only to the licensee’s employees. The exception ends at the first external interaction or production use, whichever comes first. It does not affect distribution duties or public model access.

权利人可豁免修改版演示服务器在隔离测试网络中仅供被许可人员工访问期间的第 13 条源码提供义务。首次对外交互或投入生产时，以较早者为准，豁免结束。分发义务和公众获取模型的权利不变。

**Boundary:** an internal test qualifies. A customer preview does not, even on the same network. From the first preview, offer the corresponding source to all remote users. Expiry alone does not turn earlier tests into violations.

**边界：** 内部测试适用；即便仍在同一网络，邀请客户预览也不适用。自首次客户预览起，须向所有远程用户提供对应源码。豁免届满本身不会使先前测试变成违规行为。

## Additional obligation only: completed Part A / 仅选附加义务：A 部分填写示例

The two blocks describe the same election. The full Schedule appears directly below it.

下列中英文文本描述同一次选用，附约全文紧随声明。

```text
Notice RI-01 · issued 2026-12-30 · effective 2027-01-01 00:00 UTC
Cedar Library Foundation, sole rights holder of Cedar Library 5.2
(lib/cedar/), elects Release Identification 1.0 under NCRL §7(b).
License: LicenseRef-NCRL-1.0-draft.6 (attached LICENSE).
Mode: conditional additional obligation supplementing §4.
Scope: each distributor sharing an unchanged 5.2 source package
from the effective time. Private use and other releases are excluded.
Full Schedule below; English controls. No separate contractual promise
or §9 assent process. Issuer: Cedar Library Foundation, notice RI-01
in the 5.2 release.

Release Identification 1.0 — full terms
As a condition of each such distribution, display “Cedar Library 5.2”
beside the package’s copyright notice at delivery. Correct omissions
under §8. No additional continuing duty or exception applies.
```

```text
声明 RI-01 · 2026-12-30 出具 · 2027-01-01 00:00 UTC 生效
Cedar Library Foundation 作为 Cedar Library 5.2（lib/cedar/）的唯一权利人，
依 NCRL 第 7(b) 条选用《发行版标识 1.0》。
基础许可：LicenseRef-NCRL-1.0-draft.6（随附 LICENSE）。
类型：补充第 4 条的条件性附加义务。
范围：自生效时起，每次共享未经修改的 5.2 源码包的分发者。
不适用于私用和其他版本。
附约全文如下，以英文为准。无独立合同承诺，无须另行办理第 9 条同意手续。
出具方：Cedar Library Foundation，见 5.2 发行包内的 RI-01 声明。

发行版标识 1.0 — 全文
作为每次此类分发的许可条件，交付时须在包内著作权声明旁标明
“Cedar Library 5.2”。遗漏按第 8 条补正。无其他存续义务或豁免。
```

**Boundary:** a mirror distributing the unmodified package must keep the election and Schedule and include the version label. A local installation alone does not trigger the label requirement.

**边界：** 镜像站分发未经修改的包时，须保留选用声明和附约，并附上版本标识。仅在本地安装不触发这项标识义务。

## Both / 两者并用

The holder could pair the test server exception above with a requirement to display “Internal test” in the interface during qualifying sessions. Elect and pass on the two terms together (§7(d)). Distributors cannot keep the exception while removing the label requirement. Neither term can waive model release or shift platform duties to users.

权利人也可将上述测试服务器豁免与一项义务配套：在符合条件的会话期间，须在界面标明“内部测试”。两项条款须一并选用和传递（第 7(d) 条）。分发者不能保留豁免却移除标识要求。两者均不能免除模型公开义务或将平台责任转嫁给用户。
