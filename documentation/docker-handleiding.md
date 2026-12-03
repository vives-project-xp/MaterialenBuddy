# Guide: running the website with Docker (locally first, then on the VM)

This guide walks you through **how to start the MaterialenBuddy website with Docker for the
first time** on your own computer, and then **how to set it up on the school VM**. You do not
need any Docker experience: every step is explained.

> **Read first:** the website is made up of three parts, each running in Docker:
>
> | Component | Purpose | Runs on |
> | --- | --- | --- |
> | **Authentik** | login (login page + users) | port **9000** |
> | **MySQL** | the database with medicines and stock | internal, not reachable directly |
> | **Web app** | the FastAPI website itself | port **8000** |
>
> At the end you open `http://...:8000` in your browser, log in through Authentik
> (`http://...:9000`) and use the website.

---

## Part A — Local installation (your own computer)

### Step A1 — What do you need?

You need two programs. Check that they are installed:

**1. Docker Desktop**

- Check whether Docker is already installed: open **PowerShell** and type:
  ```powershell
  docker --version
  ```
  If you get something back like `Docker version 27.x.x, build ...`, you have it.
- Not installed yet? Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/),
  download **Docker Desktop for Windows** and install it.
- Start Docker Desktop once (icon at the top-right of your taskbar). Wait until the icon
  is green and it says *Docker Desktop is running*. Only then can you run `docker` commands.

