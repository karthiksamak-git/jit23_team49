<picture><img src=".github/cover.svg" width="100%" alt="CareerVerse"></picture>

**CareerVerse** helps engineering students explore software careers, practice technical skills and prepare for interviews. The dashboard connects assessment results with learning milestones, coding exercises and job discovery.

[Run locally](#run-locally) · [Architecture](#architecture) · [Project guide](PROJECT_DEFENSE_GUIDE.md) · [Web routes](apps/web/app/) · [Data model](packages/database/prisma/schema.prisma)

## Explore the learner journey

| Stage | Try this | What to inspect |
| --- | --- | --- |
| Discover | Complete onboarding and review the suggested roles. | How the recommendation uses the answers |
| Plan | Choose a domain or set a custom goal. | Prerequisites, milestones and practical projects |
| Practice | Try a challenge, inspect a mistake and retry. | Difficulty, explanations and progress |
| Prepare | Start a mock interview and review feedback. | Whether the feedback refers to the actual reply |
| Apply | Open the portfolio and opportunities screens. | Which skills and interests influence the results |

### Career domains

The learning paths cover frontend, backend, full-stack, mobile, DevOps and cloud, AI and machine learning, data science and cybersecurity. Review generated roadmaps against the learner’s available time and experience.

### Adaptive practice

The challenge formats include multiple choice, completing code, identifying bugs and ordering pseudocode. The Practice Lab supports running code. The progression model uses four levels, from Novice through Apprentice and Specialist to Master. Check progress after both a correct answer and a retry.

## Architecture

```mermaid
flowchart LR
    Student --> Web[Next.js application]
    Web --> Auth[Better Auth]
    Web --> Routes[Server routes]
    Routes --> AI[Groq]
    Routes --> Data[Prisma]
    Data --> DB[(PostgreSQL)]
    Routes --> Engine[Optional Piston engine]
    Web --> Jobs[Configured job provider]
```

The [web app](apps/web/) contains onboarding, the dashboard, learning paths and interview screens. The [API routes](apps/web/app/api/) handle AI requests, authentication, code execution and interview sessions. The monorepo also includes a [NestJS service](apps/api/) and [shared packages](packages/).

## Run locally

Use Node.js 20 or later, npm 10 and Docker with Compose. From the repository root, install the workspace dependencies.

```sh
npm ci
```

Create `apps/web/.env.local` for development. Supply your own local values and avoid committing them.

| Setting | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection matching the [Compose configuration](docker/docker-compose.yml) |
| `BETTER_AUTH_URL` | Local application origin, normally `http://localhost:3000` |
| `BETTER_AUTH_SECRET` | A fresh random secret of at least 32 characters |
| `GROQ_API_KEY` | Server-side key for AI features |
| `PISTON_URL` | Optional code runner, normally `http://localhost:2000` |
| `NEXT_PUBLIC_ADZUNA_APP_ID`, `NEXT_PUBLIC_ADZUNA_APP_KEY` | Optional provider configuration. Browser-visible settings must contain only values approved for public clients. |

Start the local services. Set `DATABASE_URL` in the shell used by the Prisma CLI as well. Check that it points to an isolated development database before synchronizing the schema.

```sh
npm run docker:up
npm run db:generate
npx prisma db push --schema=packages/database/prisma/schema.prisma
npm run dev --workspace=apps/web
```

Open `http://localhost:3000/`. Use `npm run docker:down` to stop the local services after testing.

## Verify the changes

- Run `npm run typecheck` and `npm run build` from the root.
- Check sign-in and persistence after logout. Verify that repeated check-ins on the same day do not duplicate rewards.
- Complete an onboarding session, retry an exercise and review a generated interview response.
- Check the profile calendar, report export and earned badge downloads.
- Test the optional job provider and code runner independently. Keep code execution isolated from the application host.

## Technology stack

| LAYER | TECHNOLOGY | PURPOSE |
| --- | --- | --- |
| Framework | Next.js 15 (App Router) | Full-stack React application |
| UI | React 19 | Component-driven interface |
| Language | TypeScript | Static typing |
| Styling | Tailwind CSS 4 + custom CSS | Utility styling and design system |
| Animation | Framer Motion, GSAP | Motion, scroll and transitions |
| 3D | three.js | Samurai character rendering |
| State | React context, Zustand, React Query | Client and server state |
| AI Provider | Groq API | Model inference |
| AI Model | Groq pool: gpt-oss-120b, gpt-oss-20b, Qwen 3.8 | Generative AI capabilities |
| Database | PostgreSQL | Relational persistence |
| ORM | Prisma | Database access |
| Authentication | Better Auth | Authentication workflows |
| Monorepo | Turborepo | Build and task orchestration |
| Package Manager | npm workspaces | Dependency management |
| Reports | pdf-lib | Vector PDF generation in the browser |
| Job Search | Adzuna API, optional | Opportunity discovery |
| Code Execution | Piston (Docker), optional | Multi-language compilation and runs |

## Evaluation and next steps

For the academic evaluation, measure onboarding completion, retry success, roadmap progress and the agreement between interview feedback and human review. Record response times and errors for each provider. These are proposed evaluation measures.

Future work includes spaced repetition, deeper concept tracking and accessibility checks. For contributions, describe the affected workflow, include verification steps and use synthetic examples in screenshots.

## Usage rights

This academic project has no standalone license file. Confirm redistribution terms with the project team.
