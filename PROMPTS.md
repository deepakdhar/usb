# Short, Specific Learning Prompts & Keywords

Copy-paste these into an AI assistant, a search bar, a notebook, or a
rubber duck. They are deliberately **short** and **specific**, designed
to advance one goal at a time from `LEARN.md`.

Categories:
1. Universal learning prompts (works for any topic)
2. Concept prompts (UVM & verification)
3. Code prompts (UVM & SystemVerilog)
4. Architecture prompts (UVM testbench, UVC, RAL)
5. Project / "ship spectacular" prompts
6. Debugging & failure-mode prompts
7. Keyword cheat-sheets

---

## 1. Universal Learning Prompts

Plug `<TOPIC>` with whatever you are learning.

- "Explain `<TOPIC>` in one sentence to a 12-year-old."
- "What problem does `<TOPIC>` solve that the previous approach did not?"
- "List the 5 most important keywords in `<TOPIC>` and define each in 1 line."
- "Draw the block diagram of `<TOPIC>` and label every box."
- "What are the three most common mistakes beginners make with `<TOPIC>`?"
- "Give me the **smallest** working code example of `<TOPIC>` (under 30 lines)."
- "What is the canonical source for `<TOPIC>`? Just the title."
- "Quiz me with 10 questions on `<TOPIC>`, hardest last, no answers yet."
- "Now grade my answers and explain only the ones I got wrong."
- "If I had to teach `<TOPIC>` in 5 minutes, what is the outline?"
- "What is a **non-obvious** insight about `<TOPIC>` that experts know?"
- "Compare `<TOPIC>` with `<ALTERNATIVE>`: when to use which, in a table."
- "What's the next thing I should learn **after** `<TOPIC>` and why?"
- "Suggest a 1-weekend project that forces me to use `<TOPIC>` end-to-end."

---

## 2. UVM Concept Prompts

- "Why does UVM exist? What does it standardize that VMM/OVM/ad-hoc TBs did not?"
- "Explain the UVM phase mechanism. Why is `build_phase` top-down and `connect_phase` bottom-up?"
- "Difference between `uvm_object` and `uvm_component` — when do I use which?"
- "What is the **factory** for, in one sentence, and what would break without it?"
- "Compare `set_type_override_by_type` vs `set_inst_override_by_name`."
- "When do I use an analysis port vs a TLM FIFO vs a blocking put port?"
- "What is the difference between a sequence and a sequencer?"
- "Explain virtual sequence vs virtual sequencer in 3 lines."
- "What is `p_sequencer` vs `m_sequencer`? Pitfalls of each?"
- "Why are objections needed? What is a drain time?"
- "Active vs passive agent — what does each contain and why?"
- "What is RAL's mirror, desired, and actual value? Give a scenario for each."
- "Front-door vs back-door access: pros, cons, when illegal."
- "How does `uvm_config_db` resolve wildcards and precedence?"

---

## 3. UVM / SystemVerilog Code Prompts

- "Show the **minimum** UVM hello world: one test, one env, prints in `run_phase`."
- "Write a `uvm_sequence_item` with 3 randomized fields and `do_copy`/`do_compare`."
- "Show a base sequence and 2 derived sequences (smoke, stress) using `\`uvm_do_with`."
- "Show the exact `uvm_config_db::set/get` calls to pass a `virtual interface` from `top` to every driver."
- "Write a `uvm_monitor` that samples a clocked interface and publishes via `analysis_port`."
- "Write a scoreboard that subscribes to two analysis ports and compares transactions."
- "Show a covergroup with 3 coverpoints and 1 cross, with illegal_bins."
- "Write the smallest `uvm_reg_block` with 2 registers and a `uvm_reg_adapter` for APB."
- "Show how to do a back-door write using `add_hdl_path` and `poke`/`peek`."
- "Demonstrate `\`uvm_do_on_with` to launch a sequence on a remote sequencer from a virtual sequence."
- "Refactor this driver to be parameterizable across transaction types."
- "Add a report catcher that demotes a specific `UVM_ERROR` to `UVM_INFO`."

---

## 4. Architecture Prompts

- "Draw the full UVM testbench hierarchy for a 2-agent env with RAL, and label every TLM connection."
- "Who creates the virtual interface and who consumes it? Trace the lifecycle from `top` to the driver."
- "Show the directory layout for a reusable UVC: `src/`, `seq_lib/`, `tests/`, `examples/`, `docs/`."
- "Explain ownership: env owns agents owns driver/monitor/sequencer — what does the test own?"
- "Where does the predictor live: in scoreboard, in monitor, or standalone? Trade-offs?"
- "How do I layer a high-level transaction sequence on top of a low-level packet sequence?"
- "How should a UVC expose configuration vs internal knobs? Show a `uvm_object` config class."
- "What changes when an agent flips from active to passive? Code diff please."

