# Numbers Bucket Game

The Numbers Bucket Game is a console exercise focused on classifying numeric input based on sign and parity. The user enters an integer, and the program determines whether the number is positive, negative, zero, even, or odd.

This exercise emphasizes conditional logic, input validation, and iterative control flow in C#.

---

## Concepts Practiced
- User input with `Console.ReadLine()`
- Input validation using `int.TryParse`
- Conditional logic (`if / else if / else`)
- Modulus operator for even/odd detection
- Looping with `do-while`
- Reusable helper methods

---

## Program Behavior
1. Prompts the user to enter a number (positive or negative)
2. Validates that the input is a valid integer
3. Classifies the number into one of the following buckets:
   - Zero
   - Positive Odd
   - Positive Even
   - Negative Odd
   - Negative Even
4. Displays the classification to the console
5. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- A `do-while` loop is used to allow repeated execution without recursive calls.
- Input validation is handled with `TryParse` to prevent runtime exceptions.
- The modulus operator (`%`) is used to determine even or odd values.

---

## Lessons Learned
- In C#, the modulus operator preserves the sign of the dividend (e.g., `-9 % 2 == -1`).
- Odd-number checks should use `num % 2 != 0` instead of `== 1` to handle negative values correctly.
- Separating shared logic into helper methods improves readability and reuse.

---

## Possible Improvements
- Add range validation for very large numbers
- Improve input prompts with clearer error messaging
- Reduce repeated condition checks by refactoring classification logic

---

## Gotchas in this Exercise
- The modulus (`%`) operator preserves the sign of the dividend in C#, which affects odd-number checks for negative values.

---
### Program Running
<img width="618" height="731" alt="Screenshot 2026-01-28 154535" src="https://github.com/user-attachments/assets/17c34aac-93ba-4cd9-afc4-07a0b10800d8" />
<img width="597" height="265" alt="image" src="https://github.com/user-attachments/assets/93e787f5-a760-4531-ab8d-2f01b704716c" />

## Related Files
- `NumbersBucketGame.cs`
- `Helpers.cs`
