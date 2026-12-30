# Role guide: Silicon design engineer

Assistive only; never contact candidates, set comp or pass marks, use protected-characteristic signals, or give legal advice (check local law before asking about past pay or export-control access). Boundary: `role-guides` covers what is unique to one role; shared field knowledge lives in the matching domain skill.

## What the role really is
- Pre-silicon digital ASIC designers turn a block specification into a microarchitecture and then into synthesizable RTL, balancing timing, area, power and testability. They close lint and clock- and reset-domain crossing (CDC/RDC) checks, work with implementation on synthesis and timing closure, and fix bugs found by verification and in silicon.
- The microarchitecture defines interfaces, clocks and resets, flow control, arbitration and deadlock avoidance; it is the shared reference for verification, physical design and power teams.
- Variants: reusable IP, SoC and subsystem design, digital interfaces, and processor and accelerator design. A CPU role may own one unit's microarchitecture, such as coherent interconnect and caches. Some teams generate Verilog from Chisel instead of writing all RTL by hand; high-level synthesis (HLS) has been used mainly for compute-heavy algorithms such as video compression.
- **SoC integration** connects subsystems and third-party IP through interconnects such as AXI, and owns top-level timing constraints, clock, reset and power infrastructure. It is not the same as designing a block's microarchitecture.
- Title confusion: "Silicon Design Engineer" can mean analog and mixed-signal circuits rather than RTL; "Logic Design Engineer" and "RTL Design Engineer" are also used for this work. Custom circuit designers work at transistor level with SPICE.
- Levels: new designers start with lint fixes, small changes to an existing block, constraint updates and debug support; experienced designers own a block from specification to tape-out, then a subsystem or the microarchitecture of larger parts of the chip.

## Adjacent and alternative roles
- **FPGA designers:** some have moved into ASIC design after retraining on similar design flows. Credit RTL they designed themselves, then probe embedded SRAM from memory compilers (rather than BRAM), power and clock gating, and ASIC choices such as flop-based versus SRAM-based FIFOs.
- FSM encoding differs by target: as a general rule, flip-flops cost more than combinational logic in ASICs and the reverse holds in FPGAs, where synthesis tools typically infer one-hot encoding (Cummings & Chambers, 2019).
- **SoC integration engineers** bring interconnect protocol, SDC timing-constraint and CDC/RDC experience; check whether they have also chosen a block's microarchitecture and written its RTL.
- **Design verification (DV) engineers** build test environments and coverage to check RTL against the spec; look for synthesizable RTL and microarchitecture decisions of their own before treating DV time as design time.
- **Physical design engineers** turn a synthesized netlist into layout through floorplanning, placement, clock tree and routing. **Synthesis engineers**, a separate role at some companies, run synthesis and write timing constraints; ask what "did synthesis" covered.
- **Junior feeders:** university ASIC courses in which students take Verilog RTL through synthesis, place-and-route, static timing analysis and power analysis to a tape-out.

## Where to source and the signals that matter
- Open-source SystemVerilog RTL: OpenTitan, Ibex and CVA6 (RISC-V cores). For generator-based teams, look at Rocket Chip contributors who worked on the Chisel hardware generators.
- Separate major design changes from small fixes: at OpenTitan a new design starts with a brief proposal, while a minor modification can go straight to a pull request or issue. Look for the preceding design discussion and whether the changed files are synthesizable RTL.
- Ask how far a block got toward signoff: clean lint, CDC and RDC, reviewed waivers, review by an independent designer, and review of flip-flops deleted by synthesis.
- **Tiny Tapeout:** standard TT04-TT10 tiles hold only about 1,000 digital logic gates. Use these projects as a starting point for junior candidates and ask about the size of the design.
- Timing and power tradeoffs: ask why the candidate chose a particular FSM encoding, memory implementation or reset scheme.
- Late **functional ECOs** insert logic into the gate-level netlist to match a late RTL change; formal equivalence checking is used in this flow. Ask about the candidate's own part in any ECO or tape-out.

