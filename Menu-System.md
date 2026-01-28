
The Menu system provides a centralized navigation interface for the ConsoleSkillLab exercises. It allows users to select and launch individual exercises from a single entry point and return to the menu after completing each exercise.

This system emphasizes program flow control, method organization, and separation of navigation logic from exercise logic.

---

## Concepts Practiced
- Console-based menu design
- Method-based navigation
- Control flow across multiple classes
- Looping for repeated execution
- Separation of concerns
- Switch statement for menu selection and routing

---

## Program Behavior
1. Displays a list of available exercises
2. Prompts the user to select an option
3. Routes execution to the selected exercise
4. Returns control to the menu after each exercise
5. Allows repeated navigation without restarting the application

---

## Design Notes
- The menu logic is centralized in a single class to avoid duplication.
- Each menu option maps directly to a specific exercise method.
- Exercises return control to the menu rather than exiting the program.
- Iteration is used instead of recursion to avoid unnecessary stack growth.
- Menu text and routing are kept simple and explicit for clarity.

---

## Lessons Learned
- Centralizing navigation logic simplifies program structure.
- Clear method boundaries improve readability and maintainability.
- Loop-based control flow is safer than recursive menu calls.
- Console menus benefit from predictable and consistent user input handling.

---

## Possible Improvements
- Validate menu input more strictly
- Add numeric or keyword-based menu selection
- Display exercise descriptions alongside menu options
- Refactor menu routing using a data structure instead of conditionals

---

## Gotchas in This System
- Recursive menu calls can lead to stack overflow if not managed carefully.
- Invalid user input must be handled to prevent unintended behavior.

---

## Related Files
- `Menu.cs`
- All exercise files in `ConsoleSkillLab`
