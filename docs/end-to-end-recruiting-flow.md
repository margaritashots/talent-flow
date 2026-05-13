# End-to-End Recruiting Flow

Date: 2026-05-06
Status: Draft framework

## Purpose

Build an end-to-end recruiting operating system for a full-cycle Senior Recruiter / Talent Partner. Each part of the recruiting process should become a clear workflow section with a practical playbook that another recruiter can plug into and execute.

This is not just a dashboard. It is the system of work behind full-cycle recruiting: intake, sourcing, outreach, screening, calibration, interview process, closing, stakeholder management, reporting, and continuous improvement.

The enablement goal is to democratize recruiting: make senior-recruiter judgment, process discipline, and candidate-quality standards explicit enough that any recruiter can follow the workflow and produce stronger, more consistent outcomes.

## Product Vision

A recruiter should be able to enter any stage of the hiring process and get:

- The goal of that stage
- Required inputs
- Recommended workflow
- Templates and scripts
- Decision criteria
- Candidate and stakeholder signals to capture
- Candidate-facing documents to share
- Common risks
- Quality bar
- Next best action

The system should help someone operate like a strong full-cycle Senior Recruiter / Talent Partner, even if they are newer to the process.

## Core Recruiting Flow

```text
Role Strategy
  -> Intake and Calibration
  -> Market Mapping
  -> Sourcing Strategy
  -> Candidate Outreach
  -> Recruiter Screen
  -> Hiring Manager Review
  -> Hiring Manager Dashboard and Updates
  -> Interview Process
  -> Candidate Prep and Communications
  -> Debrief and Decision
  -> Offer Strategy
  -> Closing
  -> Onboarding Handoff
  -> Reporting and Retrospective
```

## Workflow Sections

### 1. Role Strategy

Purpose: define what the business actually needs before sourcing begins.

Playbook should include:

- Business context
- Hiring reason
- Role outcomes
- Must-have capabilities
- Nice-to-have capabilities
- Tradeoff axes
- Level calibration
- Compensation and location constraints
- Hiring risks
- Decision owner

Outputs:

- Role strategy brief
- Success profile
- Calibration questions
- Sourcing thesis

### 2. Intake and Calibration

Purpose: align recruiter, hiring manager, and interview team on what good looks like.

Playbook should include:

- Intake agenda
- Hiring manager questions
- Scorecard draft
- Strong signal examples
- Red flags
- Leveling guidance
- Interview loop recommendations
- Candidate pitch notes

Outputs:

- Intake notes
- Scorecard
- Interview plan
- Candidate pitch narrative

### 3. Market Mapping

Purpose: identify where qualified candidates are likely to come from.

Playbook should include:

- Title variants
- Target companies
- Adjacent talent pools
- Keyword strategy
- Geographic constraints
- Seniority bands
- Talent supply risks
- Sourcing hypotheses

Outputs:

- Market map
- Search strings
- Target company list
- Sourcing priority order

### 4. Sourcing Strategy

Purpose: turn the market map into a repeatable candidate generation plan.

Playbook should include:

- Source channels
- Daily or weekly sourcing targets
- Prioritization rules
- Candidate quality checklist
- Diversity and representation checks
- Saved searches
- Referral strategy

Outputs:

- Sourcing plan
- Saved search set
- Candidate shortlist
- Weekly pipeline goals

### 5. Candidate Outreach

Purpose: create scalable, friendly, personalized outreach across email and LinkedIn InMail.

Playbook should include:

- Campaign setup
- LinkedIn personalization nugget rules
- Recruiter-screen signal usage
- Email template
- InMail template
- Follow-up sequence
- Review and approval workflow
- Outreach quality checklist

Outputs:

- Outreach campaign
- Personalized drafts
- Follow-up tasks
- Outreach status tracking

Related spec:

- `docs/candidate-outreach-mvp.md`

### 6. Recruiter Screen

Purpose: assess candidate fit, motivation, logistics, and technical alignment before advancing.

Playbook should include:

- Screen structure
- Role pitch
- Candidate motivation questions
- Technical calibration questions by role family
- Compensation and location discussion
- Availability and process expectations
- Candidate concerns
- Next step recommendation

Outputs:

- Recruiter screen notes
- Candidate signal profile
- Role fit recommendation
- Hiring manager summary

### 7. Hiring Manager Review

Purpose: present candidate signal clearly enough for a fast advance / pass / hold decision.

Playbook should include:

- Candidate summary format
- Evidence from profile and screen
- Strengths
- Risks
- Open questions
- Recommended next step
- Hiring manager decision capture

Outputs:

- HM submission packet
- Decision log
- Interview recommendation

