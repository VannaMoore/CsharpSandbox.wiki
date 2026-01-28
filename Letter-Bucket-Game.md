# Letter Bucket Game

The Letter Bucket Game is a console exercise that analyzes a user-provided string and counts the number of vowels and consonants it contains. Each character is classified as a vowel, consonant, or neither.

This exercise focuses on string handling, iteration, character classification, and reuse of helper methods.

---

## Concepts Practiced
- User input with `Console.ReadLine()`
- String normalization using `ToLower()`
- Iteration with `foreach`
- Character comparison and classification
- Conditional logic
- Method reuse via a shared helper class

---

## Program Behavior
1. Prompts the user to enter a string
2. Converts the input to lowercase to standardize comparisons
3. Iterates through each character in the string
4. Classifies each character as:
   - Vowel
   - Consonant
   - Neither (numbers, spaces, punctuation)
5. Counts total vowels and consonants
6. Displays the results to the console
7. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- Input is normalized using `ToLower()` to simplify character comparisons.
- Character classification logic is separated into a helper method for reuse and clarity.
- A `foreach` loop is used for readability when iterating over characters in a string.
- Non-letter characters are safely ignored during counting.

---

## Lessons Learned
- Converting input to a consistent case simplifies comparison logic.
- Separating classification logic into a helper method improves readability and reuse.
- Not all characters in a string should be treated equally when processing text input.

---

## Possible Improvements
- Track and display counts for non-letter characters (possibly print total spaces and total punctuation marks)
- Support accented characters or extended alphabets
- Allow the user to choose whether case sensitivity matters
- Refactor character classification using collections (e.g., a vowel set)

---

## Gotchas in This Exercise
- Strings may contain spaces, numbers, or punctuation, which should be handled explicitly.
- Character comparisons are case-sensitive unless input is normalized first.

---
### Program Running
<img width="648" height="615" alt="image" src="https://github.com/user-attachments/assets/3cb21cad-dba8-43fc-be40-dcc1cc3cad60" />
---

## Related Files
- `LetterBucketGame.cs`
- `Helpers.cs`
