# Job Skill (Global Edition)

An AI powered job search assistant for every major job market, built as a Claude Skill.

It searches the right platforms for each country, builds a resume and cover letter
tailored to each posting in that country's own format, scores the fit, tracks the
application, and can run a nightly search with a morning report.

The rule the whole skill is built on: **tailoring never invents**. A tailored resume
reorders and rewords what you truly did. It never adds a skill, employer, or metric
you do not have, and it reports every real gap as a gap.

## Regions and platforms

- **Global**: LinkedIn, Indeed, Glassdoor, Wellfound, WeWorkRemotely, RemoteOK, and
  company career pages on Greenhouse, Lever, Workday and Ashby
- **United States**: Dice, Jobright
- **India**: Naukri, Instahyre, Cutshort, Hirist, Foundit, Shine, TimesJobs
- **Europe**: StepStone, Arbeitnow, Relocate.me
- **United Kingdom**: Reed, Indeed UK
- **Gulf**: Bayt, GulfTalent
- **Australia and New Zealand**: Seek
- **Canada**: Indeed CA, Wellfound

## Commands

- `/job-skill help` shows the usage guide
- `/job-skill search` searches the platforms for your target countries, scores every
  match, and builds a tailored resume and cover letter per match, in the local format
- `/job-skill automate` sets up a nightly search with a morning report
- `/job-skill status` checks application outcomes, reading Gmail only for mail from
  companies already in your tracker

Natural language works too: "Find me backend engineer jobs in Berlin and Bangalore,
posted this week", "Tailor my resume to this posting", "What is the status of my
applications?"

## What makes it different

- **Every country, its own rules**: resume format, salary format, and work
  authorization answers are handled per country, collected once and used verbatim.
- **Honest tailoring**: about 90 percent coverage of a posting is the target, reached
  only with real experience. The achieved estimate and the uncovered items are always
  reported, never hidden.
- **Gates before scores**: roles outside your experience frame, or requiring
  citizenship, a clearance, or work rights you do not hold, are dropped before
  scoring, not shown with a caveat.
- **Liveness checks**: a role counts as open only when the employer's own page shows
  a working Apply path.
- **Rejection diagnosis**: repeated rejections trigger a cause check (ATS filter,
  targeting, or interview stage) and a stated fix, never a silent change.
- **Human voice**: resumes and cover letters are written plainly, with a dedicated
  pass to remove machine sounding language.

## Install

Copy this folder into your Claude skills directory (for example `~/.claude/skills/job-skill/`),
or the equivalent user skills path for your Claude setup, and start a new session.

## Files

- `SKILL.md` the skill itself
- `templates/job_tracker.csv` a starter application tracker with the skill's columns
- `LICENSE` MIT

## Bonus skill included

`skills/interview-prep/SKILL.md` is a second, complete Claude Skill in this repo:
**Interview Prep**. It builds a preparation plan from a job description and your
resume, drills DSA by pattern, runs system design practice, shapes behavioral
answers from your real experience, and runs mock interviews with scored feedback.
Install it the same way, in its own folder.

## Privacy

Your data stays in your session and your own files. The optional Gmail check reads
only mail from companies in your tracker. The skill never submits applications,
creates accounts, or handles logins, CAPTCHAs, or one time codes. You review and
you submit.

## License

MIT. Copyright (c) 2026 Aryanmouli Cherupalli. Use and adapt freely.
