# Exam Portal

A Next.js application for running timed multiple-choice exams. Students can explain their choices in writing. Instructors can review the selected answer, the explanation and the evaluation together.

## Exam workflow

1. **Prepare** — An administrator provisions student accounts, creates a question bank and schedules an exam.
2. **Take the exam** — Students complete their first-login profile, review the instructions and start an available exam. The server tracks time. The browser records fullscreen and tab visibility events.
3. **Review** — Administrators inspect answer sheets, compare results and review monitoring events. A focus change alone cannot establish misconduct.

### Answer evaluation

[The evaluator](src/lib/ai-evaluator.ts) assigns zero for an incorrect choice. For a correct choice, it assesses the written justification using OpenAI when configured or local rules when no key is present. If an API call fails, the evaluator returns a pending result with provisional full marks. Check pending attempts manually. Review automated scores against the original explanation before using them for grading. Use synthetic answers for local testing.

## Local setup

Use a current Node.js LTS release, npm and a dedicated MongoDB database. Run `npm ci` from the repository root.

Set the following variables in your shell so both Next.js and the standalone [seed script](src/db/seed.ts) can read them.

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | Connection string for the test database |
| `MONGODB_DB_NAME` | Database name shared by the app and seed script |
| `JWT_SECRET` | Unique secret for signing sessions |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Administrator account used during seeding |
| `OPENAI_API_KEY` | Optional external evaluation service |

Keep values outside version control. Review the seed script before running it because it writes sample records and creates indexes.

```sh
npm run db:seed
npm run dev
```

Open [localhost:3000](http://localhost:3000). Use the administrator account to check the question bank, then test a scheduled exam with a separate student account.

## Implementation guide

- [App Router](src/app/) contains the student and administrator pages and API endpoints.
- [MongoDB access](src/db/index.ts) and [schema definitions](src/db/schema.ts) describe the persistence layer.
- [Session helpers](src/lib/auth.ts) and [password utilities](src/lib/password.ts) handle authentication.

## Deployment

Run `npm run build` to check the production build and `npm start` to serve it locally. On Vercel, configure the runtime variables per environment. Use a separate database for previews, review seeded accounts and keep administrative credentials out of the client bundle.
