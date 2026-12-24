# Role guide: Mechanical design engineer and CAD designer

Assistive only; never contact candidates, set comp or pass marks, use protected-characteristic signals, or give legal advice (check local law before asking about past pay). Boundary: `role-guides` covers what is unique to one role; shared field knowledge lives in the matching domain skill.

## What the role really is
- Split the seat at intake: a **Mechanical Design Engineer (ME)** owns engineering decisions embedded in geometry (first-principles mechanics, material and process selection, GD&T datum strategy, tolerance stack-ups, DFMA, and validation; Boothroyd, Dewhurst, & Knight, 2011), while a **CAD Designer / Mechanical Drafter** translates engineering intent into parametric 3D models, clean assemblies, ASME Y14.5-2018 (R2024) or ISO 1101:2017 drawings, BOMs, and PDM/PLM releases. Different pools, different levels.
- Major ME variants do not swap cleanly: consumer/electromechanical product design, precision/optomechanical (kinematic mounts, flexures, athermalization; Yoder & Vukobratovich, 2015), medical device (design controls under 21 CFR Part 820 QMSR incorporating ISO 13485:2016; FDA, 2026), and building HVAC/MEP (which requires PE licensure, unlike most product-design ME seats).
- Title confusion: "Packaging Engineer" covers both electronic/mechanical packaging (PCB enclosures, thermal paths, EMI, shock/vibration) and transit/sterile-barrier packaging (cartons, drop testing, sterile barriers). Never post the bare title.

## Adjacent and alternative roles
- Manufacturing or tooling engineers who own fixture design, mold/die modifications, and tolerance negotiation convert well into product ME seats; probe clean-sheet architecture ownership.
- Industrial designers can bridge into early-stage enclosure CAD or surfacing, but usually need ramp time on structural stack-ups, fasteners, and manufacturing drawings.
- FEA/simulation analysts and sustaining/ECO engineers can convert into design ME seats; probe whether they have originated a part architecture and balanced manufacturability rather than only revising or thickening existing geometry.
- Toolmakers, machinists, and mechanical technicians with parametric modeling fluency often convert strongly into CAD Designer seats because they catch unmachinable features and unrealistic tolerances early.

## Where to source and the signals that matter
- Production-shipped milestones beat polished renders: look for EVT/DVT/PVT builds, T0/T1/T2 mold trials, First Article Inspection verifying production processes via the first production part (SAE AS9102C, 2023), and PPAP approving manufacturing processes for repeat production (AIAG, 2006).
- PDM/PLM release literacy (check-in/check-out, revision vs. version control, ECR/ECO workflows, structured BOMs) separates production-ready CAD designers and MEs from desktop-folder prototypers.
- Credential calibration: entry-level CAD certificates are over-indexed; expert-level CAD exams signal modeling fluency for CAD designers (not ME judgment), while ASME GDTP certification (ASME Y14.5.2-2017) is a positive signal for senior CAD designers and drawing checkers, never a hard filter.
- Early-career hands-on builds (such as student vehicle or robotics fabrication teams) are useful only when the candidate owned a subsystem through machining, assembly, and failure debugging.

## What's commonly mistaken
- Writing one requisition for both seats: hiring a CAD designer at a drafter level while expecting ME-level stack-ups and vendor DFM, or paying for a senior ME to spend most of their week detailing drawings.
- Requiring Model-Based Definition / 3D PMI (ASME Y14.41-2026) as a hard filter when the team and supply chain still inspect and quote from 2D drawings.
- Penalizing candidates from NDA- or export-controlled environments for lacking a public CAD portfolio; use sanitized sketches or live exercises instead.
- Over-filtering on one specific CAD package for MEs (parametric intent transfers faster than manufacturing intuition) while under-weighting tool fluency for fast-ramp CAD designer seats.
- Treating onsite hardware access, contract length, and start date as late-stage details: engagement shape filters out much of the hands-on ME pool (whereas file-only CAD detailing or surfacing seats can be remote), and start dates can trail offers by weeks of onboarding.

