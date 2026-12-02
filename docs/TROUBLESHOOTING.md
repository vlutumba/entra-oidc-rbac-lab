# Troubleshooting

Symptoms, causes, fixes. Ordered by how often they actually happen.

## Sign-in loops back to the landing page

You click Login, come back, and land on `/` again with no error.

1. **Redirect URI mismatch.** The value in `.env` (`REDIRECT_URI`) must match the redirect URI on the app registration character for character, including host and port. `http://localhost:5000/getAToken` and `http://127.0.0.1:5000/getAToken` are different URIs to Entra ID.
2. **Secret problem.** A wrong, expired or deleted `CLIENT_SECRET` fails at the token exchange. Check **Certificates & secrets** for expiry, and check you copied the **Value** and not the **Secret ID**.
3. **Wrong tenant.** `TENANT_ID` from a different directory than the app registration produces `AADSTS700016` (application not found in the directory).

## AADSTS errors at the callback

The app surfaces `error_description` from Microsoft. The code in it is the useful part.

| Code | What it means | Fix |
| --- | --- | --- |
| `AADSTS50011` | Redirect URI mismatch | Fix the URI on the registration or in `.env`. Recheck the Web platform is used, not SPA |
| `AADSTS700016` | App not found in tenant | `TENANT_ID` and `CLIENT_ID` belong to different directories |
| `AADSTS7000215` | Invalid client secret | Recreate the secret and update `.env`, then restart |
| `AADSTS7000222` | Client secret expired | New secret, same as above. Set a calendar reminder next time |
| `AADSTS65001` | User or admin has not consented | Grant consent on the app, or accept the prompt when it appears |
| `AADSTS50020` | Account is from another tenant | The registration is single tenant. Use an account from that tenant |
| `AADSTS50105` | User not assigned to the application | If **Assignment required** is on, assign the user, or turn it off for a lab |

## Signed in, but admin always returns 403

The most common symptom, and almost always the groups claim.

1. **No `groups` claim in the token.** Check **Token configuration** -> **Groups claim** -> **Security groups** ticked for **ID** tokens. Without it, every admin check fails.
2. **Wrong ID in `.env`.** `IAM_ADMINS_GROUP_ID` must be the group **object ID**, not the display name and not the app role ID. Compare it against the `groups` array in the token.
3. **You are in the wrong group.** Membership in `IAM-Analysts` does not grant admin.
4. **Stale token.** You added yourself to the group after signing in. Log out and back in.

### How to actually read the token

Decode the ID token rather than guessing. Paste it into jwt.ms, or add a temporary debug route that prints `session["user"].get("groups")`. Compare those GUIDs with the values in `.env`, one by one. This takes thirty seconds and saves an hour.

## Group badges show raw GUIDs instead of names

`GROUP_MAP` in `app.py` only knows the two groups in `.env`. Anything else falls through as the raw ID. Either add the group to `GROUP_MAP` or accept the GUID. In the real world you would resolve names through Microsoft Graph.

## `KeyError` or `None` on startup

`app.py` calls `load_dotenv()` and then reads environment variables. A missing `.env`, or one in the wrong directory, gives you `None` for every value and then a confusing MSAL error.

```bash
python -c "from dotenv import load_dotenv; import os; load_dotenv(); print(os.getenv('CLIENT_ID'))"
```

If that prints `None`, your `.env` is not where you think it is. It belongs in the project root, next to `app.py`.

## `ModuleNotFoundError: No module named 'msal'`

The virtual environment is not active. Reactivate it and reinstall:

```bash
pip install -r requirements.txt
```

## Port 5000 already in use

macOS uses 5000 for AirPlay Receiver, and other dev servers use it too.

```bash
# Windows
netstat -ano | findstr :5000

# macOS or Linux
lsof -i :5000
```

If you change the port, change it in three places: `app.py`, `REDIRECT_URI` in `.env`, and the redirect URI on the app registration. Changing only one is the classic cause of `AADSTS50011`.

## `State mismatch. Possible CSRF issue.`

The state in the callback does not match the session. Causes: cookies blocked, two browser tabs mid-login, or a stale session from an earlier attempt. Clear the session by clearing cookies for `localhost`, then retry in a single tab.

## `InsecureRequestWarning` or an SSL failure

The app talks to `login.microsoftonline.com`. A corporate proxy or SSL inspection on the machine is the usual cause. Try from a personal network to confirm before spending time on the code.

## Sessions survive a restart and I cannot log out

`app.secret_key` comes from `FLASK_SECRET_KEY`. If that value is missing, Flask generates a new key each run and every existing session becomes invalid, which looks like random logouts. Set it once in `.env` and leave it alone.

If logout does not stick, remember the app redirects to the Microsoft logout endpoint with a hardcoded `post_logout_redirect_uri` of `http://localhost:5000/`. Change the port and that redirect breaks.

## It works locally and fails when deployed

Almost always one of these:

- The production redirect URI is not on the app registration
- `REDIRECT_URI` still points at localhost
- Session cookies are not `Secure`, so the browser drops them over HTTPS
- `debug=True` is still on

## Getting a real answer instead of guessing

Search the exact `AADSTS` code with the error description stripped of tenant specifics. Microsoft's error code reference covers every one of them: https://learn.microsoft.com/entra/identity-platform/reference-error-codes

If MSAL itself raises, its exception carries a `error_description` you can read directly. Print it, do not swallow it.
