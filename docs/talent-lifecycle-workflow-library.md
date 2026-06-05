# Talent Lifecycle Workflow Library

Talent Flow can extend past recruiting into the full employee lifecycle. This library covers People Operations and Employee Development workflows that help teams create consistency without removing human judgment.

The rule is simple: AI can draft, summarize, route, compare, and organize. People teams and managers still own decisions, conversations, and sensitive actions.

## Operating Principles

- Keep sensitive work human-owned: employee relations, performance, compensation, leave, accommodations, and offboarding require People review.
- Separate support from surveillance: lifecycle workflows should reduce confusion and busywork, not create invasive monitoring.
- Make managers better prepared: AI can help managers show up with context, questions, and follow-through.
- Use evidence carefully: employee summaries should distinguish facts, feedback themes, assumptions, and open questions.
- Design for privacy: aggregate when possible and keep raw notes out of broad updates.

## Onboarding

### New Hire Onboarding Plan

Use after offer acceptance to create a clear ramp plan.

Prompt pattern:

```text
Use this role context: [ROLE_CONTEXT].
Use this team context: [TEAM_CONTEXT].
Create a new hire onboarding plan for [EMPLOYEE_ROLE].
Include pre-start tasks, first-week schedule, first-30-day milestones, key relationships, systems access, and manager actions.
Flag anything that requires People Ops, IT, or manager approval.
```

Human review gate: People Ops and the hiring manager approve before sharing.

### Manager Onboarding Brief

Use before the employee starts so the manager is prepared.

Prompt pattern:

```text
Use this new hire context: [NEW_HIRE_CONTEXT].
Create a manager onboarding brief with motivators, role expectations, ramp risks, first conversations, and success signals for the first 30 days.
Do not include private candidate notes unless they were explicitly approved for onboarding use.
```

Human review gate: recruiter or People partner confirms what can be transferred from hiring into onboarding.

### New Hire FAQ Packet

Use pre-start to reduce confusion.

Prompt pattern:

```text
Use these company resources: [KNOWLEDGE_BASE].
Create a new hire FAQ packet covering logistics, tools, benefits, communication norms, team rituals, and where to ask for help.
Keep answers concise and include owner/contact placeholders where needed.
```

Human review gate: People Ops validates policy and benefits language.

## People Operations

### Policy Question Triage

Use when employees ask repeatable People questions.

Prompt pattern:

```text
Use this employee question: [QUESTION].
Use this policy source: [POLICY_SOURCE].
Draft a response with the likely answer, confidence level, source reference, and escalation path.
If the question involves legal, medical, leave, accommodations, compensation, or employee relations topics, flag for People review.
```

Human review gate: People Ops approves before employee response.

### Lifecycle Change Checklist

Use for transfers, manager changes, location changes, or role changes.

Prompt pattern:

```text
Use this lifecycle change request: [CHANGE_REQUEST].
Create a checklist covering HRIS updates, manager communication, compensation review, systems access, documentation, effective date, and employee-facing next steps.
Identify owners and due dates.
```

Human review gate: People Ops confirms approvals and sequencing.

### Offboarding Prep

Use only after offboarding is approved through the right internal process.

Prompt pattern:

```text
Use this approved offboarding context: [OFFBOARDING_CONTEXT].
Create an offboarding prep checklist with knowledge transfer, systems access, return of equipment, stakeholder communication, exit interview prompts, and final documentation.
Do not draft legal or termination language.
```

Human review gate: People Ops, manager, legal, or approved owner reviews before action.

## Manager Enablement

### 1:1 Guide Builder

Use to help managers run better recurring conversations.

Prompt pattern:

```text
Use these priorities and notes: [MANAGER_CONTEXT].
Create a 1:1 guide with discussion topics, blockers, follow-ups, coaching questions, and decisions needed.
Separate manager observations from employee-stated needs.
```

Human review gate: manager edits before use.

### Team Health Summary

Use monthly or quarterly to understand team patterns.

Prompt pattern:

```text
Use these aggregated team inputs: [TEAM_INPUTS].
Create a team health summary with themes, risks, bright spots, recommended manager actions, and questions for People review.
Avoid naming individuals unless the audience is approved to see that detail.
```

Human review gate: People partner reviews privacy and action framing.

### Difficult Conversation Prep

Use before sensitive manager conversations.

Prompt pattern:

```text
Use this conversation context: [CONTEXT].
Create a prep brief with objective, facts to verify, employee impact, policy considerations, risks, recommended questions, and follow-up plan.
Flag whether People should be present.
```

Human review gate: manager and People partner review before the conversation.

## Performance Enablement

### Performance Review Prep

Use during review cycles.

