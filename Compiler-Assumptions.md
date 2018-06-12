# Introduction

To allow for better optimizations in the general case, the compiler makes various assumptions. This is an attempt to document these assumptions more fully.

# Details

When dealing with abstract values in "pure scope" evaluation, Prepack makes the following assumptions.

- Name references are assumed to never throw
- Property reads are assumed to be side effect free. We support getters only if they are side-effect free.
- [[toString and valueOf]] are assumed to be side-effect free.
- instanceof is assumed to never throw

General:
- "undefined", "NaN" and "Infinity" have not been externally redefined.
- Object, Array, String, Number and Boolean have not been redefined. Standard methods on Object, Array, String, Number and Boolean have not been redefined in a way that breaks the original contract.