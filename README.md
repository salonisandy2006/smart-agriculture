# 🌿 Smart Agriculture — Sensor Backend API

Express + MongoDB REST API for ingesting and querying IoT sensor telemetry from agricultural field devices.

---

## 📁 Project Structure

```
smart-agri-macro-project/
├── server.js                        # Entry point (starts HTTP server)
├── src/
│   ├── app.js                       # Express app (middleware + routes)
│   ├── config/
│   │   └── db.js                    # MongoDB connection
│   ├── models/
│   │   └── SensorReading.js         # Mongoose schema & model
│   ├── controllers/
│   │   └── sensorReadingController.js
│   ├── routes/
│   │   └── sensorReadingRoutes.js   # Express router
│   ├── middleware/
│   │   ├── validate.js              # express-validator rules
│   │   └── errorHandler.js         # Global error handling
│   └── scripts/
│       └── seed.js                  # Sample data seeder
├── .env                             # Local environment variables
├── .env.example                     # Template for env vars
└── package.json
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js ≥ 18
- MongoDB running locally **or** a MongoDB Atlas URI

### 1. Copy environment file

```bash
cp .env.example .env
# Edit MONGO_URI if using Atlas
```

### 2. Install dependencies

```bash
npm install
```

### 3. (Optional) Seed sample data

```bash
npm run seed
```

### 4. Start development server

```bash
npm run dev      # with hot-reload (nodemon)
# or
npm start        # production start
```

Server runs at **http://localhost:5000**

---

## 📡 API Endpoints

Base URL: `http://localhost:5000/api/v1`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `POST` | `/readings` | Ingest a new sensor reading |
| `GET` | `/readings` | List readings (filterable, paginated) |
| `GET` | `/readings/:id` | Get a single reading by ID |
| `GET` | `/readings/device/:deviceId/latest` | Latest reading for a device |
| `DELETE` | `/readings/:id` | Delete a reading |

### Query Parameters (GET /readings)

| Param | Type | Description |
|-------|------|-------------|
| `deviceId` | string | Filter by device ID |
| `from` | ISO8601 | Lower date bound |
| `to` | ISO8601 | Upper date bound |
| `page` | number | Page number (default: 1) |
| `limit` | number | Results per page (default: 50, max: 500) |

---

## 📦 POST /readings — Payload Example

```json
{
  "deviceId": "SENSOR-001",
  "location": "Field A — North Plot",
  "temperature":    { "value": 28.5 },
  "humidity":       { "value": 72.3 },
  "soilMoisture":   { "value": 45.1 },
  "soilPH":         { "value": 6.8 },
  "lightIntensity": { "value": 12400 },
  "co2Level":       { "value": 412 },
  "rainfall":       { "value": 0.0 },
  "windSpeed":      { "value": 2.1 },
  "recordedAt": "2024-10-23T18:00:00.000Z"
}
```

---

## 🛡️ Tech Stack

| Package | Purpose |
|---------|---------|
| `express` | HTTP framework |
| `mongoose` | MongoDB ODM |
| `dotenv` | Environment variable loading |
| `cors` | Cross-Origin Resource Sharing |
| `helmet` | Security headers |
| `morgan` | HTTP request logging |
| `express-validator` | Request validation |
| `nodemon` *(dev)* | Hot-reload development server |
