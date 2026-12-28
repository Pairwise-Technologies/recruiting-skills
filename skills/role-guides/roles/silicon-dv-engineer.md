# Role guide: Silicon design verification engineer

Assistive only; never contact candidates, set comp or pass marks, use protected-characteristic signals, or give legal advice (check local law before asking about past pay or export-control access). Boundary: `role-guides` covers what is unique to one role; shared field knowledge lives in the matching domain skill.

## What the role really is
- Pre-silicon Silicon Design Verification (DV) engineers verify that ASIC, SoC, IP, or FPGA RTL meets its spec before tapeout, writing verification plans, SystemVerilog/UVM environments (IEEE Std 1800-2023; IEEE Std 1800.2-2020), assertions, and coverage, then debugging failures and closing coverage. Debug is the largest share of DV time (47% in the 2024 IC/ASIC study; Foster, 2025).
- Verification is often the largest team on a chip: peak headcount averages ~1:1 with RTL designers and reaches 5:1 in processor segments (Foster, 2022, 2025).
- Variants do not swap cleanly: **IP/block DV** (UVM constrained-random and assertions), **subsystem/SoC DV** (integration, interrupts, clocks/resets, power domains, C processor tests, and Portable Test and Stimulus; Accellera PSS 3.0, 2024), **formal verification** (automated formal apps like connectivity/register checks vs. deep proofs on arbiters/cache protocols; Seligman, Schubert, & Kiran Kumar, 2023), **emulation/FPGA prototyping**, **mixed-signal/AMS DV**, and **low-power/UPF DV**.
- Title confusion: separate pre-silicon DV from **Physical Verification** (DRC/LVS/STA layout signoff), **Post-Silicon Validation** (lab bring-up on returned silicon), **DFT** (scan/BIST/ATPG), and **RTL Design**.
- Engagement shape: scoped contract and part-time/hourly DV support exists alongside full-time roles; onsite and restricted-access rules narrow the pool.

## Adjacent and alternative roles
- **RTL Design Engineers** convert well on microarchitecture and debug; probe SystemVerilog OOP, constrained-random stimulus, UVM components, and coverage closure beyond directed unit tests (Spear & Tumbush, 2012; Bergeron, 2006).
- **FPGA Verification Engineers** convert into ASIC DV when they have used SystemVerilog/UVM and coverage-driven signoff; lab-only bring-up needs ramp time for tapeout rigor.
- **Post-Silicon Validation / Emulation Engineers** convert into SoC DV where firmware use cases and cross-block debug dominate.
- **Bare-Metal Embedded C Engineers** feed C-based SoC verification and PSS roles, needing ramp time on RTL timing and SystemVerilog.
- **EDA Verification / VIP Application Engineers** bring methodology and protocol depth; probe end-to-end bug-closure ownership on a tapeout schedule.
- **Physical Verification (DRC/LVS)** engineers rarely convert into functional DV without retraining.

## Where to source and the signals that matter
- Venues and open-source footprints: DVCon, DAC, Accellera working groups, OpenTitan (SystemVerilog/UVM), cocotb (Python RTL verification), and RISC-V verification (OpenHW CORE-V, `riscv-dv`).
- Strongest signals: owning a verification plan from spec to signoff, architecting checkers/scoreboards and coverage models (not only running regressions), qualifying commercial VIP or building protocol agents, and explaining concrete bugs caught or silicon escapes analyzed (Mehta, 2017).
- Use tapeouts and first-pass silicon as ownership prompts (what they verified and caught), not headcount credit; reported IC/ASIC first-silicon success fell from 24% in 2022 to 14% in 2024 (with a 15% East Asia-to-North America sample shift noted in 2024; Foster, 2023, 2025).

## What's commonly mistaken
- Posting "Design Verification" when the seat is Physical Verification (DRC/LVS) or Post-Silicon lab validation.
- Assuming RTL SystemVerilog fluency implies verification fluency: RTL writers may never have used SV classes, constraints, UVM phasing, or SVA (Spear & Tumbush, 2012).
- Requiring UVM on every block: UVM (IEEE Std 1800.2-2020) fits reusable, protocol-heavy IP; cocotb, formal-first plans, or C/PSS tests fit other scopes.
- Over-specifying one commercial SystemVerilog simulator when SV/UVM transfers faster than domain and debug depth.
- Treating "built a UVM testbench from scratch" as decisive when generators scaffold boilerplate, or penalizing VIP integration when qualifying complex protocol VIP is a core DV skill.
- Ignoring engagement shape (full-time vs. contract/part-time, onsite vs. remote, start date) or wording export-control rules as citizenship/origin filters instead of neutral access requirements.

