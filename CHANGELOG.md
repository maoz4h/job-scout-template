# Changelog

## 2026-12-01 (archived)
- Moved to brief-tools as the job-scout plugin. Run /plugin install job-scout@brief-tools, then /job-scout:setup: it adopts your existing repo. This template gets no more updates.

## 2026-12-01
- Goozali source: the public Airtable job table behind goozali.com, jobs from the last 14 days, read by `collect.py`; contact details in its rows are never kept. Offline test in `tests/test_goozali.py`.

## 2026-11-30
- Gap note on every 7+ lead: a "Cover" line that answers the biggest gap with real evidence from your profile, and a "Write to" line naming who to message.
- Remote leadership roles from We Work Remotely and Remote Rocketship, open to your time zones, reported only at 8+ and below local leads.
- Blocked LinkedIn pages for top roles are never skipped by title: the scout finds the role on the company's careers page or board, or lists it to check by hand.

## 2026-11-29
- Founder searches: "Founding CTO", "Technical Co-Founder" and Hebrew founder titles in the LinkedIn queries and title filter, and a weekly search of founders' LinkedIn posts looking for a technical co-founder (outreach leads only).
- Target list: `targets.md` (format in `targets.example.md`) of companies you pick, checked every morning through Greenhouse, Lever, Ashby and Comeet public job data or the careers page, plus web searches of Greenhouse, Lever and Comeet for your target titles; roles from the last 72 hours first; offline tests in `tests/`.
- Notifications only for runs with a 7+ lead; quiet runs send nothing.

## 2026-11-28
- Schedule: run daily about an hour before you read your morning summary, so leads are ready when you look.

## 2026-11-26
- Scoring: a requirement counts only with production evidence; hidden salary or seniority scores low ("not stated"); every lead shows its score split (skills, seniority, domain, practical).
- GotFriends: the home computer also fetches each job's description, so jobs are scored from their text instead of the title alone.

## 2026-11-25
- LinkedIn through web search, plus "Top job picks" emails.
- Funding radar and acquisitions radar.
- Marks jobs you applied to, from Gmail confirmations.
- GotFriends from your own computer (`scripts/home-gotfriends.sh`), with the cloud run falling back to that copy.
- Runs every day by default.
