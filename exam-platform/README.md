# Exam Platform

The frontend and backend are in one project. The backend serves the built React app and the API from one URL.

## Run locally

Use Node.js 22.12 or newer. From this folder run:

```sh
npm run install:all
npm run build
```

Create `backend/.env` with the values for your MongoDB and other services. Set `PORT=3000`, `CLIENT_URL=http://localhost:3000` and `FORNTEND_URL=http://localhost:3000`. Leave `VITE_SERVER` unset for the combined build.

```sh
npm start
```

Open http://localhost:3000.

## Deploy on Render

Push this folder to one Git repository. Create a Render Web Service using the repository and its root directory.

* Runtime: Node
* Build command: `npm run install:all && npm run build`
* Start command: `npm start`

Set the backend environment variables in Render. The code reads `MONGO_URL`, `NODE_ENV`, `JWT_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `CLIENT_URL`, `FORNTEND_URL`, `SMTP_MAIL`, `SMTP_PASSWORD`, `GEMINI_API_KEY`, `MODEL_NAME`, `EMAILJS_PRIVATE_KEY`, `EMAILJS_PUBLIC_KEY`, `EMAILJS_SERVICE_ID` and `EMAILJS_TEMPLATE_ID`. Use the deployed service URL for both `CLIENT_URL` and `FORNTEND_URL`. The spelling `FORNTEND_URL` matches the source. Render provides `PORT`.

The frontend uses the same origin by default, so no `VITE_SERVER` value is needed for this deployment. Open the service URL for the website or `/ping` for the backend response.
