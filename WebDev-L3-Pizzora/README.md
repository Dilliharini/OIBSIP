# PIZZORA – Full-Stack Pizza Ordering & Inventory Management Platform

Pizzora is a full-stack pizza ordering and inventory management application that allows customers to explore pizzas, customize their orders, and place orders online. It also provides an administrative dashboard for managing products, orders, and inventory.

## Features

### Customer Features
- Browse available pizzas and categories.
- View product details and pricing.
- Customize pizzas with available ingredients.
- Add products to the cart.
- Place orders using available payment options.
- Register, log in, and manage authentication.

### Admin Features
- Admin authentication and protected dashboard.
- Add, edit, and manage pizza products.
- Manage product categories.
- View and manage customer orders.
- Manage ingredient inventory and stock levels.
- Monitor product availability.
- Track inventory changes.

### Payment Integration
- Razorpay test-mode payment integration.
- Cash on Delivery (COD) support.

## Technology Stack

### Frontend
- React 18
- Vite
- Tailwind CSS
- JavaScript
- React Router
- Context API
- Lucide React

### Backend
- Node.js
- Express.js
- REST API
- MongoDB
- Mongoose

### Tools and Services
- Git and GitHub
- MongoDB Atlas
- Razorpay Test Mode

## Project Structure

```text
WebDev-L3-Pizzora/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   └── services/
│
├── public/
├── scripts/
├── src/
├── tests/
├── package.json
├── vite.config.js
└── README.md
```

## Getting Started

### Prerequisites
- Node.js
- npm
- MongoDB Atlas account or MongoDB instance

### 1. Clone the Repository

```bash
git clone https://github.com/Dilliharini/Pizzora.git
cd Pizzora
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create environment files using the supplied `.env.example` templates.

Configure the required MongoDB, authentication, frontend API, and Razorpay settings using the variable names documented in the respective example files.

Never commit actual environment secrets.

### 5. Start the Backend

From the backend directory, run:

```bash
npm run dev
```

### 6. Start the Frontend

Open another terminal in the project root and run:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Testing

The project includes backend testing and smoke-test scripts for validating important application functionality.

Refer to the backend documentation and available npm scripts for test commands.

## Future Improvements

- Expand automated end-to-end testing.
- Improve reporting and analytics.
- Add further customer account features.
- Enhance the administrative dashboard.

## Author

**Dilliharini S**

Web Development Intern – Oasis Infobyte (OIBSIP)

GitHub: https://github.com/Dilliharini