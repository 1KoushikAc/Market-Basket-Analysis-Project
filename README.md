# Market-Basket-Analysis-Project
A data analysis project using Python and the Apriori algorithm to uncover hidden customer purchasing patterns and product associations.

## 📌 Project Overview
This project uses **Market Basket Analysis**, a data mining technique, to discover associations between products bought by customers. Using the **Apriori Algorithm**, we analyze transaction data to identify frequent itemsets and generate association rules.

**Business Goal:** To provide actionable insights for:
* Optimizing product placement in stores.
* Designing cross-selling strategies (e.g., "Customers who buy X also buy Y").
* Creating targeted marketing campaigns.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** `pandas` (Data Manipulation), `mlxtend` (Apriori Algorithm & Association Rules), `matplotlib`/`seaborn` (Visualization).
* **Environment:** Google Colab / Jupyter Notebook

## 📂 Dataset
The project uses the "Groceries Dataset" which contains transaction data from a retail store. The data includes:
* **Member_number:** Unique ID for the customer.
* **Date:** Date of the transaction.
* **itemDescription:** Name of the product purchased.

## 📊 Key Concepts Used
1.  **Support:** How frequently an itemset appears in the dataset.
2.  **Confidence:** The likelihood of item Y being purchased when item X is purchased.
3.  **Lift:** The strength of the association (Lift > 1 implies a strong association).

## 🚀 How to Run
1.  Clone the repository:
    ```bash
    git clone [https://github.com/1KoushikAc/Market-Basket-Analysis-Project.git](https://github.com/1KoushikAc/Market-Basket-Analysis-Project.git)
    ```
2.  Open the `Market_Basket_Analysis.ipynb` file in Google Colab or Jupyter Notebook.
3.  Run the cells to see the analysis and visualizations.

## 📈 Sample Results
* *Example Rule Found:* **{Milk} -> {Bread}**
    * **Confidence:** High likelihood of buying bread if milk is purchased.
    * **Lift:** Strong positive correlation between these items.

---
*Created by Koushik Acharya*