Prompt pattern:

```text
Use these goals, feedback notes, and examples: [PERFORMANCE_INPUTS].
Create a performance review prep summary with accomplishments, evidence, growth areas, open questions, and suggested manager prompts.
Separate evidence from interpretation.
```

Human review gate: manager owns final review language.

### Feedback Synthesis

Use to summarize 360 feedback or recurring feedback themes.

Prompt pattern:

```text
Use this feedback set: [FEEDBACK].
Synthesize themes, examples, contradictions, strengths, development areas, and coaching recommendations.
Do not overstate patterns from limited data.
```

Human review gate: manager or People partner validates tone and fairness.

### Calibration Packet

Use before performance calibration.

Prompt pattern:

```text
Use this performance context: [PERFORMANCE_CONTEXT].
Use this leveling guide: [LEVELING_GUIDE].
Create a calibration packet with level-aligned evidence, proposed rating rationale, risk flags, equity check prompts, and open questions.
```

Human review gate: manager and People partner review before calibration.

## Employee Development

### Growth Plan Builder

Use after a review, 1:1, or career conversation.

Prompt pattern:

```text
Use this employee context: [EMPLOYEE_CONTEXT].
Create a growth plan with development goals, skill gaps, milestones, resources, support needed, and manager follow-ups.
Make each milestone observable.
```

Human review gate: employee and manager co-own final plan.

### Career Pathing Companion

Use when an employee wants clarity on growth.

Prompt pattern:

```text
Use this current role context: [CURRENT_ROLE].
Use this leveling guide: [LEVELING_GUIDE].
Create a career pathing brief with current strengths, next-level expectations, gaps, suggested experiences, and questions for the employee-manager conversation.
```

Human review gate: manager and People partner validate level interpretation.

### Learning Plan Match

Use quarterly or after development planning.

Prompt pattern:

```text
Use this growth goal: [GROWTH_GOAL].
Use these available learning resources: [LEARNING_RESOURCES].
Recommend learning modules, projects, mentors, and measurable outcomes.
Prioritize practical work over generic content.
```

Human review gate: employee and manager choose final development actions.

## Internal Mobility

### Internal Candidate Profile

Use when an employee expresses mobility interest.

Prompt pattern:

```text
Use this employee profile: [EMPLOYEE_PROFILE].
Create an internal candidate profile with skills, achievements, interests, mobility constraints, potential role families, and open questions.
Keep sensitive performance details out unless approved.
```

Human review gate: employee reviews before sharing.

### Transfer Readiness Brief

Use before internal hiring-manager conversations.

Prompt pattern:

```text
Use this mobility context: [MOBILITY_CONTEXT].
Create a transfer readiness brief with evidence, readiness level, transition risks, manager considerations, and recommended next step.
```

Human review gate: employee, current manager, People partner, and receiving manager follow company mobility policy.

### Opportunity Match

Use to identify internal opportunities.

Prompt pattern:

```text
Use this employee profile: [EMPLOYEE_PROFILE].
Use these open internal opportunities: [OPEN_ROLES].
Recommend possible matches with rationale, readiness level, gaps, and suggested next action.
Do not promise eligibility or selection.
```

Human review gate: People or mobility owner validates process and eligibility.

## People Reporting

### Onboarding Health Dashboard

Use weekly for new hire cohorts.

Prompt pattern:

```text
Use this onboarding data: [ONBOARDING_DATA].
Create an onboarding health summary with completion status, missing setup, manager actions, new hire risks, and People Ops follow-ups.
Aggregate where possible.
```

Human review gate: People Ops reviews before sharing.

### Engagement Action Tracker

Use after survey cycles or team listening sessions.

Prompt pattern:

```text
Use these engagement themes: [ENGAGEMENT_INPUTS].
Create an action tracker with theme, action, owner, deadline, status, risk, and next update timing.
Separate employee sentiment themes from leadership interpretation.
```

Human review gate: People partner confirms privacy and action ownership.

### Attrition Theme Summary

Use quarterly or after approved exit analysis.

Prompt pattern:

```text
Use these approved exit and attrition inputs: [ATTRITION_INPUTS].
Create a privacy-safe attrition theme summary with patterns, avoidable risks, manager or process actions, and open questions.
Aggregate themes and avoid exposing identifiable personal details.
```

Human review gate: People leader reviews for privacy, fairness, and actionability.

## Review Gates

- Employee-facing communication: People or manager approval required.
- Performance and development: manager owns the final conversation.
- Policy, leave, accommodations, employee relations, compensation, and offboarding: People review required.
- Reporting: aggregate where possible and avoid raw notes.
- Internal mobility: employee consent and company process come first.
