# Backend Boilerplate (Express + MongoDB)

This repository is a ready-to-use backend starter template using
**Express.js**, **MongoDB (Mongoose)**, and **ES Modules**. It provides
a clean structure so you can quickly start new backend projects without
repeating the same setup every time.

## 🚀 Features

- Express.js with ES Module support
- MongoDB connection using Mongoose
- CORS fully configured for frontend integration
- Cookie parsing enabled (ideal for JWT auth)
- Environment variable management via dotenv
- Preinstalled authentication-related packages (`bcryptjs`,
  `jsonwebtoken`)
- Clean and scalable folder structure
- Minimal but production-friendly setup

## 📦 Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

### 2. Install Dependencies

```bash
npm install
```

## ⚙️ Environment Variables

Create a `.env` file in the root directory and add the following:

    PORT=5000
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=your_secret_key

Your MongoDB URI typically looks like:

    mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/

## ▶️ Running the Server

Start the development server:

```bash
npm run dev
```

Or run directly with Node:

```bash
node index.js
```

## 📁 Folder Structure

    /project
      ├── db/
      │   └── db.js
      ├── routes/
      ├── controllers/
      ├── middlewares/
      ├── models/
      ├── index.js
      ├── package.json
      └── .env

## 🧰 Included Packages

- express
- mongoose
- dotenv
- cors
- cookie-parser
- bcryptjs
- jsonwebtoken

## 🛠 How to Use This Boilerplate

- Add your API endpoints inside `/routes`
- Implement logic inside `/controllers`
- Define your database models inside `/models`
- Add custom middleware inside `/middlewares`
- Extend the project as needed for authentication, role-based access,
  or business logic
