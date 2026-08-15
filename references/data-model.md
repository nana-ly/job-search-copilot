# Local job-search data model

Use Markdown, CSV, or JSON. Keep stable IDs so facts can be reused across variants.

## Candidate profile

Target roles, locations, seniority, constraints, education/employment facts, verified skills, links, contact fields, preferences, and red lines.

## Project fact bank

Store `project_id`, name, type, dates, status, problem, intended user, personal ownership, collaborators, architecture, end-to-end flow, technologies actually used, decisions, alternatives, tradeoffs, failures, evaluation, metric provenance, evidence paths, verified bullets, interview questions, evidence level, and last verified date.

## JD dossier

Store `job_id`, company, title, source URL, location, capture date, raw JD snapshot, must-haves, preferences, responsibilities, keywords, evidence mapping, gaps, verdict, selected resume variant, study topics, and open questions.

## Application record

Store `application_id`, `job_id`, channel, referral, saved/applied dates, status, next action/date, submitted document versions and answers, compensation range, contacts, interviews, feedback, outcome, and lessons.

Statuses: saved, researching, tailoring, ready, applied, assessment, interview, offer, rejected, withdrawn, archived.

