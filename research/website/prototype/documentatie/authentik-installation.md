# Set Up Authentik for MaterialenBuddy

The web app already supports Authentik. To sign in, you need a running Authentik server and the settings in `webapp/.env`. MaterialenBuddy uses its existing MySQL database, while Authentik stores accounts in its own PostgreSQL database.

## 1. Install Authentik

Start Docker Desktop. Install Authentik in a separate directory, such as `authentik` alongside `webapp`. Use the [official Docker Compose installation guide](https://docs.goauthentik.io/install-config/install/docker-compose/).

Run the following commands in PowerShell from the project root.

```powershell
New-Item -ItemType Directory -Path authentik -Force
Set-Location authentik
Invoke-WebRequest https://docs.goauthentik.io/compose.yml -OutFile compose.yml
```

Create an `.env` file in the new directory with two different random secrets.

```env
PG_PASS=a-long-random-password
AUTHENTIK_SECRET_KEY=a-different-long-random-secret
```

For example, run the following PowerShell code separately for each secret.

```powershell
$secretBytes = New-Object byte[] 48
$generator = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$generator.GetBytes($secretBytes)
[Convert]::ToBase64String($secretBytes)
$generator.Dispose()
```

Start Authentik from the `authentik` directory.

```powershell
docker compose pull
docker compose up -d
```

Open `http://localhost:9000` and complete the initial setup for `akadmin`. For external access, configure a domain with HTTPS as described in the official installation guide.

## 2. Groups and accounts

In the Authentik admin interface, go to **Directory > Groups** and create these groups.

- `materialenbuddy-admins`
- `materialenbuddy-users`

### Separate website administrator account

Under **Directory > Users**, create a separate account such as `materialenbuddy-admin`. Set its password, add it to `materialenbuddy-admins`, and give the account to the person who will manage the website. Add your own account to this group only if you also manage the website.

The website administrator account has access to all website management features. Its group membership is sufficient for those permissions. Use the initial `akadmin` account to configure Authentik itself.

If an account belongs to both groups, the web app grants administrator permissions. The web app denies access to accounts outside both groups.

### Self-registration and automatic user access

On the website, users click **Inloggen of account maken** (Sign in or create an account). On the Authentik sign-in screen, they click **Registreren** (Register) and complete the form. Authentik adds them to `materialenbuddy-users`, which lets them place orders on the website.

Enable registration in Authentik by creating a dedicated enrollment flow with a fixed group assignment.

1. Go to **Flows and Stages > Flows** and create a flow named `MaterialenBuddy registratie`. Set the slug to `materialenbuddy-registratie`, the designation to **Enrollment**, and authentication to **Require unauthenticated**.
2. Under **Flows and Stages > Prompts**, create required fields for username (field key `username`, type Username), name (`name`, Text), email address (`email`, Email), password (`password`, Password), and password confirmation (`password_repeat`, Password).
3. Under **Stages**, create a **Prompt stage** with these fields. Add the available default enrollment password policy to the stage's validation policies. Keep both password fields in the same stage so Authentik can check that they match. Limit the form to the five fields above.
4. Create a dedicated **User Write stage**, such as `materialenbuddy-registratie-user-write`, with these settings.

   | Setting | Value |
   | --- | --- |
   | User creation mode | Always create |
   | Create users group | `materialenbuddy-users` |
   | Create users as inactive | Off |
   | User type | Internal |

5. Create a **User Login stage** for enrollment.
6. Open the enrollment flow. Under **Stage Bindings**, bind the Prompt stage at order 10, the User Write stage at order 20, and the User Login stage at order 30.
7. Open the **Identification stage** used by the authentication flow, typically `default-authentication-identification` in a default setup. Under **Enrollment flow**, select `materialenbuddy-registratie`. This adds the registration link below the sign-in form.
8. If you restrict application access through group bindings, allow both `materialenbuddy-users` and `materialenbuddy-admins` and set the policy engine mode to **Any**. This gives newly registered users access.

**Create users group** assigns new accounts to `materialenbuddy-users`. Keep enrollment assigned to that group. An authorized Authentik administrator can grant website administrator access later by adding the account to `materialenbuddy-admins`.

See the Authentik documentation for the [User Write stage](https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/user_write) and the [Identification stage](https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/identification/).

## 3. Application and provider

Under **Applications**, create an application with an **OAuth2/OpenID Connect** provider and use the following settings.

| Setting | Value |
| --- | --- |
| Application slug | `materialenbuddy` |
| Client type | Confidential |
| Redirect URI (Strict) | `http://localhost:8000/auth/callback` |
| Flow | Authorization code |
| Scopes / scope mappings | Default `openid`, `profile`, and `email` |
| Signing key | Select an available asymmetric signing key |

Choose the available default authentication and authorization flows. Save the generated client ID and client secret. Enable **Include claims in id_token** to include scope mapping claims in the ID token. Keep the `groups` claim from the default `profile` mapping. If you use a custom mapping, have it return the same group names. [OAuth2 provider documentation](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/)

## 4. Configure the web app

Add the fields from `.env.example` to your existing `webapp/.env`. Keep your existing `DATABASE_URL`. Enter the client ID and client secret and generate a third random value for `SESSION_SECRET` with at least 32 characters.

Use the following settings if you run the web app directly with Python on the same computer.

```env
AUTHENTIK_DISCOVERY_URL=http://localhost:9000/application/o/materialenbuddy/.well-known/openid-configuration
AUTHENTIK_CLIENT_ID=client-id-from-authentik
AUTHENTIK_CLIENT_SECRET=client-secret-from-authentik
AUTHENTIK_REDIRECT_URI=http://localhost:8000/auth/callback
AUTHENTIK_ADMIN_GROUP=materialenbuddy-admins
AUTHENTIK_USER_GROUP=materialenbuddy-users
SESSION_SECRET=a-third-random-secret-of-at-least-32-characters
SESSION_COOKIE_SECURE=false
```

Open the website consistently at `http://localhost:8000` so cookies and the redirect URI match. Browsers treat `127.0.0.1` and `localhost` as different hosts for cookies. With HTTPS, set `SESSION_COOKIE_SECURE=true` and use the actual HTTPS callback URL in both `.env` and the provider.

**If the web app also runs in Docker**, `localhost:9000` refers to the web container itself from inside that container. Use an Authentik hostname that both your browser and the web container can reach. On Docker Desktop, you can use `host.docker.internal:9000` if your browser can reach it. Open Authentik using that hostname before configuring the provider, and use the same hostname in the discovery URL. Keep the web app redirect URI at `http://localhost:8000/auth/callback` for this local setup.

Install the dependencies and restart the web app from `webapp`.

```powershell
python -m pip install -r requirements.txt
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

To run the web app with its database in Docker, use `docker compose up --build` from `webapp`. The Authentik containers run separately.

## 5. Verify permissions

| Action | User | Admin |
| --- | --- | --- |
| View stock | Yes | Yes |
| Add medication to a new order | Yes | Yes |
| Submit an order | Yes | Yes |
| Edit a submitted order | No | Unavailable |
| Restock items | No | Yes |
| Register materials or change their names or minimum stock levels | No | Yes |
| Delete a material with no history | No | Yes |

The database stores deliveries and stock history. Attempting to delete a material with that history returns HTTP 409, including for administrators. Users can remove items from an order list before submitting it.

Test with two accounts in a private browser window. Stock or material management actions return HTTP 403 for regular users, including direct API requests. Unauthenticated requests to data endpoints return HTTP 401. Write operations require the `X-CSRF-Token` header using the token from `/auth/me`. The frontend adds the header automatically.

Test registration in a private browser window as well.

1. Click **Inloggen of account maken** (Sign in or create an account), then click the registration link.
2. Register a new account. In Authentik, verify that it automatically joins `materialenbuddy-users` and that `materialenbuddy-admins` is absent from its groups.
3. Verify that the account can place orders and that stock management controls are hidden.
4. Sign in separately as `materialenbuddy-admin` and verify access to stock management.

The web app determines group membership at sign-in. Sessions last up to one hour and end earlier if the ID token expires. Sign in again after a group change to apply the updated permissions. To switch accounts, sign out of both MaterialenBuddy and Authentik or use a private browser window. Signing out of MaterialenBuddy ends the web app session only.

The application requires a valid authentication configuration at startup. Store passwords and client secrets in `.env` and keep them out of the HTML.
