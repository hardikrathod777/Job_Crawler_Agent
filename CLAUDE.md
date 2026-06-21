# Job Crawler Agent System

A multi-agent system that crawls job posting websites based on user requirements and generates a comprehensive markdown report.

## Architecture

```
Orchestrator Agent
├── gather-requirements (skill) — collects user preferences
├── linkedin-crawler (sub-agent) — searches LinkedIn Jobs
├── indeed-crawler (sub-agent) — searches Indeed
├── glassdoor-crawler (sub-agent) — searches Glassdoor
├── remoteok-crawler (sub-agent) — searches RemoteOK & We Work Remotely
├── naukri-crawler (sub-agent) — searches Naukri.com
└── generate-report (skill) — compiles final MD report
```

## How to Use

1. Run the orchestrator: type `/job-search` or invoke the `job-crawler-orchestrator` agent
2. Provide your requirements when asked (or upfront in your first message)
3. The system crawls multiple job sites in parallel
4. A consolidated markdown report is generated in `reports/`

## Requirements Format

The system collects:
- **Job title / role** (e.g., "Senior Backend Engineer")
- **Tech stack** (e.g., "Python, Django, PostgreSQL, AWS")
- **Years of experience** (e.g., "3-5 years")
- **Location preference** (e.g., "Remote", "Bangalore", "US")
- **Job type** (e.g., "Full-time", "Contract", "Part-time")
- **Salary range** (optional)
- **Company size preference** (optional — startup, mid, enterprise)
- **Other preferences** (visa sponsorship, specific industries, etc.)

## Reports

Reports are saved to `reports/job-search-YYYY-MM-DD-HHMMSS.md` with:
- Search criteria summary
- Job listings grouped by source
- Each listing includes: title, company, location, salary (if available), key requirements, **contact info**, apply link
- **Contact Directory** — a quick-reference table of all jobs where HR/recruiter contact details were found
- Summary statistics (including count of jobs with contact info)

## Contact Info Extraction

Every crawler attempts to extract contact details from each job posting:
- **HR/Recruiter Name** — the hiring manager or recruiter listed on the post
- **Email** — hr@, careers@, recruiting@, or personal recruiter email
- **Phone Number** — phone, mobile, or WhatsApp number if listed
- **Recruiter Profile** — LinkedIn or Naukri profile link of the recruiter

These are compiled into a **Contact Directory** table in the report for quick reference.
Not all job postings include contact info — the report marks those as "Not provided".
