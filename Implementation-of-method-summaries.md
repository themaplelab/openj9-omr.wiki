# Implementation of Method Summaries

**Problem Statement**: Method Summaries at the moment are weak. They also share a lot of properties with abstract interpretation. 

**How much time do I need to work on this**: Probably a week.

### Details:

The method summaries function in the following way:

1. iterate over instructions
2. mark arguments as invalid once there is a write to them
3. if there is an operation that is immediately using the arguments, then create an entry over the method summaries.

Things that the method summaries have in common with the abstract interpreter?

1. iteration over instructions
2. some instructions having semantics to them (in this case loading and writing to the argument array to make sure that the arguments are still valid)
3. some notion of state has to be mantained

### Proposal: Method summaries should be a sub class of the abstract interpreter.

How is the class that creates method summaries different from the abstract interpreter?

1. different notion of "state". The state in the method summary constructor is the creation of the method summary along with the validation of the arguments. The state in the abstract interpreter is the abstract state.
2. different semantics. In the method summary constructor, we really are interested only in a subset of instructions (at least now). 
3. The method summary is fast and context insensitive. (re-used across the same method.)

### Redundant work

1. We still need to make the abstract interpreter interface generic enough for any language, so having a base abstract interpreter makes sese.
2. If we want to consider more optimizations, it might be a good idea to implement different method summary constructors which are different based on their capabilities. (Example, a method summary constructor for warm methods only looks for dumb optimizations, while a method summary constructor for hot compilations will look for more optimizations).