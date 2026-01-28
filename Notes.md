# Notes

This page contains personal notes, reminders, and observations gathered while working on the CSharpSandbox projects. These notes are informal and intended primarily for future reference.

---

## ConsoleSkillLab – General Observations

- Small console exercises are effective for isolating and understanding individual concepts.
- Repetition across similar problems helps reinforce syntax and control flow.
- Breaking logic into multiple files improves readability, even for small programs.

---

## Input Handling & Validation

- Always validate user input before using it in calculations.
- `TryParse` is safer than direct parsing and prevents runtime exceptions.
- Invalid input should re-prompt the user instead of silently failing.

---

## Control Flow & Loops

- `do-while` loops are useful when logic must run at least once.
- Iteration is often safer than recursion for repeated menu navigation.
- Loop boundaries and exit conditions are common sources of bugs.

---

## Conditionals & Logic

- Order of `if / else if` conditions matters.
- Edge cases (zero, negative numbers, empty input) should be handled explicitly.
- Code that *looks* correct can still fail on specific inputs.

---

## C# Gotchas Encountered

- The modulus (`%`) operator preserves the sign of the dividend  
  (e.g., `-9 % 2 == -1`)
- Integer division truncates decimals unless casting is applied.
- Array indices are easy to miscount because they are zero-based.

---

## Design & Organization

- Helper methods reduce duplication and clarify intent.
- Menu logic should be centralized, not repeated.
- Readability improves when responsibilities are clearly separated.

---

## Open Questions / To Revisit

- When should `switch` be preferred over `if / else`?
- When does a `List<T>` make more sense than an array?
- How much validation is “enough” for simple exercises?

## To-Dos
- [ ] Explore more `TryParse` use cases that I haven’t covered yet in this project or in school.
- [ ] Explore more scenarios that require casting.



