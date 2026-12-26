---
layout: page
title: "Python Datasets: Built-In Examples and Data Sources"
description: "Explore sample datasets in scikit-learn, Seaborn, statsmodels, and TensorFlow. Learn how to load local CSV files and download datasets for Python practice."
keywords: "Python datasets, sample datasets for Python, scikit-learn datasets, Seaborn datasets, statsmodels datasets, TensorFlow datasets, Kaggle datasets, pandas read_csv, Python data analysis"
toc: toc/python.html
---

Python datasets are collections of related values that you can inspect, clean, visualize, and use in programs. They may be included with a library, downloaded from an online repository, or stored in files such as CSV and Excel workbooks.

This guide introduces common dataset sources and shows how to load their data with Python. Before using a dataset in a project, check who published it, when it was collected, what each column means, and what license or use restrictions apply.

## Sample Datasets Included with Python Libraries

Several Python libraries provide small datasets for tutorials and practice. Some are available with the package; others are downloaded when requested.

### scikit-learn datasets

scikit-learn includes small, standard datasets that can be loaded without fetching a file from another website. These are useful for learning and demonstrations; small teaching datasets may not represent the full range of data found in real applications [1].

| Dataset | Example use |
|---|---|
| Iris | Practice classification and exploratory analysis with flower measurements. |
| Wine | Practice classification with chemical measurements. |
| Diabetes | Practice regression with a quantitative disease-progression target. |
| Breast cancer | Practice binary classification with tumor measurements. |

```python
from sklearn.datasets import load_iris

iris = load_iris(as_frame=True)
print(iris.data.head())
```

`load_iris()` returns the Iris data. The `as_frame=True` argument asks scikit-learn to provide the features as a pandas DataFrame. `head()` displays the first five rows.

**Note:** The Boston Housing loader was deprecated in scikit-learn 1.0 and removed in 1.2. Scikit-learn maintainers discourage using this dataset except when teaching its ethical problems. Use a maintained alternative for ordinary regression practice [2].

### Seaborn example datasets

Seaborn offers datasets such as Titanic, Tips, Flights, and Penguins. Its `load_dataset()` function reads an example dataset from Seaborn's online repository, so the first load generally needs an internet connection. The function can cache data locally for later use [3].

```python
import seaborn as sns

penguins = sns.load_dataset("penguins")
print(penguins.head())
```

This loads the Penguins sample as a pandas DataFrame and displays its first five rows. If the download cannot run, check your internet connection or use a local copy of the data.

### statsmodels datasets

statsmodels provides datasets for examples, tutorials, and statistical modeling. Its dataset loaders can return data in pandas objects [4].

```python
import statsmodels.api as sm

longley = sm.datasets.longley.load_pandas().data
print(longley.head())
```

Here, `load_pandas()` loads the Longley dataset with pandas support, and `.data` accesses its DataFrame.

### TensorFlow datasets

TensorFlow includes loaders for datasets used in machine-learning examples. MNIST contains handwritten digit images, while CIFAR-10 contains small color images grouped into ten classes [5], [6].

```python
import tensorflow as tf

(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
print(x_train.shape, x_test.shape)
```

The loader returns training and test images with their labels. The expected image shapes are `(60000, 28, 28)` for training and `(10000, 28, 28)` for testing [5]. Loading the dataset may download it the first time and store it in the local Keras cache.

## Load a Dataset from a Local File

Pandas does not provide a built-in collection of sample datasets. It provides functions for reading data from files and other sources. For example, `read_csv()` reads comma-separated values into a DataFrame [7].

```python
from io import StringIO

import pandas as pd

csv_text = StringIO("""student_id,name,score
101,Amina,87
102,Usman,91
""")

students = pd.read_csv(csv_text)
print(students)
```

Expected output:

```text
   student_id   name  score
0         101  Amina     87
1         102  Usman     91
```

`StringIO` lets this short example treat text as if it were a file. In a project, you can replace `csv_text` with a file path such as `"data/students.csv"`:

```python
students = pd.read_csv("data/students.csv")
```

The CSV file must exist at that path. See [Loading and Handling Datasets in Pandas](/python/pandas/loading-handling-datasets-pandas) for more file formats and loading options.

## Download a Dataset from Kaggle

Kaggle hosts datasets published by its community. You can use the Kaggle command-line tool to download a dataset. Install the tool and sign in first; Kaggle requires authentication for API access, and some datasets also have access conditions [8].

```bash
python -m pip install kaggle
kaggle auth login
kaggle datasets download -d owner/dataset-name
```

Replace `owner/dataset-name` with the dataset identifier shown on its Kaggle page. Review the dataset's license and terms before using or sharing its files. Keep API credentials private.

## Dataset Ideas for Practice

The following names can help you find datasets for different kinds of analysis. A name may refer to several versions from different publishers, so inspect the specific dataset page before downloading it.

| Practice area | Dataset ideas |
|---|---|
| Classification and prediction | Titanic passengers, employee attrition, credit-card fraud, heart disease, student performance |
| Regression and forecasting | California housing, retail sales, COVID-19 case records, Uber pickup records |
| Exploration and clustering | NYC Airbnb listings, World Happiness data, mall customers, Superstore sales, Global Terrorism Database |
| Text and recommendation | Netflix movies and TV shows, Amazon product reviews |

When selecting a dataset, check its source, collection date, column definitions, missing values, license, and whether the data contains personal or sensitive information. A dataset that works well for a classroom example may not be suitable for making real-world decisions.

## Related Articles

- [Load CSV, Excel, JSON, SQL, and other data into pandas](/python/pandas/loading-handling-datasets-pandas)
- [Data Visualization in Python](/python/data-visualization)
- [Introduction to Regression and Regression Models](/python/statistics/regression-model)

## References

[1] scikit-learn developers, “Toy datasets,” *scikit-learn Documentation*. [Online]. Available: https://scikit-learn.org/stable/datasets/toy_dataset.html. [Accessed: Dec. 26, 2026].

[2] scikit-learn developers, “sklearn.datasets.load_boston,” *scikit-learn Documentation*, version 1.1. [Online]. Available: https://scikit-learn.org/1.1/modules/generated/sklearn.datasets.load_boston.html. [Accessed: Dec. 26, 2026].

[3] seaborn developers, “seaborn.load_dataset,” *seaborn Documentation*. [Online]. Available: https://seaborn.pydata.org/generated/seaborn.load_dataset.html. [Accessed: Dec. 26, 2026].

[4] statsmodels developers, “The Datasets Package,” *statsmodels Documentation*. [Online]. Available: https://www.statsmodels.org/stable/datasets/index.html. [Accessed: Dec. 26, 2026].

[5] TensorFlow, “tf.keras.datasets.mnist.load_data,” *TensorFlow API Documentation*. [Online]. Available: https://www.tensorflow.org/api_docs/python/tf/keras/datasets/mnist/load_data. [Accessed: Dec. 26, 2026].

[6] TensorFlow, “tf.keras.datasets.cifar10.load_data,” *TensorFlow API Documentation*. [Online]. Available: https://www.tensorflow.org/api_docs/python/tf/keras/datasets/cifar10/load_data. [Accessed: Dec. 26, 2026].

[7] pandas development team, “pandas.read_csv,” *pandas Documentation*. [Online]. Available: https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html. [Accessed: Dec. 26, 2026].

[8] Kaggle, “Getting Started on Kaggle.” [Online]. Available: https://www.kaggle.com/docs/api. [Accessed: Dec. 26, 2026].
