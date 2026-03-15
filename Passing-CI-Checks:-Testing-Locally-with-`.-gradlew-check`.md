## Running CI Checks Locally

Before committing or pushing to GitHub, run the following command to ensure your code passes tests and style checks:

```bash
./gradlew check
```

---
### Running Local Tests Individually

From your project root:

1. Unit tests
`./gradlew test`

Runs all unit tests (src/test/java).

2. Integration tests
`./gradlew integrationTest`

Runs all integration tests that check multiple components together.

3. Static checks / lint
`./gradlew checkstyleMain checkstyleTest`

Runs style and static analysis checks on main and test code.