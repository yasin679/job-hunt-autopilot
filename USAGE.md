# How to use

Type what you want in plain words. The skill works out four settings from what you say:

| Setting | Choices |
|---|---|
| **Sites** | all, or the ones you name (LinkedIn, Naukri, Hirist, iimjobs, Wellfound, foundit, Talent500, Shine, Randstad, Indeed, remote boards, company career sites) |
| **Action** | **List only** (no applications) or **Apply** |
| **Emails** | **None**, **Outreach only** (to recruiters found in hiring posts), or **Full** (outreach plus a portfolio email for every application) |
| **Referrals** | **Off** (default) or **On** (a company brief and the top three referral contacts for each strong-fit role) |

At the start of every run it states the settings in one line, for example:

> Running: LinkedIn + Naukri · list only · no emails

If that isn't what you meant, say so and it will adjust.

## First run

1. Ask for anything, such as "list Product Manager jobs on LinkedIn".
2. If there's no `candidate-profile.md` yet, Claude asks two or three short rounds of questions.
   - **List only** needs just your target roles, cities, sites and resume headline.
   - **Apply** also needs pay, notice period, years of experience and work-authorisation answers.
3. Claude shows your profile back to you. Reply "yes" (or correct it) and the run starts.

## Example requests

### Just find jobs (no applying, no emails)
- "just scrape LinkedIn"
- "list Senior PM jobs on Naukri and Hirist"
- "find remote TPM roles, list only"

You get an Excel tracker. Every role has a fit rating (Strong, Possible or Skip) with a reason. Good fits are marked **To apply** with their direct links.

### Apply to a shortlist you've reviewed
- "apply to the shortlist"
- "apply to the To-apply roles on Hirist only"

### Apply, but don't write emails
- "apply to relevant jobs on LinkedIn and Naukri, no emails"
- "apply but don't write emails"

### Only hiring posts and recruiter outreach
- "only check LinkedIn posts and mail"

Claude finds recent hiring posts and drafts an email to any address it finds in them. For posts without an email, it writes DM text into the tracker.

### Everything
- "start again" or "full run"

All your sites, applications where they fit, recruiter outreach drafts, and a portfolio email draft for every application.

## Setting your defaults

Add a section like this to `candidate-profile.md` so you don't have to repeat yourself:

```
## Default run settings
- Sites: LinkedIn, Naukri, Hirist
- Action: list only
- Emails: none
```

Anything you say in a request overrides the defaults for that run.

## What you get after each run

- **The Excel tracker**, with these tabs:
  - Summary
  - Posts & Outreach
  - Applied
  - To apply
  - Not Applied (with links to company-site applications)
  - Skipped (with reasons)
  - All Jobs
- **Gmail drafts**, if emails are on. These are never sent. Review each one, put in the recruiter's address if the draft is addressed to you, and send it yourself.
- **A short report:** counts per site, any screening answers worth knowing, and a **Needs you** list.

## The "Needs you" list

These are things Claude stops and hands back to you:

- **Captchas** such as reCAPTCHA (Randstad and others): Claude fills the form, then you tick the box and submit.
- **Screening questions your profile can't answer truthfully.** Add the answer to your profile and Claude can finish the form next time.
- **Sites behind bot checks** (Himalayas, HiringCafe): you open them yourself.
- **Roles that only take applications on the company's own site.** These are listed with links.
- **Account settings, such as location preferences, that block applications.** Claude asks before changing them.

## Tips

- Keep **one** resume in your profile and update it there. Claude only uses the wording listed under *Approved lines*.
- When Claude gets a fact wrong, just correct it ("I have 6 years of PM, not 5"). It updates your profile right away.
- Start with **list only** for a week to check the fit ratings before you let it apply.
- Some job sites restrict automated use in their terms. Keep the volume reasonable and review what goes out under your name.

## Company profiles and referrals

This is the **company-referral-finder** skill. Use it on its own, or switch on job-hunt-autopilot's Referrals setting to run it for each strong-fit role.

Example requests:
- "research Razorpay for me": the full company brief.
- "find referrals at Cvent for the Senior PM role": a ranked list of contacts plus draft messages.
- "referrals for all my To-apply roles": three people per company, in one report.
- "list jobs and find referrals": a normal list-only sweep, plus referrals for each strong fit.

You get:
- **A company brief:** snapshot, products, size and funding, leadership, dated news, culture ratings, open roles and interview process, your fit, questions to ask, and sources.
- **A referral list**, ranked by tier: the hiring manager or recruiter first, then warm links (connections, alumni, ex-colleagues), then same-function peers and people who post actively. Each person has a one-line reason.
- **Drafts:** connection notes of 300 characters or less, referral requests and recruiter notes. Nothing is sent.

It only uses public, professional information. It never guesses emails or collects personal contact details. For LinkedIn people search, sign in to LinkedIn in the browser yourself.

## Checking one job (jd-fit-checker)

