# Test Cases (27 total)

Full details (preconditions, test data, actual result, status) are in `test-cases.xlsx` / `test-cases.csv`.

## Android - Wikipedia Android (org.wikipedia) (15)
| TC ID | Module | Title | Type | Priority | Steps | Expected Result |
|---|---|---|---|---|---|---|
| AND-01 | App Launch | App launches successfully | Smoke | High | 1. Tap app icon | App opens to Explore feed without crash or ANR |
| AND-02 | Search | Search returns results for valid keyword | Smoke | High | 1. Tap search bar<br>2. Type keyword<br>3. Observe results | Relevant article suggestions appear within 3 sec |
| AND-03 | Article | Open article from search results | Smoke | High | 1. Tap first result | Article page loads with title, image and content |
| AND-04 | Navigation | Bottom navigation tabs switch correctly | Sanity | Medium | 1. Tap Explore, Saved, Search, History/More tabs in turn | Each tab opens its screen; selected tab is highlighted |
| AND-05 | Saved | Save article to reading list | Functional | High | 1. Tap bookmark icon<br>2. Open Saved tab | Article appears in default reading list |
| AND-06 | Saved | Remove article from reading list | Functional | Medium | 1. Open Saved tab<br>2. Long-press article<br>3. Select Remove | Article removed; list updates immediately |
| AND-07 | Settings | Change app language | Functional | Medium | 1. Settings > Wikipedia languages<br>2. Add Tamil<br>3. Return to search | Tamil search results available |
| AND-08 | Settings | Switch theme to Dark | Functional | Low | 1. Settings > Theme<br>2. Select Dark | UI switches to dark theme; text stays readable |
| AND-09 | Search | Empty search submission | Edge-Case | Medium | 1. Tap search bar<br>2. Submit with empty field | No crash; recent searches or prompt shown |
| AND-10 | Search | Special characters and emoji in search | Edge-Case | Medium | 1. Enter special chars in search | No crash; 'no results' message or graceful handling |
| AND-11 | Search | Very long search string (300 chars) | Edge-Case | Low | 1. Paste 300-char string<br>2. Observe | App stays responsive; no ANR or UI overflow |
| AND-12 | Network | Open article with no internet | Edge-Case | High | 1. Search keyword<br>2. Open article | Clear offline error message with retry option; no crash |
| AND-13 | Network | Network lost while article is loading | Edge-Case | Medium | 1. Open large article<br>2. Toggle airplane mode mid-load | Error/retry shown; app recovers when network returns |
| AND-14 | Lifecycle | Rotate device on article page | Edge-Case | Medium | 1. Rotate portrait to landscape and back | Scroll position and content preserved; no crash |
| AND-15 | Lifecycle | Resume app from background | Sanity | Medium | 1. Press Home<br>2. Wait 2 min<br>3. Reopen app | App returns to same article state |

## REST API - Restful-Booker (12)
| TC ID | Module | Title | Type | Priority | Steps | Expected Result |
|---|---|---|---|---|---|---|
| API-01 | Health | GET /ping health check | Smoke | High | 1. Send GET https://restful-booker.herokuapp.com/ping | Status 201; body 'Created' |
| API-02 | Auth | POST /auth with valid credentials | Smoke | High | 1. POST https://restful-booker.herokuapp.com/auth with JSON body | Status 200; response contains non-empty 'token' |
| API-03 | Booking | GET /booking returns booking IDs | Sanity | High | 1. GET https://restful-booker.herokuapp.com/booking | Status 200; JSON array of objects with 'bookingid'; time < 2000 ms |
| API-04 | Booking | POST /booking creates booking | Functional | High | 1. POST https://restful-booker.herokuapp.com/booking with valid JSON | Status 200; 'bookingid' returned; echoed payload matches request |
| API-05 | Booking | GET /booking/{id} returns correct data | Functional | High | 1. GET https://restful-booker.herokuapp.com/booking/{id} | Status 200; fields and data types match created booking |
| API-06 | Booking | PUT /booking/{id} updates booking with token | Functional | High | 1. PUT https://restful-booker.herokuapp.com/booking/{id} with Cookie: token=<token> | Status 200; updated values reflected in response |
| API-07 | Booking | DELETE /booking/{id} with token | Functional | Medium | 1. DELETE https://restful-booker.herokuapp.com/booking/{id}<br>2. GET same id | DELETE returns 201; follow-up GET returns 404 |
| API-08 | Auth | POST /auth with invalid credentials | Edge-Case | High | 1. POST https://restful-booker.herokuapp.com/auth with wrong password | Response body shows 'Bad credentials'; no token returned |
| API-09 | Booking | DELETE without auth token | Edge-Case | High | 1. DELETE https://restful-booker.herokuapp.com/booking/{id} without Cookie/Authorization | Status 403 Forbidden; booking NOT deleted |
| API-10 | Booking | GET non-existent booking ID | Edge-Case | Medium | 1. GET https://restful-booker.herokuapp.com/booking/99999999 | Status 404 Not Found |
| API-11 | Booking | POST /booking with missing required fields | Edge-Case | Medium | 1. POST https://restful-booker.herokuapp.com/booking with body {} | Server returns a 4xx validation error, not a 500 (verify and log if 500) |
| API-12 | Booking | POST /booking with negative totalprice and wrong types | Edge-Case | Medium | 1. POST https://restful-booker.herokuapp.com/booking with totalprice=-100, depositpaid='yes' | Request rejected with 400; invalid data not stored |
