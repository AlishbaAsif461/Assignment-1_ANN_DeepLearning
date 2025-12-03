## Assignment #1 – Artificial Neural Networks (ANN)

This assignment focuses on implementing and experimenting with **Artificial Neural Networks (ANNs)** using Python and deep learning libraries.

### Files

- **Notebook**: `Assignment#1 Artificial Neural Networks (ANN).ipynb`
- **Requirements**: `requirements_Ass01.txt`

### Objectives

- **Understand** the basic building blocks of ANNs (layers, activations, loss, optimization).
- **Implement** ANN models for a given dataset (e.g., classification or regression).
- **Train, validate, and evaluate** models using appropriate metrics.
- **Experiment** with hyperparameters such as number of layers, neurons, learning rate, batch size, and activation functions.
- **Interpret** results using learning curves, confusion matrices, and/or other visualizations.

### Environment Setup

1. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
source .venv/Scripts/activate   # On Windows (Git Bash / PowerShell)
# or
source .venv/bin/activate       # On Linux / macOS
```

2. Install the required packages:

```bash
pip install -r requirements_Ass01.txt
```

### How to Run the Notebook

1. Launch Jupyter:

```bash
jupyter notebook
```

2. Open the notebook:

   - `Assignment#1 Artificial Neural Networks (ANN).ipynb`

3. Run all cells sequentially:
   - Make sure the kernel is using the environment where you installed the requirements.
   - Modify hyperparameters and architecture as needed, then re-run the training cells to observe their impact.

### Expected Workflow

- **Data Preparation**: Load, clean, and preprocess the dataset (normalization, train/validation/test split, etc.).
- **Model Definition**: Build ANN architectures using a deep learning framework (e.g., TensorFlow/Keras or PyTorch).
- **Training**: Fit the model on training data and monitor loss/accuracy over epochs.
- **Evaluation**: Report performance on validation/test data and visualize metrics.
- **Analysis**: Discuss how architecture and hyperparameters affect results.

### Reporting / Documentation

When documenting your work in the notebook or a separate report, consider including:

- **Dataset description** and preprocessing steps.
- **Model architecture details** (number of layers, neurons, activation functions).
- **Training configuration** (optimizer, learning rate, epochs, batch size).
- **Results** with plots (loss/accuracy curves, confusion matrix, etc.).
- **Conclusions** and possible **future improvements**.
