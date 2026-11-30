# Job Hunt Autopilot

Nine Claude skills for a smarter job search in India and remote roles. Install any one on its own, or all of them together.

## 1. Company research and referrals (start here)

**`skills/company-referral-finder/`**

Say *"research Travelex"* or *"find referrals at Cvent for the Senior PM role"*. You get:

- **A company brief**, with sources and dates:
  - what the company does, products and competitors
  - size and funding, leadership
  - news from the last 12 months
  - culture ratings and work mode
  - open roles and interview process
  - how you fit, and three sharp questions to ask
- **A ranked referral list:**
  - the hiring manager or recruiter first
  - then warm links: your connections, alumni, ex-colleagues
  - then product peers and people who post actively
  - each person with a one-line reason
- **Draft messages:** connection notes of 300 characters or less, referral requests and recruiter notes. Nothing is ever sent.

It only uses public, professional information. It never guesses emails or collects personal contact details.

## 2. JD fit checker

**`skills/jd-fit-checker/`**

Paste a job description or a hiring post (as text, a link or a screenshot) and ask *"should I apply to this?"*. You get:

- **A fit level and score out of 100:** Strong, Good, Stretch or Weak. Any hard blocker caps the score below 50.
- **A requirement-by-requirement match table:** Met, Partly met, Gap or Blocker.
- **A clear verdict:** Apply, Apply with caveats, or Skip. It comes with the top matches, watch-outs, red flags, what to lead with, and the best way to apply.
- **One question:** whether you'd like a draft (email, LinkedIn message, both, or none). It writes one only if you say yes, and nothing is sent.

Paste several posts at once to get them ranked in a table.

## 3. Resume tailor

**`skills/resume-tailor/`**

Give it a JD and your master resume, and say *"tailor my resume for this"*. You get:

- **An ATS-friendly DOCX and PDF:** single column, standard sections, named for the company and role.
- **Honest tailoring only:** it reorders and rewords what's already true in your master resume, using the JD's vocabulary. It never invents skills, numbers or titles. If the JD wants something your resume doesn't show, it asks you first.
- **A match report:** JD keywords matched before and after (for example 9/18 → 15/18), what was brought forward, and what's still missing.

Works well after jd-fit-checker gives a Strong or Good fit.

## 4. Reply tracker

**`skills/reply-tracker/`**

Say *"check my replies"*, or schedule it daily or weekly. It:

- **Reads Gmail** for interview invites, assessments, shortlists, info requests, rejections and closed roles. It matches each one to the right job in your tracker.
- **Updates statuses** (Interview, Assessment, Replied, Rejected, Closed) and builds a **funnel by source site and fit level**, so you can see which sites actually respond.
- **Drafts replies** to recruiters, and **one polite follow-up** for promising roles with no reply after about 7 days.
- **Flags scams:** fees, deposits, early requests for ID or bank details.
- Gives you a short **digest**: what needs you today, good news, closed roles, follow-ups ready.

It never sends, moves, labels or deletes any email.

## 5. Interview prep

**`skills/interview-prep/`**

Say *"prep me for my interview at Allstate"*. You get a prep pack covering:
- a company brief and interviewer notes
- what the role is really testing
- 12–20 likely questions for that round type
- six to eight true stories in STAR form, with your real numbers
- your 60-second pitch and questions to ask them
- the CTC answer and a logistics checklist

There's an optional one-question-at-a-time **mock interview** with feedback and scores, and thank-you note drafts afterwards.

## 6. LinkedIn optimizer

**`skills/linkedin-optimizer/`**

Share your profile PDF or URL and say *"optimise my LinkedIn"*. You get:
- section scores and the five biggest fixes
- three headline options
- a rewritten About section, experience bullets and skills order
- what to feature, and Open to Work settings
- a four-week visibility plan

If there isn't much to work with, it asks a few short questions first so the rewrites have real results and numbers. Everything is copy-paste text. It only edits your live profile if you ask, and only the sections you name.

## 7. Naukri optimizer

**`skills/naukri-optimizer/`**

