## Association Rules Mining Demo

This project demonstrates the application of **Association Rules Mining**, specifically using the **Apriori algorithm**, on a sample transactional dataset. The goal is to discover patterns of co-occurrence between items  based on specified support and confidence thresholds.

**Author:** MITCHELLE MORAA
**Date:** 4TH NOVEMBER 2025


## Installation

This notebook requires the following Python libraries. You can install the primary dependency, `mlxtend`, using `pip`:

```bash
!pip install mlxtend
```

The necessary imports are then:

```python
from mlxtend.frequent_patterns import apriori, association_rules
from mlxtend.preprocessing import TransactionEncoder
import pandas as pd
```

## Dataset

The analysis uses a small, sample dataset representing eight shopping baskets, with items including Milk, Bread, Eggs, Diapers, Beer, and Cola.

### Sample Data Structure

```python
dataset=[
    ['Milk','Bread', 'Eggs'],
    ['Bread', 'Diapers','Beer', 'Eggs'],
    ['Milk', 'Diapers','Bread','Cola'],
]
```

### Preprocessing

The data is converted into a **one-hot encoded DataFrame** using the `TransactionEncoder` from `mlxtend`, where each column represents an item and True/False indicates its presence in a transaction.


##  Usage and Methodology

The project follows the standard process for Association Rules Mining:

1.  **One-Hot Encoding:** Converting transactional data into a suitable format.
![alt text](<../Screenshots/One Hot Encoding.jpg>)
2.  **Frequent Itemsets:** Finding item combinations that appear frequently using the **Apriori algorithm**.
      * **Constraint:** `min_support=0.6` (itemset must appear in at least 60% of transactions).
![alt text](<../Screenshots/Frequent Itemset.jpg>)
3.  **Rule Generation:** Generating association rules from the frequent itemsets.
      * **Metric:** `metric="confidence"`.
      * **Constraint:** `min_threshold=0.7` (a minimum confidence of 70%).


##  Results: Association Rules

The Apriori algorithm with the specified constraints yielded the following two statistically significant association rules:
![alt text](<../Screenshots/Association Rules.jpg>)

### Interpretation:

  * **Rule 1 (`(Eggs) -> (Bread)`):** If a customer buys **Eggs**, they are **100% confident** to also buy **Bread**. This rule has a support of 62.5%.
  * **Rule 2 (`(Bread) -> (Eggs)`):** If a customer buys **Bread**, they are **71.4% confident** to also buy **Eggs**.
  * **Lift:** A lift value of **1.14** (greater than 1) for both rules indicates a positive correlation; the likelihood of buying the consequent item is **14% higher** when the antecedent item is present than when it's not.
