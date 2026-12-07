<div align="center">

# 🕸️ Graph-Based Detection of Suspicious Accounts

### Finding coordinated patterns beyond individual account behavior

An academic exploration of **network science, behavioral signals, and machine learning** for identifying potentially suspicious accounts in a simulated social network.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Course](https://img.shields.io/badge/Social_Network_Computing-Cybersecurity-7C3AED?style=for-the-badge)](https://www.anu.edu.eg/) <br/>
[📓 Open the notebook](SNC_Assignment.ipynb) · [🌐 Explore in Gephi Lite](https://lite.gephi.org/v1.1.2/?file=https://raw.githubusercontent.com/youssef324/Social-Network/main/snc_outputs/S7_Gephi.gexf) · [📂 Browse the repository](https://github.com/youssef324/Social-Network)

</div>

---

## At a glance

<div align="center">

| 👤 Accounts | 🔗 Interactions | 🧩 Behavioral features | 🕸️ Graph features | 🏆 Best test accuracy |
|:---:|:---:|:---:|:---:|:---:|
| **240** | **1,659** | **6** | **5** | **97.2%** |

</div>

> **Academic experiment on simulated data.** Reported performance is specific to this dataset and setup; it is not evidence of equivalent performance on real-world platforms. Predictions are investigative signals, not proof of abuse.

## Contents

- [Project overview](#-project-overview)
- [What the project does](#-what-the-project-does)
- [Dataset and features](#-dataset-and-features)
- [Workflow](#-workflow)
- [Model results](#-model-results)
- [Getting started](#-getting-started)
- [Explore the network in Gephi](#-explore-the-network-in-gephi)
- [Limitations](#-limitations)
- [Repository structure](#-repository-structure)
- [Technology](#-technology)

## 🔍 Project overview

Coordinated abuse can be difficult to spot by looking at accounts one at a time. This project examines whether **relationships between accounts**, combined with their individual activity patterns, can provide useful signals for classification.

The notebook builds directed and undirected interaction graphs, extracts network features, learns Node2Vec representations, and compares Logistic Regression models using behavioral data alone and with graph-derived information.

### Goals

- Construct and inspect weighted account-interaction networks.
- Analyze degree, centrality, connectivity, and Louvain communities.
- Compare behavioral-only, behavior-plus-graph, and behavior-plus-Node2Vec models.
- Examine classification errors as cases for **human review**.
- Export a network graph for interactive exploration in Gephi.

## 🧩 Dataset and features

The course laboratory supplied simulated data with **188 normal accounts** and **52 abuse accounts**.

| File | Contents | Size |
|---|---|---:|
| `S7_Account_Nodes.csv` | Account attributes and classification labels | 240 accounts |
| `S7_Interaction_Edges.csv` | Directed, weighted interaction records | 1,659 edges |
| `S7_Model_Comparison.csv` | Supplied reference benchmark; not used for training | — |

### Model inputs

| Feature set | Count | Examples |
|---|---:|---|
| Behavioral | 6 | `account_age_days`, `posts_per_day`, `repeated_url_ratio`, `night_activity_ratio`, `follow_burst_7d`, `auth_failures_7d` |
| Graph-derived | 5 | `in_degree`, `out_degree`, `local_clustering`, `pagerank`, `reciprocity` |
| Node2Vec | 32 | `n2v_0` through `n2v_31` |

The target is `confirmed_abuse_label` (`0` = normal, `1` = abuse). Account identifiers, target labels, and the simulated `community_context` label are excluded from model inputs.

## ⚙️ Workflow

```mermaid
flowchart LR
    A[Raw CSV data] --> B[Validation]
    B --> C[Directed and undirected graphs]
    C --> D[Network analysis]
    D --> E[Graph features]
    D --> F[Node2Vec embeddings]
    A --> G[Behavioral features]
    E --> H[Logistic Regression]
    F --> H
    G --> H
    H --> I[Evaluation and error review]
    D --> J[Gephi export]
```

### Network analysis

The notebook validates account IDs, missing values, directed edges, and positive interaction weights. NetworkX is used to calculate degree distributions, density, clustering, weighted PageRank, weakly and strongly connected components, and Louvain communities. The graph is exported as `snc_outputs/S7_Gephi.gexf`.

### Classification setup

All three models use the same **stratified 70/30 train-test split** and a `StandardScaler` + `LogisticRegression` pipeline (`max_iter=2000`, `random_state=42`). The split contains 168 training accounts (132 normal, 36 abuse) and 72 test accounts (56 normal, 16 abuse).

Node2Vec uses the undirected weighted graph with `p=1.0`, `q=2.0`, 20 walks per node, walk length 30, 32 dimensions, Word2Vec window 5, and 10 training epochs.

## 🏆 Model results

Results below are for the held-out test set of **72 accounts**.

| Model | Accuracy | Precision | Recall | F1 | Average precision |
|---|---:|---:|---:|---:|---:|
| Behavioral only | 81.9% | 61.5% | 50.0% | 55.2% | 57.8% |
| **Behavior + graph** | **97.2%** | **88.9%** | **100%** | **94.1%** | **92.7%** |
| Behavior + Node2Vec | 93.1% | 76.2% | **100%** | 86.5% | 84.7% |

### Best-performing model: Behavior + graph

```text
                  Predicted
                Normal  Abuse
Actual Normal      54      2
       Abuse        0     16
```

It identified all 16 abuse-labelled accounts in the test set and produced two false positives. On this simulated dataset, adding graph features improved results over the behavioral-only baseline. The small test set and transductive setup mean these results should be interpreted cautiously.

### Error review

The notebook investigates two errors from the behavioral-only baseline:

- **ACC-170 — false negative:** actual abuse, predicted normal (abuse probability `0.207`). The review suggests checking interaction timing, shared URLs, and linked-account evidence.
- **ACC-214 — false positive:** actual normal, predicted abuse (abuse probability `0.955`). Reported signals include `follow_burst_7d = 23` and `night_activity_ratio = 0.375`; review could include URL content, follow timing, and authentication records.

These examples are prompts for further review—not grounds for automatic enforcement.

## 🚀 Getting started

### Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab
- Gephi (optional, for network visualization)

### Install and run

```bash
git clone https://github.com/youssef324/Social-Network.git
cd Social-Network
pip install pandas numpy networkx scipy matplotlib scikit-learn gensim jupyter
jupyter notebook SNC_Assignment.ipynb
```

Run the notebook cells sequentially, from Section 0 through Section 6. Keep the two input CSV files where the notebook expects them. Generated visualizations, reports, and model outputs are saved in `snc_outputs/`. Gensim is used when available, with a PyTorch fallback for Python 3.14+.

## 🌐 Explore the network in Gephi

[![Open the generated graph in Gephi Lite](https://img.shields.io/badge/Open_graph-Gephi_Lite-orange?style=for-the-badge)](https://lite.gephi.org/v1.1.2/?file=https://raw.githubusercontent.com/youssef324/Social-Network/main/snc_outputs/S7_Gephi.gexf)

1. Run Section 2.1 of the notebook, or open the generated graph using the link above.
2. In Gephi, color nodes by `detected_community` and size them by `pagerank`.
3. Use ForceAtlas2 to explore clusters; export a PNG or PDF if needed.

## ⚠️ Limitations

- **Simulated, small dataset:** 240 accounts and 1,659 interactions; findings may not generalize.
- **Transductive evaluation:** graph metrics and Node2Vec embeddings use observed network topology containing both training and test nodes. This is not a fully isolated inductive evaluation.
- **Course scope:** GCN, GraphSAGE, and adversarial graph attacks are outside this implementation.
- **No automatic enforcement:** predictions require contextual human review and further validation before any real-world use.

## 📁 Repository structure

```text
Social-Network/
├── SNC_Assignment.ipynb
├── README.md
├── data/
│   ├── S7_Account_Nodes.csv
│   ├── S7_Interaction_Edges.csv
│   └── S7_Model_Comparison.csv
└── snc_outputs/
    ├── S7_Gephi.gexf
    ├── network_summary.csv
    ├── model_comparison.csv
    ├── accounts_to_review.csv
    ├── degree_distribution.png
    ├── communities_preview.png
    ├── model_comparison.png
    └── *_confusion.png
```

## 🛠️ Technology

| Tool | Role |
|---|---|
| Python, Pandas, NumPy | Implementation and data handling |
| NetworkX | Graph construction and analysis |
| Scikit-learn | Classification and evaluation |
| Gensim / Word2Vec, PyTorch | Node2Vec embedding training and fallback |
| Matplotlib | Visualizations |
| Gephi | Interactive network exploration |
| Jupyter | Notebook-based workflow |

---

<div align="center">

**Built for Social Network Computing · Cybersecurity**  
Alexandria National University

[⬆ Back to top](#-graph-based-detection-of-suspicious-accounts)

</div>
