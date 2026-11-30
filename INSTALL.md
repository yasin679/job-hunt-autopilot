# How to install

There are nine skill folders:

- `skills/jd-fit-checker/`: checks one job description or post, ranks the fit and asks whether to draft a mail. It works on its own.
- `skills/company-referral-finder/`: company research and referrals. It works on its own.
- `skills/reply-tracker/`: reads Gmail for replies, updates your tracker and drafts follow-ups. Needs the Gmail connector. Calendar is optional.
- `skills/interview-prep/`: a prep pack and mock interview for a confirmed interview.
- `skills/linkedin-optimizer/`: LinkedIn profile review and paste-ready rewrites.
- `skills/naukri-optimizer/`: Naukri profile review, paste-ready rewrites and a freshness routine.
- `skills/offer-negotiation/`: compares offers, benchmarks them and drafts negotiation emails.
- `skills/resume-tailor/`: tailors your master resume to one JD, as DOCX and PDF. It works on its own, and needs Claude's built-in docx skill (on by default).
- `skills/job-hunt-autopilot/`: the full job search. Its Referrals setting uses company-referral-finder, so install both if you want referrals inside job sweeps.

Install one or both the same way. In the Claude app, make one zip per folder. In Claude Code, copy both folders:

```bash
cp -r job-hunt-autopilot/skills/* ~/.claude/skills/
```

## Before you start

You need:

- **Claude with skills enabled.** Skills are available on Claude's paid plans. On Team or Enterprise plans, an admin may need to switch them on.
- **A browser Claude can drive.** This can be the built-in browser in the Claude desktop app, or Chrome with the Claude in Chrome extension. Claude uses it to search job sites and apply.
- **The Gmail connector** (optional). This is only needed if you want email drafts. Connect it from Claude's connectors settings.
- **Your own job-site accounts.** Sign in to them in that browser yourself. Claude never types passwords or creates accounts.

## Option 1: Claude app (web or desktop)

1. Download this repo:
   - Click **Code → Download ZIP** on GitHub, then unzip it, or
   - run `git clone https://github.com/yasin679/job-hunt-autopilot`.
2. Make a zip of each skill folder you want, so each zip contains `<folder>/SKILL.md`:
   - **Windows:** right-click `skills/job-hunt-autopilot` → *Send to* → *Compressed (zipped) folder*.
   - **Mac:** right-click `skills/job-hunt-autopilot` → *Compress*.
3. In Claude, open **Settings** and find the **Skills** section. It is usually under *Capabilities*, though the wording can change between versions.
4. Choose **Upload skill** and select the zip.
5. Make sure **job-hunt-autopilot** shows in your skills list and is switched on.

## Option 2: Claude Code

Copy the folder into your personal skills directory:

```bash
git clone https://github.com/yasin679/job-hunt-autopilot
mkdir -p ~/.claude/skills
cp -r job-hunt-autopilot/skills/job-hunt-autopilot ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/yasin679/job-hunt-autopilot
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse job-hunt-autopilot\skills\job-hunt-autopilot "$HOME\.claude\skills\"
```

To use it in one project only, copy the folder into that project's `.claude/skills/` directory instead.

## Optional: skip the first-run interview

On first use, the skill asks you questions to build your profile. To skip that, fill in the profile yourself:

1. Copy `examples/candidate-profile.example.md` to `candidate-profile.md`.
2. Replace every value with your own. Write `ask` for anything you'd rather Claude check with you each time.
3. Put the file where Claude can read it: your working folder, or the docs of the Claude Project you use for your job search.

Keep `candidate-profile.md` private. It holds your salary and contact details, and this repo's `.gitignore` keeps it out of git.

## Check it works

Start a new chat and type:

> list Product Manager jobs on LinkedIn, list only, no emails

Claude should load the skill, confirm the settings in one line (for example "Running: LinkedIn · list only · no emails"), and either ask the profile questions or start searching.

## Updating

Download the repo again and repeat the same steps. In the Claude app, delete the old skill first and then upload the new zip. Your `candidate-profile.md` is a separate file, so updating the skill doesn't touch it.
