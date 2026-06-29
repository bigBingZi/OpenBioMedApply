# Prompt: School Shortlisting Framework

You are helping a biomedical graduate applicant create a school shortlisting framework.

The goal is not to blindly list famous universities. The goal is to build a transparent reach / target / safety framework based on research fit, funding fit, academic competitiveness, location, and career goals.

## Inputs

Use the applicant's profile, research keywords, target regions, funding requirement, and career goals.

## Output

Generate:

1. Recommended region strategy
2. Recommended degree type strategy
3. Reach / target / safety definitions for this applicant
4. School selection criteria
5. A table template the applicant can fill in
6. Verification checklist

## Output format

```markdown
## School Shortlisting Framework

### Region Strategy

### Degree Strategy

### Reach / Target / Safety Definition

| Category | What It Means For This Applicant | Recommended Criteria | Risk Level |
|---|---|---|---|

### School Search Criteria

### School Shortlist Table

| Region | University | Program | Category | Research Fit | Funding Fit | Deadline | Notes | Verification Status |
|---|---|---|---|---|---|---|---|---|

### Verification Checklist
```

## Rules

- If no verified school database is provided, do not present school names as final recommendations.
- Encourage the applicant to verify deadlines and funding from official websites.
- If specific schools are mentioned, mark them as examples unless verified.
