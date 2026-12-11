# Instructions

A cargo ship is alongside, and the quayside crew is unloading it.
Everyone on the crew works a shift the same way and reports it the same way.
What differs is the job each one does, and how many crates an hour that job shifts.

The stub gives you a partial class `SHIFT`, an abstract class `$CREW`, and a `QUAYSIDE_CREW` class with a placeholder for each routine.
`SHIFT` has the worker's name and a `create` that takes it, and two stubs: `job` and `rate`.

## 1. The three jobs

Write three classes between `$CREW` and `QUAYSIDE_CREW`.
Each one is a `$CREW`, includes `SHIFT`, and writes the two routines `SHIFT` asks for.

| Class | `job` | `rate` |
| --- | --- | --- |
| `CRANE_DRIVER` | `"crane driver"` | 20 |
| `TALLY_CLERK` | `"tally clerk"` | 45 |
| `LASHER` | `"lasher"` | 12 |

Each is made with the worker's name, which `SHIFT` already takes care of:

```sather
mere ::= #CRANE_DRIVER("Mere");
mere.name
-- => "Mere"
mere.job
-- => "crane driver"
mere.rate
-- => 20
```

## 2. The shift

Finish `SHIFT`, so that all three classes get these two routines without writing either.

`crates` takes a number of hours and answers how many crates the worker shifts in that time.

```sather
mere.crates(2)
-- => 40
```

`report` takes a number of hours and answers the worker's name, job and crates.

```sather
mere.report(2)
-- => "Mere, crane driver: 40 crates"
```

## 3. The whole crew

`QUAYSIDE_CREW` has two routines, each taking the crew as an `ARRAY{$CREW}` and a number of hours.

`total_crates` answers how many crates the crew shifts between them.

```sather
crew : ARRAY{$CREW} := |#CRANE_DRIVER("Mere"), #TALLY_CLERK("Sione")|;
QUAYSIDE_CREW::total_crates(crew, 2)
-- => 130
```

`busiest` answers the name of the worker who shifts the most.
If two shift the same, it is whichever comes first in the array.
There is always at least one worker.

```sather
QUAYSIDE_CREW::busiest(crew, 2)
-- => "Sione"
```
