# recruiting-skills

Public Agent Skills for recruiting operators.

This repo starts nearly empty on purpose. v0 ships the layout convention and the quality gate only. Skills land one at a time after they are operator-vetted or adapted from a named strong reference (with attribution). Bulk AI packs do not ship here.

Skills **augment** recruiters. They do not hire, reject, or screen "for you." Anything that looks like a score, rank, or flag is an assistive draft for human review. Outreach is drafted for a human to send; never auto-sent.

This repo is **not** locked to any one ATS, recruiting product, or employment model (agency, contract, in-house). Playbooks should work on a LinkedIn / generic ATS hiring pipeline.

## Layout

```
skills/<skill-name>/SKILL.md
```

Each skill is one folder with one `SKILL.md`: YAML frontmatter (`name`, `description`) followed by a markdown body. Same tree works in Cursor and Claude Agent Skills environments. Point your agent at `skills/`, or copy the folders you want into your own skills directory.

Convention inspired by [mattpocock/skills](https://github.com/mattpocock/skills) (layout only).

## Naming

Skill names run from least specific to most specific, so a sorted list groups related skills together. The full rule, which applies to any skill we write, is in [`docs/SKILL_NAMING.md`](docs/SKILL_NAMING.md). In this repo:

```
candidate-assessment
candidate-interview-brief
candidate-offer
candidate-outreach
candidate-ranking
candidate-reference-check
candidate-slate-review
candidate-sourcing
domain-engineering-hardware
hiring-retrospective
interview-debrief
interview-feedback
interview-loop-design
interview-screen-guide
interview-transcript-review
interview-work-sample-design
role-guides
role-intake
role-job-description
role-requirements
```

- **Core skills** (`role-*`, `candidate-*`) are `<subject>-<task>` and role-neutral.
- **Domain skills** (`domain-<field>-<area>`) hold field-specific knowledge a core skill loads when one matches.
- **Role guides** (`role-guides`) hold one reviewed file per role, with only what is unique to that role.

## Skills

- [`candidate-assessment`](skills/candidate-assessment/SKILL.md): Read one candidate against a role-requirements profile from any amount of evidence: per-axis reads, an authenticity call, and a verdict with its confidence.
- [`candidate-interview-brief`](skills/candidate-interview-brief/SKILL.md): Write a one-screen, shareable brief for the next interviewer from a candidate-assessment read and the screen: who the candidate is, evidence against each must-have, what's already covered, what to pressure-test, and logistics.
- [`candidate-offer`](skills/candidate-offer/SKILL.md): Take one finalist from the decision to offer to their answer: pre-close what they need and what has changed, check the draft offer against what was agreed and approved, plan the call, prepare for asks and counteroffers without pressure or bluffs, and record the outcome. A person makes the call and sends the offer.
- [`candidate-outreach`](skills/candidate-outreach/SKILL.md): Draft one cold outreach (initial + follow-up) for one candidate, for a human to review and send, or decide not to contact them.
- [`candidate-ranking`](skills/candidate-ranking/SKILL.md): Rank candidates for one role into a short slate for the person who decides: engagement gates first, then fit, track record, vetting and location in strict order, each rank with a reason, a risk and a confidence.
- [`candidate-reference-check`](skills/candidate-reference-check/SKILL.md): Plan, run and write up reference checks on one finalist, with the candidate's agreement: referees who saw the work, the same job-related questions for each, tied to the must-haves and open questions, and notes that keep quotes apart from the checker's read and mark doubts "to confirm". No verdict.
- [`candidate-slate-review`](skills/candidate-slate-review/SKILL.md): Review a slate already presented when anything changes, candidate side first: keep, watch or pull submission for each person, with why-fit notes and short updates drafted for a human to send.
- [`candidate-sourcing`](skills/candidate-sourcing/SKILL.md): Plan where one role's candidates are and how to find them: evidence to search for, ranked channels with past applicants first, a market map, broad and narrow search strings, calibration with the hiring manager and stop rules, ending in a short unranked prospect list with each must-have marked seen or to confirm.
- [`domain-engineering-hardware`](skills/domain-engineering-hardware/SKILL.md): Field knowledge for hardware engineering searches: transfer rules, ownership cues and inflation signals. Loads with the core skills.
- [`hiring-retrospective`](skills/hiring-retrospective/SKILL.md): Blameless retro of a finished or stalled search: requirements against the hire and the interviewed set, interview signal, funnel and timeline, with at most 3 suggestions.
- [`interview-debrief`](skills/interview-debrief/SKILL.md): Prepare, run and write up the hiring team's debrief on one candidate after the loop: independent written feedback checked first, a per-must-have evidence grid, discussion by must-have with the largest splits first, and the named decision maker's decision, gaps, dissent and next steps.
- [`interview-feedback`](skills/interview-feedback/SKILL.md): Turn notes or a transcript from one interview into paste-ready feedback: evidence per requirement, concerns tied to quotes, next-round topics, and a check of the writer's own rating against the evidence.
- [`interview-loop-design`](skills/interview-loop-design/SKILL.md): Design one role's interview loop after the recruiter screen: rounds, which interviewer assesses each must-have (at least one, at most about two), and per-interviewer questions, planned follow-ups and weak, adequate and strong anchors written before any interview.
- [`interview-screen-guide`](skills/interview-screen-guide/SKILL.md): Before a recruiter screen, turn the role's must-haves into a guide: logistics first, then one topic per must-have with an open probe, planned follow-ups and what good evidence sounds like. Topics, not a script.
- [`interview-transcript-review`](skills/interview-transcript-review/SKILL.md): Extract the evidence from one screen or interview transcript against a role-requirements profile: what was shown, claimed or never asked, and how the interview was run. No verdict.
- [`interview-work-sample-design`](skills/interview-work-sample-design/SKILL.md): Design one role's work sample (take-home, live exercise or past-work walkthrough) for 1 to 3 must-haves: a task on invented or public data, a tested time limit, written instructions and weak, adequate and strong review criteria, fixed before any candidate sees it.
- [`role-guides`](skills/role-guides/SKILL.md): Load one role's reviewed file and layer only what is unique to that role (title traps, feeder roles, signals to verify, how the loop differs, role-unique exercises and red flags) onto the core skills; with no file, say so and use the core skills as written.
- [`role-intake`](skills/role-intake/SKILL.md): Question guide for the recruiter's kickoff meeting with the hiring manager on one new role, ending in structured intake notes: outcomes, owned problems, the work behind each requirement, genuine knockouts, decision makers, timing and open items. Notes only; the bar stays with role-requirements.
- [`role-job-description`](skills/role-job-description/SKILL.md): Write a public job description from a role-requirements profile: the work and outcomes first, a short required list that traces to the profile, and only the sections the inputs support.
- [`role-requirements`](skills/role-requirements/SKILL.md): Break a role into mission, outcomes and a tiered requirements profile, with knockouts and open questions, before reading candidates; update it as confirmed feedback arrives.

## Hard rules

- Human in the loop: assistive drafts only; never hire/reject/"screen for you"
- Never auto-send outreach, LinkedIn DMs, or email
- Synthetic examples only (no real candidate PII, live profile URLs, pipeline UUIDs, or named-client exemplars)
- No production scoring internals or "how to game" a rank
- No em-dashes

## Docs

- [`docs/QUALITY_BAR.md`](docs/QUALITY_BAR.md): what a skill must contain before it lands here
- [`docs/SKILL_NAMING.md`](docs/SKILL_NAMING.md): how skills are named
- [`docs/SOURCES.md`](docs/SOURCES.md): books and major studies the skills draw on

## Adding a skill

1. Write `skills/<name>/SKILL.md` against `docs/QUALITY_BAR.md`
2. Cite provenance: original operator procedure (with how it was vetted) **or** explicit fork/adapt from a named reference
3. Open a PR with one skill (or a tiny related set). Prefer tiny.

## License

Copyright (c) 2026 Pairwise. Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE).

You may use, share and adapt these skills, including at work and for commercial purposes, if you:

- **Credit Pairwise:** `recruiting-skills by Pairwise (https://github.com/Pairwise-Technologies/recruiting-skills), CC BY-SA 4.0`, and say if you changed anything.
- **Share alike:** release adapted versions under CC BY-SA 4.0 (or a compatible license), so they stay open.

Contributions to this repo are accepted under the same license.

**Trademarks:** the license covers the content only. It grants no rights to the Pairwise name or logo. Do not use them to suggest that a copy or adaptation comes from, or is endorsed by, Pairwise.
