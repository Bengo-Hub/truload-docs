# Case and Prosecution Workflow

## Case register workflow

1. Open `Case Register`.
2. Search using either:
   - **General search** — matches weighing reference or case number
   - **Vehicle Reg** field — dedicated plate-number search; space-normalised so `KCX091X` and `KCX 091X` return the same results
3. Open the case details panel and review:
   - violation context
   - legal references
   - vehicle and operator details
   - yard/hold linkage
4. Add/update notes.
5. Choose next action:
   - escalate to prosecution
   - escalate to case management
   - request special release

![Case register page](../media/caseregister/case-register-page.png)
![Case details](../media/caseregister/case-register-case-details.png)
![Escalate to prosecution](../media/caseregister/case-register-escalate-to-prosecution.png)
![Request special release](../media/caseregister/case-register-request-special-release-approval.png)

## Case management (court/escalation lifecycle)

1. Open `Case Management`.
2. Open target case from queue.
3. Manage legal workflow in sequence:
   - assign parties
   - manage subfiles
   - schedule hearings
   - attach documents
   - track warrants
   - complete closure checklist

![Case management page](../media/casemanagement/case-management-page.png)
![Manage case view](../media/casemanagement/case-management-manage-case.png)
![Schedule hearing](../media/casemanagement/case-management-manage-case-schedule-hearing.png)
![Track warrants](../media/casemanagement/case-management-manage-case-track-warrants.png)
![Closure checklist](../media/casemanagement/case-management-manage-case-closure-checklist.png)

## Prosecution and invoicing workflow

1. Open `Prosecution`.
2. Open prosecution item for the selected case.
3. Validate charges and legal basis.
4. Generate invoice.
5. Initiate settlement via available payment channel.
6. Verify success and downstream receipt generation.

![Prosecution page](../media/prosecution/prosecution-page.png)
![Prosecution invoicing](../media/prosecution/prosecution-invoicing.png)

## Out of court settlement (station level)

When a case is settled at the station instead of going to court, the driver or the owner signs an out of court settlement and the enforcement officer confirms it. This follows the KURA form "Out of court settlement, Driver / Owner" (Traffic Act Cap 403: section 56(1) for the driver, section 55(2) for the owner, both read with section 58(1) and Rule 41(2)).

1. On the case, open the **Prosecution** tab and choose **Out of court settlement**.
2. Pick the **Driver** or **Owner** tab. The form is filled from the case: name, ID or passport, gender, nationality, address, transporter, ticket, vehicle, axles, GVW, legal limit, tolerance, overload, conviction and the fine for that party. Fill anything missing. Missing details are saved back to the driver or owner record; details already on record are never overwritten here.
3. **Party signature.** The party ticks both statements (fine payment, education and awareness) and signs on the pad. If they signed before, their saved signature is shown and can be reused.
4. **Officer confirmation.** The officer signs, or reuses the signature saved on their profile. Confirming numbers the document (prefix `OCS`, set under document numbering).
5. **Preview or download** the PDF. It carries both signatures and the Rule 41(2) fine schedule from the fee table.

A paper form signed by hand can be uploaded instead (PDF, JPG or PNG, up to 10 MB). The upload confirms the settlement.

**Saved signatures.** Each driver, owner and officer has at most one saved signature. It can be reused, replaced, or deleted permanently. Deleting it does not change settlements already signed, because each settlement keeps its own copy. Officers manage theirs under **Profile, My signature**.

**When the owner is not at the station.** The owner usually is not present, so the driver's settlement is enough: once the driver's settlement is confirmed the invoice can be generated. The owner tab stays optional; the owner can sign later at a station or send a signed paper copy, which is uploaded on the owner tab.

**When the driver is the owner.** Tick **The driver is also the vehicle owner** on the driver tab. One settlement then covers both offences: the document carries the driver and owner offence wording and is signed as "Driver and owner", and the owner tab shows that no separate owner settlement is needed.

**Invoice rule.** When **Require signed settlement before invoice** is on (Settings, Prosecution), the invoice can only be generated after at least one settlement on the case (driver or owner) is confirmed. It is on by default where the Traffic Act is enforced and off for EAC enforcement, and each organisation can change it. A confirmed settlement that was not paid can be voided with a reason; a paid one cannot.

| Permission | Allows |
|---|---|
| `prosecution.settlement.create` | Fill the form and capture the party's signature |
| `prosecution.settlement.confirm` | Confirm as officer, upload a signed copy, void |
| `signature.manage` | Replace or delete a driver's or owner's saved signature |

The offence wording for each party can be changed per organisation under Settings, Prosecution; leaving it empty restores the standard wording.
![Settle invoice](../media/prosecution/prosecution-invoicing-settle-invpoice.png)
![eCitizen payment flow](../media/prosecution/prosecution-invoicing-ecitizen-payment.png)

## Joint liability — driver and owner charges

Under the Kenya Traffic Act Cap 403 and the EAC Vehicle Load Control Act, the **registered owner** and the **driver** are jointly and severally liable for overload offences. TruLoad reflects this in how charges are calculated and displayed.

### How charges are calculated

The fee schedule (stored in `AxleFeeSchedules`) gives the **per-party** amount for each overload band:

| What | Formula |
|---|---|
| Per-party fee | Fee band lookup (overload kg × conviction number) |
| Total billed | Per-party fee × 2 (driver + owner) |

The prosecution DTO exposes both values:

| Field | Meaning |
|---|---|
| `perPartyFeeKes` / `perPartyFeeUsd` | Amount each party owes individually |
| `totalFeeKes` / `totalFeeUsd` | Combined liability (what appears on the invoice) |

### Repeat offenders

A vehicle with a prior conviction within 12 months is treated as a second offence. TruLoad selects `convictionNumber = 2` from the fee schedule, which encodes the increased rate (typically 2× the first-offence band under Cap 403). No additional multiplier is applied on top of the band; the fee schedule is the single source of truth.

An organisation can also count the person, not only the vehicle (Settings, Prosecution, repeat offender basis **Vehicle or party**). The driver or owner then counts as a repeat offender when they paid a case in the last 12 months, even in another vehicle. The default stays **Vehicle**.

### Practical example

| Scenario | Per-party fee | Total billed |
|---|---|---|
| First offence, 5 000 kg GVW overload (Cap 403) | KES 5,000 | KES 10,000 |
| Second offence (within 12 months), same overload | KES 10,000 | KES 20,000 |

## Payment and closure handoff

1. Confirm payment success state.
2. Confirm receipt record is created.
3. Return to case flow for memo/reweigh/closure where required.

![Payment success modal](../media/prosecution/payment-success-modal.png)
![Payment receipt](../media/prosecution/payment-receipt.png)
![Receipts page](../media/prosecution/reciepts-page.png)
