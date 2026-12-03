# Handleiding: de website met Docker starten (eerst lokaal, daarna op de VM)

Deze handleiding legt stap voor stap uit hoe je de MaterialenBuddy-website **voor de eerste
keer met Docker** opstart op je eigen computer, en hoe je hem daarna **op de school-VM
zet**. Je hoeft geen Docker-ervaring te hebben: elke stap wordt uitgelegd.

> **Vooraf lezen:** de website bestaat uit drie onderdelen die elk in Docker draaien:
>
> | Onderdeel | Waarvoor | Draait op |
> | --- | --- | --- |
> | **Authentik** | inloggen (login-pagina + gebruikers) | poort **9000** |
> | **MySQL** | de database met medicijnen en voorraad | intern, niet rechtstreeks bereikbaar |
> | **Webapp** | de FastAPI-website zelf | poort **8000** |
>
> Op het einde open je in je browser `http://...:8000`, log je in via Authentik
> (`http://...:9000`) en gebruik je de website.

---

## Deel A — Lokale installatie (je eigen computer)

### Stap A1 — Wat heb je nodig?

Je hebt twee programma's nodig. Controleer of ze geïnstalleerd zijn:

**1. Docker Desktop**

- Controleer of Docker al geïnstalleerd is: open **PowerShell** en typ:
  ```powershell
  docker --version
  ```
  Als je iets terugkrijgt zoals `Docker version 27.x.x, build ...`, heb je het.
- Staat Docker nog niet? Ga naar [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/),
  download **Docker Desktop voor Windows** en installeer hem.
- Start Docker Desktop één keer (icoon rechtsboven in de taakbalk). Wacht tot het icoon
  groen is en er staat *Docker Desktop is running*. Pas dan kan je `docker`-commando's
  uitvoeren.

**2. Git** (alleen als je het project nog niet op je computer hebt)

- Controleer met:
  ```powershell
  git --version
  ```