### 8. Hiring Manager Dashboard and Updates

Purpose: empower hiring teams with decision-safe candidate review, clear action ownership, and consistent twice-weekly updates.

Playbook should include:

- Hiring manager dashboard
- Decision-safe candidate summaries
- Candidates awaiting HM decision
- Feedback SLA risk
- Interview-loop blockers
- Offer and close risks
- Twice-weekly Tue/Fri update cadence
- Urgent async update criteria for blockers requiring action within 24 hours

Outputs:

- HM dashboard
- HM candidate review packet
- Tuesday hiring-team update
- Friday hiring-team update
- Urgent async hiring update

Related templates:

- `templates/hm-candidate-review.md`
- `templates/hiring-team-update.md`
- `templates/urgent-hiring-async-update.md`

### 9. Interview Process

Purpose: run a structured, candidate-friendly interview loop.

Playbook should include:

- Interview loop design
- Interviewer roles
- Candidate prep email
- Candidate-facing guide
- Scheduling coordination
- Evaluation criteria
- Candidate experience checkpoints
- Feedback reminders

Outputs:

- Interview plan
- Candidate prep packet
- Interviewer prep packet
- Feedback collection tracker

Related templates:

- `docs/candidate-facing/candidate-guide-template.md`
- `docs/candidate-facing/interview-prep-guide-template.md`
- `docs/candidate-facing/process-and-values-guide-template.md`

### 10. Candidate Prep and Communications

Purpose: give candidates a clear, friendly, and structured process guide so they can prepare well and evaluate mutual fit.

Playbook should include:

- Company and team overview
- Role scope and success outcomes
- Interview loop overview
- Interview focus areas
- Evidence standard
- Values and working-style guide
- Logistics, contacts, and accommodations path
- Candidate FAQ

Outputs:

- Candidate guide
- Interview prep guide
- Process and values guide
- Candidate follow-up recap
- Candidate FAQ

### 11. Debrief and Decision

Purpose: convert interview feedback into a clear hiring decision.

Playbook should include:

- Debrief agenda
- Evidence vs. interpretation separation
- Strongest positive signal
- Largest risk signal
- Panel disagreement
- Unresolved questions
- Decision owner
- Confidence level

Outputs:

- Candidate debrief
- Decision recommendation
- Follow-up actions

### 12. Offer Strategy

Purpose: build a compelling, realistic offer plan before extending.

Playbook should include:

- Candidate motivators
- Compensation expectations
- Comp band and approval path
- Competing processes
- Closing risks
- Hiring manager involvement
- Offer narrative

Outputs:

- Offer strategy brief
- Approval notes
- Candidate closing plan

### 13. Closing

Purpose: help the candidate make a confident decision and reduce preventable offer decline risk.

Playbook should include:

- Closing call structure
- Candidate concern handling
- Stakeholder follow-up
- Deadline management
- Counteroffer risk
- Acceptance confirmation
- Decline learning loop

Outputs:

- Closing notes
- Candidate decision status
- Accepted / declined reason

### 14. Onboarding Handoff

Purpose: transfer candidate context to People, hiring manager, and onboarding owners after acceptance.

Playbook should include:

- Candidate motivators
- Start date
- Communication preferences
- Open questions
- Relationship context
- Hiring manager notes

Outputs:

- Onboarding handoff brief
- Candidate experience notes

### 15. Reporting and Retrospective

Purpose: make recruiting activity visible and improve the system over time.

Playbook should include:

- Weekly pipeline update
- Funnel metrics
- Candidate quality signals
- Conversion risks
- Hiring manager blockers
- Process bottlenecks
- Lessons learned

Outputs:

- Weekly hiring brief
- Pipeline health view
- Retrospective notes
- Process improvements

## Playbook Template

Each subsection should eventually follow this structure:

```markdown
# Playbook: [Workflow Name]

## Goal

## When To Use

## Required Inputs

## Workflow

## Templates / Scripts

## Decision Criteria

## Signals To Capture

## Common Risks

## Quality Bar

## Outputs

## Next Best Action
```

## Visualization Direction

The visual system should support both map-level and detail-level views.

Use the migrated Claude recruiting dashboard as the starting visual pattern: simple top-level metrics, role-based pipeline visibility, a searchable candidate tracker, quick add/edit flows, and clear stage movement.

Map-level view:

- Horizontal recruiting lifecycle
- Stage status
- Candidate count per stage
- Bottleneck flags
- Next action by stage
- Conversion rate by stage
- Follow-up risk by stage
- Enrichment approval needs by stage

Detail-level view:

- Stage-specific playbook
- Candidate records connected to that stage
- Templates and scripts
- Notes and decisions
- Follow-up tasks
- Candidate signal profile
- Evidence vs. interpretation panel
- Status history and audit trail

