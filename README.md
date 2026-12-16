# TallyVex — Real-Time Transactions & Sales Tracking Dashboard

A full-stack **MERN** enterprise analytics and operations dashboard built to monitor products, customers, server-side paginated transactions, daily/monthly/category-wise revenue metrics, global user geography, and affiliate sales performance.

---

## Tech Stack

- **Frontend:** React.js (v18), Redux Toolkit & RTK Query, Material UI (MUI v5 + MUI X DataGrid), Nivo Charts (`@nivo/line`, `@nivo/pie`, `@nivo/geo`), React Router v6, React DatePicker
- **Backend:** Node.js, Express.js, Mongoose, Helmet, CORS, Morgan, `country-iso-2-to-3`
- **Database:** MongoDB Atlas

---

## Key Features

- **11 Modular Dashboard Views:** Dashboard, Products, Customers, Transactions, Geography, Overview, Daily, Monthly, Breakdown, Admin, and Performance.
- **Dark & Light Theme:** Persistent theme toggle powered by Redux Toolkit and custom Material UI palette tokens.
- **RTK Query Caching:** Optimized client-side API caching and state management across all endpoints.
- **Server-Side DataGrid Operations:** Transactions table supporting server-side pagination, sorting, and search filtering via MongoDB queries.
- **MongoDB Aggregation Pipeline:** Affiliate sales performance tracking using `$match`, `$lookup`, and `$unwind` stages.
- **Interactive Visualizations:** Line charts (cumulative overview, daily date-range, monthly), category pie breakdown, and an ISO-3 choropleth world map.

---

## Project Structure

```text
├── client/                 # React frontend
│   ├── public/
│   └── src/
│       ├── assets/         # Static assets
│       ├── components/     # Reusable UI & Nivo chart components
│       ├── loader/         # Loading indicator
│       ├── scenes/         # 11 modular dashboard views & layout
│       └── state/          # Redux slice, RTK Query API & GeoJSON data
└── server/                 # Node.js & Express backend
    ├── controllers/        # Business logic & MongoDB queries
    ├── data/               # Sample seed dataset
    ├── database/           # MongoDB connection setup
    ├── models/             # Mongoose schemas
    └── routers/            # Modular REST API routes
```

---

## API Endpoints

| Module | Endpoint | Description |
| --- | --- | --- |
| General | `GET /general/user/:id` | Fetch active user profile |
| General | `GET /general/dashboard` | Fetch KPI metrics, recent transactions & stats |
| Client | `GET /client/products` | List products with associated product stats |
| Client | `GET /client/customers` | List customer accounts |
| Client | `GET /client/transactions` | Paginated, sorted & searchable transactions |
| Client | `GET /client/geography` | User counts mapped to ISO-3 country codes |
| Sales | `GET /sales/sales` | Overall monthly, daily & category sales stats |
| Management | `GET /management/admins` | List admin users |
| Management | `GET /management/performance/:id` | Affiliate sales via MongoDB aggregation |

---

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Tarun161004/TallyVex.git
cd TallyVex
```

### 2. Configure environment variables
Create `server/.env` (refer to `server/.env.example`):
```env
MONGO_URI=your_mongodb_connection_string
PORT=9000
```

Create `client/.env` (refer to `client/.env.example`):
```env
REACT_APP_BASE_URL=http://localhost:9000
```

### 3. Install dependencies & run
```bash
# Backend
cd server
npm install
npm run dev

# Frontend (in a new terminal)
cd client
npm install
npm start
```

---

## Author

**Tarun Prajapati**  
- GitHub: [github.com/Tarun161004](https://github.com/Tarun161004)  
- LinkedIn: [linkedin.com/in/tarun-prajapati-452a2a241](https://www.linkedin.com/in/tarun-prajapati-452a2a241)