Say *"optimise my Naukri"* while signed in to Naukri, or paste your profile. You get:
- section scores and the five biggest fixes
- three resume headline options
- key skills to keep, add and remove
- a rewritten profile summary, employment bullets, IT skills and projects
- the career preferences to set
- a freshness routine so you keep showing up in recruiter searches

If there isn't much to work with, it asks a few short questions first. Everything is copy-paste text. It only edits your live profile if you ask, and only the sections you name.

## 8. Offer and negotiation helper

**`skills/offer-negotiation/`**

Say *"compare these offers"* or *"help me negotiate"*. You get:
- side-by-side offers, with guaranteed and expected cash, equity scenarios and % hike
- a market benchmark with sources
- a negotiation plan
- negotiation, acceptance and decline email drafts

It never bluffs about competing offers, and it isn't financial or legal advice.

## 9. Job hunt autopilot (advanced)

**`skills/job-hunt-autopilot/`**

Searches LinkedIn, Naukri, Hirist, iimjobs, Wellfound, foundit, Talent500, Shine, Randstad, Indeed, remote boards and company career sites. You choose how much it does:

- **Sites:** all of them, or only the ones you name.
- **List only or apply:** build a scored shortlist in Excel, or apply to the roles that fit.
- **Emails:** none, outreach drafts to recruiters found in hiring posts, or a portfolio draft for every application.
- **Referrals:** off, or on, which uses company-referral-finder for each strong-fit role. Needs skill 1 installed.
- **Pairs with skills 2 and 3:** paste any job from the tracker into jd-fit-checker for a detailed fit check, then resume-tailor for a tailored resume.
- **One tracker:** a master Excel with Summary, Posts & Outreach, Applied, To apply, Not Applied, Skipped, Referrals and All Jobs tabs.

On first use it asks a few questions (target roles, cities, experience, pay, resume, sites) and saves them as `candidate-profile.md`.

| You say | What it runs |
|---|---|
| "research Travelex" / "referrals at Cvent" | Company brief and referral list (skill 1) |
| "should I apply to this?" + a JD or post | Fit level, score, verdict, then asks about a draft (skill 2) |
| "tailor my resume for this JD" | Tailored DOCX + PDF and a keyword match report (skill 3) |
| "check my replies" / "follow up on my applications" | Status updates, reply and follow-up drafts, funnel, digest (skill 4) |
| "prep me for my interview at X" | Prep pack, optional mock interview (skill 5) |
| "optimise my LinkedIn" | Scores, fixes, paste-ready rewrites (skill 6) |
| "compare these offers" / "help me negotiate" | Comparison sheet, benchmark, plan, email drafts (skill 7) |
| "just scrape LinkedIn" | LinkedIn · list only · no emails |
| "list jobs on Naukri and Hirist" | Naukri + Hirist · list only · no emails |
| "list jobs and find referrals" | All sites · list only · referrals for strong fits |
| "apply but don't write emails" | All sites · apply · no emails |
| "only check LinkedIn posts and mail" | LinkedIn posts · list only · outreach drafts |
| "apply to the shortlist" | The "To apply" rows · apply |
| "start again" | Everything |

## What these skills will never do

- Send an email, DM or connection request. You get drafts and send them yourself.
- Type passwords or OTPs, create accounts, or accept terms for you.
- Solve captchas or get around bot checks.
- Change your account settings without asking.
- Answer a screening question with something your profile doesn't support.

## Install and use

- **[INSTALL.md](INSTALL.md):** set up in the Claude app or Claude Code.
- **[USAGE.md](USAGE.md):** example requests, settings, outputs and the "Needs you" list.

Quick start: install jd-fit-checker, paste a job post and ask *"should I apply?"*. Or install company-referral-finder and say *"research <a company you're applying to>"*.

## A note on job-site terms

Some job sites restrict automated use in their terms of service. You are responsible for how you use the autopilot on your own accounts. Review what goes out under your name, and keep the volume reasonable.

## License

MIT. See [LICENSE](LICENSE).
