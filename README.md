# Nightfall

**The original TypeScript web app for what is now called [Nansen](https://github.com/herrmichaeldieivi/Nansen).**

Nightfall was the first name of the product. Current work on the agent platform for German university admissions lives in Nansen. This repository keeps the original application and the research behind it.

## What it is

A web platform that helps students and their families handle university applications: one place for an applicant's profile, universities, deadlines, documents and follow-ups, with the student approving every consequential step.

**Product principle:** Nightfall can monitor, organise, analyse, prepare and remind. The student owns every choice, approval and submission.

## What is in it

- **Student dashboard** built around the application pipeline: progress, documents, deadlines.
- **Operations console** for a team to track applications and a university CRM.
- **Onboarding flows** for students and consultants, plus a family view.
- **Admin intake**, with AI-assisted extraction.
- **Scheduled deadline nudges** and page watches that flag changes on university pages.
- **A research layer** in `research/`: a source-linked Germany programme index, a validation boundary that separates discovery data from admissions advice, an approval-first follow-up contract, and a plan for extending the index to more countries.

## Stack

React 19, Vite, Tailwind CSS, wouter, tRPC, Express, Drizzle ORM (MySQL), Zod, Vitest, pnpm, TypeScript throughout.

## Run it

```bash
pnpm install
cp .env.example .env     # set DATABASE_URL and COOKIE_SECRET
pnpm db:push             # generate and apply migrations
pnpm dev                 # development server
pnpm test                # Vitest suite
pnpm check               # type-check
```

## Repository map

| Path | What is there |
| --- | --- |
| `client/src/screens/` | The app's screens |
| `server/` | Express and tRPC server, with tests beside the code |
| `shared/` | Types and logic used by both sides |
| `drizzle/` | Database schema and migrations |
| `research/` | Research index, validation notes, expansion plan |
| `docs/` | Architecture notes and field-test write-ups |

## Status

Superseded by Nansen. Kept here for reference.

## Author

Built by Muafaq Belaly in Damascus.
