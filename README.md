# Indonesian Food Image Classification

A computer-vision experiment for recognizing food categories with ConvNeXt, PyTorch, and modern training techniques.

## Project overview

The notebook covers dataset inspection, stratified splitting, augmentation, class balancing, transfer learning, and model evaluation. It is organized as a reproducible case study rather than an unexplained notebook upload.

## Highlights

- ConvNeXt-based image classifier through `timm`.
- Stratified train/validation splitting.
- Weighted sampling for class imbalance.
- Mixup, exponential moving average, and mixed-precision training.
- Accuracy-based evaluation and training-history export.

## Repository structure

```text
.
├── notebooks/
│   └── food_classification_convnext.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting started

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Configure the dataset path inside the notebook before starting training.

## Results

The recorded experiment reached approximately 92% accuracy on its evaluation split. The number should be read together with the dataset composition, split strategy, and class distribution; it is not a benchmark for every Indonesian food dataset.

## Next steps

- Publish a class-level precision/recall table and confusion matrix.
- Add a small inference demo with sample images.
- Track dataset provenance and experiment configuration.
- Export the best model through a versioned release.

## License and data

Dataset ownership and redistribution rights remain with their respective sources. No dataset is distributed in this repository.
