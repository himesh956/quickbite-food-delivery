# QuickBite - Full-Stack Food Delivery Platform (MERN)

A full-stack food ordering web application built with MongoDB, Express.js, React.js, and Node.js.

## Project Structure
- `client/` - Customer-facing React (Vite) storefront
- `admin-panel/` - Admin dashboard for managing menu items and orders
- `server/` - Node.js & Express REST API with MongoDB & JWT Auth

## Features
- User authentication (JWT + bcrypt)
- Interactive menu filtering & cart management
- Order placement & status tracking
- Dedicated Admin Panel for CRUD operations on food items and orders

## Local Setup
1. **Server:** `cd server && npm install && npm run server` (add `.env` with `MONGO_URI` and `JWT_SECRET`)
2. **Client:** `cd client && npm install && npm run dev`
3. **Admin Panel:** `cd admin-panel && npm install && npm run dev`
