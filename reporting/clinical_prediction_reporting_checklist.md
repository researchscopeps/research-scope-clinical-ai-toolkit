# Clinical Prediction Reporting Checklist

This checklist helps Research Scope.ps contributors prepare transparent clinical prediction studies. It is inspired by TRIPOD-AI principles and should be adapted to local institutional and journal requirements.

## Study Question

- State the clinical setting and population.
- Define the prediction time point.
- Define the target outcome before analysis.
- Explain why the prediction task matters clinically.

## Data and Privacy

- Confirm that public examples use synthetic or de-identified data only.
- Document inclusion and exclusion criteria.
- Describe data sources and collection period.
- Report missingness for every candidate predictor.
- Exclude direct identifiers from all public files.

## Predictors and Outcomes

- Provide a data dictionary for all variables.
- Define units, coding, and allowed values.
- Explain predictor selection and clinical rationale.
- Avoid variables that leak future information into the model.

## Modeling

- Start with interpretable baseline models.
- Pre-specify train/test or validation strategy.
- Report class imbalance and mitigation steps.
- Compare discrimination and calibration.
- Include sensitivity analyses when possible.

## Validation and Error Checking

- Check calibration plots and calibration slope/intercept.
- Report AUC or C-statistic where appropriate.
- Report Brier score or other probabilistic performance metrics when relevant.
- Examine subgroup performance where sample size permits.
- Document assumptions, limitations, and external validity risks.

## Responsible Use

- State that outputs are for research and education, not unsupervised clinical decision-making.
- Require human clinical and statistical review before dissemination.
- Discuss potential bias and fairness concerns.
- Clarify whether the model is exploratory, internally validated, or externally validated.

## Reproducibility Package

- Analysis code or notebook
- Data dictionary
- Synthetic or de-identified example data when allowed
- Environment/package list
- Figure-generation code
- Manuscript-ready table shells
- Model card or limitations note
