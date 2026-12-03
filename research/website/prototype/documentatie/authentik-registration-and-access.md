# Authentik Registration and Access for MaterialenBuddy

This guide assumes Authentik is running locally and that you have created the `materialenbuddy-admins` and `materialenbuddy-users` groups. It starts with setting up the website administrator account.

Screen labels may vary slightly by Authentik version. Check off each section as you complete it.

## 1. Finish setting up the website administrator account

1. Open the Authentik admin interface at `http://localhost:9000/if/admin/` and sign in with your existing Authentik administrator account.
2. Go to **Directory → Users**.
3. If you have already saved the account, open it. Otherwise, click **Create** and enter the following values.

| Field | Value |
| --- | --- |
| Username | `materialenbuddy-admin` |
| Name | The website administrator's name |
| Email | The administrator's email address. Use your own address for now if you manage the account. |
| User type | **Internal** |
| Active | On |
| Path | Leave the default |
| Attributes | Leave the default |

4. Click **Create** or **Save**.
5. Open the user and click **Set password**. This option may be in the actions menu.
6. Enter the same password twice and confirm.
7. Open the user's **Groups** section and choose **Add to existing group** or the equivalent option.
8. Select `materialenbuddy-admins` and confirm.
9. If the user's page does not offer a group membership option, go to **Directory → Groups → materialenbuddy-admins → Users**, choose **Add existing user**, and select `materialenbuddy-admin`.
10. Verify that the account appears in the group.

- [ ] The administrator account is saved, its password is set, and its group membership is verified.

Use your existing Authentik administrator account for the configuration steps below. Use the new account to administer the website.

## 2. Choose how to run the web app

Choose the row that matches how you run the web app. Authentik can run in Docker in either case.

| How the web app runs | Authentik address for the following steps |
| --- | --- |
| With Python using `python -m uvicorn ...` | `http://localhost:9000` |
| With `docker compose` in the `webapp` directory | `http://host.docker.internal:9000` |

1. Open the Authentik address from your row in your browser.
2. Check that the sign-in page or user interface appears.
3. Sign in again with your Authentik administrator account if needed.
4. Open `/if/admin/` at that same address.
5. Use this address consistently when configuring and testing Authentik.

With Docker, both your browser and the web container need to reach Authentik at the same address. If your browser cannot open `host.docker.internal`, resolve that connectivity issue before testing the Docker setup.

- [ ] The web app startup method is selected and the Authentik address opens in the browser.

## 3. Create the enrollment flow

### 3.1 Create the flow

1. Go to **Flows and Stages → Flows**.
2. Click **Create**.
3. Enter the following values.

| Field | Value |
| --- | --- |
| Name | `MaterialenBuddy registratie` |
| Slug | `materialenbuddy-registratie` |
| Title | `Maak je MaterialenBuddy-account aan` (Create your MaterialenBuddy account) |
| Designation | **Enrollment** |
| Authentication | **Require unauthenticated** |

4. Leave the other settings at their defaults and save.

### 3.2 Create the five prompts

1. Go to **Flows and Stages → Prompts**. Some versions show prompts in a separate tab under **Stages**.
2. Click **Create**.
3. Create one prompt for each row in the table. Click **Create** to save each prompt, then repeat for the next row.

| Name, if requested | Field key | Label | Type | Order | Required |
| --- | --- | --- | --- | --- | --- |
| `mb-username` | `username` | Username | Username | 10 | On |
| `mb-name` | `name` | Name | Text | 20 | On |
| `mb-email` | `email` | Email address | Email | 30 | On |
| `mb-password` | `password` | Password | Password | 40 | On |
| `mb-password-repeat` | `password_repeat` | Repeat password | Password | 50 | On |

4. Leave **Placeholder** and **Initial value** blank.
5. Keep expression evaluation disabled for both values.
6. Verify that all five prompts are saved.

### 3.3 Create the Prompt stage

