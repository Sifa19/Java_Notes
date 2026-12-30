# **String Immutability**

## **BRIEF**

A `String` is immutable, meaning its text can never be changed once the object is created. Methods like `concat()`, `replace()`, `trim()` and `toUpperCase()` leave the original `String` untouched and return a new `String` (unless nothing changed).

**Benefits of Immutability:**

- **Safe sharing (String Pool):** Multiple variables can safely point to the same pooled object without one variable accidentally changing the text from others.
- **Safe `HashMap` keys & cached hash:** Because the characters never change, `String` computes its `HashCode` once, caches it, and never gets "lost" in a `HashMap`.
- **Thread Safety:** Multiple threads can share a `String` without needing locks.
- **Security:** Once code checks a file path, URL, or class name, its value cannot be altered afterward.

> [!Caution]
> Writing `a.concat(" 21");` on its own line does not change `a` — it creates a new String and throws it away. You must reassign it: `a = a.concat(" 21")`.

## **DEEP DIVE**

### `String` is fixed

- **`final` class:** `String` cannot be subclassed, so no subclass can sneak in mutable behavior.
- **`private final` storage:** its characters are stored in `private final byte[] value` field (since JDK 9, using compact strings; Java 8 used char[]), and no method modifies that array after construction.
- **Returning new objects:** Whenever an operation changes the text, Java return a brand - new `String`
  ```Java
  String a = "java";
  String b = a;          // both point to "java"
  a.concat(" 21");       // creates "java 21" and discards it; a is still "java"
  a = a.concat(" 21");   // a now points to "java 21"; b still points to "java"
  ```

### Sharing and the String Pool

- Because no one can mutate a String, the JVM can safely share one object across many variables in the String Pool. Even methods like b.trim() can return b itself (b.trim() == b is true) when there is nothing to trim.
- If String were mutable, editing it through one variable would corrupt every other variable sharing that object.

### Cached `hashCode` and `HashMap` keys

A `String`'s hash code depends only on its characters. Since those characters never change:

- `String` calculates the hash the first time it is asked and stores it in its `private int hash` field.
- If you use a `String` as a HashMap key, it stays findable even if you reassign your variable (`key = key.toUpperCase(...)`), because the original key object in the map never changed.
- By contrast, if you use a mutable List as a `HashMap` key and call `listKey.add("ink")`, its hash changes and `map.get(listKey)` returns `null`.

### Thread safety and security checks

- **Threads:** An object that can never change is automatically safe to share across threads with zero synchronization overhead.
- **Checks:** If your code validates a file name, URL, or class name, you can trust that the exact text you validated is the exact text that gets used next.

### CODE

```Java
import java.util.Locale;
/** A String method that seems to change the text returns the result; the original stays. */
final class Texts {
    private Texts() { }

    static String[] concatThrownAway() {
        String a = "java";
        String b = a; // two variables, one object
        a.concat(" 21"); // a new String, thrown away
        String first = a;
        a = a.concat(" 21"); // a now refers to the new String
        return new String[] {first, a + ", " + b};
    }

    static String clean(String name) {
        String done = name.trim().toUpperCase(Locale.ROOT);
        return "[" + done + "] from [" + name + "]";
        //" meera ".trim().toUpperCase() [MEERA] from [ meera ]
    }

    static String swap(String word) {
        String other = word.replace('p', 't');
        return other + " from " + word;
        //"pen".replace('p', 't') ten from pen
    }
}

```
