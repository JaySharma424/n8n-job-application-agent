# n8n Job Application Agent

A self-hosted n8n workflow that finds recruiter hiring posts, drafts a tailored application email for each one, and sends it with the right resume **only after I approve it by email**. A second lane tracks replies and sends follow-ups. Everything is logged to a Google Sheet.

Runs on a small Google Cloud VM with Docker, Traefik (HTTPS) and n8n Community Edition. No paid n8n plan is needed.

## What it does

| Lane | Schedule (IST) | Steps |
|---|---|---|
| Jobs | 10:00 and 18:00 daily | Search -> filter -> dedupe -> draft with an LLM -> approval email -> send with resume -> log |
| Follow-ups | 11:00 Mon-Fri | Read Gmail Sent + tracker -> detect replies and bounces -> find due follow-ups -> draft -> approval email -> send in the same thread -> log |

- **Search:** Google results for `site:linkedin.com/posts` via SerpApi, one query per role. The workflow never logs in to LinkedIn or scrapes it.
- **Filtering:** keeps posts that contain a recruiter email address, skips "open to work" posts, posts older than `postMaxAgeDays` (when the post age can be read from the result), roles asking for more than `maxMinYearsRequired` years, and blocked email domains.
- **Drafting:** an NVIDIA-hosted LLM writes the body from a few real facts stored per role. If its output is too long, too short, or contains placeholders, a fixed template is used instead.
- **Approval:** one digest email with every draft. Reply `all`, `none`, `1,3` or `all except 2`. No reply within 5 hours means nothing is sent.
- **Sending:** the role-specific resume PDF is downloaded from Google Drive and attached. Sends are spaced 20-50 seconds apart.
- **Follow-ups:** at most two per thread, never on weekends, stopped automatically when a reply or a bounce is detected. They are sent as replies in the original Gmail thread.
- **Sync:** the tracker sheet is reconciled with Gmail on every follow-up run, so applications sent by hand are picked up too.

## Architecture

```mermaid
flowchart LR
  T1["Cron 10:00 and 18:00 IST"] --> C
  T2["Manual test"] --> C
  T3["Cron 11:00 Mon-Fri"] --> C
  C["Read Profile and Roles tabs, validate Config"] --> L{"Lane"}

  L -->|jobs| J1["Build one query per role"]
  J1 --> J2["SerpApi: Google search of LinkedIn posts"]
  J2 --> J3["Extract and filter candidates"]
  J3 --> J4["Dedupe against tracker"]
  J4 --> Q

  L -->|follow-ups| F1["List Gmail Sent mail and read tracker"]
  F1 --> F2["Get threads"]
  F2 --> F3["Sync statuses and find due follow-ups"]
  F3 --> S1[("Upsert tracker rows")]
  F3 --> Q

  Q["Draft queue"] --> N["NVIDIA LLM writes the body"]
  N --> D["Digest email"]
  D --> A["Gmail approval: all, none, 1,3"]
  A --> I{"Approved?"}
  I -->|yes| SEND["Send via Gmail: application with resume, or threaded follow-up"]
  SEND --> LOG[("Upsert tracker row")]
  I -->|no| SK[("Log skipped")]
```

## Tech stack

| Part | Choice |
|---|---|
| Orchestration | n8n Community Edition (Docker) |
| Hosting | Google Compute Engine VM, Ubuntu 24.04, 2 GB swap |
| HTTPS | Traefik + Let's Encrypt, DuckDNS subdomain |
| Search | SerpApi (Google engine) |
| LLM | NVIDIA API (OpenAI-compatible chat completions), model set in the `Profile` tab |
| Email | Gmail API (OAuth2): send, threads, approval form |
| Storage | Google Sheets (settings, roles, tracker), Google Drive (resume PDFs) |

## Repository layout

```
workflows/job_agent_unified.json     n8n workflow (38 nodes, sanitized)
sheets/Profile.example.csv           settings tab
sheets/Roles.example.csv             roles tab
sheets/Job_Agent_Tracker.header.csv  header row of the tracker tab
deploy/compose.yaml                  n8n + Traefik
deploy/.env.example                  domain, timezone, certificate email
docs/images/                         screenshots
```

## Google Sheet

One spreadsheet, three tabs. The workflow reads settings from the sheet on every run, so changing a limit, a tone or a resume needs no edit inside n8n.

**`Profile`** (columns `key`, `value`)

| key | Required | Default | Meaning |
|---|---|---|---|
| myName, myEmail, phone, intro, llmModel | yes | - | Identity, the inbox that receives approval emails, and the NVIDIA model id |
| headline, linkedin, github, portfolio | no | empty | Signature lines |
| tone | no | polite | Tone passed to the LLM |
| maxWords | no | 130 (60-220) | Target body length |
| accentColor | no | #4f46e5 | Colour of the rule above the signature |
| subjectTemplate | no | Application for {role} \| {name} | Subject line |
| maxPerRun | no | 20 (1-100) | Drafts per run |
| maxMinYearsRequired | no | 2 (0-99) | Skip posts asking for more years than this |
| lookbackDays | no | 30 (1-90) | How far back Gmail is read, and when follow-ups stop |
| postMaxAgeDays | no | 5 (1-30) | Ignore older posts |
| blockedDomains | no | empty | Comma-separated email endings to skip, for example `.co.id,.uz` |

