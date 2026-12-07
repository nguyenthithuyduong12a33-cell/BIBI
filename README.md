# BIBI — MVP

BIBI is a responsive learning-space MVP built with React + Vite + TypeScript and Supabase. The interface uses a custom blush-pink palette.

## Included in this MVP
- Email/password sign-up and sign-in (Supabase Auth)
- Notes: create, edit, search and delete
- Study library: upload and open PDF, images, PowerPoint and Word files (private Supabase Storage bucket)
- Tasks: add, complete and delete
- Responsive layout for laptop and mobile browsers
- One Supabase account shares notes, tasks and uploaded files across signed-in devices

## 1. Requirements
- Node.js 20.19+ (or a compatible current LTS)
- A Supabase project: https://supabase.com/dashboard

## 2. Configure Supabase
1. Create a Supabase project.
2. Open **Project Settings → API** and copy the Project URL and `anon` / publishable key.
3. In this folder, copy `.env.example` to `.env` and fill in:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_OR_PUBLISHABLE_KEY
```

4. In Supabase **SQL Editor**, run the complete `supabase/schema.sql` file. This creates the tables, row-level security policies and private file bucket.
5. In Supabase **Authentication → URL Configuration**, set the Site URL to your deployed URL (for local development, `http://localhost:5173`). Add the same local and deployed URLs to Redirect URLs if required.
6. For a first test, you can turn off email confirmation in **Authentication → Providers → Email**. For a real launch, keep email confirmation enabled and configure SMTP.

## 3. Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). Register using your email and password.

## 4. Build for production

```bash
npm run build
npm run preview
```

Deploy the project to Vercel, Netlify or another static-hosting provider. Add the two `VITE_SUPABASE_*` environment variables in the hosting dashboard, then redeploy. Set the deployed URL in Supabase Auth URL Configuration.

## Important notes
- Without `.env` configuration, the app intentionally runs in preview mode with local in-memory sample data; it does **not** create real accounts or sync between devices.
- With Supabase configured, authenticated data is stored remotely and protected by Row Level Security. The browser only receives the public anon/publishable key; never put a Supabase `service_role` key in this frontend.
- Uploaded files are private. The app creates a short-lived signed URL when a user opens a file.
- This is an MVP, not yet a production-hardened product. Before public launch, add password reset, email-change flows, stronger validation, upload progress, file deletion, rate limiting/abuse controls, backups and automated tests.
