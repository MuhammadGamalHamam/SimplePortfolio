# SimplePortfolio

> A simple portfolio site - home, about, contact and a users directory fetched from an API - built with React, React Router and Bootstrap 4.

![React](https://img.shields.io/badge/React-16.13.1-61DAFB)
![Router](https://img.shields.io/badge/React_Router-5.2.0-CA4245)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.5.0-7952B3)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A simple portfolio website built with React and Create React App. It has a home page, an about page, a contact page, and a users directory that fetches real user data from an API and shows each user's profile page.

## Features

- Home, About and Contact pages with a shared Header and Footer
- Users directory: fetches users from `https://reqres.in/api/users` and shows Bootstrap cards with each user's avatar and email
- User profile page: fetches `https://reqres.in/api/users/:id` and shows the avatar, first and last name, and email
- 404 page for unknown routes

## Tech stack

| Layer | Technology |
|---|---|
| Framework | React 16.13.1 + Create React App (`react-scripts` 3.4.1) |
| Routing | react-router-dom 5.2.0 (`BrowserRouter`, `Switch`, `Route`) |
| Styling | Bootstrap 4.5.0 (npm) |
| Data | axios 0.19.2 (reqres.in API) |
| Testing | @testing-library/jest-dom 4.2.4, @testing-library/react 9.5.0, @testing-library/user-event 7.2.1 |

## Getting started

```bash
git clone https://github.com/MuhammadGamalHamam/SimplePortfolio.git
cd SimplePortfolio
npm install
npm start
```

## Project structure

```
public/index.html        # CRA entry
src/index.js             # ReactDOM.render, Bootstrap CSS import
src/App.js               # Router: /, /contact, /users, /about, /userpage/:id, 404 fallback
src/Components/          # Header, Footer, Body, About, Contact, Users, UserPage, NotFoundPage
src/App.test.js          # Stock CRA test
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
