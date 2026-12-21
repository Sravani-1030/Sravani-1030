# Sravani Gajula

**Design Verification Engineer** · Santa Clara, California

[LinkedIn](https://www.linkedin.com/in/sravani-atl) · [Email](mailto:sravani.gajula27@gmail.com) · [Design Verification projects](https://github.com/Sravani-1030/Design-Verification)

ASIC verification engineer focused on pre-silicon functional verification, with a background in Electronics & Communication Engineering and an M.S. in Computer Science. I write the verification plan before the tests, and I enjoy debugging unexpected behavior down to its root cause. I also bring 3 years of software QA experience in test planning, failure debugging, and CI/CD automation.

## Featured project

### [Synchronous FIFO: UVM Verification Testbench](https://github.com/Sravani-1030/Design-Verification)

*SystemVerilog · UVM 1.2 · SVA · Cadence Xcelium*

| Functional coverage | Self-checks | Errors |
|:---:|:---:|:---:|
| **100%** | **94** | **0** |

- Turned the design spec into a verification plan and built a complete UVM testbench (test, env, agent, sequencer, driver, monitor, scoreboard) for a parameterizable FIFO.
- Wrote SystemVerilog Assertions for full/empty exclusivity, overflow/underflow, and reset behavior, with a reference-model scoreboard for self-checking.
- Developed covergroups, crosses, and occupancy and transition bins, and drove coverage to closure.
- Applied the same coverage-and-assertion methodology to ALU, arbiter, and handshake designs.

## Technical skills

| Area | Skills |
|---|---|
| **Verification** | SystemVerilog, UVM 1.2, Verilog, SVA, constrained-random stimulus, functional coverage and closure, reference models, verification planning |
| **Digital design** | RTL reading, FSMs, FIFOs, sequential logic, computer architecture fundamentals |
| **EDA and debug** | Cadence Xcelium, EDA Playground, waveform debugging (VCD / EPWave) |
| **Scripting and automation** | Python, Bash, Linux, Git, TeamCity, Jenkins, C/C++ fundamentals |
| **Software QA** | Playwright, Cypress, SQL, Kafka event validation |
| **Familiar with** | AMBA protocols (AXI / AHB / APB), formal property checking, clock domain crossing |

## Experience

### Morgan Stanley: Software Quality Assurance Engineer

*Sep 2024 – Present · Santa Clara, CA*

- Architected and maintained reusable UVM 1.2 verification components (agents, drivers, monitors, scoreboards, and RAL models) in
SystemVerilog to verify IP-level digital blocks and standard AMBA bus interfaces against architectural specifications.
- Developed verification plans, directed testcases, and constrained-random sequences to stress corner cases, protocol handshakes, back-
pressure scenarios, and error-handling paths.
- Authored SystemVerilog Assertions (SVA) for protocol compliance, deadlock prevention, and FIFO/handshake safety checks, catching
RTL corner-case bugs early in simulation.
- Triaged nightly regression failures in CI/CD pipelines, analyzing simulation logs and waveforms to isolate RTL design defects from
testbench issues and collaborating closely with RTL designers to drive bug fixes to closure.
- Defined and implemented functional coverage models (covergroups, coverpoints, and crosses), analyzing code and functional coverage
holes to achieve 100% sign-off targets.
- Automated multi-seed regression execution, log parsing, and coverage report merging using Python and Bash scripts, accelerating debug
turnaround and regression throughput.
### Indiana State University: Graduate Student Assistant, QA & Defect Triage

*Aug 2023 – Aug 2024 · Office of Information Technology*

- Reproduced, documented, and triaged 200+ user-reported Canvas LMS issues per month. SQL back-end checks surfaced defects that led to 10+ system improvements.
- Built a knowledge base of 50+ articles that cut repeat tickets by 35%, and trained 3 team members on triage.

## Education

- **M.S. in Computer Science**, Indiana State University (GPA 3.4/4.0), Aug 2022 – May 2024
- **B.Tech in Electronics & Communication Engineering**, Vignan's Lara Institute of Technology & Science, India, Jun 2018 – May 2022
