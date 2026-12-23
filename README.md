# National Insurance Website Automation

End-to-end UI tests for the Israeli National Insurance Institute website ([btl.gov.il](https://www.btl.gov.il/)), written in Java with Selenium. The goal is a maintainable test suite built on the Page Object Model.

## Tests

| Class | What it checks |
|---|---|
| `BtlBranchesTest` | Navigation to the branches page, and that a branch shows its address, reception hours and phone details |
| `BtlCalculatorTest` | National insurance contribution calculator for a yeshiva student |
| `BtlUnemploymentTest` | Unemployment benefit calculator, and navigation to five benefit categories (parameterized test) |

## Tech stack

Java, Selenium 4, WebDriverManager, JUnit 5, Maven

## Prerequisites

- JDK 11 or later, and Maven
- Google Chrome (WebDriverManager downloads the matching driver)

## Running the tests

```bash
git clone https://github.com/Tamar401/Btl-Automation-Project.git
cd Btl-Automation-Project
mvn test                              # all tests
mvn test -Dtest=BtlBranchesTest       # one class
```

When a test fails, a screenshot is saved to the `screenshots` folder.

## Project structure

- `src/main/java` - page objects and the screenshot helper
- `src/test/java` - test classes and the shared `BaseTest` setup

## Note

The tests run against the live website. A change to the site's structure, or to the insurance rates it calculates, can make a test fail.
