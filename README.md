# Metro Pulse

Metro Pulse is a Bangalore metro dashboard that shows station crowd levels, journey estimates, station status, and saved routes in a single UI. It is built with React on the frontend and Express on the backend.

---

## Table of Contents

- [About](#about)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Notes](#notes)
- [Contributing](#contributing)
- [License](#license)

---

## About

Metro commutes are unpredictable: delays, overcrowded platforms, and no reliable way to plan ahead. Metro Pulse helps commuters check crowd levels, compare stations, and plan routes before they travel.

---

## Screenshots

**Home - Top 10 Busiest Stations**
![Home Dashboard](screenshots/home.png)

**Journey Planner**
![Journey Planner](screenshots/planner.png)

**Station Status by Line**
![Station Status](screenshots/station-status.png)

**Favorite Routes**
![Favorites](screenshots/favorites.png)

**Favorite Saved Confirmation**
![Favorite Saved](screenshots/favorite-saved-confirmation.png)

**Statistics & Analytics**
![Stats](screenshots/stats.png)

**Register**
![Register](screenshots/register.png)

---

## Features

- Live traffic dashboard showing congestion levels across all stations
- Journey planner with crowd levels, fare estimate, and departure time
- Station status filtered by metro line: Purple, Green, and Yellow
- Save and manage favorite routes per user account
- Statistics page with hourly crowd charts and weekly delay trends
- User authentication: register, login, and logout
- Responsive layout that works on desktop and mobile

---

## Tech Stack

**Frontend**
| Technology | Purpose |
|---|---|
| React.js | UI component framework |
| CSS | Styling and layout |
| HTML5 | Markup |

**Backend**
| Technology | Purpose |
|---|---|
| Node.js | Runtime environment |
| Express.js | REST API |
| MongoDB | Database for persistent auth and route storage |
| Mongoose | MongoDB object modeling |

---

## Project Structure

```
Metro-Pulse/
├── backend/
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── package.json
│   ├── public/
│   └── src/
│       ├── App.js
│       └── App.css
├── screenshots/
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16 or above
- npm
- [MongoDB](https://www.mongodb.com/) if you want persistent auth, favorites, and journeys

---

### Installation

Clone the repository or download the source, then move into the project folder:

```bash
cd Metro-Pulse
```

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

---

### Environment Variables

Create a `.env` file inside the `backend/` folder:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

If `MONGODB_URI` is not set or MongoDB is unavailable, the app still loads station data and accepts auth in memory for local development. Persistence requires MongoDB.

---

### Running the App

Start the backend:

```bash
cd backend
npm start
```

The API will be running at `http://localhost:5000/api`.

In a separate terminal, start the frontend:

```bash
cd frontend
npm start
```

The app will open at `http://localhost:3000`.

---

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create a new user |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `GET` | `/api/auth/me` | Get the current user |
| `GET` | `/api/stations` | Get all metro stations |
| `GET` | `/api/stations/line/:line` | Get stations for one line |
| `GET` | `/api/favorites` | Get saved routes for the current user |
| `POST` | `/api/favorites` | Save a route as a favorite |
| `DELETE` | `/api/favorites/:routeId` | Delete a saved route |
| `GET` | `/api/journeys` | Get journey history for the current user |
| `POST` | `/api/journeys` | Save a journey prediction |

Base URL: `http://localhost:5000/api`

---

## Notes

- The frontend uses `REACT_APP_API_URL` when present, otherwise it falls back to `http://localhost:5000/api`.
- Station data is available even without MongoDB, but login, favorites, and journeys are only persistent when MongoDB is reachable.
- The `screenshots/` folder includes the current UI captures, including the favorite-save confirmation image.

---

## Contributing

Pull requests are welcome. If you want to work on something significant, open an issue first so we can discuss the approach.

1. Fork the repo
2. Create your branch — `git checkout -b feature/your-feature`
3. Commit your changes — `git commit -m 'Add your feature'`
4. Push — `git push origin feature/your-feature`
5. Open a pull request

---

## License

This project is open-source under the [MIT License](LICENSE).