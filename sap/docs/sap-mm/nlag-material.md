---
layout: page
title: "NLAG Material Type in SAP: Non-Stock Material Explained"
description: "Understand NLAG material type in SAP. Learn its use, characteristics, examples, and how it's different from stock materials like ROH or FERT."
keywords: "NLAG material type SAP, non-stock material SAP, SAP consumable materials, SAP NLAG vs ROH, SAP material types, SAP non-valuated materials"
author: Muhammad Yasir Bhutta
course: sap-education-reasearch
topic: sap-mm
toc: toc/sap-education-research.html
show_toc: yes
prev: /sap-education-research/docs/sap-mm/
next: /sap-education-research/docs/sap-ps/
breadcrumb: 
- title: Material Types
url: /sap-education-research/docs/sap-mm/material-types.html
---

### ✅ **Definition:**

**NLAG** stands for **"Non-Stock Material"** in SAP. It is used for materials that are **not kept in stock** and are **not managed in inventory**. These are typically **consumables**, like office supplies, small tools, or services — things that are used up quickly and don’t need to be tracked in inventory.

---

### 🧾 **Key Characteristics:**

| Feature                  | Description                                                      |
| ------------------------ | ---------------------------------------------------------------- |
| **Material Type**        | NLAG (Non-stock material)                                        |
| **Inventory Management** | ❌ Not quantity or value managed in inventory                     |
| **Valuation**            | ✅ Can be valuated during procurement (but not tracked afterward) |
| **Typical Use**          | Consumables, spare parts, services, one-time purchases           |
| **Procurement Type**     | External procurement (purchased directly)                        |
| **MRP Views**            | Usually not relevant (not planned by MRP)                        |
| **Stock Management**     | Not applicable                                                   |
| **Posting**              | Expense account directly at goods receipt                        |

---

### 📦 Examples of NLAG Materials:

* Printer cartridges
* Office stationery
* Cleaning supplies
* External consulting services
* Small tools not meant to be inventoried

---

### 🔧 Common SAP Transactions:

| Purpose                   | Transaction Code |
| ------------------------- | ---------------- |
| Create Material           | `MM01`           |
| Change Material           | `MM02`           |
| Display Material          | `MM03`           |
| Purchase Requisition      | `ME51N`          |
| Purchase Order            | `ME21N`          |
| Goods Receipt (non-stock) | `MIGO`           |

---

### 🔄 Difference Between NLAG and ROH:

| Feature              | **NLAG**                    | **ROH**                      |
| -------------------- | --------------------------- | ---------------------------- |
| Stock managed?       | ❌ No                        | ✅ Yes                        |
| Inventory valuation? | ❌ Not tracked in stock      | ✅ Tracked in stock           |
| Used for             | Consumables, services       | Raw materials for production |
| Goods receipt        | Directly to expense account | To inventory stock           |

---

### 🔹 Related Material Types:

* **ROH** – Raw materials
* **FERT** – Finished products
* **[HALB](/sap/sap-mm/halb-material.md)** – Semi-finished products
* **SERV** – Services
* **HIBE** – Operating supplies

---


## Related Articles

- [DIEN Material Type in SAP: Complete Service Guide](/sap/sap-mm/dien-material.md)
- [HALB Material Type in SAP: Semi-Finished Product Guide](/sap/sap-mm/halb-material.md)
- [SAP MM (Materials Management) Guide 2025 - Procurement, Inventory & Supply Chain](/sap/sap-mm/index.md)

## References

[1] SAP, “Material Types,” SAP Help Portal. [Online]. Available: <https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/bccab853dcfcb44ce10000000a174cb4.html>.

[2] SAP, “Units of Measure,” SAP Help Portal. [Online]. Available: <https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/b2dee5e83e2446149294f9860a7c08f0/2283c4530b29b44ce10000000a174cb4.html>.

[3] SAP, “External Services Management,” SAP Help Portal. [Online]. Available: <https://help.sap.com/docs/SAP_ERP/b704a8db767040a08100adc846218964/1403b953495bb44ce10000000a174cb4.html>.
