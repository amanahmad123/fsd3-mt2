# Campus Facility Complaint Management System

Full Stack Development MT2 practical project built with React (Vite), Node.js, Express, MongoDB and Mongoose.

## 🚀 Live Deployment

| Component | Status | URL |
|---|---|---|
| Frontend | Deployed | [Open Frontend](https://frontend-iota-henna-33.vercel.app/) |
| Backend | Deployed – Troubleshooting | [Open Backend](https://backend-pink-chi-28.vercel.app/) |

## Features

- Submit campus facility complaints; new records default to `Pending`.
- List, search by roll number, filter by category/status, view details, update status and delete complaints.
- Dashboard counts for total, pending, in-progress and resolved complaints.
- Mongoose validation and automatic `createdAt` / `updatedAt` timestamps.

## Technology Stack

- Frontend: React.js + Vite
- Backend: Node.js + Express.js
- Database: MongoDB Atlas
- ODM: Mongoose
- Deployment: Vercel
- Version Control: Git + GitHub

## Prerequisites

- Node.js 18 or newer and npm
- MongoDB Atlas account or local MongoDB instance

## 1. Configure the Backend

```bash
cd backend
npm install
```

Copy `.env.example` to `.env` and configure your MongoDB connection string.

Example `.env`:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
CLIENT_URL=http://localhost:7239
```

Start the API:

```bash
npm run dev
```

The backend runs at:

`http://localhost:5000`

## 2. Configure the Frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
```

Configure `frontend/.env` if necessary.

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the URL printed by Vite, usually:

`http://localhost:7239`

## 3. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/complaints` | Create a complaint |
| GET | `/api/complaints` | List complaints |
| GET | `/api/complaints/:id` | Get complaint details |
| PUT | `/api/complaints/:id` | Update complaint fields/status |
| DELETE | `/api/complaints/:id` | Delete a complaint |
| GET | `/api/dashboard` | Return complaint statistics |

## 4. Deployment Configuration

### Frontend

Live URL:

https://frontend-iota-henna-33.vercel.app/

### Backend

Live URL:

https://backend-pink-chi-28.vercel.app/

Backend environment variables:

```env
MONGODB_URI=your_mongodb_connection_string
CLIENT_URL=https://frontend-iota-henna-33.vercel.app
```

Vercel manages the backend execution environment and does not require the local `PORT=5000` setting.

## 5. Known Issues

### Backend HTTP 500 Error

The backend deployment currently shows:

```text
500 - FUNCTION INVOCATION FAILED
```

Although Vercel reports that deployment is Ready, the backend is still undergoing troubleshooting.

Possible causes under investigation:

- Backend serverless function configuration.
- MongoDB database connection.
- Missing environment variables.
- Express.js serverless compatibility.
- API routing configuration.

### Current Progress

- [x] Frontend deployed on Vercel.
- [x] Backend deployment completed.
- [x] GitHub repository connected to Vercel.
- [ ] Backend runtime error investigation.
- [ ] MongoDB connection verification.
- [ ] Frontend-backend API integration testing.
- [ ] Complete end-to-end testing.

**Note:** Backend troubleshooting is in progress. Deployment completion does not yet confirm that all backend API endpoints are operational.

## 6. GitHub Submission

Run these commands from the project root:

```bash
git add .
git commit -m "Update project documentation"
git push origin main
```

Do not commit `.env`, database credentials or `node_modules`.

## 7. Important Note About the Examination PDF

The functional requirements describe a Campus Facility Complaint Management System and specify complaint APIs.

The evaluation table separately mentions:

- Event REST APIs.
- Student Registration REST APIs.

The final submission paragraph says Campus Event Registration System.

These labels conflict with the main problem statement. This implementation follows the detailed complaint-management requirements. Confirm with your instructor whether additional event/student-registration APIs are expected.