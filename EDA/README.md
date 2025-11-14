# Titanic Data Cleaning & Analysis – Jupyter Notebook (VS Code)

This project is a simple walkthrough of how I cleaned and explored the Titanic dataset using Python inside a Jupyter Notebook running on VS Code. I mainly wanted to understand how to organize the data, handle missing values, and generate some basic visual insights without complicating anything.

# Setup Instructions (VS Code + Jupyter)

1. Install Python 3.8+
- Make sure Python is installed and added to PATH.

2. Install VS Code Extensions

- Python

- Jupyter

3. Create a new workspace folder

titanic_project/
├── data/
│   └── titanic.csv
└── notebook.ipynb


# Install required libraries
1. Open a terminal and run:
- pip install pandas numpy matplotlib seaborn

2. Start the Jupyter Notebook
- Open VS Code → Open the folder → Create a new .ipynb file.

# What This Project Does

1. Inside the notebook, I followed a straightforward flow to understand the dataset:

- Load the Titanic CSV file

import pandas as pd
df = pd.read_csv('data/titanic.csv')


2. Check for missing values
- I looked at how many entries were empty so I could clean them before doing any analysis.

3. Basic Data Cleaning

- Dropped unnecessary columns like Cabin, Ticket, etc.

- Filled missing values in simple numeric fields.

- Converted certain columns to numeric types when needed.

# Exploratory Analysis
1. I plotted a few graphs to understand survival patterns and relationships between numerical features.

2. Correlation Heatmap (Numeric Columns Only)
- The dataset has multiple text-based columns, so I created a heatmap using only the numeric columns to avoid errors.

import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
numeric_df = df.select_dtypes(include=['int64', 'float64'])
sns.heatmap(numeric_df.corr(), annot=True, cmap='coolwarm')
plt.title("Correlation Heatmap")
plt.show()