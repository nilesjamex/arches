# Listed Buildings Search

A small web app for searching England's **listed buildings**: historic buildings that are legally protected and graded I, II* or II on the [National Heritage List for England](https://historicengland.org.uk/listing/the-list/) (NHLE).

It has three parts:

1. **A data-cleaning script** that takes a raw NHLE export, samples it, fixes or rejects bad rows, and writes a CSV that [Arches](https://www.archesproject.org/) can import.
2. **An Arches 8 project (`historic/`)**, which stores the buildings as a "Listed Building" resource model and adds a small read-only JSON API on top.
3. **A Vue 3 frontend (`search-ui/`)** with search by name, a grade filter, paging, a page for each building (with a map when a Mapbox token is set), and light and dark themes.

---

## Contents

- [How it works](#how-it-works)
- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Local development](#local-development)
- [Preparing and importing the data](#preparing-and-importing-the-data)
- [Running the tests](#running-the-tests)
- [The API](#the-api)
- [Production deployment (Docker)](#production-deployment-docker)
- [Configuration reference](#configuration-reference)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## How it works

```
                 ┌──────────────────────────── production (docker-compose.yml) ───────────────────────────┐
 Browser ──HTTPS──► Caddy ── /api/* ──► Django + Arches (gunicorn) ──► PostgreSQL/PostGIS
                 │   │                        │                    └─► Elasticsearch (used by Arches)
                 │   └── everything else ──► built Vue app (static files)   └─► memcached (cache)
                 └────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Data model:** each building is an Arches resource instance of the *Listed Building* graph (`historic/historic/pkg/graphs/ListedBuilding.json`) with these nodes: **Name**, **Grade** (I / II* / II), **Location** (a GeoJSON point) and **Period**. The NHLE list-entry number is kept as the resource's legacy ID, which the API uses to link back to the official listing.
- **API:** `historic/historic/views/buildings.py` reads Arches tiles straight from PostgreSQL and returns plain JSON. It doesn't apply Arches' permission checks, because the NHLE is public data and the endpoints are read-only.
- **Frontend:** `search-ui/` calls `/api/...`. During development Vite forwards `/api` to Django on port 8000. In production Caddy does the same, so the browser only ever sees one origin and no CORS setup is needed.
- **Arches admin UI:** it runs in local development. In production it's deliberately **not exposed**, because Caddy only forwards `/api/*` to Django.

## Repository layout

```
.
├── README.md                  ← this file
├── .env.example               ← template for the root .env (secrets, never committed)
├── docker-compose.yml         ← production stack
├── Caddyfile                  ← web server / HTTPS / reverse-proxy config
├── .github/                   ← CI: backend tests, frontend build, coverage checks
├── historic/                  ← Arches 8 project (Django)
│   ├── Dockerfile
│   ├── pyproject.toml         ← Python dependencies (arches 8.1.x)
│   ├── manage.py
│   ├── tests/                 ← API, data-cleaning and settings tests
│   └── historic/
│       ├── settings.py        ← reads secrets and hosts from environment / .env
│       ├── settings_local.example.py  ← machine-specific settings (GDAL paths, local DB/ES)
│       ├── urls.py            ← /api/buildings/ routes + Arches core URLs
│       ├── views/buildings.py ← the JSON API
│       ├── data/clean_data.py ← NHLE CSV → Arches-ready CSV
│       └── pkg/graphs/ListedBuilding.json  ← the resource model
└── search-ui/                 ← Vue 3 + Vite + TypeScript frontend
    ├── Dockerfile             ← builds the app and serves it with Caddy
    ├── README.md              ← frontend-specific notes (structure, styling, Mapbox)
    └── src/
```

## Requirements

| For | You need |
| --- | --- |
| Backend | Python **3.11–3.13**, **PostgreSQL** with **PostGIS** (18 is used in development and production), **Elasticsearch 8** (8.17 in production), **GDAL/GEOS/PROJ** (on Windows, via [OSGeo4W](https://trac.osgeo.org/osgeo4w/)) |
| Frontend | **Node.js 20.19+ or 22+** (the Docker build uses Node 24) and npm |
| Data script | `pandas` and `pyproj` (in the backend's `dev` dependency group) |
| Production | A Linux server with **Docker** and the **Docker Compose** plugin, and a domain whose DNS points at it |

Arches has a full installation guide with platform-specific help for PostgreSQL, Elasticsearch and GDAL: <https://arches.readthedocs.io/>.

## Local development

The commands below are for Windows PowerShell, the main development platform for this project. On macOS or Linux, use `source ENV313/bin/activate` and `cp` instead.

### 1. Clone and create your `.env`

```powershell
git clone <this-repo-url> arches
cd arches
Copy-Item .env.example .env
```

Edit `.env` and set real values for `Postgres_Password`, `Elastic_Password` and `Django_Secret_Key`. To generate a secret key:

```powershell
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"
```

`settings.py` loads this file automatically with `python-dotenv`. **Never commit `.env`**; it's already git-ignored.

### 2. Python environment and backend dependencies

```powershell
python -m venv ENV313
.\ENV313\Scripts\Activate.ps1
cd historic
python -m pip install --upgrade pip      # pip 25.1+ is needed for --group
pip install -e .
pip install --group dev                  # pandas, pyproj, black, coverage, ...
```

### 3. Machine-specific settings

```powershell
Copy-Item historic\settings_local.example.py historic\settings_local.py
```

Open `historic/settings_local.py` and adjust it for your machine: the OSGeo4W GDAL DLL name, and your local PostgreSQL and Elasticsearch connection details (for example `http` or `https` for Elasticsearch). This file is git-ignored. On Linux or macOS you can usually delete the GDAL section.

### 4. Create the database and search indexes

With PostgreSQL and Elasticsearch running:

```powershell
python manage.py setup_db                                    # creates the DB, runs migrations, builds ES indexes
python manage.py packages -o import_graphs -s historic\pkg\graphs
python manage.py createsuperuser                             # optional: to log into the Arches admin UI
```

Then load some buildings; see [Preparing and importing the data](#preparing-and-importing-the-data).

### 5. Run the API

```powershell
python manage.py runserver        # http://localhost:8000/api/buildings/
```

*Optional:* the Arches admin UI at <http://localhost:8000/> needs its own frontend assets. Build them once with `npm install` and then `npm run build_development`, both inside `historic/`. The JSON API works without this step.

### 6. Run the frontend

In a second terminal:

```powershell
cd search-ui
npm install
npm run dev                       # http://localhost:5173 (/api is proxied to :8000)
```

**Map (optional):** copy `search-ui/.env.example` to `search-ui/.env.local` and set `VITE_MAPBOX_TOKEN` to a *public* Mapbox token (it starts with `pk.`). Then restart `npm run dev`. Without a token, the building page shows a placeholder map, and the coordinates are still listed as text.

## Preparing and importing the data

The raw and cleaned data aren't committed, so you need to download and generate them.

1. **Download the source.** Get the listed buildings CSV from Historic England's open data downloads (<https://opendata-historicengland.hub.arcgis.com/>). It's published under the Open Government Licence. Save it as:

   ```
   historic/historic/data/raw/Heritage_List.csv
   ```

   The script expects these columns: `List Entry Number`, `List Entry Name`, `Grade`, `Date first listed`, `Easting`, `Northing`.

2. **Clean it.** With the virtual environment active:

   ```powershell
   python historic/historic/data/clean_data.py
   ```

   The script takes a reproducible sample of 500 rows (seed 42). It normalises grades and title-cases names, converts British National Grid coordinates (EPSG:27700) to longitude/latitude (WGS84), and rejects rows that are outside England or missing required fields. It writes these files to `historic/historic/data/clean_data/`:

   | File | Contents |
   | --- | --- |
   | `listed_buildings_clean.csv` | Rows ready for Arches (`ResourceID, Name, Grade, Location, Period`) |
   | `listed_buildings_rejects.csv` | Rejected rows, each with a `reject_reason` |
   | `listed_buildings_test_5.csv` | 5 rows for a quick trial import |
   | `SEEDED_*.csv` | A copy of the sample with deliberate errors, to show the cleaning rules working |
   | `cleaning_summary.txt` | Counts and a breakdown of the rejects |

3. **Import into Arches.** This step uses the resource-model mapping file:

   ```powershell
   cd historic
   python manage.py packages -o import_business_data `
       -s historic\data\clean_data\listed_buildings_clean.csv `
       -c historic\pkg\graphs\Listed_Building.mapping `
       -ow overwrite
   ```

   > **Note:** `historic/historic/pkg/graphs/Listed_Building.mapping` (and `Listed_Building_concepts.json`) are currently git-ignored, so a fresh clone won't include them. Ask the maintainer for them, or create a mapping from the Arches admin UI (*Graph Designer → Listed Building → Export mapping file*). The CSV column names must match its `file_field_name` values.

## Running the tests

```powershell
# Backend: API, data-cleaning and settings tests (from historic/, venv active)
python manage.py test tests --settings="tests.test_settings"

# Frontend: Vitest + axe accessibility checks (from search-ui/)
npm run test:unit -- --run
npm run type-check
npm run lint
```

CI (`.github/workflows/main.yml`) runs on every push to `main` and on every pull request. It runs the backend tests on Python 3.11, 3.12 and 3.13, checks for missing migrations, builds the Arches frontend, and compares test coverage against the target branch.

## The API

The API is read-only and public, and every response is JSON.

### `GET /api/buildings/`

| Query parameter | Meaning |
| --- | --- |
| `q` | Case-insensitive search on the building name (optional) |
| `grade` | `I`, `II*` or `II` (optional; anything else returns `400`) |
| `page` | Page number from 1 upwards (default `1`; 20 results per page) |

```json
{
  "count": 412,
  "page": 1,
  "page_size": 20,
  "total_pages": 21,
  "results": [
    {
      "id": "6f1c…",
      "list_entry": "1234567",
      "name": "Church of St Mary",
      "grade": "I",
      "location": { "lon": -1.2345, "lat": 52.1234 }
    }
  ]
}
```

Results are sorted by name, then by ID, so the order is the same on every request and pages never repeat or skip a building. A page number past the end returns an empty `results` list.

### `GET /api/buildings/<uuid>/`

Returns the same fields as a list item, plus `period` and `nhle_url` (the link to the official listing on Historic England's site). Returns `404` if the ID doesn't match a building.

## Production deployment (Docker)

`docker-compose.yml` runs the whole stack on one server:

| Service | Image | Role |
| --- | --- | --- |
| `web` | built from `search-ui/` (Caddy 2.10) | Serves the Vue app, gets and renews HTTPS certificates automatically, and forwards `/api/*` to Django |
| `django` | built from `historic/` (Python 3.12) | Arches + the JSON API under gunicorn, with `DEBUG` off |
| `db` | `postgis/postgis:18-3.6` | Database |
| `elasticsearch` | `elasticsearch:8.17.4` | Arches search index, with security on |
| `memcached` | `memcached:1.6-alpine` | Django cache; Arches needs this when `DEBUG` is off |

Only Caddy publishes ports (80 and 443). The other services are only reachable on the private Docker network.

### Steps

1. Point your domain's DNS **A record** at the server, and open ports 80 and 443.
2. On the server, clone the repo and create `.env` from `.env.example`. Use **new, strong** passwords and a new secret key; don't reuse your development values. Set `Site_Domain` (for example `buildings.example.org`) and, optionally, `Mapbox_Token`.
3. Build and start:

   ```bash
   docker compose up -d --build
   docker compose logs -f django    # wait until gunicorn is listening
   ```

4. Set up the database. Either initialise it from scratch:

   ```bash
   docker compose exec django python manage.py setup_db
   docker compose exec django python manage.py packages -o import_graphs -s historic/pkg/graphs
   ```

   …or copy your local database over:

   ```bash
   # on your machine
   pg_dump -Fc -U postgres historic > historic.dump
   # on the server, after copying historic.dump there
   docker compose exec -T db pg_restore -U postgres -d historic --clean --if-exists < historic.dump
   docker compose exec django python manage.py es reindex_database
   ```

   `*.dump` files are git-ignored because they contain the whole database. Delete them once you've restored.

5. Open `https://<Site_Domain>/`.

To try the whole stack on your own machine, set `Site_Domain=localhost`. Caddy then uses a self-signed certificate, so your browser shows a certificate warning.

**Updating:** run `git pull`, then `docker compose up -d --build`. Data is kept in the named volumes `pgdata`, `esdata` and `uploaded_files`, and Caddy's certificates in `caddy_data`.

## Configuration reference

### Root `.env` (used by Django locally and by `docker-compose.yml`)

| Variable | Required | Purpose |
| --- | --- | --- |
| `Postgres_Password` | yes | Password for the `postgres` database user |
| `Elastic_Password` | yes | Password for the Elasticsearch `elastic` user |
| `Django_Secret_Key` | yes | Django's secret key |
| `Site_Domain` | production | Public domain, without `https://` |
| `Mapbox_Token` | no | Public Mapbox token, built into the frontend bundle |

### Set by `docker-compose.yml` (you normally don't touch these)

`Django_Debug`, `Django_Allowed_Hosts`, `Django_CSRF_Trusted_Origins`, `Site_URL`, `Postgres_Host`, `Postgres_DB`, `Postgres_Port`, `Elastic_Host`, `Elastic_Port`, `Elastic_Scheme` and `Memcached_Location` are all read in `historic/historic/settings.py`. When one isn't set, the code falls back to a local-development default (localhost, `DEBUG` on).

### `search-ui/.env.local`

| Variable | Purpose |
| --- | --- |
| `VITE_MAPBOX_TOKEN` | Public Mapbox token for the building-page map in development |

## Security notes

- Secrets live only in `.env` files, which are git-ignored. `settings_local.py`, the raw and cleaned data, logs, database dumps and `node_modules` are git-ignored too. `.dockerignore` files keep `.env` and `settings_local.py` out of the Docker images.
- `settings.py` contains a few **local-development fallback passwords** (`postgis`, and the stock Arches Elasticsearch password). They only apply when the matching environment variable isn't set. Production can't start without real values: `docker-compose.yml` refuses to run if `Postgres_Password`, `Elastic_Password`, `Django_Secret_Key` or `Site_Domain` is missing. Don't use these defaults on any machine that others can reach.
- A Mapbox `pk.` token is public by design, since it ships in the browser bundle. Restrict it to your domain in the Mapbox dashboard.
- In production: `DEBUG` is off, cookies are secure-only, HSTS is on, and the Arches admin UI is not exposed.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `OGR failure` or "Could not find the GDAL library" | Check the DLL names and paths in `settings_local.py` against `C:\OSGeo4W\bin`. Make sure `PROJ_LIB` and `GDAL_DATA` point at OSGeo4W's copies, not PostgreSQL's. |
| Elasticsearch connection errors locally | Check whether your Elasticsearch serves `http` or `https`, and set `ELASTICSEARCH_HOSTS` in `settings_local.py` to match. Reset the password with `bin\elasticsearch-reset-password.bat -u elastic -i`. |
| Frontend shows a network error | Make sure `python manage.py runserver` is running on port 8000. Vite proxies `/api` there. |
| No map on a building page | Set `VITE_MAPBOX_TOKEN` (development) or `Mapbox_Token` (production; it's built in at build time, so rebuild the image). |
| Imported rows are missing | Check `listed_buildings_rejects.csv` and `cleaning_summary.txt`, and make sure the CSV headers match the mapping file. |
| Production Elasticsearch keeps restarting | It needs about 1 GB of heap. On Linux hosts you may also need `sysctl -w vm.max_map_count=262144`. |

## License

The Arches project in `historic/` is licensed under the **GNU AGPL v3.0 or later** (see [`historic/LICENSE`](historic/LICENSE)), the same as Arches itself. Listed building data © Historic England, used under the Open Government Licence.
