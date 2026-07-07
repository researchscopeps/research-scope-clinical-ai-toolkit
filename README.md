# Research Scope Clinical AI Toolkit

Open templates for reproducible clinical AI prediction studies in resource-limited health systems.

This repository is maintained by Research Scope.ps as an open-science toolkit for medical students, clinicians, and early-career researchers who want to build transparent, ethical, and reproducible clinical prediction studies.

## Focus Areas

The toolkit is designed around four high-impact healthcare research themes:

- Mortality prediction for hospitalized patients
- Hospital length-of-stay prediction and resource planning
- Robotic surgery outcomes and postoperative risk modeling
- Early diabetes risk prediction before clinical onset

## Why This Project Matters

Many research teams in under-resourced settings have strong clinical questions but limited access to reusable analysis templates, reproducible code, and clear reporting workflows. This project aims to close that gap by providing practical, well-documented templates that can be adapted to local, de-identified datasets.

The goal is not to replace clinicians or researchers. The goal is to help teams move from raw clinical data to transparent, validated, publication-ready analysis with better documentation and fewer avoidable errors.

## Planned Toolkit Modules

- `templates/data_dictionary_template.csv` for structured variable documentation
- `notebooks/01_data_quality_check.ipynb` for missingness, ranges, coding, and outlier review
- `notebooks/02_clinical_prediction_baseline.ipynb` for baseline regression and ML models
- `notebooks/03_model_validation_and_reporting.ipynb` for calibration, discrimination, and sensitivity checks
- `reporting/tripod_ai_checklist.md` for transparent reporting of AI prediction models
- `synthetic_data/` for safe demonstration datasets that do not contain real patient information

## Scientific Workflow

The project follows a reproducible clinical AI workflow:

1. Define the clinical question and target outcome.
2. Create a data dictionary before analysis.
3. Clean and audit de-identified data.
4. Split data responsibly and avoid leakage.
5. Train interpretable baseline models before complex models.
6. Evaluate discrimination, calibration, missingness, and subgroup performance.
7. Document all assumptions and limitations.
8. Prepare manuscript-ready tables, figures, and reporting checklists.

## Responsible AI and Data Safety

This repository is for research and education. It does not provide medical advice and must not be used for unsupervised clinical decision-making.

Principles:

- Use only de-identified or synthetic data in public examples.
- Keep patient-level identifiable data outside public repositories.
- Require human scientific and clinical review of all model outputs.
- Report limitations, uncertainty, bias, and generalizability clearly.
- Align model reporting with TRIPOD-AI and related clinical prediction guidance.

## Intended Users

- Medical and health-science students learning clinical research
- Early-career clinicians building publishable research projects
- Research mentors teaching data analysis and reporting
- Health-system investigators developing local prediction models
- Arabic-speaking research communities needing accessible open templates

## About Research Scope.ps

Research Scope.ps is a Palestinian medical research and training initiative based in Hebron. The initiative supports learners across Palestine and the Arab region through research methodology training, data-analysis mentorship, manuscript development, and publication support.

Public project page: https://sites.google.com/view/researchscope/home

## Roadmap

- Add synthetic clinical datasets for each focus area
- Publish Python and R notebooks for baseline prediction workflows
- Add examples for mortality and length-of-stay modeling
- Add a diabetes risk prediction teaching case
- Add a robotic surgery outcomes reporting template
- Add bilingual English-Arabic teaching notes
- Invite student and clinician contributors through Research Scope.ps activities

## License

This project is released under the MIT License.

## Citation

If you use this toolkit in teaching, research, or workshops, please cite Research Scope.ps and link to this repository.
