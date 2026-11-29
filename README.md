# Crypto Trading Dashboard

A real-time cryptocurrency monitoring dashboard that streams Bitcoin trade data from Finnhub to an Angular UI. The backend routes trade events through Kafka, uses Redis for low-latency Pub/Sub and latest-trade caching, and stores historical trades in MongoDB.

## Features

- Live `BINANCE:BTCUSDT` trade updates from Finnhub
- WebSocket updates to connected dashboard clients
- Kafka event stream for trade processing
- Redis Pub/Sub and latest-trade cache
- MongoDB persistence and historical-trade API
- Angular dashboard with Lightweight Charts
- Docker Compose configuration for the application and supporting services

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | Angular 21, TypeScript, SCSS, Lightweight Charts |
| Backend | Node.js, HTTP, WebSocket |
| Event streaming | Apache Kafka (KafkaJS) |
| Cache and Pub/Sub | Redis |
| Historical storage | MongoDB |
| Market data | Finnhub WebSocket API |
| Deployment | Docker and Docker Compose |

## System Design

### High-level architecture

This diagram shows the two paths a trade takes after the backend receives it: Kafka to durable historical storage, and Redis to connected dashboard clients.

```mermaid
flowchart LR
    F[Finnhub market-data WebSocket]
    B[Node.js backend]
    K[(Kafka topic<br/>market-updates)]
    C[Kafka consumer]
    M[(MongoDB<br/>trading_db.trades)]
    R[(Redis)]
    S[Redis subscriber]
    W[Backend WebSocket server]
    U[Angular dashboard]
    H[Historical-data HTTP API]

    F -->|trade event| B
    B -->|produce event| K
    K -->|consume and batch| C
    C -->|insert trades| M
    B -->|publish market-updates| R
    B -->|cache latest BTC trade| R
    R -->|Pub/Sub message| S
    S -->|broadcast update| W
    W -->|live trade JSON| U
    U -->|request date range| H
    H -->|query trades| M
    M -->|historical records| H
    H -->|JSON response| U
```

### Live-trade lifecycle

1. The backend opens a Finnhub WebSocket connection and subscribes to `BINANCE:BTCUSDT`.
2. For each trade, it maps Finnhub's price, symbol, volume, and timestamp fields into a trade event.
3. The backend sends the event to Kafka's `market-updates` topic and publishes it to Redis Pub/Sub. It also caches the most recent trade in Redis.
4. A Kafka consumer batches events and writes them to the MongoDB `trading_db.trades` collection.
5. The backend's Redis subscriber receives each Pub/Sub message and broadcasts it to connected browser clients over WebSocket.
6. The Angular dashboard renders incoming live events. For historical data, it requests a time range from the backend HTTP API, which reads MongoDB.

### Request and event sequence

