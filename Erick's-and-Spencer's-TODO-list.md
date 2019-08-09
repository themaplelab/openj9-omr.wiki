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
```
