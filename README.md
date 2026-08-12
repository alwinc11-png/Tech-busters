# RentalHub

RentalHub is a complete India-focused equipment rental marketplace connecting customers, equipment owners, and administrators.

## Features

- Customer, Owner, and Admin roles
- JWT authentication and role-based access
- Equipment listings with images, pricing, and availability
- Search, filters, sort, and category browsing
- Booking workflow with server-side availability and double-booking prevention
- Reviews and ratings after completed rentals
- Admin platform analytics and category management
- Email notifications via Nodemailer
- MongoDB Atlas-ready with Cloudinary image upload

## Technology Stack

- Frontend: React, Vite, Tailwind CSS, React Router
- Backend: Node.js, Express, MongoDB, Mongoose
- Authentication: JWT, bcrypt
- Image storage: Cloudinary
- Email: Nodemailer

## Installation

1. Clone the repository

```bash
cd rental
```

2. Install backend dependencies

```bash
cd backend
npm install
```

3. Install frontend dependencies

```bash
cd ../frontend
npm install
```

## Environment

Create `backend/.env` from `.env.example` and configure:

- `MONGO_URI`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`
- `CLIENT_URL`

## Running Locally

### Backend

```bash
cd backend
npm run dev
```

### Frontend

```bash
cd frontend
npm run dev
```

## Seed Data

```bash
cd backend
npm run seed
```

## API Endpoints

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/equipment`
- `GET /api/equipment/:id`
- `POST /api/equipment` (OWNER)
- `PUT /api/equipment/:id` (OWNER/ADMIN)
- `DELETE /api/equipment/:id` (OWNER/ADMIN)
- `GET /api/categories`
- `POST /api/bookings` (CUSTOMER)
- `GET /api/bookings`
- `PUT /api/bookings/:id/status`
- `POST /api/reviews` (CUSTOMER)
- `GET /api/reviews/equipment/:id`
- `GET /api/analytics/admin` (ADMIN)

## Deployment

- Frontend: Vercel
- Backend: Render / Railway
- Database: MongoDB Atlas
- Images: Cloudinary

Ensure `CLIENT_URL` matches your deployed frontend URL.

## Frontend Environment

Create `frontend/.env` with:

```env
VITE_API_URL=http://localhost:5000/api
```