## How the loop should differ
- Put scope (block vs. SoC, simulation vs. formal apps vs. deep formal) and engagement shape (full-time vs. contract/part-time, onsite/access constraints, start date) in the first screen. State export-control access neutrally and let the employer's compliance process decide eligibility.
- Match rounds to the seat: for simulation DV, separate (1) SV OOP/constraints/SVA coding, (2) verification planning and testbench architecture, and (3) live waveform/log debug; for formal DV, probe bounded vs. full proofs, assumptions, vacuity, and convergence (Seligman, Schubert, & Kiran Kumar, 2023).
- For SoC roles, add system-level use-case and hardware/firmware probes alongside block coverage closure.
- Check RTL-DV collaboration: strong DV engineers challenge assumptions constructively without turning bug triage adversarial.

## Role-unique questions or exercises
- **Async FIFO or arbiter plan (30 min):** test plan, corner cases, scoreboard, and functional coverage for an async FIFO or arbiter, plus why RTL simulation cannot prove CDC metastability safety (Bergeron, 2006).
- **SV constraints, scheduling, and SVA (30-45 min):** write/debug constrained-random weights (`dist`, `solve...before`), `fork/join_any/join_none` races, and an SVA handshake/liveness property for valid-ready or AXI (IEEE Std 1800-2023; Foster, Krolnik, & Lacey, 2004).
- **Waveform/log debug (30 min):** failing log and waveform snippet with a seeded bug; watch how they isolate DUT defect vs. testbench/checker error.
- **Formal vacuity probe (formal seats, 20-30 min):** an `assume`/`assert` pair that passes vacuously or misses a corner; ask how to catch over-constraining and state-space explosion (Seligman, Schubert, & Kiran Kumar, 2023).
- **Example (Fernvale, fictional hardware maker):** block DV engineer for an AXI4 DMA controller. Screen engagement shape and block-vs.-SoC scope first; run a 30-min DMA/async-FIFO plan (including third-party AXI4 VIP qualification), a 30-min SV constraint + SVA handshake exercise, and a 30-min failing-waveform trace.

## Red flags
- Equates 100% code coverage with signoff without discussing functional coverage holes, exclusions, unreachable states, or unmodeled corners (Mehta, 2017).
- Claims a passing async-FIFO RTL simulation proves CDC safety (zero-delay RTL does not model metastability; structural and formal CDC signoff are required).
- Only ran regressions or tweaked tests, and cannot describe a non-trivial bug they found, how they isolated it, or why it escaped.
- Recites UVM macros/boilerplate without explaining factory overrides, phasing, TLM connections, or why a scoreboard caught or missed a protocol bug.
- Frames DV as "proving the RTL works" rather than breaking the spec-to-RTL contract, or over-constrains formal `assume` properties into vacuous passes (Seligman, Schubert, & Kiran Kumar, 2023).

## Sources
- Books and studies (for `docs/SOURCES.md`): Harry D. Foster, *2024 Wilson Research Group IC/ASIC Functional Verification Trend Report*, Siemens EDA (2025); Harry D. Foster, *The 2022 Wilson Research Group Functional Verification Study* (Parts 8 and 12), Siemens Verification Horizons (2022, 2023); Chris Spear and Greg Tumbush, *SystemVerilog for Verification*, 3rd ed., Springer (2012); Janick Bergeron, *Writing Testbenches using SystemVerilog*, Springer (2006); Ashok B. Mehta, *ASIC/SoC Functional Design Verification*, Springer (2017); Erik Seligman, Tom Schubert, and M. V. Achutha Kiran Kumar, *Formal Verification: An Essential Toolkit for Modern VLSI Design*, 2nd ed., Elsevier / Morgan Kaufmann (2023); Harry D. Foster, Adam C. Krolnik, and David J. Lacey, *Assertion-Based Design*, 2nd ed., Kluwer Academic / Springer (2004).
- Standards cited inline only: IEEE Std 1800-2023 (SystemVerilog), IEEE Std 1800.2-2020 (UVM), Accellera PSS 3.0 (2024).
