# Crypto Trading Dashboard

A real-time cryptocurrency monitoring dashboard built to demonstrate a high-performance market data pipeline. The project streams live Bitcoin trade data from Finnhub, publishes updates through Apache Kafka, caches the latest market state in Redis, persists trade history in MongoDB, and sends live updates to an Angular dashboard over WebSockets.

## Features

- Live BTC/USDT trade updates from Finnhub
- Real-time WebSocket streaming to the Angular frontend
- Kafka-based data processing for trade events
- Redis Pub/Sub for low-latency broadcasting and latest-price caching
- MongoDB trade-history persistence
- Historical-price API for chart data
- Docker Compose setup for the complete application stack
- Lightweight Charts visualization

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21, TypeScript, SCSS, Lightweight Charts |
| Backend | Node.js, WebSocket, HTTP API |
| Streaming | Apache Kafka |
| Cache / Pub/Sub | Redis |
| Database | MongoDB |
| External Market Data | Finnhub WebSocket API |
| Deployment | Docker and Docker Compose |

## Architecture

```text
Finnhub WebSocket
       |
       v
Node.js Backend ----> Apache Kafka ----> MongoDB
       |                                      |
       |                                      |
       +----> Redis Pub/Sub ----> WebSocket +--> Angular Dashboard
                                  latest price
```

1. The backend subscribes to `BINANCE:BTCUSDT` through Finnhub.
2. Incoming trades are published to the Kafka topic `market-updates`.
3. The Kafka consumer batches trades and stores them in MongoDB.
4. Redis publishes each update and caches the latest trade.
5. The backend broadcasts updates to connected Angular clients.

## Project Structure

```text
Trading-Project/
├── Backend/
│   ├── index.js           # Market-data pipeline and WebSocket server
│   ├── Dockerfile
│   ├── package.json
│   └── package-lock.json
├── Frontend/
│   ├── src/               # Angular application source
│   ├── public/
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml     # Application and infrastructure services
├── CRYPTO_ENGINE_CHEATSHEET.md
└── README.md
```

## Prerequisites

- Docker Desktop or Docker Engine with Docker Compose
- A Finnhub API key
- Git

For native development, you will also need:

- Node.js 20 or newer
- npm

## Finnhub API Key

Create an account and copy an API key from:

- https://finnhub.io

The Docker setup expects the key in `Backend/.env`:

```env
FINNHUB_KEY=your_finnhub_api_key
```

> **Security:** Never commit a real API key or `.env` file to GitHub.

## Clone the Repository

```bash
git clone https://github.com/lokesh9999b/Trading-Project.git
cd Trading-Project
```

## Run with Docker Compose

Create the environment file:

```bash
cat > Backend/.env <<'EOF'
FINNHUB_KEY=your_finnhub_api_key
EOF
```

On Windows PowerShell:

```powershell
@"
FINNHUB_KEY=your_finnhub_api_key
"@ | Set-Content -Encoding ascii Backend/.env
```

> **Case-sensitive paths:** This repository uses `Backend` and `Frontend`. If needed, update `docker-compose.yml` so build paths and `env_file` use these exact directory names.

Start the complete stack:

```bash
docker compose up --build
```

Open:

- Dashboard: http://localhost
- Backend: http://localhost:3000
- Redis: localhost:6379
- Kafka: localhost:9092
- MongoDB: localhost:27017

Stop the stack:

```bash
docker compose down
```

Remove containers and persisted MongoDB data:

```bash
docker compose down -v
```

## Run Locally Without Docker

### 1. Start Redis, Kafka, and MongoDB

You need Redis, Kafka, and MongoDB running locally. You can also start only the infrastructure services:

```bash
docker compose up redis kafka mongodb
```

Because the backend currently uses container hostnames, local execution may require replacing `kafka`, `redis`, and `mongodb` in `Backend/index.js` with `localhost`.

### 2. Start the Backend

```bash
cd Backend
npm install
node index.js
```

The backend listens on port `3000`.

### 3. Start the Frontend

Open a second terminal:

```bash
cd Frontend
npm install
npm start
```

Open http://localhost:4200.

## API

### Health Check

```text
GET /
```

Returns the backend status message.

### Trade History

```text
GET /api/history?start=<ISO-8601>&end=<ISO-8601>
```

Example:

```text
http://localhost:3000/api/history?start=2026-11-29T00:00:00Z&end=2026-11-29T23:59:59Z
```

The endpoint returns up to 5,000 MongoDB trade records within the requested range.

## Development Commands

### Frontend

```bash
cd Frontend
npm start          # Development server
npm run build      # Production build
npm test           # Unit tests
```

### Backend

```bash
cd Backend
node index.js
```

## Troubleshooting

### Docker cannot find `./backend` or `./frontend`

Update the Compose build and environment paths to use the repository's capitalized directory names:

```yaml
backend:
  build: ./Backend
  env_file:
    - ./Backend/.env

frontend:
  build: ./Frontend
```

### Finnhub reports a missing or invalid token

Confirm `Backend/.env` contains a valid key:

```env
FINNHUB_KEY=your_finnhub_api_key
```

Then rebuild the backend:

```bash
docker compose up --build backend
```

### Kafka health check fails

Wait for Kafka to finish initialization, then restart the backend:

```bash
docker compose restart backend
```

### Ports are already in use

Stop the process using the conflicting port or change the host port in `docker-compose.yml`.

## Contributing

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Commit your changes.
4. Push the branch to your fork.
5. Open a pull request.

## License

No license is currently declared in this repository. Please add a license before distributing the project or accepting contributions.
