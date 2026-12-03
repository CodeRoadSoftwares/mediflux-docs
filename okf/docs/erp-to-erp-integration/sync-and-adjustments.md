---
type: Guide
title: Sync and Adjustments
description: "Keep linked stores in sync: review changes a supplier makes to a sale, and handle returns, credit notes, and debit notes between both stores."
tags:
  - erp-to-erp
  - sync
  - returns
  - credit-notes
  - debit-notes
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/sync-and-adjustments
status: current
audience: User (Pharmacist/Accountant)
owner: ""
icon: RefreshCw
---

# Sync and Adjustments

Linked stores don't drift apart silently. Whenever one side changes a synced transaction (edits a sale, processes a return, issues a credit note), the other side sees a **Sync** action, reviews exactly what changed, and confirms before anything is applied to their own books.

This page covers every kind of adjustment between linked stores: sale updates, returns, credit notes, and debit notes.

---

## How Sync Works

The pattern is always the same, in both directions:

1. One side changes a synced transaction. For example, the supplier edits their sale and deletes a medicine.
2. The other side's record shows a **Sync** action. For you, that's on the order row in **Purchases → Purchase List → Supplier Orders**.
3. Clicking **Sync** opens a **review dialog** listing every difference: *what you have* vs *what the supplier has*.
4. You select the changes and confirm. Only then are your records updated: quantities, costs, MRPs, taxes, and totals.

> **[Note]:** Sync works both ways. If *you* update a purchase that came from a linked supplier, the *supplier's* sale shows the discrepancies on their end, and they review them the same way.

---

## Sync a Sale Update

Say the supplier edits sale `#2026/274` after you've already accepted it, say deleting a medicine or changing a quantity. Here's what you do:

1. **Find the order showing Sync**

   Go to **Purchases → Purchase List → Supplier Orders**. Orders whose underlying sale changed show a **Sync** action in the row.

   ![Sync action on an accepted order](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/01ad7c9d-fb5e-4a35-b7aa-d9b147ae7eb7-sync.png)
   *Caption: A Sync action appears when the supplier's sale no longer matches your purchase.*

2. **Review the discrepancies**

   Click **Sync** to open **Sync Purchase Discrepancies**. Each difference is listed with **You have** vs **Supplier has**, grouped by type. Filter with the **All / Items / Totals** chips or search for a specific item. Select the changes you want to apply.

   If the two sides already match, the dialog simply shows **no discrepancies**. That's a good sign: your books and the supplier's are in agreement, and there's nothing to apply.

   ![Sync Purchase Discrepancies](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/daeee621-3e92-4490-b970-d37c67418a15-sync2.png)
   *Caption: Every difference between your purchase and the supplier's invoice, side by side.*

3. **Confirm and sync**

   Click **Sync Selected**, then **Confirm & Sync**. MediFlux updates item quantities, unit costs, MRPs, discounts, and taxes in your purchase, and recalculates the bill totals and GST (CGST/SGST/IGST) automatically.

   ![Confirm Purchase Synchronization](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3998bcd6-d329-4c03-8809-a2ce94023a41-confirm-sync.png)
   *Caption: Confirming updates your purchase order and inventory records.*

You'll see these discrepancy types in the review dialog:

| Type | What it means |
| --- | --- |
| **Extra in Purchase** | An item in your purchase is no longer in the supplier's invoice. Syncing removes it |
| **Return Adjustment** | The supplier recorded a return you haven't recorded. Syncing creates a supplier credit note and adjusts your purchase |
| **Total Variance** | Your purchase total differs from the supplier's invoice total. Syncing line items recalculates it automatically |
| **Tax Variance** | The GST amounts differ between the two sides |

---

## Returns

Returns on linked transactions always travel through sync, never through manual adjustment.

> **[Warning]:** **No adjusted returns on linked sales:** Sales to linked customers can't have adjusted returns or a direct return amount. Returns are processed as return documents that sync to the other store as credit notes.

**When the supplier returns a sale:**

