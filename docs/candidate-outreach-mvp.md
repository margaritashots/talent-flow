# Candidate Outreach MVP

Date: 2026-05-06
Status: Draft
Decision source: `.claude/plans/decision-candidate-outreach-2026-05-06.md`

## Recommendation

Build a lean outreach campaign workflow for a founding recruiter: batch candidates, capture LinkedIn and recruiter-screen signals, generate one strong personalization nugget per person, draft email and LinkedIn InMail, review before sending, and track simple follow-up status.

This should feel like leverage for one recruiter, not a heavy CRM.

## User Goal

A founding recruiter should be able to say:

```text
I want to reach out to these candidates for this role. Make the messages warm, concise, credible, and include one specific thing from each candidate's public LinkedIn profile.
```

The system should return a reviewable outreach batch with candidate-specific email and InMail drafts.

## Design Principles

- Keep the recruiter in control before anything is sent.
- Personalize with one high-signal detail, not a long biography.
- Make the message feel researched without sounding invasive.
- Connect outreach to candidate-facing materials so interested candidates receive a clear next-step guide, not just a scheduling link.
- Optimize for batches of 10-50 candidates, not one-off drafting only.
- Treat email and LinkedIn InMail as different channels with different length and tone constraints.
- Track just enough status to prevent dropped follow-ups.
- Do not store private candidate data in committed project files.

## MVP Workflow

1. Select candidates from a role pipeline, saved search, CSV import, ATS export, or pasted list.
2. Attach role context: title, company pitch, hiring manager priorities, must-have capabilities, and reason the role matters now.
3. Pull or paste public LinkedIn context for each candidate.
4. Capture or import structured recruiter-screen signals when available.
5. Generate one personalization nugget per candidate from either LinkedIn context, recruiter-screen signals, or recruiter-provided notes.
6. Generate channel-specific drafts: one email and one LinkedIn InMail.
7. Show the recruiter a review table with candidates, nuggets, drafts, source labels, and warnings.
8. Let the recruiter edit copy directly before send or queue.
9. Send, queue, or export approved outreach.
10. Attach the right candidate-facing guide after a candidate responds or enters process.
11. Track outreach status and next follow-up date.

## Screens

### 1. Campaign Setup

Purpose: define the outreach batch.

Fields:

- Campaign name
- Role title
- Company or team pitch
- Candidate segment
- Hiring priority
- Outreach goal: first touch, follow-up, re-engage, nurture, referral-style intro
- Channels: email, LinkedIn InMail, or both
- Tone: warm, concise, technical, founder-style, executive, direct

### 2. Candidate Intake

Purpose: add candidates without overbuilding sourcing tooling.

Inputs:

- Paste candidates manually
- Upload CSV
- Import from saved pipeline later
- Add LinkedIn public profile URL
- Add email when available
- Add notes from recruiter review

Minimum candidate fields:

- Full name
- Current title
- Current company
- LinkedIn URL
- Email
- Target role fit notes
- Source

### 3. Recruiter Screen Signals

Purpose: make recruiter-screen data a structured part of the system, so outreach, routing, and follow-ups can use the same calibration signals.

Modes:

- Not screened yet
- Screen scheduled
- Screen completed
- Screen notes imported
- Screen not needed for outreach

Signal groups:

- Logistics: location, preferred contact, availability, work model constraints
- Experience: years, company, title, level signal, scope
- Technical depth: strongest languages, stack area, systems experience, ML domains
- Ownership: project leadership, architecture involvement, decision authority, guidance needed
- Motivation: reason for looking, interests, active interviewing, target teams
- Routing: role family, level recommendation, fit risks, next step

The system should allow a recruiter to fill this after a screen, import it from notes, or leave it blank for cold outreach.

### 4. Personalization Review

Purpose: make the unique detail visible before message generation or sending.

For each candidate, show:

- Suggested personalization nugget
- Evidence source: public LinkedIn profile, recruiter-screen signal, recruiter note, or mixed
- Confidence: high, medium, low
- Risk flag if the nugget feels generic, sensitive, stale, or overfamiliar
- Recruiter edit field

Good nuggets:

