# MaterialenBuddy Web App

## Sign-in and roles

The web app uses Authentik. Follow the [Authentik setup guide](../documentatie/authentik-installation.md) first to install Authentik, configure accounts and groups, and set the required `.env` values.

Create a separate administrator account. Once you configure the enrollment flow in Authentik as described in the guide, new visitors can register on the Authentik sign-in screen and automatically receive the user role.

Users can view stock and request deliveries. Administrators can also restock items and register, edit, or delete materials. The API checks below require an authenticated session. Write operations also require a CSRF token.

## Purpose

The web app supports medication deliveries from room B303, the central stock location, to destinations such as B301 or B302. Users select a destination, add medications, and request a delivery.

## How the web app works

1. The browser opens the web app at `http://127.0.0.1:8000`.
2. The page requests the current stock via `GET /voorraad`.
3. The page displays the quantity in stock for each medication.
4. The user selects a destination and adds one or more medications.
5. When the user selects `Levering aanvragen` (Request delivery), the browser sends `POST /leveringen` to the FastAPI server.
6. The server checks that the medications exist and that enough stock is available.
7. If stock is sufficient, the server saves the delivery in MySQL.
8. The server reduces stock and records the change in `voorraad_mutaties`.
9. The page retrieves stock again and displays the updated quantities.
10. If stock is insufficient or a server error occurs, the page displays an error message.

## Restocking manually

An administrator selects a medication in `Voorraad aanvullen` (Restock) and enters a quantity. The browser sends the following request.

```text
POST /voorraad/{medicijn_id}
```

The server increases stock and records the positive adjustment in `voorraad_mutaties` with the reason `Handmatig aangevuld` (Manually restocked).

## Components

### Frontend (`index.html`)

The frontend uses HTML, CSS, and JavaScript in a single file. The page includes:

- A destination selector
- Medication and quantity inputs
- A list of medications in the delivery
- Current stock levels
- Manual restocking controls
- Robot status
- Stock notifications

The JavaScript uses `fetch()` to communicate with the FastAPI endpoints. The server handles communication with MySQL.

### Backend (`server.py`)

The backend uses:

- Python
- FastAPI for HTTP endpoints
- Uvicorn as the local web server
- SQLAlchemy for database connections and transactions
- PyMySQL as the MySQL driver
- `python-dotenv` to read configuration from `.env`

The backend checks stock within a database transaction. If a medication is missing or there is insufficient stock, it rolls back the entire delivery transaction.

### Database

The MySQL database is named `materialenbuddy` and uses these tables.

| Table | Purpose |
| --- | --- |
| `medicijnen` | Medication names and minimum stock levels |
| `voorraad` | Current stock for each medication |
| `leveringen` | Delivery requests and their statuses |
| `levering_medicijnen` | Medications and quantities for each delivery |
| `voorraad_mutaties` | Stock adjustment history |

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Open the web page |
| `GET` | `/medicijnen` | Retrieve medications and their stock levels |
| `GET` | `/voorraad` | Retrieve current stock |
| `POST` | `/voorraad/{medicijn_id}` | Restock a medication manually |
| `POST` | `/leveringen` | Create a delivery and reduce stock |
| `GET` | `/leveringen/{id}` | Retrieve a delivery and its status |

## Configuration

Create an `.env` file in the same directory as `server.py`.

```env
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/materialenbuddy
```

Keep the file and its password local and out of Git.

## Installation

Open PowerShell in `research/website/prototype/webapp` and run the following commands.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Running the web app

Run the following commands from the repository root.

```powershell
cd "research\website\prototype\webapp"
.\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 8000
```

Open this address in your browser.

```text
http://127.0.0.1:8000/
```

Keep the terminal open while the web app is running. Press `Ctrl+C` to stop the server.

## Running with Docker

Docker starts both MySQL and the FastAPI web app. Run the following commands from the repository root.

```powershell
cd "research\website\prototype\webapp"
docker compose up --build
```

Open http://127.0.0.1:8000/. On first startup, MySQL creates the database using the prototype's [schema](../database/materialenbuddy_test_database.sql) and [test data](../database/02-seed.sql).

Stop the containers with the following command.

```powershell
docker compose down
```

To delete the MySQL data and start with a fresh database on the next run, use this command.

```powershell
docker compose down -v
```

The default Docker passwords are for local testing only. To change them, set `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD` in an `.env` file next to `docker-compose.yaml`.

## Troubleshooting

Check whether the backend can retrieve medications at:

```text
http://127.0.0.1:8000/medicijnen
```

Check the current stock at:

```text
http://127.0.0.1:8000/voorraad
```

If either endpoint returns HTTP 500, check the MySQL server, the `materialenbuddy` database, and `DATABASE_URL` in `.env`.

## Current limitation

The web app stores deliveries and stock in MySQL. The robot status shown on the page is simulated. The next integration step is to send delivery requests to the Create 3 navigation system and return the actual robot status to the web app.
