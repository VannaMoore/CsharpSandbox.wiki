
Reverse List Print is a console exercise that prompts the user to enter a fixed number of integers and then prints those values in reverse order without modifying the original array.

This exercise focuses on array indexing, loop control, and understanding how data can be read in different orders without changing the underlying structure.

---

## Concepts Practiced
- Working with arrays
- User input with `Console.ReadLine()`
- Input validation using `int.TryParse`
- Looping with `for`
- Reverse iteration
- Index management
- Reusable helper methods

---

## Program Behavior
1. Informs the user they will enter five numbers
2. Prompts the user to enter each number
3. Validates numeric input and re-prompts on invalid entries
4. Stores the values in an integer array
5. Iterates through the array in reverse order
6. Prints each value along with its reverse index
7. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- A fixed-size integer array is used to reinforce array fundamentals.
- The array itself is not modified; only the iteration order is reversed.
- Input validation prevents invalid data from being stored.
- Reverse iteration is handled with a decrementing `for` loop.
- A separate counter is used to display the reverse index for clarity.

---

## Lessons Learned
- Arrays can be traversed in any order without changing their contents.
- Reverse iteration requires careful index boundaries to avoid errors.
- Separating input, processing, and output improves readability.
- Input validation is essential when working with user-provided data.

---

## Possible Improvements
- Allow the user to specify the array size
- Display both original and reversed indices
- Refactor reverse logic into a reusable method
- Support reversing without additional counters

---

## Gotchas in This Exercise
- Array indices are zero-based, which can be confusing during reverse iteration.
- Loop boundaries must be carefully defined to avoid off-by-one errors.

---

### Program Running
<img width="581" height="679" alt="image" src="https://github.com/user-attachments/assets/66d26a73-7f4b-446f-982e-8b3914fc968c" />


---
## Related Files
- `ReverseListPrint.cs`
- `Helpers.cs`