- Specific company experience relevant to the role
- Publicly listed domain expertise
- Recent public role change or promotion
- Relevant startup, scale-up, or founder exposure
- Public post, talk, project, or open-source work if role-relevant

Avoid:

- Sensitive protected-class information
- Personal life details
- Anything that implies private knowledge
- Flattery that feels generic
- Claims not supported by the public profile

### 5. Draft Review Table

Purpose: let a founding recruiter approve a batch quickly.

Columns:

- Candidate
- Personalization nugget
- Personalization source
- Email subject
- Email draft
- InMail draft
- Follow-up angle
- Status
- Warnings
- Approve / edit / skip

Batch actions:

- Regenerate selected drafts
- Shorten selected drafts
- Make selected drafts warmer
- Make selected drafts more direct
- Approve selected
- Export selected

### 6. Candidate Message Detail

Purpose: give deeper control when a candidate matters more.

Sections:

- Candidate summary
- LinkedIn-derived signals
- Recruiter-screen signals
- Role relevance
- Email draft
- InMail draft
- Follow-up draft
- Recruiter notes
- Send history

### 7. Follow-Up Tracker

Purpose: keep the workflow lean while preventing missed follow-ups.

Statuses:

- Not contacted
- Drafted
- Approved
- Sent
- Follow-up due
- Replied
- Interested
- Not now
- Declined
- Closed

Follow-up fields:

- Last contacted date
- Next follow-up date
- Last channel
- Next recommended action
- Response summary

### 8. Candidate-Facing Materials

Purpose: make every warm or interested candidate experience feel clear, prepared, and consistent.

Candidate-facing documents:

- Candidate guide: company, team, role, process, success outcomes, logistics.
- Interview prep guide: loop overview, focus areas, preparation guidance, evidence standard.
- Process and values guide: operating principles, how values show up in interviews, candidate commitments.

Recommended trigger:

- Send the candidate guide after a candidate expresses interest or books a recruiter screen.
- Send the interview prep guide when the first interview loop is confirmed.
- Send the process and values guide before panel interviews or when values/working style is a central evaluation area.

Related templates:

- `docs/candidate-facing/candidate-guide-template.md`
- `docs/candidate-facing/interview-prep-guide-template.md`
- `docs/candidate-facing/process-and-values-guide-template.md`

## Data Model

### Candidate

- `id`
- `full_name`
- `current_title`
- `current_company`
- `linkedin_url`
- `email`
- `source`
- `fit_notes`
- `created_at`
- `updated_at`

### OutreachCampaign

- `id`
- `name`
- `role_title`
- `company_pitch`
- `candidate_segment`
- `outreach_goal`
- `channels`
- `tone`
- `status`
- `created_at`
- `updated_at`

### PersonalizationNugget

- `id`
- `candidate_id`
- `campaign_id`
- `nugget_text`
- `public_evidence`
- `evidence_source_type`: linkedin, recruiter_screen, recruiter_note, mixed
- `evidence_source_id`
- `confidence`
- `risk_flags`
- `review_status`
- `edited_by_recruiter`

### RecruiterScreen

- `id`
- `candidate_id`
- `campaign_id`
- `role_family`: software_engineering, ml_engineering, ai_engineering, product_engineering, infrastructure_engineering
- `screen_status`
- `current_location`
- `preferred_locations`
- `preferred_phone`
- `preferred_email`
- `full_legal_name`
- `years_experience`
- `education`
- `current_scope`
- `level_signal`
- `company_title`
- `current_team_structure`
- `project_ownership_summary`
- `strongest_coding_languages`
- `strongest_scripting_languages`
- `strongest_stack_area`
- `ml_domains`
- `production_systems_experience`
- `end_to_end_ownership`
- `distributed_systems_experience`
- `api_product_experience`
- `technical_decision_authority`
- `motivators`
- `active_interviewing_status`
- `availability`
- `routing_notes`
- `fit_risks`
- `next_step`
- `source`: recruiter_screen, imported_notes, manual_entry
- `created_at`
- `updated_at`

### MessageDraft

- `id`
- `candidate_id`
- `campaign_id`
- `channel`
- `subject`
- `body`
- `follow_up_angle`
- `draft_status`
- `quality_flags`
- `created_at`
- `updated_at`

