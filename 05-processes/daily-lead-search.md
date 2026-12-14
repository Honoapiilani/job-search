# Daily lead search (automated)

A scheduled AI task runs every morning at 6:00 AM Hawaii time. It searches for roles, filters and scores them against my rules, and adds the good ones to my Leads Inbox in Notion. This is a summary of how it works; the full prompt lives in my private Notion setup page.

## Goal
Every day, find founders, CEOs, and leaders posting that they need help like this. Get notified, with direction on how to proceed: cover letter angle, projects to include, and possible intros.

## Before searching
The task reads my resume, my job search page, my cover letters, and the existing Leads Inbox so it doesn't add duplicates.

## Step 1: Search
Searches limited to the past week, across:
- LinkedIn posts from founders ("hiring an executive assistant," "my first EA," "looking for a right-hand," "hiring a chief of staff," "founder's associate")
- Y Combinator company job pages, Hacker News jobs and the monthly "Who is hiring?" thread
- Applicant tracking boards (Ashby, Lever, Greenhouse), Wellfound, startup.jobs, Built In, Groundfloor
- Reddit hiring posts (marked [Hiring] only)

**Company sweep:** it also lists every company that posted any role in the last 3 days on We Work Remotely's trending page and Remote.io, then checks each company's own careers page for matching roles. Many companies post only on their own site.

## Step 2: Skip
- Already in the Leads Inbox or application tracker
- LinkedIn posts by recruiters, agencies, staffing firms, or aggregators
- On-site, hybrid, or excludes Hawaii
- Products that replace human connection
- More than 60 days old
- Asks for applicants from certain colleges

## Step 3: Flag, don't skip
- **Scam warning:** vague "DM me" posts with no company, pay, or location, or posters making many unrelated hiring calls
- **Hours tough:** requires Eastern hours
- **Confirm Hawaii is eligible:** when a "remote" listing doesn't say which states

## Step 4: Score 1-10
Higher for: written by the founder or leader; remote with Pacific overlap; a role that can grow; work heavy on writing, judgment, and being a thinking partner. Lower for roles defined mainly by travel booking, calendar, and invoices. Only leads scoring 6 or higher are added.

## Step 5: Add to Leads Inbox
Each lead gets: role, leader, company, source, link, date found, fit score, Hawaii check, mission check, scam warning, why it fits, a cover letter angle, 2-3 proof points (only facts from my documents), possible intros from my network, and the exact next step.

## Step 6: Summarize
How many results it reviewed, how many companies it checked, how many leads it added (with names and scores), and anything it wasn't sure about.

## What I'd change next
- Review after the first weeks: are the leads real and well scored?
- Point the task at this repository's `CLAUDE.md` and goals file instead of repeating the rules inside the prompt, so there's one source of truth.
