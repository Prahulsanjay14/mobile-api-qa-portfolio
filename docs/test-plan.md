# Test Plan

## 1. Objective
Verify the functionality, reliability and error handling of (a) the Wikipedia Android (org.wikipedia) Android app and (b) the Restful-Booker REST API.

## 2. Scope
**In scope:** App launch, search, article view, reading list, settings, offline/lifecycle behaviour; API auth and booking CRUD, negative and boundary cases.
**Out of scope:** Performance/load testing, security penetration testing, iOS, UI automation.

## 3. Test Types
| Type | Purpose |
|---|---|
| Smoke | Verify critical paths work before deeper testing |
| Sanity | Quick check after a change/fix on core areas |
| Functional | Verify each feature against expected behaviour |
| Edge-Case | Invalid input, boundary values, network loss, lifecycle events |

## 4. Environment
| Item | Detail |
|---|---|
| Android device / emulator | _e.g. Pixel 6 emulator, Android 14 (fill in yours)_ |
| App version | _fill in (Settings > About)_ |
| API base URL | https://restful-booker.herokuapp.com |
| Tools | Postman, Newman, JIRA, Android Studio / ADB |

## 5. Entry / Exit Criteria
- **Entry:** Build installable, API reachable, test cases reviewed.
- **Exit:** 100% test cases executed, all Critical/High defects logged, no open Blocker.

## 6. Defect Management
Defects logged in JIRA using `bug-reports/BUG_REPORT_TEMPLATE.md`. Severity: Blocker / Critical / Major / Minor / Trivial.

## 7. Deliverables
Test cases (27), Postman collection, bug reports with evidence, execution summary.
