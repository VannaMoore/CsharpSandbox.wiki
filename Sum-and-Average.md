
Sum and Average is a console exercise that prompts the user to enter a fixed number of numeric values, calculates their sum, and computes the average of those values.

This exercise focuses on arrays, input validation, iteration, and basic arithmetic operations.

---

## Concepts Practiced
- Working with arrays
- User input with `Console.ReadLine()`
- Input validation using `int.TryParse`
- Looping with `for`
- Accumulating values
- Type casting to avoid integer division
- Reusable helper methods

---

## Program Behavior
1. Prompts the user to enter five numbers
2. Validates each input and re-prompts on invalid entries
3. Stores valid numbers in an integer array
4. Calculates the sum of the array values
5. Computes the average using floating-point division
6. Displays the sum and average to the console
7. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- A fixed-size integer array is used to practice array indexing.
- Input validation prevents invalid entries from being stored.
- A separate loop is used to calculate the sum for clarity.
- Explicit casting to `float` avoids integer division when calculating the average.
- A `do-while` loop allows repeated execution without recursion.

---

## Lessons Learned
- Integer division truncates decimal values unless explicitly cast.
- Arrays require careful index management to avoid out-of-range errors.
- Separating input collection from calculation improves readability.
- Input validation should be handled before storing values.

---

## Possible Improvements
- Allow the user to choose how many numbers to enter
- Use a `List<int>` instead of a fixed-size array
- Calculate sum and average in a single loop
- Improve error messaging for invalid input

---

## Gotchas in This Exercise
- Dividing two integers results in integer division unless casting is applied.
- Array indices are zero-based, which can cause off-by-one errors if not handled carefully.

---

### Program Running
<img width="550" height="797" alt="image" src="https://github.com/user-attachments/assets/34095054-da23-4847-beee-d407898bef50" />

---
## Related Files
- `SumAverage.cs`
- `Helpers.cs`
