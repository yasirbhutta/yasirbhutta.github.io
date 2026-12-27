---
layout: page
title: "Introduction to Matplotlib in Python"
description: "Learn Matplotlib in Python from scratch. Understand data visualization, create your first plot, customize charts, and save figures with practical examples and exercises."
keywords: "Matplotlib, Python Matplotlib tutorial, Matplotlib for beginners, Python data visualization, matplotlib.pyplot, Python plotting, Python charts"
---

# Introduction to Matplotlib in Python

Matplotlib is one of the most widely used Python libraries for data visualization. It allows programmers, students, researchers, and data analysts to represent data visually using charts, graphs, and plots.

In this lesson, you will learn the fundamentals of Matplotlib, create your first plot, customize its appearance, and save it as an image.

**Prerequisites:** Basic Python programming and lists.

**Difficulty Level:** Beginner

**Estimated Learning Time:** 30–45 minutes

## 1. Learning Objectives

By the end of this lesson, you will be able to:

- Define Matplotlib and explain its purpose.
- Understand the importance of data visualization.
- Identify different types of charts.
- Install and import Matplotlib.
- Create simple plots using `matplotlib.pyplot`.
- Identify the basic components of a Matplotlib figure.
- Customize plots using titles, labels, colors, and markers.
- Save plots as image files.
- Identify and resolve common Matplotlib errors.

## 2. What Is Matplotlib?

**Matplotlib** is an open-source Python library used to create static, animated, and interactive visualizations.

It provides tools for creating different types of charts, including line charts, bar charts, scatter plots, histograms, and pie charts.

Matplotlib was originally developed by John D. Hunter and is widely used in scientific computing, data analysis, machine learning, and education.

### 2.1 What Is Data Visualization?

**Data visualization** is the process of representing data using graphical elements such as charts, graphs, and plots to make information easier to understand and analyze.

Consider the following sales data:

| Month | Sales |
|-------|------:|
| January | 100 |
| February | 150 |
| March | 120 |
| April | 200 |
| May | 250 |

Although the table provides exact values, a line chart can make it easier to identify increasing or decreasing sales trends.

### 2.2 Why Is Data Visualization Important?

Data visualization helps us:

- Understand large amounts of data.
- Identify patterns and trends.
- Compare different categories.
- Detect unusual values and outliers.
- Communicate information effectively.
- Make data-driven decisions.

### 2.3 Why Use Matplotlib?

Matplotlib offers several advantages:

- Free and open-source.
- Easy to use for basic visualizations.
- Supports many types of charts.
- Provides extensive customization options.
- Works with Python lists, NumPy arrays, and Pandas DataFrames.
- Supports exporting plots in multiple file formats.
- Integrates with Jupyter Notebook and Google Colab.
- Available on Windows, Linux, and macOS.

### 2.4 Real-World Applications of Matplotlib

| Application Area | Example |
|------------------|---------|
| Education | Visualizing student marks and attendance |
| Business | Comparing monthly sales and revenue |
| Healthcare | Analyzing patient health measurements |
| Finance | Visualizing stock prices |
| Weather | Displaying daily temperature changes |
| Scientific Research | Presenting experimental results |
| Machine Learning | Visualizing model performance |
| Government | Analyzing population statistics |
| Sports | Comparing player performance |

## 3. Types of Charts in Matplotlib

Matplotlib supports various types of charts. Each chart serves a different purpose.

| Chart Type | Matplotlib Function | Purpose | Example |
|------------|---------------------|---------|---------|
| Line Chart | `plt.plot()` | Shows trends and changes | Monthly sales |
| Bar Chart | `plt.bar()` | Compares categories | Student marks |
| Horizontal Bar Chart | `plt.barh()` | Compares categories horizontally | Department enrollment |
| Scatter Plot | `plt.scatter()` | Shows relationships between variables | Study hours and marks |
| Histogram | `plt.hist()` | Shows frequency distribution | Distribution of exam marks |
| Pie Chart | `plt.pie()` | Shows proportions of a whole | Monthly expenses |
| Box Plot | `plt.boxplot()` | Summarizes data distribution | Exam score distribution |

### 3.1 Line Chart

A line chart connects data points using lines. It is commonly used to visualize trends and changes over time.

**Examples:**

- Daily temperature
- Monthly sales
- Annual population growth

### 3.2 Bar Chart

A bar chart uses rectangular bars to compare values across different categories.

**Examples:**

- Marks in different subjects
- Number of students in each department
- Sales of different products

### 3.3 Scatter Plot

A scatter plot displays individual data points to help identify relationships between two numerical variables.

**Examples:**

- Study hours and examination marks
- Advertising expenses and sales
- Height and weight

### 3.4 Histogram