### OutreachEvent

- `id`
- `candidate_id`
- `campaign_id`
- `channel`
- `event_type`
- `event_date`
- `message_draft_id`
- `notes`

### FollowUpTask

- `id`
- `candidate_id`
- `campaign_id`
- `due_date`
- `recommended_channel`
- `recommended_angle`
- `status`
- `owner`

## AI Behavior Rules

### Personalization Nugget Rules

The system must:

- Use only public LinkedIn profile information or recruiter-provided notes.
- Produce exactly one primary nugget per candidate for the first draft.
- Prefer role-relevant details over impressive but unrelated details.
- Label low-confidence or generic nuggets for recruiter review.
- Explain why the nugget matters for the role.

The system must not:

- Infer protected characteristics.
- Mention personal details unrelated to the role.
- Pretend the recruiter has followed the candidate's work closely if that is not supported.
- Overstate the candidate's experience.
- Send without recruiter approval.

### Message Rules

Email:

- Default under 180 words.
- Include a clear subject line.
- Include one personalization line.
- Explain role relevance directly.
- End with a low-friction call to action.

LinkedIn InMail:

- Shorter than email by default.
- No dense company pitch.
- One clear reason for reaching out.
- One simple question at the end.

Follow-up:

- Add new context or a sharper angle.
- Do not repeat the original message with different wording only.
- Keep the tone respectful and easy to decline.

## Quality Checks

Before a message can be approved, check:

- Does it include one specific candidate signal?
- Is the signal supported by public LinkedIn data or recruiter notes?
- Is role relevance clear?
- Is the message concise?
- Does it avoid hype, false urgency, and generic recruiting language?
- Does it sound like a real founding recruiter wrote it?
- Is the call to action easy to answer?

## Example Inputs To Collect

When examples are available, add sanitized versions here or in ignored local working notes.

Screen examples needed:

- Existing dashboard or table formats the recruiter likes
- Candidate list layout examples
- Review queue examples
- Status tracker examples
- Any preferred compact card or spreadsheet-style flows

Outreach examples needed:

- Strong email the recruiter has sent before
- Strong LinkedIn InMail the recruiter has sent before
- Follow-up message that worked well
- Message that felt too generic or too salesy
- Preferred subject line patterns
- Preferred CTA patterns

Do not commit real candidate names, private emails, resumes, or sensitive notes. Use anonymized examples in reusable docs.

## Out Of Scope For MVP

- Full CRM replacement
- Fully automated sending without review
- Deep A/B testing
- Reply sentiment analysis
- Complex analytics dashboard
- Multi-recruiter permissions
- Automated scraping beyond permitted public-profile access or user-provided data

## Open Questions

- What is the default candidate batch size for a founding recruiter: 10, 25, or 50?
- Should LinkedIn InMail be generated first, or should email be the primary channel?
- What send controls are required before launch: review only, queue approval, or manual export?
- What tone should be the default for founder-stage technical recruiting?
- What existing screen format should anchor the review workflow?
- What outreach examples best represent the user's natural voice?

## Next Implementation Step

Use the user's sanitized screen and outreach examples to refine:

- Draft review table layout
- Candidate message detail layout
- Default email template
- Default LinkedIn InMail template
- Follow-up cadence and status rules

## User Outreach Voice Examples

These examples are derived from sanitized outreach patterns the recruiter has used. Keep real candidate names, private emails, and sensitive candidate details out of reusable project files.

### Observed Voice Pattern

The user's strongest outreach style is:

- Warm but direct
- Specific about the role and company
- Commercially credible, using traction or growth proof when relevant
- Clear about location, level, and constraints
- Practical about what makes someone a fit
- Low-friction in the call to action
- Comfortable using short bullets for must-have fit signals

Avoid making the voice overly polished, generic, or corporate. It should sound like a recruiter who knows the role, understands technical talent, and is trying to quickly determine mutual fit.

### First-Touch Email Pattern

Subject pattern:

```text
[Role] | [Company]
```

Structure:

1. Greeting using first name.
2. One candidate-specific reason for reaching out.
3. Short company and role context.
4. One sentence connecting the candidate's current background to the role.
5. Three concise fit bullets.
6. Location, level, and logistical constraints.
7. Short CTA.
8. Signature.

