---
type: Guide
title: Orders
description: Review and fulfill incoming orders from linked customer stores (Platform Orders) and from your shared catalog links (Catalog Orders), all in one place.
tags:
  - sales
  - orders
  - platform-orders
  - catalog-orders
  - erp-to-erp
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/sales/orders
status: current
audience: User (Pharmacist/Cashier)
owner: ""
icon: ClipboardList
---

# Orders

The **Orders** page is where every incoming order request reaches you in **MediFlux**. It brings two order channels together under one screen:

* **Platform Orders:** reorders sent by customer stores that are linked to you through the ERP to ERP integration
* **Catalog Orders:** orders placed by recipients through a catalog link you shared from **Drugs → Catalog Share**

Navigate here from the sidebar: **Sales → Orders**.

![Orders in the sidebar](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/35fc445c-fc82-4464-ad44-06a99eea543c-sales-orders.png)
*Caption: Find Orders under Sales in the sidebar.*

---

## Platform Orders and Catalog Orders

The toggle at the top right of the page switches between the two order channels:

| Channel | Where the order comes from |
| --- | --- |
| **Platform Orders** | A linked customer store creates a reorder in **Purchases → Reorder Management** and sends it to you. It appears here instantly. |
| **Catalog Orders** | Someone opens a catalog link you shared, adds products to their cart, and places an order from the public catalog page. |

Both channels land on the same page, so you never have to check two places for incoming demand.

![Sales → Orders](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/5335fad9-54bf-435b-a5f0-b54346ebd683-orders.png)
*Caption: Incoming orders with the Platform Orders / Catalog Orders toggle, status chips, and reorder rows.*

---

## Platform Orders

Platform Orders are reorders sent by your **linked customer stores**. When a customer creates a reorder against you and saves it, the order arrives here automatically. No calls, no WhatsApp messages, no manual entry.

> **[Note]:** **This is the supplier side of ERP to ERP Integration.** If you are the store *sending* orders to a supplier, see [Reorder Management](/docs/erp-to-erp-integration/reorder-management). For the customer-side view of accepted orders, see [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders).

### The Platform Orders List

Search across brands, salts, drug classes, or manufacturers with the search bar, and use the status chips to filter the list:

| Chip | Shows |
| --- | --- |
| **All** | Every platform order, regardless of status |
| **Pending** | Orders you have received but not started fulfilling |
| **Completed** | Orders that are fully fulfilled |
| **Cancelled** | Orders that were cancelled |

The **Found X Reorders** counter above the table shows how many orders match the current filter.

![Platform Orders filters](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/7a2e812e-8900-43f6-9cb3-d2754c7c3d19-sales-order-filters.png)
*Caption: Search bar, status chips, and the Found counter on the Platform Orders list.*

### Reading the Table

| Column | Description |
| --- | --- |
| **REORDER #** | The reorder number, for example **#RO-2026-039** |
| **ORDERING STORE** | The linked customer store that sent the order |
| **CREATED DATE** | When the customer created and sent the reorder |
| **STATUS** | **Pending**, **Partial**, **Completed**, or **Cancelled** |
| **ITEMS & QUANTITIES** | A fulfilment summary, for example *"4 Products (4 req), 0 sent • 4 pend"* |
| **ACTIONS** | The ⋮ menu with order actions |

The **Items & Quantities** column is your at-a-glance progress bar: it shows how many products were requested, how many units you have sent, and how many are still pending. An order that is partly fulfilled shows the **Partial** status until everything is sent.

### Order Actions

Open the row's **⋮** menu for:

| Action | What it does |
| --- | --- |
| **View Details** | See every item in the order with requested quantities |
| **View Invoice (PDF)** | Download the order invoice |
| **Create Sale** | Fulfill the order by converting it into a sale |
| **Reject Order** | Decline the order |

![Platform order actions](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/ce8334ce-eab0-4a5b-b039-fcc9f4202c37-view-actions.png)
*Caption: The actions menu on a platform order: View Details, View Invoice (PDF), Create Sale, and Reject Order.*

