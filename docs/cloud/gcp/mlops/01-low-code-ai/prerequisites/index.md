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

## Part 3: Low-Code AI Options Beyond BigQuery ML (Objective 1.2)

Not every Domain 1 problem uses SQL. Before starting the Objective 1.2 tutorials, know these three Google Cloud options:

- **Prebuilt AI APIs** (Vision AI, Document AI, Cloud Translation): ready-to-call APIs for images, PDFs/forms, and translation with zero model training.
- **AutoML**: automatically trains a custom model on your own labeled tables, images, or text when prebuilt APIs do not fit.
- **Model Garden & Gemini**: Google Cloud's catalog of foundation models (Gemini, Imagen, Veo, Llama, Gemma) that you can prompt, tune, or deploy.

---

## 🧠 Quick Quiz — Domain 1 Prerequisites

<quiz>
### Question 1

Which SQL clause filters rows so you only keep flowers with `petal_length > 2.0`?

- [ ] `GROUP BY`
- [x] `WHERE`
- [ ] `ORDER BY`
- [ ] `LIMIT`

### Question 2

Which SQL clause groups rows together so you can count records per category?

- [ ] `WHERE`
- [x] `GROUP BY`
- [ ] `LIMIT`
- [ ] `ORDER BY`

### Question 3

In `bigquery-public-data.ml_datasets.iris`, what is `ml_datasets`?

- [ ] The Google Cloud project
- [x] The BigQuery dataset
- [ ] The table name
- [ ] The ML model name
</quiz>

## Readiness checklist

- [ ] I have completed the [common Machine Learning Fundamentals guide](../../prerequisites/index.md).
- [ ] I can read and write basic SQL using `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, and `LIMIT`.
- [ ] I understand `project.dataset.table` naming and what `gcloud` and `bq` do.
- [ ] I know the difference between BigQuery ML, Prebuilt AI APIs, AutoML, and Model Garden.

**Next:** Start the [BigQuery ML Classification Lab](../bigquery-ml-classification/index.md) or return to [Domain 1 Overview](../index.md).

---

{% include-markdown ".partials/subscribe-guides.md" %}
