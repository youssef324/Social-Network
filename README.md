# 🕸️ Graph-Based Detection of Suspicious Accounts

\<div align="center">

&#x20; \<img src="[https://img.shields.io/badge/Alexandria_National_University-Cybersecurity-8A2BE2?style=for-the-badge](https://img.shields.io/badge/Alexandria_National_University-Cybersecurity-8A2BE2?style=for-the-badge)" alt="Alexandria National University" />
&#x20; \<img src="[https://img.shields.io/badge/Social_Network_Computing-Academic_Project-0D9488?style=for-the-badge](https://img.shields.io/badge/Social_Network_Computing-Academic_Project-0D9488?style=for-the-badge)" alt="Social Network Computing" />
&#x20; \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python 3.10+" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-22C55E?style=for-the-badge](https://img.shields.io/badge/Status-Completed-22C55E?style=for-the-badge)" alt="Completed" />

\<br />\<br />

&#x20; \<h3>Detecting coordinated abuse through graph theory, network analysis, machine learning, and Node2Vec embeddings.\</h3>

&#x20; \<br />

&#x20; \<img src="[https://skillicons.dev/icons?i=python,jupyter,github](https://skillicons.dev/icons?i=python,jupyter,github)" alt="Technology Stack" />

\<br />\<br />

&#x20; \<a href="[https://github.com/youssef324/Social-Network](https://github.com/youssef324/Social-Network)">
&#x20;   \<img src="[https://img.shields.io/badge/VIEW_PROJECT-GitHub-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/VIEW_PROJECT-GitHub-181717?style=for-the-badge\&logo=github)" alt="View Project" />
&#x20; \</a>

\</div>

---

## 📌 Table of Contents

\<details open>
\<summary>\<b>Explore Project Sections\</b>\</summary>

