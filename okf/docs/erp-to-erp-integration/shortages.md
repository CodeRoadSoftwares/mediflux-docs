---
type: Guide
title: Shortages
description: Record medicines that are out of stock or unavailable, so they're remembered for future procurement and can feed straight into reorder management.
tags:
  - erp-to-erp
  - shortages
  - purchases
  - reorder-management
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/shortages
status: current
audience: User (Pharmacist)
owner: ""
icon: PackageX
---

# Shortages

A **shortage** is any drug you couldn't sell or procure because it wasn't available, whether out of stock in your store, or unavailable at the distributor. Recording shortages keeps them on your radar: nothing a customer asked for gets forgotten, and your shortage list can drive reordering later.

You can record a shortage for **any drug**, whether or not it exists in your inventory.

Navigate here from the sidebar: **Purchases → Shortages**.

![Finding Shortages](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/228e0783-da55-4fd9-b27d-db092b8364fb-shortages.png)
*Caption: Shortages lives under Purchases in the sidebar.*

---

## Record a Shortage

There are three ways in:

* **Global shortcut:** press `F9` from **any screen** in MediFlux.
* **From Purchases:** go to **Purchases → Shortages** and click **Add Shortage**.
* **From the sales screen:** press `Alt + S` while billing, which is handy the moment a customer asks for something you don't have.

All three open the **Record Drug Shortage** dialog:

1. **Find the drug**

   Type the drug name in the **Drug Name** field; suggestions appear after the first 2 characters. Matching drugs appear with their price, batch, expiry, and current stock, so you can confirm you're flagging the right one. If the drug isn't in your inventory at all, click **Add "…"** to record it as a custom entry.

   Picked the wrong drug? Click **Change** next to the selected drug's name to swap it without retyping anything else.

   ![Searching for a drug](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/acbd554f-1636-4b8c-b1ca-9963b492d0ca-search-drug.png)
   *Caption: Suggestions show price, batch, expiry, and stock. Use Add to record a drug that isn't in your inventory.*

2. **Enter the shortage details**

   * **Shortage Qty:** how many units you're short (e.g. a customer asked for 20).
   * **Supplier:** optionally pick the supplier you'd normally source it from. You can change the supplier any time before saving, and platform suppliers are marked **(Platform)** in the list, so you know which shortages can turn into orders that send themselves.
   * **Notes / Remarks:** anything worth remembering, like *out of stock at distributor, urgent*.

3. **Save the shortage**

   Review the filled dialog and click **Record Shortage**. The shortage appears in your shortage list as **Pending**.

---

## The Shortages Page

**Purchases → Shortages** is your complete shortage record.

![The Shortages page](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/4e8eee8a-8f8b-48a0-b24a-a0f29f14a692-shortages2.png)
*Caption: Stats, filters, and three views of every shortage you've recorded.*

At the top, three cards summarise where you stand:

| Card | What it shows |
| --- | --- |
| **Distinct Shortages** | How many different drugs are currently short |
| **Total Shortage Units** | Total units short, with the number of reports behind it |
| **Active Filter** | Which status and date filters are applied |

Filter the list with the status chips (**Pending**, **All**, **Resolved**, **Cancelled**) and the **All Dates** date filter. Search by drug, manufacturer, or supplier with `Ctrl + /`. **Export PDF** downloads the current view.

The list itself has three views:

| Tab | What it shows |
| --- | --- |
| **Distinct Drugs** | One row per drug: total shortage qty, the supplier, latest report date, and how many reports make up the row |
| **By Supplier** | Shortages grouped by the supplier you'd source them from |
| **All Records** | Every individual shortage report, one per row |

---

## From Shortage to Reorder

Shortages don't just sit in a list. In **Reorder Management**, the **Shortage Based** strategy turns your pending shortages into reorders automatically. And if the supplier is a linked platform supplier, the reorder travels straight to their store. See [Reorder Management](/docs/erp-to-erp-integration/reorder-management).

---

## FAQs

### Can I record a shortage for a drug that's not in my inventory?

Yes. Type the name in the **Drug Name** field and click **Add "…"**. The shortage is recorded as a custom entry even if you've never stocked the drug.

### What are the shortcuts for recording a shortage?

Press `F9` from **any screen** in MediFlux, or `Alt + S` while you're on the sales screen. Both open the Record Drug Shortage dialog directly.

### Can I change the supplier on a shortage?

Yes. The **Supplier** field in the Record Drug Shortage dialog is a dropdown you can change any time before you save. Suppliers linked through ERP to ERP integration are marked **(Platform)** in the list, which matters later: the Shortage Based reorder strategy can send reorders straight to a linked supplier's store.

### What do Pending, Resolved, and Cancelled mean?

**Pending** shortages still need procurement, **Resolved** means the drug is back in stock, and **Cancelled** means the shortage is no longer needed. Use the status chips on the Shortages page to filter by them.

### How do shortages turn into purchase orders?

In **Reorder Management**, the **Shortage Based** strategy builds reorders from your pending shortages. If the target supplier is a linked platform supplier, the reorder goes straight to their store. See [Reorder Management](/docs/erp-to-erp-integration/reorder-management).

---

## Related

* [Reorder Management](/docs/erp-to-erp-integration/reorder-management) - Create reorders and send purchase orders to linked suppliers.
* [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments) - Review updates to linked sales, returns, and credit or debit notes.