A histogram groups numerical data into intervals called bins and displays the frequency of values within each interval.

**Examples:**

- Age distribution
- Examination marks distribution
- Salary distribution

### 3.5 Pie Chart

A pie chart represents data as slices of a circle. Each slice represents a proportion of the total.

**Examples:**

- Monthly household expenses
- Market share
- Budget allocation

### 3.6 Box Plot

A box plot summarizes the distribution of numerical data using the median, quartiles, whiskers, and potential outliers.

**Examples:**

- Comparing examination results
- Analyzing salary distributions
- Comparing experimental measurements

> Detailed explanations and practical examples of each chart type will be covered in separate lessons.

## 4. Installing Matplotlib

Matplotlib is a third-party Python library. It is not part of the Python standard library, so you may need to install it before using it.

### 4.1 Install Matplotlib Using pip

Open Command Prompt, PowerShell, or a terminal and execute:

```bash
python -m pip install matplotlib
```

Alternatively, you can use:

```bash
pip install matplotlib
```

On Windows, if the `python` command is unavailable, try:

```bash
py -m pip install matplotlib
```

### 4.2 Install Matplotlib Using Anaconda

If you are using Anaconda, execute:

```bash
conda install matplotlib
```

### 4.3 Install Matplotlib in Jupyter Notebook

Run the following command in a notebook cell:

```python
%pip install matplotlib
```

### 4.4 Using Matplotlib in Google Colab

Matplotlib is generally preinstalled in Google Colab. You can start using it by importing the library.

If installation is required, execute:

```python
%pip install matplotlib
```

### 4.5 Verify Matplotlib Installation

Run the following Python program:

```python
import matplotlib

print(matplotlib.__version__)
```

**Expected Output:**

The program displays the installed version of Matplotlib.

The exact version number may vary depending on your installation.

#### Understand

- `import matplotlib` imports the Matplotlib package.
- `matplotlib.__version__` returns the installed version.
- `print()` displays the version on the screen.

#### Observe

- Run the program and check whether Matplotlib is installed.
- Observe the version number displayed.

#### Modify

- Add a descriptive message before the version number.
- Display the version using an f-string.

## 5. Introduction to matplotlib.pyplot

Matplotlib contains several modules for creating and managing visualizations.

One of the most commonly used modules is `pyplot`.

**matplotlib.pyplot** is a module that provides a collection of functions for creating, customizing, displaying, and saving plots.

### 5.1 Importing pyplot

The standard way to import `pyplot` is:

```python
import matplotlib.pyplot as plt
```

### 5.2 Understanding the Import Statement

| Component | Description |
|-----------|-------------|
| `import` | Python keyword used to import a module |
| `matplotlib` | The Matplotlib package |
| `pyplot` | A module for creating plots |
| `as` | Python keyword used to define an alias |
| `plt` | A commonly used alias for pyplot |

### 5.3 Why Do We Use plt?

The alias `plt` makes code shorter and easier to read.

Without an alias:

```python
import matplotlib.pyplot

matplotlib.pyplot.plot([1, 2, 3], [10, 20, 30])
matplotlib.pyplot.show()
```

With an alias:

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [10, 20, 30])
plt.show()
```

Both examples perform the same operation.

Using `plt` is a widely followed convention in Python programming.

### 5.4 Difference Between Matplotlib and pyplot

| Matplotlib | pyplot |
|------------|--------|
| A complete data visualization library | A module within Matplotlib |
| Contains multiple modules and classes | Provides convenient plotting functions |
| Supports low-level and high-level plotting interfaces | Provides a state-based plotting interface |
| Imported using `import matplotlib` | Imported using `import matplotlib.pyplot as plt` |

## 6. Creating Your First Plot

The `plot()` function is commonly used to create line plots.

### 6.1 Syntax

```python
plt.plot(x, y)
plt.show()
```

Where:

- `x` represents the values along the horizontal axis.
- `y` represents the values along the vertical axis.
- `plt.plot()` creates the plot.
- `plt.show()` displays the figure.

### Example 1: Creating a Simple Line Chart

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 40]

plt.plot(x, y)

plt.show()
```

### Expected Output

A line chart containing five data points connected by lines.

The horizontal axis represents the values in `x`, while the vertical axis represents the values in `y`.

### Understand

| Statement | Explanation |
|-----------|-------------|
| `import matplotlib.pyplot as plt` | Imports the pyplot module |
| `x = [1, 2, 3, 4, 5]` | Defines the horizontal axis values |
| `y = [10, 20, 15, 30, 40]` | Defines the vertical axis values |
| `plt.plot(x, y)` | Creates a line plot |
| `plt.show()` | Displays the figure |

The corresponding data points are:

