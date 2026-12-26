# BookWise

A university library web app. Students sign up with their university details, browse the collection and borrow books. An admin area handles adding books.

**[Live demo](https://borrow-book-library.vercel.app)**

![BookWise screenshot](https://raw.githubusercontent.com/muhammadrayhanr/minimalist-portofolio/main/public/assets/book-wise.png)

## Features

- Sign-up and sign-in with NextAuth, with a university card upload
- Book pages with cover, summary and video
- Admin area with a form for adding books
- Rate limiting with Upstash Redis
- Onboarding and reminder emails sent through Upstash Workflow and Resend

## Built with

Next.js 15, React 19, TypeScript, Tailwind CSS, PostgreSQL on Neon, Drizzle ORM, ImageKit, Upstash

## Run it locally

You need [Bun](https://bun.sh) and accounts for Neon, ImageKit, Upstash and Resend.

1. Install the dependencies:

   ```bash
   bun install
   ```

2. Create `.env.local` with these variables. NextAuth also needs its own `AUTH_SECRET`.

   ```env
   NEXT_PUBLIC_API_ENDPOINT=
   NEXT_PUBLIC_PROD_API_ENDPOINT=
   NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=
   NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=
   IMAGEKIT_PRIVATE_KEY=
   DATABASE_URL=
   UPSTASH_REDIS_URL=
   UPSTASH_REDIS_TOKEN=
   QSTASH_URL=
   QSTASH_TOKEN=
   RESEND_TOKEN=
   AUTH_SECRET=
   ```

3. Set up the database and start the app:

   ```bash
   bun run db:migrate
   bun run seed
   bun run dev
   ```