Paste the job description or hiring post (text, link or screenshot), then ask:
- "should I apply to this?"
- "check this JD"
- "rank these 5 posts", with several pasted together

You get:
- **Fit level and score:** Strong (80+), Good (65–79), Stretch (50–64) or Weak (below 50). A hard blocker, such as a mandatory domain, certification or location you don't have, caps the score below 50.
- **Match table:** each requirement marked Met, Partly met, Gap or Blocker, with your evidence.
- **Verdict:** Apply, Apply with caveats, or Skip, with the top reasons, watch-outs, red flags, what to lead with, and the best way to apply.
- **Draft question:** email, LinkedIn message, both, or none. Drafts use only your approved resume lines. Email drafts go to Gmail with your resume attached. Nothing is sent.

With several posts, you get a ranked table, and one question about which ones to draft for.

## Tailoring your resume (resume-tailor)

Give it a JD (text, link or screenshot) and your master resume, which it reads from `candidate-profile.md` or asks for, then say:
- "tailor my resume for this JD"
- "make a resume for the Allstate API PM role"
- "tailor for these 3 roles"

You get:
- **DOCX and PDF** named like `Jane_Doe_Resume_Allstate_Digital_PM.pdf`: single column, ATS-safe, one or two pages.
- **A match report:** keyword match before and after, what was brought forward, what's still missing, and any questions.

How it stays honest:
- It only reorders and rewords facts already in your master resume or profile.
- If the JD wants something your resume doesn't show, it asks "have you done X?". It adds the point only after you say yes, and offers to save it to your profile.
- Titles, dates, team sizes and numbers are never changed or inflated.
- A hard blocker from jd-fit-checker (for example a mandatory domain you don't have) is flagged first, because tailoring can't fix it.

## Tracking replies and following up (reply-tracker)

Say:
- "check my replies"
- "any responses this week?"
- "follow up on my applications"

Or ask Claude to run it every morning or every Monday as a scheduled task.

It reads your Gmail since the last check (the first run looks back 30 days) and:
- **Classifies each reply:** Interview, Assessment, Positive, Info request, Acknowledged, Viewed, Rejected, Closed, or Suspicious.
- **Updates your tracker:** statuses never move backwards, and every event is logged with its date. It also adds a **Funnel** view by site and fit level.
- **Drafts replies** to recruiters, using only your profile facts.
- **Drafts one follow-up per role** for Strong or Good fits with no reply after about 7 days, if a real contact address exists. At most about 10 per run.
- **Gives you a digest:** what needs you today, good news, closed roles, follow-ups drafted, your reply rate by site, and anything it couldn't match.

It never sends, moves, labels or deletes mail, never clicks links in emails, and never accepts or declines interviews for you. It adds interview times to Calendar only if you say yes.

## Interview prep (interview-prep)

Say "prep me for my interview at <company>" and add the round type, date and interviewer names if you have them. When reply-tracker finds an interview invite, it can hand over to this skill.

You get a prep pack (DOCX or PDF) with:
- a company and interviewer brief
- what the round will test
- 12–20 likely questions with answer outlines
- six to eight STAR stories built only from your real experience
- your pitches and questions to ask
- the CTC answer and a logistics checklist

Ask for a **mock round** to practise one question at a time, with feedback and scores. After the interview, share how it went to get thank-you drafts and a tracker update.

## LinkedIn profile (linkedin-optimizer)

Share your profile as a PDF ("Save to PDF" on your profile), as pasted text, or by URL while you're signed in. You get:
- section scores and the five biggest fixes
- three headline options and a rewritten About section
- experience bullets, skills order and Featured ideas
- Open to Work settings
- a four-week visibility plan

If your profile or resume is thin, it first asks 6–8 short questions (what you're proudest of, rough numbers, scope, tools) and uses marked placeholders for anything you can't answer, never made-up claims. Paste the text in yourself, or ask it to apply named sections live.

## Naukri profile (naukri-optimizer)

Sign in to Naukri in the browser (or paste your profile text) and say "optimise my Naukri" or "why am I not getting Naukri calls". You get:
- section scores and the five biggest fixes
- three resume headline options and a rewritten profile summary
- key skills to keep, add and remove, with reasons
- employment bullets, an IT skills table and projects
- the career preferences to set (roles, cities, job type, expected CTC from your profile)
- a freshness routine: small real updates every few days, resume re-upload when it changes, weekly check of search appearances

If your profile is thin, it asks a few short questions first, the same way linkedin-optimizer does. It never changes CTC, notice period, visibility or contact details on its own, and never buys paid boosts. If you want it to apply changes live, name the sections and it changes only those.

## Offers and negotiation (offer-negotiation)

Share offer letters or details, then say "compare these offers" or "help me negotiate". You get:
- a comparison sheet with guaranteed and expected cash, equity scenarios and % change from your current CTC
- a market benchmark with sources
- a negotiation plan with target and walk-away figures
- negotiation, acceptance, decline and resignation drafts

It never invents competing offers. It's information and drafting, not financial or legal advice.
