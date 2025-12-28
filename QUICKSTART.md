# Quick Start Guide

<!--
Author: RSK World
Website: https://rskworld.in
Email: help@rskworld.in
Phone: +91 93305 39277
-->

## 🚀 Quick Start

Get started with the Healthcare Patient Dataset in minutes!

### Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Run Analysis

```bash
python analyze_patients.py
```

This will:
- Analyze the dataset
- Generate visualizations
- Create an analysis report

### Step 3: Export to Excel (Optional)

```bash
python export_to_excel.py
```

### Step 4: View Interactive Demo

Open `index.html` in your web browser to explore the dataset interactively.

## 📊 What You'll Get

After running the analysis, you'll have:

- **Statistical Summary**: Comprehensive statistics about the dataset
- **Visualizations**: 8+ charts and graphs in the `visualizations/` folder
- **Analysis Report**: Detailed text report in `analysis_report.txt`
- **Excel Export**: Multi-sheet Excel file with summaries

## 💡 Example Usage

```python
import pandas as pd
import numpy as np

# Load the dataset
df = pd.read_csv('healthcare_patients.csv')

# Basic statistics
print(df.describe())

# Filter by outcome
recovered = df[df['outcome'] == 'Recovered']
print(f"Recovered patients: {len(recovered)}")

# Calculate average charges by diagnosis
avg_charges = df.groupby('diagnosis')['charges'].mean()
print(avg_charges)
```

## 📚 Next Steps

1. Explore the dataset using Pandas
2. Create custom visualizations
3. Build predictive models
4. Analyze treatment outcomes
5. Study cost patterns

## 🆘 Need Help?

- Website: https://rskworld.in
- Email: help@rskworld.in
- Phone: +91 93305 39277

---

**Happy Analyzing!** 🎉

