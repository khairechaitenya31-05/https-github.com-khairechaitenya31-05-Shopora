# Shopora

Shopora is the existing React/Vite storefront and Express API, backed by PostgreSQL-compatible storage. Local development uses PGlite (embedded PostgreSQL) by default; a regular PostgreSQL server remains supported.

## Requirements

- Node.js 20 or newer
- npm
- PostgreSQL is optional for local development

## Install and run on Windows PowerShell

Open PowerShell in the Shopora project root (the folder containing this README and the root `package.json`):

```powershell
npm install
npm install --prefix client
npm install --prefix server
npm run migrate
npm run admin:setup
npm run dev
```

Before running `npm run admin:setup`, stop any existing Shopora server with `Ctrl+C`. The setup command asks for your admin email and a new Shopora password (the password is hidden while typing), creates a random JWT secret, and stores them in the ignored project-root `.env` file. It creates the admin account, or asks you to type `RESET` before changing an existing account's password. Do not use your Gmail password or share the `.env` file. PGlite stores local data under `server/data/shopora`; this is database storage, not application source.

When both development servers are running, open:

- Storefront: <http://localhost:5173>
- Admin: <http://localhost:5173/admin>
- API health check: <http://localhost:4000/api/health>

### Open Shopora on a phone on the same Wi-Fi

Run `ipconfig` on the PC and use its current Wi-Fi IPv4 address in the phone URL, for example `http://192.168.1.34:5173`. Keep the PC and phone on the same Wi-Fi and leave `npm run dev` running. The Vite development server proxies `/api` requests to the local backend, so the phone does not try to connect to its own `localhost`. If Windows Firewall asks whether Node.js can accept connections on a private network, allow access on the private network. The address can change when the PC reconnects to Wi-Fi; run `ipconfig` again if the link stops opening.

Stop the servers with `Ctrl+C` in the terminal running `npm run dev`.

## PostgreSQL server option

Create a local database and user in PostgreSQL, then set these values in the project root `.env`:

```env
DB_DRIVER=postgres
DATABASE_URL=postgresql://shopora:YOUR_PASSWORD@localhost:5432/shopora
```

Make sure the PostgreSQL service is running, then run `npm run migrate` and `npm run dev` from the project root. The same migrations are used by PostgreSQL and PGlite.

## Catalogue and cost review

The ten requested database products appear in the storefront as preview listings. Customers can add them to a preview bag and review the checkout form, but cannot submit an order until an admin records and verifies every cost, confirms stock is available, and approves the product at a net margin from 30% to 40%. Legacy demo records are excluded from the public catalogue. The API and checkout both enforce the purchase approval checks.

The admin margin estimate uses:

```text
net profit = selling price - supplier - shipping - packaging - payment - expected return/RTO - other variable costs
net margin = net profit / selling price * 100
max supplier cost for the 35% target = selling price * 0.65 - other variable costs
```

The maximum supplier cost is shown only after all non-supplier expenses are entered. An estimate is not a supplier quote. `NOT PROFITABLE` means estimated net margin is below 30%; estimated margins above 40% are labelled `ABOVE TARGET`.

Product image URLs and source/license/credit metadata are stored with the catalogue records. Images sourced from Unsplash are under its free Unsplash License; the source page and photographer credit (where available) are stored per image. These stock photos are illustrative catalogue imagery, not proof of the exact supplier SKU. Replace them with supplier-provided photos after confirming the product before approving it for sale. [Unsplash License](https://unsplash.com/license).

## Existing functionality and limits

- Product search, category filters, sorting, product details, wishlist, cart and responsive layout remain available.
- Checkout stores a COD order request only. No payment is processed and no supplier integration is connected.
- Admin sign-in, product editing/deactivation and order status management use the existing API.
- Product sale approval is blocked unless all cost figures are verified, stock is available, and margin is at least 30%.

## Build

```powershell
npm run build
```

`npm run start` starts only the API. For local development, use `npm run dev` to start both the API and Vite storefront together.
