# SAMPLE - Bug Report (format example)

> Format example only. Log a real defect here only if you actually reproduce one while running AND-xx cases.

| Field | Value |
|---|---|
| **ID** | QA-002 |
| **Summary** | [Android] Offline article open shows blank screen with no error message |
| **Severity** | Major |
| **Priority** | High |
| **Environment** | Pixel 6 emulator, Android 14, app version x.y.z |
| **Linked Test Case** | AND-12 |

## Steps to Reproduce
1. Enable Airplane mode
2. Open app > Search > "Chennai"
3. Tap an uncached result

## Expected Result
Clear offline message with Retry button.

## Actual Result
_(Describe what you see.)_

## Evidence
`evidence/QA-002-offline.mp4`, `evidence/QA-002-logcat.txt` (`adb logcat -d > file.txt`)
