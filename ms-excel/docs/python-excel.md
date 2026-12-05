---
layout: page
title: "Introduction to Python in Excel"
description: "Learn how to use Python in Microsoft Excel to analyze data, perform calculations, create charts, and automate data analysis using Python code."
keywords: python in excel, microsoft excel, python for excel, excel data analysis, python programming, excel automation, python charts
---

**Python in Excel** allows you to write and execute Python code directly inside Microsoft Excel worksheets. You can use Python for data analysis, statistics, data visualization, and advanced calculations without leaving Excel.

It combines Excel's spreadsheet capabilities with Python libraries such as pandas, NumPy, Matplotlib, and Seaborn.

## **1. How to enable Python in Excel**

![How to Use Python in Excel | Built In](https://images.openai.com/static-rsc-4/hbb9S_J5hJ9BvCo1J7u3WcJTrQMND-Re8ldoIDdFZAZzmZz5DsapgDNOtgrN_3s30f2JLt2Tn4EmuRFUSK6UO0rxbOnZm3XQhu1B6GUAhKYUUfGk9iuu2ytzY0_fTr3F5aZXcuzscP1wMgPzKn69Lq-Q7-gGfrIW5VZdeq5zZcI?purpose=inline)

![Writing Python code within an Excel workbook to fill cells](https://images.openai.com/static-rsc-4/0ADs-DBNEmBQhO3_iADfDnqyvWv-Lv1iPn7QpQCBfBRdY2mXiWhnkBc6GCnsEWCi4N2STqK-vsgWbAdgYgcQI-1hnvJXp2KsJL3KXZemEMMAPWbLzYpmTPJznn2LotKwTmKddXK0ZElsd7WJCbHhOjfTmqEQiBmC6ypbnyFj-Ek?purpose=inline)

![PY function: How to use Python in Excel - gHacks Tech News](https://images.openai.com/static-rsc-4/T73XlLCZFSBrRN1hTjNi53Ol7xtsGayq8YPRNnRzDlzbdnq6UmHrWQgNoBkG4dbU76kvc3ulmJmMip6mWbbzueJG7lsf7N9tdLEpOuwJvOxo6P1orVlRPKJ57564QqPNvIq2OFfHnh-A2Q0mgFR8yXnWOhtTZTioyyFMMkSgusg?purpose=inline)

1. Open Microsoft Excel.
2. Open a supported Microsoft 365 Excel workbook.
3. Select a cell.
4. Go to **Formulas → Insert Python** or select **Insert Python** from the ribbon.
5. Excel creates a Python cell.
6. Enter your Python code.

You can also type:

```excel
=PY(
```

## **2. First Python example in Excel**

Enter this in a Python cell:

```python
print("Hello, Python in Excel!")
```

Another example:

```python
import mathmath.sqrt(144)
```

Expected result: 12

## **3. Use Python to analyze Excel data**

Suppose you have student marks in Excel:

| Student | Marks |
| ------- | ----- |
| Ali     | 85    |
| Ahmed   | 72    |
| Sara    | 92    |
| Ayesha  | 78    |
| Usman   | 65    |

You can use Python to calculate the average:

```python
import pandas as pd
marks = xl("A2:B6", headers=True)
marks["Marks"].mean()
```

Calculate the highest marks:

```python
marks["Marks"].max()
```

Calculate the lowest marks:

```python
marks["Marks"].min()
```

## **4. Create charts using Python**

For example, create a bar chart of student marks:

```python
import matplotlib.pyplot as plt
plt.bar(marks["Student"], marks["Marks"])
plt.title("Student Performance")
plt.xlabel("Students")
plt.ylabel("Marks")plt.show()
```

Excel displays the resulting chart as a Python visual.

[Microsoft Excel to let you run Python scripts as formulas](https://images.openai.com/static-rsc-4/VaKb769zWaTXV0evwxGaiY3FwOvW6Y47jPtrm_ySDcVC0JvzIYJr6d4LyhviBJ9K_BtgjwyeVR4uga_n1Hu_4oDBsQQvb2roW7_Hbw2cq7tS23IpU8gZQb-4haoANB09YWmRBfO0mvldqFvr-ecfTs_BObBvTlXdk0zBG4HzfOo?purpose=inline)

[bleepingcomputer.com](https://www.bleepingcomputer.com/news/microsoft/microsoft-excel-to-let-you-run-python-scripts-as-formulas/)

## **5. What can you do with Python in Excel?**

| Application          | Python libraries    |
| -------------------- | ------------------- |
| Data cleaning        | pandas, NumPy       |
| Statistical analysis | SciPy, statistics   |
| Data visualization   | Matplotlib, Seaborn |
| Machine learning     | scikit-learn        |
| Data exploration     | pandas              |
| Predictive analysis  | scikit-learn, NumPy |

## **6. Important differences**

| Python in Excel                  | Traditional Python                            |
| -------------------------------- | --------------------------------------------- |
| Runs inside Excel                | Runs outside Excel                            |
| Uses `=PY()`                     | Uses `.py` files                              |
| Runs in Microsoft Cloud          | Runs locally or on a server                   |
| Uses `xl()` to access Excel data | Uses pandas and other libraries to read files |
| Requires internet                | Can work offline                              |

Python in Excel has security restrictions. For example, you cannot directly use `pandas.read_excel()` to open arbitrary local files. Import external data through Power Query instead.&#x20;

![image](https://www.google.com/s2/favicons?domain=https://support.microsoft.com\&sz=32)

Microsoft Support+1



## **7. Check whether your Excel supports Python**

Python in Excel requires an eligible Microsoft 365 subscription and supported Excel version. Availability differs between Business, Education, Personal and Family subscriptions.

![image](https://www.google.com/s2/favicons?domain=https://support.microsoft.com\&sz=32)


## **8. Suggested lessons for your Microsoft Excel Mastery Series**

I recommend adding a separate module:

**Python in Excel: Learn Python for Data Analysis**

1. Introduction to Python in Excel
2. Enabling Python in Excel
3. Python Syntax and Basic Operations
4. Working with Excel Data Using `xl()`
5. Data Analysis Using Pandas
6. Data Cleaning Using Python
7. Statistical Analysis Using Python
8. Data Visualization Using Matplotlib
9. Data Analysis Using Seaborn
10. Introduction to Machine Learning in Excel
11. Practical Projects Using Python and Excel

## Further Reading

- [Excel Formulas: Create and Use Formulas in Spreadsheets](formulas.md)
- [Excel Functions and Formulas](functions.md)

## References and Bibliography

- [Introduction to Python in Excel - Microsoft Support](https://support.microsoft.com/en-us/office/introduction-to-python-in-excel-55643c2e-ff56-4168-b1ce-9428c8308545)
- [Get started with Python in Excel - Microsoft Support](https://support.microsoft.com/en-us/office/get-started-with-python-in-excel-a33fbcbe-065b-41d3-82cf-23d05397f53d)
- [Python in Excel availability](https://support.microsoft.com/en-us/excel/python/python-in-excel-availability?trk=article-ssr-frontend-pulse_little-text-block\)
- [Introduction to Python - Training \| Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/intro-to-python/)
- [Python in Excel keyboard shortcuts - Microsoft Support](https://support.microsoft.com/en-us/office/python-in-excel-keyboard-shortcuts-62e3e455-c233-443d-87bb-d7456988c904)
- [Python in Excel DataFrames - Microsoft Support](https://support.microsoft.com/en-us/office/python-in-excel-dataframes-a10495b2-8372-4f0f-9179-32771fe0dc04)
- [Create Python in Excel Plots and Charts - Microsoft Support](https://support.microsoft.com/en-us/office/create-python-in-excel-plots-and-charts-798b5e8d-ce45-4451-8da3-f269cdad5cff)
- [Use Power Query data with Python in Excel - Microsoft Support](https://support.microsoft.com/en-us/office/use-power-query-data-with-python-in-excel-028dbcd4-76c5-4aa4-831d-0e211fefc0a2)
- [Open-source libraries and Python in Excel](https://support.microsoft.com/en-us/office/open-source-libraries-and-python-in-excel-c817c897-41db-40a1-b9f3-d5ffe6d1bf3e)
- [Data security and Python in Excel](https://support.microsoft.com/en-us/office/data-security-and-python-in-excel-33cc88a4-4a87-485e-9ff9-f35958278327)