**`Roles`** (columns `role`, `terms`, `resume_file_id`, `resume_name`, `facts`)

- `role` must be one of `Business Analyst`, `Data Analyst`, `Data Scientist`, `AI Engineer`.
- `terms`: comma-separated search phrases.
- `resume_file_id`: the Google Drive file id of that role's PDF.
- `facts`: pipe-separated list. The first two are given to the LLM, which is told to use only these.

**`Job Agent Tracker`** (header in `sheets/Job_Agent_Tracker.header.csv`)

| Column group | Values |
|---|---|
| `Status` | Sent, Failed, Skipped |
| `FU1 Status`, `FU2 Status` | Pending, Sent, Skipped, Replied, Bounced |
| `Notes` | `No reply received` marks a draft that timed out; it is offered again on the next run |

## Setup

1. **Google Cloud:** enable the Gmail, Google Sheets and Google Drive APIs. Create an OAuth client of type Web application. Set the consent screen to external and publish it to production; in Testing mode refresh tokens expire after 7 days.
2. **API keys:** a SerpApi key and an NVIDIA API key.
3. **Sheet:** create the spreadsheet, add the three tabs, import the example CSVs, and fill in your own values. Upload the resume PDFs to Drive and copy each file id.
4. **VM:** create an Ubuntu 24.04 VM with HTTP and HTTPS allowed, reserve a static external IP, and point a DuckDNS subdomain at it.
5. **Deploy n8n** (on the VM):

   ```bash
   sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
   sudo mkswap /swapfile && sudo swapon /swapfile
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
   curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh

   mkdir -p n8n-compose/local-files && cd n8n-compose
   # copy deploy/compose.yaml here, and deploy/.env.example as .env with your values
   sudo docker compose up -d
   ```

6. **Credentials in n8n** (open `https://<subdomain>.duckdns.org`, create the owner account):

   | Credential type | Used by |
   |---|---|
   | Gmail OAuth2 | Ask Approval, Send Application, List Sent Mail, Get Thread, Send Followup |
   | Google Sheets OAuth2 | Read Profile, Read Roles, Read Tracker Jobs, Read Tracker FU, Upsert Sync, Upsert Result, Upsert Skipped |
   | Google Drive OAuth2 | Download Resume |
   | Header Auth (`Authorization: Bearer <NVIDIA key>`) | NVIDIA Write |
   | Query Auth (`api_key=<SerpApi key>`) | SerpApi Search |

   The OAuth redirect URL shown in the credential form must be added to the Google OAuth client.

7. **Import** `workflows/job_agent_unified.json`, then replace `YOUR_GOOGLE_SHEET_ID` in three places (the `Config` code node, `Read Profile`, `Read Roles`) and `YOUR_SENDING_GMAIL_ADDRESS` in the `Sync and Due` node. Assign the credentials above.
8. **Test:** run `Manual test`. When the approval email arrives, reply `none`, and check that the tracker rows look right. Send one real draft (`1`) and confirm the PDF is attached. Then activate the workflow.

## Safety design

- Nothing is sent without an explicit reply. A timeout, an empty reply or an unrecognised reply all resolve to "send nothing".
- The approval parser accepts only a few exact forms: `all` (also `yes`, `ok`, `approve`), `none` (also `no`, `skip`), numbers such as `1,3`, and `all except 2`.
- Drafts are deduplicated by recipient email and post URL against the tracker.
- The `Config` node validates the sheet before any search: missing profile keys, unknown roles, or a role without a resume or facts stop the run with a clear error.
- Follow-ups stop on a reply, a bounce, or after the second follow-up.

## Limitations

- Candidate emails come from the Google snippet of a LinkedIn post, so a post is only usable if the address is visible in that snippet.
- SerpApi's free plan allows 250 searches per month. Four roles x two runs a day is 240 per month, so manual test runs can exhaust it. The follow-up lane makes no SerpApi calls.
- Role detection uses fixed patterns inside the `Extract Candidates` node; the `terms` column only changes the search query. Adding a fifth role means editing that node and the allowed list in `Config`.
- The LLM is told to use only the supplied facts, and its output is checked for length and placeholders, but not for invented numbers.
- The sending Gmail address is written inside the `Sync and Due` node.
- No automated tests; the workflow is verified by manual runs.

## Responsible use

Only posts that explicitly ask candidates to email a resume are targeted, every email is approved by a human, sends are rate-limited, and at most two follow-ups go to any recruiter.

## Author

Dhananjay Kumar Sharma - [LinkedIn](https://www.linkedin.com/in/dhananjaykrsharma/) - [GitHub](https://github.com/JaySharma424) - [Portfolio](https://jaysharma424.github.io/portfolio/)
