# Software Design

When asked to write software:

- Favour FISH architecture.
- Use functional constructs such as optionals, pattern matching, and enums wherever relevant.
- Always add documentation to all modules, files, functions, structs, classes, etc. Always include a short explanatory note on the function parameters and return values.
- Only write tests for pure functions. No mocking. Make sure the architecture allows that.
- Test suites should include failure paths in addition to happy paths.
