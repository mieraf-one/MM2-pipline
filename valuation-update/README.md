# MM2 New Valuation

A fast, N-ary, arbitrary-depth nested pattern valuation extractor written in MM2.

---

## Features

1. **Simple flat patterns**: Extracts variable bindings from basic patterns like `(Inheritance $a $b)`.
2. **N-ary patterns**: Works on any number of arguments (`1-arg`, `2-arg`, `5-arg`, `10-arg`, etc.), without fixed pair or triplet limits.
3. **Nested patterns**: Extracts variables from nested sub-expressions at any depth, such as `(Inheritance $a (Evaluation $b (like (we $c) $d)))`.
4. **Head & repeated variables**: Supports variables in head position (`($rel $x)`) and repeated variables (`(Same $x $x)`).
5. **Bare root variables**: Handles standalone variables without parentheses (`$whole`).
6. **Constant & empty patterns**: Handles full constants (`foo`, `(Inheritance a b)`), empty `()`, and empty sub-expressions `(A () $x)` — emitting `(valuation-satisfying-set ...)` when a constant matches a `FACT`.
7. **Zero-request guard**: Exits immediately in 3 steps if no `(valuation ...)` requests are present.
8. **Multiple patterns**: Processes multiple `(valuation ...)` patterns together in one run.
9. **Self-bindings included**: Outputs both concrete matched values and the `(var k) (var k)` self-binding needed by later pipeline stages.
10. **Clean memory**: Automatically removes all temporary facts and `DEF` rules at `f100` when done.

---

## Format

### Input Format
Each valuation request and knowledge-base fact is defined as:
```metta
(valuation <id> <pattern>)
(FACT <expression>)
```
- `<id>`: Unique name or identifier (e.g. `p1`, `p2`).
- `<pattern>`: Pattern to match (constant, bare variable, flat expression, or nested expression).
- `<expression>`: Fact stored in the space to match against `<pattern>`.

**Example:**
```metta
(valuation p1 (Inheritance $a (we $b)))
(FACT (Inheritance ela (we coffee)))
```

### Output Format
For patterns with variables, the engine emits the pattern record and variable bindings:
```metta
(valuation-pattern <id> <pattern>)
(valuation-binding <id> <path> (var <index>) <value>)
(valuation-binding <id> <path> (var <index>) (var <index>))
```
- `<id>`: Matching identifier from the input.
- `<path>`: Nested position path (`root`, `(root arg/1)`, `((root arg/2) arg/1)`, ...).
- `(var <index>)`: Zero-based variable index from the pattern.
- `<value>`: Matched value extracted from `(FACT ...)`.

**Example:**
```metta
(valuation-pattern p1 (Inheritance $a (we $b)))
(valuation-binding p1 (root arg/1) (var 0) ela)
(valuation-binding p1 (root arg/1) (var 0) (var 0))
(valuation-binding p1 ((root arg/2) arg/1) (var 1) coffee)
(valuation-binding p1 ((root arg/2) arg/1) (var 1) (var 1))
```

*(For 0-variable constant patterns that match a `FACT`, it outputs `(valuation-satisfying-set <id> <pattern>)`. Original `(FACT ...)` facts are also kept in the output.)*


## How to Run the Tests

### Run the built-in example
```bash
mork run valuation.metta
```