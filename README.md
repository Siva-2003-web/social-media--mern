# Campus Connect - MERN Social Media Platform

## Project Overview

Campus Connect is a full-stack social media platform built with the MERN stack (MongoDB, Express.js, React.js, Node.js). It supports user and admin roles, real-time messaging, notifications, and a modern, responsive UI.

---

## Prerequisites

- Node.js (v20.x LTS recommended)
- npm (comes with Node.js)
- MongoDB (local or cloud instance)

---

## Installation & Setup

### 1. Clone the Repository

```
git clone <your-repo-url>
cd mern-social-media-master
```

### 2. Backend Setup

- Ensure you are in the project root directory.
- Install backend dependencies:

```
npm install
```

- Create a `.env` file in the root with the following content:

```
MONGO_URI=mongodb://localhost:27017/mern-social-dashboard
ACCESS_TOKEN_SECRET=youraccesstokensecret
REFRESH_TOKEN_SECRET=yourrefreshtokensecret
PORT=8080
```

- Start the backend server:

```
npm start
```

### 3. Frontend Setup

- Open a new terminal window.
- Navigate to the `client` folder:

```
cd client
```

- Install frontend dependencies:

```
npm install
```

- Start the frontend development server:

```
npm start
```

---

## Usage

- Frontend runs at: [http://localhost:3000](http://localhost:3000)
- Backend API runs at: [http://localhost:8080](http://localhost:8080)
- Register as a user or admin from the registration page.
- Admins have access to additional management features.

---

## Common Issues

- **Proxy errors:** Make sure the backend is running before starting the frontend.
- **Node.js errors:** Use Node.js v20.x LTS for best compatibility.
- **MongoDB connection errors:** Ensure MongoDB is running and the URI in `.env` is correct.

---

## Technologies Used

- MongoDB, Express.js, React.js, Node.js
- Redux, Socket.io, JWT, bcrypt

---

## License

This project is licensed under the MIT License.
