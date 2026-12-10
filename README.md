<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/flowsense-logo-dark.svg">
    <img src="assets/flowsense-logo.svg" alt="Flowsense" width="340">
  </picture>
</p>

<p align="center"><b>AI-automated ERP for workforce operations: HR, documents, payroll, fleet and staff housing.</b><br>
n8n workflows · AI document scanning · weekly digests · runs on free local models</p>

https://github.com/user-attachments/assets/43c418f8-be9d-41c7-b871-4f187a3ac2bc

<p align="center"><a href="#get-flowsense"><b>Get Flowsense</b></a></p>

---

Flowsense keeps track of the things that quietly go wrong in a company with a large workforce: an ID that expired
last week, a vehicle registration due next month, a staff room that's already full, someone back from leave whose
status was never updated. It **notices them before you do**, tells the right people, and turns paperwork into a
review-and-click step.

It started as an internal HR system I built for a Qatar-based company and has been extended into a product with AI
document scanning and n8n automation. Everything shown here runs on fictional demo data.

![Dashboard](docs/screenshots/dashboard.png)

## What it does

| Area | |
|---|---|
| **People** | Employee records, documents (QID, passport, visa, health card, licence), status history, HR letters and forms, approvals for leave and termination |
| **Payroll** | Pay-per-order bands for delivery riders, monthly orders import, benefits, deductions and net pay per rider, Excel export |
| **Fleet** | Company vehicles, drivers and registration (istimara) expiry |
| **Staff housing** | Properties, rooms, capacity and occupancy |
| **Multi-company** | One manager can run several companies; everything they see is scoped to the companies they're assigned |
| **Reports** | Leave, sick leave and date reports with CSV export, workforce-by-nationality map, Looker Studio link |

<table>
  <tr>
    <td><img src="docs/screenshots/employee-data.png" alt="Employee records"></td>
    <td><img src="docs/screenshots/hr-forms.png" alt="HR forms"></td>
  </tr>
  <tr>
    <td align="center">Employee records</td>
    <td align="center">HR forms, filled from the record, exported to PDF</td>
  </tr>
</table>

## The automated part

**1. Document scanning.** Photograph a renewed passport or ID. A vision model reads it, Flowsense finds the
employee, and shows exactly what would change. Nothing is saved until a person ticks each change and applies it.

![Document scan](docs/screenshots/document-scan.png)

**2. Weekly digest (n8n).** Every Monday at 08:00 an n8n workflow pulls a digest from Flowsense and emails the HR
team: documents needing action, people leaving and returning, vehicle registrations due, full staff housing. If
there's nothing to report, nobody gets an email.

```mermaid
flowchart LR
  A[Every Monday 08:00] --> B[Flowsense digest<br/>key-protected, read-only]
  B --> C{Anything to report?}
  C -- yes --> D[Email HR team]
  C -- no --> E[Stop]
```

![Weekly digest email](docs/screenshots/weekly-digest-email.png)

**3. Status that updates itself.** When leave is approved, the employee's status changes on the first day of
leave (and, for sick leave, back to Active on the last), through scheduled background jobs. Nobody has to remember.

**4. Ask in plain language.** Managers can also ask questions like *"Whose documents expire before the end of
January?"* and get a sortable table back. The model can't touch the database: it picks from seven read-only tools,
each scoped to the manager's companies.

## Measured on the demo data

Document scanning with `qwen3-vl:4b`, a free model running on a laptop:

| Document | Read correctly | Matched | Time |
|---|---|---|---|
| Renewed passport | name, number, issue and expiry dates | right employee, by full name | ~20 s |
| Renewed QID | name, number, birth date, expiry | right employee, by QID number | ~20 s |
| Visa for someone not on staff | all fields | no match, with a warning (correct) | ~60 s |

When a document has a new number, Flowsense falls back to the name. An exact full-name match hides people who only
share a surname. Partial matches are offered only when nobody matches fully (typos, reordered names), and the
reviewer picks.

## How it's built

```mermaid
flowchart LR
  UI[React + Ant Design] -->|JWT| API[Node / Express]
  API --> DB[(MongoDB<br/>+ GridFS files)]
  API --> LLM[Local AI via Ollama<br/>or any OpenAI-compatible API]
  API --> Jobs[Scheduled jobs<br/>status changes]
  N8N[n8n] -->|digest key| API
  N8N --> Mail[SMTP email]
```

| | |
|---|---|
| Front end | React, Ant Design, Recharts |
| API | Node.js, Express, Mongoose, Agenda for scheduled jobs |
| Data | MongoDB; uploaded files in GridFS |
| AI | OpenAI-compatible chat API with tool calling; free local models through Ollama by default |
| Automation | n8n |
| Packaging | Docker Compose: app, MongoDB, n8n, mail; one command to start |

**Guardrails**

- **The assistant can only read.** It gets seven fixed tools, not database access, and every tool is filtered to the
  signed-in manager's companies.
- **Scanning never writes on its own.** The model's output is parsed and validated in code (dates, numbers), and a
  person applies each change.
- **Files are private.** Uploaded documents are served only to signed-in users whose companies own them.
- **The digest endpoint is narrow.** It's read-only, needs a long key (compared in constant time), and returns one
  manager's view.
- **n8n gets one secret.** Only the digest key is shared with it, not the app's other credentials.

**Deployment.** Runs on a laptop or a small server with Docker. AI can stay fully on your own hardware (no data
leaves the building) or use a hosted model API.

## Get Flowsense

The source code is private. Flowsense is available:

- **Ready-made**, set up on your server with your companies, staff and documents imported
- **Customised** for your company: your HR forms, payroll rules, approval steps and automations
- **As a starting point** for a bespoke ERP, if you need something built around your own processes

Contact me on [Upwork](https://www.upwork.com/freelancers/~012e3d722eb861364e) with a short description of
your company and what you'd like to manage, and I'll reply with how I'd set it up.

---

© 2026 Mukarram Murtaza. All rights reserved. Screenshots and video show fictional demo data.