1. Go to **Flows and Stages → Stages**.
2. Click **Create**.
3. Select **Prompt Stage** and click **Next**.
4. Enter `materialenbuddy-registratie-prompt` as the name.
5. Under **Fields**, select all five prompts you just created.
6. Under **Validation Policies**, select the default enrollment password policy if available, typically `default-password-policy`.
7. Save the stage.

Put both Password fields in the same Prompt stage so Authentik can check that they match. The selected password policy sets additional password requirements. [Prompt stage](https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/prompt/)

### 3.4 Create the User Write stage

1. Under **Stages**, click **Create** again.
2. Select **User Write Stage** and click **Next**.
3. Enter the following values.

| Field | Value |
| --- | --- |
| Name | `materialenbuddy-registratie-user-write` |
| User creation mode | **Always create** |
| Create users group | `materialenbuddy-users` |
| Create users as inactive | Off |
| User type | **Internal** |
| User path | Leave the default |

4. Save the stage.

**Create users group** automatically adds new accounts to `materialenbuddy-users`. [User Write stage](https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/user_write/)

### 3.5 Create the User Login stage

1. Under **Stages**, click **Create**.
2. Select **User Login Stage** and click **Next**.
3. Enter `materialenbuddy-registratie-login` as the name.
4. Leave the remaining settings at their defaults.
5. Save the stage.

### 3.6 Bind the stages to the flow

1. Go to **Flows and Stages → Flows**.
2. Open `MaterialenBuddy registratie`.
3. Open **Stage Bindings**.
4. Click **Bind existing stage**.
5. Select `materialenbuddy-registratie-prompt`, set **Order** to 10, and save.
6. Click **Bind existing stage** again.
7. Select `materialenbuddy-registratie-user-write`, set **Order** to 20, and save.
8. Click **Bind existing stage** again.
9. Select `materialenbuddy-registratie-login`, set **Order** to 30, and save.
10. Verify that the three stages appear in this order.

### 3.7 Add the registration link to the sign-in screen

1. Go to **Flows and Stages → Flows**.
2. Open `default-authentication-flow` and check **Stage Bindings** to identify the Identification stage in use.
3. Go to **Flows and Stages → Stages**.
4. Edit that Identification stage, typically `default-authentication-identification`.
5. Under **Enrollment flow**, select `MaterialenBuddy registratie`.
6. Save the stage.

- [ ] The flow, five prompts, three stages, and registration link are configured.

## 4. Create the website provider

1. Go to **Applications → Providers**.
2. Click **Create**.
3. Choose **OAuth2/OpenID Provider** and click **Next**.
4. Enter the settings below. Expand the protocol and advanced settings if needed.

| Field | Value |
| --- | --- |
| Name | `MaterialenBuddy provider` |
| Authentication flow, if shown | `default-authentication-flow` |
| Authorization flow | `default-provider-authorization-implicit-consent` |
| Invalidation flow, if required | The default provider invalidation flow |
| Client type | **Confidential** |
| Client ID | Keep the generated value |
| Client Secret | Keep the generated value |
| Redirect URIs, matching mode | **Strict** |
| Redirect URIs, URL | `http://localhost:8000/auth/callback` |
| Signing key | The available asymmetric key, typically `authentik Self-signed Certificate` |
| Scopes / Scope mappings | Select the default mappings for `openid`, `email`, and `profile` |
| Include claims in id_token | On |

5. Copy the Client ID and Client Secret to the corresponding fields in `webapp/.env` as described in section 6.
6. Save the provider.

The website uses the authorization code flow. If your version shows a list of allowed grant types, enable **Authorization code**. The word `implicit` in the consent flow name refers to granting consent without an additional confirmation screen. [OAuth2 provider](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/)

## 5. Create the application and configure access

1. Go to **Applications → Applications**.
2. Click **Create**.
3. Enter the following values.

