---
name: role-guides
description: >-
  Load the reviewed file for one role (roles/<slug>.md) and layer only what is
  unique to that role onto the core skills' outputs: what the role really is,
  adjacent roles, sourcing signals, common mistakes, how the loop should
  differ, role-unique exercises and red flags. Use when opening or running a
  search for a role that has a file. With no file, says so and falls back to
  the core skills. Never replaces them.
---

# role-guides

**When to use:** A recruiter is running one of the core skills for a role and wants what is specific to that role on top: the title that means something else elsewhere, the feeder roles that convert, the claims that need checking, the exercise that fits.

**When not to use:** Field knowledge shared across many roles in a field (the matching `domain-<field>-*` skill, such as domain-engineering-hardware); the intake, the bar, the screen, the loop or the work sample themselves (role-intake, role-requirements, interview-screen-guide, interview-loop-design, interview-work-sample-design); reading one candidate (candidate-assessment).

## Purpose

Core skills are role-neutral on purpose, so they miss what a specialist recruiter knows about one role: an "Account Executive" title with no quota, a feeder role that converts, an award claim with no basis behind it. Role files hold that knowledge, one reviewed file per role, built from books and studies. This skill loads the file and applies only its role-unique lines to the core skills' outputs. It never replaces a core skill and never improvises a guide when no file exists. Assistive only: humans set the bar, run the interviews and decide.

## Inputs

- **The role:** title, segment or level, and what the person will do (intake notes or a profile); the employment model.
- **The core skill being run** and its output with its version, if one exists: intake notes, requirements profile, screen guide, loop plan or work-sample spec.
- **The role files:** `skills/role-guides/roles/`, ignoring `_template.md`.
- Optional: a matching `domain-<field>-*` skill.

## Outputs

- **A role-file check:** the matched file and variant, or "no role file" and the fallback.
- **Role additions,** marked draft: each one names the core-skill output it changes and the role-file section it came from. No separate profile, guide or verdict.
- **Recruiter notes:** role-file lines that conflict with the profile or the team's ask, lines not used and why, items to confirm.

## Procedure

1. **Match on the work, not the title.** Compare what the person will do with each file's "What the role really is". A shared title or an argued overlap ("nursing is selling the care plan") is not a match; an agency "Account Executive" with no quota does not match the sales AE file. Name the variant the file lists (segment, level, motion), or mark it "to confirm". Use the file's examples and timings only for the variant they name; for another variant the core skill sets the numbers. If two files could fit, list both and ask the recruiter.
2. **No file: say so and fall back.** Write "No role file for <role>; using <core skills> as written." Run the core skills unchanged; a matching domain skill still loads with them. Never write a guide, red flags or probes from general knowledge, and never stretch a file to cover different work. Probes the team wants go into the core skill's output through that skill, as the team's own. If the role recurs, suggest a role file (see How to add a role file).
3. **Run the core skill first.** The role file changes a core output; it never produces one. With no core output yet, run the core skill, or mark the additions "pending <skill>". A changed core output becomes its next draft version, for everyone still in process.
4. **Take only what is unique to the role.** Skip any line the core skill already covers (open questions, anchors, independent ratings, the off-limits line) or that does not fit this variant. Route the rest:
   - **What the role really is, adjacent roles:** role-intake (questions that test the title and variant; where candidates come from); role-requirements (domain, background, which adjacent roles transfer, disagreements with the job description); candidate-sourcing (titles to include and exclude).
   - **Where to source and signals:** candidate-sourcing channels and terms; role-requirements signal tags; interview-screen-guide probes, follow-ups and good or thin evidence; points to verify with a former manager go to candidate-reference-check.
   - **What's commonly mistaken:** test the intake proxies and the profile against it; a match becomes a disagreement with the job description or an open question, never a silent edit.
   - **How the loop should differ:** interview-loop-design (which must-haves weigh most, how a round runs, panel prep).
   - **Role-unique questions or exercises:** interview-work-sample-design and the loop kits. The core skill still writes the task on invented material, the limit, the trial run, the instructions and the criteria.
   - **Red flags:** thin evidence in the screen guide and weak anchors in the loop, probed the same way for every candidate.
5. **Keep the core rules.** A role-file line never adds a must-have or knockout on its own, never overrides a confirmed profile, and never changes questions for one candidate. If a line conflicts with the profile or a hiring-team request, this skill adds nothing for that line: put both views in the notes, and any change goes through role-requirements; the profile stands until whoever owns the bar decides.
6. **Probe, don't judge.** A red flag or missing signal is something to ask about, never a reject. A claim with no basis (an award, a headline attainment figure) is "claimed" until the candidate gives the basis or a former manager confirms it. Not yet asked is "to confirm"; asked and unable to answer is thin evidence, still not a reject.
7. **Use the file's verification limits as written.** If someone suggests a document the file rules out (pay records, commission statements, internal exports), decline and use the file's alternative in plain units. Quota, closed amount, basis and rank are performance measures; commission amounts and rates are pay history.
8. **Domain and role together.** Load the domain skill for field-wide knowledge and the role file for role-unique lines. Where they disagree, note both; neither overrides the profile.
9. **Off-limits line,** in every output, including the no-file line: ask only about the job; never about protected characteristics (age, family, health, religion, origin and similar) or pay history. Rules vary by location; check local law.
10. **Self-check and hand off.** Every addition traces to a role-file line and lands in a named core output; nothing repeats the core skill; nothing new is a gate without the team; the fallback is stated when there is no file.

