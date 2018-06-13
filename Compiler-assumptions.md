# Introduction

To allow for better optimizations in the general case, the compiler makes various assumptions. This is an attempt to document these assumptions.

# General

- Names of top-level residual functions are not preserved.
- `.toString()` on functions is likely to produce slightly different output.
- The field order of prepacked objects might have changed.

# "Pure scope" assumptions.

When dealing with abstract values in "pure scope" evaluation, Prepack makes the following assumptions.

- All built-in intrinsic objects are exactly in the same configuration as they were at the end of the global code execution.
- Name references are assumed to never throw
- Property reads are assumed to be side effect free.
- `toString` and `valueOf` are assumed to be side-effect free.
- `instanceof` is assumed to never throw and to be side-effect free.
- Calls to abstract functions may not mutate any state that isn't reachable from call arguments; they may not mutate built-in intrinsic objects.
