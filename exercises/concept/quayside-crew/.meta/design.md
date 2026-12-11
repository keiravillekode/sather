# Design

## Goal

Introduce `partial class` and `stub`: a class written only to be included, with gaps that each including class must fill.
It is the second half of `code-inclusion`, and the nearest thing in Sather to a mixin or a trait.

A work crew fits because everyone's shift has the same shape, and only the job in the middle differs.

## Learning objectives

- Include a partial class and write the routines its stubs ask for.
- Write a routine in a partial class that calls a stub.
- Know that a missing stub is a compile-time error.
- Know that a partial class is not a type, and pair it with an abstract class when one is needed.

## Out of scope

- Declaring a new stub.
  `SHIFT`'s two are given, because adding one would break the classes from task 1 until each was updated, and the tasks could not be checked one at a time.
- Filling a stub with an attribute, renaming, and several partial classes in one class, in about.md only.
- The messages for using a partial class directly, which are in the introduction but cannot be tested, since a test that provoked one would not compile.

## Concepts

- `partial-classes`

## Prerequisites

- `code-inclusion`: `include`, and that including is not subtyping.
  It brings `abstract-classes` with it, for `$CREW`.
- `classes-with-state`: `attr`, `create`, `new` and `SAME`, which `SHIFT` uses.

## Task 1 and compiling

The stub leaves the three classes out, because writing them is the lesson.
Until task 1 adds them, the tests do not compile, so the exercise is accretive via task 1, as `circus-acts` is.

Task 1's tests call only `name`, `job` and `rate`.
`crates` and `report` still raise at that point, so their tests wait for task 2.

## Analyzer

None yet.
Worth catching: `crates` or `report` written in each of the three classes instead of once in `SHIFT`, which passes every test and misses the point.
