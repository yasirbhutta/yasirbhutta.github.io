---
layout: page
title: "Understanding Units of Measure (UoM) in SAP: Types, Examples & Usage"
description: "Learn what measuring units in SAP are, including base, order, and sales units. See common UoM codes like PC, KG, L, and how they're used in SAP material management."
keywords: "SAP unit of measure, SAP UoM types, SAP measuring unit list, base unit of measure in SAP, order unit SAP, SAP material master unit, SAP UoM examples, T006 SAP table, CUNI SAP transaction, alternative unit of measure SAP"
author: Muhammad Yasir Bhutta
course: sap-education-reasearch
topic: sap-mm
toc: toc/sap-education-research.html
show_toc: yes
prev: /sap-education-research/docs/sap-mm/
next: /sap-education-research/docs/sap-ps/
breadcrumb: 
- title: MM
url: /sap-education-research/docs/sap-mm/
---

In **SAP**, a **measuring unit** (also called **unit of measure**, or **UoM**) defines how material quantities are measured and managed in business processes such as purchasing, inventory management, sales, and production [1], [2].

---

### 🔍 What is a Measuring Unit in SAP?

A **measuring unit** (Unit of Measure - UoM) represents the **quantity basis** for transactions involving materials.

For example:

* 1 **PC** (piece)
* 5 **KG** (kilograms)
* 10 **L** (liters)
* 100 **M** (meters)

SAP supports multiple units for a single material, such as a base unit and alternative units [1].

---

### 🧾 Types of Units of Measure in SAP:

| UoM Type                        | Description                                            |
| ------------------------------- | ------------------------------------------------------ |
| **Base Unit of Measure (BME)**  | Primary unit used for stockkeeping (e.g., EA, KG, L).  |
| **Alternative Unit of Measure** | Used in different processes (e.g., 1 box = 10 pieces). |
| **Sales Unit**                  | Unit in which the product is sold (e.g., box, carton). |
| **Order Unit**                  | Unit in which product is ordered from supplier.        |
| **Unit of Issue**               | Unit in which the material is issued from storage.     |

---

### 📘 Examples of Common Measuring Units in SAP:

| Code    | Description          |
| ------- | -------------------- |
| **PC**  | Piece                |
| **EA**  | Each (same as piece) |
| **KG**  | Kilogram             |
| **G**   | Gram                 |
| **L**   | Liter                |
| **ML**  | Milliliter           |
| **M**   | Meter                |
| **CM**  | Centimeter           |
| **BOX** | Box                  |
| **ROL** | Roll                 |
| **PAK** | Pack                 |
| **SET** | Set                  |
| **DOZ** | Dozen                |
| **H**   | Hour                 |
| **DAY** | Day                  |

---

### 🔧 SAP Table Reference:

* **T006** – SAP table used for unit-of-measure data [3].
* **CUNI** – Transaction code used to maintain units of measure in SAP [3].

---

### 📝 How to Use/Assign in SAP:

When creating or updating a material master (TCode: **MM01**, **MM02**, **MM03**), you define the base unit and any additional units with conversion factors [1], [2]:

* Base Unit of Measure
* Any additional units (with conversion factors)


## Related Articles

- [SAP material types](/sap-education-research/docs/sap-mm/material-types.html) — Learn how material categories affect procurement and inventory management.
- [Material, equipment, and asset differences in SAP](/sap-education-research/docs/sap-mm/material-equipment-assets.html) — Understand how a material master record differs from equipment and fixed assets.
- [NLAG material type in SAP](/sap-education-research/docs/sap-mm/nlag-material.html) — Review how non-stock materials are handled in SAP MM.


## References

[1] SAP SE, “Units of Measure in Inventory Management,” *SAP Help Portal*, SAP S/4HANA, version 2025 FPS02, Oct. 2026. [Online]. Available: [https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/f962bd534f22b44ce10000000a174cb4.html](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/91b21005dded4984bcccf4a69ae1300c/f962bd534f22b44ce10000000a174cb4.html). [Accessed: Dec. 24, 2026].

[2] SAP SE, “Units of Measure and Quantity Specifications,” *SAP Help Portal*. [Online]. Available: [https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/138bc95360267214e10000000a174cb4.html](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/138bc95360267214e10000000a174cb4.html). [Accessed: Dec. 24, 2026].

[3] SAP SE, “CDS DDL - DDIC-Based View, Unit and Currency Conversion Functions,” *ABAP Keyword Documentation*, SAP Help Portal. [Online]. Available: [https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-ddic-based-view-unit-and-currency-conversion-functions](https://help.sap.com/docs/abap-cloud/abap-keywords-standard-abap/cds-ddl-ddic-based-view-unit-and-currency-conversion-functions). [Accessed: Dec. 24, 2026].
