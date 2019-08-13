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