# Festro · Event management

A React and Express project for publishing events, registering attendees and viewing bookings. The backend uses MongoDB through Mongoose.

## Start a local demo

Use Node.js 22.12+ and a local MongoDB instance. Copy [backend/.env.example](backend/.env.example) to `backend/.env`. Generate a local secret with `node -p "require('node:crypto').randomBytes(32).toString('hex')"` and put the output in JWT_SECRET. Keep the populated file private.

In one terminal run the API.

```sh
cd backend
npm ci
npm start
```

Wait for the MongoDB connection message. The root route at http://localhost:5000 confirms the process is running even if the database is offline. Check http://localhost:5000/api/events separately to exercise a database read.

In a second terminal run the web client.

```sh
cd frontend
npm ci
npm run dev -- --port 5173 --strictPort
```

Open http://localhost:5173. The API allows credentials from that exact origin. Google login needs a client ID. Email delivery needs mail credentials and the contact flow uses an administrator address.

## Trace a booking

1. [Event routes](backend/routes/events.js) expose listings and organizer operations.
2. [Authentication](backend/routes/auth.js) handles signup, login and session checks.
3. [Booking routes](backend/routes/bookings.js) handle reservations, attendee history and ticket email.
4. [Booking schema](backend/models/Booking.js) defines the stored record.

Use disposable data locally. The project includes development routes and in-memory sessions. Review those before any public deployment.