| X | Y |
|--:|--:|
| 1 | 10 |
| 2 | 20 |
| 3 | 15 |
| 4 | 30 |
| 5 | 40 |

### Observe

Run the program and observe:

- How the X and Y values are represented.
- How the data points are connected.
- Where the line increases or decreases.
- The minimum and maximum data values.
- How Matplotlib automatically selects axis limits.

### Modify

Modify the program to:

1. Change the values in the `y` list.
2. Add two more data points.
3. Use decreasing values.
4. Use negative values.
5. Observe how each modification affects the plot.

> **Important:** The X and Y lists must contain the same number of elements when plotting paired data.

### Example 2: Plotting Without Explicit X Values

Matplotlib can automatically generate X values when only Y values are provided.

```python
import matplotlib.pyplot as plt

marks = [65, 75, 80, 70, 90]

plt.plot(marks)

plt.show()
```

### Expected Output

A line chart with five data points. The automatically generated X values are `0, 1, 2, 3, 4`.

### Understand

When only one list is provided to `plt.plot()`, Matplotlib treats it as the Y values and generates X values starting from zero.

The previous example is equivalent to:

```python
plt.plot([0, 1, 2, 3, 4], marks)
```

### Observe

- Notice that the horizontal axis starts with the index value zero.
- Observe the relationship between list indices and plotted values.

### Modify

1. Add three more marks to the list.
2. Provide explicit X values starting from one.
3. Compare the two plots.

## 7. Understanding the Anatomy of a Matplotlib Plot

A Matplotlib visualization consists of several components.

Understanding these components helps you create and customize charts effectively.

### 7.1 Figure

A **Figure** is the top-level container that holds all the elements of a visualization.

A figure may contain one or more Axes.

### 7.2 Axes

An **Axes** is the plotting area where data is displayed.

Despite its plural-looking name, an Axes object represents a single plotting area.

A typical two-dimensional Axes contains an X-axis and a Y-axis.

### 7.3 Axis

An **Axis** represents the scale and direction used to display numerical or categorical values.

- **X-axis:** Usually represents horizontal values.
- **Y-axis:** Usually represents vertical values.

### 7.4 Title

A title describes the purpose or subject of a chart.

### 7.5 Axis Labels

Axis labels describe the information represented by each axis.

For example:

- X-axis label: Month
- Y-axis label: Sales

### 7.6 Legend

A legend identifies different data series displayed in a chart.

### 7.7 Ticks and Tick Labels

Ticks are marks along an axis that indicate specific positions.

Tick labels display the corresponding values or category names.

### 7.8 Grid

A grid consists of horizontal or vertical reference lines that make it easier to interpret plotted values.

### 7.9 Marker

A marker is a graphical symbol used to represent an individual data point.

### 7.10 Summary of Plot Components

| Component | Description |
|-----------|-------------|
| Figure | The entire visualization container |
| Axes | An individual plotting area |
| Axis | A coordinate scale |
| Title | Describes the chart |
| Axis Label | Describes the information on an axis |
| Legend | Identifies data series |
| Tick | Marks a position along an axis |
| Tick Label | Displays a value or category |
| Grid | Provides visual reference lines |
| Marker | Represents a data point |

### Figure vs. Axes vs. Axis

These three terms are important in Matplotlib.

| Term | Meaning |
|------|---------|
| Figure | The entire drawing area |
| Axes | A single chart or plotting area |
| Axis | An individual coordinate scale |

A Figure can contain multiple Axes, and a typical two-dimensional Axes contains two Axis objects.

```text
Figure
│
├── Axes 1
│   ├── X-axis
│   ├── Y-axis
│   ├── Title
│   └── Data
│
└── Axes 2
    ├── X-axis
    ├── Y-axis
    ├── Title
    └── Data
```

## 8. Customizing Your First Plot

Matplotlib provides several functions and parameters to customize the appearance of charts.

### Example 3: Monthly Sales Chart

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May"]
sales = [100, 150, 120, 200, 250]

plt.plot(
    months,
    sales,
    color="blue",
    marker="o",
    linestyle="-",
    linewidth=2,
    label="Sales"
)

plt.title("Monthly Sales")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.legend()
plt.grid(True)

