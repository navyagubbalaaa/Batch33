# Centrality Difference and Similarity Fusion for Link Prediction in Complex Networks (CDSF-LP)

## Overview

CDSF-LP is a centrality-based link prediction framework designed to identify missing or potential connections in undirected and unweighted complex networks. The framework integrates centrality similarity, centrality difference, and neighborhood-based structural similarity through a validation-guided weighted fusion mechanism.

## Key Features

- Four centrality measures: Degree, Closeness, Betweenness, and Eigenvector Centrality.
- Centrality similarity using cosine similarity.
- Centrality difference using normalized Manhattan distance.
- Structural similarity using the Adamic–Adar index.
- Validation-guided fusion weight optimization.
- Comparison with five conventional link prediction methods.
- Ablation study and statistical significance analysis.
- Independent dataset execution using Google Colab.
- Automatic generation of experimental results in CSV format.

## Benchmark Datasets

- Dmela
- GrQc
- LastFM
- OpenFlights
- Power

## Evaluation Metrics

- AUROC
- AUPR (Average Precision)
- Precision
- Recall
- F1-Score

## Technologies Used

Python, NetworkX, NumPy, Pandas, Scikit-learn, SciPy, Google Colab, and Google Drive.

## Research Objective

The primary objective is to investigate whether similarities and differences between node centrality profiles provide complementary information for link prediction when combined with conventional structural similarity measures.

## Experimental Status

Four benchmark datasets have been successfully evaluated. Evaluation of the Power dataset is pending due to a connectivity-preserving edge-splitting constraint.
