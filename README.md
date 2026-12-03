# Mobile & Web QA Testing Portfolio (Android & REST APIs)

Manual and API testing project demonstrating test design, execution and defect reporting.

## Highlights
- **27 structured test cases** - Smoke, Sanity, Functional and Edge-Case (15 Android + 12 API)
- **Postman collection** with automated status code, payload and schema assertions (chained requests, token handling)
- **JIRA-style defect reports** with reproduction steps, expected/actual results and evidence
- **Newman + GitHub Actions** workflow to run API tests on every push

## Applications Under Test
| Target | Details |
|---|---|
| Android | Wikipedia Android (org.wikipedia) - install from Google Play or an emulator |
| REST API | [Restful-Booker](https://restful-booker.herokuapp.com) - public API built for testing practice |

## Repository Structure
```
docs/test-plan.md                 Scope, strategy, environment, criteria
test-cases/test-cases.xlsx        Full test cases with summary sheet (filter + status dropdown)
test-cases/test-cases.csv|md      Same data in CSV / GitHub-readable Markdown
postman/                          Collection + environment (import into Postman)
bug-reports/                      JIRA template, sample reports, evidence folder
reports/execution-summary.md      Execution summary template
.github/workflows/api-tests.yml   Newman CI run
```

## Test Coverage
| Type | Purpose | Count |
|---|---|---|
| Smoke | Critical path works | 5 |
| Sanity | Core areas after change | 3 |
| Functional | Feature behaviour | 8 |
| Edge-Case | Invalid input, network loss, lifecycle | 11 |

## How to Run
**Postman:** Import both files from `postman/`, select the environment, run the collection in order via Collection Runner.

**Newman (CLI):**
```bash
npm install -g newman
newman run postman/Restful-Booker.postman_collection.json -e postman/Restful-Booker.postman_environment.json
```
**Android:** Install the app, follow steps in `test-cases/test-cases.xlsx`, fill Actual Result / Status, capture evidence (`adb logcat -d > evidence/file.txt`, screen recording).

## Tools
Postman - Newman - JIRA - Android Studio Emulator - ADB - GitHub Actions

## Author
<Prahul Sanjay T> - QA Engineer | <linkedin.com/in/prahul-sanjay-t-96032b2a4/> | <prahulsanjay2006@gmail.com>
