# SAMPLE - Bug Report (format example)

> This shows how a finished report should look. **Replace with your own real findings** from execution of API-11 / API-12 and attach your own screenshots.

| Field | Value |
|---|---|
| **ID** | QA-001 |
| **Summary** | POST /booking with empty body returns 500 Internal Server Error instead of 4xx validation error |
| **Severity** | Major |
| **Priority** | Medium |
| **Environment** | Restful-Booker, Postman (desktop) |
| **Linked Test Case** | API-11 |

## Steps to Reproduce
1. Open Postman, create `POST https://restful-booker.herokuapp.com/booking`
2. Set header `Content-Type: application/json`
3. Set body to `{}`
4. Send the request

## Expected Result
Status 400 with a message describing the missing required fields.

## Actual Result
_(Record what you observe, e.g. status 500 "Internal Server Error".)_

## Evidence
`evidence/QA-001-postman-response.png`
