# Loyalty Customer Rewards

A PHP and MySQL-based customer loyalty rewards system for products sold in boxes. Each product box can be associated with a unique, single-use reward code. Customers register or sign in, enter the code printed inside the box, earn points, and request rewards from the catalogue. Factory administrators manage generated codes, rewards, customer records, fulfilment requests, and redemption activity from a separate admin dashboard.

**Project type:** PHP + MySQL  
**Local project URL (XAMPP):** `http://localhost/customer/public/index.php`  
**Deployment status:** Local development project; no public deployment URL is configured.

---

## Screenshots and application areas

The screenshots below provide a visual walkthrough of the customer experience and the factory administration area. The customer pages let members learn about the loyalty program, view their points, redeem product codes and explore rewards. The admin pages provide tools for monitoring the program, generating and managing codes, maintaining rewards, reviewing customers, processing reward requests and checking suspicious activity.

The application uses a responsive customer-facing design and a separate factory-admin layout.

### Screenshots

All screenshots are stored in the repository's `images/` directory. Keep this directory in the same location as this README so GitHub can display the images. Select any screenshot on GitHub to open the full-size image.

#### Customer-facing application

**1. Public home page**

This is the first page visitors see when they open the Loyalty Customer Rewards application. It introduces the loyalty program and explains that customers can unlock a code inside a product box, earn points and exchange those points for rewards. Visitors can create a customer account or sign in from this page.

![Loyalty Rewards public home page](images/01-public-home.png)

**2. Customer dashboard**

After signing in, customers see the main loyalty-program landing page. The navigation provides access to code redemption and the rewards catalogue, while the main banner explains how purchases help customers earn rewards. This page is the starting point for a returning customer.

![Signed-in customer dashboard](images/02-customer-dashboard.png)

**3. Redeem product code**

Customers enter the unique 12-character code printed inside their product box on this page. Their current points balance is displayed above the form, and the page provides feedback after a redemption attempt. A successful redemption adds the configured points to the customer's account.

![Customer redeem code page showing points balance and redemption feedback](images/03-customer-redeem-code.png)

#### Factory administration

**4. Admin dashboard**

The admin dashboard gives factory staff a quick overview of loyalty-program activity. It displays generated and redeemed code totals, redemption rate, points issued, customer count, unused codes and popular rewards, helping administrators understand the current program status.

![Factory admin dashboard with loyalty program statistics](images/04-admin-dashboard.png)

**5. Generate reward codes**

Administrators use this page to create a batch of unique reward codes for product boxes. The generated plaintext codes can be downloaded as a CSV file for secure production and packaging workflows. Codes are shown at generation time so the CSV should be stored securely.

![Admin generate reward codes page](images/05-admin-generate-codes.png)

**6. Reward code inventory**

The code inventory lets administrators review generated batches and inspect the status of individual codes. Batch, status and date filters help narrow the records, and unused codes can be voided when they should no longer be accepted for redemption.

![Reward code inventory with batch and status filters](images/06-admin-code-inventory.png)

**7. Rewards management**

This page is where administrators maintain the rewards customers can request. It shows each reward's points cost, available stock and active status. Administrators can add rewards, edit their details, and activate or deactivate catalogue entries.

![Admin rewards catalogue management page](images/07-admin-rewards.png)

**8. Customer directory**

The customer directory helps administrators find registered members, including by searching for an email address. The list shows account information such as join date, points balance and recent activity, with an option to open a customer's details.

![Admin customer directory](images/08-admin-customers.png)

**9. Redemptions and fulfilment**

When a customer requests a reward, the request appears in the admin redemptions area. Administrators can review the customer, selected reward, points amount and request status, then mark an eligible pending request as fulfilled or cancel it according to the fulfilment process.

![Admin redemption requests and fulfilment actions](images/09-admin-redemptions.png)

**10. Security monitoring**

The monitoring page provides a read-only view of redemption activity that may need attention. It summarizes failed code attempts, accounts with repeated failures and IP addresses with repeated failures, and can show recent administrative audit events. The displayed IP summaries are monitoring information; they do not mean IP-based blocking is enabled.

![Admin monitoring page showing failed attempts and suspicious activity](images/10-admin-monitoring.png)

## How the system works

### How a customer earns points

1. The customer creates an account or signs in.
2. The customer opens a product box and finds the unique reward code inside.
3. The customer visits **Redeem code** and enters the 12-character code. Hyphens and letter case are normalised by the redemption logic.
4. The system checks the code and its status in MySQL.
5. If the code is valid and unused, the system marks it as redeemed and adds the configured number of points to the customer's points ledger.
6. The customer's balance and points history are calculated from the ledger.

The number of points awarded for each successfully redeemed code is configured by `POINTS_PER_CODE` in `.env`.

### How reward requests work

