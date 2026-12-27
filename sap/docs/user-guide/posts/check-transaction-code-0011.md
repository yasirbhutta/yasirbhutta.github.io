---
layout: page
title: "How to Check Transaction Code in SAP GUI Using System > Status | Step-by-Step User Guide"
description: "Learn how to check transaction codes (T-Codes) in SAP GUI using the System > Status option. Step-by-step guide with screenshots placeholders for easy training."
keywords: "SAP GUI, SAP System Status, SAP T-Code, Check Transaction Code in SAP, SAP User Guide, System > Status in SAP, Find SAP T-Code"
author: Muhammad Yasir Bhutta
course: sap-education-reasearch
show_practice_progress: false
toc: toc/sap-education-research.html
show_toc: yes
prev: /sap-education-research/
breadcrumb: 
- title: SAP User Guides
url: /sap-education-research/user-guide/
---


## 🔹 Purpose

This guide explains how to use **System → Status** in SAP GUI to identify the **Transaction Code (T-Code)** of the screen you are currently working on.

---

## 🔹 Steps

### Step 1: Log in to SAP GUI

* Open **SAP Logon** and enter your credentials.

---

### Step 2: Navigate to the Desired Screen

* Open the SAP transaction screen you want to identify.

---

### Step 3: Open **System → Status**

* On the top menu bar, click **System**.
* From the dropdown, select **Status…**.

---

### Step 4: Locate the Transaction Code

* A pop-up window will appear.
* Under **Repository Data**, check the field labeled **Transaction**.
* The displayed code is the **Transaction Code (T-Code)** for that screen.

![system status](https://res.cloudinary.com/da0pjikvw/image/upload/v1756899501/system-status_bulysu.png)

---

### Step 5: Use the Transaction Code

* You can type this **T-Code** in the SAP command field to quickly access the transaction in the future.

---

## 🔹 Example

If you are in the **Material Master Display** screen:

* Open **System > Status** → Under *Repository Data*, you will see:

  * **Transaction:** `MM03`

---

✅ **You have now learned how to check transaction codes in SAP GUI using the System > Status option.**

---


## Related Articles

- [How to Check Transaction Codes (T-Codes) in SAP Easy Access [Step-by-Step Guide]](/sap/user-guide/posts/check-t-code-0007.md)
- [SAP Menu Guide – How to Switch Between User Menu and SAP Menu in SAP GUI](/sap/user-guide/posts/sap-menu.md)
- [SAP User Guides – Comprehensive Manuals for Teachers, Students, and Key Users](/sap/user-guide/index.md)

## References

[1] SAP, “User Guide,” SAP NetWeaver Business Client Documentation. [Online]. Available: <https://help.sap.com/doc/7bc79ea6728810148a4b1a83b0e91070/800.10/en-US/nwbc_110_guide_en.pdf>.