| Field | Value |
| --- | --- |
| Name | `MaterialenBuddy` |
| Slug | `materialenbuddy` |
| Provider | `MaterialenBuddy provider` |
| Launch URL | `http://localhost:8000` |
| Policy engine mode | **Any** |

4. Save and open the application.
5. Open **Policy / Group / User Bindings**.
6. Click **Bind existing Policy / Group / User**.
7. Choose the **Group** tab or type and select `materialenbuddy-admins`.
8. Turn **Enabled** on, leave **Negate** off, set **Order** to 10, and save.
9. Repeat for `materialenbuddy-users` with **Order** set to 20.
10. Verify that **Policy engine mode** is **Any**. Membership in either group grants access.

- [ ] The provider and application are saved, and both groups are bound.

## 6. Configure webapp/.env

1. Open the `webapp` directory in your editor.
2. Open `.env`. If the file is missing, create a file named exactly `.env` in that directory.
3. Keep the existing database settings and any `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD` values.
4. Add the lines below. If a setting already exists, update it in place so each setting appears once.

```env
AUTHENTIK_DISCOVERY_URL=http://localhost:9000/application/o/materialenbuddy/.well-known/openid-configuration
AUTHENTIK_CLIENT_ID=PASTE_CLIENT_ID_HERE
AUTHENTIK_CLIENT_SECRET=PASTE_CLIENT_SECRET_HERE
AUTHENTIK_REDIRECT_URI=http://localhost:8000/auth/callback
AUTHENTIK_ADMIN_GROUP=materialenbuddy-admins
AUTHENTIK_USER_GROUP=materialenbuddy-users
SESSION_SECRET=PASTE_NEW_RANDOM_SECRET_HERE
SESSION_COOKIE_SECURE=false
```

5. If the web app runs in Docker, use the following value for the first line.

```env
AUTHENTIK_DISCOVERY_URL=http://host.docker.internal:9000/application/o/materialenbuddy/.well-known/openid-configuration
```

6. Open the provider in Authentik and copy the actual **Client ID** to `AUTHENTIK_CLIENT_ID`.
7. Copy the actual **Client Secret** to `AUTHENTIK_CLIENT_SECRET`.
8. Open PowerShell and run the following code to generate a new session secret.

```powershell
$sessionBytes = New-Object byte[] 48
$sessionGenerator = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$sessionGenerator.GetBytes($sessionBytes)
[Convert]::ToBase64String($sessionBytes)
$sessionGenerator.Dispose()
```

9. Copy the output to `SESSION_SECRET`.
10. Save `.env`.
11. Verify that you replaced all three `PASTE_...` placeholders.

Keep these secrets in `.env`. If you run the web app directly with Python, make sure the existing `DATABASE_URL` points to your running MySQL database. With Docker, `docker-compose.yaml` configures the connection using the existing Docker database settings.

- [ ] The `.env` file is configured and saved.

## 7. Check the discovery URL

1. Copy only the URL from `AUTHENTIK_DISCOVERY_URL` in `.env`.
2. Open the URL in your browser.
3. Verify that the response is JSON containing `issuer`, `authorization_endpoint`, `token_endpoint`, and `jwks_uri`.
4. Verify that the URLs use the Authentik hostname you chose in section 2.
5. If you see an error, check that the application slug is exactly `materialenbuddy` and that the provider is linked to it.

- [ ] The discovery URL returns JSON.

## 8. Start or restart the website

Follow the option you chose in section 2. Open a terminal in `webapp` and confirm the working directory before running the commands.

### Option A — Run the web app with Docker

1. Make sure Docker Desktop is running.
2. Run the following command from `webapp`.

```powershell
docker compose up -d --build
```

3. Check the service status.

```powershell
docker compose ps
```

4. Verify that `db` is healthy and `web` is running.
5. If `web` restarts or stops, check the logs.

```powershell
docker compose logs --tail 100 web
```

### Option B — Run the web app directly with Python

1. Make sure your existing MySQL database is running.
2. Activate your existing Python environment if you use one.
3. Install the required packages from `webapp`.

