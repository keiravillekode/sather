# Hints

## General

- Until the three classes exist, nothing compiles, because the tests name them.
  Task 1 comes first for that reason.
- If the compiler says `Unimplemented stub`, the class it names has included `SHIFT` without writing one of the two routines.

## 1. The three jobs

- Each class needs three things: the promise after `<`, the `include`, and the two routines.
- Don't write a `create` or a `name`.
  They arrive with the include.
- The two routines must match the stubs exactly: the same names, no arguments, and the same types.

## 2. The shift

- These two bodies go in `SHIFT`, not in the three classes.
- `SHIFT` can call `rate` and `job` even though it has no body for them.
  Each class that includes it supplies its own.
- `report` should call `crates`, not work the number out again.
- A string will take a number added on to it.

## 3. The whole crew

- The array's type is `$CREW`, so only the routines `$CREW` lists can be called on its elements.
  `crates` and `name` are among them.
- `total_crates` is a running total over the array.
- For `busiest`, start with the first worker as the best so far, and replace it only when another shifts strictly more.
