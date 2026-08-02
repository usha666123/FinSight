# FinSight

FinSight is a full-stack personal finance application designed to help users manage expenses, monitor spending habits, and stay on top of financial obligations. The project combines a React-based frontend with an Express backend and database-backed APIs for authentication, transactions, reminders, notifications, and split expenses.


## ✨ What FinSight does

FinSight provides a practical finance workspace with:

- Secure user authentication and profile management
- A dashboard for expense summaries and spending trends
- Transaction entry and transaction history management
- Receipt or bill upload support with OCR-assisted extraction
- AI-assisted chat for financial queries and expense-related assistance
- Split expense rooms for shared bills and group payments
- Reminders and notification support for important financial events

## 🧩 Main features

- User registration, login, and protected routes
- Dashboard analytics with charts and summary cards
- Expense tracking and ledger-style transaction views
- Payment-related workflows for shared or personal expenses
- Split expense rooms and member management
- Reminder creation and management
- Notification handling and email-based updates

## 🛠️ Tech stack

### Frontend
- React 19
- Vite
- React Router DOM
- Recharts
- Framer Motion
- Tailwind CSS
- Lucide React

### Backend
- Node.js + Express
- Drizzle ORM
- PostgreSQL / Neon database
- JWT and bcrypt for authentication
- Nodemailer for email notifications
- Tesseract.js and OCR-related processing
- Groq/OpenAI-based AI integrations

## 📁 Project structure

```text
FinSight/
├── backend/
│   ├── controllers/
│   ├── db/
│   ├── routes/
│   ├── services/
│   ├── repositories/
│   ├── middlewares/
│   ├── scripts/
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── App.jsx
└── README.md
```

## ⚙️ Setup

### Prerequisites
- Node.js 18 or higher
- npm
- A PostgreSQL database connection string

### Backend setup
1. Go to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the backend folder with values such as:
   ```env
   DATABASE_URL=your_postgresql_url
   JWT_SECRET=your_jwt_secret
   PORT=5000
   EMAIL_USER=your_email
   EMAIL_PASS=your_email_password
   GROQ_API_KEY=your_groq_api_key
   ```
4. Apply the database schema:
   ```bash
   npx drizzle-kit push
   ```
5. Start the backend server:
   ```bash
   npm run dev
   ```

### Frontend setup
1. Go to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend development server:
   ```bash
   npm run dev
   ```

### Running the app
- The backend runs on `http://localhost:5000`
- The frontend runs on the Vite dev server (typically `http://localhost:5173`)
- The current frontend code calls the backend API directly at `http://localhost:5000`, so the backend should be running before using the app.

## 🔧 Notes

- The app currently uses direct localhost API calls in the frontend, so changing the backend URL requires updating the relevant frontend files.
- Some features such as receipt OCR, AI chat, reminders, and email notifications depend on the corresponding backend services and environment variables being configured properly.