Reusable format:

```text
Hi [First Name],

I came across your profile and [specific, role-relevant observation from public LinkedIn profile].

I am hiring a [Role] at [Company], [short role context tied to business impact]. [Company proof point if useful].

Given your experience with [candidate-specific signal], I think this could be a strong match.

You'd be a great fit if you:
- [Fit signal 1]
- [Fit signal 2]
- [Fit signal 3]

This role is [location / level / work model / visa or constraint notes if relevant].

Interested in a quick intro?

Best,
[Recruiter Name]
```

### Follow-Up Pattern

The user's follow-up style works best when it does not just repeat the first message. It should add a sharper angle around timing, challenge, ownership, or impact.

Structure:

1. Short subject that references the role.
2. Quick timing check.
3. One direct question about current motivation or openness.
4. Reframe the role in one high-signal sentence.
5. Mention practical constraints or support if relevant.
6. End with a 15-20 minute CTA.

Reusable format:

```text
Still open to this [Role] role?

Hi [First Name],

Circling back in case the timing was not right. Are you feeling challenged where you are, or open to something with more [ownership / ambiguity / customer impact / technical scope]?

This is a [Role] embedded with [team/client/context], ideal for someone who wants to [ownership angle] and [impact angle].

[Level / location / visa / work model note if relevant].

Open to a 20-minute call?

Best,
[Recruiter Name]
```

### Short InMail Pattern

LinkedIn InMail should be shorter than email and should not carry the full company pitch. Lead with the candidate signal, role relevance, and one clean question.

Reusable format:

```text
Hi [First Name],

I noticed [specific LinkedIn-based signal]. I am hiring for a [Role] at [Company], focused on [short impact description].

This could be relevant if you are interested in [scope / ownership / startup pace / customer impact].

Worth a 15-minute intro?
```

### Messaging Angles That Fit The User's Flow

Use these as selectable angles in the campaign setup screen:

- Ownership: for candidates who appear to own ambiguous systems or projects end to end.
- Production AI: for candidates who have shipped LLM, GenAI, automation, or applied AI systems.
- Big Tech to startup scope: for candidates coming from larger organizations who may want faster iteration and broader ownership.
- Consulting or founder mindset: for candidates whose background suggests client-facing problem solving or zero-to-one work.
- Enterprise impact: for candidates motivated by deployed systems, measurable outcomes, and senior stakeholder visibility.
- Technical-business translation: for candidates who can explain tradeoffs to non-technical stakeholders.

### Quality Bar From Examples

A strong generated message should preserve these traits:

- One specific candidate signal appears in the first half of the message.
- The role pitch explains what the person would actually do.
- Company proof points are concrete and brief.
- Bullets are used only when they improve scanability.
- The CTA is short: `Interested?`, `Worth a 15-min intro?`, or `Open to a 20-minute call?`
- Follow-ups ask about motivation or timing instead of sounding like automated reminders.

### Template Variables Needed

Add these variables to the outreach workflow:

- `candidate_first_name`
- `candidate_current_title`
- `candidate_current_company`
- `candidate_open_to_work_signal`
- `candidate_personalization_nugget`
- `role_title`
- `company_name`
- `company_proof_point`
- `client_or_team_context`
- `role_impact_summary`
- `must_have_bullets`
- `location_requirement`
- `level_range`
- `work_model`
- `visa_support_note`
- `cta_length_minutes`
- `recruiter_signature`

## Recruiter Screen Format Examples

These examples are sanitized from recruiter screen formats the user has used. They should inform the candidate intake and calibration workflow, not become a storage location for real candidate records.

### Engineering Recruiter Screen Pattern

Purpose: capture enough technical and logistical signal to route a software engineering candidate to the right role family and level.

Core fields:

- Current location
- Preferred phone
- Preferred email
- Full legal name
- Total years of software engineering experience
- Scope
- Cross-company level, if applicable
- Company and title
- Current team structure
- Current project ownership
- Strongest coding language
- Strongest scripting language
- Strongest stack area: full stack, front end, back end, infrastructure

Technical calibration questions:

