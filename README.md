# travel-planner

A road-trip exploration prototype that combines city, route, and attraction data with a PostgreSQL-backed API and browser pages.

## Overview

The application lets users explore cities, rank destinations by attractions, and search for intermediate stops between a starting and ending city. Its route metrics use geographic city coordinates; they are not turn-by-turn road-navigation distances.

The active Express server serves the static pages in `client/src/pages/`. The repository also contains a Create React App scaffold, but its imported page/component files are missing, so that scaffold is not the working application entry point.

## Features

- Query cities, attractions, attraction categories, and city rankings.
- Search route options with a chosen number of intermediate cities.
- Explore city recommendations and route/attraction statistics.
- Store browser-side selection/preferences for the page flows.
- Prepare source data using the included city, route, and Yelp-related scripts/notes.

## Architecture

1. Express serves the static home and routes pages.
2. Browser JavaScript calls the API, currently hardcoded to `http://localhost:8080`.
3. API handlers query PostgreSQL through `pg.Pool`.
4. SQL queries combine city, route, category, and attraction data.

`server/server.js` exports the Express app for hosting, but does not call `listen()`. Consequently, its declared `npm start` command alone does not open a local HTTP port.

## Tech stack

| Layer | Implementation |
| --- | --- |
| Active frontend | HTML, CSS, browser JavaScript |
| API | Node.js, Express, CORS |
| Database | PostgreSQL, node-postgres (`pg`) |
| Data preparation | Python scripts and SQL notes |
| Retained scaffold | React 18 / Create React App |

## Project structure

- `server/server.js` — Express application and route registration.
- `server/routes.js` — database-backed handlers.
- `client/src/pages/index.html` — main browser page.
- `client/src/pages/routes.html` — route exploration page.
- `dataCleaning/` — preparation scripts and schema/query notes.
- `yelp/` — attraction-data filtering work.
- `vercel.json` — serverless Express deployment configuration.

## Run locally

Prerequisites: Node.js/npm and a reachable PostgreSQL instance with the required data.

```bash
git clone https://github.com/anishkganesh/travel-planner.git
cd travel-planner/server
npm ci
```

Create `server/config.json` locally, next to `server.js`:

```json
{
  "rds_host": "your-postgres-host",
  "rds_user": "your-postgres-user",
  "rds_password": "your-postgres-password",
  "rds_port": 5432,
  "rds_db": "your-database"
}
```

Start the exported app from the `server` directory:

```bash
node -e "require('./server').listen(8080)"
```

Open `http://localhost:8080` and `http://localhost:8080/routes.html`. This explicit listener matches the browser's hardcoded API origin without modifying application code.

## Configuration and data

The API queries tables including `CityInfo`, `Routes`, `Attractions`, and `AttractionsBackup`. Match columns and relationships to `server/routes.js` before loading data.

`dataCleaning/cityInfoAndRoutes.txt` contains schema/query notes, not a complete reproducible migration. It includes inconsistent `Cities`/`CityInfo` references and staged data assumptions. A fresh PostgreSQL database will not work until the schema and datasets are provisioned.

Database credentials belong in your local configuration and should not be published. The committed connection code disables certificate verification for TLS; review that setting for a deployed environment.

## Usage

Explore cities and attractions on the home page, then use the routes page to choose start/end cities and intermediate stops. Inspect ranking results as dataset-backed suggestions.

API routes include `/cities`, `/cities/distance`, `/attractions`, `/routes`, `/subcategories`, `/topCityCategories`, `/cityrecs`, `/routesbyattractions`, `/cityrankbyattractions`, `/backupAttractions`, `/randomAttraction`, `/cityNumRoutesAndAvgDist`, `/subattractions`, and `/cityrankbyattractionsbackup`.

## Validation

The server declares `npm test` using Jest with coverage, but a dedicated application test suite is not included in the source snapshot. Verify the city endpoint, a route query, attraction filters, and browser navigation using a populated database. This documentation review did not connect to a database or run the application.

## Deployment

`vercel.json` uses `@vercel/node` with `server/server.js`. Provision the database connection configuration for the deployment. Before offering a hosted demo, the browser's localhost API URLs need to be changed to the deployed origin; the present pages otherwise call the visitor's own computer.

## Limitations

- A complete database bootstrap and portable dataset are absent.
- Several handlers interpolate request values into SQL rather than using parameterized queries. Review these before public exposure.
- Geographic distance is an approximation, not a driving route.
- The React scaffold has missing imports and is not a verified runnable frontend.

## Attribution and license

Source datasets retain their respective terms. No standalone project license file is included; this README does not grant a new license.
