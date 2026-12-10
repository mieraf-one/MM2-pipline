# MM2 Common Variable Renamer

A common variable renamer written in MM2. It renames variables shared between two patterns so both patterns use disjoint `(var N)` variable indices.

---

## Features

1. **Simple patterns**: Renames shared variables between basic patterns, like `(Inheritance $a $b)` and `(Inheritance $b $c)`.
2. **Multiple & identical patterns**: Renames all shared variables when two patterns share several or all variables.
3. **Duplicate occurrences**: Reuses the same new variable index when a shared variable appears multiple times in pattern 2 (e.g. `(Same $a $a)` → `(Same (var 2) (var 2))`).
4. **Nested patterns**: Renames shared variables at any nesting depth, including nested expressions at the head (e.g. `(((B $a) $b) $c)`).
5. **Empty patterns & sub-lists**: Keeps empty patterns `()` and empty nested expressions `(() ())` cleanly untouched.
6. **Fast path when no common vars**: Returns pattern 2 as-is if the two patterns share no variables.
7. **Pre-indexed `(var N)` & gap checking**: Supports both standard `$a` variables and pre-indexed `(var N)` variables, skipping taken indices so new names never collide.
8. **Clean memory**: Removes all `DEF` rules and temporary helper facts from memory when done.

---

## Format

### Input Format
Each renaming task is defined as:
```metta
(RENAME-COMMON <id> <pattern1> <pattern2>)
```
- `<id>`: Unique name or identifier (e.g. `p1`, `t1`).
- `<pattern1>`: First pattern in `$var` or `(var N)` format (e.g. `(Inheritance $a $b)`).
- `<pattern2>`: Second pattern in `$var` or `(var N)` format (e.g. `(Inheritance $b $c)`).

**Example:**
```metta
(RENAME-COMMON p1 (Inheritance $a $b) (Inheritance $b $c))
```

### Output Format
Renamed result as:
```metta
(RENAMED-COMMON <id> <indexed-p1> <renamed-p2>)
```
- `<id>`: The matching identifier from the input.
- `<indexed-p1>`: First pattern in indexed `(var N)` format.
- `<renamed-p2>`: Second pattern in `(var N)` format with common variables renamed.

**Example:**
```metta
(RENAMED-COMMON p1 (Inheritance (var 0) (var 1)) (Inheritance (var 3) (var 2)))
```

*(The original `(RENAME-COMMON ...)` input fact is also kept in the output.)*

### Notes
- Keep each `<id>` unique.
- Do not mix `$var` and `(var N)` within the same input.
- `<pattern2>` should be an expression/list (not a bare variable like `$a`).

---

## Files

- **`rename-common.metta`**: The variable-renaming rules.
- **`test.metta`**: The test inputs (`t1` through `t19`).
- **`output.metta`**: The output file with the results.

---

## How to Run the Tests

### From the main folder (`rename-common-vars`)
```bash
mork run rename-common.metta --aux-path test.metta output.metta
```
