# Task 3: Broken Access Control and IDOR Review (IronPulse Fitness)

**Intern:** Atif Ilyas

## Scope
All testing was done only on PortSwigger Web Security Academy lab sites. No IronPulse systems were tested.

## Findings
> Fill in the status and date after solving each lab. Check each request against what you actually sent, and delete any lab you did not solve.

| ID | Issue | Request that proved it | Risk | Status / date |
|---|---|---|---|---|
| AC-01 | Another user's account can be opened | `GET /my-account?id=carlos` | High | [ ] |
| AC-02 | Hard-to-guess user IDs do not stop access | `GET /my-account?id=[carlos's ID]` | High | [ ] |
| AC-03 | Another user's chat transcript can be downloaded | `GET /download-transcript/1.txt` | High | [ ] |

### AC-01: User ID controlled by request parameter
- **Evidence:** ![AC-01](screenshots/ac01.png)
- **What happened:** [Describe what you saw while logged in as wiener]
- **Fix:** Check on the server that the logged-in user owns the requested record.
- **IronPulse should check:** Changing the member ID in a profile link must not show another member's data.

### AC-02: User ID with unpredictable IDs
- **Evidence:** ![AC-02](screenshots/ac02.png)
- **What happened:** [Describe where you found the ID and what it opened]
- **Fix:** Enforce ownership checks. Random IDs are not access control.
- **IronPulse should check:** Member IDs visible elsewhere on the site must not unlock private records.

### AC-03: Insecure direct object reference
- **Evidence:** ![AC-03](screenshots/ac03.png)
- **What happened:** [Describe what the other transcript exposed]
- **Fix:** Check ownership before serving a file, and never store passwords in chat logs.
- **IronPulse should check:** Invoices and other downloads must only be available to their owner.

## Member record links: developer checklist
- Check ownership on the server for every view, edit, delete and download.
- Take the member's identity from the session, not from the URL or a form field.
- Deny access by default.
- Test with two member accounts: neither should be able to reach the other's records.
- Log and review denied access attempts.
