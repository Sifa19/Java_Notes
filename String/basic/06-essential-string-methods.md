# String Methods

## BRIEF

Every `String` in Java is **immutable** - none of these methods modify the original object, each returns a new value (or primitive/boolean).

| Category              | Core Methods                                                                     |
| --------------------- | -------------------------------------------------------------------------------- |
| Reading               | length(), charAt(i), substring(begin, end)                                       |
| Searching             | indexOf(), lastIndexOf(), contains(), startsWith(), endsWith()                   |
| Replacing & Splitting | replace() (plain text); replaceAll(), replaceFirst(), split(), matches() (regex) |
| Cleaning & Case       | trim(), strip(), isEmpty(), isBlank(), toUpperCase(Locale.ROOT)                  |
| Building & Lines      | String.join(), repeat(), lines()                                                 |

> [!caution] Interview Trap
> `"21.0.10".split(".")` does not split on dots. Because `split()` takes a regex, `.` matches any character, returning an empty array (0 parts) and throwing `ArrayIndexOutOfBoundsException` if you access index `0`. Escape it as `split("\\.")`.

## DEEP DIVE

### Reading & Searching

- **`substring(begin, end)` is end-exclusive:** The returned length is end - begin. On "invoice_2026.pdf", length() is 16, charAt(0) is 'i', and substring(0, 7) returns "invoice" (index 7 is excluded).
- **Missing matches return -1:** Both indexOf() and lastIndexOf() return -1 when nothing is found (e.g., indexOf("xls") gives -1). Always guard against -1 before slicing.
- **Extracting file extensions safely:** Use lastIndexOf('.') rather than indexOf('.') so multi-dot filenames like "report.v2.pdf" still return "pdf".

```Java
static String extension(String file) {
    int dot = file.lastIndexOf('.');
    return dot < 0 ? "" : file.substring(dot + 1);
}
```

### Plain Text vs. Regex Expression

A frequent source of production bugs is mixing up methods that accept literal strings with those that compile a regular expression

- **Plain text:** `replace(".", "\_")` swaps every literal dot ("21.0.10" becomes "21_0_10")
- **Regex-based:** `replaceAll()`, `replaceFirst()`, `split()`, and `matches()` interpret their pattern as regex.
  - "21.0.10".replaceAll(".", "\_") replaces all 7 characters with "**\_\_\_**".
  - "21.0.10".split(".") produces 0 elements.
  - Fix: Escape metacharacters ("\\.") or wrap dynamic/untrusted delimiters with Pattern.quote(text).

### Cleaning Input & Locale Safety

- **trim() vs. strip() (Java 11+):**
  - `trim()` only removes leading/trailing characters with Unicode code point up to 32 (ASCII space and control characters). It misses Unicode spaces such as em spaces (\u2003).
  - `strip()` removes all whitespace recognized by Character.isWhitespace(), including em spaces—though note it still does not remove non-breaking spaces (U+00A0, U+2007, U+202F).

- **isEmpty() vs. isBlank() (Java 11+):**
  - `isEmpty()` returns true only when length() is 0 (" ".isEmpty() is false).

  - `isBlank()` returns true for empty strings and whitespace-only strings (" ".isBlank() is true). On Java 8, the fallback is s.trim().isEmpty(), which misses Unicode spaces.

- **Always pass Locale.ROOT for case conversion:** Calling toUpperCase() or toLowerCase() with no argument uses the host JVM's default locale. Under Turkish locale (tr-TR), "title".toUpperCase() produces a dotted capital İ (T\u0130TLE), which does not equal "TITLE". Pass Locale.ROOT for keys, comparisons, headers, and stored text.

```JAVA
static String header(String title) {
    return title.toUpperCase(Locale.ROOT) + "\n" + "=".repeat(title.length());
}
```

- **Building & Line Processing**
  - `String.join(delimiter, elements...):` Joins strings cleanly with a separator without trailing-delimiter bugs (String.join(", ", "java", "sql", "git") gives "java, sql, git").

  - `repeat(count)` (Java 11+): Repeats a string n times ("ab".repeat(3) gives "ababab").

  - `lines()` (Java 11+): Returns a Stream<String> handling \n, \r, and \r\n uniformly ("a\nb\r\nc".lines().count() returns 3).
