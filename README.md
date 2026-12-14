# Messenger Server

A Node.js/Express backend for a real-time messaging application using Socket.io for WebSocket communication and MongoDB for data persistence.

## Project Structure

```
messenger-server/
├── controllers/        # Request handlers and business logic
├── models/             # Mongoose database models
├── routes/             # Express route definitions
├── .env                # Environment variables (do not commit secrets)
├── .gitignore
├── index.js            # Application entry point
├── package.json
├── package-lock.json
└── vercel.json         # Vercel deployment configuration
```

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Real-time:** Socket.io
- **Database:** MongoDB (via Mongoose)
- **Authentication:** bcrypt
- **Security:** CORS, dotenv
- **Deployment:** Vercel

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Shaim2373/messenger-server.git
   cd messenger-server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables in `.env` (inspect `index.js` and `controllers/` for required variables — TODO: do not commit secrets).

4. Start the development server:
   ```bash
   npm start
   ```

## Configuration Notes

- Environment variables should be set in `.env` (database URI, port, etc.).
- **Warning:** A `.env` file exists in the repository — ensure it is listed in `.gitignore` and does not contain committed secrets.
- The `vercel.json` file contains Vercel-specific deployment settings.
- Socket.io requires a persistent server connection; Vercel serverless may have limitations — inspect `vercel.json` for configuration.

## Limitations / Next Steps

- No test suite is currently configured (`npm test` is a placeholder).
- No API documentation is present.
- Inspect `controllers/` and `routes/` for available endpoints.
- Real-time messaging behavior depends on Socket.io configuration in `index.js`.
- Environment variable documentation is missing — inspect source or mark as TODO.
