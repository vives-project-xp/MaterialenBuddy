# Website

Healthcare staff can use the MaterialenBuddy web app to check medication stock and request a delivery. To request a delivery, users choose a destination and enter the quantity needed for each medication. Users with the `staff` role can also replenish stock. Delivery requests and stock levels are stored in MySQL.

## Components

- The [web app README](webapp/README.md) explains how the frontend, FastAPI backend, and API work, and how to run the app locally.
- The [MySQL schema](database/materialenbuddy_test_database.sql) defines the tables for medicines, stock, and deliveries. The [seed file](database/02-seed.sql) provides test data.
- [`authentik/`](authentik/) contains the Docker Compose configuration for signing in with Authentik.

## Guides

- The [website user guide](../documentation/website-user-guide.md) shows how to sign in, request a delivery, and manage stock.
- The [Docker setup guide](../documentation/docker-handleiding.md) explains how to start the web app, database, and Authentik locally and on the school VM.
- The [Authentik account guide](../documentation/authentik-gebruiker-toevoegen.md) explains how to add users and assign roles.


