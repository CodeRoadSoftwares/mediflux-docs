---
type: Guide
title: Link a Supplier
description: Find a supplier who already uses MediFlux and link your stores together, so their sales bills arrive in your Purchases automatically.
tags:
  - erp-to-erp
  - supplier-linking
  - suppliers
  - onboarding
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/erp-to-erp-integration/link-a-supplier
status: current
audience: User (Pharmacist/Admin)
owner: ""
icon: Link
---

# Link a Supplier

Linking connects your existing supplier record to that supplier's MediFlux store. Once they accept your link request, every sale they create for you arrives as a **Supplier Order** in your Purchases, and your reorders reach their store directly.

You can link a supplier in two places: from the **Supplier List** row actions, or while adding a supplier. Both lead to the same result.

---

## Check If a Supplier Is on MediFlux

Open **Suppliers → Supplier List**. Suppliers who already use MediFlux show an **Available on Platform** badge next to their name. Suppliers you have already linked show a **Linked Supplier** badge instead.

![Available on Platform badge](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/65e11723-5443-4f8d-8d0d-72349b775b46-availableOnPlatform.png)
*Caption: Suppliers on MediFlux show an Available on Platform badge in the Supplier List.*

Use the **Platform Suppliers** and **Local Suppliers** filter chips at the top of the list to narrow things down.

![Filter by supplier type](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3b46e139-02d5-46e2-87d4-b069ecc85bc9-filter-chip.png)
*Caption: The Platform Suppliers filter chip shows only suppliers connected to MediFlux.*

---

## Link While Adding a Supplier

1. **Open Add Supplier**

   Go to **Suppliers → Supplier List** and click **Add Supplier**, or use the **`+`** quick-add menu from any screen. The dialog header reads *Create a new supplier profile or link an existing one*.

2. **Search the store name**

   Start typing the supplier's store name in the **Store Name** field. As you type, a **Platform Suppliers Found** list appears below, showing matching MediFlux stores with their license, phone, and GSTIN details, and the number of matches.

3. **Click Link Supplier**

   Find the right store in the suggestions and click **Link Supplier** next to it.

   ![Platform supplier suggestions](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/514be508-54ef-4c51-9c73-09dbff983117-linksupplier-batch.png)
   *Caption: Typing the store name shows matching MediFlux stores, each with a Link Supplier button.*

4. **Confirm the link**

   A confirmation dialog appears: *Are you sure you want to link this supplier to your store? This will connect your store to the existing platform supplier profile. No new supplier will be created.* Click **Yes, Link It**.

   ![Confirm linking](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/f062856f-6dc4-4c79-904a-a83ce645ffff-confirm-link-supplier.png)
   *Caption: Linking connects your store to the existing platform profile. No new supplier is created.*

5. **Wait for the supplier to accept**

   A link request is sent to the supplier. Once they accept, the supplier's badge changes to **Linked Supplier**, and sales they create against your store start arriving as Supplier Orders. See [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders).

---

## What the Supplier Sees

On the supplier's end, your request lands in their **Customers** section. They open **Customers → Customer List** and switch to the **Pending Stores** chip, which shows a count of waiting requests. Each request row shows your store's contact details and when you requested the link, with two actions:

* **Accept Request**: your stores are linked, and the supplier can now bill you as a linked customer
* **Reject Request**: the link is declined, and nothing changes on either side

The supplier's other chips, **Linked Stores** and **Local Customers**, let them see who they're connected to at a glance.

![Pending Stores on the supplier's end](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3a6edc80-894e-4171-922f-bfec226cf88e-store-request.png)
*Caption: The supplier accepts or rejects your link request from Customers → Pending Stores.*

> **[Note]:** If your request sits in **Pending Stores** for a while, give the supplier a call, since linking only starts syncing once they accept.

> **[Note]:** Linking never creates a duplicate supplier. It connects the supplier record you already have to their platform profile, so your purchase history and ledger stay intact.

---

## Link an Existing Local Supplier

If the supplier is already in your list as a local supplier, you don't need to add them again:

1. In **Supplier List**, open the row's **actions menu** (`⋮`).
2. Click **Make Platform**.
3. Search their store name and confirm, same as the flow above.

![Make Platform action](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/62af91ec-7dfd-44e7-9c44-e13c54e2f487-make-platform.png)
*Caption: The row actions menu on a local supplier includes Make Platform.*

---

## Unlink a Supplier

To take a linked supplier back to a local one, open the row's **actions menu** (`⋮`) and click **Make Local**. The supplier stays in your list, but orders and bills stop syncing between your stores.

![Make Local action](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/4bbea2de-0dea-4247-a023-614bbb55229c-make-local.png)
*Caption: A linked supplier's actions menu shows Make Local to unlink.*

> **[Warning]:** **Before unlinking:** Unlinking stops all future syncing. Sales, returns, and credit notes created after you unlink will no longer flow between the two stores, so settle any pending sync discrepancies first. See [Sync and Adjustments](/docs/erp-to-erp-integration/sync-and-adjustments).

---

## Badge Reference

| Badge | Meaning |
| --- | --- |
| **Available on Platform** | This supplier has a MediFlux store and can be linked |
| **Linked Supplier** | Your store is connected to theirs, and transactions sync both ways |
| No badge | A local supplier, not on MediFlux or not linked yet |

---

## FAQs

### Why don't I see the Available on Platform badge on my supplier?

The badge only appears for suppliers who have their own MediFlux store. If it's missing, the supplier isn't on the platform yet. Once they sign up, the badge appears and you can link them.

### My request has been pending for days. What's wrong?

Nothing is broken. The request is sitting in the supplier's **Customers → Pending Stores** waiting for them to click **Accept Request**. Until they do, nothing syncs. A quick call usually sorts it out.

### The supplier is already in my list as a local supplier. Do I add them again?

No. Open their row's actions menu and click **Make Platform**. This links your existing record to their platform profile. Never add them a second time, or you'll end up with duplicates.

### Can I undo a link?

Yes. Open the linked supplier's row actions and click **Make Local**. The supplier stays in your list, but future transactions stop syncing, so settle any pending sync discrepancies first.

---

## Related

* [Supplier Orders](/docs/erp-to-erp-integration/supplier-orders) - Accept or reject the bills your linked supplier sends you.
* [Reorder Management](/docs/erp-to-erp-integration/reorder-management) - Create, track, and manage reorders for linked suppliers.
