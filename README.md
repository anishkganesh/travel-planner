# Travel Planner

A road-trip planner that picks the cities to stop in between two places, based on the attractions along the way.

![The route search form](docs/screenshot.png)

## What it does

- Enter a start city, an end city and how many stops you want (one to three), and get route options.
- See the attractions in each city on a route, grouped by category.
- Rank cities by how many different attractions they have.
- Get city recommendations and route statistics.

## How it works

We built this as a group course project at Penn. An Express server exposes the queries as an API and serves two plain HTML pages that call it. The data (cities, routes between them and attractions) lives in PostgreSQL, and most of the work is in the SQL that joins them. Distances come from city coordinates, so they are straight-line estimates and not driving distances.

## Stack

Node.js, Express, PostgreSQL, HTML, CSS and JavaScript, with Python scripts for cleaning the source data.

## Run it locally

```bash
git clone https://github.com/anishkganesh/travel-planner.git
cd travel-planner/server
npm install
cp config.example.json config.json   # then add your database details
node -e "require('./server').listen(8080)"
```

Open http://localhost:8080. You need a PostgreSQL database with the city, route and attraction tables loaded.

## Notes

- The dataset isn't included. `dataCleaning/` has the scripts and notes we used to prepare it.
- The original hosted database has been shut down, so there is no live demo.
