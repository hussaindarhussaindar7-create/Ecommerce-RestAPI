# Ecommerce REST API

A REST API for an e-commerce platform, built with Node.js, Express, and MongoDB. It provides the backend endpoints for users, products, and shopping carts.

## Features

- User routes mounted at `/api/user`
- Product routes mounted at `/api/product`
- Cart routes mounted at `/api/cart`
- MongoDB data modeling with Mongoose
- Authentication support with JSON Web Tokens and bcrypt password hashing
- Image handling with Cloudinary and Multer
- Request validation with Joi

## Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- JSON Web Tokens (JWT)
- bcrypt
- Cloudinary and Multer
- Joi

## Getting Started

1. Clone the repository and install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root with the configuration values the code expects (for example, your MongoDB connection and JWT secret). Never commit real values.

3. Start the development server:

   ```bash
   npm run dev
   ```

   The server runs on `http://localhost:5000` by default.

## Author

**Hussain Dar** — [LinkedIn](https://www.linkedin.com/in/hussain-dar/)
