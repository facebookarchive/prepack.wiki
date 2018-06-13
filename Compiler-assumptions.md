# Introduction

To allow for better optimizations in the general case, the compiler makes various assumptions. This is an attempt to document these assumptions.

# Terminology

- A function is "side-effect free" if...
  - it doesn't mutate any observable state
  - it doesn't throw an exception
  - calls to the function may be omitted or duplicated

# General

- Names of functions might not be preserved.
- The field order of prepacked objects might have changed.
- `.toString()` on functions is likely to produce slightly different output.

# "Pure scope" assumptions.

When dealing with abstract values in "pure scope" evaluation, Prepack makes the following assumptions.

- All built-in intrinsic objects are exactly in the same configuration as they were at the end of the global code execution.
- Name references are assumed to never throw
- Property reads are assumed to be side effect free. If a property is backed by a getter, then the getter must be side-effect free.
- Property writes, possibly backed by setters, and calls to abstract functions may not mutate any state that isn't reachable from call arguments; in particular, they may not mutate built-in intrinsic objects.
- Property descriptors of leaked objects may not be inspected.
- `toString` and `valueOf` are assumed to be side-effect free.
- `instanceof` is assumed to never throw.