---

## 5. "Ship Spectacular" Project Prompts

- "Given my level-5 skills in `<A>` and `<B>`, propose 3 weekend projects that combine them in an unusual way."
- "Critique this project idea: novelty, scope, demo appeal, learning value. Cut features."
- "Write the README and screenshot caption for this project **before** I write the code."
- "What is the smallest end-to-end slice I can demo in 4 hours?"
- "Which **one** dimension of this project should I 10x: speed, UX, correctness, visualization?"
- "Suggest a 1-page write-up structure: problem, approach, trade-offs, result, what's next."
- "Predict the 3 biggest risks of this project and a mitigation for each."

USB UVC specific:
- "Design the transaction class hierarchy for USB 2.0 packets at PID granularity."
- "What is the minimum set of sequences to demonstrate enumeration of a HID device?"
- "Sketch the scoreboard for control transfers including SETUP/DATA/STATUS phases."
- "Which USB error injection scenarios maximize functional coverage with minimum tests?"

---

## 6. Debugging & Failure-Mode Prompts

- "My objection is never dropped — list the 5 most likely causes."
- "Why would `uvm_config_db::get` return 0? Top 5 reasons with one-line fixes."
- "My factory override isn't taking effect — what should I check, in order?"
- "Why does my sequence finish before items reach the driver?"
- "Coverage is 100% but a real bug shipped — what coverage holes did I miss?"
- "Random seed reproduces sometimes, not always — what non-determinism leaked in?"
- "Predict failure mode if I comment out `super.build_phase(phase)`."
- "Predict failure mode if I forget `\`uvm_component_utils` on a component class."

---

## 7. Keyword Cheat-Sheets

### UVM core
`uvm_test`, `uvm_env`, `uvm_agent`, `uvm_driver`, `uvm_monitor`,
`uvm_sequencer`, `uvm_sequence`, `uvm_sequence_item`, `uvm_scoreboard`,
`uvm_subscriber`, `uvm_analysis_port`, `uvm_analysis_imp`,
`uvm_tlm_fifo`, `uvm_config_db`, `uvm_resource_db`, `uvm_factory`,
`uvm_component_utils`, `uvm_object_utils`, `uvm_info`, `uvm_error`,
`raise_objection`, `drop_objection`, phase, virtual sequence,
virtual interface, active/passive, factory override.

### UVM RAL
`uvm_reg`, `uvm_reg_block`, `uvm_reg_map`, `uvm_reg_field`,
`uvm_reg_adapter`, `uvm_reg_predictor`, mirror, desired, actual,
front-door, back-door, `add_hdl_path`, `uvm_reg_hw_reset_seq`,
`uvm_reg_bit_bash_seq`, `uvm_mem_walk_seq`.

### SystemVerilog (verification slice)
class, extends, virtual, super, this, `$cast`, rand, randc,
constraint, solve before, `randomize() with`, interface, modport,
clocking block, virtual interface, mailbox, semaphore, fork/join,
fork/join_any, fork/join_none, event, covergroup, coverpoint, cross,
bins, illegal_bins, ignore_bins, sample(), assert property,
cover property, sequence (SVA), property.

### USB (capstone)
PID, SOF, SETUP, IN, OUT, DATA0, DATA1, ACK, NAK, STALL, NYET, PRE,
PING, SPLIT, CRC5, CRC16, NRZI, bit-stuffing, EOP, J/K state,
endpoint, pipe, configuration, interface, alternate setting,
control/bulk/interrupt/isochronous transfer, descriptor (device,
config, interface, endpoint, string), enumeration, address, suspend,
resume, remote wakeup, LPM, UTMI, ULPI.

### Coverage
coverage closure, coverpoint, cross, illegal_bins, ignore_bins,
auto_bin_max, transition bins, weight, comment, type_option,
option.per_instance, `sample()`, functional vs code vs assertion
coverage.

### Architecture/code-quality
SOLID, single-responsibility, dependency injection, factory pattern,
observer pattern (analysis ports == observer), open-closed, layering,
ownership, lifecycle, reusability, parameterization.

---

## 8. How to Use This File

1. Pick the smallest unknown from `UVM_LEARNING.md`.
2. Grab one prompt from above that matches the unknown.
3. Run one loop of the algorithm in `LEARN.md` (SCOPE → SHIP).
4. Add any new useful prompt **back into this file** at the bottom of
   its section. The file is a living artifact.

Anti-pattern: hoarding prompts without executing on them. A prompt that
isn't used this week should be deleted.
