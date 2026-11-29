# Job Hunt Autopilot

This repo has two Claude skills. Install either one or both.

- **job-hunt-autopilot** (`skills/job-hunt-autopilot/`): the whole job search. It searches job sites, lists or applies, drafts outreach and keeps an Excel tracker. Company research and referrals are built in (`referrals.md`), as an optional setting.
- **company-referral-finder** (`skills/company-referral-finder/`): company research and referrals on their own. Use it if you only want "research <company>" or "find referrals at <company>".

**job-hunt-autopilot** runs your job search across LinkedIn and Indian and remote job portals. You can run all of it or only the parts you want.

- **Pick your sites:** all of them, only LinkedIn, Naukri and Hirist, or just LinkedIn hiring posts.
- **List only or apply:** build a scored shortlist in Excel without applying, or apply to the roles that fit.
- **Emails your way:** no emails, outreach drafts to recruiters found in hiring posts, or a portfolio draft for every application.
- **Referrals (optional):** a company brief and the top referral contacts, for each strong-fit role or for any company you name.
- **One tracker:** a master Excel with Summary, Posts & Outreach, Applied, To apply, Not Applied, Skipped, Referrals and All Jobs tabs.

On first use, the skill asks you a few short rounds of questions: target roles, cities, years of experience, pay, resume and the sites you use. It saves the answers as `candidate-profile.md`, and every later run uses that file.

## Example requests

| You say | What it runs |
|---|---|
| "start again" | All sites · apply · all emails |
| "just scrape LinkedIn" | LinkedIn · list only · no emails |
| "list jobs on Naukri and Hirist" | Naukri + Hirist · list only · no emails |
| "apply but don't write emails" | All sites · apply · no emails |
| "only check LinkedIn posts and mail" | LinkedIn posts · list only · outreach drafts |
| "apply to the shortlist" | The "To apply" rows · apply |
| "list jobs and find referrals" | All sites · list only · referrals for strong fits |
| "research Travelex" / "referrals at Cvent" | Company brief and referral list only |

## What it will never do

- Send an email or DM. Everything is a Gmail draft for you to review and send.
- Type passwords or OTPs, create accounts, or accept terms for you.
- Solve captchas or get around bot checks. You do those steps.
- Change your profile or account settings without asking.
- Answer a screening question with something your profile doesn't support. Those go to a "Needs you" list instead.

## Requirements

- Claude with skills enabled, a browser it can drive, and the Gmail connector if you want drafts.
- You stay signed in to your own job-site accounts in that browser.
- The Excel tracker uses Claude's xlsx skill.

## Install and use

- **[INSTALL.md](INSTALL.md):** set it up in the Claude app or Claude Code, and optionally pre-fill your profile.
- **[USAGE.md](USAGE.md):** example requests, default settings, what you get after each run, and the "Needs you" list.

Quick start: install the skill, then say *"list Product Manager jobs on LinkedIn, list only, no emails"*.

## A note on job-site terms

Some job sites restrict automated use in their terms of service. You are responsible for how you use this on your own accounts. Review applications before relying on them, and keep the volume reasonable.

## License

MIT. See [LICENSE](LICENSE).
