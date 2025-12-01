# Transfer Learning Agentic AI Framework for Explainable and Robust Network Intrusion Detection

## Overview
This project implements an advanced modular Transfer Learning Agentic AI framework designed for Network Intrusion Detection Systems (IDS) using tabular data. The framework trains a custom Deep Neural Network (DNN) with residual blocks to create a reusable feature encoder (latent space). This DeepLearnerAgent is part of a multi-agent Intelligent Decision Maker that includes a quantum-inspired FeatureAnalystAgent and a temporal pattern-based BehaviorMonitorAgent. Together, they collaboratively generate robust predictions for network events, assign threat levels, and produce extensive interpretability visualizations.

## Features
- Custom DNN with residual blocks as a feature encoder
- Multi-agent system for decision-making using weighted voting and confidence scoring
- Quantum-inspired feature selection and temporal behavior monitoring agents
- Robust threat level classification and prediction
- Comprehensive performance metrics and interpretability visualizations using Plotly
- Data preprocessing pipeline including SMOTE for class balancing and class weights computation
- Evaluation on KDDCup99 dataset with high accuracy and F1-scores
- Baseline model implementations for performance comparison

## Installation
Make sure you have Python 3.8+ installed along with the following dependencies:


Additional libraries used:
- `imblearn` for SMOTE oversampling
- `tensorflow` and `keras` for deep learning model implementation
- `scikit-learn` for preprocessing and metrics
- `plotly` and `matplotlib` for visualization

## Usage

### Running the Full Pipeline
You can run the complete training, evaluation, and visualization pipeline using the main script:



The pipeline includes:
- Data loading and preprocessing
- Transfer learning model building and training
- Intelligent multi-agent system setup
- Evaluation on test set with detailed metrics
- Generation and saving of publication-ready plots for performance and interpretability

### Loading and Using Trained Models
After training, models and scalers are saved for deployment. They can be loaded using:


Visualizations can then be generated from stored results.

## Project Structure
- `TransferLearningIDSModel`: Custom deep transfer learning model with residual connections
- `IntelligentAgent` classes: DeepLearnerAgent, FeatureAnalystAgent, BehaviorMonitorAgent, and the IntelligentDecisionMaker
- `DataProcessor`: Handles data loading, cleaning, preprocessing, balancing, and class weighting
- `TransferLearningIDSFramework`: Orchestrates the complete pipeline from data loading to evaluation
- Visualization module for generating 6 detailed plots including confusion matrix, threat distributions, confidence analysis, anomaly reliability, and more
- Baseline implementations for common ML models to compare against the deep transfer learning approach

## Performance
- Achieves accuracy above 99.8% on the test set of KDDCup99 dataset
- High precision, recall, and F1-scores indicating robust detection capability
- Interpretability through multi-agent explainability score and feature attribution

## Visualizations
The framework generates multiple advanced visualizations (saved as PNGs), such as:
- Overall performance metrics and normalized confusion matrix
- Per-class precision, recall, and F1-score analysis
- Donut chart of threat distribution
- Confidence distribution violin and KDE plots
- Anomaly vs confidence heatmaps
- Threat metric bubble charts highlighting anomaly and confidence across threat levels

## Citation
If you use this framework, please cite the associated research paper or repository once available.

---

For questions or contributions, feel free to open issues or pull requests.

