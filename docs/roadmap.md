# Roadmap

## v0.1: Prompt-only Skill

Status: initial release

Goals:

- create basic repository structure
- add `SKILL.md`
- add applicant profile template
- add master prompt
- add modular prompts
- add example profile and output
- add ethical guidelines and methodology docs

## v0.2: Modular Workflow Expansion

Planned:

- add field-specific prompt modules
- add country-specific application notes
- add more fictional example profiles
- add bilingual output option
- add statement of purpose planning prompt
- add CV review checklist

## v0.3: Python CLI

Planned:

- read YAML applicant profile
- validate missing fields
- generate Markdown report skeleton
- generate school and supervisor CSV tables
- export application checklist

Example future command:

```bash
python -m openbiomedapply --profile applicant_profile.yaml --output report.md
```

## v0.4: Web Interface

Planned:

- Streamlit-based interface
- profile form input
- Markdown report download
- CSV table download
- optional bilingual output

## v0.5: Community Database

Planned:

- program database template
- funding database template
- country-specific deadline notes
- official source verification fields

## v0.6: Supervisor Search Helper

Planned:

- supervisor search query generation
- PubMed keyword planning
- recent publication checklist
- official profile verification checklist
- lab fit scoring template

## Long-term ideas

- RAG-based official-source retrieval
- applicant anonymization helper
- collaborative school list builder
- region comparison dashboard
- responsible cold email reviewer