## Output format

```
DRAFT · Role guide applied: <role> · role file <slug>, variant <...> | no role file · to <core outputs, versions | pending <skill>>
<core output section>: <change> (role file: <section>)
Not used: <lines a reader might expect to apply>: <why> · ...
Recruiter notes: <conflicts, questions for the team, items to confirm>
Off-limits: <step 9 line>
```

With no file: `No role file for <role>; using <core skills> as written. Suggest a role file if the role recurs.` Then any recruiter notes and the off-limits line.

## How to add a role file

1. Copy `roles/_template.md` to `roles/<slug>.md`, slug field first (`sales-account-executive`). Fill every section; delete the authoring comment.
2. Cut any line that would still be true for most other roles. Keep it under about 80 lines, with examples from the Fernvale story, or from Northwind Devices (fictional wearables maker) for hardware roles.
3. Sources: books and peer-reviewed studies only, each verified at source (title, authors, year and the claim the line uses it for) and added to `docs/SOURCES.md`. A published technical standard may be cited in the role file alone, for what it covers. No web pages, blogs, podcasts, forums or government guides; no pay numbers or market-rate claims; no legal advice beyond the local-law line.
4. Dry-run the file with this skill on a synthetic case, then submit one role per PR after the pilot.

## Worked synthetic example

**Search (synthetic):** Mid-market Account Executive at Fernvale (fictional B2B payroll software), run by Ridgeway Talent (fictional), profile v2, loop v1 and work-sample spec v1 (a mock discovery call with an invented CFO). Role file `sales-account-executive.md`, variant mid-market.

```
DRAFT · Role guide applied: Mid-market AE, Fernvale · role file sales-account-executive, variant mid-market · to profile v2, screen guide, loop v1, spec v1
Profile v2: no change. "Payroll specifically" stays not required and "sold to finance or HR buyers" stays High
  (role file: Where to source, match the sale, not the product category)
Screen topic 1, follow-up: "How was that deal sourced: inbound, a lead from someone else, or your own outreach?";
  thin: attainment without quota, closed amount, measurement basis or rank (role file: Red flags)
Loop v2 draft, round 2 (60 min): open 5 · discovery and short demo 15 · candidate self-assessment and two coaching
  adjustments 5 · rerun of the last 5 minutes 5 · debrief 5 · forecast, slot and questions as in v1
  (role file: How the loop should differ)
  Then a 15-minute written recap from fixed call notes; candidate total 150 to 165 min (role file: Role-unique exercises)
Spec v2 draft: the rerun also shows "works well with a hands-on manager" (Medium); the recap shows deal control
  under "runs own discovery and forecast". Trial pending: rerun with an AE who did not write it.
  Weak: agrees with the coaching, then repeats the same pitch | Strong: changes the named behavior on the rerun
Rounds 1 and 3: weight discovery depth and multi-stakeholder navigation above objection handling
  (role file: How the loop should differ)
Not used: single first rep (Fernvale has a team) · product-led motion (Fernvale is sales-led) · inherited books (a new segment)
  · agency title confusion (sourcing only)
Recruiter notes: President's Club on a resume counts as claimed until the quota basis and rank are confirmed with
  the manager who set the quota. If anyone asks for commission statements or CRM leaderboards, decline; ask
  quota, closed amount, basis and rank instead.
Off-limits: ask only about the job; nothing on age, family, health, religion, origin and similar, or pay history.
  Rules vary by location; check local law.
```

**Recruiter notes:** the role file changed how round 2 runs and what it scores, not the must-haves. The role-play rerun is new evidence for a must-have the profile already had, so no gate was added. The spec needs a new trial run before any candidate sees it.

## Failure modes / edge cases

- Improvising a guide for a role with no file, or stretching a near-neighbor file to cover different work.
- Matching on title alone, such as an agency client-services "AE" with no quota.
- Pasting the whole role file into the profile, so generic lines crowd out the team's own must-haves.
- Turning a red flag into a knockout, or an unverified claim into a fact.
- A role-file line silently overriding a confirmed profile or a core-skill rule.
- A role file that drifts toward lines true of any role, or cites sources no one checked.

## Forever don'ts

- Never contact, advance or reject a candidate, or set pay or pass marks, from this skill.
- Never improvise a role guide at run time; no file means the core skills only.
- Never add a must-have, knockout or red flag as a gate without the hiring team.
- Never ask for pay documents, commission statements or internal sales exports, or about pay history or protected characteristics.
- Synthetic examples only; no real candidate, company or client names, and no pay figures.

## Provenance

Built on the books and studies in `docs/SOURCES.md`; role files researched over several passes and reviewed before release; tested on synthetic cases; not yet run by an operator on a live search; QUALITY_BAR; not a bulk AI pack.
