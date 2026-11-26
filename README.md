# BLOG-MERN

Full-stack blog built with MongoDB, Express, React and Node.

## Features

- Sign up / sign in with JWT auth, plus Firebase for OAuth and image storage
- Rich-text post editor (React Quill), create, update and delete posts
- Comments on posts
- Admin dashboard for posts, users and comments
- Search and post pages by slug

## Stack

React 18, Redux Toolkit, Flowbite + Tailwind, Vite, Express, Mongoose, JWT, Firebase.

## Setup

Create `.env` in the root:

```
MONGODB_URI=<your mongodb connection string>
JWT_SECRET=<random string>
```

Create `client/.env`:

```
VITE_FIREBASE_API_KEY=<firebase web api key>
```

```bash
npm install
npm install --prefix client
npm run dev                 # API on :3000
npm run dev --prefix client # Vite dev server, proxies /api to :3000
```
