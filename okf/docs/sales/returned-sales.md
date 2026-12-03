---
type: Guide
title: Returned
description: View and manage every returned sale, process refunds, and handle returns on linked platform sales through the ERP to ERP sync flow.
tags:
  - sales
  - returns
  - refunds
  - erp-to-erp
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/sales/returned-sales
status: current
audience: User (Pharmacist/Cashier)
owner: ""
icon: RotateCcw
---

# Returned

The **Returned** page shows a complete record of every sale that has been returned in your pharmacy. Each entry is linked to the original sale and customer, making it easy to track what was returned, when, and how much was credited.

Navigate here from the sidebar: **Sales → Returned**.

![Sales → Returned](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/74c1eff7-aa13-4657-8cb8-86463efedc3a-returned-sales.png)
*Caption: List of returned sales with invoice numbers, customer names, and the purple Returned badge.*

---

## How to Return a Sale

You can initiate a return directly from the **Sales List** without navigating away.

1. **Open the return action**

   In **Sales → Sales List**, click the **three-dot menu (⋮)** on the sale row and select **Return Sale**.

2. **Review the confirmation dialog**

   The dialog shows the customer name, sale number, and the current outstanding balance for the sale, along with a warning that the action cannot be undone.

3. **Confirm the refund details**

   | Field | Description |
   | --- | --- |
   | **Refund Initiated?** | Select **Yes** if you are refunding money to the customer, or **No** if no refund is being given |
   | **Refund Amount (₹)** | The amount being refunded to the customer |
   | **Receipt Number** | Optional receipt or reference number for this return |

4. **Complete the return**

   Click **Return Sale** to confirm, or **Cancel** to go back. A **"Sale returned successfully!"** message appears, the return is recorded on this page, and all drugs from the sale are added back to your inventory automatically.

> **[Warning]:** **Returning a sale cannot be undone.** All drugs in the sale are returned to inventory immediately. Make sure the details are correct before confirming.

---

## Viewing Returned Sales

Use the search bar at the top to search the list, and the **Found X** count above it shows how many returns are recorded.

Each return is displayed as a card showing:

| Detail | Description |
| --- | --- |
| **Invoice number** | The original sale invoice number |
| **Returned badge** | A purple **Returned** tag confirming this sale has been returned |
| **Customer name** | The customer the original sale was made to |
| **Payment method** | Payment method used in the original sale |
| **Date and time** | When the return was processed |
| **Items count** | Number of items in the return |

---

## Expanding a Return

Click the **chevron (▾)** on the right of any return card to expand it and see the full line item breakdown:

| Column | Description |
| --- | --- |
| **SR.** | Serial number |
| **HSN** | HSN code of the drug |
| **Product** | Name of the returned drug |
| **Batch** | Batch number |
| **Expiry** | Expiry date of the batch |
| **QTY** | Quantity returned |
| **MRP** | Maximum Retail Price |
| **Discount (%)** | Discount that was applied |
| **Total** | Total value of the returned item |

The **Grand Total** is shown at the bottom right of the expanded row.

![Expanded return breakdown](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/95c9dfb3-0b74-42f7-a7fa-1eec04228175-pindown.png)
*Caption: The line item breakdown of a returned sale, with the Grand Total at the bottom right.*

---

## Row Action: Print

Clicking the **three-dot menu (⋮)** on any return card gives you one action:

* **Print:** print the return record

![Print a return record](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/503ed749-c396-4fd5-9181-0a10557df4fb-print.png)
*Caption: The row menu on a return card with the Print action.*

---

## Returns on Linked (Platform) Sales

If the sale was made to a **linked customer store** through the ERP to ERP integration, returns work a little differently. Because both sides keep their records in sync, returns on linked sales follow the sync flow instead of manual adjustments.

> **[Warning]:** **Adjusted returns and direct return amounts are not allowed on linked sales.** Any correction must go through the return and sync flow so that both stores end up with matching records.

The round trip works like this:

1. **You create the return**

   As the supplier, return the linked sale from the **Sales List** as usual. The return is recorded here on the **Returned** page.

2. **The customer syncs the update**

   On the customer's side, the change appears as a sync update. When they run **Sync**, the return is flagged as a **Return Adjustment** in the sync summary.

3. **The return converts to a Supplier Credit Note**

   Once synced, the return adjustment becomes a **Supplier Credit Note** in the customer's **Drugs → Billing Notes → Credit Notes**, keeping both ledgers aligned without any manual entry.

For the full walkthrough, including Extra in Purchase, Total Variance, Tax Variance, and Debit Notes, see [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## FAQs

### Can I undo a return?

No. Returning a sale is permanent. The drugs go back into inventory immediately, so double-check the sale number, customer, and refund details in the confirmation dialog before clicking **Return Sale**.

### What happens to inventory when I return a sale?

Every drug in the sale is added back to your stock automatically. You can verify the quantities in **Drugs → Drug List** after the return completes.

### Why can I not adjust the return amount on a sale to a linked customer?

Linked sales are mirrored on the customer store's system. Changing the return amount directly on your side would break that mirror, so MediFlux routes all corrections through the sync flow instead. The customer reviews the change as a **Return Adjustment**, and it settles as a Supplier Credit Note in their records. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

### What is the difference between a return and a credit note?

A **return** reverses the sale and puts the drugs back in stock. A **credit note** is the financial document that formalizes the credit against the customer or supplier ledger. For linked platform sales, the synced return automatically generates the credit note on the customer's side. For regular sales, you can issue one from **Sales → Add Credit Note**.

### Where do I see returns made by my customers to their linked supplier?

If you are the *customer* store returning items against a supplier purchase, the return flows through the sync and appears as a **Debit Note** for the supplier to accept. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) for both sides of that flow.

---

## Related

* [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) - See how returns on linked sales sync and settle as credit notes between stores.
* [Add Credit Note](/docs/sales/add-credit-note) - Issue a credit note against a regular sale to formalize a return for records.
* [Drug List](/docs/inventory/drug-list) - Verify that returned stock was added back to your inventory.
* [Sales List](/docs/sales/sale-list) - View the original sale and check its return status.
