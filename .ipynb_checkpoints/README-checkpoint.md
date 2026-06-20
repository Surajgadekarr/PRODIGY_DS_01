# PRODIGY_DS_01

## Task 01: Data Visualization using Titanic Dataset

### Objective

Create a bar chart or histogram to visualize the distribution of a categorical or continuous variable.

### Dataset

Titanic Dataset from Kaggle

File Used:

* Titanic-Dataset.csv

### Technologies Used

* Python
* Pandas
* Matplotlib

### Visualizations

#### 1. Gender Distribution (Bar Chart)

A bar chart showing the number of male and female passengers aboard the Titanic.

#### 2. Age Distribution (Histogram)

A histogram showing the distribution of passenger ages.

### Project Structure

```
PRODIGY_DS_01/
│
├── Titanic-Dataset.csv
├── task1.py
├── README.md
└── requirements.txt
```

### Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/PRODIGY_DS_01.git
```

2. Navigate to the project folder

```bash
cd PRODIGY_DS_01
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

```bash
python task1.py
```

### Sample Code

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("Titanic-Dataset.csv")

gender_count = df["Sex"].value_counts()

plt.figure(figsize=(8,5))
plt.bar(gender_count.index, gender_count.values)

plt.title("Gender Distribution of Titanic Passengers")
plt.xlabel("Gender")
plt.ylabel("Count")

plt.show()
```

### Outcome

The project successfully visualizes:

* Distribution of passengers by gender.
* Distribution of passenger ages.

These visualizations help understand the demographic composition of the Titanic dataset and demonstrate basic exploratory data analysis techniques.

### Author

Suraj