- What does a typical day or responsibility breakdown look like?
- Describe a recent project you led and your role in the design or architecture process.
- How involved are you in roadmapping, inception, design, and implementation?
- For technical decisions, where do you get approval?
- When do you typically get guidance?
- Do you have back-end distributed systems experience?
- Do you have experience building APIs, REST services, or product features?

Routing notes:

- Back-end distributed systems signal can support infrastructure or back-end alignment.
- API and product feature experience can support full-stack or product engineering alignment.
- Ownership, design involvement, and approval patterns help calibrate seniority and scope.

### ML Engineering Recruiter Screen Pattern

Purpose: separate applied ML engineering candidates from research-heavy, analytics-heavy, or SQL-only profiles, while capturing location, level, and motivators.

Core fields:

- Full legal name
- Preferred email
- Preferred phone
- Current location
- Preferred locations
- Former employee, intern, or contractor status, if relevant to the company process
- Total years of ML experience
- Education
- Company and title
- Cross-company level, if applicable
- Internal references, if relevant
- Prior interview history, if relevant
- Availability for next interview
- Actively interviewing companies
- Reason for looking and motivators

ML assessment questions:

- Give a high-level overview of the ML projects you focus on and your role.
- What areas of machine learning do you most often work with, such as ranking, computer vision, or NLP?
- Are you responsible for the end-to-end lifecycle of models: design, prototyping, deployment, and productionization?
- Which technologies and languages do you use?
- What percentage of time do you spend doing research versus development or applied work?
- What type of ML models are you building?
- Do you build distributed systems or microservices? What did they solve?
- What are you most interested in working on next?

ML calibration notes:

- Strong positive signals include end-to-end ownership, production deployment, applied ML systems, production code, and internal frameworks or abstractions.
- Python, C++, Java, Scala, PyTorch, and TensorFlow can be relevant depending on role context.
- SQL-only or analytics-only profiles may not match production ML engineering roles.
- Research-heavy candidates may need separate routing if the role is applied engineering rather than research.
- Scope notes should justify whether the candidate maps closer to senior, staff, or principal expectations.

### How Screen Formats Should Influence Outreach

The outreach workflow should not ask every screen question before first contact. Instead, it should use these formats to decide what candidate signals matter in the personalization nugget and follow-up angle.

For software engineering outreach, prioritize nuggets about:

- Ownership of ambiguous projects
- Architecture or design leadership
- Distributed systems or infrastructure depth
- API, product, or full-stack delivery
- Strong coding or scripting language alignment
- Scope that suggests seniority

For ML engineering outreach, prioritize nuggets about:

- End-to-end ML lifecycle ownership
- Productionized models or applied AI systems
- Ranking, CV, NLP, GenAI, or relevant ML domain depth
- Production coding beyond notebooks or SQL
- Distributed systems or ML platform work
- Applied impact over pure research, when the role requires deployment

### System Implication

Recruiter-screen signals should be part of the core system. They should live in the `RecruiterScreen` object and be available to outreach generation, candidate routing, follow-up planning, and later dashboard reporting.

Core signal fields:

- `role_family`: software_engineering, ml_engineering, ai_engineering, product_engineering, infrastructure_engineering
- `years_experience`
- `current_scope`
- `level_signal`
- `strongest_languages`
- `strongest_stack_area`
- `ml_domains`
- `production_systems_experience`
- `end_to_end_ownership`
- `distributed_systems_experience`
- `motivators`
- `location_preferences`
- `active_interviewing_status`
- `screen_notes_source`

### Outreach Personalization From Screen Signals

When screen notes are available, the system can generate stronger outreach by connecting the role to one of these signals:

- Current scope: `Your current work seems to sit close to the kind of end-to-end ownership this role needs.`
- Applied ML: `Your experience taking models beyond experimentation into production is directly relevant here.`
- Distributed systems: `The role needs someone comfortable with systems that hold up outside a prototype environment.`
- Technical-business translation: `This would suit someone who can make technical tradeoffs clear to business stakeholders.`
- Motivators: `If you are looking for more ownership and faster impact, this may be worth comparing against your current path.`

Do not present recruiter-screen notes as if they came from LinkedIn. The generated message should label whether the personalization source is public LinkedIn context, recruiter notes, or prior screen context.
