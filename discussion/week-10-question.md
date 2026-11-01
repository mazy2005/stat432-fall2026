---
id: w10-mazy2005-oob-pca-preprocessing
title: "OOB Error After Training-Set PCA"
author: "Zhiyuan Ma (mazy2005)"
---

Suppose we fit PCA to all training predictors, keep the first 20 components, and then tune a random forest using OOB misclassification error. Each observation is excluded from some trees, but it helped determine the PCA means and loadings used by those trees. What prediction error does this OOB estimate measure, and when might it differ meaningfully from the error of the complete PCA-plus-forest procedure on new data? How could we evaluate the complete procedure while preserving a final test set, and does the fact that PCA never uses the response labels resolve the concern?
