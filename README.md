# SmartPark – Intelligent Parking Management System

A full-stack MERN application that simplifies parking discovery, slot booking, and parking management through a real-time interface.

## 🚀 Features

- User registration and login with JWT authentication.
- Search and discover nearby parking locations.
- View parking locations on an interactive map.
- Check parking slot availability.
- Book and cancel parking slots.
- QR-based booking information.
- Real-time parking updates using Socket.IO.
- Vehicle and booking management.
- Admin dashboard for managing parking lots, slots, users, and bookings.
- Payment management and notifications.

## 🛠️ Tech Stack

**Frontend**
- React.js
- Vite
- Tailwind CSS
- React Router
- Axios
- Leaflet

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Socket.IO

**Tools**
- Git and GitHub
- VS Code
- CodeZero AI
- MongoDB Atlas

## 📁 Project Structure

```text
SmartPark/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rushikeshade2005/SmartPark-Intelligent-Parking-Management-System.git

cd SmartPark-Intelligent-Parking-Management-System
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder using `.env.example` as a reference.

Configure your MongoDB connection, JWT secret, and other environment variables.

Start the backend:

```bash
npm run dev
```

Backend default port: `5000`

### 3. Frontend setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend default port: `5173`

## 🔐 Environment Variables

Configure the following variables in `backend/.env`:

- PORT
- NODE_ENV
- MONGODB_URI
- DB_NAME
- JWT_SECRET
- JWT_EXPIRE
- CLIENT_URL
- SMTP_HOST
- SMTP_PORT
- SMTP_USER
- SMTP_PASS
- FROM_EMAIL
- FROM_NAME

Never commit real credentials or `.env` files to GitHub.

## 🏗️ Production Build

```bash
cd frontend
npm run build
```

## 🧪 Testing

The frontend production build has been verified successfully.

Backend automated testing should be configured and executed before claiming automated test coverage.

## 👨‍💻 Developer

**Rushikesh Patil**

B.Tech – Artificial Intelligence and Data Science

GitHub: https://github.com/rushikeshade2005

## 📌 Project Repository

https://github.com/rushikeshade2005/SmartPark-Intelligent-Parking-Management-System
