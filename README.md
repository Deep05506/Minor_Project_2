# Minor_Project_2
# SpendDNA 🧬

**A Python-based Personal Finance Analytics & Profiling Engine**

SpendDNA is an automated, Jupyter Notebook-based financial analytics tool designed to transform raw, messy bank statement CSVs into actionable behavioral insights. It goes beyond simple expense tracking by analyzing *when*, *where*, and *how* you spend your money, ultimately profiling your financial personality.

## 🚀 Features

* **Robust Data Wrangling:** Automatically parses multiple date formats, cleans currency symbols and commas, and standardizes transaction types using `pandas`.

* **Intelligent Vendor Extraction:** Maps complex, raw transaction descriptions to clean vendor names (e.g., Swiggy, Zomato, Amazon, Uber, Zerodha).

* **Smart Categorization:** Groups vendors into broader macro-categories like Quick Commerce, E-commerce, Food Delivery, Utilities, and Investments.

* **Time-of-Day Analytics:** Analyzes transaction timestamps to identify behavioral patterns, such as late-night food deliveries (9 PM - 1 AM) or morning cafe runs (9 AM - 11 AM).

* **Statistical Anomaly Detection:** Calculates Z-scores for every transaction against its category mean, automatically flagging anomalous expenses that fall 3+ standard deviations outside normal behavior.

* **Algorithmic Archetypes:** Evaluates spending thresholds to assign financial personalities, such as "The Shopaholic," "The YOLO Spender," or "The Disciplined Saver".

* **Executive CLI Report:** Generates a clean, terminal-friendly report detailing savings rates, monthly burn, unique vendor counts, and top anomalies.


## 🛠️ Tech Stack

* **Language:** Python 3

* **Libraries:** `pandas`, `numpy`

* **Environment:** Designed for Google Colab (`google.colab` library used for direct CSV uploads)


## 📋 Prerequisites & Data Format

To run SpendDNA, your input bank statement must be a CSV file containing the following columns:

* `Date` (Supports YYYY-MM-DD, DD-Mon-YY, DD/MM/YY, and DD Mon YYYY)
* `Description` (The raw transaction narrative/vendor string)
* `Amount` (The transaction value)
* `Type` (Debit/Credit or Dr/Cr)
* `Time` (Standard time format to extract the hour)


## ⚙️ How to Use

1. Clone this repository and open the `SpendDNA_Deep_Prakash_Bera_Minor_Project2.ipynb` file in **Google Colab**.
2. Run the first cell. A file upload widget will appear.
3. Upload your cleaned bank statement CSV.
4. Run the remaining cells to execute the data pipeline.
5. Scroll to the final cell to view your generated **SpendDNA Report**.

## 👨‍💻 Author

**Deep Prakash Bera**
