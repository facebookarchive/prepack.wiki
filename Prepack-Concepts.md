# Prepack Concepts

TODO: Add lots of examples.

## Residual code

By default, Prepack only attempts to analyze and optimize the global code. All referenced functions, e.g. callbacks that get installed, are called "residual function". Prepack does not attempt to analyze and optimize them by default. Prepack simply carries them over into the prepacked code, only doing some simple replacements/renamings in their bodies to reflect changes in the optimized code.

If you want to avoid that Prepack analyzes and optimizes code in an otherwise analyzed and optimized code block, use `__residual` or `__residual_unsafe`.

## Abstract value

https://github.com/facebook/prepack/wiki/Unknown-Abstract-value
https://github.com/facebook/prepack/wiki/Unknown-Abstract-function-value
Create abstract values from interpreted code via `__abstract`, `__abstractOrNull`, `__abstractOrNullOrUndefined`, `__abstractOrUndefined`. Use `__isAbstract` to check if a value is abstract.
`__assumeDataProperty`

## Simple object

A simple object has no property getters or setters. When unknown properties of a simple abstract object are accesses, Prepack returns fresh abstract values.

https://github.com/facebook/prepack/wiki/Marking-an-object-as-simple
Use `__makeSimple` to make an object simple.

## Partial object

Prepack raises an error when accessing absent properties on objects marked as partial.

https://github.com/facebook/prepack/wiki/Partially-unknown-object
Use `__makePartial` to make an object partial.

## Final object

Any attempt to perform mutations on a final object is an error. 
This is similar to a frozen object, but doesn't generate an actual `Object.freeze` call.

Use `__makeFinal` to make an object final.

## Havoced object

TODO

## Pure scope

TODO
Invoke via `__evaluatePureFunction`; optimized functions are also evaluated in a pure scope.

## Optimized function

https://github.com/facebook/prepack/wiki/Optimized-function
Use `__optimize` in analyzed code to instruct Prepack to optimize a function.