**2. Git** (only if you don't have the project on your computer yet)

- Check with:
  ```powershell
  git --version
  ```
- Not installed? Install it from [git-scm.com](https://git-scm.com/downloads).

**3. The project on your computer**

If you haven't cloned the project yet:

```powershell
git clone git@github.com:VIVES-project-xp/MaterialenBuddy.git
```

Everything now lives in the `MaterialenBuddy` folder. In this guide we refer to paths using
short paths like `website/webapp` — that means: *the `website/webapp` folder inside your
own copy of the project*.

---

### Step A2 — Start authentication (Authentik)

Authentik is the login system. We start it first, because the web app later needs
something in its admin panel (an "application" with a secret).

1. Open **PowerShell** and go to the folder containing Authentik's `docker-compose.yaml`:
   ```powershell
   cd website\authentik
   ```
   (Replace `website\authentik` with the path to that folder in your project.)

2. Start the containers:
   ```powershell
   docker compose up -d
   ```
   - `-d` means *detached*: the containers run in the background and your terminal
     stays free.
   - The first time, Docker downloads the required "images" (small packages of
     software). This can take a few minutes. That is normal.
   - At the end you see a status per container. Don't worry about the details: as long as
     there is no `ERROR`, everything is fine.

3. Wait **about 30 seconds** (Authentik needs a moment the first time to boot up) and then
   open in your browser:
   ```text
   http://localhost:9000/
   ```

4. You see the **Let's get started** screen (or *Set up authentik*). This is the
   first-run wizard. Here you create the first administrator:
   - Fill in a **username**, for example `akadmin`.
   - Fill in a **password**. Remember or note it down separately — this is the only
     account with which you can open the admin panel.
   - Click **Create**.

5. You are now logged in and see the dashboard.

> 💡 **Handy check:** want to be sure the containers are running? Type in PowerShell:
> ```powershell
> docker compose ps
> ```
> You should see `authentik` and `postgres` with status `running` (and possibly `healthy`).

---

### Step A3 — Create an application in the Authentik admin panel

The web app can only log in through Authentik once a **provider** and an
**application** have been created for it. Do this now, one time.

1. Open in your browser:
   ```text
   http://localhost:9000/if/admin/
   ```
   (Log in again with `akadmin` if needed.)

2. **Create the provider:**
   - In the left menu click **Providers** → **Add** → **OpenID Provider** (OIDC).
   - **Name**: `materialenbuddy`
   - Leave everything else on the default values and click **Save**.

3. **Create the application:**
   - In the left menu click **Applications** → **Add**.
   - Fill in:
     - **Name**: `materialenbuddy`
     - **Provider**: choose the `materialenbuddy` you just created.
     - **Client ID**: `materialenbuddy`
     - **Client type**: leave it on *Confidential*.
     - **Redirect URIs**: add the following two lines:
       ```text
       http://localhost:8000/auth/callback
       http://10.20.233.15:8000/auth/callback
       ```
       (The first is for running locally, the second is already for the VM.)
   - Click **Save**.

4. **Copy the client secret:**
   - In the list, click on the application `materialenbuddy` to open it.
   - There you see a **Client secret**. That is a long code.
   - **Copy that code** (or click the button to show it again).
     - ⚠️ Store it somewhere temporarily (e.g. a text file). You need it in the
       next step. You will not be able to see this secret again afterwards.

---

### Step A4 — Start the web app + database (in Docker)

1. Open PowerShell and go to the web app folder:
   ```powershell
   cd website\webapp
   ```

2. Create a `.env` file so the web app gets the right settings. We base it on the example
   file and fill in two values. In PowerShell:

   ```powershell
   # 1) Copy the example to the real file
   Copy-Item .env.example .env

   # 2) Generate a long random session key (paste that into .env just now)
   (Get-Random) + (Get-Random) + (Get-Random)
   ```

   Then open the `.env` file in your favorite editor and fill in:
   ```env
   AUTHENTIK_ISSUER=http://host.docker.internal:9000
   AUTHENTIK_CLIENT_SECRET=<paste the client secret from step A3 here>
   SESSION_SECRET=<paste the long random string here>
   ```
   Note two things:
   - `AUTHENTIK_ISSUER` must point to `host.docker.internal` (not `localhost`):
     the web app runs in a container, and from there the host where
     Authentik runs is reachable via that special name. See the explanation in
     step B6 for the full details.
   - `AUTHENTIK_REDIRECT_URI` stays `http://localhost:8000/auth/callback`, because
     that URL is used by the *browser*.

   - ⚠️ Do not share the `.env` file and do **not** commit it to Git (it is in
     `.dockerignore` and `.gitignore`); it contains a secret.

3. Start the web app and the database together:
   ```powershell
   docker compose up -d --build
   ```
   - `--build` means: build the web app image first (the first time
     this takes about a minute).
   - `-d` means: run the containers in the background. Your terminal
     stays free.
   - Two containers now run: `db` (MySQL) and `web` (the website).
   - The database is **automatically** filled on first start with the schema
     (`website/database/materialenbuddy_test_database.sql`) and test data
     (`website/database/02-seed.sql`).

4. **Done!** Open in your browser:
   ```text
   http://localhost:8000/
   ```
   - Click **Login** → you are redirected to `http://localhost:9000`.
   - Log in with `akadmin` (or another created user) → you come back
     to the website and see the stock list.

> 💡 Because we used `-d`, you can just close the terminal now: the containers
> keep running in the background as long as Docker Desktop is running. Want to see the log?
> Then: `docker compose logs -f` (stop with `Ctrl+C`).

---

### Step A5 — Useful commands and problems

**Commands you will often need** (run in the folder where the matching
`docker-compose.yaml` sits: `website\authentik` or `website\webapp`):

| What you want | Command |
| --- | --- |
| See which containers are running | `docker compose ps` |
| Read the logs | `docker compose logs -f` (stop with `Ctrl+C`) |
| Stop everything (data is kept) | `docker compose down` |
| Stop everything and delete all data | `docker compose down -v` |
| Restart after changes | `docker compose up -d --build` |

> ⚠️ `down -v` also deletes the **entire database** and (for Authentik) all
> created users. Use this only when you really want to start completely fresh.

**Problems?**

| Symptom | Fix |
| --- | --- |
| `docker` gives an error / "not recognized" | Docker Desktop is not running. Start Docker Desktop and wait until the icon is green. |
| The website shows an error at login, or you end up on an Authentik error page | Check that `AUTHENTIK_CLIENT_SECRET` in `.env` exactly matches the secret from step A3. Then: `docker compose down` and again `docker compose up -d --build`. |
| `localhost:8000` is not reachable | `docker compose ps`: is the web app container `running`? Check with `docker compose logs web` what is wrong. |
| Database errors (HTTP 500 on `http://localhost:8000/voorraad`) | The first start of MySQL is slow. Wait a minute, try again. If it keeps failing: `docker compose logs db`. |
| Authentik does not respond on `localhost:9000` | Wait 30 seconds longer, then `docker compose ps` and `docker compose logs authentik`. |

---

## Part B — Setting up the website on the school VM

On the VM we do **exactly the same** as locally: Authentik in one folder, web app +
database in the other. The only difference is that the computer is Linux instead of
Windows, and that others reach the website via the VM's IP:
`http://10.20.233.15`.

### Step B1 — What do you need on the VM?

The VM is a Linux computer (Ubuntu 22.04). There you need:

1. **Access to the VM** — log in via SSH with an account that has privileges
   (or `sudo`).
2. **Git** — to download the project.
3. **Docker** — to start the containers.

> 💡 **A VM is just a computer inside a computer.** You "install"
> software on it exactly like on a regular computer, only with
> Linux commands instead of Windows installers.

---

### Step B2 — Install Docker and Git on the VM

1. Log in to the VM (via SSH or a local terminal):
   ```bash
   ssh <username>@10.20.233.15
   ```

2. Install Git (if it is not there yet — check first with `git --version`):
   ```bash
   sudo apt update
   sudo apt install -y git
   ```

3. Install Docker with the official install script:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   ```
   This downloads Docker and installs it. After a few minutes it is ready.

4. Let your user use Docker without `sudo` every time:
   ```bash
   sudo usermod -aG docker $USER
   ```
   > ⚠️ **After this line you must close the terminal window and
   > log in again** (the group change only takes effect in a new session).
   > Close your SSH connection and log in again via `ssh`.

5. Check:
   ```bash
   docker --version
   ```
   You now see a version number. The container engine already runs automatically
   (on Linux the Docker service starts itself; you do not need to start "Docker Desktop"
   as on Windows).

---

### Step B3 — Put the project on the VM

1. Choose a folder where you want the project, for example on your home folder:
   ```bash
   cd ~
   ```

2. Clone the project (same command as locally):
   ```bash
   git clone git@github.com:VIVES-project-xp/MaterialenBuddy.git
   cd MaterialenBuddy
   ```

   > 💡 **Tip for later:** if you change code and want that change on the VM
   > too, type in the project folder on the VM:
   > ```bash
   > git pull
   > docker compose up -d --build
   > ```
   > This fetches the newest code and rebuilds the containers.

---

### Step B4 — Start Authentik on the VM

This is literally the same as step A2, but with Linux path names:

```bash
cd website/authentik
docker compose up -d
```

Wait half a minute, and open **from a computer connected to the
school network** in the browser:

```text
http://10.20.233.15:9000/
```

You see the **first-run wizard** (same as locally). Create the first
administrator (e.g. `akadmin` with a password you remember).

> 💡 **Computers outside the school network** may not be able to reach the VM.
> Test from a computer at school, or via a network that can reach the VM.

**Check:**

```bash
docker compose ps
```

You should see `authentik` and `postgres` running.

---

### Step B5 — Create the application in the VM admin panel

Exactly the same steps as **step A3**, but on
`http://10.20.233.15:9000/if/admin/`:

1. **Providers** → **Add** → **OpenID Provider**, name `materialenbuddy`, **Save**.
2. **Applications** → **Add**:
   - Name: `materialenbuddy`
   - Provider: `materialenbuddy`
   - Client ID: `materialenbuddy`
   - Redirect URIs:
     ```text
     http://10.20.233.15:8000/auth/callback
     http://localhost:8000/auth/callback
     ```
3. Open the application and **copy the Client secret**. Store it.

---

### Step B6 — Start the web app + database on the VM

1. Go to the web app folder:
   ```bash
   cd ~/MaterialenBuddy/website/webapp
   ```

2. Create `.env` with the right values **for the VM**. Note: two lines
   differ from the local example!

   ```bash
   cat > .env << 'EOF'
   AUTHENTIK_ISSUER=http://host.docker.internal:9000
   AUTHENTIK_CLIENT_ID=materialenbuddy
   AUTHENTIK_CLIENT_SECRET=<the client secret from step B5>
   AUTHENTIK_REDIRECT_URI=http://10.20.233.15:8000/auth/callback
   WEBAPP_PUBLIC_URL=http://10.20.233.15:8000
   SESSION_SECRET=<long random string>
   SESSION_MAX_AGE_SECONDS=28800
   EOF
   ```

   Where do you get that long random string from? On Linux:
   ```bash
   openssl rand -hex 16
   ```
   Paste the output into the `SESSION_SECRET=` line of the file.

   **Why `host.docker.internal:9000`?** The web app runs in a container.
   From inside that container, `localhost` is *the container itself*, not the VM. The
   special name `host.docker.internal` is the VM as seen from the container.
   `docker-compose.yaml` already sets that as the default, but being explicit is better.
   The **redirect URI** does stay the real URL (`10.20.233.15:8000`), because that
   is used by the *browser*.

3. Start everything:
   ```bash
   docker compose up --build
   ```

4. Open from a computer on the school network:
   ```text
   http://10.20.233.15:8000/
   ```
   Click **Login** → you end up on `http://10.20.233.15:9000` → log in with
   `akadmin` → done, the website is running on the VM! 🎉

---

### Step B7 — Checking & practical use on the VM

**The website only runs as long as Docker is running.** After a VM reboot
you must start the containers again. Always use `-d` (background) here:

```bash
cd ~/MaterialenBuddy/website/authentik
docker compose up -d

cd ~/MaterialenBuddy/website/webapp
docker compose up -d
```

**Deploy new code** (from the project folder on the VM):

```bash
git pull
cd website/webapp
docker compose up -d --build
```

**Add new users:**

See the [Authentik: adding a person](authentik-gebruiker-toevoegen.md) guide.
That guide assumes you reach the VM on `http://10.20.233.15:9000`, and describes per role
(regular user / staff / authentik-admin) exactly which buttons you use in the admin panel.

**Useful commands on the VM** (same as locally, but with Linux syntax):

| What you want | Command |
| --- | --- |
| See which containers are running | `docker compose ps` |
| Read the logs (live) | `docker compose logs -f` (stop with `Ctrl+C`) |
| Stop everything (data is kept) | `docker compose down` |
| Restart | `docker compose up -d` |
| Rebuild the web app after a code change | `docker compose up -d --build` |
| Stop everything + delete data | `docker compose down -v` |

---

## Part C — The whole picture at a glance

```text
+------------------------------------------------------+
|  Browser (on a computer on the school network)       |
|  - website:  http://10.20.233.15:8000                |
|  - login:    http://10.20.233.15:9000                |
+------------------------------------------------------+
              |  (HTTP through the VM's ports 8000 and 9000)
+------------------------------------------------------+
|  School VM (Linux) — Docker runs here                |
|                                                      |
|  Containers (website/authentik/docker-compose.yaml): |
|   - authentik  → port 9000  (login system)           |
|   - postgres   → internal   (data for authentik)     |
|                                                      |
|  Containers (website/webapp/docker-compose.yaml):    |
|   - web        → port 8000  (the website itself)     |
|   - db         → internal   (MySQL with the stock)   |
+------------------------------------------------------+
```

**A user who wants to log in to the website** only needs:

1. A browser with access to the VM's IP.
2. An account that someone (an authentik-admin) created via
   [the guide](authentik-gebruiker-toevoegen.md).
3. The address `http://10.20.233.15:8000` in the browser.

---

## Frequently asked questions

**Q: Do I have to "activate" anything or start a service on the VM after a reboot?**
A: The containers do not start automatically after a reboot. In the two folders
(authentik + web app) type: `docker compose up -d`. Together that takes a minute.

**Q: I change code locally — how does that change get onto the VM?**
A: You commit your changes to GitHub, and on the VM you type in the project folder:
`git pull`, and then in `website/webapp`: `docker compose up -d --build`. The
web app container is then rebuilt with the new code.

**Q: Can I use *one* command on the VM that starts everything?**
A: Not yet, but you can write a `start.sh` in `website/` yourself with the two
`docker compose up -d` commands. That is not required, just a handy bonus.

**Q: Why two `.env` files (one local, one on the VM) — and why different values?**
A: The local web app talks to `http://localhost:9000` (Authentik sits on the
same computer). On the VM the web app container talks to
`http://host.docker.internal:9000`, and the browser uses
`http://10.20.233.15:8000` as the public URL. Each `.env` describes the
environment it is in.

**Q: May I use the same `SESSION_SECRET` on the VM and locally?**
A: No problem, but it is cleaner to use two different ones — then session
cookies cannot accidentally be valid in both environments.

**Q: I want to run the website on a third computer (e.g. another VM). Does
that work?**
A: Yes, exactly the same steps as in Part B. Only change the URLs to that
computer's IP, and add the matching redirect URI in the Authentik admin panel
(Applications → your application → Redirect URIs).
