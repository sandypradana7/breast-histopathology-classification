Experimental Results
This page summarizes the training and validation curves and the test-set confusion matrices supplied for this project.
Training and validation curves
The following figures compare the Baseline and Macenko configurations across 30 epochs.
Training loss
![Training loss comparison](figures/training_loss_comparison.png)
Training accuracy
![Training accuracy comparison](figures/training_accuracy_comparison.png)
Validation loss
![Validation loss comparison](figures/validation_loss_comparison.png)
Validation accuracy
![Validation accuracy comparison](figures/validation_accuracy_comparison.png)
Test-set confusion matrices
Rows represent the actual class and columns represent the predicted class.
Baseline + WGAN-GP + ResNet101 (SGD)# Experimental Results

This page presents the training and validation curves and test-set confusion matrices for the breast histopathology classification experiments.

## 1. Training and Validation Performance

The following figures compare the Baseline and Macenko configurations during model training.

### Training Loss

![Training loss comparison](figures/training_loss_comparison.png)

### Training Accuracy

![Training accuracy comparison](figures/training_accuracy_comparison.png)

### Validation Loss

![Validation loss comparison](figures/validation_loss_comparison.png)

### Validation Accuracy

![Validation accuracy comparison](figures/validation_accuracy_comparison.png)

## 2. Test-Set Confusion Matrices

Rows represent actual classes, while columns represent predicted classes.

### Baseline + WGAN-GP + ResNet101 (SGD)

![Confusion matrix: Baseline + WGAN-GP + ResNet101](figures/confusion_matrix_baseline_wgangp_resnet101.png)

### Macenko + WGAN-GP + ResNet101 (SGD)

![Confusion matrix: Macenko + WGAN-GP + ResNet101](figures/confusion_matrix_macenko_wgangp_resnet101.png)

## 3. Evaluation Metrics

Each confusion matrix contains 254 test samples.

| Metric | Baseline + WGAN-GP | Macenko + WGAN-GP |
|---|---:|---:|
| Accuracy | 96.06% | 96.85% |
| Malignant Precision | 97.09% | 96.07% |
| Malignant Recall | 97.09% | 99.42% |
| Malignant F1-score | 97.09% | 97.71% |
| Macro F1-score | 95.50% | 96.33% |

These metrics are calculated from the supplied confusion matrices, not copied from the original evaluation logs. PR-AUC and ROC-AUC are not reported here because the corresponding source values were not supplied with these figures.

## 4. Interpretation

- The Macenko + WGAN-GP configuration achieved higher accuracy and malignant recall in the supplied test-set confusion matrix.
- Its malignant precision was slightly lower than the Baseline + WGAN-GP configuration.
- These observations describe the supplied confusion matrices only and do not establish statistical significance or guarantee generalization to other datasets.

## 5. Reproducibility

See the notebooks in the `../notebooks/` directory for implementation details.

The BreaKHis dataset is not included in this repository. Users must obtain the dataset through its official distribution channel and configure the dataset paths as described in the notebooks.
![Confusion matrix: Baseline + WGAN-GP + ResNet101](figures/confusion_matrix_baseline_wgangp_resnet101.png)
Macenko + WGAN-GP + ResNet101 (SGD)
![Confusion matrix: Macenko + WGAN-GP + ResNet101](figures/confusion_matrix_macenko_wgangp_resnet101.png)
Metrics calculated from the supplied confusion matrices
Each confusion matrix contains 254 test samples.
Metric	Baseline + WGAN-GP	Macenko + WGAN-GP
Accuracy	96.06%	96.85%
Malignant precision	97.09%	96.07%
Malignant recall	97.09%	99.42%
Malignant F1-score	97.09%	97.71%
Macro F1-score	95.50%	96.33%
These metrics are calculated from the displayed confusion matrices, not copied from the original evaluation logs. PR-AUC, ROC-AUC, confidence intervals, and repeated-run summary statistics are not reported here because the corresponding source values were not supplied with these figures.
Interpretation
In this test-set comparison, the Macenko + WGAN-GP confusion matrix has higher accuracy and malignant recall.
Its malignant precision is slightly lower than that of Baseline + WGAN-GP.
These observations describe only the supplied confusion matrices. They do not establish statistical significance or guarantee generalization to other datasets.
The training and validation curves are presented as supplied; the underlying epoch-level numeric logs were not provided.
Reproducibility
See the notebooks in `../notebooks/` for implementation details. Dataset files are not included in this repository. Users must obtain BreaKHis through its official distribution channel and configure the dataset path as described in the notebooks.
