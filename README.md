# Z-Group promotion site

A business registration and promotion website for Z-Group, with an admin panel.

## Features

- Home, about, services and contact pages
- Admin pages for companies, categories, promotions and feedback

## Built with

Next.js, React, TypeScript, Tailwind CSS, Framer Motion, Supabase

## Getting started

You need Node.js 18 or later and a [Supabase](https://supabase.com) project. Run the SQL files in `supabase/migrations/` on that project first.

```bash
git clone https://github.com/zeruhabesha/promotion.git
cd promotion
cp .env.example .env.local
npm install
npm run dev
```

Fill in `.env.local`:

| Variable | What it is for |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project address |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase anonymous key |

Then open http://localhost:3000.
