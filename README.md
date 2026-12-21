# Navbat

Navbat helps people find businesses by name, category, and district.

## Local setup

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env.local` and set `DATABASE_URL` to your PostgreSQL connection string.
3. Apply the database migration:

   ```powershell
   psql "postgresql://postgres:password@localhost:5432/navbat" -f db/migrations/001_create_businesses.sql
   ```

   The database user must be allowed to enable the PostgreSQL `pg_trgm` extension.
4. Add business records to the `businesses` table.
5. Start the app with `npm run dev`.

## Business search API

`GET /api/businesses?q=&category=&district=&sort=rating&page=1&limit=10`

- `q` searches business names, descriptions, and addresses with `ILIKE`.
- `category` and `district` are case-insensitive exact-match filters.
- `sort` accepts `rating`, `name`, or `newest`.
- `page` starts at 1; `limit` defaults to 10 and is capped at 50.
- The response shape is `{ "data": [], "total": 0, "page": 1 }`.

The migration adds trigram indexes for text search and indexes for category,
district, rating, and creation date.
