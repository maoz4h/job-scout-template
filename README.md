> **Moved to brief-tools (2026-12-01).** job-scout is now a Claude Code plugin in [brief-tools](https://github.com/maoz4h/brief-tools/tree/main/plugins/job-scout), with the same sources and rules. This template is archived and gets no more updates.
>
> To switch, in Claude Code run `/plugin marketplace add maoz4h/brief-tools`, then `/plugin install job-scout@brief-tools`, then `/job-scout:setup`. Setup adopts the repo you already made from this template as your data repo (your profile, targets, seen and leads stay as they are) and points your daily routine at the plugin, so you get every future update.

# job-scout template

A daily job scout for senior tech roles in Israel, built with [Claude Code](https://claude.com/claude-code). Every morning a scheduled Claude routine reads public job sources, scores new roles against your profile, keeps a shortlist, and sends the good ones to your phone on Telegram.

It only reads. It never applies, signs in, signs up, or sends anything on your behalf.

## What it reads
- 14 VC job boards on Getro (Israel filter), Team8, Drushim, AllJobs, startupjobs.co.il, Secret Tel Aviv, Hacker News "Who is hiring" (Israel posts), and Goozali's public job table (last 14 days), through `collect.py` (Python standard library only, no logins).
- Your own target list (`targets.md`, see `targets.example.md`): early-stage companies you picked, checked every morning through their Greenhouse, Lever, Ashby or Comeet boards' public JSON, or their careers page. Roles from the last 72 hours come first.
- Greenhouse, Lever and Comeet searched through web search for your target titles in Israel.
- LinkedIn job pages, found through web search, plus your LinkedIn job-alert emails in Gmail (read only). When LinkedIn blocks a page for a top role, it looks for the same job on the company's own careers page or board, or lists it for you to check by hand.
- Remote leadership roles (We Work Remotely, Remote Rocketship), if remote is fine for you: strong matches only.
- A funding radar: Israeli startups that just raised and have no technical leader named, as outreach ideas.
- An acquisitions radar: recently acquired Israeli companies, which often open senior R&D roles.
- Each strong lead comes with a "Cover" line (how to answer its biggest gap honestly) and a "Write to" line (who to message).
- Your own applications: it spots application confirmations in Gmail and marks those jobs as applied.
- GotFriends executive listings (they block cloud servers, so a small job on your own computer fetches them, with each job's description, and the scout scores from that text).

## Set it up
1. Install [Claude Code](https://claude.com/claude-code).
2. Open Claude Code in an empty folder and paste the whole of [PROMPT.md](PROMPT.md).
3. Answer its questions. It interviews you, writes your `profile.md` (see `profile.example.md`), creates a private repo, wires up Telegram, and schedules the daily run. About an hour, most of it the interview.

Edit `TERMS` and `SENIOR` in `collect.py` if your target roles aren't CTO / VP / Head of R&D level.

## Privacy
Your profile, leads and seen list live in your own private repo. Secrets (the Telegram bot token) go only into GitHub secrets from your own terminal, never into files or chat.

## License
MIT

## Getting updates
Each update is published as a GitHub release with its changelog. On this repo's page click **Watch**, then **Custom**, tick **Releases**, and Apply: GitHub emails you each one. Then tell your Claude: "apply the latest job-scout-template release to my job-scout" (it reads `CHANGELOG.md` and the release diff, and leaves your profile and lists alone).