### Fulfilling a Platform Order

1. **Open the order**

   Click **View Details** from the row's ⋮ menu to see the full item list with requested quantities.

2. **Create the sale**

   Check the requested drugs against your stock, then click **Create Sale** to turn the order into a sale. You can send the full order or fulfill it partially; the status updates to **Partial** until all items are sent. If you can't fulfill the order at all, use **Reject Order** instead.

3. **Order updates on both sides**

   Once accepted, the order becomes a **Platform Sale** in your records, and the ordering store sees it under **Purchases → Purchase List → Supplier Orders**, where they accept it against their bill. Payment details are captured on the customer's side when they accept.

For the complete round trip, including payment capture, sync, returns, and adjustments between the two stores, see [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## Catalog Orders

Catalog Orders come from your **shared catalog links**. When you share a catalog link from **Drugs → Catalog Share**, recipients see a public storefront-style page with your products, add items to a cart, and place an order by filling in:

| Field | Description |
| --- | --- |
| **Store Name** | The recipient's store name |
| **Email** | Contact email |
| **Phone Number** | Contact number |
| **State, City, Pincode** | Delivery location |
| **Order Priority** | **Low**, **Medium**, or **High**, set by the recipient |
| **Selected Products** | The cart items with quantities |

Every placed order lands under the **Catalog Orders** toggle, where you can review the details and **accept or reject** it.

### The Catalog Orders List

Search across stores and drugs with the search bar, and filter by status:

| Chip | Shows |
| --- | --- |
| **Pending** | Orders waiting for your review |
| **Accepted** | Orders you have accepted |
| **Rejected** | Orders you have rejected |

| Column | Description |
| --- | --- |
| **Order Details** | The order reference and its status, for example **#fbb Pending** |
| **Store** | The store that placed the order, with the order date |
| **Items** | How many items the order contains |
| **Actions** | Review the order, then accept or reject it |

![Catalog Orders](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/753e2e94-5104-4d57-affa-35839d62d223-catalog-orders.png)
*Caption: The Catalog Orders view with Pending, Rejected, and Accepted chips and the incoming order rows.*

> **[Note]:** **To start receiving catalog orders**, create a share link first. Links can be time-limited (30 minutes to 1 month) and can show or hide MRP. See [Catalog Share](/docs/inventory/catalog-share) for the full setup.

---

## FAQs

### What is the difference between Platform Orders and Catalog Orders?

Platform Orders are reorders from stores that are **linked to you** through the ERP to ERP integration: both sides stay in sync automatically, and the accepted order flows into the customer's Purchases. Catalog Orders come from **anyone who opens your shared catalog link**, whether or not they use MediFlux. They arrive with the recipient's contact details and priority for you to review.

### Can I fulfill a platform order partially?

Yes. Send the quantities you have in stock and the order moves to **Partial** status, with the Items & Quantities column showing how many units are sent and how many are pending. The order moves to **Completed** once everything is sent.

### What does the customer see when I accept their reorder?

The accepted order appears in their **Purchases → Purchase List** under the **Supplier Orders** tab, where they review and accept it against your bill. See [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) for the customer-side flow.

### A catalog order came from someone I do not know. What should I do?

Catalog links are public until they expire, so this can happen if a link was forwarded. You can simply **reject** the order. To prevent it, use shorter link expirations and delete links from the **Existing Links** list in **Drugs → Catalog Share** once the intended recipient has ordered.

### Do orders here affect my inventory automatically?

Platform Orders update stock on both sides through the sync flow once fulfilled. For returns and quantity corrections on platform sales, see [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## Related

* [Reorder Management](/docs/erp-to-erp-integration/reorder-management) - See how linked customers create and send the reorders that arrive here.
* [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) - Understand what the ordering store sees after you accept their reorder.
* [Catalog Share](/docs/inventory/catalog-share) - Create secure, time-limited catalog links to start receiving Catalog Orders.
* [Link a Supplier](/docs/erp-to-erp-integration/link-a-supplier) - Set up ERP to ERP linking so customer stores can send you platform orders.
