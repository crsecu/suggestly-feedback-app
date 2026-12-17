# Suggestly – Product Feedback App

A full-stack feedback board where users can post product suggestions, upvote them, and discuss them in comment threads. Built with React, TypeScript, Redux Toolkit, and Supabase.

**[Live demo](https://suggestly-app.vercel.app)**

## Features

- Create, edit, and delete feedback requests, with form validation
- Upvote requests
- Sort by most/least upvotes and most/least comments
- Filter suggestions by category
- Comment on requests and reply to comments
- Roadmap view grouping requests by status (planned, in progress, live)
- User accounts with Supabase authentication
- Data stored in a Supabase database, so changes persist across sessions and devices
- Responsive layout for mobile, tablet, and desktop

## Tech stack

- **Frontend:** React, TypeScript, Redux Toolkit, React Router (loaders and actions for data fetching and form submissions)
- **Backend:** Supabase, a backend-as-a-service (hosted PostgreSQL database, authentication, row-level security)
- **Deployment:** Vercel

## What I learned

- **Moving from a mock backend to a real one:** I started with JSON Server, but Vercel's read-only filesystem meant changes couldn't be saved in production. I migrated data and mutations to Supabase.
- **Route design around authentication:** I moved the protected app to `/app` so data loaders don't run before a user is logged in, and built login and signup with React Router actions for a consistent form flow.
- **Refactoring after peer review:** I normalized the data shape and reworked how data flows between routes and network requests, which made features like upvotes simpler to add.
- **Next time:** I planned the architecture up front, but some early choices, like the data shape and how data moved between routes, didn't hold up as the app grew. Next time I'd build one core flow end to end first, to test those decisions before building the rest on top of them.

## Run it locally

```bash
git clone https://github.com/crsecu/suggestly-feedback-app.git
cd suggestly-feedback-app/frontend
npm install
```

Create a `.env.local` file in the `frontend` folder with your Supabase settings:

```
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_SUPABASE_AUTH_URL=https://your-project.supabase.co/auth/v1
```

Then start the dev server:

```bash
npm run dev
```

## Credits

Design and requirements from the [Product Feedback App challenge](https://www.frontendmentor.io/challenges/product-feedback-app-wbvUYqjR6) by Frontend Mentor (Guru level). I went beyond the brief by building it full-stack, with a Supabase database and user authentication.
