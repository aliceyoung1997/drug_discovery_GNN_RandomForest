🧬 AI Drug Discovery Pipeline: QSAR + Graph Neural Networks
📌 Overview

This project builds an end-to-end machine learning pipeline for predicting bioactivity of small molecules using data from ChEMBL.

It compares two approaches:

- Classical QSAR model using molecular fingerprints + Random Forest
- Deep learning model using molecular graphs + Graph Neural Networks (GNN)

The goal is to demonstrate how different molecular representations impact predictive performance in drug discovery.

---

Packages Used
- Python
- pandas / numpy
- scikit-learn
- RDKit
- PyTorch
- PyTorch Geometric
- matplotlib / seaborn

---

Objectives
- Process and clean bioactivity data
- Label compounds as active vs inactive
- Generate molecular representations:
  - Morgan fingerprints (RDKit)
  - Graph structures (atoms + bonds)
- Train and evaluate:
  - Random Forest model
  - Graph Neural Network (GCN)
- Evaluate model performance using ROC-AUC

---
Dataset
- Source: ChEMBL bioactivity data

Random Forest (Baseline QSAR)
- Features: Morgan fingerprints (ECFP, 1024 bits) via RDKit
- Model: Random Forest (scikit-learn)
- Captures predefined chemical substructures

Graph Neural Network (GNN)
- Framework: PyTorch + PyTorch Geometric
- Representation:
  - Nodes = atoms
  - Edges = bonds
- Model: Graph Convolutional Network (GCN)
- Learns molecular features directly from structure

---
Results
| Model	| Representation	| ROC-AUC |
| ---- | ------| -----|
|Random Forest|	Morgan fingerprints	|~0.97|
|GNN (GCN)	|Molecular graph|	~0.94–0.95|

---
Key Insights
- Feature engineering (fingerprints) remains highly effective for QSAR
- GNNs can approach similar performance without predefined features
