# DR-Transformer-Project — Person 1: MobileViT-S

## 1. Project
Robust and Explainable Lightweight Transformers for Diabetic Retinopathy.

This contribution implements and evaluates MobileViT-S for:
- Five-class diabetic retinopathy grading.
- Binary referable-DR classification.
- Robustness to image corruptions.
- External evaluation on IDRiD.
- Grad-CAM explainability.
- Model efficiency measurement.
- Standard preprocessing versus CLAHE.

## 2. Datasets

### APTOS 2019
- Original images audited: 3,662.
- Conflicting duplicate images excluded: 62.
- Final dataset: 3,600 images.
- Train: 2,516.
- Validation: 541.
- Test: 543.
- Duplicate-group leakage between splits: zero.

Permanent split files are in `APTOS_SPLITS/`.

Dataset source: Kaggle APTOS 2019 Blindness Detection competition.

### IDRiD
- External testing images: 103.
- Used only for external evaluation.
- No training or tuning on the external test set.

Dataset source: IDRiD public dataset.

## 3. Preprocessing

### Standard
- Resize to 256 × 256.
- Random horizontal flip and rotation during training.
- Color jitter during training.
- Convert to tensor.
- Normalize with mean (0,0,0) and standard deviation (1,1,1).

### CLAHE
- Applied in LAB color space.
- CLAHE applied to the L channel.
- Clip limit: 2.0.
- Tile grid size: 8 × 8.
- Same permanent APTOS splits.

## 4. Model and training

- Architecture: MobileViT-S.
- Pretrained weights: enabled.
- Number of classes: 5 for grading; 2 for binary classification.
- Input size: 256 × 256.
- Epochs: 15.
- Optimizer: AdamW.
- Learning rate: 0.0001.
- Weight decay: 0.0001.
- Loss: Weighted Cross Entropy.
- Random seed: 42.
- Five-class checkpoint selection: best validation QWK.
- Binary checkpoint selection: best validation AUROC.

See the experiment configuration JSON files for recorded settings.

## 5. APTOS test results

### Standard five-class model
- Accuracy: 83.98%.
- Macro-F1: 69.62%.
- QWK: 0.9062.

### CLAHE five-class model
- Accuracy: 81.22%.
- Macro-F1: 68.68%.
- QWK: 0.9086.

### Binary model
- AUROC: 98.97%.
- Accuracy: 92.82%.
- Precision: 85.89%.
- Sensitivity: 97.64%.
- Specificity: 89.73%.
- F1-score: 91.39%.
- Macro-F1: 92.61%.

## 6. External evaluation on IDRiD

### Five-class
- Accuracy: 37.86%.
- Macro-F1: 29.48%.
- QWK: 0.5219.

### Binary
- AUROC: 85.82%.
- Accuracy: 79.61%.
- Precision: 89.09%.
- Sensitivity: 76.56%.
- Specificity: 84.62%.
- F1-score: 82.35%.
- Macro-F1: 79.11%.

These results show a performance drop on the external dataset.

## 7. Robustness experiments

The standard five-class model was evaluated under:
- Gaussian noise.
- Gaussian blur.
- Brightness changes.
- Contrast changes.
- JPEG compression.

Five severity levels were tested for each corruption.

At severity 5, the largest accuracy drop was observed with JPEG compression: 14.74 percentage points compared with clean test accuracy.

The corruption settings are custom experimental settings, not a standardized benchmark.

## 8. Explainability

Grad-CAM was used to visualize image regions influencing MobileViT-S predictions.

Six test examples were saved, including correct and incorrect predictions.

Grad-CAM visualizations are illustrative and do not prove that the model focuses on medically meaningful lesions.

## 9. Efficiency

Measurements on a Tesla T4 GPU:
- Parameters: 4,940,837 (4.94M).
- Checkpoint size: 56.89 MB.
- Inference latency: 9.397 ms/image.
- Peak allocated GPU memory: 483.50 MB.
- Estimated computation: 1.8552 GFLOPs/image using fvcore.

The GFLOPs value is an estimate; fvcore reported unsupported operators that may not be included.

## 10. Important files

- `APTOS_SPLITS/`: permanent train, validation and test CSV files.
- `ENVIRONMENT_INFO.txt`: software and hardware information.
- `requirements.txt`: Python dependencies.
- `MOBILEVIT_EXPERIMENT_CONFIG.json`: standard five-class configuration.
- `MOBILEVIT_BINARY_CONFIG.json`: binary configuration.
- `MOBILEVIT_CLAHE_CONFIG.json`: CLAHE configuration.
- `IDRID_EVALUATION_CONFIG.json`: external evaluation configuration.
- `checkpoints/`: standard five-class checkpoint and history.
- `binary_checkpoints/`: binary checkpoint and results.
- `clahe_checkpoints/`: CLAHE checkpoint and history.
- `IDRID_EXTERNAL_RESULTS/`: external evaluation results.
- `ROBUSTNESS_RESULTS/`: corruption evaluation results.
- `EXPLAINABILITY_RESULTS/`: Grad-CAM examples.
- `EFFICIENCY_RESULTS/`: efficiency measurements.
- `training_graphs/`: training and comparison plots.

## 11. Reproducibility

1. Obtain the APTOS 2019 and IDRiD datasets from their original sources.
2. Make the image folders available in the expected paths.
3. Use the saved APTOS split CSV files.
4. Install the dependencies listed in `requirements.txt`.
5. Open the project notebook and execute the relevant sections.
6. Use the saved configurations, checkpoints and result files to reproduce and verify the experiments.

See the notebook for the complete implementation and evaluation procedures.

## 12. Limitations

- External evaluation was performed on a relatively small IDRiD test set.
- Performance differs between APTOS and IDRiD.
- Robustness corruption settings are custom.
- Grad-CAM explanations are qualitative.
- Efficiency measurements depend on the hardware and measurement setup.
