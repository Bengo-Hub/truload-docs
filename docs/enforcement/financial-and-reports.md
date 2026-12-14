# Financial and Reporting Workflow

## Invoice-to-receipt operating flow

1. Open the prosecution/financial invoice list.
![Prosecution invoicing page](../media/prosecution/prosecution-invoicing.png)
2. Select target invoice and confirm:
   - invoice number
   - amount due
   - status
   - linked case/prosecution record
   ![Settle invoice action](../media/prosecution/prosecution-invoicing-settle-invpoice.png)
3. Start settlement.
![eCitizen payment initiation](../media/prosecution/prosecution-invoicing-ecitizen-payment.png)
4. Choose payment channel (eCitizen/M-PESA or approved alternative channel).
5. Confirm response and wait for final payment success indication.
![Payment success modal](../media/prosecution/payment-success-modal.png)
6. Open receipts and confirm receipt generation.
![Payment receipt](../media/prosecution/payment-receipt.png)
![Receipts page](../media/prosecution/reciepts-page.png)

## M-PESA/eCitizen operator checks

1. Confirm STK push prompt is presented.
![STK push prompt](../media/prosecution/stk-push-mpesa-prompt.jpeg)
2. Confirm user receives phone prompt and authorizes payment.
3. Verify success confirmation in UI.
4. Verify receipt and updated status in invoice/receipt modules.

![STK push confirmation](../media/prosecution/stk-push-mpesa-confirm-message.jpeg)
![eCitizen M-PESA push state](../media/prosecution/ecitizen-mpesa-stk-push.png)

## Dashboard

The dashboard is the landing view after login. It surfaces the station's
daily totals (vehicles weighed, compliant/overloaded split, open cases,
pending invoices) and the shift-level summary for the signed-in operator.
Use it to confirm the shift is active and nothing from the previous shift is
left un-closed before you start capturing new weighings.

![Dashboard](../media/dashboard/dashboard.png)

Typical start-of-shift checks from the dashboard:

1. Confirm your station and shift are shown in the header.
2. Check the "open cases" counter against the handover note; every open case
   should have an owner.
3. Check pending invoices; chase any with a payment retry flag before they
   time out the Pesaflow session.
4. Scan the weighing-hourly chart for any period with zero captures on a
   live lane; that usually means a scale-feed outage.

### Gross and axle overloads

Every weighing records what was overloaded, decided once when the weight is taken:

| Overload type | Meaning |
|---|---|
| Gross | The gross vehicle weight (GVW) is over its limit after tolerance |
| Axle | An axle group is over its limit after tolerance (beyond the operational allowance) while GVW is within its limit |
| Gross and axle | Both |
| None | Nothing over. An axle group over only within the operational allowance stays None |

How the figures are shown depends on the organisation's **overload reporting mode** (Settings, Prosecution):

- **Gross** (default where only the Traffic Act is enforced, for example KURA): the headline "Overloaded" figure counts gross overloads, which is what the Traffic Act charges. Axle overloads with GVW within its limit are shown as a separate, smaller figure.
- **Split** (default where the EAC Act is enforced, for example KeNHA): gross only, axle only, both, and the average axle overload are shown side by side.

The tickets list, dashboard, compliance trend, station performance and every weighing report use the same definition, so their counts agree. Tickets and reports can be filtered by overload type (any, gross, axle, axle only, gross and axle).

The weighing screen applies the same rules before **Take Weight**: the Act's tolerances, the operational allowance and the same overall decision as the saved ticket. A vehicle with GVW within tolerance but one axle group over shows **Axle Overload (GVW within tolerance)**, not Overload.

### Compliance rate

The compliance rate is the share of weighings that are compliant, and what counts as compliant depends on the basis:

| Basis | Compliant means |
|---|---|
| GVW | GVW within its limit. Axle overloads with GVW within its limit count as compliant |
| GVW and axle | Neither a GVW nor an axle group overload |
| Axle | No axle group over its limit beyond the allowance |
| Legal only | Only weighings marked Legal; every warning counts against the rate |

GVW is the default where only the Traffic Act is enforced (KURA). GVW and axle is the default where the EAC Act is enforced (KeNHA). On the tickets page the Compliance Rate card has a switch for the basis, and the dashboard shows the basis beside the rate. When generating a weighing report, **Compliance rate basis** picks the basis; the report prints it next to its rate.

For example, 33 weighings with 7 legal, 5 GVW overloads and 21 axle overloads within GVW give 85% on GVW, 36% on axle, and 21% on GVW and axle or legal only.

### Officer signatures on documents

Weight tickets, invoices, receipts, charge sheets, prohibition orders and load correction memos carry the responsible officer's saved signature on the signature line: the weighing officer, the prosecution officer (or the weighing officer for commercial invoices), and the receiving cashier. An officer without a saved signature is asked once after sign-in; it can be replaced or deleted on the profile page, and documents then print the new one.

Officers who sign in through Codevertex SSO have one signature for every Codevertex system. A signature saved in TruLoad also appears on approvals in the ERP, Treasury, Inventory and Projects, and one saved there prints on TruLoad documents, within five minutes of a change. Accounts that sign in with a TruLoad password (KURA local accounts) keep their signature in TruLoad only, as do drivers and vehicle owners. The link to the SSO account is recorded the next time the officer signs in through SSO.

## Reporting flow

1. Open `Reporting`.
2. Select the report type — daily summary, overload detail, prosecution
   status, finance reconciliation, or shift performance.
3. Apply station/date/module filters. Dates default to the current shift; widen
   the range for end-of-month reports.
4. Validate the totals against the dashboard and the receipts page for the
   same period.
5. Export in PDF for sign-off or CSV for finance reconciliation.

Weighing reports count "Overloaded" as gross (GVW) overloads and add an **Axle Overloads** column. The Axle Load Data Analysis report keeps KURA's template exactly (gross only); in split mode it adds axle overload columns after the template columns. Its status column is decided on gross weight: over the effective limit is "Overloaded and charged", over the legal limit but within tolerance is "Within Permissible Tolerance". Daily rows are East Africa Time calendar days.

![Reporting page](../media/reports/report-page.png)

Common reports and who reads them:

| Report | Primary audience | Frequency |
|---|---|---|
| Daily weighings summary | Station manager | End of each shift |
| Overload / prosecution register | Prosecution officer | Daily |
| Invoice & receipt reconciliation | Finance | Daily / monthly |
| Shift performance | Platform admin | Weekly |
| Compliance certificate log | Closure officer | As needed |

## Reconciliation checklist

- Invoice status is consistent with payment channel callback status.
- Receipt exists for settled invoices and is uniquely referenced.
- Case/prosecution progression aligns with payment completion.
- Outstanding payments are documented and retried per SOP.
