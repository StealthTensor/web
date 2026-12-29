# web

A small practice project from June 2026: a sales dashboard behind a login, with a React front end, a Spring Boot backend and an Android wrapper.

<p align="center">
  <img src="docs/img/dashboard.webp" width="780" alt="A dashboard page with a dark side menu, three number cards, a sales chart from January to November and an empty box where a world map should go.">
  <br><sub>The real dashboard page with the sample numbers from the backend. I skipped the login for this picture.</sub>
</p>

## What it does

- **Login:** email and password, or Google, through Firebase (Google's login service).
- **Checked on the server:** the backend only answers if the login token from Firebase is valid.
- **Dashboard:** three number cards, a sales chart and a table of invoices.
- **Phone layout:** on a small screen the side menu folds away. The same page is wrapped as an Android app with Capacitor.

## How it works

- [`AuthContext.jsx`](frontend/src/context/AuthContext.jsx) keeps track of who is logged in, and [`App.jsx`](frontend/src/App.jsx) sends everyone else to the login page.
- [`Dashboard.jsx`](frontend/src/pages/Dashboard.jsx) sends the login token with its request and draws what comes back.
- [`DashboardController.java`](backend/src/main/java/com/example/demo/DashboardController.java) checks the token and returns the numbers.

## Run it

The front end needs Node. This opens the login page:

```bash
git clone https://github.com/StealthTensor/web.git
cd web/frontend
npm ci
npm run dev
```

To get past the login you need a Firebase project of your own and three changes:

1. Put your web settings in `frontend/src/config/firebase.js`.
2. Save your service account file as `backend/src/main/resources/serviceAccountKey.json`. The backend doesn't start without it.
3. Change the address in `frontend/src/pages/Dashboard.jsx` to `http://localhost:8080/api/dashboard`.

Then start the backend with Java 17 or newer and Maven: `cd backend && mvn spring-boot:run`.

## Limits

- All numbers and invoices are fixed sample data written in the controller. There is no database.
- The world map is an empty box, and the search field, the filter button and the other menu items do nothing.
- The hosted backend is switched off, so the dashboard can't load its data online.
- I built both parts again for this page, but did not test the login or the Android app again.
