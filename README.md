# Property Portal API

The backend of a property portal for Siliguri, where owners list properties and visitors search them.

## Features

- Register, login and password reset by email
- Google and Facebook login with Passport.js
- Create and update property listings and owners
- Filter properties
- Image uploads with ImageKit

## Tech stack

Node.js, Express, MongoDB, Mongoose, JWT, Passport.js, ImageKit, Nodemailer

## Run it

Create a `.env` file with your own values for `PORT`, `NODE_ENV`, `CLIENT_URL`, `MONGODB_URL`, `JWT_SECRET`, `EMAIL_USER`, `EMAIL_PASS`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`, `FACEBOOK_CLIENT_ID`, `FACEBOOK_CLIENT_SECRET`, `FACEBOOK_CALLBACK_URL`, `IMAGEKIT_PUBLIC_KEY`, `IMAGEKIT_PRIVATE_KEY`, `IMAGEKIT_URL_ENDPOINT`, then:

```bash
npm install
node server.js
```

## Routes

- `/api/v1/auth`: accounts and login
- `/api/v1/property`: owners, listings and filters

## About

I built this while working at Falverra.
