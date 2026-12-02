# Setup

Local setup for the Entra ID OIDC RBAC Lab. Ten minutes if your tenant is already available.

## What you need

- Python 3.10 or newer
- A Microsoft Entra ID tenant you can administer. A free Microsoft 365 Developer Program sandbox is fine
- The ability to create app registrations and security groups in that tenant

The Azure side is covered in [AZURE-CONFIGURATION.md](AZURE-CONFIGURATION.md). Do that first, because you need the IDs it produces.

## 1. Clone and create a virtual environment

```bash
git clone https://github.com/vlutumba/entra-oidc-rbac-lab.git
cd entra-oidc-rbac-lab

python -m venv venv
```

Activate it:

```bash
# Windows PowerShell
.\venv\Scripts\Activate.ps1

# macOS or Linux
source venv/bin/activate
```

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

The app uses Flask, MSAL, python-dotenv and requests. `gunicorn` is in there for any Linux hosting later; it is not needed locally.

## 3. Create the .env file

Create `.env` in the project root. Every value below comes from the app registration you built in the Azure configuration step.

```env
FLASK_SECRET_KEY=<any long random string>

CLIENT_ID=<application (client) id>
CLIENT_SECRET=<client secret value>
TENANT_ID=<directory (tenant) id>

REDIRECT_URI=http://localhost:5000/getAToken

IAM_ADMINS_GROUP_ID=<object id of the IAM-Admins group>
IAM_ANALYSTS_GROUP_ID=<object id of the IAM-Analysts group>
```

Two things that trip people up here:

- `CLIENT_SECRET` is the secret **value**, not the secret ID. The portal shows the value once, at creation.
- The group values are the group **object IDs** from Entra ID, not the group names. `app.py` maps those IDs to readable names through `GROUP_MAP`.

`FLASK_SECRET_KEY` signs the session cookie. Generate one properly:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

`.env` is in `.gitignore`. Keep it that way. A committed client secret is a leaked client secret.

## 4. Run it

```bash
python app.py
```

The app listens on `http://127.0.0.1:5000`. That exact host and port has to match `REDIRECT_URI` and the redirect URI on the app registration. `localhost` and `127.0.0.1` are not interchangeable to Entra ID when the port differs, so use one and stay consistent.

Open `http://localhost:5000` and click **Login with Microsoft**.

## 5. Check it worked

After signing in, `/dashboard` should show your name, email, group badges and the app's navigation. If you are in `IAM-Admins` you will also be able to reach `/admin` and `/audit`. If you are not, `/admin` returns 403 and an access denied page.

If you get bounced straight back to the login page, the session is not being set. That is almost always a token or state mismatch. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Project layout

```text
app.py                  Flask routes, MSAL auth, RBAC checks, audit log
requirements.txt        Pinned dependencies
templates/              index, dashboard, profile, admin, audit, access_denied
static/css/style.css    Styling
docs/                   This folder
```

## Routes

| Route | Who can reach it | What it does |
| --- | --- | --- |
| `/` | everyone | Landing page with the sign-in button |
| `/login` | everyone | Builds the authorisation URL and redirects to Entra ID |
| `/getAToken` | everyone | Redemption endpoint. Validates state, exchanges the code, stores claims in the session |
| `/dashboard` | signed in | Profile summary and group badges |
| `/profile` | signed in | Full claim view |
| `/admin` | `IAM-Admins` | Admin page. 403 for everyone else |
| `/audit` | `IAM-Admins` | In-memory audit log |
| `/logout` | anyone | Clears the session and redirects to the Entra ID logout endpoint |

## Before you run this anywhere real

This is a learning lab, and the code says so in a few places. If you ever adapt it:

- `AUDIT_LOGS` is a plain list in memory. It empties on restart and is not shared between workers. Real auditing belongs in a log store or Microsoft Sentinel.
- `debug=True` in `app.py` must never reach a shared environment.
- The logout redirect is hardcoded to `http://localhost:5000/`. Make it configuration.
- The session cookie holds the ID token claims. Set `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY` and `SESSION_COOKIE_SAMESITE` before this touches HTTPS.
