---
type: Guide
title: Reorder Management
description: Create and track reorders for linked platform suppliers as they travel to the supplier's store and sync back as purchase orders.
tags:
  - erp-to-erp
  - reorder-management
  - purchases
  - suppliers
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/reorder-management
status: current
audience: User (Pharmacist)
owner: ""
icon: ListOrdered
---

# Reorder Management

ERP to ERP integration works both ways. Just as a linked supplier's sale arrives in your Purchases, a reorder you create for a linked supplier travels to *their* store and appears in their **Sales → Orders**. They bill it, and the bill comes back to you as a purchase order. You never type it in.

Reorders themselves live in **Purchases → Reorder Management**. This page covers what's different when the target supplier is a linked platform supplier. For the reverse direction, see [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders).

Navigate here from the sidebar: **Purchases → Reorder Management**.

![Finding Reorder Management](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/87076f5b-a1bf-4e84-8330-603fa534293c-re-order-managemetn.png)
*Caption: Reorder Management lives under Purchases in the sidebar.*

---

## The Page at a Glance

Everything on the Reorder Management page, from left to right:

| Element | What it does |
| --- | --- |
| **Search bar** | Search across reorders, suppliers, and items. Press `Ctrl` + `/` to jump to it from anywhere |
| **Status chips** | Filter the list by **All Statuses**, **Pending**, **Partially Completed**, **Completed**, or **Cancelled** |
| **All Reorders / Grouped** | Switch between the flat list of reorders and the grouped view |
| **Create Reorder** | Open the Create Reorder Request dialog to generate a new reorder |
| **Found X Reorders** | Shows how many reorders match the current filters |

![Reorder Management](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/cc5f46c1-c62a-4c87-be6c-73f0660a0e30-po.png)
*Caption: Search, status filters, the Grouped toggle, and the Create Reorder button above the reorder list.*

---

## Create a Reorder for a Platform Supplier

Click **Create Reorder** and let MediFlux build the reorder from your reorder strategy, or add items manually:

| Strategy | Reorders when |
| --- | --- |
| **Min Level** | Stock falls below the minimum level you set for the item |
| **Sales Based** | Based on your recent sales history for the item |
| **Zero Negative** | Stock hits zero or goes negative |
| **Shortage Based** | Items on your shortage list. See [Shortages](/docs/erp-to-erp-integration/shortages) for how to record them |

The reorder's strategy is shown under its number in the list (e.g. `RO-2026-005`, *Min Level*).

> **[Note]:** **Using the Shortage Based strategy?** Shortage Based reorders are built from your shortage list: the drugs you've recorded as unavailable. Press `F9` anywhere in MediFlux to record one, or see [Shortages](/docs/erp-to-erp-integration/shortages) for the full flow.

1. **Configure the reorder request**

   The **Create Reorder Request** dialog opens with three options:

   | Option | What it does |
   | --- | --- |
   | **Supplier Mode** | How target suppliers are picked, for example **Auto Supplier Detection (Primary Suppliers)** |
   | **Select Manufacturers** | Optional. Limit the reorder to items from specific manufacturers |
   | **Calculation Strategy** | Which strategy generates the reorder, for example **Minimum Threshold** |

   You can select **multiple strategies** to combine matching items into one reorder. **Reset to Defaults** clears the dialog back to its starting state.

   ![Create Reorder Request](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3aab1022-4f9b-4da4-b7c9-abbf9ab72602-reorder-dialog.png)
   *Caption: Configure supplier mode, manufacturer filters, and calculation strategies.*

2. **Review items and assign suppliers**

   Click **Generate Preview** to open the **Reorder Items Preview & Supplier Allocation** dialog. Here you can:

   * Check every generated item with its **Manufacturer** and **Current Stock**
   * Adjust the **Order Qty** for any item, or remove an item with the delete action
   * Set the **Assigned Supplier** per item from the dropdown. Linked suppliers show a **Platform** badge, so you always know which orders will be sent automatically
   * Use **Bulk Assign** at the top to assign all items to one supplier in a single click
   * See the totals at the top right: **X Products** and **X Total Units**

   ![Reorder Items Preview & Supplier Allocation](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/78536c37-be32-49fd-9259-110e276b5ec1-reorder.png)
   *Caption: Adjust quantities, assign target suppliers, and spot linked suppliers by their Platform badge.*

3. **Save and generate**

   Click **Save & Generate Reorders**. MediFlux creates one reorder per target supplier. Reorders assigned to a **platform supplier are sent to their store automatically** and appear in their **Sales → Orders**. Reorders for local suppliers stay in your list as usual. **Cancel / Edit Config** takes you back to the previous dialog without generating anything.

