---
name: gather-requirements
description: Collects job search requirements from the user interactively. Ensures all necessary criteria are captured before dispatching crawler agents.
---

# Gather Job Search Requirements

Use this skill to collect all necessary job search parameters from the user before starting the crawl.

## Required Information

Ask the user for ALL of the following. Use the AskUserQuestion tool to collect missing information efficiently.

### Must Have:
1. **Job Title / Role** — What position are they looking for?
2. **Tech Stack** — What technologies do they want to work with?
3. **Years of Experience** — What's their experience level?
4. **Location Preference** — Where do they want to work? (Remote/City/Country)
5. **Job Type** — Full-time, Part-time, Contract, or Internship?

### Nice to Have:
6. **Salary Range** — Minimum expected compensation (and currency)
7. **Company Size** — Startup, mid-size, enterprise, or no preference?
8. **Industry** — Any specific industries to target or avoid?
9. **Other Filters** — Visa sponsorship, specific companies, exclude certain companies, etc.

## How to Ask

If the user provides some info in their initial message, extract what you can and only ask for what's missing. Use the AskUserQuestion tool with multi-select where appropriate.

Example question flow for missing fields:

```
Question 1: "What job title or role are you looking for?"
  Options: ["Frontend Developer", "Backend Developer", "Full Stack Developer", "DevOps Engineer"]

Question 2: "What's your preferred work location?"
  Options: ["Remote (Worldwide)", "Remote (US only)", "Hybrid", "On-site"]

Question 3: "What's your experience level?"
  Options: ["Entry Level (0-2 years)", "Mid Level (2-5 years)", "Senior (5-8 years)", "Staff/Lead (8+ years)"]

Question 4: "What job type are you looking for?"
  Options: ["Full-time", "Contract", "Part-time", "Internship"]
```

## Output

After collecting all requirements, format them as a structured summary:

```
## Search Criteria
- **Role**: [title]
- **Tech Stack**: [technologies]
- **Experience**: [years]
- **Location**: [preference]
- **Job Type**: [type]
- **Salary**: [range or "Any"]
- **Company Size**: [preference or "Any"]
- **Industry**: [preference or "Any"]
- **Other**: [additional filters or "None"]
```

Confirm the criteria with the user before proceeding to the crawl phase.
