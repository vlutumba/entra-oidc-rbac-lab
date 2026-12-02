# Testing

How to prove the lab actually enforces what the README claims. Every test below is a manual check you can run in a browser in a few minutes.

The point is not the app. The point is being able to say, in an interview, "I proved RBAC denial with a real 403, not just the happy path".

## Before you start

You need three states of account:

| Account | Groups | Expected result |
| --- | --- | --- |
| A | `IAM-Analysts` only | Can sign in, `/dashboard` and `/profile` load, `/admin` and `/audit` return 403 |
| B | `IAM-Admins` (and `IAM-Analysts`) | Everything loads, including `/admin` and `/audit` |
| C | No IAM groups | Can sign in, `/admin` returns 403 |

If you only have one account, switch its membership in Entra ID between runs. Remember to log out and back in between switches so you get a fresh token.

## Test 1: unauthenticated access is blocked

1. Open a private window. Do not sign in.
2. Go straight to `http://localhost:5000/dashboard`.

**Pass:** you are redirected to `/` and shown the sign-in page.
**Fail:** you see the dashboard. That means `@login_required` is not wrapped on the route.

Repeat for `/profile`, `/admin` and `/audit`.

## Test 2: happy path sign-in

1. Sign in as account B.
2. Confirm `/dashboard` shows your name, your email and the group badges `IAM-Admins` and `IAM-Analysts`.

**Pass:** claims render and the badges resolve to readable names rather than raw GUIDs.
**Fail:** you see GUIDs. That means the ID is missing from `GROUP_MAP` in `app.py`, or `.env` holds the group name where the object ID belongs.

## Test 3: RBAC denial is a real 403

1. Sign in as account A (analyst only).
2. Navigate to `/admin`.

**Pass:** the access denied page renders, and the HTTP status is 403. Check it in the browser dev tools, Network tab, not just visually.
**Fail:** a redirect to the dashboard. A redirect is weaker than a 403, because the client decided rather than the server.

Repeat for `/audit`.

## Test 4: membership change takes effect

1. Sign in as account A. Confirm `/admin` is denied.
2. In Entra ID, add account A to `IAM-Admins`.
3. Without logging out, refresh `/admin`. Still denied. This is expected, the token has not refreshed.
4. Log out and sign in again. `/admin` now loads.

**Pass:** all four steps behave as described.
**Why it matters:** this is token lifetime versus directory state, and it is the exact thing hiring managers ask about when they ask how quickly a revocation actually takes effect.

## Test 5: state parameter rejects tampering

1. Start the login flow, and before completing it, edit the `state` query parameter in the callback URL.
2. Submit the request.

**Pass:** `State mismatch. Possible CSRF issue.` with a 400.
**Fail:** the code is exchanged anyway. `app.py` compares against `session["state"]`, so a failure here means the state is not being stored or read correctly.

## Test 6: audit log records what happened

1. Sign in as account A and attempt `/admin`. That attempt is logged as **Denied**.
2. Sign in as account B and open `/audit`.

**Pass:** the log lists the denied attempt with a timestamp, username, email and status.
**Known limitation:** `AUDIT_LOGS` lives in memory. Restart the app and it is gone. Note that in the README rather than pretending otherwise.

## Test 7: logout clears the session

1. Sign in. Note that `/dashboard` loads.
2. Visit `/logout`.
3. Navigate back to `/dashboard`.

**Pass:** you land on the sign-in page.
**Also check:** you are sent to the Microsoft logout endpoint, so a re-login prompts for credentials again. Silent re-authentication after logout means the post-logout redirect or the session clear is not working.

## Edge cases worth writing down

- A user whose `groups` claim exceeds the token size limit gets an overage claim instead of the group list. It is a real production issue, and the fix is calling Microsoft Graph for group membership rather than relying on claims.
- A guest account's `groups` claim contains only the groups in the resource tenant. Worth knowing before you debug a guest's 403 for an hour.
- An expired or rotated client secret produces a token error at `/getAToken`, not at login. If sign-in suddenly fails after months of working, check the secret expiry first.

## What to capture for the README

Three screenshots make this repo credible:

1. `/dashboard` as an admiral, showing group badges
2. `/admin` returning the access denied page for an analyst
3. `/audit` showing a denied access entry

Name them `docs/images/dashboard.png` and so on, and reference them from the README.
