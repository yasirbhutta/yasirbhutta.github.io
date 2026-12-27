---
layout: page
title: "How to Display Event Offerings in SAP SLCM | Step-by-Step User Guide"
description: "Learn how to display event offerings in SAP SLCM (Student Lifecycle Management) using SAP Easy Access and T-Code PIQACADOFFER00_D. Step-by-step instructions with examples of resources and persons involved in academic courses and events."
keywords: "SAP SLCM user guide, SAP display event offerings, SAP Easy Access event offerings, PIQEVV transaction code, SAP course management, SAP campus management, SAP event resources, SAP instructor student assignment, SAP training events, SAP academic courses"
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

Perfect 👍 A **User Guide format** will make it clearer for staff/students. I’ll create a structured **step-by-step training manual style** with headings, steps, examples, and screenshots placeholders.

---

## Displaying Event Offerings (Courses / Classes)

---

### 1. **Purpose**

This guide explains how to use **SAP SLCM (Student Lifecycle Management)** to display **event offerings** (courses, tutorials, and labs). It also highlights examples of **resources** and **persons** associated with events.

---

### 2. **Prerequisites**

* Valid **SAP User ID & Password**
* Access authorization for **SLCM → Course and Event Management**

---

### 3. **Navigation Path**

From **SAP Easy Access** menu:

```
SAP Menu → Student Lifecycle Management → Event Planning → Display Event Offerings
```

Or directly use the **Transaction Code (T-Code):**

```
PIQACADOFFER00_D
```

---

### 4. **Step-by-Step Procedure**

#### Step 1: Log in

* Open SAP GUI.
* Enter **User ID & Password** → Press **Enter**.

#### Step 2: Access Event Offerings

* In the SAP Easy Access menu, follow the navigation path.
* Or enter **PIQACADOFFER00_D** in the command field and press **Enter**.

![display event offering](https://res.cloudinary.com/da0pjikvw/image/upload/c_pad,w_512/v1756898923/display_event_offering_c3vlym.png)

#### Step 3: Enter Selection Criteria

Fill in the required fields:

* **Academic Year / Session** (e.g., Fall 2025)
* **Organizational Unit** (e.g., Faculty of Sciences)
* **Module / Course Type** (e.g., Statistics 101)
* **Date Range** (optional)

#### Step 4: Execute Search

* Press **Execute (F8)**.
* The system displays a list of **available event offerings**.

---

### 5. **Examples**

#### Example 1: Event Offering (Course)

* **Course Code:** STAT-101
* **Course Name:** Introduction to Statistics
* **Semester:** Fall 2025

#### Example 2: Resource (What you need)

* Room: NB-L001 (New Campus, Building B, Lab 1)
* Equipment: Multimedia Projector, Whiteboard

#### Example 3: Person (Who is involved)

* Instructor: Dr. Rauf (Faculty of Statistics)
* Student: Muhammad Yasir (Enrolled Student)

---

### 6. **Notes**

* Event offerings = Academic courses/events (lectures, labs, tutorials).
* Resources = Rooms, equipment, materials needed for classes.
* Persons = Instructors and students.

---

### 7. **Troubleshooting**

* If no events appear → Check academic year/session filter.
* If you don’t have access → Contact SAP SLCM support team.

---


## Related Articles

- [How to Create a Business Event Type in SAP SLCM | Step-by-Step User Guide](/sap/user-guide/posts/create-business-event-type-0009.md)
- [Standard Naming Convention for Business Event Type in SAP SLCM – Format, Examples, and Best Practices](/sap/user-guide/posts/standard-naming-conv-business-event-0012.md)
- [SAP Student Life Cycle Management (SLcM): A Complete Guide](/sap/sap-slcm/index.md)

## References

[1] SAP, “Maintaining Business Event Types,” SAP Help Portal. [Online]. Available: <https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/0dd6552bb884415f93aaa24c788ae644/7384cf535b804808e10000000a174cb4.html>.

[2] SAP, “Module Catalog,” SAP Help Portal. [Online]. Available: <https://help.sap.com/docs/SAP_ERP_SPV/a7b0713967414b4a847bd56141e29779/5986cf535b804808e10000000a174cb4.html>.