1. The customer opens **Rewards** to see active rewards, their points cost and available stock.
2. The customer requests a reward if their points balance and reward stock are sufficient.
3. The request is created with a `pending` status, the points are deducted, and one unit of stock is reserved.
4. An administrator reviews the request under **Redemptions**.
5. The administrator can mark a pending request as **Fulfilled** or **Cancelled**.
6. Cancelling a pending request refunds the points and restores the reward stock. A completed request cannot be changed through the same pending-request action.

### How administrators manage the program

The admin dashboard is available to accounts with the `admin` role. It includes:

- **Dashboard:** generated-code count, redeemed-code count, redemption percentage, positive points issued, customer count, unused-code count and top rewards.
- **Codes:** filter code records by batch, status and creation date; inspect redemption status; void unused codes.
- **Generate codes:** choose a product, choose a quantity, generate a batch and download the plaintext codes as a CSV.
- **Rewards:** create and edit reward details, points cost and stock; activate or deactivate catalogue entries.
- **Customers:** search by email and view account details, derived points balance, points ledger, reward-redemption history and audit trail.
- **Redemptions:** filter requests by status and fulfil or cancel pending requests.
- **Monitoring:** review failed redemption attempts, users with repeated failures, IP addresses with repeated failures and recent audit-log events.

The current project includes a seeded sample product in the database schema. Product CRUD screens are not included in the supplied project; the code-generation screen selects from products already present in the `products` table.

## Security and data integrity

The current PHP implementation includes these controls:

- **Random reward codes:** codes are generated with PHP's cryptographically secure `random_int()` function using an alphabet that avoids visually confusing characters.
- **Hashed code storage:** the database stores a SHA-256 hash combined with the server-side `PEPPER`; the plaintext code is shown at generation time for the CSV export.
- **Single-use codes:** each code is stored with a status (`unused`, `redeemed` or `void`). Redemption uses a database transaction and row locking, then conditionally updates only an unused code.
- **Points ledger:** points are recorded as ledger entries. The customer balance is calculated from the sum of ledger deltas rather than a separately editable balance field.
- **Transactional reward requests:** the customer row and reward row are locked while balance and stock are checked; the request, points debit and stock decrement are performed in a transaction.
- **Refund on cancellation:** cancelling a pending reward request creates a refund ledger entry and restores stock in the same transaction.
- **CSRF protection:** state-changing forms include CSRF tokens and verify them on submission.
- **Role-based access:** administrator pages require an authenticated `admin` account; customer accounts cannot access the admin area.
- **Prepared SQL statements:** database operations use PDO prepared statements where user input is involved.
- **Audit logging:** administrative and redemption actions are written to `audit_log`.
- **Attempt monitoring:** failed redemption attempts are recorded with user, code hash, IP address and timestamp. The current redemption service applies a per-user limit of 10 failed attempts in one hour. The monitoring page also reports users with 5 or more failures in one hour and IP addresses with 10 or more failures in 24 hours; these monitoring thresholds are reports, not an IP-based blocking rule.

**Important implementation note:** the project currently applies the redemption blocking threshold per customer account. The monitoring page aggregates failed attempts by IP address, but the supplied redemption function does not implement an IP-based lockout.

---

## Technology stack

- **PHP 8.1+** (PHP 8.2+ recommended)
- **MySQL 8+** or a compatible MariaDB release
- **PDO MySQL** (`pdo_mysql`) for database access
- PHP sessions for authentication
- PHP `password_hash()` / `password_verify()` for password hashing
- PHP `random_int()` and `random_bytes()` for secure random values
- SHA-256 plus a server-side pepper for reward-code hashes
- HTML, CSS and vanilla JavaScript for the interface
- Apache through XAMPP, or PHP's built-in development server

No Node.js, npm, Express or SQLite is required.

## Requirements

Before running the project, install or enable:

- PHP 8.1 or newer
- MySQL 8+ or MariaDB
- PHP extensions: `pdo_mysql` and standard PHP session support
- Apache (XAMPP) or the PHP built-in development server
- A browser such as Chrome, Firefox or Edge

Check PHP and the PDO MySQL extension:

```bash
php -v
php -m
```

Confirm that `pdo_mysql` appears in the extension list.

## Setup and run

### 1. Get the project

Clone the repository or extract the project folder. The application folder is named `customer`.

```bash
cd customer
```

### 2. Configure environment variables

Copy `.env.example` to `.env` if `.env` does not already exist:

```bash
cp .env.example .env
```

On Windows, you can copy the file using File Explorer or:

```bat
copy .env.example .env
```

Update the values in `.env` for your local MySQL installation:

