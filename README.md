# NIGAHBAAN - Elderly Care Management System

NIGAHBAAN is a full-stack elderly care management system designed to support elderly patients, caregivers, doctors, nurses, and administrators through one connected platform. The system provides role-based dashboards, appointment management, health/vitals monitoring, SOS alert support, admin approval workflows, and chatbot assistance.

## Features

- Role-based access for patients, caregivers, doctors, nurses, and admins
- User registration and admin approval workflow
- JWT-based login and protected routes
- Doctor and nurse appointment booking
- Appointment request approval and status tracking
- Patient vitals and health history management
- Elderly-friendly patient and family dashboard screens
- SOS and alert support with Socket.IO-based real-time alert enhancement
- Contact message management for admins
- Chatbot support with rule-based responses and optional Anthropic API integration
- Password hashing using bcrypt
- MongoDB database integration using Mongoose

## Tech Stack

**Frontend**

- React 18
- JavaScript
- React Router
- Axios
- Recharts
- Socket.IO Client

**Backend**

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt.js
- Socket.IO
- Multer
- dotenv
- CORS

## Project Structure

```text
FYP - Copy/
├── public/                 # Static frontend files
├── src/                    # React frontend source code
│   ├── components/         # Reusable UI components
│   ├── pages/              # Website pages and dashboards
│   ├── services/           # Axios API client
│   └── utils/              # Utility/helper files
├── backend/                # Node.js/Express backend
│   ├── config/             # MongoDB connection
│   ├── controllers/        # Backend feature logic
│   ├── middleware/         # Authentication and authorization middleware
│   ├── models/             # Mongoose database schemas
│   ├── routes/             # API route definitions
│   └── server.js           # Backend entry point
├── mobile/                 # Mobile app files
├── package.json            # Frontend dependencies and scripts
└── README.md               # Project documentation
```

## How It Works

The React frontend sends API requests to the Express backend using Axios. The backend receives the request through API routes, checks authentication where needed using JWT middleware, runs controller logic, and reads or writes data in MongoDB through Mongoose models. The backend then sends a JSON response back to the frontend, and the React UI updates accordingly.

```text
React Frontend
→ Axios API Request
→ Express Backend
→ Routes
→ Middleware
→ Controllers
→ Mongoose Models
→ MongoDB
→ JSON Response
→ React UI Update
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Rabia-Haidar/FYP-2.git
cd FYP-2/"FYP - Copy"
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Install backend dependencies

```bash
cd backend
npm install
```

## Environment Variables

Create a `.env` file inside the `backend` folder.

Example:

```env
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=your-jwt-secret
PORT=5000
ANTHROPIC_API_KEY=your-anthropic-api-key
ADMIN_EMAILS=admin@example.com
```

`ANTHROPIC_API_KEY` is optional. If it is not configured, the chatbot can still use rule-based responses.

## Running the Project

### Start the backend

From the `backend` folder:

```bash
npm start
```

Backend usually runs on:

```text
http://localhost:5000
```

### Start the frontend

From the main project folder:

```bash
npm start
```

Frontend usually runs on:

```text
http://localhost:3000
```

## Main API Areas

- Authentication and user management
- Admin registration approval
- Appointment booking and management
- Health/vitals records
- Alerts and SOS support
- Contact messages
- Chatbot responses
- Plans/services

## Security

- Passwords for real registered users are hashed using bcrypt before being stored in MongoDB.
- JWT tokens are used for session management and protected API access.
- Role-based authorization is used to restrict access to admin, doctor, nurse, caregiver, and patient features.
- Sensitive values such as database connection strings and API keys are stored in environment variables.

## Author

**Rabia Haidar**

Final Year Project - Elderly Care Management System
