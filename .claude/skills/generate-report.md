---
name: generate-report
description: Generates a comprehensive markdown report from crawled job listings. Organizes results by source, adds statistics, and highlights top matches.
---

# Generate Job Search Report

Use this skill to compile all crawler results into a single, well-organized markdown report.

## Report Structure

Generate the report with the following sections:

```markdown
# Job Search Report

**Generated**: [date and time]  
**Search ID**: [YYYY-MM-DD-HHMMSS]

---

## Search Criteria

| Field | Value |
|-------|-------|
| Role | [title] |
| Tech Stack | [technologies] |
| Experience | [years] |
| Location | [preference] |
| Job Type | [type] |
| Salary Range | [range] |
| Company Size | [preference] |

---

## Summary

- **Total Jobs Found**: [N]
- **By Source**: LinkedIn ([n]), Indeed ([n]), Glassdoor ([n]), RemoteOK ([n]), WWR ([n]), Naukri ([n])
- **Jobs with Contact Info**: [N out of total] — [X] with email, [Y] with phone
- **Average Match Score**: [X/5]
- **Salary Range Observed**: [min] — [max]
- **Top Companies**: [company1], [company2], [company3]

---

## Top 5 Recommended Jobs

[Top 5 jobs by match score with brief reasoning — include contact info if available]

---

## Contact Directory

> Quick reference of all jobs where HR/recruiter contact details were found.

| # | Company | Role | Contact Name | Email | Phone |
|---|---------|------|-------------|-------|-------|
| 1 | [company] | [title] | [name] | [email] | [phone] |
| 2 | ... | ... | ... | ... | ... |

*Only jobs with at least one contact detail are listed here. See full listings below for all jobs.*

---

## All Jobs by Source

### LinkedIn Jobs

| # | Title | Company | Location | Salary | Match | Contact Name | Email | Phone | Apply Link |
|---|-------|---------|----------|--------|-------|-------------|-------|-------|------------|
| 1 | [title] | [company] | [loc] | [salary] | X/5 | [name or —] | [email or —] | [phone or —] | [link] |

<details><summary>Detailed Listings (click to expand)</summary>

[Full detailed entries for each LinkedIn job with complete requirements, notes, etc.]

</details>

### Indeed Jobs

| # | Title | Company | Location | Salary | Match | Contact Name | Email | Phone | Apply Link |
|---|-------|---------|----------|--------|-------|-------------|-------|-------|------------|
| 1 | [title] | [company] | [loc] | [salary] | X/5 | [name or —] | [email or —] | [phone or —] | [link] |

<details><summary>Detailed Listings (click to expand)</summary>

[Full detailed entries for each Indeed job with complete requirements, notes, etc.]

</details>

### Glassdoor Jobs

| # | Title | Company | Location | Salary | Rating | Match | Contact Name | Email | Phone | Apply Link |
|---|-------|---------|----------|--------|--------|-------|-------------|-------|-------|------------|
| 1 | [title] | [company] | [loc] | [salary] | X/5 | X/5 | [name or —] | [email or —] | [phone or —] | [link] |

<details><summary>Detailed Listings (click to expand)</summary>

[Full detailed entries for each Glassdoor job with complete requirements, notes, etc.]

</details>

### Remote Jobs (RemoteOK & WWR)

| # | Title | Company | Location | Salary | Source | Match | Contact Name | Email | Phone | Apply Link |
|---|-------|---------|----------|--------|--------|-------|-------------|-------|-------|------------|
| 1 | [title] | [company] | [loc] | [salary] | RemoteOK/WWR | X/5 | [name or —] | [email or —] | [phone or —] | [link] |

<details><summary>Detailed Listings (click to expand)</summary>

[Full detailed entries for each remote job with complete requirements, tags, notes, etc.]

</details>

### Naukri Jobs

| # | Title | Company | Location | Salary (LPA) | Exp Required | Match | Contact Name | Email | Phone | Apply Link |
|---|-------|---------|----------|-------------|-------------|-------|-------------|-------|-------|------------|
| 1 | [title] | [company] | [loc] | [salary] | X-Y yrs | X/5 | [name or —] | [email or —] | [phone or —] | [link] |

<details><summary>Detailed Listings (click to expand)</summary>

[Full detailed entries for each Naukri job with complete requirements, skills, notes, etc.]

</details>

---

## Notes & Limitations

- [Any sites that were inaccessible]
- [Any search limitations encountered]
- [Note which sites typically provide more contact info (Naukri > Indeed > others)]
- [Suggestions for refining the search]
```

## File Naming

Save the report to: `reports/job-search-YYYY-MM-DD-HHMMSS.md`

Use the current date and time for the filename.

## Guidelines

- Sort jobs within each source section by match score (highest first)
- Include ALL jobs found — don't filter out low-match results, but clearly rank them
- If a source returned no results, include a section noting "No matching jobs found on [source]"
- Add a "Notes" section documenting any access issues or limitations
- Use consistent formatting across all sections
- Include clickable apply links where available
- Calculate and show statistics accurately
- **Contact Info in source tables**: Every source section (LinkedIn, Indeed, Glassdoor, RemoteOK/WWR, Naukri) MUST have a summary table with columns for Contact Name, Email, and Phone. Use `—` (em dash) when a field is not available — never leave it blank
- **Contact Info in detailed listings**: Each expanded job entry also includes the full Contact Info block with name, email, phone, and recruiter profile
- **Contact Directory table**: Build the master quick-reference contact table from all jobs across ALL sources that have at least one contact detail (name, email, or phone). This lets the user quickly see which jobs they can reach out to directly
- Count how many jobs have contact info and include that stat in the Summary section
- **Two-layer format**: Each source section has (1) a quick-scan TABLE with email/phone columns visible at a glance, and (2) expandable detailed listings inside `<details>` tags for full job descriptions and requirements
