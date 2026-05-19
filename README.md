# FitTrack Pro - MERN Fitness Tracking Application

FitTrack Pro is a complete MERN Stack fitness tracking web application built for a Web Design and Development course project. It includes user authentication, workout tracking, diet logging, goals management, visual analytics, MongoDB database integration, and a responsive Bootstrap UI.

## Technology Stack

Frontend:
- React.js
- HTML5
- CSS3
- Bootstrap
- JavaScript
- Recharts
- Axios

Backend:
- Node.js
- Express.js
- JWT Authentication
- Bcrypt password hashing
- Express Validator

Database:
- MongoDB
- Mongoose

## Project Features

- User registration and login
- Secure JWT-based authentication
- Workout CRUD: add, view, edit, delete workouts
- Diet CRUD: add, view, edit, delete meals
- Goal CRUD: daily calorie target, weekly workout target, weight target
- Weight progress tracking
- Dashboard with real-time progress
- Charts for calories, weekly workouts, nutrition breakdown, and weight over time
- LocalStorage support for token/user session and temporary frontend persistence
- Fully responsive layout
- Clean MERN folder structure

## Folder Structure

```txt
fitness-tracker-mern/
  backend/
    config/
    controllers/
    middleware/
    models/
    routes/
    utils/
    server.js
    package.json
    .env.example
  frontend/
    src/
      api/
      components/
      context/
      pages/
      utils/
      App.jsx
      main.jsx
      styles.css
    package.json
    index.html
  README.md
  package.json
```

## How to Run Locally

### 1. Install Node.js
Download and install Node.js from the official Node.js website.

### 2. Open the project folder
Open terminal inside the main folder:

```bash
cd fitness-tracker-mern
```

### 3. Install all dependencies

```bash
npm run install-all
```

### 4. Create backend environment file
Go to the backend folder and create `.env` from `.env.example`:

```bash
cd backend
cp .env.example .env
```

On Windows, manually create a file named `.env` inside `backend` and copy the content from `.env.example`.

### 5. Add your MongoDB link
Inside `backend/.env`, replace the MongoDB URI with your own MongoDB Atlas connection string:

```env
MONGO_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/fitness_tracker_db?retryWrites=true&w=majority
JWT_SECRET=change_this_secret_key
PORT=5000
CLIENT_URL=http://localhost:5173
```

Important: Keep your real MongoDB password private. Do not upload `.env` publicly.

### 6. Run frontend and backend together
From the root folder:

```bash
npm run dev
```

Frontend will run on:

```txt
http://localhost:5173
```

Backend will run on:

```txt
http://localhost:5000
```

## Deployment Notes

Frontend can be deployed on Vercel or Netlify.
Backend can be deployed on Render, Railway, or Cyclic.
MongoDB should be hosted on MongoDB Atlas.

For frontend deployment, set this environment variable:

```env
VITE_API_BASE_URL=https://your-backend-url.com/api
```

For backend deployment, set these environment variables:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secure_secret
CLIENT_URL=https://your-frontend-url.com
PORT=5000
```

## Default Use Flow

1. Register a new account.
2. Add workouts from the Workouts tab.
3. Add meals from the Diet tab.
4. Set daily calorie, weekly workout, and weight goals from the Goals tab.
5. Track weight entries.
6. View analytics in the Dashboard and Analytics tabs.

## Course Requirements Covered

- React.js frontend
- Bootstrap responsive UI
- Node.js and Express.js backend
- MongoDB database
- Mongoose schema modeling
- RESTful API routes
- CRUD operations
- Authentication and authorization
- Middleware
- Input validation
- Error handling
- Deployment-ready structure
