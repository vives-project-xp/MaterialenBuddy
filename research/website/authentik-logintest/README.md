# Authentik Login Test

## 1. Goal

We used a Windows laptop to test how to serve a simple HTML website with Docker and protect it with **Authentik**. We then tested how to restrict access to an administrator group.

**Test status.** We tested a regular website and a separate admin website. Combining them into a single website with role-specific features is a planned follow-up.

> This guide is based on our test steps and the original Word document. Some configurations changed during testing. Check the current files before recreating the environment.

## 2. Tools and components

| Component | Purpose |
| --- | --- |
| Windows and VS Code | Edit files and run commands |
| Docker Desktop | Run containers locally |
| Docker Compose | Configure and start multiple containers |
| Nginx (`nginx:alpine`) | Serve static HTML pages |
| Authentik | Manage sign-in and access policies |
| PostgreSQL | Store Authentik data |
| Proxy Provider | Protect web requests through Authentik |
| Embedded Outpost | Apply Authentik's proxy access controls |

We ran the test locally on the laptop.

## 3. First HTML website

We created an `index.html` file in the `html-testwebsite` directory.

```html
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Authentik Test</title>
</head>
<body>
    <h1>Welkom!</h1>
    <p>Deze website wordt later beveiligd met authentik.</p>
</body>
</html>
```

We first opened the page directly in the browser. Live Server is an optional tool for this first check.

## 4. Serving the website with Docker and Nginx

We started an Nginx container using `html-testwebsite/compose.yaml`. This was the initial configuration.

```yaml
services:
  website:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

- `image` selects the Nginx container image.
- `8080:80` maps port 8080 on the laptop to port 80 in the container.
- `volumes` mounts the local HTML file inside the container.
- `:ro` makes the mount read-only.

Run the following commands from the project directory.

```powershell
docker compose up -d
docker compose ps
```

The page was available at `http://localhost:8080`.

Later in the test, we updated the website configuration and added a second Nginx service called `adminwebsite`.

## 5. Installing Authentik separately

We created the `authentik-server` directory for the authentication server and downloaded the official Docker Compose configuration.

```powershell
Invoke-WebRequest -Uri "https://docs.goauthentik.io/compose.yml" -OutFile "compose.yml"
```

Our Authentik configuration used three services.

1. `postgresql` stores Authentik data.
2. `server` provides the web interface and handles sign-in.
3. `worker` runs background tasks.

We set values such as `PG_PASS` and `AUTHENTIK_SECRET_KEY` in `.env`. Keep these secrets out of GitHub.

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps
```

The admin interface was available at `http://localhost:9000`. We used `/if/flow/initial-setup/` for the initial setup with the `akadmin` account.

Use placeholders such as `<ADMIN_PASSWORD>` and `<TESTUSER_PASSWORD>` in notes. Store actual passwords in a password manager.

## 6. Configuring the first protected application

Screenshots from the original Word document follow.

![Application overview in Authentik](screenshots/01_applicatie_aanmaken.png)

![Entering the application name and slug](screenshots/02_applicatienaam_en_slug.png)

![Selecting a Proxy Provider](screenshots/03_proxy_provider_kiezen.png)

![Configuring the Proxy Provider](screenshots/04_proxy_provider_configureren.png)

![Internal host and token validity](screenshots/05_interne_host_en_token.png)

![Bindings for the first application](screenshots/06_bindings_eerste_applicatie.png)

![Created HTML test application](screenshots/07_applicatie_aangemaakt.png)

In the Authentik admin interface, we created an application with a **Proxy Provider**.

| Setting | Test value |
| --- | --- |
| Application | `HTML Test Website` |
| Slug | `html-test` |
| Provider | `Provider for HTML Test Website` |
| Type | Proxy |
| External host | `http://localhost:8081` |
| Internal host (initial setup) | `http://host.docker.internal:8080` |
| Authorization flow | `default-provider-authorization-implicit-consent` |

The **internal host** is where Authentik retrieves the website. The **external host** is the address visitors open.

We left the application's additional bindings empty. Signed-in users could access it once the proxy was connected.

## 7. Linking the Embedded Outpost

Screenshots from the original Word document follow.

![Embedded Outpost in the list](screenshots/08_embedded_outpost_overzicht.png)

![Embedded Outpost details](screenshots/09_embedded_outpost_details.png)

![Linking the application to the outpost](screenshots/10_outpost_applicatie_koppelen.png)

![Provider linked to the outpost](screenshots/11_outpost_provider_gekoppeld.png)

Under **Applications → Outposts**, we edited **authentik Embedded Outpost** and added `HTML Test Website` to the selected applications.

We checked that the outpost was healthy and that the provider was linked. We also added the following port mapping to the Authentik server configuration.

```yaml
ports:
  - ${COMPOSE_PORT_HTTP:-9000}:9000
  - ${COMPOSE_PORT_HTTPS:-9443}:9443
  - "8081:9000"
```

We applied the configuration again with `docker compose up -d`.

The mapping exposes the Authentik server on port 8081. Access to the protected website also depends on the Proxy Provider, external host, and routing configuration.

