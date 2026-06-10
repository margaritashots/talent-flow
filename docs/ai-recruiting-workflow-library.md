# AI Recruiting Workflow Library

This library turns repeatable recruiting work into human-reviewed workflows. The goal is not to replace recruiter judgment. The goal is to reduce busywork, make process quality more consistent, and help teams use AI where it creates real operating leverage.

These workflows are written as Talent Flow patterns. Adapt the connector names to your own stack: ATS, Slack, Notion, Jira, email, calendar, docs, Drive, sourcing tools, spreadsheets, and internal knowledge bases.

This document synthesizes public conversation around recruiter workflow automation and Talent Engineering into original Talent Flow language. It should not copy third-party prompts, carousel text, PDFs, or brand assets into the repo.

## Operating Principles

- Keep humans human: AI drafts, summarizes, structures, and compares; recruiters decide.
- Start with foundations: intake, scorecards, feedback loops, and ownership must be clear before automation helps.
- Build workflows, not one-off prompts: the value comes from where AI shows up across the recruiting motion.
- Tell the data story: track movement, blockers, response patterns, conversion, and quality signals.
- Preserve review gates: candidate-facing, hiring-manager-facing, and offer-related work needs human approval.

## Sourcing + Targeting

### Agentic ATS Rediscovery

Use before net-new sourcing to find existing candidates who may already match the active role.

Prompt pattern:

```text
Use this active role scorecard: [SCORECARD].
Search these ATS candidate pools: [PAST_APPLICANTS], [SILVER_MEDALISTS], [NURTURE], [REFERRALS], [PREVIOUSLY_SCREENED].
Return a recruiter review queue with candidate, source, fit score, evidence, gap or risk, duplicate warning, and recommended action.
Recommended actions must be one of: re-engage, route to adjacent role, nurture, skip, or source net-new.
Do not send outreach or change ATS status without recruiter approval.
```

Human review gate: recruiter validates fit evidence, candidate status, and outreach appropriateness before any message is sent.

### TAM Analysis

Use at role intake to understand the available talent market before sourcing starts.

Prompt pattern:

```text
Use this role brief: [ROLE_BRIEF].
Use this ideal candidate profile: [ICP].
Create a market-sizing brief for [ROLE_AREA] in [LOCATION].
Include total addressable talent assumptions, likely source pools, tier 1 and tier 2 target segments, market risks, and sourcing recommendations.
Flag any assumptions that need recruiter or hiring-manager validation.
```

Human review gate: recruiter validates market assumptions before sharing with the hiring manager.

### Target Company Mapping

Use at campaign launch to prioritize where the search should focus.

Prompt pattern:

```text
Using this ICP: [ICP], build a target-company map for [ROLE].
Group companies into tier 1, tier 2, and nurture.
For each company, include rationale, likely candidate profile, sourcing angle, and any risk or unknown.
Do not treat the list as final until recruiting reviews it.
```

Human review gate: recruiter approves final target list and removes inappropriate targets.

### Profile Tiering

Use after sourcing exports or search results are collected.

Prompt pattern:

```text
Review this candidate list: [CANDIDATE_EXPORT].
Score each profile against this scorecard: [SCORECARD].
Return priority candidates, evidence, gaps, and one outreach angle per person.
Separate strong evidence from assumptions.
```

Human review gate: recruiter verifies evidence and personalization before outreach.

## Screening + Debriefs

### Candidate Shortlist Brief

Use when a recruiter or coordinator needs to summarize candidates for review.

Prompt pattern:

```text
Review these candidate materials: [CANDIDATE_MATERIALS].
Use this role scorecard: [SCORECARD].
Create a ranked shortlist with candidate name, scorecard-aligned evidence, risk, open question, and recommended next step.
Do not include sensitive logistics unless explicitly approved for this audience.
```

Human review gate: recruiter confirms scoring and removes private notes before sharing.

### Post-Interview Debrief

Use after interviews to structure evidence without flattening disagreement.

Prompt pattern:

```text
Use these interviewer notes: [INTERVIEW_NOTES].
Use this scorecard: [SCORECARD].
Create a debrief summary with evidence by dimension, strengths, risks, open questions, interviewer disagreement, and recommended decision path.
Separate observed evidence from interpretation.
```

