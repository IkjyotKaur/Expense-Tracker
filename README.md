# Expense Tracker

## Repository

**Real-Time Expense Management & Financial Tracking System**

### Repository

GitHub Repository

```bash
git clone https://github.com/IkjyotKaur/Expense-Tracker.git
cd ExpenseTracker
```

A full-stack expense management application that helps users track daily expenses, manage bank accounts, analyze spending patterns, and maintain financial records with real-time updates and secure authentication.

---

## Tech Stack

| Layer             | Technologies            |
| ----------------- | ----------------------- |
| Frontend          | HTML5, CSS3, JavaScript |
| Backend           | Node.js, Express.js     |
| Database          | SQLite, Sequelize ORM   |
| Authentication    | JWT, bcrypt.js          |
| Real-Time Updates | Socket.IO               |
| File Processing   | Multer, XLSX            |
| Security          | CORS, dotenv            |

---

## Project Structure

```text
ExpenseTracker/
│
├── frontend/
│   ├── index.html
│   ├── register.html
│   ├── dashboard.html
│   ├── expenses.html
│   ├── add-expense.html
│   │
│   └── js/
│       ├── auth.js
│       ├── dashboard.js
│       ├── expenses.js
│       ├── add-expense.js
│       ├── pdf-export.js
│       ├── theme.js
│       ├── ui-animations.js
│       └── config.js
│
├── backend/
│   ├── server.js
│   │
│   ├── config/
│   │   └── db.config.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── expense.controller.js
│   │   └── bank-account.controller.js
│   │
│   ├── middleware/
│   │   └── auth.middleware.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── expense.model.js
│   │   ├── bank-account.model.js
│   │   ├── recurring-expense.model.js
│   │   └── import-file.model.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── expense.routes.js
│   │
│   └── lib/
│       ├── account-vault.js
│       └── decrypt_excel.py
│
├── package.json
└── README.md
```

---

## Quick Start

### Installation

```bash
npm install
```

---

### Run Development Server

```bash
npm run dev
```

Backend starts on:

```text
http://localhost:5000
```

---

### Production Mode

```bash
npm start
```

---

## Environment Configuration

Create a `.env` file in the project root:

```env
PORT=5000
JWT_SECRET=your_secret_key
DB_STORAGE=expense_tracker.sqlite
```

---

## Features

### User Authentication

* Secure Registration
* User Login
* JWT Authentication
* Password Encryption using bcrypt.js

### Expense Management

* Add Expenses
* Edit Expenses
* Delete Expenses
* Categorize Expenses
* Track Spending History

### Bank Account Management

* Manage Multiple Accounts
* Account Balance Tracking
* Financial Record Maintenance

### Recurring Expenses

* Monthly Expense Tracking
* Automated Expense Management
* Subscription Monitoring

### Dashboard Analytics

* Total Expenses
* Recent Transactions
* Spending Overview
* Financial Insights

### Real-Time Updates

* Socket.IO Integration
* Live Expense Synchronization
* Instant Dashboard Updates

### Import & Export

* Excel File Processing
* Data Import Support
* PDF Export Functionality

### User Experience

* Responsive Design
* Theme Switching
* Interactive Animations
* Modern Dashboard Interface

---

## System Workflow

```text
User Authentication
         │
         ▼
 Expense Management
         │
         ▼
 Database Storage
         │
         ▼
 Real-Time Updates
         │
         ▼
 Dashboard Analytics
         │
         ▼
 Reports & Exports
```

---

## Core Modules

### Authentication Module

Responsible for:

* User Registration
* Secure Login
* Token Generation
* Session Verification

---

### Expense Module

Handles:

* Expense Creation
* Expense Updates
* Expense Deletion
* Expense Categorization

---

### Bank Account Module

Manages:

* Account Information
* Balance Tracking
* Linked Transactions

---

### Analytics Dashboard

Displays:

* Total Spending
* Monthly Trends
* Expense Distribution
* Recent Activity

---

## API Endpoints

### Authentication

| Endpoint                | Purpose       |
| ----------------------- | ------------- |
| POST /api/auth/register | Register user |
| POST /api/auth/login    | Login user    |

---

### Expenses

| Endpoint                 | Purpose        |
| ------------------------ | -------------- |
| GET /api/expenses        | Fetch expenses |
| POST /api/expenses       | Add expense    |
| PUT /api/expenses/:id    | Update expense |
| DELETE /api/expenses/:id | Delete expense |

---

### Accounts

| Endpoint           | Purpose           |
| ------------------ | ----------------- |
| GET /api/accounts  | Get bank accounts |
| POST /api/accounts | Add account       |

---

## Sample Expense Entry

```json
{
  "title": "Electricity Bill",
  "amount": 1500,
  "category": "Utilities",
  "date": "2026-06-01"
}
```

### Dashboard Output

```text
Total Expenses: ₹15,000

Top Categories:
✓ Food
✓ Utilities
✓ Transport

Monthly Savings:
₹8,500
```

---

## Key Learning Outcomes

This project demonstrates practical implementation of:

* Full Stack Web Development
* REST API Development
* Authentication & Authorization
* Database Design
* ORM with Sequelize
* Real-Time Communication
* Financial Data Management
* Secure Web Applications

---

## Future Enhancements

* Budget Planning System
* AI Expense Prediction
* Spending Recommendations
* Mobile Application
* Multi-Currency Support
* Cloud Database Integration
* Expense Sharing
* Advanced Analytics Dashboard

---

## License

Educational and Academic Use Only.

---

## Support

If you found this project useful, consider giving it a ⭐ on GitHub.
