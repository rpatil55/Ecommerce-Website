# Payment Gateway Application

A full-stack application featuring a FastAPI backend and an Angular frontend, integrated with Razorpay for secure payments and Frankfurter for live USD-to-INR currency conversion.

## Key Features

- **Live Currency Conversion**: Automatically fetches the latest USD to INR exchange rates.
- **Role-Based Access Control (RBAC)**: Supports Admin and Normal user roles with different navigation and permissions.
- **Admin Dashboard**: Specialized interface for Admins to manage and add new products to the inventory.
- **Razorpay Integration**: Seamless 2-step payment process (Create Order → Verify Signature).
- **Automated QR Receipts**: Generates a unique QR code for every successful transaction.
- **Database Storage**: Stores product data, users, and transaction history in MySQL.
- **Modern UI**: Clean Material Design interface with standalone components and route guards.

## Project Structure

```bash
payment-gateway-app/
├── backend/            # FastAPI (Python)
│   ├── app/
│   │   ├── routes/     # API Endpoints (Auth, Product, Payment)
│   │   ├── services/   # Business Logic (Currency & QR)
│   │   └── models.py   # Database Schema (User, Product, Transaction)
│   └── main.py         # Entry point
├── frontend/           # Angular (TypeScript)
│   ├── src/app/
│   │   ├── pages/      # Route-level pages (Admin, Landing, Login, Signup)
│   │   ├── components/ # Reusable UI Components
│   │   ├── services/   # Backend API integration
│   │   └── guards/     # Route protection (AdminGuard)
└── PROJECT_DOCUMENTATION.md   # Detailed function and method analysis
```

## Tech Stack

- **Backend**: FastAPI, SQLAlchemy, Pydantic, Razorpay SDK, HTTPX.
- **Frontend**: Angular 17+ (Signals/Standalone), Angular Material.
- **Database**: MySQL.
- **Services**: Frankfurter API (Exchange Rates).

## Documentation

For a detailed analysis of all functions and methods used in this project, please refer to:
 **[PROJECT_DOCUMENTATION.md](./PROJECT_DOCUMENTATION.md)**

## Setup & Running

### 1. Database Setup (MySQL)
- **Database Name**: `payment_gateway`
- **Table Names**: `users`, `products`, `transactions` (These are automatically created by SQLAlchemy).
- **Setup Steps**:
  1. Open your MySQL client (e.g., MySQL Workbench or Command Line).
  2. Create the database: `CREATE DATABASE payment_gateway;`
  3. Update the `.env` file in the `backend/` directory with your MySQL credentials (`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`).

### 2. Backend Setup (FastAPI)
1.  **Create Virtual Environment**:
    ```bash
    python -m venv venv
    venv\Scripts\activate  # Windows
    source venv/bin/activate # Linux/Mac
    ```
2.  **Install Dependencies**:
    ```bash
    pip install -r backend/requirements.txt
    ```
3.  **Configure Environment**:
    - Update `backend/.env` with your Razorpay and MySQL details.
4.  **Run Backend**:
    ```bash
    cd backend
    uvicorn app.main:app --reload --port 8080
    ```

### 3. Frontend Setup (Angular)
1.  **Install Dependencies**:
    ```bash
    cd frontend
    npm install
    ```
2.  **Run Frontend**:
    ```bash
    npm start
    ```
    - The app will be available at `http://localhost:4200`.

## Database Schema Overview
- **`users`**: Manages user accounts and roles (`admin`, `normal`).
- **`products`**: Stores inventory items with prices and stock levels.
- **`transactions`**: Records all payment activities, Razorpay order IDs, and generated receipt details.
