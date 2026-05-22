# The Best Learner's Algorithm

A universal, repeatable algorithm to learn **anything** (UVM, RTL, code,
architecture, languages, math, art) — then apply it and create spectacular
applications from what you learned.

> Optimize for **understanding → reproduction → variation → creation**.
> Never stop at "I understood it." Stop only at "I built something new with it."

---

## 1. The 7 Most Important Goals of Any Learning Effort

Every learning session should advance at least one of these. Tick them off
explicitly.

| # | Goal | One-line test that proves you reached it |
|---|------|-------------------------------------------|
| G1 | **Mental model** — Why does this thing exist? What problem does it solve? | Explain it in one sentence to a beginner. |
| G2 | **Vocabulary** — Know the exact names of every moving part. | Draw the block diagram and label every box without looking. |
| G3 | **Mechanism** — How does data/control flow through it, step by step? | Trace one full transaction end-to-end on paper. |
| G4 | **First principles** — Why this design and not another? | Name two alternative designs and one trade-off each. |
| G5 | **Hands-on reproduction** — Can you rebuild a minimal version? | Code a "hello world" of it from a blank file, no copy-paste. |
| G6 | **Variation & debugging** — Can you break it, fix it, extend it? | Inject a bug, predict the symptom, then verify the prediction. |
| G7 | **Creation** — Can you apply it to a new, original problem? | Ship a small project that didn't exist before you started. |

If you cannot tick G5–G7, you have **not** learned it — you have only read
about it.

---

## 2. The Algorithm (loop until G7 is reached)

```text
INPUT : topic T, current_level L (0..7)
OUTPUT: a portfolio artifact that uses T

while L < 7:
    1. SCOPE       -> write the smallest question you can answer next.
    2. SOURCE      -> pick ONE primary source (spec, paper, canonical book).
    3. SKIM        -> 10-min overview; list unknown words.
    4. STUDY       -> deep-read; redraw every diagram by hand.
    5. SPEAK       -> explain it aloud / in writing to an imaginary student
                      (Feynman technique). Note where you stutter.
    6. SIMULATE    -> code / build / draw the smallest working example.
    7. STRESS      -> break it on purpose; predict-then-observe.
    8. SHIP        -> commit code, write a 1-page note, push to repo.
    9. SPACED      -> revisit after 1d, 3d, 7d, 21d (Leitner schedule).
    L = self_assess(G1..G7)
```

The loop is fractal: apply it to a whole methodology (e.g. UVM) **and** to
every sub-component inside it (e.g. `uvm_sequencer`).

---

## 3. The 10 Universal Learning Principles

1. **One source first.** Pick the canonical reference and finish it before
   browsing tutorials. Tutorials are dessert, not dinner.
2. **Build the block diagram from memory.** If you cannot draw it, you do
   not know it.
3. **Read code with a debugger, not with your eyes.** Step through it.
4. **Type, do not copy.** Muscle memory is part of the model.
5. **Smallest possible example first.** Hello-world before hello-world-bank.
6. **Predict before you run.** Every `make`, every simulation: write the
   expected output first. The gap = your learning.
7. **Break it on purpose.** Comment out a line, swap a parameter, invert a
   condition. Watch the failure mode.
8. **Teach it within 24 hours.** A blog post, a colleague, a rubber duck.
   If the explanation has gaps, your understanding has gaps.
9. **Spaced repetition for vocabulary, project work for intuition.** Both,
   not either.
10. **Ship publicly.** A pushed commit beats a perfect note in a drawer.

---

## 4. The "Concept → Code → Architecture" Triad

For any technical topic, force yourself through all three lenses:

- **Concept lens** — *Why* (problem, abstraction, invariant).
  - Prompt: *"What goes wrong without this? What is the one invariant it
    guarantees?"*
- **Code lens** — *How* (syntax, idioms, APIs, smallest working snippet).
  - Prompt: *"Write the 20-line version. Then the 5-line version."*
- **Architecture lens** — *Where* (how it composes with neighbors,
  layering, lifecycles, ownership).
  - Prompt: *"Draw the block diagram. Mark who creates whom and who talks
    to whom."*

You only "own" a topic when you can switch lenses on demand.

---

## 5. Self-Assessment Rubric (score each topic 0–7)

- 0 — Never heard of it.
- 1 — Recognize the name.
- 2 — Can define it in one sentence (G1).
- 3 — Can name and draw its parts (G2, G3).
- 4 — Can compare it to alternatives (G4).
- 5 — Have coded a minimal working version from scratch (G5).
- 6 — Have broken it and fixed it (G6).
- 7 — Have shipped an original artifact using it (G7).

Goal: every topic on your roadmap → level **6 or 7**. Never settle for 3.

---

## 6. From Learning to "Spectacular Applications"

A spectacular application = (deep skill) × (real user) × (taste).

Pipeline:

1. **Inventory** — list every topic you have at level ≥ 5.
2. **Combine** — pick **two** of them that are rarely combined.
3. **Constrain** — give yourself a hard limit (≤ 500 LOC, ≤ 1 weekend, must
   run on a laptop). Constraints force creativity.
4. **Demo first** — write the README + screenshot before the code. If the
   demo isn't exciting on paper, kill the idea.
5. **Build the smallest end-to-end slice.** No feature creep until it
   works end-to-end.
6. **Polish one thing to 10×.** Speed, UX, visualization, or correctness —
   pick one and make it remarkable.
7. **Publish a write-up.** Problem → approach → trade-offs → result. This
   is what makes it "spectacular" to other people.

---

## 7. Daily / Weekly Cadence

- **Daily (45 min)**
  - 10 min — spaced repetition flashcards (vocabulary, syntax).
  - 25 min — one loop of the algorithm (SCOPE → SHIP).
  - 10 min — write today's note in `journal/YYYY-MM-DD.md`.
- **Weekly (2 h)**
  - Review the week's notes, update the self-assessment scores.
  - Pick next week's single biggest unknown.
  - Push a small project commit, even if tiny.

---

## 8. Anti-Patterns to Refuse

- Tutorial hopping without ever building.
- Highlighting PDFs instead of typing code.
- "I'll learn the basics first, then build" — invert it.
- Studying many topics at level 2 instead of one topic at level 6.
- Private notes that never get shipped.
- Optimizing your toolchain instead of doing the work.

---

## 9. The One-Line Version

> **Pick the smallest question, find the canonical source, build the
> smallest working example, break it, ship a note, repeat — until you have
> shipped something original.**

See [`UVM_LEARNING.md`](./UVM_LEARNING.md) for this algorithm applied to
UVM, and [`PROMPTS.md`](./PROMPTS.md) for the short, copy-paste prompts
and keywords you can feed any AI/search/study session.