We tested sign-in in a private browser window. Authentik displayed the sign-in screen and redirected us to the test website after sign-in.

## 8. Creating and testing users

Screenshots from the original Word document follow.

![Selecting the user type](screenshots/12_gebruiker_type_kiezen.png)

![Entering user details](screenshots/13_gebruiker_gegevens.png)

![User overview](screenshots/14_gebruikers_overzicht.png)

We used two accounts.

| Account | Purpose |
| --- | --- |
| `akadmin` | Test administrator |
| `testuser` | Regular user |

Under **Directory → Users**, we created the regular account as an *Internal User* and set its password separately. We signed in with both accounts and checked their access.

The Authentik administrator role and the website administrator role have different responsibilities.

## 9. Creating a website administrator group

Screenshot from the original Word document follows.

![Group overview](screenshots/15_groepen_overzicht.png)

Under **Directory → Groups**, we created the `website-admins` group.

- We added `akadmin` to `website-admins`.
- We kept `testuser` outside the group.
- We left **Superuser privileges** disabled. The group is for controlling access to the website.

We used this group to test group-based access control.

## 10. Creating a separate admin page and application

Screenshots from the original Word document follow.

![Adding a binding to the admin application](screenshots/16_admin_binding_toevoegen.png)

![Binding settings for the admin application](screenshots/17_admin_binding_instellingen.png)

We created a simple `admin.html` page with the message **“Welcome, administrator!”**. We then tested how to restrict access to administrators.

We created a second application in Authentik.

| Setting | Test value |
| --- | --- |
| Application | `Admin Website` |
| Slug | `admin-website` |
| Provider | `Provider for Admin Website` |
| External host | `http://localhost:8082` |
| Access | Group `website-admins` |

Under **Configure Bindings**, we selected a group binding for `website-admins`, left *Negate Result* off, and set *Failure Result* to **Deny / Don't pass**. The intended behavior was to deny access to users outside the group.

We linked this application to the Embedded Outpost and added a mapping for port `8082` to the server configuration.

```yaml
ports:
  - ${COMPOSE_PORT_HTTP:-9000}:9000
  - ${COMPOSE_PORT_HTTPS:-9443}:9443
  - "8081:9000"
  - "8082:9000"
```

## 11. Docker networks and two Nginx services

The website and Authentik ran in separate Compose projects. We listed their networks with the following command.

```powershell
docker network ls
```

The list included `authentik-server_default` and `authentik-test_default`.

We adjusted the network connection so the proxy could reach the correct Nginx service. We also split the website into two services.

- `website` serves the regular website.
- `adminwebsite` serves the admin website.

Both services appeared as **Up** in `docker compose ps`. The output showed the internal port `80/tcp` for both services without a published host port.

The original Word document leaves the final `compose.yaml`, network definitions, and the admin provider's final internal host unspecified. Check the current project files for those details.

## 12. Tests and results

| Test | Result |
| --- | --- |
| Open the simple HTML page locally | Passed |
| Start Nginx with Docker | Passed |
| Open Authentik on port 9000 | Passed |
| Display the Authentik sign-in screen for the website | Passed |
| Sign in as an administrator | Passed |
| Create a regular user and sign in | Passed |
| Use the administrator group for access control | Tested |
| Open the admin website with the administrator account | Access granted |
| Open the admin website with the regular account | Access denied |
| Run a separate admin service with Docker | Passed |

During setup, we saw errors and a **Not Found** page. We then adjusted the Docker services and their connections. Reproducing the test requires keeping a record of the final configuration.

## 13. Security considerations

Users can enter a URL directly even when the interface hides the link. We tested admin access using an **Authentik group policy**. Check that the regular website and other routes also restrict access to `admin.html` and that any API endpoints enforce their own permission checks.

This test uses HTTP on `localhost`. Deployment to the school server requires HTTPS, secure storage of secrets, appropriate network access, and suitable authentication settings.

## 14. Planned follow-up

The planned follow-up for this test is a single website that shows different controls or features based on the user's role after sign-in.

1. Combine the two pages into one website.
2. Add a small Python backend using FastAPI.
3. Reliably pass the signed-in user's identity and group membership to the backend.
4. Display additional controls for administrators.
5. Enforce administrator permissions server-side on admin API endpoints, including direct requests.

## 15. What to keep to reproduce the test

- The test site's [`index.html`](html-testwebsite/index.html) and [`admin.html`](html-testwebsite/admin.html).
- The current [website `compose.yaml`](html-testwebsite/compose.yaml).
- The current [Authentik server `compose.yml`](authentik-server/compose.yml).
- An `.env.example` file with placeholder passwords and keys.
- A record of the Authentik applications, providers, group bindings, and outpost assignments, using screenshots or a secure export where appropriate.
- A list of the Docker networks and ports used.

Keep a record or backup of the Authentik settings as well. Most of the configuration lives in PostgreSQL, including users, groups, and providers.

---

*Summary. We ran Docker, Nginx, and Authentik locally, created users and groups, and tested restricted access to a separate admin website. A single role-based website with a FastAPI backend is a planned follow-up to this test.*