> **[Note]:** Nothing changes in how you create the reorder. Linking only changes what happens *after*: a reorder for a platform supplier is sent to their store, while a local supplier's reorder stays in yours.

---

## Track the Reorder

Your reorders are listed newest first, with everything you need in one row:

| Column | What it tells you |
| --- | --- |
| **Reorder # & Date** | The reorder number (e.g. `RO-2026-005`) and the strategy that generated it |
| **Target Supplier** | Who the order is for. Linked suppliers show a **Platform** badge |
| **Items & Qty** | Product count, with units *requested*, *sent*, and *pending* (e.g. *15 req · 0 sent, 15 pending*) |
| **Status** | **Pending** until the supplier starts fulfilling, **Partially Completed** when some units are sent, then **Completed**. **Cancelled** if the reorder was cancelled |
| **Purchase Order** | **Awaiting PO** while the supplier hasn't billed it yet, then the linked PO number with its status, e.g. **PO #2026/273 (Accepted)** |

From the row's **actions menu** (`⋮`) you can:

| Action | What it does |
| --- | --- |
| **View Details** | See every item in the reorder |
| **View Invoice (PDF)** | Download the reorder invoice |
| **Mark Completed** | Close the reorder once the stock is received. The purchase order has already synced back, so there's nothing to convert |
| **Cancel Reorder** | Cancel the reorder |
| **Delete Record** | Remove the reorder record |

> **[Note]:** **Local supplier reorders show Convert to Purchase instead.** That's the manual flow, and it's covered in [Reorder Management](/docs/purchases/reorder-management) under Purchases.

![Reorder row actions](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/30872500-022d-40b2-aebb-e82a12d0ff35-rowactions.png)
*Caption: The actions menu on a reorder row: view, complete, convert, cancel, or delete.*

---

## Platform vs Local Suppliers

This is where linking changes your day-to-day:

### Platform Supplier

The reorder is **sent to the supplier's store** and appears in their **Sales → Orders**. The **Items & Qty** column tracks how many units have been sent (e.g. *15 req · 15 sent*), and the **Purchase Order** column shows **Awaiting PO** until the supplier bills it.

Once the supplier creates the sale, the bill syncs back to you as a purchase order. See [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders). When the stock arrives and everything matches, open the actions menu and click **Mark Completed**. There's nothing to convert or type in.

### Local Supplier

The reorder **stays inside your store**. When the stock and bill arrive, open the actions menu and click **Convert to Purchase** to record the purchase yourself, exactly as before linking existed.

---

## What the Supplier Sees

On the supplier's end, your reorder appears in their **Sales → Orders**. They review it and create a sale against your store, with their own payment method and billing settings, like any other sale. That sale then comes back to you as a supplier order to accept.

![Sales → Orders on the supplier's end](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/4022280f-3c0e-4d42-9a4f-7ae6ca0cfdfe-sales-order.png)
*Caption: Your reorder appears in the supplier's Sales → Orders, ready for them to bill.*

> **[Warning]:** Cancelling a reorder on your end doesn't bill anything, but if the supplier has already created a sale for it, that sale still arrives as a supplier order. Reject it from **Purchases → Purchase List → Supplier Orders** and let the supplier know.

---

## FAQs

### What's the difference between reordering from a platform supplier and a local supplier?

For a **platform supplier**, the reorder travels to their store automatically. You just **Mark Completed** once the stock arrives, and the purchase order syncs back. For a **local supplier**, the reorder stays in your store and you **Convert to Purchase** yourself, as before.

### What does Awaiting PO mean on my reorder?

The supplier hasn't billed your reorder yet. Once they create the sale, the Purchase Order column shows the linked PO number and its status, e.g. **PO #2026/273 (Accepted)**.

### Can I combine more than one strategy in a single reorder?

Yes. In the Create Reorder Request dialog, the **Calculation Strategy** field accepts multiple selections, and matching items are combined into one reorder. Each reorder still shows its strategy under its number in the list.

### Which reorder strategy should I use?

**Min Level** for staples that must never run out, **Sales Based** for items that move with demand, **Zero Negative** to catch anything that hits zero, and **Shortage Based** to turn your recorded shortages into orders. You can mix strategies. Each reorder shows its strategy under its number.

### Can I cancel a reorder after sending it?

Yes, from the row's actions menu. But if the supplier has already billed it, that bill still arrives as a supplier order. Reject it from **Purchases → Purchase List → Supplier Orders** and let them know.

---

## Related

* [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) - Accept or reject the bills your linked supplier sends you.
* [Shortages](/docs/erp-to-erp-integration/shortages) - Record unavailable drugs and turn them into reorders.
* [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) - Review updates to linked sales, returns, and credit or debit notes.