plt.show()
```

### Expected Output

A customized line chart containing:

- A blue line
- Circular data markers
- A chart title
- X-axis and Y-axis labels
- A legend
- Grid lines

### Understand

#### Plot Parameters

| Parameter | Purpose |
|-----------|---------|
| `color="blue"` | Sets the line color |
| `marker="o"` | Displays circular markers |
| `linestyle="-"` | Uses a solid line |
| `linewidth=2` | Sets the line width |
| `label="Sales"` | Defines the data series label |

#### Customization Functions

| Function | Purpose |
|----------|---------|
| `plt.title()` | Adds a chart title |
| `plt.xlabel()` | Adds an X-axis label |
| `plt.ylabel()` | Adds a Y-axis label |
| `plt.legend()` | Displays the legend |
| `plt.grid(True)` | Enables grid lines |

### Observe

Run the program and observe:

- How the month names appear on the X-axis.
- How markers highlight individual data points.
- How the title describes the chart.
- How grid lines improve readability.
- How the legend identifies the data series.

### Modify

1. Change the line color to green.
2. Change the marker to a square.
3. Use a dashed line.
4. Increase the line width to three.
5. Disable the grid.
6. Add sales data for June.

### 8.1 Common Colors

Matplotlib supports named colors, hexadecimal color codes, and other color formats.

| Color | Example |
|-------|---------|
| Blue | `color="blue"` |
| Red | `color="red"` |
| Green | `color="green"` |
| Orange | `color="orange"` |
| Black | `color="black"` |
| Purple | `color="purple"` |
| Custom Color | `color="#3498db"` |

### 8.2 Common Markers

| Marker | Description |
|--------|-------------|
| `"o"` | Circle |
| `"s"` | Square |
| `"^"` | Triangle |
| `"*"` | Star |
| `"x"` | X marker |
| `"+"` | Plus |
| `"D"` | Diamond |
| `"."` | Point |

### 8.3 Common Line Styles

| Line Style | Description |
|------------|-------------|
| `"-"` | Solid line |
| `"--"` | Dashed line |
| `":"` | Dotted line |
| `"-."` | Dash-dot line |

### Example 4: Displaying Multiple Data Series

Matplotlib allows you to display multiple data series on the same chart.

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May"]

sales_2025 = [100, 150, 120, 200, 250]
sales_2026 = [130, 180, 160, 230, 300]

plt.plot(
    months,
    sales_2025,
    marker="o",
    label="2025"
)

plt.plot(
    months,
    sales_2026,
    marker="s",
    label="2026"
)

plt.title("Sales Comparison")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.legend()
plt.grid(True)

plt.show()
```

### Expected Output

A line chart displaying two separate lines representing sales for 2025 and 2026.

### Understand

- Each call to `plt.plot()` adds a data series to the current Axes.
- The `label` parameter assigns a name to each data series.
- `plt.legend()` displays the names of both series.
- Different markers help distinguish the two lines.

### Observe

- Compare the sales values for both years.
- Identify the month with the highest sales.
- Observe how the legend identifies each line.

### Modify

1. Add sales data for 2027.
2. Assign a different color to each line.
3. Use different line styles.
4. Change the chart title.
5. Identify which year has the highest sales.

## 9. Common Matplotlib Functions

The following functions are commonly used when working with `matplotlib.pyplot`.

### 9.1 Plotting Functions

| Function | Description |
|----------|-------------|
| `plt.plot()` | Creates a line plot |
| `plt.bar()` | Creates a vertical bar chart |
| `plt.barh()` | Creates a horizontal bar chart |
| `plt.scatter()` | Creates a scatter plot |
| `plt.hist()` | Creates a histogram |
| `plt.pie()` | Creates a pie chart |
| `plt.boxplot()` | Creates a box plot |

### 9.2 Customization Functions

| Function | Description |
|----------|-------------|
| `plt.title()` | Sets the chart title |
| `plt.xlabel()` | Sets the X-axis label |
| `plt.ylabel()` | Sets the Y-axis label |
| `plt.legend()` | Displays a legend |
| `plt.grid()` | Configures grid lines |
| `plt.xlim()` | Sets the X-axis limits |
| `plt.ylim()` | Sets the Y-axis limits |
| `plt.xticks()` | Configures X-axis ticks |
| `plt.yticks()` | Configures Y-axis ticks |

### 9.3 Figure Management Functions

| Function | Description |
|----------|-------------|
| `plt.figure()` | Creates or activates a figure |
| `plt.subplots()` | Creates a figure and one or more Axes |
| `plt.show()` | Displays open figures |
| `plt.savefig()` | Saves the current figure to a file |
| `plt.close()` | Closes a figure |
| `plt.clf()` | Clears the current figure |

### 9.4 General Plotting Workflow

Most basic Matplotlib programs follow these steps:

```text
Import Matplotlib
        ↓
Prepare the Data
        ↓
Create the Plot
        ↓
Customize the Plot
        ↓
Save the Plot (Optional)
        ↓
Display the Plot
```

## 10. Saving a Plot as an Image

Matplotlib allows you to save visualizations in different file formats.

The `savefig()` function is used to save a figure.

### 10.1 Syntax

```python
plt.savefig("filename.png")
```

### Example 5: Saving a Monthly Sales Chart

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr"]
sales = [100, 150, 120, 200]

