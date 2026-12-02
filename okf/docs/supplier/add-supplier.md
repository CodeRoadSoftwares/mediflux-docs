---
type: Guide
title: Add a Supplier
description: Create a new supplier profile in MediFlux, manually or by linking an existing platform supplier.
tags:
  - supplier
  - add-supplier
  - erp-to-erp
  - onboarding
timestamp: "2026-12-02T13:05:00+05:30"
resource: /docs/supplier/add-supplier
status: current
audience: User (Pharmacist)
owner: ""
icon: UserPlus
---

# Add a Supplier

> **Video:** [How to Add a Supplier in MediFlux](https://youtu.be/Jeo_raGm_6U)

There are two ways to **add a new supplier** in MediFlux. You can create a **local supplier** manually by filling in their details, or you can **link a platform supplier** who is already registered on the MediFlux network. Both options live in the same Add New Supplier dialog, available from the Supplier List page and from the **`+` quick-add menu** on every screen.

Navigate here from the sidebar: **Suppliers → Supplier List**.

![Supplier List](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3c53c39c-7046-4f55-9608-f501ba8e8500-supplier-list-nav.png)
*Caption: The Supplier List page: stat cards for Total, Outstanding, Platform, and Local suppliers, filter chips, and the + Add Supplier button.*

---

## Searching and Filtering Suppliers

The search bar at the top lets you search across **names, phones, emails, or addresses**. The **All** dropdown to its left narrows the search scope. Below it, quick-filter chips let you filter the suppliers you've added:

| Filter | What it shows |
| --- | --- |
| **Outstanding Only** | Suppliers with pending payments |
| **No Outstanding** | Suppliers with nothing due |
| **Platform Suppliers** | Suppliers linked with you on the MediFlux platform |
| **Local Suppliers** | Suppliers you've added manually |

Click a chip to apply it, and click again to remove it. The stat cards above the table (**Total Suppliers**, **Outstanding**, **Platform Suppliers**, **Local Suppliers**) give you an at-a-glance count of each.

![Supplier List Filter Chips](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/7d1186b7-4109-48c9-a309-59ff64d3aebd-filter-chips-supplier.png)
*Caption: Quick-filter chips for Outstanding Only, No Outstanding, Platform Suppliers, and Local Suppliers.*

---

## Option 1: Add a Local Supplier Manually

For a local supplier, you fill in the form yourself. You can open the Add New Supplier form in three ways:

* From the Supplier List page, click **+ Add Supplier**
* Click the **`+` menu** in the top-right corner of any screen and select **Add Supplier**
* Press `Ctrl + K`, type **Add Supplier**, and hit `Enter`

![Add New Supplier Dialog](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/ea092342-763f-4bc6-b1cc-7d353d168eb4-add-link-supplier.png)
*Caption: The Add New Supplier form with the search bar on top, followed by GSTIN, License Number with Fetch, Store Name, and contact fields.*

The search bar at the top of the dialog lets you **search by name, phone, or pincode** before typing anything, so you can check whether the supplier already exists on the platform or in your list. If nothing matches, fill the form manually:

### Basic Details

| Field | Required | Description |
| --- | --- | --- |
| **GSTIN** | No | The supplier's GST Identification Number, e.g., `29ABCDE1234F1Z5` |
| **License Number** | No | The supplier's drug license number, with a **Fetch** button to auto-fill verified details |
| **Store Name** | Yes | The name of the supplier's store or business, e.g., ABC Pharmaceuticals |
| **Contact Person** | No | Name of the primary contact at the supplier, e.g., John Smith |
| **Phone Number** | Yes | Supplier's primary contact number |
| **Email Address** | No | Supplier's email address |
| **Website** | No | Supplier's website URL |
| **Address** | Yes | Full address of the supplier |

> **[Note]:** **Save time with Fetch:** Enter the supplier's **License Number** and click **Fetch**. If the number is registered on the license portal, MediFlux pulls in the supplier's verified details automatically, so you don't have to type them by hand. If nothing comes back, fill the form manually as usual.

### Additional Information

| Field | Description |
| --- | --- |
| **Opening Balance** | Any existing outstanding amount you already owe this supplier before starting to record purchases in MediFlux. Defaults to `0`. |
| **Notes** | Any internal notes about this supplier. |
| **Reliability Score** | A manual 1-5 star rating you assign to reflect how reliable this supplier is. |

![MediFlux Supplier Opening Balance and Reliability Score](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/350b37e1-0dc9-4458-94fe-9ee8274676d6-add-info-supplier.png)
*Caption: Additional supplier information fields in MediFlux, including Opening Balance, Notes, and Reliability Score.*

> **[Note]:** If you are migrating from an older system or manual registers, enter the amount you already owe this supplier in **Opening Balance** before saving. For example, if you owe a supplier ₹25,000 before starting MediFlux, enter that here. All future purchases and payments will automatically adjust from this starting figure.

Once all required fields are filled, click **+ Add Supplier** to save the profile. Click **Cancel** to discard and close the form.

Once saved, MediFlux automatically maintains this supplier's ledger for every new purchase. No manual tracking needed.

---

## Option 2: Link a Platform Supplier

If your supplier is already registered on the MediFlux platform, you can link them directly instead of entering their details manually. Linking happens right inside the same **Add New Supplier** dialog:

1. **Open Add New Supplier**

   From the Supplier List page, click **+ Add Supplier**, or use the **`+` quick-add menu**. The dialog header reads *Create a new supplier profile or link an existing one*.

2. **Type the store name**

   Start typing the supplier's name in the **Store Name** field. As you type, a **Platform Suppliers Found** list appears below with a match count (for example, **35 Matches**), and each matching store shows its **Platform** badge, license, phone, and GSTIN details.

   ![Platform supplier matches in Add New Supplier](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/2c052ff0-c525-46d9-8cee-ac98db6627c5-search-platform-supplier.png)
   *Caption: Typing the store name shows matching platform suppliers inline with a match count, each with a Link Supplier button.*

3. **Click Link Supplier and confirm**

   Click **Link Supplier** next to the right store, then confirm. This connects your store to the existing platform profile. No new supplier is created.

4. **Wait for the supplier to accept**

   A link request is sent to the supplier, and the row in your Supplier List shows a **Request Pending** badge until they respond. The supplier sees the request under **Customers → Pending Stores** on their end, where they accept or reject it. Once accepted, the badge changes to **Linked Supplier** and your transactions start syncing automatically.

The badge on the supplier's row tells you where things stand:

| Badge | Meaning |
| --- | --- |
| **Available on Platform** | The supplier has a MediFlux store and can be linked |
| **Request Pending** | You've sent a link request, waiting for the supplier to accept |
| **Linked Supplier** | Your stores are connected, and transactions sync both ways |

![Supplier badges and row actions](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/3753f2fc-112b-4197-bdec-acf908401028-linked-supplier-list.png)
*Caption: Linked Supplier and Request Pending badges on rows. A linked supplier's row menu shows Ledger and Make Local.*

> **[Note]:** If your supplier doesn't appear in the platform matches, they aren't on MediFlux yet. Fill in the form and click **+ Add Supplier** to add them manually instead.

> **[Note]:** **What linking unlocks:** the supplier's bills arrive in your Purchases as Supplier Orders, your reorders reach their store directly, and returns and credit notes sync both ways. See [ERP to ERP Integration](/docs/erp-to-erp-integration/overview) for the full picture.

---

## Make Platform and Make Local

Already added a supplier manually before they joined MediFlux? You don't need to delete or recreate anything:

* **Local to platform:** open the supplier's row **⋮** menu in the Supplier List and click **Make Platform** to send them a link request. Your existing profile, ledger, and purchase history carry over.

![Make Platform row action](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/2a6fc301-0657-41e7-8af2-ff420951ac50-make-platform-supplier.png)
*Caption: A local supplier's row menu: Ledger, Edit, and Make Platform.*

* **Platform to local:** open a linked supplier's row **⋮** menu and click **Make Local** to unlink them. They stay in your list as a local supplier, but transactions stop syncing.
* **Link in bulk:** tick the checkboxes next to one or more suppliers, then open the **Actions** dropdown and choose **Link**. The same menu also holds **Bulk Payment**, **Import**, and **Export**.

![Supplier List Actions menu](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/7ffbfac1-13b6-40be-bef5-9190a8b487bb-actions.png)
*Caption: The Actions dropdown with Bulk Payment, Link, Import, and Export.*

---

## Adding a Supplier From The Dashboard

You can also add a supplier without navigating to the Suppliers section at all. Click the **`+` button** in the top-right corner of any screen and select **Add Supplier** from the dropdown. This opens the same Add New Supplier form.

![MediFlux Dashboard Quick Add Supplier Menu](https://pub-edab995818924e31a696b8a8c0fd961b.r2.dev/mediflux-docs/2026/12/eb741ad4-9183-4793-adbc-f3eef1c04f38-quick-add-suppplier.png)
*Caption: The MediFlux dashboard quick-add menu showing the Add Supplier option for fast workflow.*

> **[Note]:** **Tip:** Press `Ctrl + K` anywhere in MediFlux, type "Add Supplier", and hit `Enter` to open the form without touching the mouse.

---

## Common Mistakes To Avoid

> **[Warning]:** **Forgetting to add the Opening Balance:** If you owe a supplier money before starting MediFlux, make sure to enter it in the **Opening Balance** field when creating the supplier. If you forget, you cannot edit it directly later. Instead go to the supplier's ledger and create an **Adjustment entry** to add it manually.

> **[Warning]:** **Skipping GSTIN and License Number:** These fields are optional but highly recommended. Without a GSTIN, your purchase entries will not be GST-ready, which can cause issues when generating GSTR reports during tax season.

> **[Warning]:** **Adding a platform supplier manually:** If the supplier appears in the **Platform Suppliers Found** list while you type, use **Link Supplier** instead of completing the manual form. Adding them manually creates a separate local record that won't sync with their store. If you've already done this, use **Make Platform** from the row menu to link them instead.

---

## Related

* [Record a Purchase](/docs/purchases/add-purchase) - Add inward stock from this supplier to your inventory.
* [Supplier Ledger](/docs/supplier/supplier-ledger) - Check outstanding balance and record payments.
* [Link a Supplier (ERP to ERP)](/docs/erp-to-erp-integration/link-a-supplier) - The full linking flow, including what the supplier sees.
* [Drug List](/docs/inventory/drug-list) - Check current stock levels before placing orders.
