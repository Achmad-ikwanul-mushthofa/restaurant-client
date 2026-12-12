<p align="center">
  <img src="https://raw.githubusercontent.com/Achmad-ikwanul-mushthofa/customer-resto/main/public/logo-restoinnApp.png" alt="RestoinApp logo" width="96">
</p>

<h1 align="center">RestoinApp · Admin Dashboard</h1>

<p align="center">
  Web dashboard where restaurant owners and staff manage menus, tables, orders, customers and sales.<br>
  <a href="https://restaurant-client-jet.vercel.app"><b>Open the live demo</b></a>
</p>

## Live demo

**https://restaurant-client-jet.vercel.app**

Demo login: `admin@restaurant.com` / `password123`

The customer app is at https://customer-resto.vercel.app. Payments run on the Midtrans **sandbox**, so no real money is involved.

## RestoinApp repositories

I built RestoinApp on my own during the DumbWays Full-Stack Developer program. It is split into four repositories that share one REST API and one PostgreSQL database.

| Repository | Description |
| --- | --- |
| [restaurant-api](https://github.com/Achmad-ikwanul-mushthofa/restaurant-api) | REST API, database schema, payments and real-time events |
| **restaurant-client** (this repo) | Web admin dashboard for owners and staff |
| [customer-resto](https://github.com/Achmad-ikwanul-mushthofa/customer-resto) | Customer app: scan the table QR code, order and pay |
| [restaurant-mobile-admin](https://github.com/Achmad-ikwanul-mushthofa/restaurant-mobile-admin) | Mobile POS app for cashiers (React Native, Expo) |

## Features

- **Dashboard:** sales summary and charts that refresh on their own.
- **Orders:** incoming orders from every channel, status updates from pending to completed, and invoices.
- **Menu:** add, edit and delete menu items with category, price, stock and photo. Photos are resized to 800 px JPEG in the browser before upload.
- **Tables:** add or remove tables, switch them on or off, see which ones are occupied, and download a QR code for each table. Guests scan that QR code to open the customer app for their table.
- **Customers:** customer list with memberships and order history.
- **Staff:** manage staff accounts.
- **Reports:** sales report and top-selling menu, with export to PDF.
- **Live updates:** listens to Socket.IO events from the API. When Socket.IO is off (`VITE_USE_SOCKET=false`, as on Vercel), pages poll the API every 5 to 15 seconds instead.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7, Axios, Socket.IO client, Recharts, qrcode.react, jsPDF. Deployed on Vercel.

## Run it locally

Start the [restaurant-api](https://github.com/Achmad-ikwanul-mushthofa/restaurant-api) first, or point the app at the live API.

```bash
git clone https://github.com/Achmad-ikwanul-mushthofa/restaurant-client.git
cd restaurant-client
npm install
npm run dev    # http://localhost:5173
```

Without a `.env` file the app talks to `http://localhost:3000`. To change that, create `.env.local`:

```env
VITE_API_URL=http://localhost:3000
VITE_CUSTOMER_APP_URL=http://localhost:5174
```

### Environment variables

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | API base URL without `/api`, for example `https://restaurant-api-ecru.vercel.app` |
| `VITE_CUSTOMER_APP_URL` | Customer app URL, used inside the table QR codes |
| `VITE_SOCKET_URL` | Optional. Socket.IO server URL, defaults to `VITE_API_URL` |
| `VITE_USE_SOCKET` | Set to `false` when the API runs on a host without Socket.IO, such as Vercel |

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run the linter |

`vercel.json` rewrites every path to `index.html`, so page refreshes work on Vercel.

## Author

**Achmad Ikwanul Mushthofa**: [Portfolio](https://www.achmadikwanul.my.id) · [LinkedIn](https://www.linkedin.com/in/achmadikwanulmushthofa) · [GitHub](https://github.com/Achmad-ikwanul-mushthofa)