- Staat Git nog niet? Installeer hem van [git-scm.com](https://git-scm.com/downloads).

**3. Het project op je computer**

Als je het project nog niet hebt geklonet:

```powershell
git clone git@github.com:VIVES-project-xp/MaterialenBuddy.git
```

Daarna zit alles in de map `MaterialenBuddy`. In deze handleiding noemen we de paden
korte paden zoals `website/webapp` — dat betekent: *de map `website/webapp` in jouw
eigen kopie van het project*.

---

### Stap A2 — Authenticatie starten (Authentik)

Authentik is het inlogsysteem. We starten hem als eerst, want de webapp heeft later
iets in zijn beheerpaneel nodig (een "toepassing" met een geheim).

1. Open **PowerShell** en ga naar de map waar `docker-compose.yaml` van Authentik staat:
   ```powershell
   cd website\authentik
   ```
   (Vervang `website\authentik` door het pad naar die map in jouw project.)

2. Start de containers:
   ```powershell
   docker compose up -d
   ```
   - `-d` betekent *detached*: de containers draaien in de achtergrond en je terminal
     blijft vrij.
   - De eerste keer downloadt Docker de benodigde "images" (kleine pakketten met
     software). Dat kan een paar minuten duren. Dat is normaal.
   - Je ziet op het einde per container een status. Geen zorgen over details: als er
     geen `ERROR` staat, is alles oké.

3. Wacht **ongeveer 30 seconden** (Authentik heeft de eerste keer even nodig om zich
   op te starten) en open daarna in je browser:
   ```text
   http://localhost:9000/
   ```

4. Je ziet het scherm **Let's get started** (of *Set up authentik*). Dit is de
   eerste-start-wizard. Hier maak je de eerste beheerder aan:
   - Vul een **gebruikersnaam** in, bijvoorbeeld `akadmin`.
   - Vul een **wachtwoord** in. Onthoud of noteer het apart — dit is het enige
     account waarmee je het beheerpaneel kunt openen.
   - Klik **Create**.

5. Je bent nu ingelogd en ziet het dashboard.

> 💡 **Handige controle:** wil je zeker weten of de containers draaien? Typ in
> PowerShell:
> ```powershell
> docker compose ps
> ```
> Je moet `authentik` en `postgres` zien met status `running` (en eventueel `healthy`).

---

### Stap A3 — Een toepassing aanmaken in het Authentik-beheerpaneel

De webapp mag pas inloggen via Authentik als er een **provider** en een
**applicatie** voor zijn aangemaakt. Dat doe je nu, één keer.

1. Open in je browser:
   ```text
   http://localhost:9000/if/admin/
   ```
   (Log eventueel opnieuw in met `akadmin`.)

2. **Provider aanmaken:**
   - Links in het menu klik je op **Providers** → **Add** → **OpenID Provider** (OIDC).
   - **Name**: `materialenbuddy`
   - Laat alles anders op de standaardwaarden staan en klik **Save**.

3. **Applicatie aanmaken:**
   - Links in het menu klik je op **Applications** → **Add**.
   - Vul in:
     - **Name**: `materialenbuddy`
     - **Provider**: kies de zojuist aangemaakte `materialenbuddy`.
     - **Client ID**: `materialenbuddy`
     - **Client type**: laat op *Confidential* staan.
     - **Redirect URIs**: voeg de volgende twee regels toe:
       ```text
       http://localhost:8000/auth/callback
       http://10.20.233.15:8000/auth/callback
       ```
       (De eerste is voor het lokaal draaien, de tweede is alvast voor de VM.)
   - Klik **Save**.

4. **Het client secret kopiëren:**
   - Klik in de lijst op de applicatie `materialenbuddy` om die open te doen.
   - Je ziet daar een **Client secret**. Dat is een lange code.
   - **Kopieer die code** (of klik op de knop om hem opnieuw te tonen).
     - ⚠️ Bewaar hem ergens tijdelijk (bijv. een tekstbestand). Je hebt hem in de
       volgende stap nodig. Dit geheim zie je daarna niet meer terug.

---

### Stap A4 — De webapp + database starten (in Docker)

1. Open PowerShell en ga naar de map van de webapp:
   ```powershell
   cd website\webapp
   ```

2. Maak een bestandje `.env` zodat de webapp de juiste instellingen krijgt. We
   baseren ons op het voorbeeldbestand en vullen twee waarden in. In PowerShell:

   ```powershell
   # 1) Kopieer het voorbeeld naar het echte bestand
   Copy-Item .env.example .env

   # 2) Maak een lange willekeurige sessiesleutel (vul die net in .env)
   (Get-Random) + (Get-Random) + (Get-Random)
   ```

   Open daarna het bestand `.env` in je favoriete editor en vul in:
   ```env
   AUTHENTIK_ISSUER=http://host.docker.internal:9000
   AUTHENTIK_CLIENT_SECRET=<plak hier de client secret uit stap A3>
   SESSION_SECRET=<plak hier de lange willekeurige string>
   ```
   Let op twee dingen:
   - `AUTHENTIK_ISSUER` moet op `host.docker.internal` staan (niet `localhost`):
     de webapp draait in een container, en van daaruit is de host waar
     Authentik op draait te bereiken via die speciale naam. Zie de uitleg bij
     stap B6 voor de volledige toelichting.
   - `AUTHENTIK_REDIRECT_URI` blijft `http://localhost:8000/auth/callback`, want
     die URL gebruikt de *browser*.

   - ⚠️ Deel het bestand `.env` niet en commit het **niet** naar Git (het staat in
     `.dockerignore` en `.gitignore`); het bevat een geheim.

3. Start de webapp en de database samen:
   ```powershell
   docker compose up -d --build
   ```
   - `--build` betekent: maak eerst het image van de webapp aan (de eerste keer
     duurt dat een minuut of zo).
   - `-d` betekent: laat de containers in de achtergrond draaien. Je terminal
     blijft dus vrij.
   - Nu draaien er twee containers: `db` (MySQL) en `web` (de website).
   - De database wordt **automatisch** gevuld bij de eerste start met het schema
     (`website/database/materialenbuddy_test_database.sql`) en testdata
     (`website/database/02-seed.sql`).

4. **Klaar!** Open in je browser:
   ```text
   http://localhost:8000/
   ```
   - Klik op **Inloggen** → je wordt doorverwezen naar `http://localhost:9000`.
   - Log in met `akadmin` (of een andere aangemaakte gebruiker) → je komt terug
     op de website en ziet de voorraadlijst.

> 💡 Omdat we `-d` gebruikten, kun je de terminal nu gewoon sluiten: de containers
> blijven in de achtergrond draaien zolang Docker Desktop draait. Wil je het log
> bekijken? Dan: `docker compose logs -f` (stoppen met `Ctrl+C`).

---

### Stap A5 — Handige commando's en problemen

**Commando's die je vaak nodig hebt** (voer uit in de map waar het bijbehorende
`docker-compose.yaml` staat: `website\authentik` of `website\webapp`):