plt.plot(months, sales, marker="o")

plt.title("Monthly Sales")
plt.xlabel("Month")
plt.ylabel("Sales")

plt.savefig("monthly_sales.png", dpi=300)

plt.show()
```

### Expected Output

The program:

- Creates a monthly sales chart.
- Saves the chart as `monthly_sales.png`.
- Displays the chart.

The image is saved in the current working directory unless another path is specified.

### Understand

- `plt.savefig()` saves the current figure.
- `"monthly_sales.png"` specifies the output filename.
- `dpi=300` specifies the resolution for raster image output.
- `plt.show()` displays the figure.

### Observe

- Locate the generated image file.
- Open the image using an image viewer.
- Compare the saved image with the displayed chart.

### Modify

1. Change the output filename.
2. Save the chart in PDF format.
3. Save the chart in SVG format.
4. Compare images saved using `dpi=100` and `dpi=300`.

### 10.2 Supported File Formats

Common output formats include:

| Format | Extension | Typical Use |
|--------|-----------|-------------|
| PNG | `.png` | Websites and presentations |
| JPEG | `.jpg` | General image sharing |
| PDF | `.pdf` | Reports and printing |
| SVG | `.svg` | Scalable graphics |
| TIFF | `.tiff` | High-quality raster images |

Available formats may depend on the Matplotlib backend.

### 10.3 What Is DPI?

**DPI (Dots Per Inch)** is a measure commonly used to specify image output resolution.

For raster images, a higher DPI generally produces more pixels for the same figure size.

```python
plt.savefig("chart.png", dpi=300)
```

| DPI | Typical Use |
|----:|-------------|
| 72 | Basic screen display |
| 100 | General digital use |
| 150 | Presentations |
| 300 | High-quality printing |
| 600 | Detailed raster output |

Higher DPI values generally increase raster image file size.

Vector formats such as SVG and PDF can scale vector elements without losing quality.

> **Best Practice:** Call `plt.savefig()` before `plt.show()` because a blocking `show()` call may close and unregister the figure.

## 11. Common Errors and Troubleshooting

### 11.1 Matplotlib Is Not Installed

**Error:**

```text
ModuleNotFoundError: No module named 'matplotlib'
```

**Cause:**

Matplotlib is not installed in the Python environment being used.

**Solution:**

```bash
python -m pip install matplotlib
```

Make sure that Matplotlib is installed in the same Python environment that runs your program.

### 11.2 Unequal X and Y List Lengths

**Incorrect Code:**

```python
import matplotlib.pyplot as plt

x = [1, 2, 3]
y = [10, 20]

plt.plot(x, y)
plt.show()
```

**Error:**

```text
ValueError: x and y must have same first dimension
```

**Correct Code:**

```python
import matplotlib.pyplot as plt

x = [1, 2, 3]
y = [10, 20, 30]

plt.plot(x, y)
plt.show()
```

### 11.3 Missing plt.show()

**Incorrect Code:**

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [10, 20, 30])
```

In a standalone Python script, the chart may not appear.

**Solution:**

```python
plt.show()
```

Jupyter Notebook and Google Colab may display plots automatically.

### 11.4 Incorrect Function Name

**Incorrect Code:**

```python
plt.Plot([1, 2, 3])
```

**Correct Code:**

```python
plt.plot([1, 2, 3])
```

Python is case-sensitive.

### 11.5 Missing Import Statement

**Incorrect Code:**

```python
plt.plot([1, 2, 3])
```

**Error:**

```text
NameError: name 'plt' is not defined
```

**Solution:**

```python
import matplotlib.pyplot as plt
```

### 11.6 Incorrect Python Filename

Avoid naming your Python program:

```text
matplotlib.py
```

This filename may conflict with the installed Matplotlib package.

Use a descriptive filename instead:

```text
first_plot.py
```

### 11.7 Empty Saved Image

Saving a figure after a blocking `plt.show()` call may produce an empty image.

**Recommended Order:**

```python
plt.plot([1, 2, 3])

plt.savefig("chart.png")

plt.show()
```

### 11.8 Troubleshooting Summary

| Problem | Possible Solution |
|---------|-------------------|
| Matplotlib not found | Install Matplotlib |
| Plot not displayed | Add `plt.show()` |
| X and Y lengths differ | Use equal-length data sequences |
| Function not recognized | Check spelling and capitalization |
| `plt` is not defined | Import pyplot |
| Empty saved image | Save before displaying |
| Import conflict | Rename the Python source file |
| Chart window unavailable | Use a suitable graphical environment or save the figure |

## 12. Matplotlib vs. Other Visualization Libraries

Python provides several libraries for data visualization.

