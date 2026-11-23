# Shelflyst API

REST API for [Shelflyst](https://shelflyst-frontend.vercel.app), a personal book-collection app.
The React frontend is in [shelflyst-frontend](https://github.com/smibrahimali1423/shelflyst-frontend).

## Tech

Node.js, Express, MongoDB (Mongoose), JWT authentication, bcrypt password hashing and
express-validator for request validation.

## Endpoints

All routes are under `/api`. Routes marked 🔒 need an `auth-token` header containing the JWT
returned by `createuser` or `login`.

| Method | Path | What it does |
|---|---|---|
| `POST` | `/auth/createuser` | Register (name, email, password); returns a JWT |
| `POST` | `/auth/login` | Log in with email and password; returns a JWT |
| `POST` | `/auth/getuser` 🔒 | Get the signed-in user's details |
| `DELETE` | `/auth/deleteuser` 🔒 | Delete the signed-in user's account |
| `GET` | `/bookdetails/getallbooks` 🔒 | List the user's saved books |
| `POST` | `/bookdetails/addbook` 🔒 | Save a book (Google Books volume) to the user's shelf |
| `DELETE` | `/bookdetails/deletebook/:id` 🔒 | Remove one book from the shelf |
| `DELETE` | `/bookdetails/deleteallbooks` 🔒 | Clear the shelf |
| `GET` | `/bookdetails/getcommonbooks` | List books on the community shelf |
| `POST` | `/bookdetails/addcommonbook` 🔒 | Share a book to the community shelf |

Passwords are hashed with bcrypt before they are stored; inputs are validated with
express-validator and invalid requests get a `400` with the list of errors.

## Running locally

```bash
cd backend
npm install
cp .env.example .env    # then fill in the values
npm run dev             # or: npm start
```

The API listens on `PORT` (default 4000).

| Variable | Meaning |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign tokens |
| `PORT` | Port to listen on |
