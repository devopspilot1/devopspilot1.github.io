---
title: "Domain 1 Prerequisites: SQL & BigQuery Basics"
description: "A zero-knowledge beginner guide to SQL (SELECT, FROM, WHERE, GROUP BY, ORDER BY, LIMIT), BigQuery table naming, and Google Cloud CLI basics for PMLE Domain 1."
---

# Domain 1 Prerequisites: SQL & BigQuery Basics

← [Back to Domain 1](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

This Domain 1 guide covers the **SQL and Google Cloud basics** you need before starting the BigQuery ML and Low-Code AI tutorials—assuming zero prior SQL experience.

---

## Part 1: Basic SQL Step by Step

BigQuery ML uses **SQL** (Structured Query Language) to read tables and train models. You only need a handful of SQL keywords to get started.

### Step 1 — Understand a SQL table

Suppose we have a table named `flowers` with 6 rows and 4 columns:

| `id` | `sepal_length` | `petal_length` | `species` |
|---|---|---|---|
| `1` | `5.1` | `1.4` | `setosa` |
| `2` | `4.9` | `1.4` | `setosa` |
| `3` | `7.0` | `4.7` | `versicolor` |
| `4` | `6.4` | `4.5` | `versicolor` |
| `5` | `6.3` | `6.0` | `virginica` |
| `6` | `5.8` | `5.1` | `virginica` |

You can run every SQL example below locally using Python's built-in `sqlite3` module (no Google Cloud account needed).

### Step 2 — `SELECT` and `FROM` (choose columns from a table)

- `SELECT` lists the columns you want to see (use `SELECT *` to see **all** columns).
- `FROM` tells SQL which table to read from.

```bash
cat > step2_select.py << 'EOF'
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("CREATE TABLE flowers (id INTEGER, sepal_length REAL, petal_length REAL, species TEXT)")
cur.executemany("INSERT INTO flowers VALUES (?, ?, ?, ?)", [
    (1, 5.1, 1.4, "setosa"),
    (2, 4.9, 1.4, "setosa"),
    (3, 7.0, 4.7, "versicolor"),
    (4, 6.4, 4.5, "versicolor"),
    (5, 6.3, 6.0, "virginica"),
    (6, 5.8, 5.1, "virginica"),
])

for row in cur.execute("SELECT sepal_length, species FROM flowers"):
    print(row)
EOF
python3 step2_select.py
```

**Output:**

```text
(5.1, 'setosa')
(4.9, 'setosa')
(7.0, 'versicolor')
(6.4, 'versicolor')
(6.3, 'virginica')
(5.8, 'virginica')
```

### Step 3 — `WHERE` (filter rows)

`WHERE` keeps only the rows that match a condition (like a spreadsheet filter).

```bash
cat > step3_where.py << 'EOF'
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("CREATE TABLE flowers (id INTEGER, sepal_length REAL, petal_length REAL, species TEXT)")
cur.executemany("INSERT INTO flowers VALUES (?, ?, ?, ?)", [
    (1, 5.1, 1.4, "setosa"),
    (2, 4.9, 1.4, "setosa"),
    (3, 7.0, 4.7, "versicolor"),
    (4, 6.4, 4.5, "versicolor"),
    (5, 6.3, 6.0, "virginica"),
    (6, 5.8, 5.1, "virginica"),
])

for row in cur.execute(
    "SELECT sepal_length, petal_length, species FROM flowers WHERE petal_length > 2.0"
):
    print(row)
EOF
python3 step3_where.py
```

**Output:**

```text
(7.0, 4.7, 'versicolor')
(6.4, 4.5, 'versicolor')
(6.3, 6.0, 'virginica')
(5.8, 5.1, 'virginica')
```

Notice that the two `setosa` rows (`petal_length = 1.4`) were filtered out.

### Step 4 — `GROUP BY` and `AS` (summarize by category)

`GROUP BY` groups rows that share the same value (such as `species`) so you can count or average them. `AS` gives the result column a clean name.

```bash
cat > step4_groupby.py << 'EOF'
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("CREATE TABLE flowers (id INTEGER, sepal_length REAL, petal_length REAL, species TEXT)")
cur.executemany("INSERT INTO flowers VALUES (?, ?, ?, ?)", [
    (1, 5.1, 1.4, "setosa"),
    (2, 4.9, 1.4, "setosa"),
    (3, 7.0, 4.7, "versicolor"),
    (4, 6.4, 4.5, "versicolor"),
    (5, 6.3, 6.0, "virginica"),
    (6, 5.8, 5.1, "virginica"),
])

for row in cur.execute(
    "SELECT species, COUNT(*) AS flower_count FROM flowers GROUP BY species"
):
    print(row)
EOF
python3 step4_groupby.py
```

**Output:**

```text
('setosa', 2)
('versicolor', 2)
('virginica', 2)
```

In ML, `GROUP BY` is used constantly to check **class balance** (making sure you have enough examples of each label).

### Step 5 — `ORDER BY` and `LIMIT` (sort and cap rows)

- `ORDER BY col DESC` sorts from largest to smallest (`ASC` is smallest to largest).
- `LIMIT N` returns only the first `N` rows (very useful for previewing huge tables without scanning everything).

```bash
cat > step5_order_limit.py << 'EOF'
import sqlite3

conn = sqlite3.connect(":memory:")
cur = conn.cursor()
cur.execute("CREATE TABLE flowers (id INTEGER, sepal_length REAL, petal_length REAL, species TEXT)")
cur.executemany("INSERT INTO flowers VALUES (?, ?, ?, ?)", [
    (1, 5.1, 1.4, "setosa"),
    (2, 4.9, 1.4, "setosa"),
    (3, 7.0, 4.7, "versicolor"),
    (4, 6.4, 4.5, "versicolor"),
    (5, 6.3, 6.0, "virginica"),
    (6, 5.8, 5.1, "virginica"),
])

for row in cur.execute(
    "SELECT sepal_length, species FROM flowers ORDER BY sepal_length DESC LIMIT 3"
):
    print(row)
EOF
python3 step5_order_limit.py
```

**Output:**

```text
(7.0, 'versicolor')
(6.4, 'versicolor')
(6.3, 'virginica')
```

---

## Part 2: How BigQuery & BigQuery ML Use SQL

In Google Cloud BigQuery, tables are addressed using three parts separated by dots:

```text
project_id.dataset_name.table_name
```

For example, the public Iris dataset in the Domain 1 lab is:

```text
bigquery-public-data.ml_datasets.iris
```

- `bigquery-public-data` → Google Cloud **project**
- `ml_datasets` → **dataset** (a folder/container for tables and models)
- `iris` → **table**

BigQuery ML extends standard SQL with three commands you will use in the labs:

1. `CREATE OR REPLACE MODEL ... AS SELECT ...` — trains an ML model directly from a `SELECT` query.
2. `ML.EVALUATE(MODEL ...)` — evaluates how well the trained model performs on held-out data.
3. `ML.PREDICT(MODEL ..., (SELECT ...))` — predicts labels or numbers for new rows.

### What are `gcloud` and `bq`?

- `gcloud` — Google Cloud's main CLI tool for selecting your project and enabling APIs (like `bigquery.googleapis.com`).
- `bq` — BigQuery's CLI tool for creating datasets (`bq mk`), listing models (`bq ls -m`), and running SQL (`bq query`).

!!! note "Assumed lab setup"
    The BigQuery ML labs assume `gcloud` and `bq` are already installed, signed in, and configured to your learning project with billing enabled.

---

## Part 3: What is Feature Engineering? (Step by Step)

Raw data is rarely ready for a machine learning model as-is. **Feature engineering** means cleaning missing/messy values, scaling numbers, and transforming raw columns into signals a model can learn from accurately.

### Example: real uncleaned Penguins dataset before cleaning

Using `seaborn`'s built-in `penguins` dataset (`sns.load_dataset("penguins")`) — the same dataset used in Domain 1's BigQuery ML labs — gives us real-world messy data:

- **Real missing values (`NaN`):** `11` rows are missing `sex`, `2` are missing `bill_length_mm`, and `2` are missing `body_mass_g`.
- **Text categories:** `island` (`Torgersen`, `Biscoe`, `Dream`) and `sex` (`Male`, `Female`).
- **Different number scales:** `bill_length_mm` (`~34–59` mm) vs. `body_mass_g` (`~2700–6300` g).

### Cleaning & transformation scenarios

1. **Scenario 1 — Fill missing values (`SimpleImputer`):** Replace missing numeric values with the column average (`strategy="mean"`) and missing text categories with the most common value (`strategy="most_frequent"`).
2. **Scenario 2 — Scale numbers (`StandardScaler`):** Put `bill_length_mm` and `body_mass_g` on the same scale (centered around `0`) so grams (`3750`) do not overpower millimeters (`39.1`).
3. **Scenario 3 — Encode text categories (`OneHotEncoder`):** Turn `island` and `sex` into `0`/`1` columns so ML math can use them.
4. **Other BigQuery ML transformations:** **Bucketizing** (`ML.BUCKETIZE`) groups continuous numbers into ranges (for example, age `27` → `18-30`), and **Feature Crosses** (`ML.FEATURE_CROSS`) combine two categories (for example, `island` + `sex`).

### Try it on the real Penguins dataset (all 344 rows)

Make sure `seaborn` and `scikit-learn` are installed (`pip install seaborn scikit-learn`), then run the script below:

```bash
cat > penguins_feature_engineering.py << 'EOF'
import seaborn as sns
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# Load all 344 rows of the Penguins dataset (4 columns: 2 text + 2 numeric)
df = sns.load_dataset("penguins")[["island", "sex", "bill_length_mm", "body_mass_g"]]
print("Total rows in dataset:", len(df))

# Pick 3 rows to display (rows 3 and 8 contain real missing NaN values)
sample_indices = [0, 3, 8]
print("\n=== 1. SAMPLE RAW ROWS (BEFORE CLEANING) ===")
print(df.iloc[sample_indices].to_string(index=False))

# Pipeline 1: Steps for NUMBER columns (cannot average text, so numbers get their own pipeline)
numeric_pipeline = Pipeline([
    ("fill_missing", SimpleImputer(strategy="mean")),  # Fill missing numbers with column average
    ("scale", StandardScaler()),                       # Put mm and grams on the same scale
])

# Pipeline 2: Steps for TEXT/CATEGORY columns (text needs most-frequent fill + 0/1 encoding)
category_pipeline = Pipeline([
    ("fill_missing", SimpleImputer(strategy="most_frequent")),  # Fill missing text with most common value
    ("encode", OneHotEncoder(sparse_output=False)),             # Turn text into 0/1 columns
])

# ColumnTransformer routes each column group to its matching pipeline and combines the results
preprocessor = ColumnTransformer([
    ("numbers", numeric_pipeline, ["bill_length_mm", "body_mass_g"]),
    ("categories", category_pipeline, ["island", "sex"]),
])

# Learn averages, scales, and category lists from ALL 344 rows
preprocessor.fit(df)

# Transform ALL 344 rows into a clean numeric array
final_all = preprocessor.transform(df)
print("\nFinal transformed table shape (rows, columns):", final_all.shape)

# Read the generated 0/1 column names from the category encoder
cat_names = list(
    preprocessor.named_transformers_["categories"]
    .named_steps["encode"]
    .get_feature_names_out(["island", "sex"])
)

print("\n=== 2. SAME 3 SAMPLE ROWS (AFTER FEATURE ENGINEERING) ===")
print("Columns:", ["bill_length_mm(scaled)", "body_mass_g(scaled)"] + cat_names)
for row in final_all[sample_indices]:
    print(" ", [round(float(v), 2) for v in row])
EOF
python3 penguins_feature_engineering.py
```

**Output:**

```text
Total rows in dataset: 344

=== 1. SAMPLE RAW ROWS (BEFORE CLEANING) ===
   island  sex  bill_length_mm  body_mass_g
Torgersen Male            39.1       3750.0
Torgersen  NaN             NaN          NaN
Torgersen  NaN            34.1       3475.0

Final transformed table shape (rows, columns): (344, 7)

=== 2. SAME 3 SAMPLE ROWS (AFTER FEATURE ENGINEERING) ===
Columns: ['bill_length_mm(scaled)', 'body_mass_g(scaled)', 'island_Biscoe', 'island_Dream', 'island_Torgersen', 'sex_Female', 'sex_Male']
  [-0.89, -0.57, 0.0, 0.0, 1.0, 0.0, 1.0]
  [-0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 1.0]
  [-1.81, -0.91, 0.0, 0.0, 1.0, 0.0, 1.0]
```

What to notice (how the full script works):

1. **Loading the dataset (`sns.load_dataset("penguins")`)**: Loads all **344** real penguin rows and keeps 4 columns (`island`, `sex`, `bill_length_mm`, `body_mass_g`).
2. **Picking 3 sample rows (`sample_indices = [0, 3, 8]`)**: All **344 rows** are cleaned and transformed, but we only print rows `0`, `3`, and `8` because rows `3` and `8` have real missing (`NaN`) values so you can easily compare before and after.
3. **Why 2 pipelines (`numeric_pipeline` and `category_pipeline`)**: Number columns and text columns cannot use the same math:
   - `numeric_pipeline` fills missing numbers with the column average (`SimpleImputer(strategy="mean")`) and then scales them around `0` (`StandardScaler()`).
   - `category_pipeline` fills missing text with the most common word (`SimpleImputer(strategy="most_frequent")`) and then converts each word into `0`/`1` columns (`OneHotEncoder`).
4. **Routing with `ColumnTransformer`**: Acts like a traffic controller — sends `bill_length_mm` and `body_mass_g` through `numeric_pipeline`, sends `island` and `sex` through `category_pipeline`, and joins both results into one clean table.
5. **Learning vs. applying (`fit` vs. `transform`)**:
   - `preprocessor.fit(df)` learns the averages, scales, and category names from all 344 rows (without changing `df` yet).
   - `preprocessor.transform(df)` applies those learned rules to produce the final `(344, 7)` numeric array (`2` scaled number columns + `3` island columns + `2` sex columns = `7` columns total).
6. **Reading the column names (`get_feature_names_out`)**: Reads the exact `0`/`1` column names generated by `OneHotEncoder` (`island_Biscoe`, `island_Dream`, `island_Torgersen`, `sex_Female`, `sex_Male`) so you know what each column in the output array means.
7. **Checking row 2 in the output (`[-0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 1.0]`)**: Row 3 was missing `bill_length_mm`, `body_mass_g`, and `sex`. After cleaning, its numeric columns were filled with the average (`0.0` after scaling), its island is `Torgersen` (`[0, 0, 1]`), and its missing `sex` was filled with the most frequent value `Male` (`[0, 1]`).

What to notice (how the full script works):

1. **Loading the dataset (`sns.load_dataset("penguins")`)**: Loads all **344** real penguin rows and keeps 4 columns (`island`, `sex`, `bill_length_mm`, `body_mass_g`).
2. **Picking 3 sample rows (`sample_indices = [0, 3, 8]`)**: All **344 rows** are cleaned and transformed, but we only print rows `0`, `3`, and `8` because rows `3` and `8` have real missing (`NaN`) values so you can easily compare before and after.
3. **Why 2 pipelines (`numeric_pipeline` and `category_pipeline`)**: Number columns and text columns cannot use the same math:
   - `numeric_pipeline` fills missing numbers with the column average (`SimpleImputer(strategy="mean")`) and then scales them around `0` (`StandardScaler()`).
   - `category_pipeline` fills missing text with the most common word (`SimpleImputer(strategy="most_frequent")`) and then converts each word into `0`/`1` columns (`OneHotEncoder`).
4. **Routing with `ColumnTransformer`**: Acts like a traffic controller — sends `bill_length_mm` and `body_mass_g` through `numeric_pipeline`, sends `island` and `sex` through `category_pipeline`, and joins both results into one clean table.
5. **Learning vs. applying (`fit` vs. `transform`)**:
   - `preprocessor.fit(df)` learns the averages, scales, and category names from all 344 rows (without changing `df` yet).
   - `preprocessor.transform(df)` applies those learned rules to produce the final `(344, 7)` numeric array (`2` scaled number columns + `3` island columns + `2` sex columns = `7` columns total).
6. **Reading the column names (`get_feature_names_out`)**: Reads the exact `0`/`1` column names generated by `OneHotEncoder` (`island_Biscoe`, `island_Dream`, `island_Torgersen`, `sex_Female`, `sex_Male`) so you know what each column in the output array means.
7. **Checking row 2 in the output (`[-0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 1.0]`)**: Row 3 was missing `bill_length_mm`, `body_mass_g`, and `sex`. After cleaning, its numeric columns were filled with the average (`0.0` after scaling), its island is `Torgersen` (`[0, 0, 1]`), and its missing `sex` was filled with the most frequent value `Male` (`[0, 1]`).

### What happens if you skip feature engineering?

| Skipped step | Real impact on your model |
|---|---|
| **Missing value cleaning** | Many models crash with `NaN` errors, or you silently lose valuable training rows |
| **Encoding text categories** | Algorithms fail on strings (`"setosa"`, `"NYC"`), or integer IDs (`1, 2, 3`) trick the model into thinking `"virginica" > "setosa"` |
| **Scaling numbers** | Large-scale columns (e.g., `1500` sq ft) drown out small-scale columns (e.g., `3` bedrooms) in `KMeans` and linear models, hurting accuracy and slowing training |
| **Consistent transforms (`TRANSFORM`)** | Training-serving skew: if you scale/encode differently at prediction time, the model produces wrong answers in production |

In Domain 1's [BigQuery ML Feature Engineering](../bigquery-ml-feature-engineering/index.md) lab, you will apply these exact same ideas in SQL using `TRANSFORM(...)` so BigQuery saves the scaling and encoding inside the model.

---

## Part 4: Cloud & Generative AI Basics for Domain 1

Before running the cloud and Gemini labs, know these four quick terms:

- **IAM Role & Service Account:** An **IAM Role** is a bundle of permissions (such as `roles/bigquery.user` to run queries or `roles/aiplatform.user` to call Gemini). A **Service Account** is a non-human identity that lets one Google Cloud service (like BigQuery) securely call another (like Vertex AI / Gemini) on your behalf.
- **Prompt:** The text instruction you send to a foundation model like Gemini (for example, `"Classify this ticket: ..."`).
- **Tokens:** Small chunks of text (roughly 3–4 characters or ~3/4 of a word in English). Cloud AI APIs bill based on **input tokens** (your prompt) + **output tokens** (the model's reply).
- **Temperature:** A number (usually `0.0` to `1.0`) controlling randomness. Use low temperature (`0.0`–`0.2`) for factual classification/extraction, and higher temperature for creative writing.

---

## Part 5: Low-Code AI Options Beyond BigQuery ML (Objective 1.2)

Not every Domain 1 problem uses SQL. Before starting the Objective 1.2 tutorials, know these three Google Cloud options:

- **Prebuilt AI APIs** (Vision AI, Document AI, Cloud Translation): ready-to-call APIs for images, PDFs/forms, and translation with zero model training.
- **AutoML**: automatically trains a custom model on your own labeled tables, images, or text when prebuilt APIs do not fit.
- **Model Garden & Gemini**: Google Cloud's catalog of foundation models (Gemini, Imagen, Veo, Llama, Gemma) that you can prompt, tune, or deploy.

---

## 🧠 Quick Quiz — Domain 1 Prerequisites

<quiz>
Which SQL clause filters rows so you only keep flowers with `petal_length > 2.0`?
- [ ] `GROUP BY`
- [x] `WHERE`
- [ ] `ORDER BY`
- [ ] `LIMIT`

`WHERE` filters individual rows by a condition before any grouping or sorting happens.
</quiz>

<quiz>
Why do we apply One-Hot Encoding to text categories like `island` (`Biscoe`, `Dream`, `Torgersen`) during feature engineering?
- [ ] To delete rows with missing numbers
- [x] To convert text categories into `0`/`1` numeric columns without implying one category is "greater" than another
- [ ] To sort rows alphabetically
- [ ] To reduce the number of rows in the dataset

ML algorithms require numeric inputs, and One-Hot Encoding turns each category into its own `0`/`1` column so the model does not falsely treat text labels as ordered numbers (`1 < 2 < 3`).
</quiz>

<quiz>
In `bigquery-public-data.ml_datasets.iris`, what is `ml_datasets`?
- [ ] The Google Cloud project
- [x] The BigQuery dataset
- [ ] The table name
- [ ] The ML model name

BigQuery uses `project.dataset.table` naming: `bigquery-public-data` is the project, `ml_datasets` is the dataset, and `iris` is the table.
</quiz>

## Readiness checklist

- [ ] I have completed the [common Machine Learning Fundamentals guide](../../prerequisites/index.md).
- [ ] I can read and write basic SQL using `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, and `LIMIT`.
- [ ] I understand what feature engineering does (scaling, one-hot encoding, bucketizing, feature crosses).
- [ ] I understand `project.dataset.table` naming, IAM roles/service accounts, and what `gcloud` and `bq` do.
- [ ] I know what prompts, tokens, and temperature mean for Gemini, and when to use BigQuery ML vs. Prebuilt AI APIs vs. AutoML vs. Model Garden.

**Next:** Start the [BigQuery ML Classification Lab](../bigquery-ml-classification/index.md) or return to [Domain 1 Overview](../index.md).

---

{% include-markdown ".partials/subscribe-guides.md" %}