- [Overview](#-overview)
- [Key Objectives](#-key-objectives)
- [Repository Structure](#-repository-structure)
- [Dataset](#-dataset)
- [Features & Engineering](#-features--engineering)
- [Methodology & Pipeline](#-methodology--pipeline)
- [Model Results](#-model-results)
- [Error Investigation](#-error-investigation)
- [Getting Started](#-getting-started)
- [Gephi Visualization](#-gephi-visualization-workflow)
- [Scope & Limitations](#-scope--limitations)
- [Team Contributions](#-team-contributions)
- [Technology Stack](#-technology-stack)

\</details>

---

## 🔍 Overview

Social platforms face increasingly sophisticated coordinated abuse, where suspicious accounts can appear completely normal when examined individually.

This project investigates whether **structural network signals**, combined with traditional behavioral analysis, can improve the detection of suspicious accounts.

By combining graph theory, machine learning, network visualization, and learned node representations, we explore how relationships between accounts can reveal patterns that individual behavioral features might miss.

### 🎯 Key Objectives

\<table>
\<tr>
\<th width="10%">#\</th>
\<th width="25%">Objective\</th>
\<th>Description\</th>
\</tr>
\<tr>
\<td>01\</td>
\<td>🕸️ Graph Construction\</td>
\<td>Build directed weighted and undirected weighted interaction graphs and inspect adjacency matrices.\</td>
\</tr>
\<tr>
\<td>02\</td>
\<td>📊 Network Analysis\</td>
\<td>Analyze graph properties, centrality, connectivity, and Louvain communities.\</td>
\</tr>
\<tr>
\<td>03\</td>
\<td>🤖 Baseline Classification\</td>
\<td>Train a Logistic Regression model using behavioral features only.\</td>
\</tr>
\<tr>
\<td>04\</td>
\<td>🧠 Graph Intelligence\</td>
\<td>Enhance detection using computed graph metrics and Node2Vec embeddings.\</td>
\</tr>
\<tr>
\<td>05\</td>
\<td>🔬 Model Evaluation\</td>
\<td>Compare performance using classification metrics and confusion matrices.\</td>
\</tr>
\<tr>
\<td>06\</td>
\<td>🚨 Error Investigation\</td>
\<td>Investigate misclassified accounts for further human review.\</td>
\</tr>
\</table>

---

## 🗂️ Repository Structure

```text
Social-Network/
│
├── 📓 SNC_Assignment.ipynb
│   └── Main runnable Jupyter Notebook (Sections 0–6)
│
├── 📄 SNC_Assignment.pdf
│   └── Official assignment brief & deliverables
│
├── 📁 S7_Account_Nodes.csv
│   └── Account attributes and classification labels
│
├── 📁 S7_Interaction_Edges.csv
│   └── Directed weighted interaction records
│
├── 📊 S7_Model_Comparison.csv
│   └── Supplied reference benchmark (not used for training)
│
├── 📖 README.md
│   └── Project documentation
│
└── 📁 snc_outputs/
    ├── S7_Gephi.gexf
    ├── network_summary.csv
    ├── model_comparison.csv
    ├── accounts_to_review.csv
    ├── degree_distribution.png
    ├── communities_preview.png
    ├── model_comparison.png
    └── *_confusion.png
```

---

## 📂 Dataset

**Source:** Simulated datasets provided through the Social Network Computing course laboratory.

### Dataset Overview

\<div align="center">

| Dataset                    | Description                    |          Records |
| :------------------------- | :----------------------------- | ---------------: |
| `S7_Account_Nodes.csv`     | Account attributes and labels  | **240 accounts** |
| `S7_Interaction_Edges.csv` | Directed weighted interactions |  **1,659 edges** |

\<br />

\<img src="[https://img.shields.io/badge/Normal_Accounts-188-22C55E?style=for-the-badge](https://img.shields.io/badge/Normal_Accounts-188-22C55E?style=for-the-badge)" alt="188 Normal Accounts" />
\<img src="[https://img.shields.io/badge/Abuse_Accounts-52-EF4444?style=for-the-badge](https://img.shields.io/badge/Abuse_Accounts-52-EF4444?style=for-the-badge)" alt="52 Abuse Accounts" />

\</div>

### 🧩 Features Used

| Feature Category    |  Count | Description                          |
| :------------------ | -----: | :----------------------------------- |
| Behavioral Features |  **6** | Individual account activity patterns |
| Graph Features      |  **5** | Structural network characteristics   |
| Node2Vec Embeddings | **32** | Learned network representations      |
| Target Variable     |  **1** | Confirmed abuse classification       |

**Behavioral Features (6)**

- `account_age_days`
- `posts_per_day`
- `repeated_url_ratio`
- `night_activity_ratio`
- `follow_burst_7d`
- `auth_failures_7d`

**Computed Graph Features (5)**

- `in_degree`
- `out_degree`
- `local_clustering`
- `pagerank`
- `reciprocity`

**Node2Vec Embeddings (32)**

- `n2v_0` through `n2v_31`
- Learned from second-order biased random walks on the undirected graph.

**Target Variable**

`confirmed_abuse_label`

- `0` → Normal Account
- `1` → Abuse Account

**Excluded from Model Inputs**

- Account identifiers (`Id`, `Label`)
- Target labels
- Simulated `community_context` labels

---

## 🧠 Methodology & Pipeline

The project follows a structured workflow, moving from raw interaction data to network intelligence and machine learning classification.

### ⚙️ Processing Workflow

```mermaid
flowchart TD
    A["📂 Raw Dataset"] --> B["🔍 Data Integrity & Validation"]
    B --> C["🕸️ Graph Construction"]
    C --> D["📊 Network Analysis"]
    D --> E["🧩 Graph Feature Engineering"]
    D --> F["🧠 Node2Vec Embeddings"]
    A --> G["📈 Behavioral Features"]
    E --> H["🤖 Logistic Regression Models"]
    F --> H
    G --> H
    H --> I["📊 Model Evaluation"]
    I --> J["🚨 Suspicious Account Investigation"]
    D --> K["🌐 Gephi Visualization"]
```

### 01 — Setup & Data Integrity

**Section 0**

- Reproducible random seed: `42`
- Unique account index validation
- Missing-value checks
- Directed edge validation
- Positive interaction-weight validation

### 02 — Graph Construction

**Section 1**

Two network representations are constructed:

- **Directed Weighted Graph (G):** Represents the direction and weight of account interactions.
- **Undirected Weighted Projection (U):** Represents relationships without interaction direction.

Additional analysis includes a weighted adjacency submatrix heatmap.

### 03 — Network Analysis

**Sections 2 & 2.1**

NetworkX is used to calculate:

- In-degree and out-degree distributions
- Network density
- Clustering coefficient
- Weighted PageRank
- Weakly and strongly connected components
- Louvain community detection

The resulting network is exported as a `.gexf` file for further exploration in Gephi.

### 04 — Classification Models

**Sections 3, 4A & 4B**

All models use the same stratified 70/30 train-test split.

| Dataset        |  Normal |  Abuse |   Total |
| :------------- | ------: | -----: | ------: |
| Training (70%) |     132 |     36 |     168 |
| Testing (30%)  |      56 |     16 |      72 |
| **Total**      | **188** | **52** | **240** |

**Machine Learning Pipeline**

```python
StandardScaler()
+
LogisticRegression(
    max_iter=2000,
    random_state=42
)
```

**Node2Vec Configuration**

| Parameter            |                     Value |
| :------------------- | ------------------------: |
| Graph                | Undirected Weighted Graph |
| p                    |                       1.0 |
| q                    |                       2.0 |
| Walks per Node       |                        20 |
| Walk Length          |                        30 |
| Embedding Dimensions |                        32 |
| Word2Vec Window      |                         5 |
| Training Epochs      |                        10 |

### 05 — Evaluation & Investigation

**Sections 5 & 5.1**

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Average Precision (AP)
- Confusion Matrices

Misclassified accounts are also investigated to understand where behavioral and structural signals differ.

---

## 🏆 Model Results

The three models were evaluated using the same held-out test set of **72 accounts (56 Normal, 16 Abuse).**

### 📊 Performance Comparison

| Model                |  Accuracy | Precision |   Recall |  F1 Score |        AP |
| :------------------- | --------: | --------: | -------: | --------: | --------: |
| Behavioral Only      |     81.9% |     61.5% |    50.0% |     55.2% |     57.8% |
| **Behavior + Graph** | **97.2%** | **88.9%** | **100%** | **94.1%** | **92.7%** |
| Behavior + Node2Vec  |     93.1% |     76.2% | **100%** |     86.5% |     84.7% |

### 📈 Accuracy Visualization

```mermaid
xychart-beta
    title "Model Accuracy Comparison"
    x-axis ["Behavior Only", "Behavior + Graph", "Behavior + Node2Vec"]
    y-axis "Accuracy (%)" 0 --> 100
    bar [81.9, 97.2, 93.1]
```

### 🥇 Best Performing Model

\<div align="center">

\<img src="[https://img.shields.io/badge/BEST_MODEL-Behavior\_%2B_Graph-22C55E?style=for-the-badge](https://img.shields.io/badge/BEST_MODEL-Behavior_%2B_Graph-22C55E?style=for-the-badge)" alt="Best Model: Behavior Plus Graph" />

\<h2>97.2% Accuracy\</h2>

\</div>

**Behavior + Graph — Confusion Matrix**

|               | Predicted Normal | Predicted Abuse |
| :------------ | ---------------: | --------------: |
| Actual Normal |          54 (TN) |          2 (FP) |
| Actual Abuse  |           0 (FN) |         16 (TP) |

**Performance Metrics**

| Metric            |    Result |
| :---------------- | --------: |
| Accuracy          | **97.2%** |
| Precision         | **88.9%** |
| Recall            |  **100%** |
| F1 Score          | **94.1%** |
| Average Precision | **92.7%** |

### 💡 Key Findings

Adding structural graph information significantly improved classification performance compared with the behavioral-only baseline.

The `behavior_plus_graph` model achieved the strongest overall results:

- Detected all 16 abuse accounts in the test set.
- Produced only 2 false positives.
- Achieved a 94.1% F1 Score.
- Outperformed both alternative approaches across the reported overall metrics.

> **Conclusion:** Relationships between accounts provide valuable information that individual behavioral signals may fail to capture.

> ⚠️ These results are specific to the simulated dataset and experimental setup. They should not be interpreted as evidence of equivalent performance on real-world social platforms.

---

## 🚨 Error Investigation

Understanding classification errors is essential because suspicious behavior does not automatically mean malicious activity.

The investigation focuses on two misclassified accounts from the behavioral-only baseline.

### ❌ False Negative — ACC-170

| Attribute         | Value      |
| :---------------- | :--------- |
| Actual Label      | Abuse (1)  |
| Predicted Label   | Normal (0) |
| Abuse Probability | 0.207      |

**Investigation**

The behavioral-only model failed to identify this account.

Possible explanation:

- Low-volume suspicious activity.
- Coordinated behavior that is not obvious from individual account statistics.
- Network relationships that provide additional context.

**Recommended Human Review**

- Interaction timing
- Shared URLs
- Linked-account evidence

### ⚠️ False Positive — ACC-214

| Attribute         | Value      |
| :---------------- | :--------- |
| Actual Label      | Normal (0) |
| Predicted Label   | Abuse (1)  |
| Abuse Probability | 0.955      |

**Observed Behavioral Signals**

- `follow_burst_7d`: 23
- `night_activity_ratio`: 0.375

**Investigation**

Legitimate accounts with unusually high activity can resemble suspicious accounts when evaluated using behavioral features alone.

**Recommended Human Review**

- URL content
- Follow timing
- Authentication records

> **Important:** Model predictions are investigative signals, not proof of abuse. Human verification should take place before any enforcement decision.

---

## 🚀 Getting Started

### Prerequisites

Make sure the following tools are installed:

- Python 3.10+
- Jupyter Notebook or JupyterLab
- VS Code (optional)
- Gephi (for network visualization)

### 1. Clone the Repository

```bash
git clone https://github.com/youssef324/Social-Network.git

cd Social-Network
```

### 2. Install Dependencies

```bash
pip install pandas numpy networkx scipy matplotlib scikit-learn gensim jupyter
```

The notebook uses Gensim when available, with a PyTorch fallback for Python 3.14+.

### 3. Launch Jupyter Notebook

```bash
jupyter notebook SNC_Assignment.ipynb
```

### 4. Execute the Notebook

Run all notebook cells sequentially, from Section 0 through Section 6.

**Important:**

- Keep both CSV datasets in the same directory as the notebook.
- Use the provided random seed for reproducibility.
- Generated visualizations, reports, and model outputs are saved inside `snc_outputs/`.

---

## 🌐 Gephi Visualization Workflow

Gephi is used to explore the network visually and identify structural patterns that may not be obvious from numerical metrics alone.

### Visualization Steps

1. Run **Section 2.1** in the Jupyter Notebook.
2. Open Gephi.
3. Import `snc_outputs/S7_Gephi.gexf`.
4. Apply the following visualization settings.

| Gephi Component | Configuration                    |
| :-------------- | :------------------------------- |
| Layout          | ForceAtlas2                      |
| Node Color      | Partition → `detected_community` |
| Node Size       | Ranking → `pagerank`             |
| Export          | PNG / PDF                        |
| Project         | Save as `.gephi`                 |

### 🎨 Visualization Goals

- Identify interaction clusters.
- Explore detected communities.
- Understand account importance through PageRank.
- Inspect the overall network structure.

---

## ⚠️ Scope & Limitations

Although the results demonstrate the value of graph-based detection, several limitations should be considered.

### 1. Simulated Dataset

The project uses a relatively small simulated dataset containing 240 accounts and 1,659 interactions.

### 2. Transductive Assumption

Graph metrics and Node2Vec embeddings are computed using the observed network topology containing both training and testing nodes.

This means the experiment follows a transductive setup rather than a fully isolated inductive evaluation.

### 3. Course Scope

The implementation follows the required course scope (Sections 1–8).

The following topics are outside the project scope:

- Graph Convolutional Networks (GCN)
- GraphSAGE
- Adversarial graph attacks

### 4. Real-World Deployment

The experimental results require further validation using larger, real-world datasets before practical deployment.

---

## 👥 Team Contributions

This project was developed as part of the **Social Network Computing — Cybersecurity** academic coursework at Alexandria National University.

The work covers:

- Dataset preparation and validation.
- Network construction and graph analysis.
- Graph feature engineering.
- Machine learning implementation.
- Node2Vec representation learning.
- Model evaluation and error investigation.
- Gephi visualization and documentation.

---

## 🛠️ Technology Stack

\<div align="center">

| Technology        | Purpose                              |
| :---------------- | :----------------------------------- |
| Python            | Core implementation                  |
| Pandas & NumPy    | Data processing                      |
| NetworkX          | Graph construction and analysis      |
| Scikit-learn      | Machine learning and evaluation      |
| Gensim / Word2Vec | Node2Vec embedding training          |
| PyTorch           | Alternative embedding implementation |
| Matplotlib        | Data visualization                   |
| Gephi             | Interactive network visualization    |
| Jupyter Notebook  | Experimentation and documentation    |

\</div>

---

\<div align="center">

### 🚀 Built with Python, Graph Theory & Machine Learning

**Alexandria National University**

Social Network Computing · Cybersecurity

\<br />

\<a href="[https://github.com/youssef324/Social-Network](https://github.com/youssef324/Social-Network)">   \<img src="[https://img.shields.io/badge/EXPLORE_THE_REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/EXPLORE_THE_REPOSITORY-181717?style=for-the-badge\&logo=github\&logoColor=white)" alt="Explore Repository" /> \</a>

\<br />\<br />

\<sub>Academic Project · Social Network Computing\</sub>

\</div>
