# Way — A Directional Dataflow Programming Language

> *"Data does not jump. It flows."*

## Abstract

Way is a general-purpose programming language built around a single, coherent primitive: **directional data flow**. Rather than adopting the conventional assignment model inherited from mathematics (`b = a + 3`), Way treats computation as the movement of data through a directed graph of transformations, expressed in source code as left-to-right pipelines using the `->` operator.

This document describes the foundational vision, design principles, and core concepts of the Way language. It is not a formal specification; it is a statement of intent and a basis for discussion.

---

## 1. Motivation

### 1.1 The Directionality Problem

Every mainstream imperative programming language inherits its assignment syntax from mathematical notation:

```
b = a + 3
```

This reads, in natural language, as *"b is equal to the result of a plus 3"* — a declarative statement about equality. Yet its operational meaning is the opposite: *"compute `a + 3`, then store the result in `b`"*. The reader must mentally reverse the direction of data movement to understand the execution order.

This cognitive inversion is so pervasive that most programmers no longer notice it. But it constitutes a fundamental misalignment between the notation and the underlying computational model.

Motorola 68000 assembly was more honest:

```asm
MOVE.L  source, destination
```

Data moved from left to right, exactly as written. The notation described the operation faithfully.

Way restores this honesty at the level of a high-level language.

### 1.2 The Composition Problem

Modern languages provide multiple, syntactically distinct mechanisms for operations that are semantically identical: data entering a transformation and a result emerging from it.

- Assignment: `b = a + 3`
- Function application: `c = f(b)`
- Destructuring: `[x, y] = g(c)`
- Chaining: `h(g(f(a + 3)))`

Each form requires different syntax, different mental parsing, and different conventions. The programmer must switch between notational modes to express what is, conceptually, a single thing: **data flowing through a sequence of transformations**.

Way unifies these under one operator.

---

## 2. Core Design Principles

**I. Data flows left to right.**
The `->` operator is the sole primitive for expressing the movement of data. Source is always on the left; destination is always on the right.

**II. Everything is a pipeline stage.**
Values, expressions, functions, and destructuring targets are all valid stages in a pipeline. There is no syntactic distinction between "storing a value" and "passing it to a function."

**III. Topology implies concurrency.**
Pipelines that do not share a dependency edge are independent by definition and may be executed in parallel by the runtime without explicit programmer intervention.

**IV. Storage is semantic; display is personal.**
Source files store a canonical, minified abstract representation of the program's semantics. The rendered form — syntax style, indentation, operator symbols — is a per-developer preference that does not affect the stored artifact. Version control diffs reflect semantic changes only.

**V. The language is accessible without being a toy.**
Way is designed to be legible to non-programmers — game designers, technical artists, domain specialists — while remaining expressive enough for systems-level work.

---

## 3. Language Concepts

### 3.1 The Pipeline Operator

The `->` operator expresses directional data flow:

```way
a + 3 -> b
```

This reads: *"compute `a + 3`, and let the result flow into `b`."* The named destination `b` is a label on the value for subsequent reference; it does not interrupt the flow.

### 3.2 Pipeline Composition

Stages chain naturally:

```way
a + 3 -> squareRoot -> b
```

The output of the expression `a + 3` flows into the function `squareRoot`, and the result is bound to `b`. No parentheses, no intermediate variable declarations, no syntactic mode switching.

### 3.3 Multiple Return Values

Functions may produce multiple outputs. The destination of a pipeline may be a structured target:

```way
a + 3 -> decompose -> [integer, remainder]
```

The two outputs of `decompose` flow into `integer` and `remainder` respectively. Unwanted outputs may be discarded explicitly:

```way
a + 3 -> decompose -> [integer, _]
```

There are no tuples, no unpacking syntax, no `std::tie`. The shape of the destination mirrors the shape of the output naturally.

### 3.4 Fan-Out and Implicit Threading

A pipeline value may be sent to multiple downstream stages simultaneously. Continuation lines share the output of the most recent named value:

```way
[2, 5, 4] -> normalize -> normalVector
           -> print
           -> draw
```

Here, `normalVector` receives the result of `normalize`. The subsequent `-> print` and `-> draw` lines operate on the same value — the implicit cursor — without requiring the programmer to repeat the name. The indentation communicates the fan-out topology visually.

This pattern expresses, without additional syntax, what in conventional languages requires three separate statements and three repetitions of the variable name.

### 3.5 Conditional Branching

Conditions are pipeline stages that route data to one of two continuations:

```way
playerPosition -> distanceFrom(enemy) -> distance
-> lessThan 10m -> [ triggerAlarm -> playSound
                   | relax        -> ambientMusic ]
```

The `[` `|` `]` construct expresses a conditional fork: the left branch executes when the condition holds; the right branch (the `|` clause) executes otherwise. Both branches receive the same upstream value and may continue as independent pipelines.

The `/` shorthand is available for inline, single-expression branches:

```way
playerPosition -> distanceFrom(enemy) -> lessThan 10m -> alarm / rest
```

### 3.6 Units as First-Class Values

Way treats physical and logical units as part of the type system. Numeric literals may carry a unit annotation:

```way
10m -> toPixels -> screenDistance
5kg * acceleration -> force
playerSpeed -> [if > 120km/h] -> overspeedWarning
```