| Feature | Matplotlib | Seaborn | Plotly | Pandas Plotting |
|---------|------------|---------|--------|-----------------|
| Primary Purpose | General visualization | Statistical visualization | Interactive visualization | Quick tabular data visualization |
| Customization | Extensive | High-level statistical styling | Extensive | Convenient basic customization |
| Interactive Charts | Supported through suitable backends | Primarily Matplotlib-based | Built-in interactive features | Depends on plotting backend |
| Common Data Sources | Lists, arrays, DataFrames | DataFrames and arrays | Lists, arrays, DataFrames | Series and DataFrames |
| Typical Use | Education and scientific computing | Statistical analysis | Interactive dashboards | Exploratory data analysis |

### Which Library Should Beginners Learn First?

Matplotlib is a good starting point because it introduces fundamental plotting concepts and provides extensive control over visualizations.

After learning Matplotlib, students can explore Seaborn, Plotly, and other visualization libraries.

## 13. Key Terms and Definitions

| Term | Definition |
|------|------------|
| Data Visualization | Representing data graphically to communicate information |
| Matplotlib | An open-source Python library for data visualization |
| pyplot | A Matplotlib module providing convenient plotting functions |
| Plot | A graphical representation of data |
| Figure | The top-level container for a visualization |
| Axes | An individual plotting area within a Figure |
| Axis | A coordinate scale used to represent values |
| Data Point | An individual observation represented in a plot |
| Line Chart | A chart that connects data points using lines |
| Bar Chart | A chart that compares categories using rectangular bars |
| Scatter Plot | A plot that displays individual observations using markers |
| Histogram | A chart that displays the frequency distribution of numerical data |
| Pie Chart | A circular chart representing proportions of a whole |
| Box Plot | A plot that summarizes the distribution of numerical data |
| Marker | A symbol representing an individual data point |
| Legend | A component that identifies plotted data series |
| Grid | Reference lines that improve chart readability |
| Tick | A mark indicating a position on an axis |
| Tick Label | Text displaying the value or category at a tick |
| DPI | Dots per inch, commonly used to specify image output resolution |
| Alias | An alternative name assigned to an imported module |
| Backend | The Matplotlib component responsible for rendering or displaying figures |

## 14. Practice Exercises

### Exercise 1: Plot Five Numbers

**Exercise ID:** MPL-INTRO-001

#### Problem Statement

Write a Python program that creates a line chart using five numerical values.

#### Tasks

1. Import Matplotlib.
2. Create lists containing X and Y values.
3. Plot the values.
4. Display the chart.

#### Requirements

- Use `matplotlib.pyplot`.
- Use Python lists.
- Use `plt.plot()`.
- Use `plt.show()`.

---

### Exercise 2: Visualize Student Marks

**Exercise ID:** MPL-INTRO-002

#### Problem Statement

Write a Python program to visualize the marks obtained by a student in five subjects.

Use the following data:

| Subject | Marks |
|---------|------:|
| English | 75 |
| Mathematics | 90 |
| Computer Science | 95 |
| Physics | 85 |
| Statistics | 80 |

#### Tasks

1. Create a list of subjects.
2. Create a list of marks.
3. Create a bar chart.
4. Add a suitable chart title.
5. Display the chart.

#### Requirements

- Use `plt.bar()`.
- Add X-axis and Y-axis labels.
- Use a suitable color.

---

### Exercise 3: Customize a Temperature Chart

**Exercise ID:** MPL-INTRO-003

#### Problem Statement

Write a Python program to visualize the daily temperature of a city.

Use the following data:

| Day | Temperature (°C) |
|-----|-----------------:|
| Monday | 25 |
| Tuesday | 27 |
| Wednesday | 26 |
| Thursday | 29 |
| Friday | 30 |

#### Tasks

1. Create a line chart.
2. Add a chart title.
3. Label both axes.
4. Enable grid lines.
5. Display circular markers.

#### Requirements

- Use `plt.plot()`.
- Use `marker="o"`.
- Use `plt.grid(True)`.

---

### Exercise 4: Customize Line Colors and Styles

**Exercise ID:** MPL-INTRO-004

#### Problem Statement

Create a line chart showing the number of students enrolled in a department over five years.

#### Tasks

1. Create lists containing years and enrollment values.
2. Set the line color to green.
3. Use square markers.
4. Use a dashed line.
5. Set the line width to three.

#### Requirements

- Use the `color` parameter.
- Use the `marker` parameter.
- Use the `linestyle` parameter.
- Use the `linewidth` parameter.

---

### Exercise 5: Save a Chart as an Image

**Exercise ID:** MPL-INTRO-005

#### Problem Statement

Create a monthly expenses chart and save it as an image file.

#### Tasks

1. Create lists containing month names and expenses.
2. Create a line chart.
3. Add a title and axis labels.
4. Save the chart as `monthly_expenses.png`.
5. Display the chart.