```powershell
python -m pip install -r requirements.txt
```

4. If the web app is already running in a terminal, stop it with **Ctrl+C**.
5. Start the website from `webapp`.

```powershell
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

6. Keep the terminal open while using the website.

- [ ] The website starts without errors.

## 9. Test sign-in as a website administrator

1. Open a new private browser window.
2. Open `http://localhost:8000`.
3. Click **Inloggen of account maken** (Sign in or create an account).
4. Verify that the Authentik sign-in screen opens.
5. Sign in as `materialenbuddy-admin` with the password you set.
6. Complete any additional steps in your Authentik sign-in flow.
7. Verify that you return to MaterialenBuddy.
8. Verify that you can view stock and access the stock and material management controls.
9. To inspect the signed-in account and role, open `http://localhost:8000/auth/me` in the same private window.
10. Close all private windows to end the session before testing registration.

- [ ] The website administrator can sign in and access the management controls.

## 10. Test self-registration and user permissions

1. Open a new private browser window.
2. Go to `http://localhost:8000`.
3. Click **Inloggen of account maken** (Sign in or create an account).
4. Click **Registreren** (Register) or the enrollment link below the Authentik sign-in form.
5. Enter a new, unique test username, such as `materialenbuddy-testuser`.
6. Enter a name and an email address you can use for this test.
7. Enter the same password in both password fields.
8. Submit the registration form.
9. Verify that registration succeeds and that you return to the website. If Authentik opens its user interface first, return to `http://localhost:8000` and click the sign-in button.
10. In your regular browser window, open the Authentik admin interface with your Authentik administrator account.
11. Go to **Directory → Users** and open the new test user.
12. Under **Groups**, verify that the user belongs to `materialenbuddy-users` and that `materialenbuddy-admins` is absent.
13. In the private window, verify that the test user can view stock and add items to an order list.
14. Submit a test order using only data you want to keep in your local database.
15. Verify that the test user cannot access stock or material management.

- [ ] Registration works and the account automatically joins the user group.
- [ ] The user can place orders and the administrator can manage stock.

## 11. Troubleshooting

| Symptom | What to check or do |
| --- | --- |
| The registration link is missing | Check the Enrollment flow on the Identification stage used by the authentication flow, as described in section 3.7. Test in a new private window. |
| Authentik does not create the user | Check the stage order: Prompt 10, User Write 20, User Login 30. Set **User creation mode** to **Always create**. |
| Registration succeeds but access is denied | Check the user's group and the two application bindings. Verify that the policy engine mode is **Any**. |
| Redirect URI error | Set the provider and `.env` to exactly `http://localhost:8000/auth/callback`, then restart the web app. |
| Invalid client or client authentication failed | Copy the Client ID and Client Secret from the linked provider to `.env` again and restart the web app. |
| The web app cannot retrieve discovery metadata | Check the URL from section 7. With Docker, use `host.docker.internal` if it is reachable. |
| The website keeps redirecting to sign-in | Verify that `SESSION_COOKIE_SECURE=false` for local HTTP, use `localhost:8000` consistently, and restart after making changes. |
| The account is not in an allowed group | Check that the group names in Authentik and `.env` match exactly. Sign in again after making changes. |
| The token does not include groups | Select the default profile scope mapping and enable **Include claims in id_token** in the provider. Sign in again. |
| The browser signs in with the previous account automatically | Close all private windows and open a new one. The website and Authentik maintain separate sessions. |
| Port 8000 is in use | Stop the previous web app in its terminal or Docker service before starting it again. |

## Completion checklist

- [ ] All steps above are complete.
- [ ] The administrator can sign in and manage stock.
- [ ] New users can register themselves.
- [ ] New accounts automatically join `materialenbuddy-users`.
- [ ] Users can place orders and have the intended access permissions.

This completes the local integration. When deploying to a public domain, configure the Authentik URL, callback URL, and HTTPS cookie setting for that environment.