1. **Supplier processes the return**

   On their end, the supplier opens the sale in **Sales → Sales List** and chooses **Return Sale** from the row's actions menu. The returned bill appears in their **Sales → Returned** section.

   ![Return Sale on the supplier's end](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/a0b3ad0f-bb5b-42ac-8e63-5045f556c289-return-sale.png)
   *Caption: The supplier returns the sale from their Sales List.*

2. **You sync the order**

   On your end, the order in **Supplier Orders** shows **Sync**. The review dialog lists each returned item as a **Return Adjustment**, e.g. *"Supplier has an extra return of 5 units not recorded in your purchase."*

   ![Return adjustments in the sync review](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/78fc3f01-2b52-4884-b20f-195d2acf9171-return_sync.png)
   *Caption: Returned items appear as Return Adjustment discrepancies.*

3. **Confirm to create the Supplier Credit Note**

   **Confirm & Sync** records a **Supplier Credit Note** automatically, adjusts the returned stock out of your purchase, and recalculates taxes and totals. The credit note appears under **Drugs → Billing Notes → Credit Notes** (e.g. `CN/2026005`) against the supplier.

   ![Supplier Credit Note after syncing](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/0b01245f-7be0-4f27-ad93-b2c1f0487c7c-credit-note.png)
   *Caption: The synced credit note in Drugs → Billing Notes → Credit Notes.*

**When you return a purchase:** process the return on your end as usual. When the supplier syncs, a **Customer Credit Note** is created on their end.

> **[Warning]:** **Sync promptly:** If one side never syncs, the pending return document on the other side is **deleted** when they do. If either side syncs only *partially*, the document is **updated** to match. Review and sync adjustments as soon as the Sync action appears, so neither store's books go stale.

---

## Credit Notes

Credit notes follow the same rule as returns:

* **Supplier creates a Customer Credit Note** for a synced sale → when you sync, a **Supplier Credit Note** is created on your end.
* If you don't sync, the supplier's Customer Credit Note is **deleted**; if you sync partially, it's **updated** to match.

---

## Debit Notes

You can raise a debit note against a linked supplier from **Drugs → Create Debit Note**, using either **Create Debit Note** or **Generate Debit Note**. It appears on the supplier's end under **Customer Debit Notes**, where they can:

* **Accept** it: a **Customer Credit Note** is created on their end automatically, or
* **Reject** it: no credit note is created.

Either way, you keep the freedom to credit your own **Supplier Debit Note**.

---

## Summary: Who Does What

| Action | On your end (customer) | On the supplier's end |
| --- | --- | --- |
| Supplier updates the sale | Sync action on the order, review and confirm | - |
| You update the purchase | - | Sync action on the sale, review and confirm |
| Supplier returns the sale | Supplier Credit Note created on sync | Return doc in Sales → Returned |
| You return the purchase | Return recorded with the purchase | Customer Credit Note created on sync |
| Supplier issues a Customer Credit Note | Supplier Credit Note created on sync | Credit note in their books |
| You create a Debit Note | Debit note in your books | Appears in Customer Debit Notes to accept or reject |

---

## FAQs

### When does the Sync action appear?

Whenever the two sides of a linked transaction no longer match: the supplier edited their sale, processed a return, or issued a credit note. You'll see **Sync** on the order row in **Purchases → Purchase List → Supplier Orders**.

### The Sync dialog shows no discrepancies. Is something wrong?

No, that's the ideal outcome. It means your purchase already matches the supplier's invoice exactly, so there's nothing to select or confirm. You can simply close the dialog.

### Will syncing change my stock and purchase records?

Yes, but only after you review and confirm. Syncing updates item quantities, unit costs, MRPs, discounts, and taxes in your purchase, recalculates the totals, and adjusts inventory accordingly.

### What happens if I never sync?

The other side's pending document doesn't wait forever. A return doc or credit note that is never synced gets **deleted**, and one that is partially synced gets **updated** to match. Review syncs promptly so both stores' books stay correct.

### Can I take a direct return or adjust the return amount on a linked sale?

No. Sales to linked customers can't have adjusted returns or a direct return amount. Returns must go through return documents and credit notes that sync between the stores. That's what keeps both ledgers in agreement.

---

## Related

* [ERP to ERP Integration](/docs/erp-to-erp-integration/overview) - Back to the section overview: how linking works, end to end.
* [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) - Accept or reject the bills your linked supplier sends you.
