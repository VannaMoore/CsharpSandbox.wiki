# Age Checker

The Age Checker is a console exercise that calculates a user's age based on their birth year and determines eligibility for various age-restricted activities such as driving, voting, drinking, and gambling.

This exercise focuses on user input validation, conditional branching, and applying business rules based on calculated values.

---

## Concepts Practiced
- User input and validation
- Numeric parsing with `int.TryParse`
- Conditional logic (`if / else if / else`)
- Looping with `do-while`
- Reusable helper methods
- Applying rule-based logic

---

## Program Behavior
1. Prompts the user to enter their birth year
2. Validates numeric input and rejects invalid years
3. Asks whether the user has had a birthday this year
4. Calculates the user’s current age based on input
5. Displays the calculated age
6. Determines eligibility for:
   - Driving
   - Voting
   - Drinking
   - Gambling
7. Allows the user to repeat the exercise or return to the main menu

---

## Design Notes
- Birth year validation is handled in a helper method to centralize input checks.
- A follow-up question about the user’s birthday ensures more accurate age calculation.
- Eligibility rules are implemented using clear conditional branches for readability.
- A `do-while` loop allows repeated execution without recursive calls.

---

## Lessons Learned
- Input validation should be handled as early as possible to prevent invalid program states.
- Breaking validation logic into helper methods simplifies main program flow.
- Real-world rules often require multiple conditions rather than a single comparison.
- Clear conditional ordering improves readability and maintainability.

---

## Possible Improvements
- Use the current year dynamically instead of hardcoding values
- Validate user responses beyond `y/n`
- Refactor eligibility rules into named methods or data structures
- Add clearer error messaging for invalid responses

---

## Gotchas in This Exercise
- Age calculation depends on whether the user has already had their birthday this year.
- Hardcoding the current year can cause the logic to become outdated over time.

---

### Program Running
<img width="603" height="790" alt="image" src="https://github.com/user-attachments/assets/848cccd2-ca92-4d55-a6f5-d589413809f9" />

---

## Related Files
- `AgeChecker.cs`
- `Helpers.cs`
