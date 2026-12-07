# BlogApp

A full-stack blog application built with **Node.js** and **Express**.

## Features

- User registration & login
- Create, edit, and delete blog posts
- Public feed of all posts
- Comment on posts

## Tech Stack

| Layer    | Technology        |
|----------|-------------------|
| Backend  | Node.js, Express  |
| Database | MongoDB           |
| Frontend | EJS / HTML        |
| Auth     | JWT + bcrypt      |

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)

### Installation

```bash
git clone https://github.com/ashishhoro/blogApp.git
cd blogApp
npm install   
```

### Environment Variables 

Create a .env file in the project root:

```bash
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=3000
```

### Run

```bash
npm start
```

Open https://localhost:3000/ in your browser 

### Project Structure 

```bash
blogApp/
├── models/       # Mongoose models
├── routes/       # Express route handlers
├── views/        # EJS templates
├── public/       # Static assets (CSS, JS)
├── app.js        # Entry point
└── package.json   
```

### License

MIT License