# CampusConnect

**A real-time campus community and peer-to-peer assistance platform built with the MERN stack.**

CampusConnect helps students find and connect with fellow campus members who are available to help bring everyday items, such as food, stationery, or essentials. Students can share their availability, location and items they can bring, discover other users, and coordinate through real-time private messaging.

## Features

- **User Authentication:** Register and log in using JWT-based authentication, with passwords hashed using bcrypt.
- **Campus Directory:** Discover fellow students and filter by availability.
- **Search:** Find users by name, location, or items they can bring.
- **User Profiles:** Update your location, availability, status message and list of items you can bring.
- **Real-Time Chat:** Send and receive one-to-one messages using Socket.IO.
- **Online Presence:** See which users are currently online.
- **Typing Indicators:** View typing activity during conversations.
- **Conversation History:** Retrieve saved messages and recent conversations from MongoDB.
- **Protected Routes:** Restrict access to authenticated users in the frontend and REST API.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React.js, React Router, CSS, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Real-time communication | Socket.IO, Socket.IO Client |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| State management | React Context API |
| Development tools | npm, Nodemon, Git |

## Architecture

```mermaid
flowchart LR
    A[React Client] <-->|REST API / Axios| B[Express Server]
    A <-->|Socket.IO events| C[Socket.IO Server]
    B <-->|Mongoose| D[(MongoDB)]
    C <-->|Mongoose| D
```

The frontend handles the user interface, routes and application state. The Express backend handles authentication, student profiles and chat history through REST APIs. Socket.IO handles live messaging, online presence and typing events, while MongoDB stores users and messages.

## Project Structure

```text
CampusConnect/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── context/          # Authentication and socket state
│   │   ├── pages/            # Login, register, home, chat and profile
│   │   ├── utils/api.js       # Axios API configuration
│   │   ├── App.jsx
│   │   └── index.js
│   └── package.json
├── server/
│   ├── controllers/          # Business logic
│   ├── middleware/           # Authentication middleware
│   ├── models/               # User and message schemas
│   ├── routes/               # REST API routes
│   ├── socket/socket.js      # Real-time event handlers
│   ├── index.js              # Server entry point
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (a recent LTS version)
- npm
- MongoDB (local installation or MongoDB Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/aryandadhich24/CampusConnect.git
cd CampusConnect
```

### 2. Configure and start the backend

```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/campusconnect
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:3000
```

For MongoDB Atlas, replace `MONGO_URI` with your own connection string. Keep the `.env` file private and never commit credentials.

Start the development server:

```bash
npm run dev
```

The backend runs at `http://localhost:5000`. You can also use `npm start` to run it without Nodemon.

### 3. Start the frontend

Open a separate terminal from the project root:

```bash
cd client
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The API and Socket.IO URLs currently point to localhost:5000 in `client/src/utils/api.js` and `client/src/context/SocketContext.jsx`. Update both when deploying to a different backend URL.

## REST API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Server health check |
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Get the current user |
| GET | `/api/users` | List available users |
| GET | `/api/users/all` | List other registered users |
| GET | `/api/users/:id` | Retrieve a user profile |
| PUT | `/api/users/profile` | Update the current user's profile |
| GET | `/api/chat/conversations` | Retrieve recent conversations |
| GET | `/api/chat/:userId` | Retrieve messages with a user |

All routes except registration, login and the health check require authentication. Send the JWT using the `Authorization: Bearer <token>` header.

## How Real-Time Messaging Works

1. A logged-in client connects to the Socket.IO server and announces its online status.
2. The client emits a message event with the sender, receiver and message content.
3. The backend saves the message in MongoDB.
4. Socket.IO delivers the message to the recipient if they are online and acknowledges it to the sender.
5. Saved conversation history is available through the chat API.

## Future Improvements

- Authenticate socket connections and derive sender identity from the authenticated session.
- Add campus email verification.
- Add message pagination, unread counts and delivery/read receipts.
- Introduce push notifications and more advanced discovery filters.
- Move frontend server URLs into environment-based configuration for deployment.

## Contributor

- [Aryan Dadhich](https://github.com/aryandadhich24)
