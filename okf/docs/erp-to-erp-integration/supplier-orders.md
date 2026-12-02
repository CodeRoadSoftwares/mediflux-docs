---
type: Guide
title: Supplier Orders
description: Accept or reject sales bills that linked suppliers create for your store. Accepted supplier orders become purchases automatically.
tags:
  - erp-to-erp
  - supplier-orders
  - purchases
  - sync
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/supplier-orders
status: current
audience: User (Pharmacist)
owner: ""
icon: Truck
---

# Supplier Orders

When a linked supplier creates a sale against your store, you don't have to record it yourself. The bill arrives in your Purchases as a **Supplier Order**, with the items, quantities, rates, and taxes exactly as the supplier billed them. You review it, accept it, and MediFlux creates the purchase for you.

This page is for the buying side of ERP to ERP integration. If you haven't linked a supplier yet, start with [Link a Supplier](/docs/erp-to-erp-integration/link-a-supplier).

---

## Where Supplier Orders Live

Go to **Purchases → Purchase List** and switch to the **Supplier Orders** tab, next to **Purchases (Invoices)**. This tab lists every bill your linked suppliers have sent your store.

![Supplier Orders tab](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/1aed4f0c-e135-4712-9618-d158c1cd888c-purchaseOrder.png)
*Caption: Bills from linked suppliers arrive under Purchases → Purchase List → Supplier Orders.*

Each row shows:

| Column | What it tells you |
| --- | --- |
| **Order # & Date** | The supplier order number (e.g. `PO-2026/274`) and when the supplier created the sale |
| **Supplier** | The linked supplier's name and phone, with a **Platform** badge |
| **Items & Total** | Product count and the bill total as billed by the supplier |
| **Status** | **Pending** (waiting for you) or **Accepted** |
| **Actions** | **Accept** / **Reject** for pending orders, **Sync** for accepted ones |

---

## Accept a Supplier Order

1. **Open the Supplier Orders tab**

   Go to **Purchases → Purchase List → Supplier Orders**. Pending orders show **Reject** and **Accept** buttons right in the row.

2. **Click Accept**

   The **Accept Purchase Order** dialog opens, asking you to record the payment for the order.

   ![Accept Purchase Order](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/55ce2dcb-7ca1-4133-b6d6-84b746f54652-accept-Order.png)
   *Caption: Record the payment method and amount paid while accepting the order.*

3. **Enter payment details**

   * **Payment Method:** how you're paying the supplier (Cash, Card, UPI, Net Banking).
   * **Amount Paid:** the amount you're paying now. The dialog shows the **Total Bill** and what was **Paid in Supplier Sale** so you can match both sides.

4. **Confirm Acceptance**

   Click **Confirm Acceptance**. MediFlux creates a **Purchase** for the order automatically: items, batches, rates, and taxes are carried over from the supplier's bill, and your inventory and supplier ledger update right away.

> **[Note]:** Accepting a supplier order is the whole job. There's no bill to type in, no invoice to scan. The supplier's sale *is* your purchase.

---

## Reject a Supplier Order

If the bill isn't meant for you, or something is wrong with it, click **Reject** on the pending order. The order is dismissed and no purchase is created.

> **[Warning]:** Only reject an order after checking with the supplier. If they correct and re-send the bill, it arrives as a new pending supplier order.

---

## When the Supplier Updates a Sale

Accepted orders aren't frozen. If the supplier edits their sale later (changes a quantity, adds or deletes a medicine), the order row shows a **Sync** action. Clicking it opens a review of exactly what changed before anything is applied to your purchase: what's extra in your purchase, what the totals differ by, and what the tax variance is.

Syncing, returns, and credit or debit notes between linked stores are covered in detail in [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## FAQs

### Where do bills from a linked supplier appear?

Under **Purchases → Purchase List → Supplier Orders**, the tab next to Purchases (Invoices). Pending orders show Accept and Reject right in the row.

### What exactly happens when I accept a supplier order?

MediFlux creates a **Purchase** automatically with the supplier's items, batches, rates, and taxes, records the payment details you entered, and updates your inventory and supplier ledger. No bill entry, no scanning.

### I rejected an order by mistake. What now?

Rejecting only dismisses the order on your end, and no purchase is created. Ask the supplier to re-send the bill, and it arrives as a new pending supplier order.

### The supplier changed the bill after I accepted. Will my purchase change on its own?

No. The order row shows a **Sync** action, and you review every difference (items, totals, taxes) before confirming. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## Related

* [Reorder Management](/docs/erp-to-erp-integration/reorder-management) - Create reorders and send purchase orders to linked suppliers.
* [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) - Review updates to linked sales, returns, and credit or debit notes.
