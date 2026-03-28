# Fuzzy Cognitive Maps tutorial

## Deliverable

### 03_CustomerChurn.ipynb — FCM-based Customer Churn Analysis

**Domain:** Telecom Customer Churn  
**Dataset:** Customer Churn Dataset (~440,000 records, 12 features)  
**Approach:** Scenario Simulation + Intervention (Option A)

---

#### Problem Statement

Customer churn — the loss of clients to competitors — is one of the most costly challenges in the telecom industry. This notebook uses a **Fuzzy Cognitive Map** to model the causal relationships between key customer behaviour signals and churn risk, then simulates how changes in those signals propagate through the system.

Unlike black-box ML models, FCMs offer **interpretable, causal reasoning**: we can directly ask "what happens to churn risk if we reduce support calls?" and observe the system-wide effect.

---

#### FCM Design

**Concepts (Nodes):**

| Concept | Source Feature | Role |
|---|---|---|
| `PaymentDelay` | Payment Delay | Risk driver |
| `SupportCalls` | Support Calls | Risk driver |
| `UsageFrequency` | Usage Frequency | Protective factor |
| `Tenure` | Tenure | Protective factor |
| `TotalSpend` | Total Spend | Protective factor |
| `ChurnRisk` | Churn (target) | Output concept |

**Causal Edges:**
```
PaymentDelay   → (+0.8) → ChurnRisk
SupportCalls   → (+0.7) → ChurnRisk
UsageFrequency → (-0.7) → ChurnRisk
Tenure         → (-0.6) → ChurnRisk
TotalSpend     → (-0.5) → ChurnRisk
PaymentDelay   → (-0.5) → TotalSpend
SupportCalls   → (-0.4) → UsageFrequency
Tenure         → (+0.4) → TotalSpend
```

---

#### Notebook Structure

1. **Imports** — fcmpy, matplotlib, numpy, pandas
2. **Load Dataset** — normalize features to [0,1], derive baseline initial state from real data means
3. **Weight Matrix** — define causal relationships between concepts
4. **FCM Graph Visualization** — plot the causal graph with positive/negative edge coloring
5. **Baseline Simulation** — sigmoid vs tanh activation: convergence vs oscillation
6. **High-Risk Scenario** — simulate a customer with high delay, high support calls, low usage
7. **Interventions** — compare two retention strategies:
   - *Support Reduction*: proactive issue resolution (SupportCalls ← -0.3)
   - *Engagement Boost*: re-engagement campaign (UsageFrequency ← +0.3)
8. **ChurnRisk Comparison** — all scenarios on a single plot
9. **Sensitivity Analysis** — sweep each concept 0→1 to identify the strongest churn drivers
10. **Conclusions** — business interpretation and retention recommendations

---

#### Key Findings

- A **high-risk customer** (high payment delays, high support calls, low usage) converges to significantly higher ChurnRisk than the average customer
- The **Engagement Boost** intervention (increasing UsageFrequency) is more effective than Support Reduction alone, due to UsageFrequency's direct strong negative link to ChurnRisk (-0.7)
- **Sensitivity analysis** reveals `PaymentDelay` and `SupportCalls` as the strongest positive churn drivers, while `UsageFrequency` and `Tenure` are the most protective factors
- Combining both interventions yields the largest reduction in ChurnRisk
