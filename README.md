# Network Intrusion Detection with Graph Neural Networks on CIC-IDS-2017

The purpose of this project is to explore Graph Neural Network (GNN) architectures for network intrusion detection using the CIC-IDS-2017 dataset.Implementing and comparing graph level and edge level GNNs using Graph Convolutional Networks (GCN) and Graph Attention Networks (GAT) for both binary (benign vs malicious) and multi-class (15 attack types) classification tasks. 

The GNN models are benchmarked against a LightGBM baseline, a gradient boosting technique which serves as a strong tabular reference. 

**Key Components**
- Preprocessing: Data Clearning and preparation for both LightGBM and GNNs (see `preprocessing.ipynb`)
- Baseline: LightGBM models for binary and multi-class (see `lightgbm.ipynb`)
- GNNs: Graph-level implementations (gnn_binary_graph_level.ipynb, gnn_multi_graph_level.ipynb) aggregate flows into time-windowed subgraphs for whole-graph prediction; edge-level (gnn_binary_edge_level.ipynb, gnn_multi_edge_level.ipynb) predict per-flow while using message passing for context.

**Metrics**
- Binary: Metrics include AUC, F1, Precision and Recall
- Multi: Macro/weighted F1

## Dataset
The CIC-IDS-2017 dataset, sourced from the Canadian Institute for Cybersecurity (https://www.unb.ca/cic/datasets/ids-2017.html), contains ~2.8 million labeled network flows from benign and attack scenarios (e.g., DDoS, DoS, PortScan, Bot). It includes 78 features like packet lengths, inter-arrival times, and window sizes. The dataset is imbalanced: ~76% benign in binary view; multi-class has rare attacks (e.g., Heartbleed: 11 samples).

## Feature Importance
Feature importance from LightGBM (gain-based) highlights discriminative attributes. For binary classification, top features emphasize packet length variations and window sizes.

For multi-class, flow timing and rates dominate such as init_win_bytes_backward, bwd_packet_length_max, min_seg_size_forward

These informed GNN feature selection, showing overlap (e.g., window bytes) but task-specific differences (e.g., more IAT features in multi-class).

<p align="center">
  <img src="results/figures/binary_importance.png" width="45%" />
  <img src="results/figures/multiclass_importance.png" width="45%" />
</p>

## Binary Intrusion Detection Findings

The binary task (benign vs. malicious) is relatively straightforward due to strong discriminative patterns in flow features.

| Model                  | AUC     | F1      | Precision | Recall  |
|-----------------------|---------|---------|-----------|---------|
| LightGBM (baseline)   | 0.99996 | 0.99758 | 0.99554   | 0.99963 |
| Edge-level GAT        | 0.99943 | 0.99115 | 0.99136   | 0.99095 |
| Edge-level GCN        | 0.99730 | 0.98285 | 0.99445   | 0.97152 |
| Graph-level GAT       | 0.99474 | 0.88889 | 1.00000   | 0.80000 |
| Graph-level GCN       | 0.98947 | 0.75000 | 1.00000   | 0.60000 |

- **LightGBM** achieves near-perfect performance on tabular per-flow features.
- **Edge-level GNNs** are highly competitive, with GAT closing the gap to within ~0.006 F1 of LightGBM. Attention mechanisms prove valuable for focusing on relevant connections.
- **Graph-level GNNs** significantly underperform due to aggregation (time-window labeling dilutes per-flow signals and introduces label noise).

Normalized confusion matrices (row-wise = recall per class) highlight the near-perfect separation achieved by the top models:

<p align="center">
  <img src="results/figures/lightgbm_binary_cm_normalized.png" width="32%" />
  <img src="results/figures/gcn_binary_edge_cm_normalized.png" width="32%" />
  <img src="results/figures/gat_binary_edge_cm_normalized.png" width="32%" />
</p>




## Multi-Class Attack Classification Findings

The multi-class task (15 classes) is far more challenging due to severe imbalance — many rare attacks have only dozens or single-digit samples.

| Model                  | Macro F1 | Weighted F1 |
|-----------------------|----------|-------------|
| LightGBM (baseline)   | 0.86186  | 0.99831     |
| Edge-level GCN        | 0.37980  | 0.85581     |
| Edge-level GAT        | 0.31942  | 0.88152     |
| Graph-level GCN       | ~1.00*   | ~1.00*      |
| Graph-level GAT       | ~1.00*   | ~1.00*      |

Graph-level results appear perfect but are misleading as only 4 classes were present in test windows; rare attacks rarely dominate a time window, which highlighted a significant limitation in my Graph Level implementation using time windows. 

- **LightGBM** remains dominant, achieving strong macro F1 (0.86) and handling minority classes reasonably well (e.g., Bot F1 0.78).
- **Edge-level GNNs** struggle with rare classes, yielding low macro F1 (~0.32–0.38) despite decent weighted F1 from majority class performance.

## Conclusion
LightGBM remained the strongest performer overall on CIC-IDS-2017, achieving near perfect results in binary detection and solid performance in multi-class despite the severe imbalance.

For binary intrusion detection, edge level GNNs, particularly GAT prove highly effective, approaching LightGBM's performance and showing that relational modeling via message passing can add meaningful value. Graph level approaches, suffer from information loss due to the temporal aggregation

In Multi Class classification, the challenge of rare attacks expose the limitations on all GNN implementations throughout this project. 

