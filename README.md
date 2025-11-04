# Dynamic Stock Portfolio Optimizer - Lab Project Report

## Group Members
- Krish Patel (A4_B4_59)
- Ameya Ingole (A4_B4_63)
- Harsh Prasad (A4_B2_33)

**GitHub Link:** _GitHub Link Placeholder_

---

## Title
**Dynamic Stock Portfolio Optimizer**

---

## Objectives
- Apply and compare Greedy, Dynamic Programming, and Backtracking algorithms to the stock portfolio optimization problem.
- Model the problem as both a Fractional Knapsack (Greedy) and a 0/1 Knapsack (DP, Backtracking) problem.
- Analyze time complexity and solution quality (maximum return and budget usage) of each algorithm.
- Build an interactive Streamlit application to visualize the results.

---

## Introduction
This project frames stock portfolio optimization as the **Knapsack Problem**, where:

| Concept | Mapped To |
|--------|------------|
| Budget | Knapsack Capacity |
| Stock Price | Weight |
| Expected Return | Value |

We compare algorithms for two cases:
1. **Fractional Knapsack** (allow buying partial stocks) → Best solved by **Greedy Algorithm**
2. **0/1 Knapsack** (allow only full stock buy) → Solved by **Dynamic Programming** and **Backtracking**

---

## Algorithms Used

### 1. Greedy Algorithm (Fractional Knapsack)
- Sorts stocks in descending order of **Return / Price ratio**
- Continues selecting until budget is exhausted, possibly selecting fractional stock.
- **Pros:** Fast and optimal for fractional case.

### 2. Dynamic Programming (0/1 Knapsack)
- Builds a table `dp[n+1][budget+1]` to compute maximum return.
- Guarantees optimal solution for whole-stock selection.
- **Pros:** Efficient and exact.
- **Cons:** Requires memory proportional to budget.

### 3. Backtracking (0/1 Knapsack)
- Recursively tries all combinations of include/exclude for each stock.
- Prunes branches where budget is exceeded.
- **Pros:** Guarantees optimal solution.
- **Cons:** Exponential runtime, slow for large datasets.

---

## Time Complexity Comparison

| Algorithm | Complexity | Notes |
|----------|------------|-------|
| Greedy | **O(n log n)** | Sorting dominates |
| Dynamic Programming | **O(n × W)** | W = Budget |
| Backtracking | **O(2ⁿ)** | Evaluates all combinations in worst case |

---

## Results
Testing with **24 stocks** and **$5000** budget:

| Algorithm | Return Achieved | Budget Used | Notes |
|----------|----------------|-------------|-------|
| Greedy (Fractional) | **$601.25** | $5000.00 | Partial stock allowed |
| Dynamic Programming | **$600.00** | $4995.00 | Whole stocks only |
| Backtracking | **$600.00** | $4995.00 | Same as DP but much slower |

Backtracking was notably slower, validating efficiency advantages of DP.

---

## Conclusion
- **Greedy** is optimal and fastest for fractional stock investment.
- **Dynamic Programming** is best for whole-stock optimal selection.
- **Backtracking** verifies correctness but is too slow for practical use.

---

## Future Scope
- Include **risk (variance)** in portfolio evaluation.
- Integrate **real-time stock API** data.
- Add more investment constraints like **transaction fees** or **sector limits**.