Dashboard components:

- Top metric cards: open roles, total candidates, active pipeline, interviews, offers out, overdue follow-ups
- Role-based Kanban board
- Candidate tracker table
- Candidate detail drawer
- Quick add candidate
- Add/edit role
- Search and filters by stage, role, source, location, status, and priority
- Inline status update
- Follow-up task list
- Hiring manager dashboard
- Hiring-team update generator
- Urgent async update generator
- Import and reconciliation panel
- Enrichment approval queue
- Progress analytics panel

Recommended navigation:

- Recruiting Flow Map
- Role Workspace
- Pipeline Board
- Candidate Workspace
- Outreach Workspace
- Recruiter Screen Workspace
- Interview Workspace
- Hiring Manager Dashboard
- Hiring Team Updates
- Offer / Close Workspace
- Reporting Workspace
- Playbook Library

## Migrated Dashboard Patterns To Reuse

Source inventory:

- `docs/migrated-claude-recruiting-artifacts.md`

Carry forward from the Claude artifact dashboard:

- Pipeline by Role view
- Candidate Tracker view
- Quick Add candidate flow
- Add Role and Add Candidate modals
- Edit Candidate flow
- Role and stage filters
- Candidate search
- LinkedIn profile action
- Candidate deduplication by LinkedIn URL

Carry forward from the Next.js recruiting dashboard scaffold:

- Workspace-based model
- ATS/provider abstraction
- Manual import connector
- Status normalization
- Status history audit trail
- Application tasks
- Import job and import error tracking
- Progress analytics
- Evidence, interpretation, confidence, and approval fields for AI enrichment

Do not carry forward real candidate records, LinkedIn URLs, emails, or raw notes from migrated artifacts into reusable docs.

## Information Architecture

Core objects:

- `Workspace`
- `WorkspaceMember`
- `ATSProvider`
- `Role`
- `HiringTeam`
- `SearchStrategy`
- `Candidate`
- `Application`
- `ApplicationStatusHistory`
- `ApplicationTask`
- `OutreachCampaign`
- `RecruiterScreen`
- `InterviewLoop`
- `Feedback`
- `Debrief`
- `Offer`
- `FollowUpTask`
- `ImportJob`
- `ImportError`
- `EnrichmentRun`
- `Playbook`
- `ReportingSnapshot`
- `HiringManagerUpdate`
- `UrgentHiringUpdate`

## Open Input Needed From User

Add the user's process parts here as they are provided:

- Recruiting stages the user considers core
- Screen formats
- Outreach formats
- Dashboard or visualization examples
- Hiring manager update formats
- Candidate debrief formats
- Interview prep formats
- Offer and closing scripts
- Weekly reporting examples
- Any company-specific workflows that should be generalized

## Next Step

As the user provides process parts, sort each item into the recruiting flow, then decide whether it should become:

- A workflow stage
- A playbook
- A template
- A data object
- A dashboard component
- A quality rule

## Interactive Prototype

A first interactive version of the recruiting flow exists here:

- `docs/interactive-recruiting-flow.html`

Prototype scope:

- Dashboard summary view
- Role readout for title, area, location, and priority
- Talent Ops role health score
- Playbook compliance checklist
- SLA watch for hiring manager review, feedback, and follow-up lag
- Hiring manager accountability / blocker panel
- Talent Ops readout connecting enablement gaps to recruiting momentum
- End-to-end recruiting stage map
- Top recruiting metrics
- Role workspace filter
- Role area and location controls
- Pipeline board / Kanban view
- Candidate tracker
- Outreach queue
- Recruiter screen workspace with structured capture fields
- Role-area-specific recruiter screen questions
- Interview playbook workspace
- Role-area-specific interview probes
- Interview loop evidence standards
- Hiring manager dashboard with decision-safe candidate summaries
- Hiring-team health cards for HM decisions, feedback SLA risk, interview blockers, offer / close risks, and urgent async items
- Twice-weekly Tue/Fri hiring-team update generator
- Urgent async update generator for decision blockers requiring action within 24 hours
- Outreach response tracking
- Response outcome categories: interested, nurture, declined, no response, not contacted
- Company value signal showing which channels and personalization sources create replies
- Progress view
- Stage-specific playbooks
- Candidate detail panel
- Synthetic candidate add flow
- Local browser persistence for demo state
- Reset demo control
- Source labels for LinkedIn, recruiter-screen, and mixed personalization signals

The prototype uses synthetic data only. It should be used to validate flow, navigation, visual hierarchy, and interaction patterns before porting into the Next.js recruiting dashboard.
