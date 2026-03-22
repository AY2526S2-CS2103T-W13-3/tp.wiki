## Running CI Checks Locally (with Coverage)

Before committing or pushing to GitHub, run the following script **from the project root folder** to ensure your code passes **tests, style checks, and generates coverage reports**: (Note that MD Files are not covered)

```bash
./run-checks.sh
```

This script performs:

* Clean build
* Unit tests
* Test coverage report (Jacoco)
* Checkstyle for main and test code
* Aggregate check of all tasks
---

This is equivalent to doing:

```bash
./gradlew clean test jacocoTestReport checkstyleMain checkstyleTest check coverage
```

As there is an abstraction `run-checks.sh` created in the project root folder.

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