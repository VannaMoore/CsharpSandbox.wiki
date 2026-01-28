
The Helpers utility class contains shared methods used across multiple ConsoleSkillLab exercises. Its purpose is to centralize common input prompts, validation logic, and classification behavior to reduce duplication and improve code readability.

This class supports a clean separation of concerns by keeping repetitive or generic logic out of individual exercise files.

---

## Concepts Practiced
- Static utility classes
- Method reuse across multiple files
- Input validation
- Separation of concerns
- Encapsulation of common logic

---

## Included Methods

### Continue()
Prompts the user to decide whether to continue the current exercise or return to the main menu.

**Purpose:**
- Standardizes user flow across exercises
- Prevents duplicated prompt logic
- Returns a boolean value used to control loops

---

### PickAnyNumber()
Displays a standardized prompt asking the user to enter a positive or negative number.

**Purpose:**
- Keeps prompts consistent across numeric exercises
- Improves readability by abstracting prompt text

---

### UserBirthYear()
Prompts the user to enter their birth year and validates the input.

**Behavior:**
- Rejects non-numeric input
- Rejects unrealistic years
- Re-prompts until valid input is provided

**Purpose:**
- Centralizes validation logic for the Age Checker exercise
- Ensures downstream logic always receives valid data

---

### ConsonantOrVowelOrNeither(char letter)
Classifies a character as a vowel, consonant, or neither.

**Behavior:**
- Letters are classified based on alphabetical range
- Vowels are explicitly checked
- Non-letter characters are classified as "neither"

**Purpose:**
- Supports the Letter Bucket Game
- Keeps classification logic separate from iteration logic

---

## Design Notes
- The class is marked `static` to prevent instantiation.
- All methods are stateless and operate only on provided input.
- Helper methods return simple, predictable values for easy reuse.
- Validation logic is handled as early as possible to prevent invalid program states.

---

## Lessons Learned
- Centralizing shared logic reduces repetition and improves maintainability.
- Utility classes help keep core program logic focused and readable.
- Returning simple values (like `bool` or `string`) simplifies control flow.
- Input validation is easier to manage when it lives in one place.

---

## Possible Improvements
- Normalize user input (e.g., trimming whitespace)
- Add input validation loops instead of recursion
- Return enums instead of strings for classifications
- Expand helpers to support additional exercises

---

## Gotchas in This Utility
- Recursive input validation can lead to deep call stacks if abused.
- Returning strings for classification requires careful comparison consistency.

---

## Related Files
- `Helpers.cs`
- Used by all exercises in `ConsoleSkillLab`