## What's commonly mistaken
- Searching on "Silicon Design Engineer" without stating digital RTL.
- Treating FPGA RTL and ASIC RTL as interchangeable, or rejecting FPGA designers outright.
- Treating clean RTL simulation as proof of CDC safety: simulation uses idealized timing, so CDC and RDC have their own signoff.
- Requiring every flip-flop to have a reset. Control-path flip-flops need reset; pipelined datapath flip-flops often do not, if a valid signal is reset.
- Insisting that either synchronous or asynchronous reset is always right. Both can reset reliably when used properly; asynchronous resets need synchronized removal (Cummings, Mills, & Golson, 2003).
- Treating any clock gating as untroublesome: a clock gated with an AND gate can block scan. Flip-flop enables let synthesis insert clock gating while keeping the design testable.

## How the loop should differ
- First screen: block RTL versus SoC integration versus physical design, DV or analog; ASIC versus FPGA; SystemVerilog/Verilog versus Chisel or HLS; and the block type.
- Unlike a DV loop, center the interviews on the designer's own choices: have the candidate walk through one block they owned, from microarchitecture specification through synthesis, timing closure and lint/CDC signoff.
- Before any RTL coding, ask for a block diagram and the cycle-level interface behavior, including reset and backpressure.
- Match one design exercise to the hiring team's unit, such as a cache or coherent interconnect, a datapath, or top-level integration.
- For FPGA or DV backgrounds, include ASIC-specific questions on memories, resets, clock gating and CDC. For junior candidates, ask what synthesis showed about a course project.

## Role-unique questions or exercises
- **AXI handshake errors:** show a waveform in which a sender waits for READY before raising VALID, or changes data while stalled, or the receiver counts a transfer on VALID alone. The rule: VALID must not wait for READY, and once raised, VALID and data stay stable until a clock edge where both are high. For interconnect roles, add the write deadlock: a sender must not wait for AWREADY before driving WVALID.
- **Async FIFO:** design a FIFO between a fast writer and a slow reader. Expect Gray-coded pointers passed through synchronizers, an extra pointer bit to distinguish full from empty, and an explanation of the latency this adds.
- **Clock crossing:** why must a signal entering a two-flop synchronizer come from a flip-flop rather than combinational logic (glitches), and what happens when the receiving clock is slower (missed transitions or repeated samples)?
- **Choose the resets:** give a pipelined datapath controlled by a small finite-state machine and ask which registers need reset. Then ask what goes wrong if an asynchronous reset is released asynchronously: registers can become metastable or leave reset on different clock cycles.
- **RTL review:** show a combinational `case` statement with no default assignment. Ask where a latch is inferred and how to fix it, and why sequential blocks should use non-blocking assignments.
- **Example (Fernvale, fictional hardware maker):** block designer for an AXI4 DMA controller. Ask the candidate to define the microarchitecture, decide whether the packet buffer uses flip-flops or compiled SRAM, write the ready/valid logic for one channel, and explain how they would close timing, CDC and scan checks before tape-out.

## Red flags
- Claims a passing RTL simulation proves CDC safety, or drives a clock-domain crossing directly from combinational logic.
- Writes gated clocks with an AND gate, or cannot explain how the gated clock behaves during scan.
- Says every flip-flop must be reset, or dismisses asynchronous reset removal because the reset worked in simulation.
- Leaves combinational blocks without default or complete assignments, or uses blocking assignments for registers.
- Reuses an FPGA design unchanged for an ASIC, without revisiting memories, FSM encoding and power.
- Waives lint or CDC findings without being able to explain why the waiver is safe.

## Sources
- Inline sources: Clifford E. Cummings, Don Mills, and Steve Golson, *Asynchronous & Synchronous Reset Design Techniques - Part Deux*, SNUG Boston (2003); Clifford E. Cummings and Heath Chambers, *Finite State Machine (FSM) Design & Synthesis using SystemVerilog - Part I*, SNUG (2019).
