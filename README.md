# Talent Flow

A portfolio-grade talent enablement system for building repeatable, high-quality workflows across sourcing, outreach, recruiter screens, interview prep, hiring-manager partnership, candidate experience, and reporting.

This started as a brain dump: loose guidelines, operating patterns, and reusable recruiting workflows that teams can shape to fit their own hiring motion. It is not meant to be a rigid process. It is meant to give teams a practical starting point they can customize.

This project focuses on AI-era engineering talent: Forward Deployed Engineers, Applied AI Engineers, ML Engineers, Solutions Engineers, AI Engineers, and technical GTM-adjacent roles where recruiter judgment, stakeholder alignment, and candidate experience have to move quickly without becoming sloppy.

## Why I Built This

I built this in an effort to democratize teams to do their best work. Whether a team is operating with a scrappy pre-seed budget or expanding its strategic recruiting scope, the system is meant to be customizable to the way they already work.

Recruiting breaks down when the process lives in someone's head: role calibration, outreach strategy, candidate signal, hiring-manager updates, interview prep, and closing all become inconsistent. This project makes that operating system visible so teams can plug into the pieces they need and keep humans focused on the judgment calls that matter.

## Interactive Prototype

Open the prototype locally:

- `docs/interactive-recruiting-flow.html`

The prototype includes:

- Command Center team landing page
- AI-era recruiting principles
- Workflow library for AI-enabled recruiting operations
- Pipeline board and candidate tracker
- Outreach queue with response tracking
- Recruiter screen workspace
- Interview playbook
- Candidate-facing document hub
- Hiring-manager dashboard
- Twice-weekly hiring-team update generator
- Progress reporting

The prototype uses synthetic candidate data only.

Visual direction: the interface is intentionally clean and dashboard-first, with an airy wildflower-meadow palette to make the system feel human, optimistic, and less like another dense recruiting spreadsheet.

## AI-Era Recruiting Principles

Talent Flow is built around a simple belief: AI can increase recruiter leverage, but it does not replace recruiter judgment.

- `Judgment`: AI can surface options, patterns, and drafts. Recruiters still own quality.
- `Foundations`: weak intake, unclear scorecards, and messy feedback loops get louder with AI.
- `Workflows`: leverage comes from where AI appears across sourcing, outreach, screening, reporting, and role ops.
- `Data Storytelling`: recruiting teams need to track patterns, test approaches, and prove what is working.
- `Operating Leverage`: strong TA operators compound faster when systems handle repeatable work.

## Workflow Library

The workflow library translates common recruiting work into human-reviewed patterns:

- `Sourcing + Targeting`: TAM analysis, target company mapping, profile tiering.
- `Screening + Debriefs`: candidate shortlist briefs, structured post-interview debriefs.
- `Outreach + Marketing`: candidate email drafts, reply triage, recruitment marketing assets.
- `Reporting`: hiring-team pipeline updates, Slack-ready summaries, recruiter activity dashboards.
- `Role Ops`: role intake packs, interview scheduling packs, offer prep checklists.

External resources and public conversations about Talent Engineering are used as inspiration only. Public repo content should be synthesized into original Talent Flow language, not copied from third-party posts, PDFs, or carousel assets.

Reference inspiration includes public discussion around recruiter workflow automation and human-in-the-loop AI recruiting systems, including Adriano Herdman's LinkedIn post on recruiter AI workflows.

## Who This Is For

- Recruiters who need plug-and-play workflows
- Founding or lean recruiting teams building process from scratch
- Hiring managers who need clearer candidate summaries and decision points
- Interview teams who need structured evidence standards
- Candidates who deserve clearer process expectations
- Recruiting leaders who need consistent updates and operating visibility

## My Recruiting Philosophy

- Keep humans human.
- Be strategic and efficient.
- Use systems to reduce busywork, not remove judgment.
- Treat hiring managers as partners, not approvers at the end of the process.
- Make candidate communication clear, useful, and human.
- Separate evidence from interpretation.
- Keep the system lean enough for a founding recruiter to use.

## MCP / Connector Roadmap

This project is designed to eventually support an MCP-style connector layer so internal teams can plug Talent Flow into the systems they already use. These are planned integration patterns, not live connectors in the current prototype.

Future connector targets:

- `ATS`: roles, candidates, stages, application history, interview status, offers.
- `Slack`: hiring-team updates, decision threads, stakeholder blockers, async escalation summaries.
- `Notion`: playbooks, role docs, candidate-facing guides, hiring-manager dashboards, team knowledge base.
- `Jira`: hiring process tasks, interviewer training work, role launch tasks, recruiting ops blockers.
- `Email`: candidate outreach, follow-ups, hiring-team briefs, candidate prep sends.
- `Calendar`: recruiter screens, interviews, debriefs, SLA reminders, hiring sync cadence.
- `Docs/Drive`: candidate guides, interview prep packets, hiring briefs, role strategy docs.

The connector layer should import context, normalize recruiting signals, generate useful updates, preserve privacy boundaries, and keep humans in control of hiring judgment.

## Project Map

```text
docs/
  interactive-recruiting-flow.html       Standalone Talent Flow prototype
  ai-recruiting-workflow-library.md      AI-enabled recruiting workflow patterns
  end-to-end-recruiting-flow.md          Full recruiting workflow framework
  candidate-outreach-mvp.md              Outreach workflow and data model
  candidate-facing/                      Candidate guide and interview prep docs

templates/
  candidate-facing/                      Candidate-facing guide templates
  hiring-team-update.md                  Twice-weekly hiring team update format
  hm-candidate-review.md                 Decision-safe HM candidate review format
  urgent-hiring-async-update.md          Async escalation format for urgent blockers
  *.md                                   Reusable recruiting artifacts
```

## Privacy

Do not commit private candidate details, resumes, raw interview notes, exports, transcripts, compensation data, credentials, or `.env` files. Use ignored local folders such as `candidate-notes/`, `raw-transcripts/`, `exports/`, or `local-data/` for sensitive working material.
