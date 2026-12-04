# Job Skill US

An AI powered job search assistant for the United States, built as a Claude Skill.

Searches LinkedIn, Indeed, Dice, Wellfound, Glassdoor, Jobright and WeWorkRemotely, plus
direct company career pages on Greenhouse, Lever, Workday and Ashby. For every match it
builds a resume and a cover letter tailored to that exact posting, scores the fit, tracks
the application, and can run a nightly search with a morning report.

The rule the whole skill is built on: **tailoring never invents**. A tailored resume
reorders and rewords what you truly did. It never adds a skill, employer, or metric you
do not have, and it reports every real gap as a gap.

## Commands

- `/job-skill-us help` shows the usage guide
- `/job-skill-us search` searches all platforms, scores every match, and builds a
  tailored resume and cover letter per match
- `/job-skill-us automate` sets up a nightly search with a morning report
- `/job-skill-us status` checks application outcomes, reading Gmail only for mail from
  companies already in your tracker

Natural language works too: "Find me backend engineer jobs, remote, posted this week",
"Tailor my resume to this posting", "What is the status of my applications?"

## What makes it different

- **Honest tailoring**: about 90 percent coverage of a posting is the target, reached
  only with real experience. The achieved estimate and the uncovered items are always
  reported, never hidden.
- **Gates before scores**: roles outside your experience frame, or requiring citizenship
  or a clearance you do not hold, are dropped before scoring, not shown with a caveat.
- **Liveness checks**: a role counts as open only when the employer's own page shows a
  working Apply path.
- **Standing answers**: your work authorization, sponsorship, salary, relocation and
  travel answers are collected once and used verbatim on every form.
- **Rejection diagnosis**: repeated rejections trigger a cause check (ATS filter,
  targeting, or interview stage) and a stated fix, never a silent change.
- **Human voice**: resumes and cover letters are written plainly, in your phrasing where
  it already works, with a dedicated pass to remove machine sounding language.

## Install

Copy this folder into your Claude skills directory (for example `~/.claude/skills/job-skill-us/`),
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

Your data stays in your session and your own files. The optional Gmail check reads only
mail from companies in your tracker. The skill never submits applications, creates
accounts, or handles logins, CAPTCHAs, or one time codes. You review and you submit.

## License

MIT. Copyright (c) 2026 Aryanmouli Cherupalli. Use and adapt freely.
