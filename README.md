
<div align="center">

# Hi, I'm Sravani Gajula 👋

### Design Verification Engineer | SystemVerilog • UVM • SVA • Formal Verification

<p>
  <a href="mailto:Sravani.gajula27@gmail.com">Email</a> •
  <a href="https://www.linkedin.com/in/sravani-atl/">LinkedIn</a> •
  <a href="https://github.com/Sravani-1030">GitHub</a>
</p>

</div>

---

## 👩‍💻 About Me

I'm a Design Verification Engineer with hands-on experience developing and executing verification environments for digital IP and subsystem blocks. My work focuses on building reusable SystemVerilog and UVM 1.2 testbenches, creating constrained-random stimulus, writing SystemVerilog Assertions (SVA), and using functional coverage to measure verification progress.

I enjoy debugging RTL and simulation failures, investigating corner cases, and developing automation that makes regression execution and analysis more efficient.

- 🔍 **Verification Focus:** IP-level and subsystem verification
- 🧪 **Methodologies:** UVM, constrained-random verification, coverage-driven verification, and formal property verification
- 🔗 **Protocols:** AMBA AXI4-Lite, APB, AXI4, AHB
- 🛠️ **Automation:** Python and Bash scripting for regression execution and result analysis
- 📍 **Location:** Tracy, California, USA

---

## 🧰 Technical Skills

| Area | Skills |
|---|---|
| **HDL & Verification Languages** | SystemVerilog, Verilog, SystemVerilog Assertions (SVA) |
| **Verification Methodologies** | UVM 1.2, CRV, CDV, Verification Planning |
| **UVM Components** | Agents, Drivers, Monitors, Sequencers, Sequences, Scoreboards, Predictors, Factory, Config DB, UVM RAL |
| **Formal Verification** | SymbiYosys, Yosys, Assertions, Assumptions, Cover Properties, BMC, Induction, Vacuity Checks |
| **Protocols** | AMBA AXI4-Lite, APB, AXI4, AHB |
| **Design Concepts** | FIFOs, Arbiters, FSMs, Datapaths, Handshake Logic, CDC Concepts |
| **EDA & Debug** | Cadence Xcelium, Synopsys VCS, QuestaSim, GTKWave, EPWave |
| **Scripting & Automation** | Python, Bash, Tcl (Familiar) |
| **Development & CI** | Linux, Git, Makefiles, Jenkins, TeamCity |

---

## 🚀 Featured Verification Projects

### 1. AXI4-Lite Master/Slave Protocol Verification

**Tools:** SystemVerilog · UVM 1.2 · SVA · Python

- Developed a reusable UVM agent and scoreboard to verify all five AXI4-Lite channels.
- Created constrained-random sequences to exercise back-pressure and randomized READY/VALID delays.
- Wrote SVA properties for VALID/READY stability, response-channel ordering, and deadlock checks.
- Added functional coverage for write strobes, response codes, and channel-handshake crosses.
- Created a Python script to run multi-seed regressions, parse simulation logs, report pass/fail status, and merge coverage results.

### 2. APB Slave Register Block Verification

**Tools:** SystemVerilog · UVM 1.2 · UVM RAL

- Built an APB verification agent with driver, monitor, and sequencer components.
- Integrated a UVM register model with predictor and adapter.
- Tested frontdoor and backdoor register access, reset values, and read/write policies.
- Developed SVA checkers for PSEL/PENABLE sequencing, PREADY wait states, and PSLVERR responses.
- Added functional coverage for address ranges, access types, wait states, and error responses.

### 3. Synchronous FIFO Verification

**Tools:** SystemVerilog · UVM 1.2 · Cadence Xcelium

- Converted the design specification into a structured verification plan.
- Built a UVM testbench containing test, environment, agent, sequencer, driver, monitor, and scoreboard components.
- Implemented a queue-based reference model and self-checking scoreboard.
- Wrote assertions for full/empty exclusivity, overflow/underflow, and reset behavior.
- Executed 94 self-checks with zero errors and achieved 100% functional coverage using covergroups, crosses, and occupancy/transition bins.
- Debugged RTL and testbench issues using simulation waveforms.

### 4. Round-Robin Arbiter & Handshake Logic — Formal Verification

**Tools:** SystemVerilog · SVA · SymbiYosys

- Formally verified mutual exclusion, grant legality, and bounded starvation-freedom properties for a Round-Robin Arbiter.
- Used assert, assume, and cover properties to describe and verify design behavior.
- Checked non-vacuity using cover traces and compared bounded model checking with induction proofs.
- Developed safety, legality, liveness, and correctness SVA properties for ALU and valid/ready handshake logic.

---

## 💼 Professional Experience

### Design Verification Engineer — Cirrus Logic

**September 2024 – Present | Tracy, California**

- Develop and maintain reusable UVM 1.2 verification components, including agents, drivers, monitors, scoreboards, and register models.
- Create verification plans, directed tests, and constrained-random sequences based on architectural specifications.
- Verify protocol handshakes, back-pressure scenarios, corner cases, and error-handling paths.
- Write SVA properties for protocol compliance, deadlock prevention, and FIFO/handshake safety.
- Analyze functional and code coverage, identify coverage gaps, and work toward verification sign-off targets.
- Debug nightly regression failures by reviewing simulation logs and waveforms and distinguishing RTL defects from testbench issues.
- Automate multi-seed regression execution, log parsing, and coverage report merging using Python and Bash.

### Graduate Student Assistant — QA & Defect Triage

**Indiana State University (OIT) | August 2023 – August 2024 | Terre Haute, Indiana**

- Reproduced, documented, and triaged more than 200 user-reported Canvas LMS issues per month.
- Used SQL back-end checks to investigate data-layer defects, contributing to more than 10 system improvements.
- Built a knowledge base of 50+ articles that reduced repeat support tickets by 35%.
- Trained three team members on the issue-triage process.

---

## 🎓 Education

**Master of Science in Computer Science**

Indiana State University, Terre Haute, Indiana

August 2022 – May 2024

GPA: 3.4 / 4.0

**Bachelor of Technology in Electronics & Communication Engineering**

Vignan's Lara Institute of Technology, India

June 2018 – May 2022

---

## 📜 Certification

- Fundamentals of SystemVerilog — Namaste FPGA (Kumar Khandagle)

---

## 📌 Areas of Interest

- IP and subsystem-level design verification
- Reusable UVM testbench architecture
- Assertion-based verification and formal methods
- Functional coverage planning and closure
- AMBA protocol verification
- Regression automation and debug efficiency

---

## 📊 GitHub Statistics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Sravani-1030&show_icons=true&theme=tokyonight&hide_border=true" height="165" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sravani-1030&layout=compact&theme=tokyonight&hide_border=true" height="165" />

<img src="https://streak-stats.demolab.com?user=Sravani-1030&theme=tokyonight&hide_border=true" />

</div>

---

## 🤝 Let's Connect

I am always interested in connecting with verification engineers, RTL designers, and semiconductor professionals.

- 📧 **Email:** [Sravani.gajula27@gmail.com](mailto:Sravani.gajula27@gmail.com)
- 💻 **GitHub:** [Sravani-1030](https://github.com/Sravani-1030)
- 🔗 **LinkedIn:** [Sravani Gajula](https://www.linkedin.com/in/sravani-atl/)

---

<div align="center">

### Verify Thoroughly. Debug Methodically. Build Confidence in Silicon.

⭐ Thanks for visiting my profile!

</div>
