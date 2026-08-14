# Service Provider Directory

![Directory interface screenshot](Directomy.png)

This Laravel case study explores a focused service-provider directory: visitors
can browse providers, filter by category, and open an individual provider
record. The application pairs Laravel and Inertia with a Vue 3/Tailwind
interface, while MySQL runs in Docker for local development.

## The problem and approach

The directory needs category discovery without sending the entire category list
to the browser. The Vue index page loads `vue-multiselect` asynchronously and
debounces its category lookups. Its `/api/categories` endpoint searches by name,
orders results, and limits each response to 20 entries. Applying a selection
uses an Inertia visit; the Laravel controller filters by `category_id`, keeps
the query string, and returns paginated provider records.

Provider records load their category relationship eagerly, and the index shows
10 records per page. The Vite configuration creates separate vendor, multiselect,
and debounce chunks and enables gzip output. These are implementation choices,
not benchmark results; this repository does not publish performance measurements.

## Current scope

- Laravel 10 application with Inertia, Vue 3, and Tailwind CSS.
- MySQL 8.0 supplied by Docker Compose; the Laravel application runs locally.
- Category and service-provider records, including a category foreign key with
  database-level referential integrity.
- Laravel Breeze authentication scaffolding is present alongside the public
  directory routes.

## Run locally

Prerequisites: PHP/Composer, Node.js/npm, Docker Compose, and a local `.env`
based on `.env.example`.

```bash
cp .env.example .env
docker compose up -d
composer install
npm install
php artisan migrate --seed
npm run build
php artisan serve
```

For the repository's production-oriented local script, use
`./start-prod.sh`. It installs dependencies, rebuilds Laravel caches, refreshes
and seeds the database, builds assets, and starts Laravel on `127.0.0.1:8000`.
Because it runs `migrate:refresh --seed --force`, do not use it against data you
need to keep.

## Screenshot

`Directomy.png` is the only committed interface screenshot. Replace it only
with an actual captured project asset; this README intentionally does not imply
additional screenshots or live deployment evidence.

## Possible next steps

- Add automated coverage and continuous integration.
- Evaluate a search service or cache only when the dataset and query profile
  warrant it.
- Add image optimization or a CDN after measuring the asset-delivery need.
