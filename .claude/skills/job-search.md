---
name: job-search
description: Main entry point for the job search system. Collects requirements, dispatches crawlers, and generates a report.
user_invocable: true
---

# Job Search Skill

This is the main entry point for the job crawler system. When invoked, follow this workflow:

## Step 1: Collect Requirements

Check if the user provided search criteria in their message. Extract whatever is available:
- Job title/role
- Tech stack
- Years of experience
- Location preference
- Job type

For any MISSING required fields, ask the user using AskUserQuestion. Group questions efficiently — ask up to 4 at a time.

## Step 2: Confirm Criteria

Present the collected criteria back to the user in a summary table and ask for confirmation before proceeding.

## Step 3: Launch Crawlers

Dispatch all 5 crawler agents **in parallel** using the Agent tool:

1. `linkedin-crawler` — for LinkedIn Jobs
2. `indeed-crawler` — for Indeed
3. `glassdoor-crawler` — for Glassdoor
4. `remoteok-crawler` — for RemoteOK & We Work Remotely
5. `naukri-crawler` — for Naukri.com

Each agent prompt must include the full search criteria so they can search independently.

## Step 4: Compile Report

After all agents return, compile results into a markdown report saved to `reports/job-search-YYYY-MM-DD-HHMMSS.md`.

## Step 5: Present Summary

Show the user:
- Total jobs found
- Top 5 recommended matches
- Path to the full report file
