# Quora Clone

A simple full-stack CRUD app for creating, viewing, editing, and deleting posts — inspired by Quora. Built as a learning project to practice REST conventions, server-side templating, and Express routing.

## Features

- View all posts
- View a single post in detail
- Create a new post (username + content)
- Edit an existing post
- Delete a post

## Tech Stack

- **Node.js** + **Express** — server & routing
- **EJS** — server-side templating
- **method-override** — supports `PATCH` / `DELETE` via HTML forms
- **CSS** — custom styling (no framework)

> Update this section with your actual database (e.g. MongoDB + Mongoose, PostgreSQL, or in-memory array) if applicable.

## Project Structure

```
.
├── views/           # EJS templates (index, edit, new, show)
├── public/          # Static assets (style.css)
├── app.js           # Express app & routes
├── .env.example      # Sample environment variables
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm

### Installation

```bash
git clone https://github.com/<your-username>/quora-clone.git
cd quora-clone
npm install
```

### Environment Variables

Create a `.env` file in the root directory based on `.env.example`:

```
PORT=8080
```

> Add any database connection strings or secrets here if your project uses one — never commit the actual `.env` file.

### Running Locally

```bash
npm start
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

## Routes

| Method | Route                | Description              |
|--------|-----------------------|--------------------------|
| GET    | `/posts`              | List all posts           |
| GET    | `/posts/new`           | Form to create a new post|
| POST   | `/posts`              | Create a new post        |
| GET    | `/posts/:id`           | View a single post       |
| GET    | `/posts/:id/edit`      | Form to edit a post      |
| PATCH  | `/posts/:id`           | Update a post            |
| DELETE | `/posts/:id`           | Delete a post            |

## Future Improvements

- User authentication (so posts are tied to real accounts)
- Input validation on forms
- Persistent database storage
- Comments/likes on posts

## License

This project is open source and available under the [MIT License](LICENSE).
