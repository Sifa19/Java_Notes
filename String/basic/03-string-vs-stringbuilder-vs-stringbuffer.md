# **String v/s StringBuilder v/s StringBuffer**

## **BRIEF**

- `String` is **immutable** every change creates a brand new `String` object.
- `StringBuilder` and `StringBuffer` are **mutable**, methods like `append()`, `insert()` and `reverse()` modify the same object and return it (`this`), so calls can be chained.
- `StringBuffer` vs `StringBuilder`: `StringBuffer` has the same methods, but they are **synchronized** so multiple threads can safely share one. `StringBuilder` has **no locks**, making it the default choice for building text in a single thread.

> [!CAUTION] The Trap
>
> - `==` checks if two strings have the same text.
>
>   `==` compares two objects and not the text.
>
> - `a.equals(b)`works on `StringBuilder`,
>
>   Every class in Java automatically gets a default .`equals()` from Java's top parent class (`Object`). That default rule is lazy—it just checks object addresses (exactly like ==).
>
>   `StringBuilder` doesn't override `equals()`, so two builders holding "java" return false.
>
>   `String` replaced that default rule with its own version.
>
>   Use one of these instead to compare `StringBuilder` text:
>   - `a.toString().equals(b.toString())` → true
>   - `"java".contentEquals(a)` → true

## **DEEP DIVE**

### Comparison

| Feature           | String                 | StringBuilder                         | StringBuffer                                              |
| ----------------- | ---------------------- | ------------------------------------- | --------------------------------------------------------- |
| **Mutable?**      | No (immutable)         | Yes                                   | Yes                                                       |
| **Thread-safe?**  | Yes (cannot change)    | No (no locks)                         | Yes (synchronized methods)                                |
| **Added in**      | Java 1.0               | Java 5                                | Java 1.0                                                  |
| **Best used for** | Finished or fixed text | Building text in one thread (default) | Multiple threads making single edits to one shared buffer |

### Chaining in `StringBuilder`

- Every edit on `StringBuilder` objects returns the same object, we can chain calls on it and finish with `toString()` to get an immutable `String`.

```Java
    StringBuilder sb = new StringBuilder("java");
    sb.append('!').append(' ').append(21);
    sb.insert(0, "core ");
    sb.setCharAt(0, 'C');
    sb.deleteCharAt(sb.indexOf("!"));
    String result = sb.toString(); // "Core java 21"
```

### Loops on String and StringBuilder

- **In a loop:** Doing s += i creates a new String on every iteration and copies all text joined so far. But StringBuilder grows in place instead.

- **Outside a loop:** For a single line like a + b + c, the compiler (javac) already optimizes it—Java 8 turns it into a StringBuilder chain, and JDK 9+ turns it into one invokedynamic call (JEP 280).

### `StringBuffer` and its thread-safety

`StringBuffer.append(String)` is `synchronized` while `StringBuilder.append(String)` is not. When 4 threads each made 10,000 `append()` calls to one shared `StringBuffer`, the final length was exactly 40,000.

- **The catch:** Each method locks only for that single call. A sequence of two calls — like checking `length()` and then calling `append()` — can still be interrupted by another thread in between. If you need multiple steps to run safely together, wrap them in a `synchronized (buffer) { ... }` block.

- In a single thread, locking only adds overhead, so stick with StringBuilder.
