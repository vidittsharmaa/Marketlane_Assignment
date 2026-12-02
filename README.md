# MarketLane | Repeat purchase and service recovery

**Vidit Sharma** · Individual assignment

The analysis estimates month-start purchase probability from historical shopping, fulfilment, support, and engagement. Development covers July 2024 through September 2025. Holdout covers October through December 2025.

| File | Purpose |
|---|---|
| [MarketLane_Assignment.ipynb](MarketLane_Assignment.ipynb) | Eleven investigation steps, executable code, and tables |
| [customer_month_features.csv](customer_month_features.csv) | 79,470 eligible customer-month rows with features, three targets, and a train/holdout flag |
| [Business_Summary.pdf](Business_Summary.pdf) | One-page business recommendation and evidence |
| [ER_Diagram.png](ER_Diagram.png) | Source tables, keys, and cardinalities |
| [FEATURE_DICTIONARY.md](FEATURE_DICTIONARY.md) | Feature windows, availability timestamps, and missing-value rules |
| [data/](data/) | Ten original synthetic source tables from the assignment pack |

## Reproduce the analysis

Install dependencies in Python 3.10 or newer and open Jupyter from the repository root.

```shell
python -m pip install -r requirements.txt
jupyter notebook MarketLane_Assignment.ipynb
```

Run all cells. The assertions check joins, target reconciliation, and month-start leakage. The notebook regenerates `customer_month_features.csv` in the repository root. In Colab, make the repository files available in the current working directory and install the same requirements if needed.

The holdout ROC-AUC is 0.648 for the model and 0.538 for the prior-month purchase rule. In the service-issue pool, model ranking selected 1,932 eventual non-buyers out of 2,700 review slots versus 1,694 for the service rule. Both comparisons are offline. Historical outreach outcomes cannot establish incremental impact.
