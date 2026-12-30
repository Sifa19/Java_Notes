# String Comparison

## BRIEF

- **Compare Text:** Use `equals()` (case sensitive) or `equalsIgnoreCase()` (ignore case) to compare text. `==` only checks if both variables point to the same object.
- **Null-safe checks:** if either string could be `null`, put the known string first("java".equals(s)) or use Objects.equals(a, b))
- **Ordering/sorting:** Use `compareTo()`, which returns a negative number, 0, or a positive number — **always test the sign** (< 0, == 0, > 0), never one exact number.
- **Case in ordering:** `compareTo()` compares char codes, so capital letters sort before lowercase letters. Use `compareToIgnoreCase()` or `String.CASE_INSENSITIVE_ORDER` to ignore case.

> [!Caution] The Trap
> Thinking `a.compareTo(b) == -1` checks if `a` comes before `b`. `compareTo()` returns the difference between char codes (for example, `"apple".compareTo("mango")` returns `-12`), so `== -1`is `false`, while `< 0` is `true`.
