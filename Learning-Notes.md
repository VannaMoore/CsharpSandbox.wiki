# Learning Notes

This page captures general programming lessons and concepts
learned while building console applications in C#.

These notes are not tied to a specific file or function.

---

## Recursion vs Iteration

Recursive function calls can lead to stack overflows when used
in long-running or repeatedly-invoked console applications.

For menu-driven programs and repeated user interaction,
loop-based solutions (`while`, `do-while`) are generally safer
and easier to reason about than recursion.

---

## Input Validation

User input should always be validated before being used.
Using `TryParse` prevents runtime exceptions and allows
graceful re-prompting when invalid input is entered.
