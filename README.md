<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Smart Collaboration cover with a sample of its code">

# Smart Collaboration

**Project and task collaboration dashboard for teams and admins**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux">

<a href="https://github.com/imamhossenbu/smart-collaboration-backend"><b>smart-collaboration-backend</b></a>

</div>

---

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