## How the loop should differ
- Put engagement shape (onsite/lab presence, full-time vs. contract length, and realistic start date) in the first screen.
- Run distinct technical loops for the two seats: test MEs on first-principles mechanics, DFM tradeoffs, and physical failure analysis; test CAD designers on issued multi-sheet drawings, GD&T redlining, and parametric design intent.
- Keep work samples short (30-45 minutes for a drawing redline; 1-2 hours max in-loop) using a sample part, never live production work; pay for any longer project.
- Grade live CAD builds on feature-tree organization, datum logic, and clean regeneration under a late dimension change, not click speed.

## Role-unique questions or exercises
- **Seeded-error drawing redline (CAD Designer or ME, 30-45 min):** hand over a multi-sheet drawing with deliberate ASME Y14.5-2018 (R2024) defects (ambiguous datums, over-constrained dimensions, impossible machining callouts, missing material/finish notes) and ask the candidate to mark up every release blocker.
- **Physical part or fracture teardown (ME, 20-30 min):** put an everyday assembly or failed shop bracket in the candidate's hand and ask how it was made (parting lines, draft, gate marks, fastener bosses), why it failed, and what drawing change prevents recurrence (Boothroyd, Dewhurst, & Knight, 2011).
- **Hand-calc and stack-up sheet (ME, 30 min):** give a short worst-case vs. RSS tolerance stack-up, thermal-expansion fit, or bolted-joint stiffness problem without CAD or FEA to verify first-principles intuition.
- **Parametric regeneration test (CAD Designer, 30-45 min):** model a simple bracket with functional datums, then change two driving dimensions mid-session to see whether the model updates cleanly without broken references.
- **Example (Fernvale, fictional hardware maker):** hiring a split pair (one product ME and one CAD Designer) for an injection-molded sensor housing. Screen onsite lab fit and start date first; run the ME through a cracked-housing teardown and thermal/tolerance stack-up, and run the CAD Designer through a seeded-error 2D housing drawing redline and a regeneration test after shifting a mounting-boss spacing.

## Red flags
- Shows only glossy 3D renders or concept models with no issued 2D drawings, tolerance stack-ups, or shipped tooling revisions.
- Cannot explain why a datum scheme was chosen, or calls out tight tolerances everywhere without linking them to function, inspection method, or cost.
- Treats CAD as a desktop-folder workflow (local copies, overwritten filenames) with no revision or ECO discipline.
- Designs geometry that ignores manufacturing physics (missing draft, uniform-wall violations, unmachinable internal sharp corners, inaccessible fastener tool clearance) and blames the shop floor.
- For ME seats: relies on FEA color plots without hand-calc sanity checks, boundary-condition justification, or physical validation.

## Sources
- Books and standards (for `docs/SOURCES.md`): ASME, *ASME Y14.5-2018 (R2024): Dimensioning and Tolerancing* (2018, reaffirmed 2024); ISO, *ISO 1101:2017: Geometrical product specifications (GPS) - Geometrical tolerancing - Tolerances of form, orientation, location and run-out* (2017); ASME, *ASME Y14.41-2026: Digital Product Definition Data Practices* (2026); ASME, *ASME Y14.5.2-2017: Certification of Geometric Dimensioning and Tolerancing Professionals* (2017); SAE International, *AS9102C: Aerospace Series - First Article Inspection Requirements* (2023); AIAG, *Production Part Approval Process (PPAP)*, 4th ed. (2006); U.S. Food and Drug Administration, *Quality Management System Regulation (QMSR)*, 21 CFR Part 820 incorporating ISO 13485:2016 (effective 2026); Geoffrey Boothroyd, Peter Dewhurst, and Winston A. Knight, *Product Design for Manufacture and Assembly*, 3rd ed. (2011); Paul R. Yoder, Jr. and Daniel Vukobratovich, *Opto-Mechanical Systems Design*, 4th ed. (2015).
