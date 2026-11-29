---
name: resume-tailor
description: Tailor the candidate's master resume to one job description, producing an ATS-friendly DOCX and PDF that reorders and rewords only approved, true content, with a keyword match report before and after. Use for "tailor my resume for this JD", "make a resume for this role" or after jd-fit-checker gives a Strong or Good fit.
---

# Resume tailor

Input:
- One job description or hiring post: text, a link, a screenshot or a file.
- The candidate's **master resume**: the file named in `candidate-profile.md`. Ask for it if it's missing.
- `candidate-profile.md`, shared with job-hunt-autopilot, company-referral-finder and jd-fit-checker.

Output:
- A tailored resume as **DOCX and PDF**.
- A short **match report**.

Nothing is sent or uploaded anywhere.

## Hard rules: truth first

- Use only facts that are in the master resume or the profile. Never invent:
  - skills, tools or domains
  - employers, titles or dates
  - numbers, team sizes or results
  - certifications or degrees
- You may **reorder, regroup, shorten, and reword for the JD's vocabulary**, as long as the meaning stays true. For example, "managed client escalations" can become "stakeholder and escalation management" if that's what it was.
- Do not upgrade the scale of anything. "Contributed to" stays "contributed to". Years, team sizes and percentages stay exactly as in the master.
- If the JD asks for something the candidate may have but the master doesn't show, **ask**: "The JD wants X. Have you done it? If so, give one line with a number." Add it only after a yes, and suggest saving it to the profile's approved lines.
- Never hide or blur dates to cover a gap, and never add explanations of gaps.
- Keep contact details exactly as in the master. Don't add a photo, date of birth, marital status or religion unless the candidate asks.

## Step 1. Read the JD

Pull out:
- the title and level
- must-have and nice-to-have skills
- domain words
- tools
- the top 15–20 **keywords and phrases** exactly as the JD writes them
- what the role is measured on (metrics, outcomes)

If jd-fit-checker already ran on this JD, reuse its requirement table and its blockers.

If the fit is Weak or has a blocker, say so in one line and ask whether to continue. Tailoring can't fix a hard blocker.

## Step 2. Map the master to the JD

For each JD keyword or requirement, find the master resume line that honestly supports it. Mark each one:
- **Covered:** already in the master using the JD's wording.
- **Rewordable:** true and in the master, but in different words.
- **Missing:** not in the master. Ask, or leave it out.

## Step 3. Tailor

Keep the master's structure unless the candidate says otherwise. If they have no set structure, use:
- contact header
- headline
- summary
- core skills
- experience
- earlier experience
- achievements
- education
- certifications

Then:
- **Headline:** match the JD title where it's honest. Example: "Senior Product Manager | B2B SaaS, APIs & Integrations". Never claim a title the candidate didn't hold as a job title. A headline describes a target, but the experience section keeps the real titles.
- **Summary:** three or four lines that lead with the candidate's strongest true matches to the JD's must-haves, using the JD's vocabulary.
- **Core skills:** reorder so the JD's must-have skills that the candidate truly has come first. Drop skills that are irrelevant to this JD if space is tight.
- **Experience bullets:**
  - Reorder within each role so the most relevant come first.
  - Reword "Rewordable" items into the JD's terms.
  - Lead with outcomes and numbers.
  - Keep 4–6 bullets for recent roles and 1–3 for older roles.
- **Achievements and certifications:** put the most relevant first. Include in-progress certifications as "(ongoing, completes Month YYYY)".
- **Length:** one page for under about 10 years of experience. Two pages is fine for senior candidates. Never go past two.

## Step 4. ATS formatting

- Single column. No tables, text boxes, columns, icons, images, headers or footers. Put contact details in the body.
- Standard section names: Summary, Skills, Experience, Education, Certifications.
- A common font, Calibri or Arial at 10–11 pt. Simple bullets. Dates written out, for example "July 2022 – Present".
- Build the DOCX with the docx skill, then convert it to PDF. Open the result once and check:
  - nothing overflows
  - the page count is right
  - no placeholder text is left
  - the text is selectable in the PDF

File names:
- `<Name>_Resume_<Company>_<Role>.docx`
- `<Name>_Resume_<Company>_<Role>.pdf`

Use underscores and no spaces.

## Step 5. Match report

Keep it short:
- **Keyword match:** before, then after. For example: "9/18 → 15/18 JD keywords".
- **Added from the master:** which true points were brought forward or reworded.
- **Still missing:** JD keywords you couldn't include honestly, with a note on each, such as "ask about X" or "real gap".
- **Questions:** any "have you done X?" asks from Step 1 or Step 2.

## Step 6. Deliver

- Send the DOCX and PDF.
- If a Gmail draft exists for this job, from jd-fit-checker or job-hunt-autopilot, offer to make a new draft with the tailored resume attached. Never edit or send the existing draft.
- If the job-hunt-autopilot tracker exists, note the tailored file name in that job's row.
- If the candidate confirmed new facts in Step 2, offer to add them to `candidate-profile.md` as approved lines, so future runs can use them.

## Several jobs

When asked to tailor for several JDs:
- Do each one in turn.
- Reuse the Step 2 mapping where the roles are similar.
- Give one combined report table: **Company | Role | Match before → after | Files | Open questions**.
