# SAT Solver Engine: From Boolean Logic to CDCL Optimization

This repository contains a complete, highly optimized Boolean Satisfiability (SAT) solver written in C++. It is designed to take complex, real-world computational problems, translate them into a standardized mathematical format, and solve them using advanced algorithmic heuristics.

The architecture is modularized into four distinct stages, moving from naive evaluation to state-of-the-art conflict-driven learning, and finally to real-world NP-Complete problem solving.

## Repository Structure

* **SATSolver_with_Tseitin**: The frontend parser. Implements Tseytin encoding to convert any arbitrary, deeply nested boolean formula into strict Conjunctive Normal Form (CNF) without memory explosion.
* **DPLL**: The baseline execution engine using the Davis-Putnam-Logemann-Loveland algorithm with chronological backtracking.
* **CDCL**: The optimized execution engine utilizing Conflict-Driven Clause Learning, Implication Graphs, and non-chronological backjumping for massive performance gains.
* **NPComplete**: Application modules that translate classic NP-Complete problems (Minimum Set Cover and Graph Coloring) into boolean formulas to be fed into the core engines.

---

## Phase 1: The Frontend Translator (Tseytin Encoding)

SAT engines are highly optimized to read only one specific format: **Conjunctive Normal Form (CNF)**, which is an "AND of ORs" (e.g., $(A \lor \neg B) \land (C \lor D)$). 

If you attempt to convert an arbitrary nested boolean formula into CNF using standard mathematical distributive laws, the formula's size will grow exponentially ($O(2^n)$). A formula with just a hundred variables would crash the system's memory before the solver even started.

To solve this, the `SATSolver_with_Tseitin` module uses **Tseytin Encoding**. 

### How Tseytin Encoding Works in Linear Time
Instead of multiplying terms out, Tseytin encoding traverses the Abstract Syntax Tree of the formula and introduces a brand new "auxiliary" (temporary) variable at every single logical gate. By linking the inputs and outputs of each gate to this new variable, the size of the formula grows strictly linearly ($O(N)$) relative to the original input.

The module hardcodes standard CNF blocks for each gate type based on mathematical truth tables:

* **The AND Gate** ($X = A \land B$): Generates exactly 3 clauses. 
    If $X$ is True, both $A$ and $B$ must be True. If $X$ is False, at least one of $A$ or $B$ is False.
    $$(\neg X \lor A) \land (\neg X \lor B) \land (X \lor \neg A \lor \neg B)$$

* **The OR Gate** ($X = A \lor B$): Generates exactly 3 clauses.
    $$(X \lor \neg A) \land (X \lor \neg B) \land (\neg X \lor A \lor B)$$

* **The NOT Gate** ($X = \neg A$): Generates exactly 2 clauses.
    $$(\neg X \lor \neg A) \land (X \lor A)$$

* **The XOR Gate** ($X = A \oplus B$): Generates exactly 4 clauses. (Handling the requirement that variables must have opposing truth values).
    $$(\neg X \lor A \lor B) \land (\neg X \lor \neg A \lor \neg B) \land (X \lor \neg A \lor B) \land (X \lor A \lor \neg B)$$

Once the arbitrary logic is flattened into CNF, it is passed to one of the two execution engines below.

---

## Phase 2: The Core Execution Engines

Both engines operate on the same fundamental rules of Unit Propagation (forcing a variable's assignment if it is the only unassigned literal left in a clause) and branching (guessing a value when stuck). The difference lies in how they handle failure.

### Engine A: The DPLL Algorithm (Chronological Backtracking)
The DPLL module is the foundational engine. It searches the decision tree methodically:
1. **Branching:** The engine picks an unassigned variable and guesses it is True.
2. **Propagation:** It cascades this decision, forcing any resulting unit clauses.
3. **Conflict:** If a contradiction is reached (a clause evaluates to completely False), DPLL realizes its guess was wrong.
4. **Chronological Backtracking:** It steps back exactly one level to the most recent guess, flips it to False, and tries again.

**The Limitation:** DPLL suffers from "amnesia." If a conflict occurs due to a bad guess made 50 steps ago, DPLL will still only backtrack one step at a time, blindly exploring and failing in a massive subtree before finally reaching the root cause.

### Engine B: The CDCL Algorithm (Conflict-Driven Clause Learning)
The CDCL module is the state-of-the-art engine that learns from its mistakes to avoid redundant work. It implements four major architectural upgrades over DPLL:

#### 1. The Implication Graph
Unlike DPLL, which only remembers current variable assignments, CDCL maintains a directed acyclic graph in memory. When Unit Propagation forces a variable, CDCL draws an edge from the variables that caused the propagation to the new variable, labeling the edge with the specific Clause ID. This tracks the exact root cause of every forced assignment.

#### 2. Decision Levels and The Domino Effect
To manage the memory state efficiently, CDCL groups variables into Decision Levels on an assignment stack (the Trail) using strict rules:
* **Rule 1 (New Level):** Whenever the engine is forced to make a blind guess (a branch), the internal level counter increments. This guess starts the new level.
* **Rule 2 (Same Level):** Any variables that are forced (via Unit Propagation) strictly as a result of that guess are added to the same decision level. They represent a chain reaction (the domino effect) of the original guess, not new independent decisions.

#### 3. Conflict Analysis and Resolution
When a conflict occurs (a clause becomes empty), CDCL does not step back blindly. 
* It pauses and traverses the Implication Graph backward from the conflicting clause.
* It repeatedly applies the Binary Resolution Rule (merging clauses and eliminating clashing variables) until it isolates the specific bad decisions that caused the failure (reaching the First Unique Implication Point, or 1-UIP).
* It negates this bad state (using De Morgan's Laws) to create a brand new Learned Clause and adds it to the master formula database. This mathematically guarantees the engine will never repeat this specific sequence of mistakes.

#### 4. Non-Chronological Backjumping
Once the new clause is learned, CDCL calculates exactly how far back in time to jump.
* It analyzes the variables inside the newly learned clause and finds the level at which they were assigned.
* It identifies the highest level (which is always the current conflict level) and the second-highest level.
* It instantly deletes all assignments and memory states up to that second-highest level. By doing this, the new learned clause becomes a Unit Clause at that earlier level, immediately forcing the engine down a new, safe path and completely skipping massive portions of the search space.

---

## Phase 3: NP-Complete Problem Solving

With the engine fully optimized, the `NPComplete` module demonstrates how complex real-world logic puzzles can be translated into CNF logic gates. 

* **Graph Coloring:** Given a graph and K colors, the module generates boolean constraints asserting that every node must have exactly one color, and no two adjacent nodes can share the same color. 
* **Minimum Set Cover:** Given a universe of items and a collection of sets, the module generates constraints asserting that every item in the universe must be covered by at least one selected set, constrained by a maximum number of allowed sets.

These modules act as the translation layer, proving that by building a highly optimized SAT solver, you can programmatically resolve practically any constraint satisfaction problem in computer science.
