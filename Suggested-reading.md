# Suggested reading
If you are new to the project, and want to pick up some background knowledge, here are some pointers.

## JavaScript code processing
* Prepack uses [Babel](https://babeljs.io/) to parse and generator JavaScript code. The Prepack's interpreter is directly interpreting the Babel AST.
## JavaScript semantics
* At the core of Prepack is an almost ECMAScript 5 compatible interpreter — implemented in JavaScript! The interpreter closely follows the [ECMAScript 2016 Language Specification](http://www.ecma-international.org/ecma-262/7.0/), with a focus on correctness and spec conformance. You can think of the interpreter in Prepack as a clean reference implementation of JavaScript.

## Symbolic execution
Prepack's interpreter has the ability to operate on _abstract values_ which typically arise from environment interactions. For example, `Date.now` can return an abstract value. You can also manually inject abstract values via auxiliary helper functions such as `__abstract()`. Prepack tracks all operations that are performed over abstract values. When branching over abstract values, Prepack will fork execution and explore all possibilities. Thus, Prepack implements a _Symbolic Execution_ engine for JavaScript. To deal with the state exploration problem, Prepack may join variables and heap properties, resulting in conditional abstract values. 
* [Symbolic execution on Wikipedia](https://en.wikipedia.org/wiki/Symbolic_execution)
* Original paper on symbolic execution: [Symbolic execution and program testing](https://dl.acm.org/citation.cfm?id=360252)
* Prepack keeps track of effects in branches via [transaction logs](https://en.wikipedia.org/wiki/Transaction_log).
* Prepack performs state merging at control-flow joint points, see [State joining and splitting
for  the  symbolic  execution  of  binaries](https://link.springer.com/chapter/10.1007/978-3-642-04694-0_6) and [Using state merging and state pruning to address the path explosion problem faced by symbolic execution](http://www.dtic.mil/dtic/tr/fulltext/u2/a602534.pdf) for an overview of the problem area.

## Partial evaluation
In its main mode of operation, Prepack achieves similar effects to partial evaluation, but it doesn't do so using the traditional partial evaluation approach. In any case, here are some references:
* [Partial evaluation on Wikipedia](https://en.wikipedia.org/wiki/Partial_evaluation)
* Nice online book on partial evaluation: [Partial Evaluation and Automatic Program Generation](https://www.itu.dk/~sestoft/pebook/jonesgomardsestoft-a4.pdf)

## Abstract interpretation
At this time, Prepack only makes limited use of abstract interpretation, in particular around tracking type and value domains, and to compute limited loop and recursion fixed points.
* [Abstract interpretation on Wikipedia](https://en.wikipedia.org/wiki/Abstract_interpretation)
* [Constructive Design of a Hierarchy of Semantics of a Transition System
by Abstract Interpretation](http://www.di.ens.fr/~cousot/publications.www/Cousot-TCS-02-v277p47-103-2002.pdf) (program trace semantics)
* [Abstract interpretation: a unified lattice model for static analysis of programs
by construction or approximation of fixpoints](https://dl.acm.org/citation.cfm?doid=512950.512973)

## Code generation
After interpretation has computed all relevant effects of the code, in the form of a final heap, the effects are being _serialized_ as another JavaScript program.
* Thanks to the interpreter, Prepack performs [loop unrolling](https://en.wikipedia.org/wiki/Loop_unrolling) and [constant folding](https://en.wikipedia.org/wiki/Constant_folding).
* [lambda lifting](https://en.wikipedia.org/wiki/Lambda_lifting) is applied to all residual functions that are referenced by the final heap.
* For any residual computations outside of residual functions, Prepack also performs [common subexpression elimination](https://en.wikipedia.org/wiki/Common_subexpression_elimination).