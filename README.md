# OpenBioMedApply

**OpenBioMedApply** is an open-source, skill-based toolkit for biomedical, medical, pharmaceutical, public health, and life science graduate applicants.

It helps applicants structure their academic profiles, extract research keywords, generate application planning reports, and prepare supervisor-matching strategies using transparent and editable workflows.

> This project is **not** an admission prediction tool. It does not guarantee admission, replace official university information, or replace professional advising.

## Why this project exists

Graduate application planning can be confusing, especially for international applicants in biomedical and medical-related fields. Applicants often need to organize many pieces of information at the same time:

- academic background
- research experience
- publications and manuscripts
- wet-lab and computational skills
- recommendation letters
- language scores
- funding requirements
- target countries and programs
- potential supervisors
- career goals

OpenBioMedApply turns this messy process into a structured, reusable workflow.

## Who this is for

This toolkit is designed for applicants interested in:

- PhD programs
- thesis-based Master's programs
- research Master's programs
- research assistant positions
- pre-PhD research training opportunities

Relevant fields include:

- biomedical sciences
- medicine
- pharmacy
- public health
- bioinformatics
- molecular biology
- neuroscience
- cardiovascular research
- cancer biology
- immunology
- epidemiology
- translational medicine
- AI for medicine

## Current version: v0.1 Prompt-only Skill

The current version is intentionally simple. It includes:

- a reusable skill manifest: `SKILL.md`
- applicant profile template: `applicant_profile.yaml`
- modular prompts for application planning
- school and supervisor matching table templates
- example profile and example output report
- methodology, roadmap, ethical guidelines, and data source notes

No coding is required for v0.1.

## Repository structure

```text
OpenBioMedApply/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── skills/
│   └── biomedical-grad-application/
│       ├── SKILL.md
│       ├── prompts/
│       │   ├── 00_master_prompt.md
│       │   ├── 01_profile_extraction.md
│       │   ├── 02_application_positioning.md
│       │   ├── 03_school_shortlisting.md
│       │   ├── 04_supervisor_matching.md
│       │   ├── 05_cold_email_strategy.md
│       │   └── 06_risk_check.md
│       ├── templates/
│       │   ├── applicant_profile.yaml
│       │   ├── school_match_table.csv
│       │   └── supervisor_match_table.csv
│       └── examples/
│           ├── example_profile_biomedical_phd.yaml
│           └── example_output_report.md
├── docs/
│   ├── methodology.md
│   ├── roadmap.md
│   ├── ethical_guidelines.md
│   └── data_sources.md
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
```

## Quick start

### Step 1: Copy the profile template

Open:

```text
skills/biomedical-grad-application/templates/applicant_profile.yaml
```

Copy it and fill in your own background.

### Step 2: Use the master prompt

Open:

```text
skills/biomedical-grad-application/prompts/00_master_prompt.md
```

Paste the prompt into your preferred LLM tool together with your completed applicant profile.

### Step 3: Generate an application planning report

The expected output includes:

1. applicant profile summary
2. research keyword extraction
3. application competitiveness assessment
4. region and degree strategy
5. school shortlisting framework
6. supervisor matching strategy
7. risk and uncertainty check
8. profile improvement suggestions
9. cold email strategy
10. 1-month, 3-month, and 6-month action plan

## Design principles

OpenBioMedApply follows these principles:

- **Transparent**: scoring and recommendations should be explainable.
- **Editable**: users can modify prompts, templates, and outputs.
- **Generalizable**: the workflow is for biomedical applicants broadly, not for one specific applicant.
- **Community-maintained**: users can contribute field-specific prompts, examples, and data templates.
- **Responsible**: the project avoids admission guarantees, fabricated claims, and fake precision.

## What this project does not do

OpenBioMedApply does not:

- guarantee admission outcomes
- predict exact admission probability
- replace official admissions websites
- replace professional advising
- fabricate CV content, publications, or recommendation letters
- confirm whether a supervisor is currently recruiting unless verified from reliable sources

## Roadmap

- v0.1: prompt-only skill and templates
- v0.2: modular prompt workflow and more examples
- v0.3: Python CLI for generating Markdown and CSV reports
- v0.4: Streamlit web interface
- v0.5: community-maintained program and funding database
- v0.6: supervisor search helper with official-source verification checklist

See [`docs/roadmap.md`](docs/roadmap.md) for details.

## Contributing

Contributions are welcome. You can help by:

- improving prompts
- adding example applicant profiles
- improving ethical guidelines
- adding country-specific application notes
- creating field-specific keyword templates
- improving supervisor matching criteria
- building CLI or web app versions

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## License

This project is released under the MIT License.