#### Requirements

- Use `plt.savefig()`.
- Set the DPI to 300.
- Save the chart before displaying it.

---

### Exercise 6: Compare Student Performance

**Exercise ID:** MPL-INTRO-006

#### Problem Statement

Create a line chart to compare the marks obtained by two students in five assessments.

| Assessment | Student A | Student B |
|------------|----------:|----------:|
| Quiz 1 | 65 | 70 |
| Quiz 2 | 75 | 80 |
| Assignment | 85 | 75 |
| Midterm | 80 | 90 |
| Final | 95 | 85 |

#### Tasks

1. Create lists for assessments and marks.
2. Plot the marks of both students.
3. Use different colors and markers.
4. Add a legend.
5. Display the chart.

#### Requirements

- Use two calls to `plt.plot()`.
- Add a chart title.
- Add axis labels.
- Enable grid lines.

## 15. Test Your Knowledge

### 15.1 Multiple-Choice Questions (MCQs)

**1. What is Matplotlib primarily used for?**

- A. Database management
- B. Data visualization
- C. Web development
- D. File compression

**2. Which command installs Matplotlib using pip?**

- A. `python install matplotlib`
- B. `import matplotlib`
- C. `pip install matplotlib`
- D. `pip matplotlib`

**3. What is the commonly used alias for matplotlib.pyplot?**

- A. `mp`
- B. `plt`
- C. `py`
- D. `mat`

**4. Which function creates a line plot?**

- A. `plt.line()`
- B. `plt.drawline()`
- C. `plt.plot()`
- D. `plt.graph()`

**5. Which function displays a Matplotlib figure?**

- A. `plt.display()`
- B. `plt.print()`
- C. `plt.open()`
- D. `plt.show()`

**6. Which function adds a title to a chart?**

- A. `plt.heading()`
- B. `plt.title()`
- C. `plt.name()`
- D. `plt.label()`

**7. Which function saves a figure to an image file?**

- A. `plt.save()`
- B. `plt.export()`
- C. `plt.savefig()`
- D. `plt.write()`

**8. What happens when X and Y lists have different lengths in a basic line plot?**

- A. Matplotlib automatically removes extra values.
- B. Matplotlib generates random values.
- C. Matplotlib raises a ValueError.
- D. Matplotlib ignores the Y values.

**9. Which parameter displays circular markers?**

- A. `marker="s"`
- B. `marker="o"`
- C. `marker="x"`
- D. `marker="D"`

**10. What is a Figure in Matplotlib?**

- A. An individual data point
- B. A single axis label
- C. The top-level visualization container
- D. A line color

### Answer Key

| Question | Correct Answer |
|----------|----------------|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | D |
| 6 | B |
| 7 | C |
| 8 | C |
| 9 | B |
| 10 | C |

### 15.2 Short-Answer Questions

1. What is Matplotlib? Explain its purpose.
2. What is data visualization, and why is it important?
3. Differentiate between Figure, Axes, and Axis.
4. What is `matplotlib.pyplot`? Why is the alias `plt` commonly used?
5. Differentiate between `plt.show()` and `plt.savefig()`.

### 15.3 Understand the Code

#### Question 1

Study the following program:

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 20, 30, 40]

plt.plot(x, y)
plt.show()
```

Answer the following questions:

1. What type of chart will be created?
2. How many data points will be plotted?
3. What are the X-axis values?
4. What are the Y-axis values?
5. What is the purpose of `plt.show()`?

#### Question 2

Study the following program:

```python
import matplotlib.pyplot as plt

values = [10, 30, 20, 50]

plt.plot(values, color="red", marker="o")
plt.show()
```

Answer the following questions:

1. What are the automatically generated X values?
2. What is the color of the line?
3. What type of marker is used?
4. How many data points are displayed?
5. What is the maximum Y value?

#### Question 3

Study the following program:

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar"]
sales = [100, 200, 150]

plt.plot(months, sales, label="Sales")

plt.title("Sales Report")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.legend()

plt.savefig("sales.png")
plt.show()
```

Answer the following questions:

1. What is the chart title?
2. What is the X-axis label?
3. What is the Y-axis label?
4. What is the purpose of `plt.legend()`?
5. What file will be created?

### 15.4 Modify the Code

#### Question 1

Modify the following program to include a title, axis labels, green line color, square markers, and grid lines.

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [5, 10, 15, 20, 25]

plt.plot(x, y)
plt.show()
```

#### Question 2

Modify the following program to display two data series and save the chart as `comparison.png`.

```python
import matplotlib.pyplot as plt

years = [2022, 2023, 2024, 2025, 2026]
students = [100, 150, 180, 200, 250]

plt.plot(years, students)

