# Azure Configuration

The Entra ID side of the Entra ID OIDC RBAC Lab. Everything here happens in the Microsoft Entra admin center. The output is the set of IDs and one secret that go into `.env`.

You need one of these roles: Global Administrator, Application Administrator, or Cloud Application Administrator plus Groups Administrator. Creating a client secret needs application ownership.

## 1. Create the application registration

Entra admin center -> **Applications** -> **App registrations** -> **New registration**.

| Field | Value |
| --- | --- |
| Name | `Entra ID OIDC RBAC Lab` |
| Supported account types | Accounts in this organizational directory only (single tenant) |
| Redirect URI | Platform **Web**, value `http://localhost:5000/getAToken` |

Choose **Web**, not **Single-page application**. The app is a confidential client: it holds a secret and exchanges the authorisation code server-side. An SPA platform registration would reject the token exchange.

After it is created, copy two values from the **Overview** page into `.env`:

- **Application (client) ID** -> `CLIENT_ID`
- **Directory (tenant) ID** -> `TENANT_ID`

## 2. Create a client secret

**Certificates & secrets** -> **Client secrets** -> **New client secret**.

- Description: `local-dev`
- Expiry: whatever your policy allows. 6 months is plenty for a lab

Copy the **Value** immediately. The portal hides it after you leave the page, and the ID beside it is not the secret. That value goes into `.env` as `CLIENT_SECRET`.

This is the part most people get wrong at least once: rotating the secret means updating `.env` and restarting the app.

## 3. Create the security groups

**Identity** -> **Groups** -> **New group**. Create two:

| Group name | Group type | Membership type | Purpose |
| --- | --- | --- | --- |
| `IAM-Admins` | Security | Assigned | Can reach `/admin` and `/audit` |
| `IAM-Analysts` | Security | Assigned | Standard signed-in access |

Assigned membership, not dynamic. Dynamic groups need Entra ID P1 licensing, and the point here is to control membership by hand and watch RBAC respond.

Open each group's **Overview** and copy the **Object Id** into `.env` as `IAM_ADMINS_GROUP_ID` and `IAM_ANALYSTS_GROUP_ID`. Group object ID, not group name.

## 4. Add members

The app authorises on group membership in the token, so membership is the interesting part of the demo:

- Add your test account to `IAM-Analysts` only. Sign in: `/admin` should return 403.
- Add the same account to `IAM-Admins`. Sign in again and `/admin` should load.

Signing in again matters. Group claims are issued at token time, so an existing session will not see the new membership until the token is refreshed or you log out and back in. That delay is a real-world IAM behaviour worth experiencing once.

## 5. Configure group claims

This is what makes the whole thing work.

**App registration** -> **Token configuration** -> **Add groups claim**.

- **ID** token: tick **Security groups**
- **Access** token: tick **Security groups**
- **SAML** token: leave alone, this app does not use SAML
- Group types: **Security groups** is enough. Only tick **Directory roles** if you actually want role IDs in the token

Save. The next issued token carries a `groups` claim holding group object IDs:

```json
"groups": [
  "20bc64d1-fc89-40bb-871e-47602508d99b",
  "096af11e-ca54-4eb6-8a78-0903fef7048f"
]
```

`app.py` compares those IDs against `IAM_ADMINS_GROUP_ID`. If the claim is missing, every admin check fails and everyone gets 403. That is the single most common cause of "it logs in but admin does not work".

## 6. Add optional claims

**Token configuration** -> **Add optional claim** -> token type **ID**.

Tick `email`, `given_name`, `family_name`, `preferred_username`. The app reads these to render the dashboard and profile pages.

A consent prompt may appear asking you to add the Microsoft Graph `email` and `profile` permissions. Accept it.

## 7. API permissions

The default delegated `User.Read` on Microsoft Graph is enough. Delete anything you do not need, and never add application-level directory permissions to this lab. It does not need them, and adding them teaches the wrong habit.

## 8. Values checklist

Before running `python app.py`, `.env` should contain exactly these, and nothing secret should be anywhere else:

| Variable | Where it came from |
| --- | --- |
| `CLIENT_ID` | App registration Overview |
| `TENANT_ID` | App registration Overview |
| `CLIENT_SECRET` | Certificates & secrets, the Value field |
| `REDIRECT_URI` | `http://localhost:5000/getAToken` |
| `IAM_ADMINS_GROUP_ID` | IAM-Admins group Object Id |
| `IAM_ANALYSTS_GROUP_ID` | IAM-Analysts group Object Id |
| `FLASK_SECRET_KEY` | Generated locally, see SETUP.md |

## Where to read the official docs

- App registration quickstart: https://learn.microsoft.com/entra/identity-platform/quickstart-register-app
- Authorisation code flow: https://learn.microsoft.com/entra/identity-platform/v2-oauth2-auth-code-flow
- Group claims configuration: https://learn.microsoft.com/entra/identity-platform/optional-claims-reference
- ID token claims reference: https://learn.microsoft.com/entra/identity-platform/id-token-claims-reference
