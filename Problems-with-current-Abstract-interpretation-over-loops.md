Summary of how loops are handled
- Break CFG into regions st. each region has a single header node which dominates all nodes in the region. Regions are analyzed separately
- We can determine whether an edge is a backedge by checking that the target node is a header node of a region and the source node is in that region.
- When a region with a backedge is analyzed, the backedge is given the abstract state ⊤. We know the stack size and variable array size statically.
- After a single pass through all the nodes in the region, we perform a second pass with a more refined backedge state.

Issues:

Issue 1. Constraints that hold before a loop and are invariant within the loop are lost after the loop.

```js
z = 0;
for (i = 0; i < 10; i++) {
   print(i);
}
```

![](https://raw.githubusercontent.com/Spensaur-K/various-graphs/master/eg1.svg)

Before entering the region, the abstract state holds the constraint `z = 0`. After reaching end, `z = ⊤`

![](https://github.com/Spensaur-K/various-graphs/blob/master/eg2.svg)

If a variable does change inside a loop, it is likely an induction variable and we currently cannot approximate anything better than ⊤. We would like variables that do not change within a loop body to maintain their constraints after the loop.

We can modify the second pass over the loop to perform an additional analysis when merging the more refined abstract state from the back edge that checks whether it is safe to use the constraints for value before the loop.

![](https://github.com/Spensaur-K/various-graphs/blob/master/eg3.svg)

This reduces the problem to determining whether a variable coming from a backedge (which was widened to ⊤ for the first pass) must-alias values coming into the region.
To perform this analysis, we consider two strategies.

1.

The semantics of the abstract interpreter are altered as such: If a store (or another mutating operation) is performed on a slot in the variable array, then it is not safe to replace that variable with a value incoming into the region and we mark the slot as such. Otherwise, it is safe and we may replace this variable with a value more narrow than ⊤ on the second pass.

2.

We assign a unique number to each value we widen to ⊤ on the backedge. This number is preserved for operations that move variables around, but removed for operations which modify the variable's value.
Because in the current implementation of the interpreter's semantics we reuse value objects unless they are modified, the current implementation works if we use the object's pointer value as its unique number.
After the first pass of the region is complete, we compare the unique numbers of each of the values on the backedge to the values they had when the first pass was initially started. If any of them are the same, we may safely replace the values with the more narrow values from the edges incoming into the region.


Differences between 1 and 2
2. Will be able to capture everything 1 does in addition to cases where values get moved around but do not change.
Example:
```js
z = 0
for (i = 0; i < 10; i++) {
   a = z
   z = 3
   z = a
}
```
(1) would report that `z = ⊤` on loop exit, but (2) would report `z = 0`


Issue 2.
We perform two passes every time a region is analyzed, if the region is a nested region there will be a total of 4 passes, if that region is nested, 8 passess... and so on.
What order should regions be analyzed in?

- Option 1
Keep it exponential. There aren't that many passes, however, this will likely build up as the number of analyzed methods increases.
- Option 2
Limit # of passes to 2 per region and perform the second pass of outer regions first
- Option 3
Limit # of passes to 2 per region and perform the second pass of inner regions first
- Option 4
Develop some way of picking the order dynamically based on what will yield the best results :( 

```js
var0 = 12;
for (i = 0; i < 10; i++) {
  var1 = 42
  for (j = 0; j < 10; j++) {
    print("hi");
  }
}
```

![](https://github.com/Spensaur-K/various-graphs/blob/master/eg4.svg)

Option 1 and 4 are bad.
Option 2 seems more intuitive than Option 3, however, we can construct cases where option 3 would yield more precise results (maybe :) ).


### Further considerations
Using ⊤ as the initial value for values coming form the backedge doesn't gain us much because most operations will always yield ⊤. It would be nice if we could optimistically use the same values for these values from the incoming edge. Then use the analysis considered in Issue one to determine whether this value is invalid (and should be widened to top) later on. This would give us more information after the first pass and it would make the ordering in issue 2 less relevant.
If we substitute a value for ⊤ optimistically, we don't care whether it was incorrect to do so or not until we analyze an invoke statement later on.