Human review gate: recruiter or hiring lead validates the summary before decision discussion.

## Outreach + Marketing

### Candidate Email Draft

Use for first touch, follow-up, re-engagement, or decline messaging.

Prompt pattern:

```text
Use this role brief: [ROLE_BRIEF].
Use this candidate signal: [CANDIDATE_SIGNAL].
Draft a [MESSAGE_TYPE] message for [CANDIDATE_FIRST_NAME].
Keep it concise, specific, and human.
Include one reason the role may be relevant and one low-friction CTA.
Do not send. Save for recruiter review.
```

Human review gate: recruiter approves every candidate-facing message.

### Reply Triage + Booking

Use when candidates respond and need a next step.

Prompt pattern:

```text
Use this candidate reply: [REPLY].
Use this role FAQ and screen criteria: [ROLE_CONTEXT].
Classify the response as interested, needs more information, not a fit, timing issue, or unclear.
Draft the next response and recommend whether to book a recruiter screen.
Do not send without recruiter approval.
```

Human review gate: recruiter confirms classification and response tone.

### Recruitment Marketing Asset

Use to create role-specific posts and candidate-facing content.

Prompt pattern:

```text
Use this role brief: [ROLE_BRIEF].
Write a recruiting post with a clear hook, role context, who should be interested, why now, and a CTA.
Avoid hype. Make the opportunity concrete.
```

Human review gate: recruiter or employer-brand owner approves before posting.

## Reporting

### Hiring Team Pipeline Update

Use for the standard twice-weekly hiring-team cadence.

Prompt pattern:

```text
Use this pipeline data: [PIPELINE_DATA].
Create a hiring-team update for [ROLE].
Include headline, candidates in play, movement since last update, decisions needed, blockers, owner actions, and next update timing.
Keep it Slack/email ready.
```

Human review gate: recruiter removes sensitive details and confirms owner actions.

### Slack-Ready Hiring Summary

Use for quick async updates that do not need a long memo.

Prompt pattern:

```text
Use this role status: [ROLE_STATUS].
Create a concise Slack update with sections for movement, blockers, decisions, and next actions.
Separate urgent actions from FYIs.
```

Human review gate: recruiter confirms the update is decision-safe.

### Recruiter Activity Dashboard

Use weekly to understand activity, conversion, and search health.

Prompt pattern:

```text
Use this activity data: [ACTIVITY_DATA].
Create a recruiting performance summary with output, conversion, stage movement, response patterns, risks, and one recommended action per role.
Focus on what the team should change next.
```

Human review gate: recruiting lead validates metrics and avoids using incomplete data punitively.

## Role Ops

### Role Intake Pack

Use when opening a new role.

Prompt pattern:

```text
Use this hiring brief: [HIRING_BRIEF].
Create a role intake pack with intake agenda, open questions, scorecard draft, sourcing thesis, candidate-facing role summary, interview loop draft, and hiring-manager briefing.
Flag what requires HM approval before sourcing begins.
```

Human review gate: recruiter and HM approve the scorecard and sourcing thesis.

### Interview Scheduling Pack

Use once a candidate is moving into interviews.

Prompt pattern:

```text
Use this candidate context: [CANDIDATE_CONTEXT].
Use this interview loop: [INTERVIEW_LOOP].
Draft a scheduling note, interviewer brief, scorecard reminder, and candidate prep checklist.
Keep candidate-facing and interviewer-facing content separate.
```

Human review gate: recruiter confirms timing, interviewer ownership, and candidate prep accuracy.

### Offer Prep Checklist

Use when a candidate is approaching offer.

Prompt pattern:

```text
Use this offer context: [OFFER_CONTEXT].
Create an offer prep checklist with approved inputs, open approvals, candidate motivators, close risks, stakeholder owner, and candidate communication draft.
Do not finalize compensation language or send candidate-facing offer communication.
```

Human review gate: recruiter, hiring manager, and approved compensation owner review before candidate communication.

## Review Gates

- Candidate-facing messages: recruiter approval required.
- Hiring-manager summaries: decision-safe summary only.
- Interview debriefs: evidence and interpretation separated.
- Offer workflows: compensation and final offer language stay human-owned.
- External references: synthesize lessons into original Talent Flow language; do not copy third-party prompts or branding into public docs.
