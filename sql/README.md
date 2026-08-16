# SQL Scripts

Sample SQL for the Cheko assignment. These scripts bootstrap the `menu` table with dummy data. You are free to use any script and dummy data that suits your needs.

## Files

| File | Contents |
| --- | --- |
| [`01_schema.sql`](./01_schema.sql) | `CREATE TABLE menu` — the schema definition |
| [`02_seed_data.sql`](./02_seed_data.sql) | 50 `INSERT` statements populating the menu with dummy items across all categories |

## Schema

The `menu` table stores each dish with its price, calorie count, category, and geographic coordinates (`lat` / `lng`) for the map view.

| Column | Type | Constraints |
| --- | --- | --- |
| `id` | `integer` | `PRIMARY KEY`, `NOT NULL` |
| `name` | `varchar` | `NOT NULL` |
| `description` | `varchar` | `NOT NULL` |
| `price` | `double precision` | `NOT NULL` |
| `image` | `varchar` | `NOT NULL` |
| `calorie` | `integer` | `NOT NULL` |
| `category` | `varchar` | `NOT NULL` |
| `lat` | `double precision` | `NOT NULL` |
| `lng` | `double precision` | `NOT NULL` |

## Seed Data

The 50 rows span these categories:

- `Breakfast`
- `Soups`
- `Drinks`
- `Sushi`
- `Orders`

Each row's `image` column points to `https://loremflickr.com/640/480/food` (placeholder food photography). Descriptions are Latin lorem-ipsum text. Coordinates (`lat` / `lng`) are arbitrary and place markers across the globe.

## Loading

Run the scripts in order against a Postgres database:

```bash
psql -U <user> -d <database> -f 01_schema.sql
psql -U <user> -d <database> -f 02_seed_data.sql
```

Or, from inside `psql`:

```sql
\i 01_schema.sql
\i 02_seed_data.sql
```

> **Note:** The `description` column uses Postgres escape string syntax (`e'...'`) with embedded newlines. These are preserved verbatim from the source assignment.
