# Optical CRM

A management platform for optical stores, built during a one-month development
internship at SEOCOM in Marrakech.

The application covers the work that usually gets split between a notebook, a
spreadsheet, and a folder of invoices: customer records, eye prescriptions,
orders, stock, payments, PDF invoices, supplier orders, and appointments.

![Optical CRM dashboard](screenshots/dashboard.png)

**Stack:** Laravel 13 · PHP 8.3+ · MySQL 8 · Blade · Tailwind CSS · Alpine.js ·
Docker · GitHub Actions · Pest

> This is a private business application. The repository is public for review,
> but there is no public demo URL and no reuse licence is granted.

## What it does

- Customers: search by name, CIN, phone, or email; keep order and prescription history.
- Prescriptions: store OD/OS values, PD, addition, doctor, and prescription date; keep a versioned history.
- Products: categories, brands, prices, stock thresholds, images, and soft deletes.
- Orders: multiple items, automatic stock deduction, status tracking, and customer history.
- Payments: several payments per order with an automatically updated remaining balance.
- Invoices: one invoice per order, generated as a PDF and ready to print.
- Stock: inbound and outbound movements with a user and reference for each entry.
- Suppliers and purchase orders: receive stock and update product quantities automatically.
- Appointments: a calendar view, statuses, and scheduled email reminders.
- Access control: admin, manager, and employee roles with permission checks on routes.
- Dashboard: sales and order charts, stock by brand, low-stock alerts, and recent activity.
- Search, notifications, and a French/English/Arabic interface.

## Screenshots

| Orders | Prescription history |
|---|---|
| ![Order detail](screenshots/commandes_det.png) | ![Prescription history](screenshots/Historique_vi.png) |

The data model is documented as a class diagram and an entity-relationship
diagram:

[Class diagram](screenshots/diagramme_classe.png) ·
[ER model](screenshots/modele_entite_association.png)

## Run with Docker

Prerequisites: Docker and Docker Compose.

```bash
git clone https://github.com/mohamedait-abbou/optical-management-system.git
cd optical-management-system
cp .env.example .env
```

Set the database values in `.env`:

```env
APP_ENV=local
APP_DEBUG=true

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=optical_crm
DB_USERNAME=optical_user
DB_PASSWORD=change_me
DB_ROOT_PASSWORD=change_root

MAIL_HOST=mailpit
MAIL_PORT=1025
```

Start the containers, generate the key, and prepare the database:

```bash
docker compose up --build -d
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

Open:

- Application: <http://localhost:8000>
- Mailpit: <http://localhost:8025>
- MySQL: `localhost:3306`

## Run without Docker

Prerequisites: PHP 8.3+, Composer, Node.js 20+, npm, and a database.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run build
php artisan serve
```

For frontend hot reload, run `npm run dev` in a second terminal. The default
SQLite configuration in `.env.example` is enough for a local check; switch
`DB_CONNECTION` to `mysql` for the Docker setup.

## Tests

```bash
php artisan test
```

The suite includes feature tests for customers, profiles, reservations, and the
main application routes. GitHub Actions runs the tests against MySQL, builds the
Docker image, and deploys from a self-hosted runner after a push to `main`.

Load tests are available through k6:

```bash
npm run k6:smoke
npm run k6:load
```

## CI/CD

The pipeline has two stages:

1. GitHub-hosted runner: install dependencies, build assets, run migrations, and run Pest against MySQL.
2. Self-hosted runner: pull the image, start the production compose file, wait for `/up`, run migrations, and clear caches.

Production files live in `/opt/optical-crm` on the server. Secrets and the
application key are stored in a gitignored `.env`; they are not in the repository.

## Project layout

```text
app/                  controllers, models, policies, services, notifications
database/migrations/  schema history
database/seeders/     demo data and roles
resources/views/      Blade templates
routes/               web, auth, and console routes
tests/                Pest feature and unit tests
screenshots/          application and data-model images
docker-compose.yml    local stack
docker-compose.prod.yml  production stack
```

## Notes and limits

- The application was built for one optical business, not as a multi-tenant SaaS.
- Invoice numbering and tax rules may need to change for another country.
- The production deployment runs on a single self-hosted machine. There is no high-availability setup.
- Screenshots and demo data may contain fictional customer names.

## Author

Mohamed Ait Abbou · [GitHub](https://github.com/mohamedait-abbou)

The code was produced during an internship. It is published as portfolio
evidence; it is not offered under an open-source licence.
