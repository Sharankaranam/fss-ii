# Fuzzy Cognitive Maps tutorial

This tutorial is part of the course Fuzzy Sets and Systems for the [Swiss Joint Master of Science in Computer Science](https://mcs.unibnf.ch/). It introduces the use of fuzzy logic algorithms in Python, utilizing the [fcmpy](https://github.com/SamvelMK/FCMpy) library.

The tutorial instructions are based on examples provided by the `fcmpy` library.

## Requirements

Python version 3.8 or Docker. The Python versions 3.9 and later ones may cause some dependencies issues and are not yet fully supported by the `fcmpy` package.
However, the main functions of the package _should_ work with versions 3.9, 3.10 and 3.11.

## Installation

> [!NOTE]
> This guide assists in setting up JupyterLab and Python dependencies.
> If you're already comfortable with Python, feel free to use your preferred setup process.

### With conda

1. Verify your Python version:
```bash
python3 --version
```

2. Create a conda environment. Change `<venv>` to your desired name.
```bash
conda create --name venv python=3.8
```

3. **Activate** the virtual environment:
```bash
conda activate venv
```

4. Install libraries
```bash
pip install -r requirements.txt
pip install jupyterlab
```

5. Create a kernel for the jupyter notebook
```bash
python -m ipykernel install --user --name=venv --display-name "venv"
```

6. **Start Jupyter Lab**
```bash
jupyter lab
```

This command should open a local web interface (or display a URL) for JupyterLab, where you can access the tutorial notebooks.

### With Docker

If you encounter issues with the setup above, you can use [Docker](https://docs.docker.com/get-docker/) to run the environment.

1. **Build** the Docker image
```bash
docker build -t fcm-notebook:latest .
```

2. **Run** the Docker container:
```bash
docker run -it --rm -p 8888:8888 -v "${PWD}":/workspace fcm-notebook:latest
```

If you are on Windows (without WSL), replace `"${PWD}"` with `%cd%`.

3. **Access** JupyterLab:

Click on the link that looks like `http://127.0.0.1:8888/lab?token=YOUR_TOKEN` in the terminal output.

## Tutorials

This course includes two tutorial notebooks:

* **01_FCM_Scenario.ipynb**: Introduction to Fuzzy Cognitive Maps - Scenarios
* **02_FCM_ClassImportance.ipynb**: Introduction to Fuzzy Cognitive Maps - Class importance

Work through these notebooks in order.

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