| Wat je wilt | Commando |
| --- | --- |
| Zien welke containers draaien | `docker compose ps` |
| De logboeken lezen | `docker compose logs -f` (stoppen met `Ctrl+C`) |
| Alles stoppen (data blijft bewaard) | `docker compose down` |
| Alles stoppen én alle data verwijderen | `docker compose down -v` |
| Opnieuw starten na wijzigingen | `docker compose up -d --build` |

> ⚠️ `down -v` verwijdert ook de **gehele database** en (bij Authentik) alle
> aangemaakte gebruikers. Gebruik dit alleen als je echt helemaal opnieuw wil beginnen.

**Problemen?**

| Symptoom | Oplossing |
| --- | --- |
| `docker` geeft een fout / "not recognized" | Docker Desktop draait niet. Start Docker Desktop en wacht tot het icoon groen is. |
| Website toont een fout bij het inloggen, of je eindigt op een Authentik-foutpagina | Controleer of `AUTHENTIK_CLIENT_SECRET` in `.env` exact klopt met het geheim uit stap A3. Daarna: `docker compose down` en opnieuw `docker compose up -d --build`. |
| `localhost:8000` is niet bereikbaar | `docker compose ps`: is de webapp-container `running`? Kijk met `docker compose logs web` wat er fout is. |
| Databasefouten (HTTP 500 bij `http://localhost:8000/voorraad`) | De eerste start van MySQL is traag. Wacht een minuut, probeer opnieuw. Als het blijft fouten: `docker compose logs db`. |
| Authentik reageert niet op `localhost:9000` | Wacht 30 seconden langer, dan `docker compose ps` en `docker compose logs authentik`. |

---

## Deel B — De website op de school-VM zetten

We doen op de VM **exact hetzelfde** als lokaal: Authentik in de ene map, webapp +
database in de andere. Het enige verschil is dat de computer Linux is in plaats van
Windows, en dat anderen de website bereiken via het IP van de VM:
`http://10.20.233.15`.

### Stap B1 — Wat heb je nodig op de VM?

De VM is een Linux-computer (Ubuntu 22.04). Je hebt daar nodig:

1. **Toegang tot de VM** — inloggen via SSH met een account dat rechten heeft
   (of `sudo`).
2. **Git** — om het project te downloaden.
3. **Docker** — de containers starten.

> 💡 **Een VM is net een computer binnen een computer.** Je "installeert"
> software erop precies zoals op een gewone computer, alleen met
> Linux-commando's in plaats van Windows-installatieprogramma's.

---

### Stap B2 — Docker en Git installeren op de VM

1. Log in op de VM (via SSH of een lokale terminal):
   ```bash
   ssh <gebruikersnaam>@10.20.233.15
   ```

