---
type: Overview
title: ERP to ERP Integration
description: Link your store with suppliers who also use MediFlux. Sales bills and purchase orders sync automatically between both stores through ERP to ERP integration, with no manual entry or scanning.
tags:
  - erp-to-erp
  - integration
  - supplier-linking
  - sync
  - purchases
  - sales
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/overview
status: current
audience: User (Pharmacist/Admin)
owner: ""
icon: Link2
---

# ERP to ERP Integration

**ERP to ERP Integration** lets two MediFlux stores work as one connected supply chain. When you link your store with a supplier who also uses MediFlux, the bills they create for you appear directly in your Purchases, and the orders you raise appear directly in their Sales. One transaction, two ledgers, no manual entry, no scanning.

**Supplier linking** is the starting point: you find a supplier on the platform, send a link request, and once they accept, every transaction between your stores stays in sync automatically: bills, updates, returns, and credit notes.

> **Video:** [ERP to ERP Integration walkthrough](https://www.youtube.com/watch?v=nbOUH_9a5x0)

> **[Note]:** **New to linking?** Start with [Link a Supplier](/docs/erp-to-erp-integration/link-a-supplier). It takes under a minute, and the supplier just has to accept your request.

---

## What Linking Does

Once a supplier is linked, everyday transactions flow between both stores automatically:

| When the supplier… | What happens on your end |
| --- | --- |
| Creates a sale against your store | You receive it as a **Supplier Order** in Purchases → Purchase List, ready to **Accept** or **Reject** |
| You accept the order | A **Purchase** is created automatically, with payment details recorded |
| Updates the sale (adds, edits, or deletes an item) | Your purchase shows a **Sync** flag, and you review the exact differences before applying them |
| Processes a return or credit note | The matching **Supplier Credit Note** is created on your end when you sync |

![Supplier Orders in Purchases](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/7f44fea8-1067-4e79-8ecc-f0a5075b93fc-supplier-order.png)
*Caption: Bills from linked suppliers arrive under Purchases → Purchase List → Supplier Orders, ready to accept.*

And in the other direction:

| When you… | What happens on the supplier's end |
| --- | --- |
| Create a reorder for a linked supplier | The order appears in their **Sales → Orders** |
| Return a purchase | A **Customer Credit Note** is created on their end when they sync |
| Create a debit note | It shows up in their **Customer Debit Notes** to accept or reject |

![Orders in the Supplier's Sales](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/4022280f-3c0e-4d42-9a4f-7ae6ca0cfdfe-sales-order.png)
*Caption: Your reorders arrive in the supplier's Sales → Orders under Platform Orders, with live fulfilment status.*

---

## How It Works

From linking to a fully synced purchase in four steps:

1. **Find and link your supplier**

   Suppliers already on MediFlux show an **Available on Platform** badge in your Supplier List. Add or search the supplier, click **Link Supplier**, and confirm. No new supplier profile is created.

2. **The supplier accepts your request**

   Your request appears in the supplier's **Customers → Pending Stores**, where they **Accept** or **Reject** it. Syncing begins the moment they accept, and the badge on your end changes to **Linked Supplier**.

3. **Transact as usual**

   The supplier bills you like any other customer, with their own payment methods and settings. You reorder from them like any other supplier. Everything else happens on its own.

4. **Accept, review, sync**

   Their bills arrive as Supplier Orders you accept in one click. If either side changes a transaction later, the other side reviews the differences and syncs, so nothing changes silently.

![Linking a Supplier](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/514be508-54ef-4c51-9c73-09dbff983117-linksupplier-batch.png)
*Caption: Matching platform suppliers appear right inside the Add New Supplier dialog, with a Link Supplier button on each match.*

---

## Platform Suppliers vs Local Suppliers

Linking changes how reorders work for that supplier. Both supplier types live in the same Supplier List, but the reorder journey is different.

### Platform Suppliers (Linked)

1. **Create and send the reorder**

   Build the reorder as usual in **Purchases → Reorder Management**. The moment you save it, it travels to the supplier's **Sales → Orders** automatically.

2. **The supplier fulfills it**

   The supplier reviews your order and sends the quantities they have. You can watch the status move from **Pending** to **Partial** to **Completed** without a single phone call.

3. **Mark Completed when stock arrives**

   Once the order is fulfilled, simply **Mark Completed**. The purchase order syncs back to you with the supplier's items, batches, rates, and taxes. No manual entry, no scanning.

4. **Returns and adjustments stay in sync**

   Any return or correction flows through the sync review on both sides, so the two ledgers always match. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

### Local Suppliers

1. **Create the reorder**

   Build the reorder the same way in **Purchases → Reorder Management**. It stays inside your store; nothing is sent anywhere.

2. **Review it when you are ready**

   Use the reorder as your working list while you follow up with the supplier by phone or in person, exactly as before.

3. **Convert to Purchase on receiving**

   When the stock arrives, **Convert to Purchase** turns the reorder into a purchase bill in one click. You verify quantities and rates yourself.

4. **Returns are handled manually**

   Returns, shortages, and rate disputes are settled directly with the supplier and recorded on your side only.

You can filter your Supplier List by **Platform Suppliers** and **Local Suppliers**, and badges on each row (**Available on Platform**, **Request Pending**, **Linked Supplier**) always show where a supplier stands. Switching modes is just as easy: **Make Local** unlinks a supplier at any time, and **Make Platform** links a local supplier once they join MediFlux.

![Platform and Local Suppliers in One List](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/6d9e0173-21f0-49fa-b199-127b3ecb5f61-supplier-list.png)
*Caption: Filter chips and status badges make it easy to see which suppliers are linked, pending, or local.*

---

## Before You Begin

Linking is simple, but a few things are worth knowing up front:

* **They Need a MediFlux Store**: The supplier must have their own MediFlux store. Suppliers already on the platform show an Available on Platform badge in your Supplier List.
* **Linking Sends a Request**: Nothing syncs until the supplier accepts. They see your request under Customers → Pending Stores, where they can Accept or Reject it.
* **No Duplicate Profile**: Your existing supplier record is connected to their platform profile. Your purchase history and ledger stay exactly as they were.

![Pending Stores](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3a6edc80-894e-4171-922f-bfec226cf88e-store-request.png)
*Caption: What the supplier sees: your link request waiting in Customers → Pending Stores.*

> **[Warning]:** **Returns work differently for linked sales:** Sales made to linked customers can't have adjusted returns or a direct return amount. Returns on linked transactions are handled through return documents and credit notes that sync between both stores.

---

## FAQs

### My supplier doesn't show the Available on Platform badge. Can I still link them?

No, linking requires the supplier to have their own MediFlux store. If they aren't on the platform yet, they can sign up, and the badge will appear on your Supplier List once their store is live.

### Does linking create a duplicate supplier in my list?

No. Linking connects your *existing* supplier record to their platform profile. The confirmation dialog says it plainly: no new supplier will be created. Your purchase history and ledger stay exactly as they were.

### Where does my link request go, and what if the supplier ignores it?

It lands in the supplier's **Customers → Pending Stores**, with a count badge so it's hard to miss. Until they click **Accept Request**, nothing syncs. If it sits pending, give them a call.

### Do I still need to enter or scan the supplier's bill?

No. Once you accept a Supplier Order, the Purchase is created automatically with the supplier's items, batches, rates, and taxes. That's the whole point: no manual entry, no scanning.

### What if the supplier changes the bill after I've accepted it?

Nothing changes on your end silently. The order shows a **Sync** action, and you review every difference (items, totals, taxes) before confirming. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

### Can I unlink a supplier later?

Yes. Open the supplier's row actions in Supplier List and click **Make Local**. They stay in your list as a local supplier, but transactions stop syncing, so settle any pending syncs first.

---

## Related

* [Link a Supplier](/docs/erp-to-erp-integration/link-a-supplier) - Find a supplier on the MediFlux platform and send a link request.
* [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) - Review supplier sales, accept or reject them, and keep purchases in sync.
* [Reorder Management](/docs/erp-to-erp-integration/reorder-management) - Create, track, and manage reorders for linked suppliers.
* [Shortages](/docs/erp-to-erp-integration/shortages) - Use shortage items to prepare a reorder for a linked supplier.
* [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) - Review updates to linked sales, returns, and credit or debit notes.
