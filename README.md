# Smart Collaboration

Project and task collaboration dashboard for teams and admins. Next.js, Redux Toolkit and Recharts.

## Features

- Project and task boards for team members
- Team page
- Admin area for projects and users
- Activity log and priority charts

## Tech stack

Next.js, TypeScript, Redux Toolkit, Tailwind CSS, Recharts, React Hook Form, Zod

## Run locally

```bash
git clone https://github.com/imamhossenbu/smart-collaboration-frontend.git
cd smart-collaboration-frontend
npm install
```

Create a `.env.local` file with your own values:

```env
NEXT_PUBLIC_API_URL=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [smart-collaboration-backend](https://github.com/imamhossenbu/smart-collaboration-backend): API for team project collaboration: projects, comments, dashboard and role-based access. NestJS, Prisma, PostgreSQL and Redis.
