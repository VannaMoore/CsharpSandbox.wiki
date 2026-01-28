
Create a List is a console exercise that allows the user to build a dynamic list of items through repeated input. The user enters values one at a time until a sentinel value is provided, at which point the program prints all collected items.

This exercise focuses on working with collections, loops, user input, and termination conditions.

---

## Concepts Practiced
- Working with `List<T>`
- User input with `Console.ReadLine()`
- Looping with `while (true)`
- Sentinel values to end input
- Conditional logic
- Iterating over collections with `foreach`
- Reusable helper methods

---

## Program Behavior
1. Prompts the user to enter list items
2. Continues accepting input until the user types a sentinel value (`done`)
3. Stores each valid input in a `List<string>`
4. Iterates over the list and prints each item to the console
5. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- A `List<string>` is used instead of an array to allow dynamic resizing.
- The sentinel value (`done`) provides a clear and user-friendly way to end input.
- A `while (true)` loop is used with an explicit break condition for clarity.
- The `foreach` loop is used to print the list contents cleanly.
- Menu navigation is handled through a shared helper method.

---

## Lessons Learned
- Lists are more flexible than arrays when the number of items is unknown.
- Sentinel values are a simple and effective way to terminate user input.
- Separating input collection from output improves readability.
- Helper methods reduce repetition across exercises.

---

## Possible Improvements
- Prevent empty or whitespace-only entries
- Make the sentinel value case-insensitive
- Allow users to remove or edit items before printing
- Display the total number of items entered

---

## Gotchas in This Exercise
- User input may be `null` and should be handled safely.
- Sentinel values must be checked *before* adding items to the list.

---
### Program Running
<img width="542" height="632" alt="image" src="https://github.com/user-attachments/assets/a6bd8a70-7773-4e89-9de3-2a159d50c0a5" />

---

## Related Files
- `CreateAList.cs`
- `Helpers.cs`