```dotenv
DB_HOST=127.0.0.1
DB_NAME=customer
DB_USER=root
DB_PASS=
APP_URL=http://localhost/customer/public
POINTS_PER_CODE=10
ADMIN_SEED_EMAIL=admin@example.com
ADMIN_SEED_PASSWORD=ReplaceWithYourOwnLongPassword
PEPPER=REPLACE_WITH_AT_LEAST_32_RANDOM_BYTES
```

Configuration notes:

- `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASS` must match your MySQL configuration.
- `APP_URL` must point to the application's **public** directory. For the XAMPP folder layout shown above, use `http://localhost/customer/public`.
- `POINTS_PER_CODE` is the number of points awarded for one successful code redemption.
- `ADMIN_SEED_EMAIL` and `ADMIN_SEED_PASSWORD` are used by the admin creation script. The script requires an admin password of at least 12 characters.
- `PEPPER` must be a private random value with at least 32 characters. Generate one with:

```bash
php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
```

Keep `.env` private. Do not commit it or upload it to a public repository. Do not use the example password or pepper in production.

### 3. Create the MySQL database and tables

Start MySQL from XAMPP Control Panel, then open phpMyAdmin or a MySQL terminal.

Import these SQL files in this order:

1. `sql/schema.sql`
2. `sql/migrations/002_redemption.sql`
3. `sql/migrations/003_admin.sql`

The schema creates the `customer` database and the application's tables, including users, products, boxes, reward codes, rewards, redemptions, points ledger, audit log and redemption attempts.

The migration files add the additional index and administration/fulfilment fields used by the current application. Apply migrations in order. If they have already been applied to the database, do not run them again unless you have checked the database state.

### 4. Create the administrator account

After configuring `.env` and importing the database, run this command from the project root:

```bash
php scripts/create_admin.php
```

The script creates an administrator using `ADMIN_SEED_EMAIL` and `ADMIN_SEED_PASSWORD`. If that email already exists, the script updates the account's password hash and role to `admin`.

Use your own administrator credentials. Never publish the password in this README, source code, screenshots, or Git commits.

### 5. Start the application

#### Option A — XAMPP (the current local URL)

1. Copy the `customer` folder into `C:\xampp\htdocs\`.
2. Start **Apache** and **MySQL** from XAMPP Control Panel.
3. Set the following in `.env`:

```dotenv
APP_URL=http://localhost/customer/public
```

4. Open:

```text
http://localhost/customer/public/index.php
```

#### Option B — PHP built-in development server

Run the following command from the `customer` project folder:

```bash
php -S localhost:8000 -t public
```

Set `APP_URL` to `http://localhost:8000`, then open:

```text
http://localhost:8000
```

The built-in server is intended for local development, not production hosting.

## Using the application

### Customer workflow

1. Open the home page.
2. Select **Create customer account** and register with an email address and password, or select **Sign in** if you already have an account.
3. After signing in, select **Redeem a code**.
4. Enter the 12-character code printed inside the product box and submit it.
5. On successful redemption, the points balance is updated and the transaction appears in points history.
6. Open **Rewards** to browse active rewards, points costs and stock.
7. Select **Redeem reward** for an available reward. The request is submitted as pending until the administrator processes it.

### Administrator workflow

1. Sign in with the administrator account created by `php scripts/create_admin.php`.
2. From the home page, select **Open admin dashboard**.
3. Use the left navigation to open Dashboard, Codes, Rewards, Customers, Redemptions or Monitoring.
4. To generate codes, open **Codes → Generate new batch**, select an existing product and enter a quantity from 1 to 10,000.
5. Generate the batch and download the CSV immediately. The plaintext codes are not stored in the database and cannot be recovered from their hashes later.
6. To manage the catalogue, open **Rewards** to create, edit, activate or deactivate rewards.
7. To process customer requests, open **Redemptions** and fulfil or cancel pending requests.
8. Use **Monitoring** to inspect failed code attempts and recent administrative events.

### Code generation and printing

The code-generation page creates one unique code for each generated box and associates the records with a batch ID. The generated page displays the plaintext code, box ID and batch ID and provides a CSV download.

Treat the CSV as sensitive production material:

- Download it immediately after generating a batch.
- Transfer it only to authorised printing staff or systems.
- Do not email or publish it in an unsecured location.
- Delete unnecessary copies after printing and verification.
- Remember that the database stores code hashes, not recoverable plaintext codes.

The current CSV contains the reward code, box ID and batch ID. QR-code generation and QR-link creation are not shown in the supplied PHP implementation.

## Tests

The project includes PHP test scripts under `tests/`. The current test runner is:

```bash
php tests/run.php
```

The runner executes the supplied Phase 3 checks:

| Test file | What it checks |
| --- | --- |
| `test_admin_access.php` | Admin/customer access restrictions |
| `test_void_blocks_redeem.php` | A voided code cannot be redeemed |
| `test_reward_crud.php` | Reward creation and update behaviour |
| `test_fulfillment.php` | Reward fulfilment and cancellation behaviour |
| `test_balance_derived.php` | Customer balance is derived from ledger entries |

