# 🚀 Connectivity Assignment: CORS & Vite Proxy

> Configuring secure cross-origin communication between an Express backend and a React frontend in a full-stack environment.

[![Status](https://img.shields.io/badge/Status-Complete-brightgreen)]()
[![License](https://img.shields.io/badge/License-MIT-blue)]()

This project demonstrates how to solve the browser's **Same-Origin Policy** restrictions by configuring industry-standard communication patterns: **CORS** in the backend and a **Vite Proxy** in the frontend.

## 🎯 Assignment Objectives

By completing this assignment, I have demonstrated that I can:
- Understand why browsers block cross-origin requests.
- Configure **CORS** middleware correctly in an Express server.
- Use **Vite Proxy** for development-time API calls.
- Verify frontend–backend connectivity using a working UI.

---

## ⚡ Task 1: Backend – CORS Configuration

**Problem**: Browsers block direct communication from one port (5173) to another (5000) for security.
**Solution**: Applied `cors` middleware to the Express server.

### Implementation Details:
- **Environment Variable**: Added `CLIENT_URL=http://localhost:5173` to `server/.env`.
- **Dynamic Configuration**:
  ```javascript
  app.use(cors({
    origin: process.env.CLIENT_URL,
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    credentials: true
  }));
  ```

---

## ⚡ Task 2: Frontend – Vite Proxy Configuration

**Problem**: Hardcoding full URLs in the frontend is fragile and causes CORS issues in production.
**Solution**: Configured Vite as a proxy server during development.

### Implementation Details:
- **`vite.config.js`**:
  ```javascript
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
      },
    },
  }
  ```
- **Relative API paths**: Used paths like `/api/health` instead of `http://localhost:5000/api/health` in the frontend code.

---

## ⚡ Task 3: Connectivity Test Verification

I created a custom component, `<ConnectionTest />`, to verify that communication is working correctly.

### Features:
- Triggers a real-time health check on the backend.
- Displays **Success/Error** messages clearly based on backend response.
- Shows dynamic data (timestamp, server status) upon successful connectivity.

---

## 🛠️ Project Structure

```
Connectivity CORS & Vite Proxy/
├── 📂 server/                      # 🚀 Express Backend
│   ├── 📂 config/                  # Database config
│   ├── 📂 controllers/             # Business logic
│   ├── 📂 routes/                  # API endpoints
│   ├── index.js                    # Server entry point + CORS configuration
│   └── .env                        # Port and CLIENT_URL settings
├── 📂 client/                      # ⚛️ React Frontend
│   ├── 📂 src/
│   │   ├── 📂 components/
│   │   │   └── ConnectionTest.jsx  # Connectivity Verification UI
│   │   ├── App.jsx                 # App entry with Test component
│   │   └── main.jsx
│   └── vite.config.js              # Vite Proxy configuration
└── README.md                       # This documentation
```

---

## ▶️ How to Run Locally

### 1. Prerequisites
- Node.js installed
- MongoDB running (Local or Atlas)

### 2. Configure Environment
Create a `.env` in `server/`:
```env
PORT=5000
MONGODB_URI=your_mongodb_uri
CLIENT_URL=http://localhost:5173
```

### 3. Start Backend
```bash
cd server
npm install
npm run dev
```

### 4. Start Frontend
```bash
cd client
npm install
npm run dev
```

Visit `http://localhost:5173` to view the **Success** message!

---

## 🎬 Video Demonstration Guide

The recorded 3–5 minute video explains:
1. **The connectivity problem** (CORS issue).
2. **Backend CORS configuration** via environment variables.
3. **Vite proxy configuration** in `vite.config.js`.
4. **Live demo** of the frontend-backend communication using the `ConnectionTest` component.

---

## 📋 Assignment Completion Checklist
- [x] Configure CORS middleware in Express
- [x] Use environment variable for allowed origin
- [x] Configure Vite proxy in `vite.config.js`
- [x] Use relative API paths in frontend
- [x] Create and use `ConnectionTest` component
- [x] Verify connectivity works between both servers
- [x] Create feature branch and raise Pull Request
- [x] Record Video Explanation

---

**Author:** [Markose M](https://github.com/MarkoseM131)  
**Last Updated:** March 11, 2026
