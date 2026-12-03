# Project Documentation

This folder contains the MaterialenBuddy architecture diagram and supporting visuals.

- The [architecture diagram](architecture.drawio) shows how the web app, database, and robot work together.
- The [communication diagram](communication.drawio) is a block diagram of how every part of the project talks to each other: user/browser, web app, Authentik, the databases, and the robot (LiDAR, Raspberry Pi, Create 3).
- The [system overview with photos](systeem-overzicht.drawio) shows the same communication with the actual images from the [images folder](images/), in three zones (hospital staff, server VM, robot) — an easy diagram to explain to anyone.
- The [images folder](images/) contains illustrations of the hardware and software used in the project.
- The [project video](Video%27s/Untitled%20design.mp4) accompanies the documentation.

## Guides

- [Running the website with Docker](docker-handleiding.md) — step-by-step guide: first start the website locally with Docker, then deploy it to the school VM.
- [Authentik: adding a person](authentik-gebruiker-toevoegen.md) — how to add a regular user, a staff member, or an authentik-admin to the Authentik installation.
