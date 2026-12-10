---
name: evaluate-knn-classifier
description: Fit, tune, and assess a k-nearest neighbors classifier on labeled tabular or vector data.
---

# Evaluate a k-nearest neighbors classifier

1. Define the label, predictors, and unit of generalization. Use group
   splits for new people, devices, or batches. Use time-ordered splits for
   future observations. Use stratification for independent labeled rows when
   suitable. Assert that the relevant indices, groups, or time ranges disjoin.
2. Exclude identifiers and outcome-derived fields. Choose a distance metric
   and explain the scale of its inputs. Fit imputation, scaling, and any
   learned representation separately on each training fold. Transform its
   validation rows with those same fitted objects. Check for missing or
   nonfinite values after preprocessing.
3. Use common validation folds to tune a small grid of valid neighbor counts
   and any justified metric or weighting choices. Compare against a majority
   baseline. Use macro-F1 when classes should count equally and fix the
   label set across folds. Report both the selected settings and fold scores.
4. If the feature map is randomized, predeclare several seeds. Compare
   settings by averaging over the same folds and seeds, and report the
   seed spread separately from uncertainty across observation groups.
   Apply the same realized map to training and validation within a split.
5. Record the chosen settings and refit on all development data. Use the
   reserved evaluation set once for the locked comparison. Report per-class
   recall and a confusion matrix alongside the headline metric. If neighbor
   searches or votes are cached, verify predictions for at least one full
   split against a standard kNN estimator with the same settings.
