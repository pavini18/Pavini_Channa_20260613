# Etraveli Group — Customer Service Analytics Case Study
## Pavini Channa

---

## Setup

**Python version:** 3.x

**Required libraries:**
```
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

**Data files:** Not included in the repository (as per instructions). Place `orders.parquet` and `errands.parquet` in a `/data` directory at the project root before running.

## How to Run

Run the notebooks in order from a clean environment:

1. `notebook_1_eda.ipynb` — Data profiling, quality audit, contact rate decomposition, temporal and channel analysis
2. `notebook_2_statistical_analysis.ipynb` — Chi-square tests, time-to-first-contact, repeat contact analysis, analyst-defined hypothesis test
3. `notebook_3_ml_models.ipynb` — Contact prediction model (Logistic Regression, Random Forest) and KMeans clustering

## Approach Summary

I started by going through both tables separately to understand the structure. The first big challenge was joining them — order_number in errands turned out to be base-36 encoded, and after decoding it I got a 100% match rate to order_id. Removed 7.08% test errands, then built the contact rate baseline: 16.26% of orders contact support at least once, and 10% of orders generate 85% of all contacts. I decomposed the rate across 5 dimensions and ran chi-square tests on all four factors. Cancellation is the strongest driver (71.34% vs 14.02%). The biggest surprise was that operational failures — call disconnections (81.4% repeat rate) and no-responses (73%) — drive more repeat contacts than cancellation or refund issues. I recommend a controlled 3-month pilot of proactive outreach to high-risk orders to test if it reduces volume before scaling.

## AI Disclosure

AI tools (Claude) were used as a code assistant throughout this project — for debugging and suggesting coding pattern at few places. All hypotheses, analytical decisions, data interpretations, and narrative writing are entirely my own work. I can explain every decision and line of code in the follow-up interview.

## Repository Structure

```
├── README.md
├── decisions.md
├── reflection.md
├── notebooks/
│   ├── notebook_1_eda.ipynb
│   ├── notebook_2_statistical_analysis.ipynb
│   └── notebook_3_ml_models.ipynb
└── presentation/
    └── Presentation.pptx
```