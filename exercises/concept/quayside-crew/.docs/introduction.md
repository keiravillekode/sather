# Partial Classes

In Code Inclusion, `ROBOT_BASE` was an ordinary class that other classes happened to include.
Often the class being included is not meant to be used alone at all.
It is a set of shared parts with a gap in it, which each class that includes it fills in its own way.

A bakery's pies show the idea.
Every pie is labelled and priced the same way, but each kind has its own filling and its own weight.

## A class only for including

```sather
partial class PIE is

   stub filling : STR;
   stub grams : INT;

   label : STR is
      return filling + " pie";
   end;

   cents : INT is
      return 250 + grams * 2;
   end;

end; -- partial class PIE
```

`partial class` says that `PIE` exists to be included, and for nothing else.

## Stubs

A `stub` is a routine with no body: a signature, ending at the semicolon.
It says "whoever includes this must write one of these".

The other routines can call a stub as though it were there.
`label` calls `filling`, and `cents` calls `grams`, though `PIE` itself has neither.

## Filling the gap

```sather
class APPLE_PIE is

   include PIE;

   filling : STR is return "Apple"; end;

   grams : INT is return 180; end;

end; -- class APPLE_PIE
```

`APPLE_PIE` gets `label` and `cents` from `PIE`, and they call the `filling` and `grams` written here.
So `APPLE_PIE::label` is `"Apple pie"`, and `APPLE_PIE::cents` is 610.

A second kind of pie includes `PIE` too and writes its own two routines.
The labelling and pricing are written once, and every pie uses them.

## What the compiler checks

Leave a stub unwritten and the program does not compile:

```text
Unimplemented stub: APPLE_PIE::grams:INT
```

A partial class cannot be used directly either.
There is no `#PIE`, no `PIE::label`, and no variable of type `PIE`.

## A partial class is not a type

Like any include, `include PIE` copies code and says nothing about what a class can be used as.
An array that holds apple pies and steak pies together still needs an abstract class for its type:

```sather
abstract class $BAKED is
   label : STR;
   cents : INT;
end; -- abstract class $BAKED

class APPLE_PIE < $BAKED is

   include PIE;

   ...

end; -- class APPLE_PIE
```

The two work together.
`< $BAKED` promises that an `APPLE_PIE` has a `label` and a `cents`, and `include PIE` is where they come from.
