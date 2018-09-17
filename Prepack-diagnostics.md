Prepack diagnostic messages provide details on why Prepack has failed to optimize something. Typically this is because of code that makes use of some environmental value that is not known to Prepack at compile time. The error messages provide more detail of the exact situation that led to such failures.

In general, a diagnostic message also points to the source code location of the expression or statement that causes the failure, a call stack for the execution that reached the error location, as well as information on how the unknown environmental value propagated to the failure location.

## Messages that are generated during the symbolic (abstract) execution of code by Prepack  
PP0001 to be defined (fallback for all not-yet further differentiated errors)  
[PP0002 might be an object with an unknown valueOf or toString method](https://github.com/facebook/prepack/wiki/PP0002)    
[PP0003 might not be an object, hence the in/instanceof operator might throw a TypeError](https://github.com/facebook/prepack/wiki/PP0003)    
[PP0004 might be an object that behaves badly for the in/instanceof operator](https://github.com/facebook/prepack/wiki/PP0004)    
[PP0005 might not be a function](https://github.com/facebook/prepack/wiki/PP0005)    
[PP0006 eval argument must be a known value](https://github.com/facebook/prepack/wiki/PP0006)    
[PP0007 with object must be a known value](https://github.com/facebook/prepack/wiki/PP0007)    
[PP0008 might be a symbol or an object with an unknown valueOf or toString or Symbol.toPrimitive method](https://github.com/facebook/prepack/wiki/PP0008)    
[PP0009 unknown super class](https://github.com/facebook/prepack/wiki/PP0009)    
[PP0010 unknown super class prototype](https://github.com/facebook/prepack/wiki/PP0010)    
[PP0011 property key value is unknown](https://github.com/facebook/prepack/wiki/PP0011)    
[PP0012 reference base value is unknown](https://github.com/facebook/prepack/wiki/PP0012)    
[PP0013 for in loops over unknown objects is not yet supported](https://github.com/facebook/prepack/wiki/PP0013)   
[PP0014 for of loops over unknown collections are not yet supported](https://github.com/facebook/prepack/wiki/PP0014)   
[PP0015 unknown computed property name](https://github.com/facebook/prepack/wiki/PP0015)  
[PP0016 global code may end abruptly](https://github.com/facebook/prepack/wiki/PP0016)  
[PP0017 unfrozen object leaked before end of global code](https://github.com/facebook/prepack/wiki/PP0017)  
[PP0018 module import may fail with an exception](https://github.com/facebook/prepack/wiki/PP0018)  
[PP0019 an abstract value with the same name exists.
](https://github.com/facebook/prepack/wiki/PP0019)  
[PP0020 __optimizeReactComponentTree() React component tree (root/branch) failed](https://github.com/facebook/prepack/wiki/PP0020)  
[PP0021 abstract function call inside try/catch](https://github.com/facebook/prepack/wiki/PP0021)  
[PP0022 a class method incorrectly went through the serializeValue() code path](https://github.com/facebook/prepack/wiki/PP0022)  
[PP0023 Program may terminate with exception](https://github.com/facebook/prepack/wiki/PP0023)  
[PP0024 __optimizeReactComponentTree(rootComponent, config) has been called with invalid arguments](https://github.com/facebook/prepack/wiki/PP0024)    
[PP0025 unable to evaluate "key" and "ref" on a ReactElement due to an abstract config passed to createElement](https://github.com/facebook/prepack/wiki/PP0025)    
[PP0026 mutating an object with unknown properties, after some of those properties have already been used, is not yet supported](https://github.com/facebook/prepack/wiki/PP0026)    
[PP0027 case block containing a throw, return or continue is not yet supported](https://github.com/facebook/prepack/wiki/PP0027)    
[PP0028 toString or valueOf might return either an object or primitive](https://github.com/facebook/prepack/wiki/PP0028)   
[PP0029 the implies counter has exceeded the maximum value when trying to simplify abstract values](https://github.com/facebook/prepack/wiki/PP0029)   
[PP0030 unknown property access might need to invoke a getter/setter](https://github.com/facebook/prepack/wiki/PP0030)  
[PP0031 property access on unknown object](https://github.com/facebook/prepack/wiki/PP0031)   
[PP0032 prototype access on unknown object](https://github.com/facebook/prepack/wiki/PP0032)   
[PP0033 value passed to __optimize is not valid javascript function or React root component](https://github.com/facebook/prepack/wiki/PP0033)  
[PP0034 break or continue with target cannot be guarded by abstract condition](https://github.com/facebook/prepack/wiki/PP0034)     
[PP0035 break, throw or return cannot be guarded by abstract condition](https://github.com/facebook/prepack/wiki/PP0035)   
[PP0036 total time has exceeded the timeout time](https://github.com/facebook/prepack/wiki/PP0036)  
[PP0037 failed to recover from a for/while loop bail-out due to unsupported logic in loop body](https://github.com/facebook/prepack/wiki/PP0037)  
[PP0038 unknown descriptor attributes on deleted property](https://github.com/facebook/prepack/wiki/PP0038)   
PP0039 Instant Render unsupported error   
[PP0040 Assumed condition cannot hold](https://github.com/facebook/prepack/wiki/PP0040)  
[PP0041 Set could have both failed and succeeded](https://github.com/facebook/prepack/wiki/PP0041)   
[PP0042 Conditional descriptor not supported](https://github.com/facebook/prepack/wiki/PP0042)   
[PP0043 Property might invoke a setter](https://github.com/facebook/prepack/wiki/PP0043)   
PP0044 Instant Render warning  
[PP0045 Maximum stack depth exceeded](https://github.com/facebook/prepack/wiki/PP0045)   

## Messages that are only generated while optimizing functions
[PP1001 additional function not defined in the global object](https://github.com/facebook/prepack/wiki/PP1001)  
[PP1002 optimized function may terminate abruptly](https://github.com/facebook/prepack/wiki/PP1002)  
[PP1003 property write conflicts with write in optimized function](https://github.com/facebook/prepack/wiki/PP1003)  
[PP1004 syntax error](https://github.com/facebook/prepack/wiki/PP1004)  
[PP1005 optimized function has parameters that are not yet supported](https://github.com/facebook/prepack/wiki/PP1005)  
[PP1006 Internal slot $Name modified in a nested context. This is not yet supported.](https://github.com/facebook/prepack/wiki/PP1006)  
[PP1007 Side-effects from mutating a property/binding or throwing](https://github.com/facebook/prepack/wiki/PP1007)  
[PP1008 Called __optimize in failed speculative context](https://github.com/facebook/prepack/wiki/PP1008)
[PP1009 Called __optimize in multiple contexts with differing effects](https://github.com/facebook/prepack/wiki/PP1009)

## Informational messages
[PP8000 Result of Math.random() is made deterministic via a fixed mathRandomSeed](https://github.com/facebook/prepack/wiki/PP8000)

## Messages that are generated while serializing the global heap into Prepacked code
[PP9000 serializer limitation](https://github.com/facebook/prepack/wiki/PP9000)  