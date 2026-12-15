# Daily lead search (automated)

A scheduled AI task runs every morning at 6:00 AM Hawaii time. It searches for roles, filters and scores them against my rules, and adds the good ones to my Leads Inbox in Notion. This is a summary of how it works; the full prompt lives in my private Notion setup page.

*Updated Dec 14, 2026 for the new goal. The searches below target lead roles in content marketing and executive communications. The live prompt in Notion still needs the same update.*

## Goal
Every day, find companies and leaders hiring someone to lead content marketing, executive communications, or narrative work. Get notified, with direction on how to proceed: cover letter angle, projects to include, and possible intros.

## Before searching
The task reads my resume, my job search page, my cover letters, and the existing Leads Inbox so it doesn't add duplicates.

## Step 1: Search
Searches limited to the past week, across:
- LinkedIn posts from leaders ("hiring a head of content," "director of content," "content marketing lead," "editorial director," "executive communications," "narrative")
- Y Combinator company job pages, Hacker News jobs and the monthly "Who is hiring?" thread
- Applicant tracking boards (Ashby, Lever, Greenhouse), Wellfound, startup.jobs, Built In, Groundfloor
- Reddit hiring posts (marked [Hiring] only)

**Company sweep:** it also lists every company that posted any role in the last 3 days on We Work Remotely's trending page and Remote.io, then checks each company's own careers page for matching roles. Many companies post only on their own site.

## Step 2: Skip
- Already in the Leads Inbox or application tracker
- LinkedIn posts by recruiters, agencies, staffing firms, or aggregators
- On-site, hybrid, or excludes Hawaii
- Products that replace human connection
- Individual writer or editor roles, even senior ones (lead roles only)
- Content machines: programs where AI does most of the drafting and editing for search engines and AI tools rather than people
- More than 60 days old
- Asks for applicants from certain colleges

## Step 3: Flag, don't skip
- **Scam warning:** vague "DM me" posts with no company, pay, or location, or posters making many unrelated hiring calls
- **Hours tough:** requires a full Eastern business day (partial overlap is fine)
- **Confirm Hawaii is eligible:** when a "remote" listing doesn't say which states

## Step 4: Score 1-10
Higher for: posted by the leader the role reports to; a company with a point of view and content meant for people; a role that owns strategy and editorial judgment; executive communications or narrative work. Lower for roles that are mainly about volume, SEO output, or managing AI-generated content. Only leads scoring 6 or higher are added.

## Step 5: Add to Leads Inbox
Each lead gets: role, leader, company, source, link, date found, fit score, Hawaii check, mission check, scam warning, why it fits, a cover letter angle, 2-3 proof points (only facts from my documents), possible intros from my network, and the exact next step.

## Step 6: Summarize
How many results it reviewed, how many companies it checked, how many leads it added (with names and scores), and anything it wasn't sure about.

## What I'd change next
- Review after the first weeks: are the leads real and well scored?
- Point the task at this repository's `CLAUDE.md` and goals file instead of repeating the rules inside the prompt, so there's one source of truth.
