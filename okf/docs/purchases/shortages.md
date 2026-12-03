---
type: Guide
title: Shortages
description: Record medicines that are out of stock or unavailable, so they're remembered for future procurement and can feed straight into reorder management.
tags:
  - purchases
  - shortages
  - reorder-management
  - inventory
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/purchases/shortages
status: current
audience: User (Pharmacist)
owner: ""
icon: PackageX
---

# Shortages

A **shortage** is any drug you couldn't sell or procure because it wasn't available, whether out of stock in your store or unavailable at the distributor. Recording shortages keeps them on your radar: nothing a customer asked for gets forgotten, and your shortage list can drive reordering later.

You can record a shortage for **any drug**, whether or not it exists in your inventory.

Navigate here from the sidebar: **Purchases → Shortages**.

![Shortages in the sidebar](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/459aad68-b5fd-475a-a6f7-64cd1c3ad0c5-shortages-nav.png)
*Caption: Find Shortages under Purchases in the sidebar.*

---

## Record a Shortage

Three ways in, all opening the **Record Drug Shortage** dialog:

* Press `F9` from **any screen** in MediFlux
* Press `Alt + S` while on the **sales screen**, handy the moment a customer asks for something you don't have
* Go to **Purchases → Shortages** and click **Add Shortage**

![Record Drug Shortage dialog](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/0b0150b4-0a1d-4486-b947-2ec18e4ca032-add-shortages.png)
*Caption: The Record Drug Shortage dialog: drug name, shortage quantity, supplier, and optional remarks.*

Then:

1. **Find the drug**

   Type the drug name in the **Drug Name** field. Matching drugs appear with their price, batch, expiry, and current stock, so you can confirm you're flagging the right one. If the drug isn't in your inventory at all, click **Add "…"** to record it as a custom entry.

   ![Searching for a drug](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/86220e2c-3839-4442-8468-eea81bbdde11-searc-drug-shortage.png)
   *Caption: Suggestions show price, batch, expiry, and stock. Use Add to record a drug that isn't in your inventory.*

2. **Enter the shortage details**

   * **Shortage Qty:** how many units you're short (e.g. a customer asked for 20).
   * **Supplier:** optionally pick the supplier you'd normally source it from. Platform suppliers are marked **(Platform)** in the list.
   * **Notes / Remarks:** anything worth remembering, like *out of stock at distributor, urgent*.

   ![Shortage details](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/61e45d25-b257-4c09-90da-db8b5022803f-add-shortage-quantity.png)
   *Caption: Quantity, supplier, and optional remarks for the shortage.*

3. **Save the shortage**

   Confirm, and the shortage appears in your shortage list as **Pending**.

---

## The Shortages Page

**Purchases → Shortages** is your complete shortage record.

| Option | What it does |
| --- | --- |
| **Search** | Search shortages by drug, manufacturer, or supplier. Press `Ctrl + /` to jump to it |
| **Status chips** | Filter the list: **Pending**, **All**, **Resolved**, **Cancelled** |
| **All Dates** | Filter shortages by date |
| **Export PDF** | Download the current view as a PDF |
| **Add Shortage** | Open the Record Drug Shortage dialog |

![The Shortages page](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/a11d96f7-f52a-4f93-bb0c-9da0e20d8852-shortages-searchbar-etc.png)
*Caption: Stats, filters, and three views of every shortage you've recorded.*

At the top, three cards summarise where you stand:

| Card | What it shows |
| --- | --- |
| **Distinct Shortages** | How many different drugs are currently short |
| **Total Shortage Units** | Total units short, with the number of reports behind it |
| **Active Filter** | Which status and date filters are applied |

![Shortage summary cards](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/7ef5c69c-4a52-4798-8313-7f8b4ebd6b9c-shortages-cards.png)
*Caption: Distinct Shortages, Total Shortage Units, and Active Filter at the top of the page.*

The list itself has three views:

| Tab | What it shows |
| --- | --- |
| **Distinct Drugs** | One row per drug: total shortage qty, the supplier, latest report date, and how many reports make up the row |
| **By Supplier** | Shortages grouped by the supplier you'd source them from |
| **All Records** | Every individual shortage report, one per row |

![The three shortage views](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/e393cd2d-db2c-4a33-b03f-e4883a018e5a-list-actions.png)
*Caption: Switch between Distinct Drugs, By Supplier, and All Records.*

---

## From Shortage to Reorder

Shortages don't just sit in a list. In [Reorder Management](/docs/purchases/reorder-management), the **Shortage Based** strategy turns your pending shortages into reorders automatically, one per assigned supplier.

If that supplier is a linked **platform supplier**, the reorder travels straight to their store and the bill syncs back. That flow is covered in the ERP to ERP Integration section: see [Reorder Management](/docs/erp-to-erp-integration/reorder-management).

---

## FAQs

### Can I record a shortage for a drug that's not in my inventory?

Yes. Type the name in the **Drug Name** field and click **Add "…"**. The shortage is recorded as a custom entry even if you've never stocked the drug.

### What are the shortcuts for recording a shortage?

Press `F9` from **any screen** in MediFlux, or `Alt + S` while you're on the sales screen. Both open the Record Drug Shortage dialog directly.

### What do Pending, Resolved, and Cancelled mean?

**Pending** shortages still need procurement, **Resolved** means the drug is back in stock, and **Cancelled** means the shortage is no longer needed. Use the status chips on the Shortages page to filter by them.

### How do shortages turn into purchase orders?

In [Reorder Management](/docs/purchases/reorder-management), the **Shortage Based** strategy builds reorders from your pending shortages. For local suppliers you convert the reorder to a purchase yourself; for linked platform suppliers the bill syncs back automatically.

---

## Related

* [Reorder Management](/docs/purchases/reorder-management) - Turn shortages and low stock into supplier orders.
* [Reorder Management (ERP to ERP)](/docs/erp-to-erp-integration/reorder-management) - The full platform supplier flow, from reorder to synced purchase order.
