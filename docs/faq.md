# FAQ and Troubleshooting

## Installing

**Where do I put the skill?**
Copy the folder into your Claude skills directory (for example
`~/.claude/skills/job-skill/`), or the equivalent user skills path for your Claude
setup, then start a new session. The skill loads from the SKILL.md file at the
folder root. The bonus skills under `skills/` each go in their own folder the
same way.

**The skill does not trigger.**
Use the command form first (`/job-skill help`). If it still does not load, check
that the file is named exactly SKILL.md, that the folder sits directly in the
skills directory (not nested one level deeper), and that you started a fresh
session after copying it.

**Can I use only one bonus skill?**
Yes. Every skill in this repo works on its own. Install any single folder.

## Using it

**Does it apply for me?**
No. It prepares everything (scored matches, tailored resume, cover letter, tracker)
and you review and submit. It never creates accounts, handles logins or CAPTCHAs,
or submits an application.

**Why did it report a gap instead of just adding the keyword?**
That is the honesty rule, and it is deliberate. A keyword for a skill you do not
have buys an interview you cannot pass. The skill reports the gap so you can
decide: apply anyway, learn it first, or skip the role.

**Why is a fit score only an estimate?**
Because it is one. The score weighs required skills, preferred skills, and
responsibilities coverage against the posting. Treat it as guidance, not a promise.

**The tracker will not open.**
The template is a plain CSV. Any spreadsheet app opens it. Save your working copy
as .xlsx if you want the formatting features; the skill reads either.

**Gmail status checks find nothing.**
The check searches only for sender domains of companies in your tracker. If a
company wrote from a different domain (a recruiter's agency domain, for example),
add that domain to the tracker notes and run the check again.

**A posting the skill found has already closed.**
Postings close between search and apply. The skill verifies the Apply path at
search time; if it closes later, mark the row Closed and move on. The nightly
search favors fresh postings for exactly this reason.

## Privacy

Your resume, profile, and tracker stay in your own session and files. Nothing in
this repo sends your data anywhere.