The tests require a working `.env` configuration and database. Run them only against a development/test database, not a production database. The test runner reports pass/fail results; do not describe the suite as passing unless you have run it successfully in your environment.

## Project structure

```text
customer/
├── images/                 # README screenshots displayed on GitHub
│   ├── 01-public-home.png
│   ├── 02-customer-dashboard.png
│   ├── 03-customer-redeem-code.png
│   ├── 04-admin-dashboard.png
│   ├── 05-admin-generate-codes.png
│   ├── 06-admin-code-inventory.png
│   ├── 07-admin-rewards.png
│   ├── 08-admin-customers.png
│   ├── 09-admin-redemptions.png
│   └── 10-admin-monitoring.png
├── .env                    # Local secrets and database configuration (not committed)
├── .env.example            # Environment variable template
├── .gitignore
├── assets/
│   ├── css/
│   │   └── admin.css
│   └── js/
│       └── admin.js
├── public/                 # Web document root
│   ├── index.php           # Customer-facing home page
│   ├── login.php
│   ├── register.php
│   ├── logout.php
│   ├── redeem.php          # Customer code redemption
│   ├── rewards.php         # Customer rewards catalogue
│   ├── assets/
│   │   ├── css/
│   │   └── js/
│   └── admin/
│       ├── index.php       # Admin dashboard
│       ├── monitoring.php
│       ├── codes/
│       ├── customers/
│       ├── redemptions/
│       └── rewards/
├── scripts/
│   └── create_admin.php    # Create/update admin account from .env
├── sql/
│   ├── schema.sql
│   └── migrations/
│       ├── 002_redemption.sql
│       └── 003_admin.sql
├── src/
│   ├── auth.php            # Authentication and role checks
│   ├── codegen.php         # Secure code and batch generation
│   ├── config.php          # Loads .env configuration
│   ├── csrf.php            # CSRF protection
│   ├── db.php              # PDO MySQL connection
│   ├── helpers.php         # Shared helpers, audit and page utilities
│   ├── points.php          # Points balance and history
│   ├── redeem.php          # Reward-code redemption logic
│   └── rewards.php         # Reward request transaction logic
├── tests/
│   ├── run.php
│   └── test_*.php
└── views/
    ├── header.php
    ├── footer.php
    ├── flash.php
    ├── admin_header.php
    └── admin_footer.php
```

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Page does not open | Confirm Apache is running and the project is inside `htdocs/customer`. Check the URL includes `/customer/public/`. |
| CSS or JavaScript does not load | Confirm `APP_URL` points to the public directory and check the browser Network panel for asset requests. |
| Database connection error | Confirm MySQL is running and `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASS` in `.env` are correct. |
| `pdo_mysql` driver error | Enable the PHP `pdo_mysql` extension used by the PHP installation running Apache/CLI. |
| Missing `.env` error | Copy `.env.example` to `.env` and fill in the required values. |
| PEPPER configuration error | Set `PEPPER` to a private random value of at least 32 characters. |
| Admin page shows access denied | Sign in with an account whose database `role` is `admin`; customer accounts cannot open admin pages. |
| Admin login does not work | Run `php scripts/create_admin.php` after confirming the admin email and password in `.env`. |
| Reward cannot be requested | Check the customer's ledger-derived balance, reward active status and available stock. |
| Code redemption fails | Check that the code was entered correctly, is unused and has not been voided; check the Monitoring page for repeated failed attempts. |

For PHP errors, inspect the Apache/PHP error log or run the built-in server in a terminal so that development errors are visible.

## Deployment and production notes

Before deploying:

- Configure the web server document root to the project's `public/` directory. Do not expose `.env`, `src/`, `sql/`, `scripts/` or `tests/` through the web server.
- Use HTTPS.
- Use a dedicated MySQL user with only the database permissions the application requires.
- Set a strong, unique administrator password and a unique random `PEPPER`.
- Keep `.env` outside source control and restrict filesystem permissions.
- Back up the MySQL database securely.
- Protect generated CSV files as sensitive data and securely dispose of unnecessary copies.
- Review PHP error display settings and disable detailed errors in production.
- Test migrations and backups before applying changes to production.

## Current scope and future enhancements

The README describes the PHP project and screens supplied in the project archive. The following items are not represented as completed features in the current code:

- QR-code image/link generation for each box.
- Product create/edit/delete administration pages.
- Customer suspension and manual point adjustment controls.
- Admin batch-level withdrawal of all codes.
- IP-based redemption blocking (the current redemption function enforces a per-user failure limit; IP activity is displayed in Monitoring).
- A public production deployment.

These can be added in later development phases without changing the current PHP + MySQL foundation.
