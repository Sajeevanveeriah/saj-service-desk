# saj-service-desk handoff

Maintain the service desk for requests, jobs, quotes, invoices, payments and attachments.

## 24 December 2026 | Patch Vite, parse5 and semver

Use Node.js 24 and npm ci for the service desk. The lockfile now resolves Vite 8.4.5, parse5 8.1.1 and patched semver releases. No database migrations are needed. The updated npm lockfiles returned no known vulnerabilities in the 24 December audit.

## Work at 12 December 2026

- Updated Better Auth to 1.7.30 and Next.js and `eslint-config-next` to 16.4.6. Updated the lockfile for the affected `typescript-eslint`, `minimatch` and `cross-spawn` chains without adding overrides.
- Full `npm audit` found no known vulnerabilities in the new lockfile. No application or checked-in SQL changes. Before rollout, run `npm run db:migrate` and the PostgreSQL integration suite in CI; Better Auth checks the live schema before serving session requests.
- Windows, Node.js 24.19.0 and npm 11.17.0: `npm ci`, lint, type checking and the production build passed. Vitest passed 20 tests and skipped 14 PostgreSQL tests. The local coverage command failed the unchanged 80% thresholds without PostgreSQL. Playwright was not run.
- The pull request workflow starts isolated PostgreSQL and Mailpit, applies migrations and runs the full coverage suite, including owner bootstrap and sign-in. Verify that workflow against this change before merging.

## Work at 5 November 2026

Source baseline: [main at 68bc857a](https://github.com/Sajeevanveeriah/saj-service-desk/commit/68bc857a1b839d03bf733340e687c308ccfa6ae4). Use the linked revision to distinguish these changes from later work.

- Security fixes: patched dependencies, trusted rate-limit IP, sign-up off (#4) ([68bc857a](https://github.com/Sajeevanveeriah/saj-service-desk/commit/68bc857a1b839d03bf733340e687c308ccfa6ae4), 26 Oct 2026).
- Update the portfolio reference in the README (#3) ([7e1e55bf](https://github.com/Sajeevanveeriah/saj-service-desk/commit/7e1e55bf583f93c1b61515681e9d28369ead3341), 21 Sep 2026).

## Earlier baseline notes

Trace changes across authentication, tenant data and payment callbacks. Use isolated fixtures for verification and avoid issuing real invoices or messages.

1 open pull request at the baseline. Recent work: [#5](https://github.com/Sajeevanveeriah/saj-service-desk/pull/5) Bump @better-auth/drizzle-adapter and better-auth. [Current list](https://github.com/Sajeevanveeriah/saj-service-desk/pulls).

## Files and checks

[README.md](README.md), [docs/workflow-diagram.md](docs/workflow-diagram.md), [package.json](package.json).

Local commands declared in [package.json](package.json): `npm run typecheck`, `npm run lint`, `npm run test:unit`. Record the command and result against the revision tested.

Start with [.github/workflows/ci.yml](.github/workflows/ci.yml) for hosted check definitions. Confirm the run belongs to the commit under review.

At the source revision, GitHub reported success across 6 check or status entries. [View checks](https://github.com/Sajeevanveeriah/saj-service-desk/commit/68bc857a1b839d03bf733340e687c308ccfa6ae4/checks).
