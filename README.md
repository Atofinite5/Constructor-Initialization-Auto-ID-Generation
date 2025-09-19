## Part 3 - Constructor Initialization & Auto-ID Generation

- Replaced `setDetails()` methods with constructors in both `Student` and `Course` classes.
- Implemented static counters to generate unique IDs automatically.
- Display methods updated to reflect auto-generated IDs with prefixes:
  - Students: S1, S2, ...
  - Courses: C101, C102, ...

## How to Run

1. Compile the project:
   ```
   javac *.java
   ```

2. Run the `Main` class:
   ```
   java Main
   ```

## Output

```
Student 1: S1, Name: John Doe
Student 2: S2, Name: Jane Smith
Course 1: C101, Name: Math, Credits: 3
Course 2: C102, Name: Science, Credits: 4
```