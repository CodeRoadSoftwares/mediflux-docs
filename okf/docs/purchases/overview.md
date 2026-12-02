---
type: Overview
title: Purchases
description: Manage pharmacy purchases in MediFlux. Record purchase bills, manage reorders and shortages, and scan supplier invoices from one central hub.
tags:
  - purchases
  - reorder-management
  - shortages
  - drafts
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/purchases/overview
status: current
audience: User (Pharmacist)
owner: ""
icon: ShoppingCart
---

# Purchases

The **Purchases** section is where every **pharmacy purchase** your store makes from suppliers is recorded and managed in **MediFlux**. From regular purchase bills and reorders to shortages and scanned drafts, MediFlux helps manage procurement and keeps purchases connected to your inventory and supplier ledger.

---

## What You Can Do In Purchases

* **Record purchases:** Log new stock coming in from a supplier, item by item.
* **Manage reorders:** Create and track restock requests using reorder strategies.
* **Record shortages:** Keep unavailable medicines on a list and use them to prepare reorders.
* **Scan and auto-fill bills:** Use the built-in scanner to read supplier invoices and pre-fill purchase details.
* **Recover deleted purchases:** View and restore purchases from Trash.
* **Access saved drafts:** Resume purchase bills that were scanned or saved but not yet finalised.

---

## Navigating The Purchases Section

The **Purchases** section in the left sidebar expands into six pages:

| Page | What it's for |
| --- | --- |
| **Purchase List** | View, search, and manage all your recorded purchases |
| **Add Purchase** | Record a new purchase bill from a supplier |
| **Reorder Management** | Create and track reorders for medicines that need replenishment |
| **Shortages** | Record unavailable medicines and use pending shortages to prepare reorders |
| **Trash** | View and restore deleted purchases |
| **Drafts** | Access saved or scanned purchase drafts that haven't been finalised yet |

![MediFlux Pharmacy Purchases Sidebar Navigation](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/32126322-8121-4ff5-8980-93aa82b78a43-purchases-navbar.png)
*Caption: The Purchases section in the MediFlux sidebar.*

---

## Quick Actions From Anywhere

You don't have to navigate to the Purchases section to add a purchase. The **`+`** button in the top-right corner of any screen gives you instant access:

* **Add Purchase:** start a new purchase bill from anywhere in MediFlux

The **`+`** quick-add menu is available on every screen. Use it whenever you need to quickly start a new purchase without interrupting your current workflow.

![Quick Add Purchase](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/32fd2594-7e82-4fa0-8db9-2b0ac1d3f83d-quick-add-purchase.png)
*Caption: The + button in the top-right corner lets you start a new purchase from any screen.*

---

## Purchase List

The **Purchase List** is your complete purchase record. Each entry shows the purchase number, date and time, the supplier it was billed from, the total item count and amount, and a status tag where applicable, such as **Partial** (partially received) or **Returned**. Some entries also display a challan number alongside the purchase number. You can search by supplier, drug, or challan/invoice number, and filter the list to narrow results. Each purchase can be expanded for more detail or actioned from the row.

![Purchase List](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/2103c87b-e762-451d-8c62-932dcd1b4d0b-purchase-list.png)
*Caption: Complete purchase record with purchase number, supplier, item count, amount, and status tags.*

---

## Add Purchase

The **Add Purchase** page is where you record a new purchase bill. Select the supplier, enter the invoice number and date, then add drugs to the bill either manually or via **Scan** (to auto-read a supplier invoice) or **Import CSV**. Each line item captures details such as type (e.g. Rx), units, HSN code, batch, expiry, quantity, packs, deal, free quantity, cost, trade price, and MRP. Clicking on a drug shows its purchase history and price comparison. The bill auto-calculates the subtotal, discount, tax, final bill amount, and margin. You can save the purchase as a draft or add it directly.

![Add Purchase](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/3eff5dac-b207-4860-b65e-5d26a1311836-add-purchase.png)
*Caption: Record a new purchase bill with manual entry, scan, or CSV import options.*

---

## Trash

The **Trash** page holds purchases that have been deleted. You can search by supplier, drug, or challan number, and reset filters if needed. When no deleted purchases match your search, the page displays an empty state.

![Trash](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/b3865aa8-94ed-4925-8fd2-fb3be8164552-purchase-trash.png)
*Caption: View and restore deleted purchases, with search by supplier, drug, or challan number.*

---

## Drafts

The **Drafts** page holds saved or scanned purchase bills that haven't been finalised yet. Drafts can be filtered by status, **All**, **Awaiting**, **Scanning**, **Completed**, or **Failed**, and each entry shows the draft ID, status, type, source (e.g. **Scan**), number of attached files, and date. This is where purchase bills scanned via the **Add Purchase** page land before they're reviewed and converted into a full purchase entry.

![Drafts](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/07/94d02af7-842a-420e-a969-6e37a57ffdb4-draft.png)
*Caption: Review and finalise scanned or saved purchase bills before converting to full entries.*

---

## Quick Tip

Use the **Scan** option on the Add Purchase page whenever you receive a physical supplier invoice, it saves you from manually typing out every drug, batch, and expiry, and the scanned bill lands in **Drafts** for you to review before finalising.

---

## FAQs

### Where do scanned invoices go before I can review them?

Scanned purchase bills go to Drafts first, tagged with a status like Awaiting, Scanning, Completed, or Failed. Once processed, you can review and convert them into a full purchase entry.

### Can I recover a purchase I deleted by mistake?

Yes, deleted purchases move to Trash, where you can search for them and restore them.

### Does adding a purchase automatically update my supplier ledger?

Yes, every recorded purchase updates both your inventory and the relevant supplier's ledger.

---

## Related

* [Reorder Management](/docs/purchases/reorder-management) - Create reorders, select a supplier, and track fulfillment.
* [Shortages](/docs/purchases/shortages) - Record unavailable drugs and use them to build a reorder.
* [Add Purchase](/docs/purchases/add-purchase) - Record a new purchase bill, scan supplier invoices, or import via CSV.
* [Purchase List](/docs/purchases/purchase-list) - Review all recorded purchases, check status, and search by supplier or drug.
* [Supplier List](/docs/supplier/supplier-list) - Manage your suppliers before recording purchases against them.
* [Drug List](/docs/inventory/drug-list) - Check current stock levels before placing restock orders.
