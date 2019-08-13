Summary of how loops are handled
- Break CFG into regions st. each region has a single header node which dominates all nodes in the region.
- We can determine whether an edge is a backedge by checking that the target node is a header node of a region and the source node is in that region.
- When a region with a backedge is analyzed, the backedge is given the abstract state ⊤. We know the stack size and variable array size statically.
- After a single pass through all the nodes in the region, we walk through it again with a more refined backedge state.

Issues:

1. Constraints that hold before a loop and are invariant within the loop are lost after the loop.
```js
z = 0;
for (i = 0; i < 10; i++) {
   print(i);
}
```

![](https://raw.githubusercontent.com/Spensaur-K/various-graphs/master/eg1.svg)

Before entering the region, the abstract state holds the constraint `z = 0`. After reaching end, `z = ⊤`

![](https://github.com/Spensaur-K/various-graphs/blob/master/eg2.svg)

If a variable does change inside a loop, it is likely and induction variable and we currently cannot approximate anything better than ⊤. We would like variables that do not change within a loop body to maintain their constraints after the loop.

We can modify the second pass over the loop to perform the following check when merging the more refined abstract state from the back edge. 
Let `z` be a variable in the abstract state in array index `i` coming from the back edge with the value ⊤.
If this variable must alias the value in the same variable array index i of all of the states incoming into that region header, then it is safe to replace ⊤ with the merge of all these incoming values.
This allows for the second pass over a region to have access to the invariant variables and the above example is improved:

![](https://github.com/Spensaur-K/various-graphs/blob/master/eg3.svg)