# JKL Woodcrafts website

Portfolio website I built for JKL Woodcrafts, a woodworking business. It shows finished pieces and lets visitors send an enquiry by email.

## Pages

- `/`: introduction, services and three featured projects
- `/gallery`: 16 projects with category filters
- `/about`: the maker, his approach and the steps of a commission
- `/contact`: enquiry form, email address and social links

The site has light and dark themes, a sitemap, a robots file and a web app manifest.

## Built with

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion, React Hook Form, Zod and Resend.

## Run it locally

You need Node.js and pnpm. The app is in `apps/web`, inside a pnpm workspace.

```bash
pnpm install
cp apps/web/.env.example apps/web/.env.local
pnpm --filter web dev
```

Before you start the site, edit `apps/web/.env.local`: add your own Resend key and set `CONTACT_EMAIL_TO` to your own address, so test messages do not go to the business.

Then open http://localhost:3000.

Run the commands with `--filter web`. The scripts in the root `package.json` call Next.js from the root folder, where there is no app.

| Command | Purpose |
| --- | --- |
| `pnpm --filter web build` | Production build |
| `pnpm --filter web start` | Serve the production build |
| `pnpm --filter web lint` | ESLint |
| `pnpm --filter web test:ci` | Run the Jest tests once |

## Environment variables

| Name | Purpose |
| --- | --- |
| `RESEND_API_KEY` | Resend key. The contact form returns an error without it. |
| `CONTACT_EMAIL_TO` | Address that receives enquiries |
| `NEXT_PUBLIC_SITE_URL` | Base URL used in the sitemap and robots file. The Open Graph address is set separately in `apps/web/app/layout.tsx`. |

## How the contact form works

The form and the API route check the input with the same Zod schema in `apps/web/lib/validations.ts`. The route in `apps/web/app/api/send-email/route.ts` then sends the message through Resend, with the visitor's address as the reply address.

## Editing content

Gallery projects are a list at the top of `apps/web/app/gallery/page.tsx`. Their photos are in `apps/web/public/gallery`.

## Deployment

`apps/web/vercel.json` holds the Vercel build settings. The Vercel project needs `apps/web` as its root directory and the variables above.

## Tests

The tests cover the button, card and footer components, the home page, a class name helper and form validation. They do not call the email route or send an email.

## Rights

All rights reserved, JKL Woodcrafts. There is no open source licence, so the photos and text are not free to reuse.
