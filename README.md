# Wrangling Messy Data: Automated Ingestion & Cleaning Pipeline

## 📌 Project Overview
Real-world analytical data rarely arrives in a single clean table. This project tackles **messy, raw, and inconsistently formatted operational data** across two business scenarios—focusing on extracting scattered files, fixing human-input errors, and transforming dirty logs into analysis-ready datasets:

1. **Part 1 — Parsing Nested Directories & Raw Purchase Logs:** Recursively crawling multi-level date and user folders (`os.walk`), extracting missing metadata (`name`, `date`) directly from folder paths, cleaning index artifacts, and analyzing customer purchase patterns.
2. **Part 2 — Sanitizing Dirty Telemarketing Logs & Activation Validation:** Consolidating messy telemarketing exports with shuffled column orders, dropping missing IDs, fixing inconsistent subscriber ID prefixes, resolving European vs. US datetime parsing traps, and filtering out invalid/accidental activations (<5 minutes).

## 🛠 Tech Stack
* **Python 3**
* **OS & Pathlib** (`os.walk`, `os.path.join` for automated file discovery across nested directories)
* **Pandas** (data wrangling, schema alignment, deduplication, strict datetime parsing, conditional filtering)
* **Seaborn & Matplotlib** (sales dynamics and top-product visualization)

## 🔍 Key Findings & Data Cleaning Results

### Part 1: Extracting & Structuring Nested Folder Logs
* **Data Wrangling:** Automated ingestion across **44 scattered CSV files** buried inside nested `<date>/<customer_name>/` folders, reconstructing a clean unified table of **480 total units sold**.
* **Top Buyers:** **`Alexey_Smirnov`** and **`Petr_Smirnov`** tied as the top customers by total units purchased.
* **Product Performance:** Product **`27`** ranked #1 in sales volume (**20 units**), followed by product **`56`** (**18 units**).
* **Daily Sales Dynamics:** Sales peaked on **December 4** (**113 units** — nearly double the volume of Dec 3) and dropped sharply to a minimum on **December 6** (**15 units**).
* **Repeat Purchases:** Identified **2 customers** who purchased the exact same product (`product_id`) across multiple different days.

### Part 2: Cleaning Dirty Telemarketing Exports & Validating Activations
* **Handling Missing & Malformed IDs:** Removed broken records missing `SUBS_ID` values and standardized inconsistent manual entries by prepending the `'id'` prefix where omitted by operators.
* **Fixing Datetime Inversion Bugs:** Explicitly enforced `%d-%m-%Y %H:%M` parsing to prevent silent month/day swaps (`01-12-2020` misread as January 12 instead of December 1).
* **Filtering Invalid Activations:** Merged cleaned sales records with system logs (`inner join` on `SUBS_ID` and `PROD_ID`) and removed short-lived/accidental connections lasting under **5 minutes**, isolating **4 valid subscriber activations** (`id2185490`, `id4651830`, `id5416547`, `id7642700`).

## 📂 Repository Structure
* `wrangling-messy-data-pipeline.ipynb` — Jupyter Notebook with the directory crawler, data cleaning pipeline, visualizations, and business takeaways.
* `README.md` — Project documentation and key results.
