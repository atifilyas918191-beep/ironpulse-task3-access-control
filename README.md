# Task 3: Broken Access Control and IDOR Review (IronPulse Fitness)

**Intern:** Atif Ilyas

## Scope
All testing was done only on PortSwigger Web Security Academy lab sites. No IronPulse systems were tested.

## Findings

| ID | Issue | Request that proved it | Risk | Status / date |
|---|---|---|---|---|
| AC-01 | Another user's account can be opened | `GET /my-account?id=carlos` | High | [x] Solved 23 Dec 2026 |
| AC-02 | Hard-to-guess user IDs do not stop access | `GET /my-account?id=[carlos's ID]` | High | [x] Solved 23 Dec 2026 |
| AC-03 | Another user's chat transcript can be downloaded | `GET /download-transcript/1.txt` | High | [ ] Attempted, not solved |
| AC-04 | Admin panel reachable without an admin login | `GET /administrator-panel` (found via `/robots.txt`) | High | [x] Solved 23 Dec 2026 |

### AC-01: User ID controlled by request parameter
- **Evidence:** ![AC-01](screenshots/ac01.png)
- **What happened:** While logged in as `wiener`, I opened My Account and saw the URL `/my-account?id=wiener`. Changing `id=wiener` to `id=carlos` opened carlos's account directly, showing his username and API key, with no extra login step.
- **Fix:** Check on the server that the logged-in user owns the requested record.
- **IronPulse should check:** Changing the member ID in a profile link must not show another member's data.

### AC-02: User ID with unpredictable IDs
- **Evidence:** ![AC-02](screenshots/ac02.png)
- **What happened:** I found carlos's user ID by opening one of his blog posts and copying the ID from that post's link. Using that ID in `/my-account?id=<carlos's ID>` opened his account directly, even though the ID was long and random rather than a simple name.
- **Fix:** Enforce ownership checks. Random IDs are not access control.
- **IronPulse should check:** Member IDs visible elsewhere on the site must not unlock private records.

### AC-03: Insecure direct object reference
- **Evidence:** ![AC-03](screenshots/ac03.png)
- **What happened:** My own chat transcript downloaded as a higher-numbered file. Requesting `/download-transcript/1.txt` directly returned a different user's transcript instead, which contained that user's account password in plain text. I tried logging in with that password several times, re-fetching the transcript fresh each time, and it gave the same password each time, but the login was rejected as invalid on every attempt. The access control flaw is still proven: the transcript was reachable with no ownership check at all, even though I could not complete the final login step.
- **Fix:** Check ownership before serving a file, and never store passwords in chat logs.
- **IronPulse should check:** Invoices and other downloads must only be available to their owner.

### AC-04: Unprotected admin functionality
- **Evidence:** ![AC-04](screenshots/ac04-solved.png)
- **What happened:** I checked `/robots.txt` and found a disallowed path, `/administrator-panel`. Visiting it directly while logged in as a normal user opened the admin panel with no role check, and I was able to delete another user's account from it.
- **Fix:** Require a server-side admin role check on every admin page and action, not just an obscure URL.
- **IronPulse should check:** Staff-only pages and actions must not be reachable by a member who simply knows or guesses the URL.

## Member record links: developer checklist
- Check ownership on the server for every view, edit, delete and download.
- Take the member's identity from the session, not from the URL or a form field.
- Deny access by default.
- Test with two member accounts: neither should be able to reach the other's records.
- Log and review denied access attempts.
