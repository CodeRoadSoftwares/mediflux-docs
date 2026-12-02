---
type: Guide
title: Reorder Management
description: Create, track, and fulfil reorders with minimum level, sales based, zero negative, and shortage based strategies, for both platform and local suppliers.
tags:
  - purchases
  - reorder-management
  - inventory
  - restock
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/purchases/reorder-management
status: current
audience: User (Pharmacist)
owner: ""
icon: Repeat
---

# Reorder Management

**Reorder Management** is where restocking stops being guesswork. MediFlux watches your stock and sales, suggests what to reorder and how much, and lets you send those orders to suppliers, all from one page.

Navigate here from the sidebar: **Purchases → Reorder Management**.

![Reorder Management](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/6f036938-ee6b-421a-9de1-f37c255fb185-purchase-reorder.png)
*Caption: Find Reorder Management under Purchases in the sidebar. The page lists every reorder with its strategy, supplier, quantities, and status.*

---

## The Page at a Glance

| Option | What it does |
| --- | --- |
| **Search** | Search across reorders, suppliers, and items. Press `Ctrl + /` to jump to it |
| **Status chips** | Filter the list: **All Statuses**, **Pending**, **Partially Completed**, **Completed**, **Cancelled** |
| **All Reorders / Grouped** | Switch between the flat list and the grouped view |
| **Create Reorder** | Start a new reorder |
| **Found counter** | Shows how many reorders match the current filters, e.g. **Found 10 Reorders** |

![Reorder Management](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/d1d5c67f-67d7-4878-b827-37df64b99fc6-reorder-filterchips.png)
*Caption: Every reorder with its strategy, target supplier, quantities, status, and linked purchase order.*

| Status | What it means |
| --- | --- |
| **Pending** | Created but not yet fulfilled |
| **Partially Completed** | Some items received or sent, rest still open |
| **Completed** | Fully fulfilled and closed |
| **Cancelled** | Called off before fulfilment |

Each row shows:

| Column | What it tells you |
| --- | --- |
| **Reorder # & Date** | The reorder number (e.g. `RO-2026-009`), its date, and the strategy that generated it |
| **Target Supplier** | Who the order is for. Linked suppliers show a **Platform** badge; rows with no supplier yet show *Unassigned Supplier* |
| **Items & Qty** | Product count, with units *requested*, *sent*, and *pending* |
| **Status** | Pending, Partially Completed, Completed, or Cancelled |
| **Purchase Order** | **Awaiting PO** while a platform supplier hasn't billed it yet, then the linked PO with its status, e.g. **PO #2026/273 (Accepted)** |

![Reorder row columns](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/d7107b46-c78b-42d3-8d0c-4d3ab2f2a3a5-reorder-columns.png)
*Caption: Each reorder row shows its number and strategy, target supplier, item quantities, status, and linked purchase order.*

---

## Creating a Reorder

Click **Create Reorder** and pick a strategy, or let MediFlux generate suggestions on its own:

| Strategy | Reorders when |
| --- | --- |
| **Min Level** | Stock falls below the minimum level you set for the item |
| **Sales Based** | Based on your recent sales history for the item |
| **Zero Negative** | Stock hits zero or goes negative |
| **Shortage Based** | Items sit on your shortage list. See [Shortages](/docs/purchases/shortages) |

1. **Configure the reorder**

   The **Create Reorder Request** dialog opens. Pick the supplier mode and calculation strategy, optionally narrow down to specific manufacturers, and click **Generate Preview**.

   ![Create Reorder Request](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/9e356dc4-48c3-49e0-a4f1-875978a4f9b3-create-reorder.png)
   *Caption: Choose the supplier mode and calculation strategy, then generate a preview.*

2. **Review the generated items**

   The **Reorder Items Preview & Supplier Allocation** dialog shows each medicine with its manufacturer, current stock, and suggested **Order Qty**, with total products and units counted at the top. Adjust quantities, or remove a row entirely.

   ![Reorder Items Preview & Supplier Allocation](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/e8ba390b-1bad-40ba-87a5-f03fcbf9e985-review-preview.png)
   *Caption: Review items, adjust quantities, and assign target suppliers before generating orders.*

3. **Assign suppliers and save**

   Pick an **Assigned Supplier** per row, or use **Bulk Assign** to assign everything to one supplier at once. Platform suppliers show a **Platform** badge in the dropdown. Click **Save & Generate Reorders** and MediFlux creates one reorder per supplier.

---

## Fulfilling a Reorder (Local Suppliers)

For local suppliers, the reorder stays inside your store as a working record: what you ordered, from whom, and how much is still pending. Even without any syncing, this makes it a clean way to keep procurement records straight.

When the stock and bill arrive, open the row's actions menu and click **Convert to Purchase** to record the bill. If you receive stock without a bill to record, **Mark Completed** closes the reorder instead.

### Reorder Actions

Open the row's **actions menu** (`⋮`) for:

| Action | What it does |
| --- | --- |
| **View Details** | See every item in the reorder |
| **View Invoice (PDF)** | Download the reorder invoice |
| **Convert to Purchase** | Turn the reorder into a purchase bill yourself |
| **Mark Completed** | Close the reorder once stock is received |
| **Cancel Reorder** | Cancel the reorder |
| **Delete Record** | Remove the reorder record |

![Local supplier reorder actions](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/6eef150a-291f-4641-9890-31ddf0268d22-reorder-actions.png)
*Caption: The actions menu on a local supplier reorder, including Convert to Purchase.*

> **[Note]:** **Convert to Purchase** only appears for local suppliers. Platform supplier reorders don't show it, because the purchase arrives through sync instead.

---

## Reorders for Platform Suppliers

If the target supplier is a linked **platform supplier**, the reorder is sent to their store automatically, their bill syncs back to you as a purchase order, and the row shows **Awaiting PO** until they bill it. When the stock arrives, you simply **Mark Completed**.

> **[Note]:** **The full platform flow lives in ERP to ERP:** Sending, tracking, what the supplier sees, and what happens when either side changes the transaction afterwards: all covered in the ERP to ERP Integration section. See [Reorder Management](/docs/erp-to-erp-integration/reorder-management) and [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## FAQs

### Which reorder strategy should I pick?

**Min Level** for staples that must never run out, **Sales Based** for items that move with demand, **Zero Negative** to catch anything that hits zero, and **Shortage Based** to turn recorded shortages into orders. You can mix strategies, and each reorder shows its strategy under its number.

### Can I edit the items or quantities before the reorder goes out?

Yes. The Reorder Items Preview & Supplier Allocation dialog lets you change order quantities, remove items, and assign or reassign suppliers before you click **Save & Generate Reorders**.

### What does Awaiting PO mean on a reorder?

The linked platform supplier hasn't billed your reorder yet. Once they create the sale, the Purchase Order column shows the linked PO number and its status.

### Can I use reorders without linking any supplier?

Absolutely. For local suppliers, reorders are a clean way to plan procurement and keep records of what's been ordered and what's still pending, then **Convert to Purchase** when the stock arrives.

### What happens if a linked supplier changes the bill after I accepted it?

Your purchase shows a **Sync** action, and you review every difference before confirming. The same applies in reverse if you change the purchase. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## Related

* [Reorder Management (ERP to ERP)](/docs/erp-to-erp-integration/reorder-management) - The full platform supplier flow, from reorder to synced purchase order.
* [Shortages](/docs/purchases/shortages) - Record unavailable drugs and turn them into reorders.
