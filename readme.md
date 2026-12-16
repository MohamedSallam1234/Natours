<p align="center">
  <img src="public/img/logo-green-round.png" alt="Natours" width="120">
</p>

# Natours

A tour booking web app with Stripe payments, user accounts and a REST API. Built with Node.js, Express, MongoDB and Pug.

<!-- Screenshot: add a picture or GIF of the tour overview and tour page here -->
<!-- ![Natours tour page](docs/screenshot.png) -->

## Features

- Accounts: sign up, log in, log out, forgot and reset password by email, update profile and photo.
- Roles: user, guide, lead guide and admin. Routes are protected with JWT and role checks.
- Tours: create, update and delete (admin and lead guide), with image upload and resizing.
- Maps and geo queries: tour locations on a Mapbox map, tours within a radius, distances from a point.
- Stats: tour stats and a monthly plan built with MongoDB aggregation.
- Reviews: users can review tours, with ratings averaged on each tour.
- Bookings: pay with Stripe Checkout. A Stripe webhook creates the booking, and users see their tours on "My tours".
- Security: helmet, rate limiting, NoSQL injection and XSS cleaning, and parameter pollution protection.

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB |
| Views | Pug templates, Parcel for the front-end bundle |
| Auth | JSON Web Tokens in cookies, bcrypt |
| Payments | Stripe Checkout and webhooks |
| Email | Nodemailer (Mailtrap in dev, SendGrid in production) |
| Images | Multer and Sharp |
| Maps | Mapbox |

## API

Main resources under `/api/v1`:

- `/tours` with `/top-5-cheap`, `/tour-stats`, `/monthly-plan/:year`, `/tours-within/:distance/center/:latlng/unit/:unit` and `/distances/:latlng/unit/:unit`
- `/users` with `/signup`, `/login`, `/forgotPassword`, `/resetPassword/:token`, `/me`
- `/reviews` and nested `/tours/:tourId/reviews`
- `/bookings` with `/checkout-session/:tourId`

A Postman collection is included: `natours-postman-collection.json`.

## Run it locally

The project targets Node.js 10 (see `package.json`).

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `config.env` file in the project root:

   ```
   NODE_ENV=development
   PORT=3000
   DATABASE=<your MongoDB connection string with <PASSWORD>>
   DATABASE_PASSWORD=<your MongoDB password>
   JWT_SECRET=<a long random string>
   JWT_EXPIRES_IN=90d
   JWT_COOKIE_EXPIRES_IN=90
   EMAIL_HOST=smtp.mailtrap.io
   EMAIL_PORT=2525
   EMAIL_USERNAME=<mailtrap user>
   EMAIL_PASSWORD=<mailtrap password>
   EMAIL_FROM=<your email>
   SENDGRID_USERNAME=apikey
   SENDGRID_PASSWORD=<sendgrid key>
   STRIPE_SECRET_KEY=<stripe test secret key>
   STRIPE_WEBHOOK_SECRET=<stripe webhook secret>
   ```

3. Load the sample tours, users and reviews:

   ```bash
   node dev-data/data/import-dev-data.js --import
   ```

4. Build the front-end bundle and start the server:

   ```bash
   npm run build:js
   npm run dev
   ```

   The app runs on http://127.0.0.1:3000.