2. Installeer Git (als die er nog niet staat — check eerst met `git --version`):
   ```bash
   sudo apt update
   sudo apt install -y git
   ```

3. Installeer Docker met het officiële installatiescript:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   ```
   Dit downloadt Docker en installeert het. Na een paar minuten is het klaar.

4. Laat je gebruiker Docker gebruiken zonder telkens `sudo`:
   ```bash
   sudo usermod -aG docker $USER
   ```
   > ⚠️ **Na deze regel moet je het terminalvenster sluiten en opnieuw
   > inloggen** (de group-wijziging wordt pas geldig in een nieuwe sessie).
   > Sluit je SSH-verbinding, en log opnieuw in via `ssh`.

5. Controleer:
   ```bash
   docker --version
   ```
   Je ziet nu een versienummer. De container-engine draait al automatisch
   (bij Linux start de Docker-service zichzelf; je hoeft geen "Docker Desktop"
   te starten zoals op Windows).

---

### Stap B3 — Het project op de VM zetten

1. Kies een map waar je het project wil, bijvoorbeeld op je eigen bureaublad:
   ```bash
   cd ~
   ```

2. Kloon het project (zelfde commando als lokaal):
   ```bash
   git clone git@github.com:VIVES-project-xp/MaterialenBuddy.git
   cd MaterialenBuddy
   ```

   > 💡 **Tip voor later:** als je code wijzigt en die wijziging ook op de VM
   > wilt, typ je in de projectmap op de VM:
   > ```bash
   > git pull
   > docker compose up -d --build
   > ```
   > Zo haal je de nieuwste code en herbouw je de containers.

---

### Stap B4 — Authentik op de VM starten

Dit is letterlijk hetzelfde als stap A2, maar met Linux-padnamen:

```bash
cd website/authentik
docker compose up -d
```

Wacht een halve minuut, en open **van een computer die verbonden is met het
schoollnetwerk** in de browser:

```text
http://10.20.233.15:9000/
```

Je ziet de **eerste-start-wizard** (zelfde als lokaal). Maak de eerste
beheerder aan (bijv. `akadmin` met een wachtwoord dat je onthoudt).

> 💡 **Computers die buiten het schoollnetwerk zitten** bereiken de VM
> misschien niet. Test vanaf een computer op school, of via een netwerk dat de
> VM kan bereiken.

**Controle:**

```bash
docker compose ps
```

Je moet `authentik` en `postgres` zien draaien.

---

### Stap B5 — De toepassing in het VM-beheerpaneel aanmaken

Exact dezelfde stappen als **stap A3**, maar dan op
`http://10.20.233.15:9000/if/admin/`:

1. **Providers** → **Add** → **OpenID Provider**, naam `materialenbuddy`, **Save**.
2. **Applications** → **Add**:
   - Name: `materialenbuddy`
   - Provider: `materialenbuddy`
   - Client ID: `materialenbuddy`
   - Redirect URIs:
     ```text
     http://10.20.233.15:8000/auth/callback
     http://localhost:8000/auth/callback
     ```
3. Open de applicatie en **kopieer het Client secret**. Bewaar het.

---

### Stap B6 — De webapp + database op de VM starten

1. Ga naar de webapp-map:
   ```bash
   cd ~/MaterialenBuddy/website/webapp
   ```

