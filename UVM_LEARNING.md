# UVM — Best Learner's Algorithm Applied

A focused, hands-on roadmap to learn **UVM (Universal Verification
Methodology)** — concepts, code, and architecture — and then build
spectacular verification IPs (e.g. a USB UVC for this repo).

Pair this file with the universal algorithm in [`LEARN.md`](./LEARN.md)
and the prompt library in [`PROMPTS.md`](./PROMPTS.md).

---

## 0. Pre-Reqs (level them to ≥ 5 first)

- **SystemVerilog** — classes, randomization, constraints, mailbox,
  semaphore, fork-join, interfaces, virtual interfaces, packages,
  parameterization, `$cast`, OOP (inheritance, polymorphism), factory
  pattern.
- **Digital design basics** — clocks, reset, FSM, AMBA-style handshakes,
  pipelining.
- **Simulator workflow** — compile/elaborate/simulate, waveform dumping,
  coverage report, regression scripting.

> Rule: you cannot learn UVM well without comfortable SystemVerilog OOP.
> If `extends`, `super.new()`, virtual methods, and `$cast` feel fuzzy,
> spend a week there first.

---

## 1. Top 10 Goals for UVM Mastery

| # | Goal | Proof you reached it |
|---|------|----------------------|
| U1  | Explain *why* UVM exists vs. ad-hoc testbenches. | One paragraph, no jargon. |
| U2  | Name every standard component and its role. | Draw the full UVM testbench block diagram from memory. |
| U3  | Understand the **phase machine**. | List all 9+ phases in order, explain top-down vs bottom-up. |
| U4  | Master **TLM ports**: put/get/analysis, blocking/non-blocking. | Connect two components 3 different ways. |
| U5  | Use the **factory** (type/instance overrides) fluently. | Override a driver from the test without touching the env. |
| U6  | Build **sequences** & **virtual sequences** with layering. | Stimulate two interfaces in lock-step from a single test. |
| U7  | Set up **configuration** correctly (`uvm_config_db`, `uvm_resource_db`). | Pass a virtual interface and a config object to N agents. |
| U8  | Implement **functional coverage + checkers** (scoreboard, monitor, subscriber). | Get a real coverage report with cross bins. |
| U9  | Use **register layer (RAL)** for DUT registers. | Generate from IP-XACT/HTML, do mirror/desired/predict, front-door + back-door access. |
| U10 | Build a full **UVC (Universal Verification Component)** for one protocol. | A reusable agent (active+passive), config, sequences, coverage, docs. |

Bonus stretch goals: U11 low-power/UPF-aware tests, U12 formal +
simulation hybrid, U13 portable stimulus (PSS) bridging.

---

## 2. The UVM Block Diagram (memorize this)

```text
                       +---------------------+
                       |      uvm_test       |   <- top of the hierarchy
                       +----------+----------+
                                  |
                       +----------v----------+
                       |       uvm_env       |
                       +----+---------+------+
                            |         |
                +-----------v---+   +-v--------------+
                |  uvm_agent #1 |   |  uvm_agent #N  |
                | (active|pass) |   |                |
                +---+-------+---+   +----------------+
                    |       |
        +-----------v--+ +--v-----------+    +------------------+
        | uvm_sequencer| |  uvm_driver  |--->|  Virtual IF (DUT)|
        +------+-------+ +------+-------+    +---------+--------+
               ^                                       |
               |                                       |
        +------+-----+                          +------v------+
        | uvm_seq    |                          | uvm_monitor |--+
        | _item +    |                          +------+------+  |
        | uvm_seq    |                                 |         |
        +------------+                                 v         |
                                                 analysis_port   |
                                                       |         |
                              +------------------------+         |
                              |                                  |
                       +------v---------+              +---------v--------+
                       | uvm_scoreboard |              | uvm_subscriber / |
                       +----------------+              | coverage collector|
                                                       +-------------------+
```

You must be able to redraw this on a whiteboard in under 3 minutes.

---

## 3. Concept → Code → Architecture (for each UVM topic)

Apply this triad to every item in section 4.

- **Concept**: *what problem does it solve, what is the invariant?*
- **Code**: *minimum 20-line snippet that uses it.*
- **Architecture**: *who owns it, who creates it, who talks to it, in
  which phase?*

---

## 4. Topic Roadmap (in order; level each to ≥ 6)

### 4.1 Phases & Hierarchy
- Keywords: `build_phase`, `connect_phase`, `end_of_elaboration_phase`,
  `start_of_simulation_phase`, `run_phase`, `extract`, `check`, `report`,
  `final`. Runtime phases (`pre_reset`, `reset`, `post_reset`,
  `configure`, `main`, `shutdown`).
