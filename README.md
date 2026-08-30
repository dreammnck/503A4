# VacQ — Assignment 4

Basic REST API for the VacQ hospital vaccine booking service
(2110503 Software Development Practice, Chapter 06: REST API, JSON, Postman).

## Endpoints

Base path: `/api/v1/hospitals`

| Method | Route | Controller | Status |
| --- | --- | --- | --- |
| GET | `/api/v1/hospitals` | `getHospitals` | 200 |
| GET | `/api/v1/hospitals/:id` | `getHospital` | 200 |
| POST | `/api/v1/hospitals` | `createHospital` | 200 |
| PUT | `/api/v1/hospitals/:id` | `updateHospital` | 200 |
| DELETE | `/api/v1/hospitals/:id` | `deleteHospital` | 200 |

## Run

```
npm install
npm run dev     # development (nodemon)
npm start       # production
```

Create `config/config.env` before running:

```
PORT=5000
NODE_ENV=development
```

On macOS, port 5000 is used by AirPlay Receiver — use `PORT=5003` locally
(or turn AirPlay Receiver off in System Settings → General → AirDrop & Handoff).
