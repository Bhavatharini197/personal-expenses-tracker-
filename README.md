# Personal Expense Tracker (MERN)

A full-stack web app to record, view, edit, delete, search and filter daily expenses, with a dashboard that summarizes spending by category.

**Stack:** React (Vite) · Node.js · Express · MongoDB (Mongoose) · Axios

## Features
- Dashboard: total spent, number of transactions, highest expense, category breakdown, recent transactions
- Add, edit and delete expenses (with form validation and delete confirmation)
- Expense history with search by title and filters by category and date range
- Responsive layout for desktop and mobile

## REST API
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/expenses | Add a new expense |
| GET | /api/expenses | Get all expenses |
| GET | /api/expenses/:id | Get one expense |
| PUT | /api/expenses/:id | Update an expense |
| DELETE | /api/expenses/:id | Delete an expense |
| GET | /api/expenses/summary | Get calculated statistics |

## Run locally

### 1. Backend
```bash
cd backend
npm install
```
Create a `.env` file in `backend/` (see `.env.example`):
```
MONGO_URI=your_mongodb_connection_string
```
Start the server:
```bash
npx nodemon server.js
```
It runs on http://localhost:5000.

### 2. Frontend (new terminal)
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173.

## Screenshots
Add screenshots of the Dashboard, Add Expense, Expense History and Edit Expense pages here.

## Author
Your name
