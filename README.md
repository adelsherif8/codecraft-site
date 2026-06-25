# CodeCraft — Creator Landing Site

A polished creator/influencer landing site (Emma Chamberlain–style demo) with a
hero, content carousels, social links, and a contact/message form backed by
MongoDB.

## Tech Stack

- **Next.js** (App Router) + React
- **MongoDB** (contact messages / data)
- `react-slick` + `slick-carousel` for carousels
- `react-icons`
- Tailwind CSS

## Repository Layout

```
protifolliosite/    The Next.js application
  ├─ src/             pages, components
  ├─ public/          static assets
  └─ package.json
```

## Getting Started

```bash
cd protifolliosite
npm install
cp .env.local.example .env.local   # add MONGODB_URI (see below)
npm run dev                        # http://localhost:3000
```

Other scripts:

```bash
npm run build           # production build
npm run start           # run the production build
npm run test-connection # verify the MongoDB connection
```

## Configuration

Set your database connection in `.env.local`:

```
MONGODB_URI=your_mongodb_connection_string
```

> `.env.local` is git-ignored — secrets are never committed.
