# Start Authentik

The official `compose.yml` and an `.env` file with unique random secrets are ready. Keep the `.env` file private. The existing `.gitignore` excludes it.

1. Start Docker Desktop and wait for Docker to finish starting.
2. Open a terminal in this directory (`authentik-server`).
3. Start Authentik.

   ```powershell
   docker compose up -d
   ```

4. Open http://localhost:9000 and complete the initial setup for `akadmin`.
5. Follow the [integration guide](../documentatie/authentik-installation.md), starting at section 2. Create the groups, the separate MaterialenBuddy administrator account, the enrollment flow that automatically assigns the user role to new accounts, and the application and provider.
6. Enter the provider details in `webapp/.env` and restart the web app.

Complete the Authentik configuration above to enable sign-in and self-registration.

Check the status and logs from this directory.

```powershell
docker compose ps
docker compose logs --tail=50 server worker
```

Stop the containers and keep the data.

```powershell
docker compose down
```

Keep a copy of `.env` with your Authentik database backup. Use the same secret key when restarting Authentik. Authentik uses its own database, separate from the MaterialenBuddy MySQL database.

[Official Authentik installation guide](https://docs.goauthentik.io/install-config/install/docker-compose/)
