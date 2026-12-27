---
layout: page
title: "SAP Material Types Explained: ROH, HALB, FERT, NLAG & More for Effective Inventory Control"
description: "Explore common SAP Material Types such as ROH, HALB, FERT, NLAG, and more. Learn their use cases, control functions, and how to manage materials like consumables, IT equipment, packaging, and services effectively in SAP ERP."
keywords: "SAP Material Types, SAP ROH HALB FERT, SAP NLAG meaning, SAP consumables, SAP inventory management, SAP ERP materials, SAP non-stock material, SAP material type list, SAP stock vs non-stock, SAP IT equipment material type, SAP material master views, SAP procurement types, SAP valuation class, SAP operating supplies"
---

In **SAP**, **Material Types** define important controls for how a material is managed, procured, and accounted for [1]. Each material type has specific properties, such as whether it is stock-managed, valuated, or consumed directly. Here’s a breakdown of the most commonly used **Material Types in SAP**:

---

### 🔹 **Common SAP Material Types** [2]

| Material Type | Description                      | Typical Use                                                             |
| ------------- | -------------------------------- | ----------------------------------------------------------------------- |
| **ROH**       | Raw Material                     | Used in production but not sold directly. No sales or purchasing views. |
| **[HALB](/sap/sap-mm/halb-material.md)**      | Semi-Finished Goods              | Used in production and assembled into finished products.                |
| **FERT**      | Finished Product                 | Sold to customers. Has sales and distribution views.                    |
| **HIBE**      | Operating Supplies               | Materials used in operations (e.g., lubricants, cleaning materials).    |
| **[NLAG](/sap/sap-mm/nlag-material.md)**      | Non-Stock Material (Consumables) | Expensed directly, not managed in inventory (e.g., USB drives, cables). |
| **VERP**      | Packaging Material               | Used to pack goods (e.g., boxes, cartons).                              |
| **[DIEN](/sap/sap-mm/dien-material.md)**      | Service                          | Non-material services (e.g., consulting, maintenance). No inventory.    |
| **[SERV](/sap/sap-mm/serv-material.md)**      | External Services | External service item for [structured service procurement](/sap/sap-mm/structured-service-proc.md). |
| **ERSA**      | Spare Parts                      | Parts used for maintenance of equipment. Stock-managed.                 |
| **LEER**      | Returnable Packaging             | Materials returned by customers (e.g., containers, bottles).            |
| **PROD**      | Product Group                    | Group of materials for planning, not an individual material.            |
| **PIPE**      | Pipeline Material                | Materials like gas, water that flow through pipelines.                  |
| **FHMI**      | Production Resource/Tool         | Tools used in production (e.g., molds, jigs). Not consumed directly.    |
| **TRAD**      | Trading Goods                    | Purchased and sold without modification.                                |

---

### 🧠 **Key Control Functions of Material Type**

Material types control:

* Whether the material is **stocked or not** (inventory managed)
* **Views available** in the material master (e.g., Sales, Purchasing, Accounting)
* The **number range** for material numbers
* **Default valuation class** for accounting
* **Allowed procurement types** (in-house, external)

---

### ✅ **For Consumables / IT Equipment**

Use:

* **NLAG** (Non-Stock Material): For items like mouse, cables, adapters.
* **HIBE** (Operating Supplies): For operational materials used regularly.
* **ERSA** (Spare Parts): If the item is stock-managed and replaceable.


## Related Articles

- [HALB Material Type in SAP: Semi-Finished Product Guide](/sap/sap-mm/halb-material.md)
- [NLAG Material Type in SAP: Non-Stock Material Explained](/sap/sap-mm/nlag-material.md)
- [DIEN Material Type in SAP: Complete Service Guide](/sap/sap-mm/dien-material.md)
- [SERV Material Type in SAP: External Services Explained](/sap/sap-mm/serv-material.md)

## References

[1] SAP, “Material Types,” *SAP S/4HANA On-Premise Help Portal*. [Online]. Available: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/bccab853dcfcb44ce10000000a174cb4.html. Accessed: Dec. 22, 2026.

[2] SAP, “Maintaining Purchasing Data in Material Master Record,” *SAP S/4HANA On-Premise Help Portal*. [Online]. Available: https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/407eb65334e6b54ce10000000a174cb4.html. Accessed: Dec. 22, 2026.



