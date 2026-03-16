## Running CI Checks Locally (with Coverage)

Before committing or pushing to GitHub, you can run the following to ensure your code passes **tests, style checks, and generates coverage reports**.

```bash
./gradlew clean test integrationTest jacocoTestReport jacocoIntegrationTestReport checkstyleMain checkstyleTest
```

## Running CI Checks Locally (with Coverage)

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