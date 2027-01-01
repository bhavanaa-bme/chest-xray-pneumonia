# Chest X-ray Pneumonia Classifier (learning project)
Classifies children's chest X-rays as normal or pneumonia using logistic regression on 64 × 64 pixels.

**Data:** PneumoniaMNIST (MedMNIST, CC BY 4.0). Split: 4,708 train, 524 validation, 624 test.

**Method:** balanced class weights; `C` chosen by validation AUC; cut-off set for about 95% validation sensitivity, then tested once.

| Metric | Validation | Test (95% CI) |
|---|---|---|
| Sensitivity | ~0.95 | 0.967 (0.947 to 0.982) |
| Specificity | 0.948 | 0.722 (0.662 to 0.778) |
| AUC | 0.991 | 0.916 (0.888 to 0.939) |

**Key finding:** performance dropped on the test set, especially specificity, so validation results alone were optimistic.

**Limitations:** low resolution, paediatric images only, no external validation. Not for clinical use.

**Citation:** Yang et al., "MedMNIST v2", Scientific Data, 2023; Kermany et al., Cell, 2018.
