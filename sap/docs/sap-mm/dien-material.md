---
layout: page
title: "DIEN Material Type in SAP: Complete Service Guide"
description: "Learn about the DIEN material type in SAP used for services. Understand its features, usage, differences from NLAG, and how it supports service procurement."
keywords: "DIEN material type SAP, SAP service material, SAP DIEN vs NLAG, SAP services procurement, SAP ML81N, service entry sheet SAP, SAP material types"
---

### ✅ **Definition:**

**DIEN** stands for **"Dienstleistung"** in German, which translates to **"Service"** in English.
In SAP, the **DIEN material type** is used to represent **services** rather than physical goods. Unlike stock materials, DIEN items are **not managed in inventory** and are typically used in **service procurement** processes [1].

---

### 🧾 **Key Characteristics:**

| Feature                  | Description                                                          |
| ------------------------ | -------------------------------------------------------------------- |
| **Material Type**        | DIEN (Service Material)                                              |
| **Inventory Management** | ❌ Not managed in stock or inventory                                  |
| **Valuation**            | ✅ Valuated at the time of procurement (posted to expense accounts)   |
| **Used For**             | External services like maintenance, consulting, cleaning, IT support |
| **Procurement Type**     | External procurement (Service PO, Service Entry Sheet)               |
| **MRP Views**            | Usually not used (not stock-related)                                 |
| **Service Entry**        | Used to record and accept performed services against a purchase order (`ML81N`) [2] |

---

### 🧰 **Typical Use Cases:**

* Facility maintenance services
* Equipment repair or servicing
* Software development or consulting services
* Security or cleaning contracts

---

### 🔧 Common SAP Transactions:

| Purpose                   | Transaction Code              |
| ------------------------- | ----------------------------- |
| Create Material (Service) | `MM01` (Material type = DIEN) |
| Create Purchase Order     | `ME21N`                       |
| Service Entry Sheet       | `ML81N`                       |
| Display Purchase Order    | `ME23N`                       |

---

### 🔄 Difference Between DIEN and NLAG:

| Feature              | **DIEN** (Service) | **NLAG** (Non-stock item) |
| -------------------- | ------------------ | ------------------------- |
| Stock managed?       | ❌ No               | ❌ No                      |
| Physical material?   | ❌ No (intangible)  | ✅ Yes (consumable)        |
| Needs service entry? | ✅ Yes (`ML81N`)    | ❌ No                      |
| Used for             | Services           | Consumable goods          |

---

### 🔹 Related Material Types:

* **SERV** – External services
* **[NLAG](/sap/sap-mm/nlag-material.md)** – Non-stock consumables
* **ROH** – Raw materials
* **FERT** – Finished products


## References

[1] SAP, “Material Types,” *SAP ERP Help Portal*. [Online]. Available: https://help.sap.com/docs/SAP_ERP/a428aae377ba4a1199c3ecc8b7f5f33d/fe8ac95360267214e10000000a174cb4.html. Accessed: Dec. 22, 2026.

[2] SAP, “Entry of Services Performed,” *SAP S/4HANA Cloud Private Edition Help Portal*. [Online]. Available: https://help.sap.com/docs/SAP_S4HANA_CLOUD_PE/af9ef57f504840d2b81be8667206d485/0ad9bb53707db44ce10000000a174cb4.html. Accessed: Dec. 22, 2026.

[3] SAP, “S4TWL – Material Type SERV,” *Simplification List for SAP S/4HANA 1909 Initial Shipment & Feature Pack Stack 1&2*. [Online]. Available: https://help.sap.com/doc/ea2ced59a5d24f6989a7c7ee86cddb5b/1909.002/en-US/SIMPL_OP1909_LATEST.pdf#page=129. Accessed: Dec. 22, 2026.


## Related Articles

- [SAP Material Types Explained: ROH, HALB, FERT, NLAG & More for Effective Inventory Control](/sap/sap-mm/material-types.md)
- [HALB Material Type in SAP: Semi-Finished Product Guide](/sap/sap-mm/halb-material.md)
- [NLAG Material Type in SAP: Non-Stock Material Explained](/sap/sap-mm/nlag-material.md)
- [SERV Material Type in SAP: External Services Explained](/sap/sap-mm/serv-material.md)
