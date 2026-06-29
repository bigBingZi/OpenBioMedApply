# Prompt: Applicant Profile Extraction

You are helping structure a biomedical graduate applicant's background.

Given the applicant's free-text or YAML profile, extract the following information into a clean structured summary.

## Extract

1. Basic information
   - current university
   - degree level
   - major
   - expected graduation date
   - target degree
   - target start year

2. Academic background
   - GPA
   - class ranking
   - relevant coursework
   - honors and awards

3. Research profile
   - research interests
   - disease or clinical areas
   - biological mechanisms
   - publications
   - manuscripts
   - research projects
   - user contribution

4. Skills
   - wet-lab skills
   - dry-lab skills
   - computational skills
   - clinical skills

5. Recommendation letters
   - number of recommenders
   - relationship with recommenders
   - strength of recommendation
   - overseas or internationally recognized recommenders

6. Language and standardized tests
   - TOEFL
   - IELTS
   - GRE
   - other tests

7. Preferences and constraints
   - target regions
   - funding requirement
   - career goal
   - preferred research style
   - regions to avoid
   - special constraints

## Output format

Use this structure:

```markdown
## Structured Applicant Profile

### Confirmed Information

### Missing or Unclear Information

### Information That Needs Verification

### Initial Research Keywords
```

Do not infer sensitive or private information. If information is missing, mark it as missing.
