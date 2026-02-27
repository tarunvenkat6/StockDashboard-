# Stock Market Dashboard - MERN Stack Application

A complete full-stack Stock Market Dashboard with User & Admin Panel built using the MERN stack.

## Features

### Authentication Module
- User Signup / Login
- JWT Token-based authentication
- Role-based authorization (User/Admin)
- Password hashing with bcrypt

### Stock Module
- Search stocks by symbol (AAPL, TSLA, etc.)
- Display current price, high, low, previous close, % change
- Historical chart (7 or 30 days)
- Backend calls external API (Alpha Vantage)

### Trading Module
- Submit Buy/Sell requests
- Store transactions in database (pending/approved/rejected)
- View transaction history
- Admin approval system

### Watchlist Module
- Add/remove stocks from watchlist
- View saved stocks on dashboard

### React Context API
- AuthContext: Store logged-in user data, token, dynamic watchlist count
- ThemeContext: Light/Dark mode toggle

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB Atlas (Cloud Database)
- JWT Authentication
- bcryptjs for password hashing

### Frontend
- React (Vite)
- React Router
- Axios
- Tailwind CSS
- React Context API

## Project Structure

```
backend/
├── config/
│   └── db.js
├── controllers/
│   ├── authController.js
│   ├── stockController.js
│   ├── transactionController.js
│   └── watchlistController.js
├── middleware/
│   ├── adminMiddleware.js
│   └── authMiddleware.js
├── models/
│   ├── Transaction.js
│   └── User.js
├── routes/
│   ├── authRoutes.js
│   ├── stockRoutes.js
│   ├── transactionRoutes.js
│   └── watchlistRoutes.js
├── .env
├── package.json
└── server.js

frontend/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── common/
│   │   ├── stock/
│   │   └── trading/
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── ThemeContext.jsx
│   ├── pages/
│   ├── services/
│   │   └── api.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## Setup & Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB Atlas account
- Alpha Vantage API key (free)

### Backend Setup

1. Navigate to backend directory:
```
bash
cd backend
```

2. Install dependencies:
```
bash
npm install
```

3. Create `.env` file:
```
env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
FRONTEND_URL=http://localhost:5173
```

4. Start the server:
```
bash
npm run dev
```

### Frontend Setup

1. Navigate to frontend directory:
```
bash
cd frontend
```

2. Install dependencies:
```
bash
npm install
```

3. Create `.env` file (optional - for custom API URL):
```env
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```
bash
npm run dev
```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile
- `GET /api/auth/users` - Get all users (Admin only)

### Stocks
- `GET /api/stocks/search/:symbol` - Search stock
- `GET /api/stocks/details/:symbol` - Get stock details with history
- `GET /api/stocks/quote/:symbol` - Get stock quote

### Watchlist
- `GET /api/watchlist` - Get user's watchlist
- `POST /api/watchlist` - Add to watchlist
- `DELETE /api/watchlist/:symbol` - Remove from watchlist

### Transactions
- `POST /api/transactions` - Create transaction
- `GET /api/transactions` - Get user's transactions
- `GET /api/transactions/all` - Get all transactions (Admin)
- `PUT /api/transactions/:id/approve` - Approve transaction (Admin)
- `PUT /api/transactions/:id/reject` - Reject transaction (Admin)

## Default Admin Account

To create an admin account, you can:
1. Sign up with any email
2. Manually change the role to 'admin' in MongoDB Atlas

Or modify the code in `authController.js` to allow admin registration.

## Deployment

### Backend (Render/Railway)
1. Push your code to GitHub
2. Connect to Render/Railway
3. Set environment variables
4. Deploy

### Frontend (Vercel/Netlify)
1. Push your code to GitHub
2. Connect to Vercel/Netlify
3. Set build command: `npm run build`
4. Set output directory: `dist`
5. Deploy

## License

MIT