2. Maak `.env` aan met de juiste waarden **voor de VM**. Let op: twee regels
   verschillen van het lokaal voorbeeld!

   ```bash
   cat > .env << 'EOF'
   AUTHENTIK_ISSUER=http://host.docker.internal:9000
   AUTHENTIK_CLIENT_ID=materialenbuddy
   AUTHENTIK_CLIENT_SECRET=<het client secret uit stap B5>
   AUTHENTIK_REDIRECT_URI=http://10.20.233.15:8000/auth/callback
   WEBAPP_PUBLIC_URL=http://10.20.233.15:8000
   SESSION_SECRET=<lange willekeurige string>
   SESSION_MAX_AGE_SECONDS=28800
   EOF
   ```

   Waar kom je die lange willekeurige string vandaan? Op Linux:
   ```bash
   openssl rand -hex 16
   ```
   Plak de output in de `SESSION_SECRET=`-regel van het bestand.

   **Waarom `host.docker.internal:9000`?** De webapp draait in een container.
   Vanuit die container is `localhost` *de container zelf*, niet de VM. De
   speciale naam `host.docker.internal` is de VM gezien vanaf de container.
   `docker-compose.yaml` zet die al als standaard, maar expliciet is beter.
   De **redirect URI** blijft wel de echte URL (`10.20.233.15:8000`), want die
   wordt door de *browser* gebruikt.

3. Start alles:
   ```bash
   docker compose up --build
   ```

4. Open van een computer op het schoollnetwerk:
   ```text
   http://10.20.233.15:8000/
   ```
   Klik **Inloggen** → je belandt op `http://10.20.233.15:9000` → log in met
   `akadmin` → klaar, de website draait op de VM! 🎉

---

### Stap B7 — Controle & praktisch gebruik op de VM

**De website draait alleen zolang Docker draait.** Na een herstart van de VM
moet je de containers opnieuw starten. Gebruik hier altijd `-d` (achtergrond):

```bash
cd ~/MaterialenBuddy/website/authentik
docker compose up -d

cd ~/MaterialenBuddy/website/webapp
docker compose up -d
```

**Nieuwe code deployen** (vanuit de projectmap op de VM):

```bash
git pull
cd website/webapp
docker compose up -d --build
```

**Nieuwe gebruikers toevoegen:**

Zie de handleiding [Authentik: een persoon toevoegen](../../research/authentik-gebruiker-toevoegen.md).
Die handleiding gaat ervan uit dat je de VM op `http://10.20.233.15:9000`
bereikt, en beschrijft per rol (gewone gebruiker / staff / authentik-admin)
exact welke knoppen je in het beheerpaneel moet gebruiken.

**Handige commando's op de VM** (zelfde als lokaal, maar Linux-syntax):

| Wat je wilt | Commando |
| --- | --- |
| Zien welke containers draaien | `docker compose ps` |
| De logboeken lezen (live) | `docker compose logs -f` (stoppen met `Ctrl+C`) |
| Alles stoppen (data blijft) | `docker compose down` |
| Opnieuw starten | `docker compose up -d` |
| Webapp herbouwen na code-wijziging | `docker compose up -d --build` |
| Alles stoppen + data verwijderen | `docker compose down -v` |

---

## Deel C — Het hele plaatje in één oogopslag

```text
+------------------------------------------------------+
|  Browser (op een computer op het schoollnetwerk)     |
|  - website:  http://10.20.233.15:8000                |
|  - inloggen: http://10.20.233.15:9000                |
+------------------------------------------------------+
              |  (HTTP door de poorten 8000 en 9000 van de VM)
+------------------------------------------------------+
|  School-VM (Linux) — Docker draait hier              |
|                                                      |
|  Containers (website/authentik/docker-compose.yaml): |
|   - authentik  → poort 9000  (inlogsysteem)          |
|   - postgres   → intern     (data van authentik)     |
|                                                      |
|  Containers (website/webapp/docker-compose.yaml):    |
|   - web        → poort 8000  (de website zelf)       |
|   - db         → intern     (MySQL met de voorraad)  |
+------------------------------------------------------+
```

**Een gebruiker die de website wil inloggen** heeft alleen nodig:

1. Een browser met toegang tot het IP van de VM.
2. Een account dat iemand (een authentik-admin) heeft aangemaakt via
   [de handleiding](../../research/authentik-gebruiker-toevoegen.md).
3. Het adres `http://10.20.233.15:8000` in de browser.

---


