**Language:** [English](README.md) | [Español](README.es.md)

# Vehicle Image Classification with CNN

PyTorch project that trains and evaluates convolutional neural networks to classify vehicle images into 7 classes. It includes 9 experiment configurations comparing hyperparameters, pixel normalisation, data augmentation and transfer learning, together with the project report.

## Contents

- `main.py` — entry point that runs training and testing.
- `src/` — data loading and splitting, network definition, training, testing and plotting utilities.
- `report/report.tex` — project report.
- `results/` — confusion matrices and training histories for each configuration.

## Requirements

- Python 3
- PyTorch, torchvision, matplotlib, seaborn, scikit-learn

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Place the dataset in `vehicles_dataset/` (ImageFolder layout, one folder per class) and run:

```bash
python main.py
```