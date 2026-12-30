# Java Strings and Regular Expressions Notes

## Basics

- [The string pool: `==` vs `equals`, `new String`, `intern()`](./basic/01-string-pool-equals-intern.md)
- [Why is `String` immutable in Java?](./basic/02-why-string-is-immutable.md)
- [`String` vs `StringBuilder` vs `StringBuffer`](./basic/03-string-vs-stringbuilder-vs-stringbuffer.md)
- [How do you compare two strings in Java?](./basic/04-how-to-compare-strings.md)
- [Does Java support operator overloading? How does `+` work with `String`s?](./basic/05-operator-overloading-and-plus-with-strings.md)
- [Essential `String` methods](./basic/06-essential-string-methods.md)
- [How does `char` arithmetic work in Java?](./basic/07-char-arithmetic.md)
- [Can you use a `String` in a `switch` statement?](./basic/08-string-in-switch.md)
- [What are text blocks in Java?](./basic/09-text-blocks.md)

## CORE

- [Write a string formatter: numbered placeholders, `%s`, `%d` and `%f`, and bad input](./core/10-write-a-string-formatter.md)
- [Convert `"$123,840/y"` to an integer, by hand and with built-ins](./core/11-parse-salary-string-to-int.md)
- [How do `Pattern` and `Matcher` work, and which regex features do you use most?](./core/12-pattern-matcher-regex-basics.md)
- [Why is `+` in a loop slow, and what does the compiler do with `+` today?](./core/13-string-concat-in-loop.md)
- [Why can `toUpperCase` and `String.format` give different results on another machine?](./core/14-locale-and-string-format.md)
- [Why can `String.length()` be wrong for emoji? What are code points and surrogate pairs?](./core/15-unicode-code-points-surrogate-pairs.md)

## Advanced

- [How are `String`s stored since Java 9, and what does compact strings save?](./advanced/16-compact-strings-java-9.md)