```mermaid
sequenceDiagram
    participant FH as Finnhub
    participant API as Node.js backend
    participant K as Kafka
    participant Consumer as Kafka consumer
    participant DB as MongoDB
    participant R as Redis Pub/Sub
    participant UI as Angular dashboard

    FH->>API: WebSocket trade event
    API->>K: Produce market-updates event
    API->>R: Publish live trade and update latest-trade cache
    R-->>API: Subscriber receives market update
    API-->>UI: Broadcast trade over WebSocket
    K-->>Consumer: Deliver market-updates event
    Consumer->>DB: Batch insert trade records
    UI->>API: GET /api/history?start=...&end=...
    API->>DB: Find trades in requested time range
    DB-->>API: Historical trade records
    API-->>UI: JSON response
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Finnhub | Provides the upstream real-time trade feed. Requires `FINNHUB_KEY`. |
| Node.js backend | Connects to the feed and infrastructure; exposes HTTP and WebSocket servers; publishes, subscribes, and broadcasts trade data. |
| Kafka | Decouples incoming trade production from database persistence through the `market-updates` topic. |
| Kafka consumer | Reads events and writes them to MongoDB in batches. |
| Redis | Provides Pub/Sub for live fan-out and stores the latest BTC trade. |
| MongoDB | Stores trade history and serves date-range queries through the backend API. |
| Angular frontend | Displays live updates and chart/history views in the browser. |

### Data flow at a glance

- **Live path:** Finnhub → Backend → Redis Pub/Sub → Backend WebSocket → Dashboard
- **Persistence path:** Finnhub → Backend → Kafka → Consumer → MongoDB
- **History path:** Dashboard → `GET /api/history` → Backend → MongoDB → Dashboard

## Project Structure

```text
Trading-Project/
├── Backend/
│   ├── index.js           # Market-data pipeline, HTTP API, and WebSocket server
│   ├── Dockerfile
│   ├── package.json
│   └── package-lock.json
├── Frontend/
│   ├── src/               # Angular application source
│   ├── public/
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml     # Frontend, backend, and infrastructure services
├── CRYPTO_ENGINE_CHEATSHEET.md
└── README.md
```

## Prerequisites

- Git
- Docker Desktop or Docker Engine with Docker Compose
- A Finnhub API key

For running the frontend and backend directly on your machine, install Node.js and npm as well.

## Configure Finnhub

Create an account at [finnhub.io](https://finnhub.io) and get an API key. Create `Backend/.env` in the repository root:

```env
FINNHUB_KEY=your_finnhub_api_key
```

Do not commit your real key or `.env` file to GitHub.

## Clone the Repository

```bash
git clone https://github.com/lokesh9999b/Trading-Project.git
cd Trading-Project
```

## Run with Docker Compose

The Compose file references the application folders and `Backend/.env`. Check that its build and environment-file paths match the repository's case-sensitive folder names (`Backend` and `Frontend`). If they are lowercase, change them to the following:

```yaml
backend:
  build: ./Backend
  env_file:
    - ./Backend/.env

frontend:
  build: ./Frontend
```

Once `Backend/.env` is configured and the paths match, build and start the services:

```bash
docker compose up --build
```

Open the dashboard at <http://localhost>. The backend listens on port `3000`; supporting services use Redis `6379`, Kafka `9092`, and MongoDB `27017`.

Stop the services:

```bash
docker compose down
```

To also delete the persisted MongoDB volume and its data:

```bash
docker compose down -v
```

## Run Locally Without Docker

The backend expects Kafka, Redis, and MongoDB to be available. The included Compose file can start those services:

```bash
docker compose up redis kafka mongodb
```

For running the backend directly on the host, configure the connection hostnames in `Backend/index.js` for your local services (typically `localhost`). Add `FINNHUB_KEY` to your shell environment or load it from `Backend/.env`.

In one terminal, start the backend:

```bash
cd Backend
npm install
node index.js
```

In another terminal, start the Angular development server:

```bash
cd Frontend
npm install
npm start
```

Then visit <http://localhost:4200>.

## HTTP API

### Health response

```http
GET /
```

Returns a plain-text backend status message.

### Historical trades

```http
GET /api/history?start=<ISO-8601>&end=<ISO-8601>
```

Example:

```text
http://localhost:3000/api/history?start=2026-11-29T00:00:00Z&end=2026-11-29T23:59:59Z
```

The endpoint returns up to 5,000 matching records from MongoDB, sorted by timestamp.

## Development Commands

Frontend:

```bash
cd Frontend
npm start      # Angular development server
npm run build  # Production build
npm test       # Unit tests
```

Backend:

```bash
cd Backend
node index.js
```

## Troubleshooting

### Docker cannot find an application folder

Docker paths are case-sensitive on many systems. Make sure `docker-compose.yml` uses `./Backend` and `./Frontend`, and points to `./Backend/.env`.

### Finnhub reports a missing or invalid token

Check that `Backend/.env` has a valid `FINNHUB_KEY`, then rebuild the backend:

```bash
docker compose up --build backend
```

### Kafka is not ready

Wait for its health check to pass, then restart the backend:

```bash
docker compose restart backend
```

### A port is already in use

Stop the process using the port or change the host-side port mapping in `docker-compose.yml`.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`.
3. Make and commit your changes.
4. Push the branch to your fork and open a pull request.

## License

No license is currently declared in this repository. Add a license before distributing the project or accepting contributions under specific reuse terms.
