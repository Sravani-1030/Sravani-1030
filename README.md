
<div align="center">

# Hi, I'm Sravani Gajula 👋

### Design Verification Engineer | SystemVerilog | UVM | SVA | Formal Verification

[![GitHub](https://img.shields.io/badge/GitHub-Sravani--1030-181717?style=for-the-badge&logo=github)](https://github.com/Sravani-1030)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Sravani.gajula27@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/)

*Building confidence in RTL through reusable testbenches, assertions, coverage, and thoughtful debug.*

</div>

---

## 💻 `whoami`

```systemverilog
class sravani_gajula;

  string role = "Design Verification Engineer";
  string location = "United States";
  string methodology = "UVM 1.2";

  string languages[] = '{
    "SystemVerilog",
    "Verilog",
    "Python",
    "Bash"
  };

  string verification_focus[] = '{
    "Constrained-Random Verification",
    "Coverage-Driven Verification",
    "Assertion-Based Verification",
    "Formal Property Verification",
    "RTL & Waveform Debug"
  };

  string protocols[] = '{
    "AMBA AXI4-Lite",
    "APB",
    "AXI4",
    "AHB"
  };

  string interests[] = '{
    "IP & Subsystem Verification",
    "Reusable UVM Architecture",
    "Coverage Closure",
    "Regression Automation"
  };

endclass
```

I am a Design Verification Engineer with hands-on experience developing and maintaining reusable SystemVerilog and UVM verification environments for digital IP and subsystem blocks.

My experience includes constrained-random stimulus generation, assertion-based verification, functional coverage analysis, formal property verification, RTL debugging, and regression automation.

I enjoy translating design specifications into effective verification strategies and building scalable testbenches that help identify design issues early.

---

## ⚡ Technical Arsenal

| Category | Technologies |
|---|---|
| HDL & Verification | SystemVerilog, Verilog, SVA |
| Methodologies | UVM 1.2, CRV, CDV |
| UVM Components | Agents, Drivers, Monitors, Sequencers, Scoreboards, Predictors, Factory, Config DB, RAL |
| Formal Verification | SymbiYosys, Yosys, BMC, Induction, Assertions, Assumptions, Cover Properties |
| Protocols | AMBA AXI4-Lite, APB, AXI4, AHB |
| Design Concepts | FIFOs, Arbiters, FSMs, Datapaths, Handshake Logic, CDC Concepts |
| EDA Tools | Cadence Xcelium, Synopsys VCS, QuestaSim |
| Debug Tools | GTKWave, EPWave |
| Scripting | Python, Bash, Tcl (Familiar) |
| Development | Linux, Git, Makefiles, Jenkins, TeamCity |

---

## 🚀 Featured Verification Projects

### 01. AXI4-Lite Master/Slave Protocol Verification

`SystemVerilog` `UVM 1.2` `SVA` `Python`

Developed a reusable protocol verification environment covering all five AXI4-Lite channels.

- Built a reusable UVM agent and scoreboard.
- Developed constrained-random sequences with back-pressure and randomized READY/VALID delays.
- Implemented SVA properties for VALID/READY stability, response-channel ordering, and deadlock checks.
- Added functional coverage for write strobes, response codes, and channel-handshake crosses.
- Developed Python automation for multi-seed regression execution, log parsing, pass/fail reporting, and coverage merging.

### 02. APB Slave Register Block Verification

`SystemVerilog` `UVM 1.2` `UVM RAL`

Developed a register-level verification environment for APB access behavior.

- Built an APB agent with driver, monitor, and sequencer components.
- Integrated a UVM register model with predictor and adapter.
- Verified frontdoor and backdoor access, reset values, and read/write policies.
- Developed SVA checkers for PSEL/PENABLE sequencing, PREADY wait states, and PSLVERR responses.
- Implemented functional coverage for address ranges, access types, wait states, and error responses.

### 03. Synchronous FIFO Verification

`SystemVerilog` `UVM 1.2` `Cadence Xcelium`

Built a self-checking UVM testbench for a parameterizable synchronous FIFO.

- Developed a verification plan from the design specification.
- Built test, environment, agent, sequencer, driver, monitor, and scoreboard components.
- Implemented a queue-based reference model and self-checking scoreboard.
- Developed assertions for full/empty exclusivity, overflow/underflow, and reset behavior.
- Executed 94 self-checks with zero errors.
- Achieved 100% functional coverage using covergroups, crosses, and occupancy/transition bins.
- Debugged RTL and testbench failures using simulation waveforms.

### 04. Round-Robin Arbiter & Handshake Formal Verification

`SystemVerilog` `SVA` `SymbiYosys`

Applied formal property verification to validate safety and progress guarantees.

- Verified mutual exclusion, grant legality, and bounded starvation-freedom properties.
- Used assert, assume, and cover properties to describe expected design behavior.
- Checked non-vacuity using cover traces.
- Compared bounded model checking with induction proofs.
- Developed safety, legality, liveness, and correctness properties for ALU and valid/ready handshake logic.

---

## 🧪 Verification Methodology

My verification approach follows a structured process:

```text
       Design Specification
                |
                v
        Verification Plan
                |
                v
     UVM Environment Creation
                |
                v
     Directed & Random Testing
                |
                v
    Assertions + Scoreboarding
                |
                v
       Functional Coverage
                |
                v
      Regression Execution
                |
                v
       RTL / Waveform Debug
                |
                v
       Coverage Closure
```

---

## 💼 Professional Experience

### Design Verification Engineer | Circle Logic

**September 2024 – Present**

- Develop and maintain reusable UVM 1.2 verification components, including agents, drivers, monitors, scoreboards, and register models.
- Create verification plans, directed testcases, and constrained-random sequences based on architectural specifications.
- Verify protocol handshakes, back-pressure scenarios, corner cases, and error-handling paths.
- Develop SVA properties for protocol compliance, deadlock prevention, and FIFO/handshake safety.
- Analyze functional and code coverage and investigate coverage gaps.
- Debug nightly regression failures using simulation logs and waveforms.
- Automate multi-seed regression execution, log parsing, and coverage report merging using Python and Bash.

### Graduate Student Assistant | QA & Defect Triage

**Indiana State University – OIT | August 2023 – August 2024**

- Reproduced, documented, and triaged 200+ user-reported Canvas LMS issues per month.
- Used SQL back-end checks to investigate data-layer defects, contributing to 10+ system improvements.
- Built a 50+ article knowledge base that reduced repeat tickets by 35%.
- Trained three team members on the issue-triage process.

---

## 📊 GitHub Statistics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Sravani-1030&show_icons=true&hide_border=true&rank_icon=github" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sravani-1030&layout=compact&hide_border=true" height="165"/>

<img src="https://streak-stats.demolab.com?user=Sravani-1030&hide_border=true" height="165"/>

</div>

---

## 🎓 Education

**Master of Science – Computer Science**

Indiana State University, Terre Haute, Indiana

August 2022 – May 2024 | GPA: 3.4/4.0

**Bachelor of Technology – Electronics & Communication Engineering**

Vignan's Lara Institute of Technology, India

June 2018 – May 2022

---

## 📜 Certification

- Fundamentals of SystemVerilog – Namaste FPGA (Kumar Khandagle)

---

## 🎯 Areas of Interest

- IP and Subsystem-Level Design Verification
- UVM Testbench Architecture
- SystemVerilog Assertions
- Formal Property Verification
- AMBA Protocol Verification
- Functional Coverage Closure
- Regression Automation
- RTL Debugging

---

## 🤝 Let's Connect

I am always interested in connecting with verification engineers, RTL designers, and semiconductor professionals.

- 📧 Email: Sravani.gajula27@gmail.com
- 💻 GitHub: https://github.com/Sravani-1030
- 🔗 LinkedIn: Add your LinkedIn profile URL

---

<div align="center">

### Verify Thoroughly. Debug Methodically. Build Confidence in Silicon.

⭐ Thanks for visiting my profile!

</div>
