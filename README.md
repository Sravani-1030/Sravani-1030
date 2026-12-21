<div align="center">

# `Sravani Gajula`

### `Design Verification Engineer` · `SystemVerilog` · `UVM 1.2` · `SVA` · `Formal Verification`

[![GitHub](https://img.shields.io/badge/GitHub-Sravani--1030-181717?style=for-the-badge&logo=github)](https://github.com/Sravani-1030)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Sravani.gajula27@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/sravani-atl/)

*Building confidence in RTL through reusable testbenches, assertions, coverage, and thoughtful debug.*

</div>

---

## `> whoami`

```systemverilog
class sravani_gajula;

  string role       = "Design Verification Engineer";
  string location   = "United States";
  string methodology = "UVM 1.2";

  string languages[] = '{
    "SystemVerilog", "Verilog", "Python", "Bash"
  };

  string verification_focus[] = '{
    "Constrained-Random Verification",
    "Coverage-Driven Verification",
    "Assertion-Based Verification",
    "Formal Property Verification",
    "RTL & Waveform Debug"
  };

  string protocols[] = '{
    "AMBA AXI4-Lite", "APB", "AXI4", "AHB"
  };

  string current_interests[] = '{
    "IP & Subsystem Verification",
    "Reusable UVM Architecture",
    "Coverage Closure",
    "Regression Automation"
  };

endclass
```

I work on verification environments for digital IP and subsystem blocks, translating specifications into test plans, stimulus, checkers, and coverage models. I enjoy investigating corner cases, debugging simulation failures, and improving regression workflows through scripting.

## ⚡ Verification Arsenal

| Category | Tools & Technologies |
|---|---|
| **HDL & Verification** | SystemVerilog, Verilog, SVA |
| **Methodologies** | UVM 1.2, CRV, CDV, verification planning |
| **UVM Architecture** | Agents, drivers, monitors, sequencers, sequences, scoreboards, predictors, factory, `config_db`, UVM RAL |
| **Formal** | SymbiYosys, Yosys, assertions, assumptions, cover properties, BMC, induction, vacuity checks |
| **Protocols** | AMBA AXI4-Lite, APB, AXI4, AHB |
| **Design Concepts** | FIFOs, arbiters, FSMs, datapaths, handshake logic, CDC concepts |
| **EDA & Debug** | Cadence Xcelium, Synopsys VCS, QuestaSim, GTKWave, EPWave |
| **Automation & CI** | Python, Bash, Tcl (familiar), Linux, Git, Makefiles, Jenkins, TeamCity |

## 🧪 Featured Verification Work

### 01 · AXI4-Lite Master/Slave Verification
`SystemVerilog` `UVM 1.2` `SVA` `Python`

A reusable protocol verification environment covering the five AXI4-Lite channels.

- Built a reusable UVM agent and scoreboard.
- Developed constrained-random sequences with back-pressure and randomized READY/VALID delays.
- Added assertions for VALID/READY stability, response ordering, and deadlock checks.
- Implemented functional coverage for write strobes, response codes, and channel-handshake crosses.
- Automated multi-seed regression execution, log parsing, pass/fail reporting, and coverage merging with Python.

### 02 · APB Slave Register Block
`SystemVerilog` `UVM 1.2` `UVM RAL`

A register-level verification environment for APB access behavior.

- Built an APB agent with driver, monitor, and sequencer.
- Integrated a UVM register model with predictor and adapter.
- Verified frontdoor/backdoor access, reset values, and read/write policies.
- Wrote SVA checkers for PSEL/PENABLE sequencing, PREADY wait states, and PSLVERR responses.
- Added functional coverage for address ranges, access types, wait states, and error responses.

### 03 · Synchronous FIFO
`SystemVerilog` `UVM 1.2` `Cadence Xcelium`

A self-checking UVM testbench for a parameterizable FIFO.

- Developed a verification plan from the design specification.
- Built test, environment, agent, sequencer, driver, monitor, and scoreboard components.
- Implemented a queue-based reference model and self-checking scoreboard.
- Added assertions for full/empty exclusivity, overflow/underflow, and reset behavior.
- **Results documented:** 94 checks with 0 errors and 100% functional coverage.
- Debugged RTL and testbench failures using simulation waveforms.

### 04 · Round-Robin Arbiter & Handshake Formal Verification
`SystemVerilog` `SVA` `SymbiYosys`

Formal property verification focused on safety and progress guarantees.

- Verified mutual exclusion, grant legality, and bounded starvation-freedom properties.
- Used assert, assume, and cover properties to specify expected behavior.
- Investigated non-vacuity with cover traces and compared BMC with induction proofs.
- Developed safety, legality, liveness, and correctness properties for ALU and valid/ready handshake logic.

---

## 🧰 How I Approach Verification

```text
Specification
     |
     v
Verification Plan
     |
     v
UVM Environment + Reference Model
     |
     v
Directed & Constrained-Random Stimulus
     |
     v
Assertions + Scoreboard + Functional Coverage
     |
     v
Regression --> Debug --> Coverage Analysis
     |
     v
Verification Closure
```

## 📊 GitHub Activity

<div align="center">

[![Sravani's GitHub stats](https://github-readme-stats.vercel.app/api?username=Sravani-1030&show_icons=true&hide_border=true&rank_icon=github)](https://github.com/Sravani-1030)

[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Sravani-1030&layout=compact&hide_border=true)](https://github.com/Sravani-1030)

[![GitHub Streak](https://streak-stats.demolab.com?user=Sravani-1030&hide_border=true)](https://github.com/Sravani-1030)

</div>

<sub>These cards are generated by external GitHub README statistics services and may take time to load.</sub>

## 🗺️ Career Journey

```mermaid
gantt
    title Education & Professional Journey
    dateFormat YYYY-MM
    axisFormat %Y

    section Education
    B.Tech - ECE                 :done, 2018-06, 2022-05
    M.S. - Computer Science      :done, 2022-08, 2024-05

    section Experience
    Graduate Student Assistant  :done, 2023-08, 2024-08
    Design Verification Engineer:active, 2024-09, 2026-12
```

## 💼 Experience Snapshot

**Design Verification Engineer · Circle Logic**  
`September 2024 – Present`

- Develop and maintain reusable UVM 1.2 components including agents, drivers, monitors, scoreboards, and register models.
- Create directed and constrained-random tests from architectural specifications.
- Verify protocol handshakes, back-pressure, corner cases, and error paths using simulation and SVA.
- Analyze functional/code coverage and investigate coverage gaps.
- Triage regression failures using logs and waveforms, collaborating with RTL designers on defect resolution.
- Automate multi-seed regressions, log parsing, and coverage report merging using Python and Bash.

**Graduate Student Assistant, QA & Defect Triage · Indiana State University, OIT**  
`August 2023 – August 2024`

- Triaged 200+ reported Canvas LMS issues per month and used SQL checks to investigate data-layer defects.
- Contributed to 10+ system improvements.
- Created a 50+ article knowledge base that reduced repeat tickets by 35%; trained three team members on triage.

## 🎓 Education & Certification

- **M.S. Computer Science** — Indiana State University · GPA: 3.4/4.0 · `2022–2024`
- **B.Tech Electronics & Communication Engineering** — Vignan's Lara Institute of Technology · `2018–2022`
- **Fundamentals of SystemVerilog** — Namaste FPGA (Kumar Khandagle)

## 🤝 Let's Connect

I'm interested in connecting with design verification engineers, RTL designers, and semiconductor teams working on IP, subsystem, and SoC verification.

- 📧 **Email:** [Sravani.gajula27@gmail.com](mailto:Sravani.gajula27@gmail.com)
- 💻 **GitHub:** [github.com/Sravani-1030](https://github.com/Sravani-1030)
- 🔗 **LinkedIn:** [Sravani Gajula](https://www.linkedin.com/in/sravani-atl/)

<div align="center">

**`Verify thoroughly. Debug methodically. Build confidence in silicon.`**

⭐ Thanks for stopping by!

</div>