Unit compatibility is checked at compile time. Dimensional analysis is performed automatically. This is of particular value in domains — game development, simulation, physical modelling — where the conflation of unit-less numbers is a persistent source of error.

### 3.7 Implicit Concurrency

In Way, concurrency is not a programmer-declared property. It is a structural consequence of the dataflow graph.

Two pipeline stages with no directed path between them carry no data dependency. The runtime is therefore free — and expected — to execute them in parallel:

```way
inputVector -> normalize -> normalVector
                         -> print      # no dependency on draw
                         -> draw       # no dependency on print
```

`print` and `draw` may execute concurrently. No thread primitives, no mutex declarations, no `async`/`await` annotations are required. The programmer expresses *what* must happen and *in what order data flows*; the runtime determines the execution schedule.

This model eliminates an entire class of concurrency errors that arise from manually managed threads sharing mutable state.

---

## 4. Representation Model

### 4.1 Semantic Storage

Way source files do not store text. They store a canonical serialisation of the program's **abstract syntax graph** — a structured, compact, unambiguous representation of program semantics. This canonical form is the artifact that version control systems track, that compilers consume, and that tools process.

There is no "canonical text format" in the traditional sense. There is only canonical meaning.

### 4.2 Personalised Display

Each developer interacts with Way source through a **display layer** — a configurable rendering of the underlying semantic graph into a human-readable surface syntax. Display preferences are stored per-developer and include:

- Choice of pipeline operator symbol (`->`, `|>`, `⟶`)
- Indentation style and width
- Identifier casing conventions
- Branching notation style

Two developers may look at identical program semantics and see syntactically different text. Neither view is more correct than the other; both are faithful renderings of the same underlying structure.

### 4.3 Consequences for Collaboration

This model eliminates style-related friction from collaborative development entirely:

- **No style wars.** Tabs versus spaces, brace placement, line length — these are display preferences, not stored properties. They cannot conflict.
- **No formatting commits.** Version control history contains only semantic changes.
- **No linting for style.** Linters become semantic tools, not syntactic ones.
- **Merge conflicts are semantic.** Conflicts reflect genuine logical disagreement, not incidental textual overlap.

### 4.4 Visual and Textual Views

The display layer supports two rendering modes, switchable at any time (e.g. via the Tab key in a compatible editor):

- **Textual view** — the pipeline syntax described in this document, rendered according to the developer's display preferences.
- **Visual view** — a node-graph representation of the same semantic content, in the style of visual programming environments.

The visual view is generated *from* the semantic graph, not the other way around. The textual form is not a serialisation of the visual form. Both are viewports into the same underlying structure.

Debugging in the visual view highlights active nodes and edges. Debugging in the textual view highlights active pipeline stages. Both reflect the same execution state.

---

## 5. Target Domains

Way is a general-purpose language. However, its design is particularly well-suited to domains where data transformation pipelines are the dominant computational pattern:

- **Game development and real-time simulation** — entity behaviour, physics pipelines, event propagation
- **Technical art and procedural content** — shader-adjacent computation, geometry processing, asset pipelines
- **Level and scenario design** — accessible scripting for non-programmer domain specialists
- **Signal processing and data pipelines** — audio, sensor data, stream transformation
- **Scientific and physical modelling** — where unit safety and dimensional analysis are essential

The language's accessible surface syntax makes it legible to domain specialists who are not professional programmers, while its type system, unit model, and implicit concurrency make it suitable for production use.

---

## 6. Relationship to Existing Work

Way draws on a number of existing ideas without being reducible to any of them:

- **Dataflow programming** (Dennis, 1974; Kahn Process Networks) — the foundational paradigm, but previously realised only in visual tools (LabVIEW) or domain-specific academic languages (SISAL, Lucid).
- **Unix pipes** — the cultural precedent for left-to-right composition, but limited to byte streams between processes.
- **Functional composition and `|>` operators** (F#, Elixir, Haskell's `&`) — directional composition at the expression level, but not as the fundamental assignment model.
- **Projectional editors** (JetBrains MPS, Hazel, Unison) — semantic storage with structured editing, but without personalised display as an explicit design goal.
- **Visual programming environments** (Unreal Blueprints, LabVIEW, Max/MSP) — node-graph representations of dataflow, but without a faithful textual equivalent or version-control-friendly storage.

Way's contribution is the unification of these ideas into a coherent language design in which directional flow is not a library feature or a syntactic convenience, but the fundamental computational model.

---

## 7. Status

Way is currently in the **vision and design phase**. No compiler or interpreter exists yet. This document represents the foundational design intent and is subject to revision as the language design matures.

Contributions, critique, and discussion are welcome. The language is being developed openly at:

**https://github.com/TomCarton/way**

---

## 8. A Note on Naming

The name *Way* is intentional and operates on several levels. In its most direct sense, the `->` operator shows *the way* data travels. More broadly, Way represents a new *way* of thinking about the relationship between notation and computation — one in which the code reads as the machine executes, and the flow of data is never hidden behind a layer of mathematical convention.

The file extension `.w` reflects the same philosophy: minimal, unambiguous, direct.

---

*This document was written in June 2023. The Way language concept is the original work of Thomas Carton through years.*