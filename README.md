# Gmail AI Skills for Claude

Two [Claude Skills](https://support.claude.com/) that turn a cluttered Gmail inbox into an organized, actionable workflow, built end to end with Claude (Cowork mode) and the Gmail connector.

| Skill | What it does |
|---|---|
| [`gmail-inbox-classifier`](skills/gmail-inbox-classifier/SKILL.md) | Automatically labels incoming emails into **Work, Social, Promotions, Visa & Travel, Salary Payslip** based on sender, subject and content. Designed to run on demand or as a daily scheduled task. |
| [`job-opportunity-analyzer`](skills/job-opportunity-analyzer/SKILL.md) | Reads emails under the **Work** label, opens each job posting link, extracts the requirements, and compiles one row per job into an Excel spreadsheet. |

## Why I built this

My inbox mixes job-search alerts (Indeed, LinkedIn, Glassdoor), networking notifications, marketing emails, government/visa notices and payslips. Sorting them by hand every day was slow, and comparing job requirements meant opening dozens of tabs. These skills automate both steps: triage first, then analysis.

## How it works

```
Gmail inbox
   │
   ▼
gmail-inbox-classifier ──► labels: Work | Social | Promotions | Visa & Travel | Salary Payslip
   │
   ▼ (Work label)
job-opportunity-analyzer ──► opens each posting ──► job_opportunities_YYYY-MM-DD.xlsx
```

### 1. Gmail Inbox Classifier

1. Ensures the five labels exist (creates missing ones).
2. Searches for recent inbox threads with no user label (`in:inbox has:nouserlabels newer_than:1d`).
3. Classifies each thread using judgment-based rules (sender domain, subject, snippet), not a rigid whitelist.
4. Applies the label and reports a count per category.

Design choices:

- **Non-destructive**: only adds labels. It never deletes, archives, sends or marks mail as read.
- **Leaves ambiguous mail unlabeled** (one-time codes, one-off product emails) instead of forcing a fit.
- **Judgment over keyword rules**, so new senders are handled without editing the skill.

| Label | Examples |
|---|---|
| Work | Job alerts, recruiter outreach, LinkedIn networking |
| Social | Meetup, community digests, account activity notices |
| Promotions | Retail deals, cashback, restaurant and course promos |
| Visa & Travel | Visa/immigration, government portal messages, bookings |
| Salary Payslip | Payslips and pay notices |

### 2. Job Opportunity Analyzer

1. Finds Work-labeled threads and extracts job posting URLs.
2. Visits each posting in the browser and reads the description.
3. Extracts title, company, location, salary range, key requirements, nice-to-haves, source and URL.
4. Writes a formatted `.xlsx` (frozen header, filters, clickable links, wrapped requirement bullets).

Handles duplicates, expired postings and login-walled pages (row is kept and flagged rather than dropped).

## Screenshots

**Labeled inbox in Gmail** (after running the classifier)

![Gmail inbox with labels](docs/images/Email%20webpage.png)

**Label sidebar** (Work, Social, Promotions, Visa, Salary Payslip)

![Gmail label sidebar](docs/images/Label%20of%20the%20email.png)


## Validation status

- **Classifier**: tested on a live inbox. 24 threads were labeled across four categories, and the results were reviewed and approved.
- **Job analyzer**: drafted and packaged; end-to-end testing against live job pages is still pending (v0.1).

## Installation

Requires Claude with the Gmail connector enabled. The job analyzer also needs a browser tool (Claude in Chrome) for login-gated sites.

1. Download the `.skill` files from [`dist/`](dist/).
2. Open each file in Claude and choose **Save skill**.
3. Try prompts such as:
   - "整理我的信箱" / "Label my recent emails"
   - "整理 Work 信件裡的職缺" / "Compile the job postings in my Work label into a spreadsheet"

For a daily run, schedule a task that invokes `gmail-inbox-classifier`.

## Repository structure

```
gmail-ai-skills/
├── README.md
├── skills/
│   ├── gmail-inbox-classifier/SKILL.md
│   └── job-opportunity-analyzer/SKILL.md
├── docs/images/              # screenshots used in this README
└── dist/                     # packaged, installable .skill files
```

## Customizing

Edit the label table in `skills/gmail-inbox-classifier/SKILL.md` to add categories or change the signals, then re-package. Skills are plain Markdown with YAML frontmatter (`name`, `description`), so changes are easy to review in a pull request.

## Privacy

The skills contain no personal data or credentials. They run inside the user's own Claude session using the user's authorized Gmail connector, and only read and label mail.

## Roadmap

- End-to-end test and refine the job analyzer
- Add a de-duplication log across daily runs
- Optional digest summary of newly labeled mail