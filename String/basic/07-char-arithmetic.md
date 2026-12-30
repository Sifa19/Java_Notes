# CHAR Arithmetic

## BRIEF

A `char` in Java is a `16-bit unsigned integer` (one UTF-16 code unit from `0` to `65535`), and any arithmetic on it automatically widens to `int`.

| Expression / Rule | Result & Behavior                            |
| ----------------- | -------------------------------------------- |
| 'a' + 1           | 98 (int) — widens before adding              |
| (char) ('a' + 1)  | 'b' (char) — explicit cast back              |
| c++ or c += 2     | Compiles — implicitly casts back to char     |
| c = c + 1         | Compile error — int to char needs a cast     |
| d - '0'           | Digit's numeric value (ASCII '0'–'9' only)   |
| Range & sign      | 0 to 65535 (unsigned; wraps via low 16 bits) |

> [!caution] Interview Trap
> `'a' + 'b'` does not produce `"ab"`. Both char values widen to int and add numerically (`97 + 98`), yielding `195`. String concatenation only kicks in once one operand is a String (`"" + 'a' + 'b'` produces `"ab"`).

## DEEP DIVE

- **A char Is a Number Widened to `int`**
  - Under the hood, `'a'` is stored as `97` (`(int) 'a'` is `97`).
  - Binary operators like `+` widen `char` operands to `int` first: `'a' + 1` evaluates to `98` (an `int`), and `'a' + 'b'` evaluates to `195`.
  - To convert the numeric result back to a character, cast explicitly: `(char) ('a' + 1)` gives `'b'`.
  - To concatenate instead of add, put a String in front: `"" + 'a' + 'b'` gives `"ab"`

- **Storing Results Back into a char**
  - **`c = c + 1` fails to compile:** Because `c + 1` produces an `int`, `javac` rejects it with `possible lossy conversion from int to char`.

  - **Compound operators cast implicitly:** `c++` and `c += 2` compile cleanly and keep `c` as a `char` because Java inserts the narrowing cast automatically.

  - **Compile-time constants narrow automatically if in range:** `char f = 'a' + 5;` compiles without a cast because the constant (`102`) fits in `0` to `65535`, whereas `char g = 70000;` fails at compile time.

- **Digit & Letter Offsets (and the Unicode Trap)**
  - **ASCII digits (`'0'`–`'9'`)** have consecutive codes (48–57), so `d - '0'` converts a digit character to its integer value (`'7' - '0'` gives 7), and `(char) ('0' + 7)` gives `'7'`.

  - **ASCII letters ('a'–'z')** work the same way for offset math like Caesar shifts.

  - **Non-ASCII Unicode digits:** Character.isDigit() returns true for digits across all Unicode scripts—not just '0' to '9'. On a Devanagari 5 ('\u096B'), Character.isDigit('\u096B') is true, but '\u096B' - '0' gives 2363 instead of 5.
    - Use `Character.getNumericValue(ch)` for general Unicode digits (`5`).

    - Check `d >= '0' && d <= '9'` explicitly when you only want ASCII digits.

```JAVA
static int digitSum(String digits) {
    int sum = 0;
    for (char d : digits.toCharArray()) {
        if (d < '0' || d > '9') {
            throw new IllegalArgumentException("not a digit: " + d);
        }
        sum += d - '0';
    }
    return sum; // digitSum("4071") -> 12
}

static String shift(String word, int n) {
    StringBuilder out = new StringBuilder();
    for (char ch : word.toCharArray()) {
        out.append((char) ('a' + (ch - 'a' + n) % 26));
    }
    return out.toString(); // shift("zebra", 3) -> "cheud"
}
```

- **Unsigned 16-Bit Range, Wrapping & Surrogate Pairs**
  - **Never negative:** Character.MIN_VALUE is 0 and Character.MAX_VALUE is 65535.

  - **Bit truncation on cast:** Casting an `int` to `char` keeps only the lowest 16 bits, causing values to wrap around:
    - (int) (char) 65536 wraps to 0.
    - (int) (char) -1 wraps to 65535.

- **One char is not always one character:**
  A `char` holds one UTF-16 code unit (up to U+FFFF). Characters beyond U+FFFF (such as most emojis) require two chars—a surrogate pair.
  - For a single emoji, length() returns 2, while codePointCount returns 1.
  - Iterating char by char with charAt() splits surrogate pairs in half; walk emoji-safe text using codePoints(), or codePointAt() combined with Character.charCount().
