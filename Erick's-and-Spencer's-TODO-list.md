1. Merge
1. Iterative method summaries which can be refined by abstract interpretation
1. Separate analysis of nested IDT nodes from abstract interpretation 
1. Fix nested loops. Make them not exponential.
2. Finish method summaries (Erick)
3. Keep incoming constraints that are loop invariant. // 0th approximation to loop invariants
   I.e. find the value of z in this code:
```
class Example {

    public static void foo() {
        int z = 0;
        for (int i = 0; i < 2; i++)
        {
            System.out.println(z);
        }
    }
}
```
4. Keep incoming constraints that swap array positions. // the 1st order approximation

```
class Flowey {
    public static void main(String[] args) {
        int a = 0;
        int b = 1;
        int c = 2;
        int d = 3;
        for (int i = 0; i < 3; i++) {
            b = a;
            c = b;
            d = c;
            a = d;
        }
    }
}
```

5. Add constraints on branches (and change the semantics of branches such that the constraints propagated along those edges mimic the constraints imposed by the branch condition)
6. Modeling return values
7. Refinement of loops based on method summaries
8. Comparing abstract environments (narrower or wider?)
9. Making abstract interpreter base class
10. Array semantics
11. invokedynamic