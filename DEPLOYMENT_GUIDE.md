# Deployment Guide

## Backend Deployment on Render

1. Create a new Web Service on Render.
2. Connect your GitHub repository.
3. Select the `backend` folder as the root directory if Render asks.
4. Build command:

```bash
npm install
```

5. Start command:

```bash
npm start
```

6. Add environment variables:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secure_secret_key
CLIENT_URL=https://your-frontend-domain.vercel.app
PORT=5000
```

7. Deploy and copy the backend live URL.

## Frontend Deployment on Vercel

1. Create a new Vercel project.
2. Select the `frontend` folder as the root directory.
3. Build command:

```bash
npm run build
```

4. Output directory:

```bash
dist
```

5. Add environment variable:

```env
VITE_API_BASE_URL=https://your-backend-url.onrender.com/api
```

6. Deploy and test the live app.

## Important

After frontend deployment, update backend `CLIENT_URL` to the final frontend URL so CORS works correctly.
