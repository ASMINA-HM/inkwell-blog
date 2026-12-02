# Inkwell - Full-Stack Blog Application

Inkwell is a blogging platform where people can write, publish and share blogs. It uses a Node.js and Express REST API with MongoDB, JWT authentication and a plain HTML, CSS and JavaScript frontend. Built during the Codomax Digital internship.

**Live demo:** https://inkwell-blog-ochre.vercel.app

## Features
- Register and log in (passwords hashed with bcrypt, sessions with JWT)
- Write blogs with a category, save them as drafts or publish them
- Home page with every published blog, search by title and category filters
- Blog details page with likes and comments
- Edit, publish, unpublish and delete your own blogs from the dashboard
- Dashboard shows only the logged-in user's blogs and stats
- Profile page: update your name and change your password
- Protected routes: only the owner can edit or delete a blog
- Responsive layout for phones, tablets and desktops, with light and dark themes

## Tech Stack
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Backend:** Node.js, Express
- **Database:** MongoDB Atlas with Mongoose
- **Auth:** JSON Web Tokens, bcryptjs
- **Hosting:** Vercel

## Getting Started
1. Install [Node.js](https://nodejs.org) and create a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster.
2. Clone the repository and install the dependencies:
   ```
   git clone https://github.com/ASMINA-HM/inkwell-blog.git
   cd inkwell-blog
   npm install
   ```
3. Copy `.env.example` to `.env` and fill in your own values.
4. Start the server:
   ```
   npm start
   ```
5. Open http://localhost:3000

## Environment Variables
| Name | Description |
|---|---|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `JWT_SECRET` | Long random text used to sign login tokens |
| `PORT` | Server port (optional, defaults to 3000) |

## Project Structure
```
inkwell-blog/
├── server.js          Express server, API routes, MongoDB models
├── package.json
├── .env.example
└── public/            Frontend pages served by Express
    ├── index.html, login.html, register.html
    ├── dashboard.html, create-blog.html
    ├── post.html, profile.html
    ├── script.js, style.css
    └── images/
```

## API
| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/api/register` | No | Create an account |
| POST | `/api/login` | No | Returns `{token, user}` |
| GET | `/api/posts` | Optional | All published posts |
| GET | `/api/posts/mine` | Yes | Your posts, drafts included |
| GET | `/api/posts/:id` | Optional | One post |
| POST | `/api/posts` | Yes | Create a blog |
| PUT | `/api/posts/:id` | Yes (owner) | Edit or publish/unpublish |
| DELETE | `/api/posts/:id` | Yes (owner) | Delete |
| POST | `/api/posts/:id/like` | Yes | Toggle like |
| POST | `/api/posts/:id/comments` | Yes | Add a comment |
| GET | `/api/profile` | Yes | Your profile and stats |
| PUT | `/api/profile` | Yes | Update name or password |

## Database
- `users`: name, email (unique), password (bcrypt hash)
- `posts`: author, title, category, content, status, likes, comments, timestamps

## Deployment
The app is deployed on Vercel. Vercel detects the Express app in `server.js` automatically, serves the `public` folder as static files and runs the API as a serverless function. `MONGODB_URI` and `JWT_SECRET` are set as environment variables in the Vercel project settings, and MongoDB Atlas allows connections from anywhere (`0.0.0.0/0`).

## Author
Built by ASMINA-HM as part of the Codomax Digital internship.
