---
name: candidate-interview-brief
description: >-
  Write a one-screen brief on one candidate for the next interviewer (a
  hiring manager, panel or client), built from the assessment and the screen:
  who they are, why they are interested, evidence against each must-have,
  what was already covered, what to pressure-test, and logistics. Shareable
  by default: leaves out internal notes, comp, immigration details and
  others' opinions unless the sender asks for them. Use before a hiring-team
  or client interview. Works for any role. Not for the fit verdict itself
  (use candidate-assessment).
---

# candidate-interview-brief

**When to use:** A candidate is about to meet the hiring team or a client, and the interviewer needs a short, shareable brief so the interview builds on the screen instead of repeating it.

**When not to use:** Deciding whether the candidate should move forward (candidate-assessment); ordering several candidates (candidate-ranking); a debrief of one transcript (interview-transcript-review); feedback on an interview (interview-feedback); status updates on a slate already presented (candidate-slate-review); outreach (candidate-outreach); an interview script (for a recruiter screen, use interview-screen-guide; for the interviews after the screen, use interview-loop-design).

## Purpose

Interviewers often walk in with only a resume, so they re-ask what the screen settled and miss what it left open. This brief hands them the evidence, the open items and the logistics on one screen, without anything internal. Assistive only: it is a draft for the recruiter or relationship owner to check and send; it recommends no hire or reject.

## Inputs

- **The screen notes or transcript,** and a **candidate-assessment read** if there is one. With a transcript, run interview-transcript-review first and use its debrief. With notes only and no assessment, work from the notes and say the brief rests on one source.
- **The role-requirements profile,** with which items are confirmed must-haves and which are preferred or still draft.
- **Confirmed role terms and logistics:** location or on-site days, start window, interview format, employment type.
- **What the interviewer already has:** the resume version they hold, and any notes or comments already shared with them.
- Optional: the stage plan (which rounds remain); what the sender wants included beyond the defaults.

## Outputs

- **One brief** in eight short sections (format below), marked draft until a human approves it.
- **Notes for the sender only:** what was left out and why; anything the reader may need to hear another way (a resume that is out of date, a tight deadline, a promise the candidate was given that is not a confirmed term), each as one plain line.

## Procedure

1. **Check what the reader already has.** Name the resume version and notes already shared. Where the brief would correct them (an old title, say), flag it by default: "Resume says X; current is Y." The sender decides whether to tell the reader or put the correction in the brief.
2. **Filter for the reader.** Share what the candidate agreed may be shared with this reader; if that is unknown, share work evidence and flag it to confirm. By default, leave out internal notes and ratings, comp or rate, internal contact details, other interviewers' names or opinions, visa type or immigration details, other employers' processes or offers, and any scoring internals. Include any of these when the sender asks. When unsure, leave it out and list it.
3. **Write the eight sections, one screen total:**
   1. **Who:** current role, years, the one or two pieces of work closest to this role.
   2. **Why interested:** what the candidate said draws them to this role.
   3. **Stage:** where they are in this process and which rounds remain. Nothing about other processes.
   4. **Work eligibility:** one line: "Meets the role's stated requirement: yes / to confirm."
   5. **Evidence vs must-haves:** one line per confirmed must-have with its basis: verified (walked through in specific detail), claimed, or not asked. Show the basis only, never a read (Ideal, Strong). Preferred items appear as "nice to have" or not at all, never as a gap. Mark the profile draft if it is; a must-have the team has not confirmed is listed as "draft item", with no basis.
   6. **Already covered:** topics the screen settled, so the interviewer can skip them.
   7. **What to pressure-test:** 2-3 topics, each tied to an Unverified or Gap read, or a must-have not asked. Topics, not questions.
   8. **Logistics and terms:** availability, location stance, start window and terms exactly as confirmed. Never state a duration, conversion or pay the role does not confirm.
4. **Check the brief against the sources.** Every fact traces to the assessment, the screen or the confirmed terms. A field with no source reads "to confirm"; never fill it.
5. **Hand it to the sender** with the notes for the sender, as plain short lines that read well on a phone, and stop. If asked to send it, decline: a human approves and sends. If asked to include everything, say it will run past one screen, then include it.

## Output format

```
DRAFT · Brief: <candidate label> · <interview type> · <date>
Reader has: <resume version>; <notes already shared, or none>
1. Who: ...
2. Why interested: ...
3. Stage: ...
4. Work eligibility: meets the stated requirement: <yes / to confirm>
5. Evidence: <must-have>: <evidence> (<verified / claimed / not asked>)
6. Already covered: ...
7. Pressure-test: <2-3 topics>
8. Logistics: ...
```

Then, separately and never inside the brief: `Sender notes:` lines.

## Worked synthetic example

**Candidate (synthetic):** Dana Whitfield, before a hiring-manager interview for the Fernvale mid-market Account Executive profile (fictional). The hiring manager already has the resume dated 1 November, which says "Account Executive"; LinkedIn says "Senior AE, Mid-Market" since 2024, and the screen did not settle it.

```
DRAFT · Brief: Dana Whitfield · hiring-manager interview · 12 Nov
Reader has: resume dated 1 Nov; no notes
1. Who: about 4 years selling payroll software to finance and HR leads.
2. Why interested: wants longer mid-market cycles and a larger territory.
3. Stage: passed the recruiter screen; hiring-manager round next, then a panel.
4. Work eligibility: meets the stated requirement: yes
5. Evidence: discovery with finance buyers: first-call process (verified).
   Closed deals as the named seller: "142% of quota", no baseline (claimed).
   Mid-market cycle length: (not asked).
6. Already covered: first-call process, reasons for leaving, San Jose hybrid days.
7. Pressure-test: two deals closed alone, start to signature; running a
   90-day mid-market cycle; when their title changed.
8. Logistics: hybrid 2 days in San Jose, start in about 4 weeks.
```

**Sender notes:** Resume says Account Executive; LinkedIn says Senior AE, Mid-Market since 2024; not settled in the screen, so left to the pressure-test. Left out: their comp ask, the recruiter's "seems sharp" note and a competing offer they mentioned. If the offer deadline is tight, tell the hiring manager yourself, with the candidate's agreement.

## Failure modes / edge cases

- Comp, internal ratings or recruiter notes slipping in when the sender did not ask for them.
- Sharing screen details the candidate did not agree to share with this reader.
- Silently correcting or contradicting a note the interviewer already received.
- Listing a preferred or draft item as a gap.
- Turning pressure-test topics into a scripted interview.
- Showing a read (Strong, Ideal) in the brief, or calling claimed evidence verified.

## Forever don'ts

- Never send the brief, or contact the candidate or interviewer, from this skill.
- Never invent motivation, availability or terms; write "to confirm".
- No numeric scores; no production scoring internals.
- Synthetic examples only; no real candidate or client names.

## Provenance

From a recruiting operator's pre-interview brief (build on what the interviewer already holds, evidence vs must-haves, covered vs open, shareable by default), generalized to any role and employment model; not yet run end to end by an operator in this standalone form; the evidence step reuses interview-transcript-review and candidate-assessment's read scale; QUALITY_BAR; not a bulk AI pack.