- Prompt: *"Why is `build_phase` top-down but `connect_phase`
  bottom-up?"*
- Mini-task: print a hello from every phase of a 3-level hierarchy.

### 4.2 Factory & Overrides
- Keywords: `uvm_object_utils`, `uvm_component_utils`, `type_id::create`,
  `set_type_override_by_type`, `set_inst_override_by_name`.
- Prompt: *"Replace `my_driver` with `error_driver` only inside one
  agent, from the test."*

### 4.3 TLM
- Keywords: `uvm_analysis_port`, `uvm_blocking_put_port`,
  `uvm_tlm_fifo`, `write()`, `put()`, `get()`, `peek()`.
- Mini-task: monitor → scoreboard via analysis port; driver ↔ DUT via
  virtual interface; sequencer ↔ driver via `seq_item_port`.

### 4.4 Sequence Library
- Keywords: `uvm_sequence_item`, `uvm_sequence`, `start_item`,
  `finish_item`, ``uvm_do`, `pre_body`, `body`, `post_body`,
  `p_sequencer`, `m_sequencer`, virtual sequence, layered sequences.
- Mini-task: write a base seq, 3 derived seqs (smoke, stress, error),
  and a virtual seq orchestrating two agents.

### 4.5 Config & Resource DB
- Keywords: `uvm_config_db#(T)::set/get`, wildcards, `*`, scope,
  `uvm_resource_db`, virtual interface handoff.
- Prompt: *"Trace exactly which set/get pairs handle the vif from `top`
  to every driver/monitor."*

### 4.6 Reporting & Messaging
- Keywords: `uvm_info`, `uvm_warning`, `uvm_error`, `uvm_fatal`,
  verbosity, `set_report_verbosity_level_hier`, custom report catcher.

### 4.7 Objections & End-of-Test
- Keywords: `raise_objection`, `drop_objection`, drain time, phase
  jumping. Anti-pattern: leaking objections.

### 4.8 Scoreboard & Coverage
- Keywords: predictor model, transaction comparator, covergroup,
  coverpoint, cross, bin, illegal bins, `option.weight`, `comment`,
  coverage closure.

### 4.9 Register Abstraction Layer (RAL)
- Keywords: `uvm_reg`, `uvm_reg_block`, `uvm_reg_map`, `uvm_reg_adapter`,
  mirror/desired/actual, front-door vs back-door, predictor,
  `add_hdl_path`, `uvm_reg_hw_reset_seq`, `uvm_reg_bit_bash_seq`.

### 4.10 Building a Full UVC
- Active + passive agent, is_active control, monitor that works without
  a driver, protocol checker, coverage collector, default sequences,
  documentation, examples directory.

---

## 5. The UVM Practice Ladder (build these in order)

1. **Hello UVM** — `uvm_test` that prints in every phase.
2. **One agent, no DUT** — driver pulls sequence items from sequencer,
   prints them.
3. **One agent + DUT counter** — drive transactions into a tiny RTL
   counter, monitor outputs.
4. **Add scoreboard** — predict counter value, compare, report
   pass/fail.
5. **Add coverage** — covergroup on transaction fields + cross with
   state.
6. **Two-agent env** — request/response (e.g. CPU master + memory
   slave).
7. **Virtual sequence** — orchestrate both agents from a single test.
8. **RAL** — add a tiny register file to the DUT, access via RAL,
   front+back door.
9. **Reusable UVC** — package one agent into a self-contained UVC with
   docs, examples, regression list.
10. **Capstone: USB UVC** (this repo) — UTMI/ULPI-style interface, token
    + data + handshake packets, NRZI + bit-stuffing checker, CRC5/CRC16,
    transaction-level scoreboard, coverage on packet types + endpoint
    states.

Score each rung 0–7 using `LEARN.md` section 5.

---

## 6. Most-Used UVM Macros & APIs (flashcard list)

- `\`uvm_component_utils(class_name)` / `\`uvm_component_param_utils`
- `\`uvm_object_utils(class_name)` / `\`uvm_object_utils_begin/end`
- `\`uvm_field_int / _string / _object / _enum / _queue_int / _array_int`
- `\`uvm_info(ID, MSG, VERBOSITY)` and friends
- `\`uvm_do`, `\`uvm_do_with`, `\`uvm_do_on`, `\`uvm_do_on_with`
- `type_id::create("name", this)`
- `super.new(name, parent)`
- `uvm_config_db#(T)::set(this, "path", "key", value)` / `::get`
- `print()`, `convert2string()`, `do_copy()`, `do_compare()`, `do_pack()`
- `phase.raise_objection(this)` / `drop_objection(this)`

