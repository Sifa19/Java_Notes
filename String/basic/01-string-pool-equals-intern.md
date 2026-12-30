# **String Pool**

## **BRIEF**

The **string pool** is a table of unique `String` objects kept by the `String` class on the heap.

- **Pooled:** Every string literal and compile-time constant points to the same shared object - even across different classes.
- **Not Pooled:** Any `String` created at runtime is a seperate object.
- **== vs equals():** `==` checks if two variables point to the **same object;** `equals()` checks if they hold the **same text.**
- **intern():** Returns the matching poooled string, adding your string to the pool only if no equal string is already there.

## **DEEP DIVE**

### What gets pooled

The JVM stores pooled strings as ordinary `String` objects on the **heap**. Two strings share the same pooled object (`==` is `true`) when:

- They are exact same literal, even in two different classes.
- They are **compile-time costant expressions**, such as `"ja" + "va"` or `JA + VA` where both `JA` and `VA` are final. The compiler (`javac`) combines them before the program even runs and pools the result.

### What does NOT get pooled

A new, seperate `String` object is created on the heap (`==` is `false`, `equals()` is `true`) when:

- **Joined at runtime:** `"ja" + part` (where `part` is not `final`) is combined while the program runs.
- **Read from input:** Text coming from a user, file or stream is never automatically pooled. This is why using `==` often works in quick literal tests but breaks on real data.
- **Created with `new String(...)`:** `new String(...)` always forces a fresh copy. Calling it creates 1 or 2 objects: the literal "java" in the pool (if it wasn't already there) plus the new copy outside the pool.

### intern() working

- `intern()` returns the pool's string equal to this one. if none is there the string itself is added to the pool.

- When `**s.intern()**` is called, it checks
  - **If that text is NOT in the string pool**, Java puts `s` into the pool and returns the `s`.
  - **If the text IS already in the pool**, Java leaves the `s` outside and hands you back the **existing** one from the pool.

> [!caution] The Trap
> intern() puts the string into the pool.” Only when no equal string is there: y.intern() returned x, and y.intern() == y was false.
>
> ````Java
> String x = new StringBuilder("hel").append("lo").toString(); // Object #1 (outside pool)
> String y = new StringBuilder("hel").append("lo").toString(); // Object #2 (outside pool) ```
> ````
>
> We have two different objects (`x == y` is `false`)
>
> When we call `x.intern()`: Java checks the pool, sees no `"hello"`, puts **Object#1** into the pool, and returns it. (`x.intern() == x` → `true` because `x` itself went in.)
>
> When `y.intern()` is called, Java checks the pool, sees **Object#1(`x`)** is already there in pool and returns `x` instead of `y`. **Object#2** stays outside. (`y.intern() == x` → `true` as it handed back `x`.)

### Comprison Table

| Expression                    | ==    | equals() |
| ----------------------------- | ----- | -------- |
| Same literal in another class | true  | true     |
| "ja" + "va" or final JA + VA  | true  | true     |
| "ja" + part (non-final)       | false | true     |
| Read from input               | false | true     |
| new String("java")            | false | true     |
| new String("java").intern()   | true  | true     |

### Practical Rules

- **Always use equals():** to compare text. Only use == when you specifically need to check if two references are the exact same object.

- **Avoid new String("..."):** Copying an immutable string almost never makes sense.

- **Don't intern everything:** Pool lookups have a cost. Manual intern() is only useful when your app holds many duplicate strings in memory at once (like a large set of repeated codes).