plt.show()
```

Use different colors, markers, and labels for both data series.

### 15.5 Debug the Code

Identify and correct the errors in the following programs.

#### Question 1

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 20, 30]

plt.plot(x, y)
plt.show()
```

#### Question 2

```python
import matplotlib.pyplot as plt

plt.Plot([1, 2, 3], [10, 20, 30])

plt.Show()
```

#### Question 3

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [10, 20, 30])

plt.title("My Chart")

plt.xlabel("X Values"

plt.show()
```

## 16. Frequently Asked Questions (FAQs)

### Is Matplotlib free to use?

Yes. Matplotlib is a free and open-source Python library.

### Is Matplotlib included in Python?

No. Matplotlib is a third-party library and is not part of the Python standard library.

### Can I learn Matplotlib without NumPy?

Yes. Beginners can create plots using ordinary Python lists. NumPy becomes useful when working with larger numerical datasets and mathematical operations.

### Can I use Matplotlib without Pandas?

Yes. Matplotlib can work independently of Pandas.

### Can I use Matplotlib in Google Colab?

Yes. Matplotlib is generally preinstalled in Google Colab.

### What is the difference between plot() and show()?

`plt.plot()` creates a plot, while `plt.show()` displays the figure.

### Can Matplotlib display multiple lines in one chart?

Yes. You can call `plt.plot()` multiple times before displaying the figure.

### Can Matplotlib create interactive charts?

Yes. Matplotlib supports interactive figures through suitable backends and interactive environments.

### Can I save Matplotlib charts as PDF files?

Yes. You can save a figure as a PDF using:

```python
plt.savefig("chart.pdf")
```

### Is Matplotlib useful for machine learning?

Yes. Matplotlib is commonly used to visualize datasets, training progress, model performance, and prediction results.

### What is the difference between a histogram and a bar chart?

A histogram displays the frequency distribution of numerical data grouped into intervals, while a bar chart compares values across categories.

### Is Matplotlib difficult to learn?

Basic Matplotlib plotting is relatively easy for students who understand Python fundamentals and lists. Advanced customization requires additional practice.

## 17. Summary

In this lesson, you learned that:

- Matplotlib is an open-source Python library for data visualization.
- Data visualization helps identify patterns, trends, and relationships.
- Matplotlib supports different types of charts.
- The `pyplot` module provides convenient plotting functions.
- `plt` is the commonly used alias for pyplot.
- `plt.plot()` creates line plots.
- `plt.show()` displays figures.
- A Figure can contain one or more Axes.
- Titles, labels, colors, markers, and legends improve chart readability.
- Multiple data series can be displayed in the same chart.
- `plt.savefig()` saves figures in different file formats.
- X and Y data sequences must have compatible dimensions.

### Quick Reference Cheat Sheet

```python
# Import Matplotlib
import matplotlib.pyplot as plt

# Prepare data
x = [1, 2, 3, 4, 5]
y = [10, 20, 15, 30, 40]

# Create a plot
plt.plot(
    x,
    y,
    color="blue",
    marker="o",
    linestyle="--",
    label="Data"
)

# Customize the plot
plt.title("My First Chart")
plt.xlabel("X Values")
plt.ylabel("Y Values")
plt.legend()
plt.grid(True)

# Save the figure
plt.savefig("chart.png", dpi=300)

# Display the figure
plt.show()
```

## 18. What's Next?

In the next lesson, you will learn about **Matplotlib Line Plots** in detail, including:

- Creating line plots.
- Plotting multiple lines.
- Customizing colors and markers.
- Working with line styles.
- Setting axis limits.
- Customizing tick labels.
- Visualizing real-world data.

## 19. References and Further Reading

- [Official Matplotlib Website](https://matplotlib.org/)
- [Matplotlib Installation Guide](https://matplotlib.org/stable/install/index.html)
- [Matplotlib Quick Start Guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- [Matplotlib pyplot Documentation](https://matplotlib.org/stable/api/pyplot_summary.html)
- [Matplotlib Plot Function](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)
- [Matplotlib Examples Gallery](https://matplotlib.org/stable/gallery/index.html)
- [Matplotlib Savefig Documentation](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html)
- [Python Official Documentation](https://docs.python.org/3/)

## Related Articles

- [Understand Matplotlib Figures and Axes](/python/plots-python/basics/figure-axes)
- [Save Matplotlib Plots to Files](/python/plots-python/basics/saving-plots)
- [Customize Matplotlib Plot Styles](/python/plots-python/basics/plot-styles)
- [Create Line Charts with Matplotlib](/python/plots-python/line-chart/create-line-chart)

## References

[1] Matplotlib, “User Guide,” [Online]. Available: <https://matplotlib.org/stable/users/index.html>.
