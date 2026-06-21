# Job Crawler Agent System

A multi-agent job search automation tool that crawls multiple job boards, aggregates matching listings, and generates a polished markdown report.

## Overview

The Job Crawler Agent System is designed to reduce the manual effort of job hunting by automating searches across top job platforms. It collects requirements from the user, runs parallel crawlers for multiple sources, and compiles the results into a single consolidated `reports/` markdown file.

It solves the problem of fragmented job search data by:
- eliminating repeated searches on different sites
- standardizing output into one report
- surfacing recruiter and contact details when available

This project is suitable for:
- job seekers who want a central search workflow
- recruiters and talent sourcers who need fast job board aggregation
- developers building automation or agent-driven workflows

## Features

- ✅ Orchestrated multi-agent search flow
- ✅ Crawling support for major job platforms
- ✅ Parallel site execution for faster results
- ✅ Consolidated markdown report generation
- ✅ Contact directory extraction for recruiter details
- ✅ Search criteria summary and output statistics
- ✅ Modular architecture with separate crawler agents

## Supported Sources

- LinkedIn Jobs
- Indeed
- Glassdoor
- RemoteOK
- We Work Remotely
- Naukri.com

## Tech Stack

- Agent-based orchestration
- Web crawling and scraping logic
- Markdown report generation
- VS Code workspace integration
- Modular sub-agent architecture

## Installation

### Prerequisites

- Visual Studio Code
- Agent runtime or extension configured for the workspace
- Internet access for job site crawling

### Setup

1. Open the project folder in VS Code.
2. Confirm that `CLAUDE.md` is present with agent architecture notes.
3. Confirm that the `reports/` folder exists.
4. Install any runtime dependencies required by your agent environment.

> Note: This repository is primarily documentation and architectural scaffolding. If there is a runtime implementation, install the corresponding packages or extensions separately.

## Usage

### Run a search

1. Start the orchestrator agent in the workspace.
2. Trigger the job search using the `/job-search` command or `job-crawler-orchestrator` agent.
3. Provide search inputs such as:
   - job title or role
   - desired tech stack
   - years of experience
   - preferred location
   - job type (full-time, contract, remote, etc.)
4. Wait for the search to complete.
5. Open the generated report in `reports/`.

### Example report output

- `reports/job-search-2026-06-02-120000.md`

The report includes:
- search criteria summary
- grouped listings by source
- job title, company, location, salary, and key requirements
- recruiter contact directory
- summary statistics and counts

## Project Structure

- `CLAUDE.md` — architecture overview and component descriptions
- `reports/` — generated search reports

### Sample flow

- `Orchestrator Agent` collects user requirements
- `gather-requirements` skill prompts the user
- Sub-agents crawl individual sources
- `generate-report` skill compiles final markdown output

## Configuration

There are no explicit environment variables defined in this repository. If your agent runtime requires configuration, manage it in your local agent settings or runtime environment.

Possible configuration items to add:
- API keys or credentials for protected crawling
- proxy settings for web access
- runtime-specific agent configuration

## Development

To extend this project:

1. Add new crawler agents for additional job sources.
2. Improve report formatting or add CSV export.
3. Add automated tests for parsing and report generation.
4. Document agent commands and expected input flows.

## Contributing

Contributions are welcome.

Suggested workflow:

1. Fork the repository.
2. Create a new feature branch: `feature/your-feature`
3. Make your changes and test locally.
4. Open a pull request with a detailed summary.
5. Keep contributions focused on maintainability and documentation quality.

## License

This project does not currently include an explicit license file. Add a license such as MIT, Apache 2.0, or GPL if you want to clarify reuse terms.

## Contact / Author

For questions, improvement ideas, or collaboration, contact the project maintainer or workspace owner.

---

*Designed to make job search automation easier, faster, and more consistent.*
