MERN Wishlist App

A full-stack Wishlist application built with MongoDB, Express, React, and Node.js.
This app allows users to create, manage, share, and collaborate on wishlists, track item priorities and prices, and visualize analytics for wishlist spending.

Features
✅ Core Features

User Authentication (Signup/Login) with JWT

Create and manage multiple wishlists

Add items with priority, price, links

Mark items as purchased

Search, filter, and sort wishlist items

Dark/Light Mode toggle

✅ Advanced Features

Wishlist Sharing (Public / Private)

Share a wishlist via a public URL

Toggle visibility: Private / Public

Public view is read-only

Collaborative Wishlists (Multi-User)

Invite other users by email

Role-based access: Owner / Editor / Viewer

Track who added or edited items

Analytics Dashboard

Visual insights into wishlist spending and habits

Total wishlist value, purchased vs pending items

Monthly spending charts, category-wise breakdown

Demo Screenshot


Replace with your own screenshot of the app

Tech Stack

Frontend: React, Tailwind CSS, Chart.js

Backend: Node.js, Express

Database: MongoDB (local or Atlas)

Authentication: JWT

Deployment Ready: Can be hosted on Vercel/Netlify + Heroku/MongoDB Atlas

Prerequisites

Node.js: Download Here

MongoDB: Local or MongoDB Atlas account

Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/<your-username>/mern-wishlist-app.git
cd mern-wishlist-app

2️⃣ Backend Setup
cd server
npm install

Configure Environment Variables

Create a .env file in server/:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/wishlist_db
JWT_SECRET=supersecretkey_dev_only


For MongoDB Atlas, replace MONGO_URI with your connection string.

Start Backend
npm run dev

3️⃣ Frontend Setup
cd client
npm install
npm run dev


Open your browser: http://localhost:5173 (Vite default)

Frontend communicates with backend on http://localhost:5000

Folder Structure
mern-wishlist-app/
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   ├── .env
│   └── server.js
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── index.js
│   └── vite.config.js
│
└── README.md
