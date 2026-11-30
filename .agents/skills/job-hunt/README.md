# job-hunt: set it up and run it

`job-hunt` is a skill for Claude. Say "run the job search" and Claude goes
through the whole loop:

1. Finds roles on company job boards, Hiring Cafe, Exa and your job-alert
   emails.
2. Checks each role is still live on the employer's own site.
3. Scores every role against your profile in one big table.
4. Fills the applications you pick in the browser. You click Submit.
5. Finds the hiring people with Apollo and drafts emails and LinkedIn notes
   for you.
6. Updates your application tracker.

It runs on [career-ops](https://github.com/career-ops-hq/career-ops), an
open-source job-search toolkit. So you set up career-ops once with your own
CV and targets, and then the skill does the runs.

The full procedure Claude follows is in [`SKILL.md`](SKILL.md).

---

## What you need

- **Claude.** A Pro or Max plan is enough.
  - The **Claude desktop app** (Mac or Windows) is the easiest option,
    because its built-in browser handles Hiring Cafe and form filling.
  - **Claude Code** in a terminal works too.
- **Node.js 22.13 or newer** ([nodejs.org](https://nodejs.org)) and **git**.
- **About 30 minutes** for first-time setup.

## Setup (once)

### 1. Get the code

```bash
git clone https://github.com/kushal-bhosale/career-ops.git
cd career-ops
npm install
```

This fork includes the India mode (`modes/in`: CTC in ₹ LPA, notice
periods, Naukri and iimjobs) and this skill. If you're outside India, the
upstream repo works too. Copy the `.agents/skills/job-hunt/` folder into it.

### 2. Let Claude set up your profile

Open the `career-ops` folder in Claude. In the desktop app, add it as a
folder. In a terminal, run `claude` inside it. Then say:

> "Set up career-ops for me."

Claude will ask for these, one at a time:

- **Your CV.** Paste it, or point to a file. It becomes `cv.md`.
- **The basics.** Name, email, city, and the roles you want (e.g. "Product
  Marketing Manager, Demand Gen Lead, Head of Marketing").
- **Pay.** Current and expected CTC, your floor, and your notice period.
- **Where you'll work.** Cities, remote or hybrid, and countries.
- **Deal-breakers.** E.g. no agency-side roles, no relocation.
- **What makes you different.** Your best wins, with real numbers.

It writes them to `config/profile.yml`, `modes/_profile.md` and
`portals.yml`. For India, ask: "use the India market mode". That sets
`language.modes_dir: modes/in`.

Check it worked:

```bash
node doctor.mjs
```

### 3. Add your resume versions

Put your resume PDFs in one folder, e.g. `cvs/`, which is never committed.
Then tell Claude:

> "My resume versions are cvs/generalist.pdf (default), cvs/pmm.pdf (product
> marketing roles), cvs/comms.pdf (communications roles). Add them to my
> profile."

When you apply, Claude asks which one to attach. It never edits them.

### 4. Connect the tools (claude.ai → Settings → Connectors)

| Connector | Needed? | Used for |
|---|---|---|
| **Exa** | Yes | Searching the web for roles, and finding LinkedIn-only roles on the company's own site |
| **Gmail** | Optional | Reading job-alert emails. Send Naukri, iimjobs and LinkedIn alerts to a label like `Job Leads` |
| **Apollo.io** | Optional | Finding HR, hiring managers and founders, with emails. Uses Apollo credits |

### 5. Give Claude a browser

- **Desktop app:** the built-in browser works out of the box. Allow
  `hiringcafe.com` and the job sites when Claude asks.
- **Terminal:** run `npx playwright install chromium` if `node doctor.mjs`
  asks for it.

## Using it

Say any of these:

- "Run the job search."
- "Apply to rows 1, 4 and 7. Use the PMM resume for 1, generalist for the
  rest."
- "Find contacts for Glomo and Experian."
- "I submitted 1 and 4, update the tracker."

What you get each run:

- **Section A:** roles live on the employer's site, scored out of 5, with
  one line on your fit and your gap.
- **Section B:** roles seen only on LinkedIn or job boards, marked
  unconfirmed.
- **Dropped:** closed roles, agency roles, and roles you've already applied
  to or skipped, each with its reason.
- **★** marks strong fits, and **NEW** marks roles since your last run.

## What it never does

- **Click Submit, Send or Apply.** You do that.
- **Edit your resume, or make up facts** for a form.
- **Send an email or LinkedIn message** without your OK on that exact
  message.
- **Automate LinkedIn or Naukri.** Their terms ban it. You get paste-ready
  text instead.

## Keep your data private

Your CV, profile, tracker and reports are in `.gitignore`. Don't push them
to a public repo. If you fork this to share changes, check `git status`
before every push.

## Troubleshooting

- **"Every link is dead."** The run skipped verification. Ask Claude to
  "re-verify at the employer with ATS APIs". See `SKILL.md` → Step 4.
- **Hiring Cafe returns roles from everywhere.** The location filter needs
  the full location object. See `SKILL.md` → Step 2.
- **Scans fail with network errors in a cloud session.** Run from your own
  computer, because ATS sites block some cloud networks.