Make these into Anki cards. Daily 10-min review.

---

## 7. Mini-Project Specs (pick one each week)

- **APB Slave UVC** — 3 agents (master, slave, monitor), RAL on a 16-reg
  block, smoke + register bit-bash + back-door tests.
- **AXI-Lite UVC** — pipelined read/write, scoreboard with outstanding
  transaction tracking, coverage on AxLEN/AxSIZE.
- **I2C UVC** — master + slave agents, clock-stretching scenarios,
  arbitration loss.
- **SPI UVC** — modes 0–3, configurable CPOL/CPHA, daisy-chain.
- **USB 2.0 Function UVC (this repo's target)** — see section 8.

---

## 8. Capstone for This Repo — USB Verification UVC

Goal: a reusable UVC that can verify a USB function controller at the
UTMI/ULPI boundary with packet-level and transaction-level checking.

Minimum spectacular feature set:

1. **Packet layer**: SOF, SETUP, IN, OUT, DATA0/1, ACK/NAK/STALL, PRE,
   PING, SPLIT, with CRC5/CRC16 generation + checking.
2. **Transaction layer**: control/bulk/interrupt/isochronous transfers,
   short-packet & ZLP handling.
3. **Endpoint state model**: address/configuration/endpoint state
   machine; predict expected response.
4. **Scoreboard**: enumeration sequence verification, descriptor
   compare, data-toggle sequencing.
5. **Coverage**: PID types, endpoint numbers, transfer types, error
   injection coverage (bit-stuff error, CRC error, timeout).
6. **Sequence library**: enumeration, mass-storage-like bulk traffic,
   stall + clear-feature recovery, suspend/resume.
7. **Docs**: one README per agent, one architecture diagram, one
   "how to write your first test" tutorial.

Stretch:
- USB 3.x LTSSM verification, link training scoreboard.
- xHCI register layer via RAL.
- Coverage-driven regression with a small Python orchestrator.

---

## 9. Recommended Canonical Sources (pick ONE per row)

| Topic | Primary source (canonical) |
|-------|---------------------------|
| SystemVerilog | IEEE 1800 LRM + "SystemVerilog for Verification" by Spear |
| UVM core | Accellera **UVM 1.2 / IEEE 1800.2** Class Reference (the LRM) |
| UVM cookbook | Mentor/Siemens "UVM Cookbook" (free, online) |
| RAL | UVM Cookbook → Register Layer chapter |
| USB | USB 2.0 spec (chapters 8 + 9 are the heart) |
| Coverage | "SystemVerilog Assertions and Functional Coverage" by Mehta |

Rule from `LEARN.md`: finish **one** primary source before browsing
tutorials.

---

## 10. 30-Session Plan (one focused session ≈ 60–90 min)

Each session = one loop of the algorithm in `LEARN.md`.

1. SV OOP refresh — classes, inheritance, polymorphism.
2. SV randomization & constraints — `randomize() with`.
3. SV interfaces + virtual interfaces.
4. Hello UVM, phases printed.
5. Factory & overrides.
6. uvm_sequence_item + base sequence.
7. Driver pulling items, no DUT.
8. Add a monitor + analysis port.
9. Add a scoreboard.
10. Add covergroup + cross.
11. Two-agent env.
12. Config DB deep dive.
13. Virtual sequences.
14. Objections, end-of-test, drain time.
15. Reporting & verbosity control.
16. Build first toy UVC and document it.
17. RAL basics: build a reg block by hand.
18. RAL: front-door access.
19. RAL: back-door + HDL paths.
20. RAL: built-in sequences (hw_reset, bit_bash, mem_walk).
21. Introduce DUT (small RTL: APB slave with regs).
22. Write smoke + directed + random tests.
23. Coverage closure session — hit the holes.
24. Refactor agent → reusable UVC.
25. USB spec study — Chapter 8 (packets).
26. USB spec study — Chapter 9 (device framework).
27. Implement USB packet sequence item + driver skeleton.
28. Implement USB monitor + CRC checker.
29. Implement USB scoreboard + transaction layer.
30. Capstone polish + write `USB_UVC_README.md`.

Tick each session off in a journal. If you skip, redo, don't fake.

---

## 11. Self-Diagnostic — Are You Actually Learning UVM?

Ask yourself weekly:

- Can I rebuild last week's testbench from a blank file?
- Can I explain `uvm_config_db` set/get scoping to a junior?
- Did I push code to git this week?
- Did I find at least one real bug (in my TB or in the DUT)?
- Did I close at least one coverage hole this week?

If three or more answers are "no," return to section 2 of `LEARN.md`
and shrink your scope.
