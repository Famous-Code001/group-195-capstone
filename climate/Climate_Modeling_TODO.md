# Climate Modeling: Remaining Write-up Tasks

Use this file as a checklist while completing the modeling section in
`Climate_DataUnderstanding_Gloria.ipynb`. Run the notebook in Colab, then write
your own discussion based on the results from that run.

## Model comparison

- [ ] Compare the observed cross-validation ROC-AUC, precision, recall, and F1
      for logistic regression, random forest, and gradient boosting.
- [ ] Include fold-to-fold variability when discussing the scores.
- [ ] Explain the stated selection rule (highest mean cross-validation ROC-AUC)
      and whether it is the right priority for this use.
- [ ] Note that precision, recall, and F1 use a 0.5 probability threshold and
      can change if the threshold changes.

## Holdout evaluation

- [ ] Report the actual holdout metrics from this run.
- [ ] Explain the confusion matrix and the false-positive/false-negative
      trade-offs for this dataset.
- [ ] State that this is an internal holdout estimate, not external validation
      or a guarantee of future performance.

## Interpretation and limitations

- [ ] Describe the measured ranking and uncertainty in permutation importance.
- [ ] Note that correlated temperature features can share signal and that
      `age`, `is_under_5`, and `age_group` overlap by design.
- [ ] Explain that feature importance is predictive, not causal.
- [ ] Discuss subgroup fairness, label/data quality, external validation, and
      human oversight.
- [ ] Do not frame model scores as an individual's clinical risk.

## Final report

- [ ] State the model-selection rule and measured results.
- [ ] Justify whether the selected model is suitable for the project objective.
- [ ] Summarize useful patterns and limitations without claiming causation.
- [ ] Include external validation, subgroup fairness, data quality, privacy,
      and human oversight as requirements before any practical health-related
      use.
