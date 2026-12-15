# ChessBase file-by-file implementation guide

ChessBase stores chess games, parses move records, and lets you browse and search the collection. It uses Next.js for the app and its API, PostgreSQL for game metadata and moves, and pgvector for similarity search. This guide maps the files that implement those features. For architecture rationale, query design, and SQL examples, see the [architecture specification](ARCHITECTURE.md) and [database features guide](ADVANCED_DATABASE_FEATURES.md).

## File structure

```text
CHESS-DATABASE/
├── README.md, .env.example, .gitignore
├── docker-compose.yml, package.json, package-lock.json
├── postcss.config.js, tailwind.config.ts, tsconfig.json, vitest.config.ts
├── data/
│   ├── sample-games.pgn
│   └── repaired_games.pgn
├── docs/
├── scripts/
│   ├── db-init.js, db-seed.js, clear-games.js
│   ├── repair-pgn.js, import-pgn.js, reanalyze-games.js
│   └── eco-classifier.js, run-benchmarks.js
├── sql/
│   ├── schema.sql, functions.sql, indexes.sql, triggers.sql, views.sql
│   └── migrations/01_enhanced_motifs.sql
├── src/
│   ├── app/                     # Pages, styles, and API routes
│   ├── components/              # Shared page chrome
│   └── lib/
│       ├── auth.ts, db.ts
│       └── chess/
│           ├── eco-classifier.ts, pgn-parser.ts, stockfish.ts
│           └── tactical-fingerprint.ts, vector-search.ts
└── tests/
    ├── auth-validation.test.ts, pgn-parser.test.ts
    └── tactical-fingerprint.test.ts, tactical-motif-rigorous.test.ts, vector-search.test.ts
```

## Follow a game into the database

1. The [admin page](../src/app/admin/page.tsx) exposes import and collection maintenance. [`api/admin/import/route.ts`](../src/app/api/admin/import/route.ts) handles uploads on the server. [`scripts/import-pgn.js`](../scripts/import-pgn.js) supplies a separate local import entry point.
2. [`pgn-parser.ts`](../src/lib/chess/pgn-parser.ts) reads headers and goes through moves using chess rules. [`eco-classifier.ts`](../src/lib/chess/eco-classifier.ts) derives an opening classification from the initial moves. [`tactical-fingerprint.ts`](../src/lib/chess/tactical-fingerprint.ts) extracts signals such as tactical patterns and turns them into a vector.
3. [`db.ts`](../src/lib/db.ts) supplies the database pool, parameterized query helper, and transaction wrapper. [`schema.sql`](../sql/schema.sql) defines players, openings, tournaments, games, moves, annotations, motifs, favourites, ratings, and import jobs. The schema ties records together through IDs and foreign keys.
4. The browser requests pages of results through [`api/games/route.ts`](../src/app/api/games/route.ts) and loads one game through [`api/games/[id]/route.ts`](../src/app/api/games/%5Bid%5D/route.ts). The [saved-game page](../src/app/games/%5Bid%5D/page.tsx) renders its details and board.

## Pages and API routes

Each listed page is implemented by a `page.tsx` file. Each listed API endpoint is implemented by a `route.ts` file.

| Screen | Files and responsibilities |
| --- | --- |
| Home and shell | [Home](../src/app/page.tsx) is the landing page. [Layout](../src/app/layout.tsx) loads site-wide structure and [global CSS](../src/app/globals.css). [Navbar](../src/components/Navbar.tsx) and [Footer](../src/components/Footer.tsx) render shared navigation and branding. |
| Games | [List](../src/app/games/page.tsx) and [detail](../src/app/games/%5Bid%5D/page.tsx) render browsing and playback. The [list](../src/app/api/games/route.ts) and [detail](../src/app/api/games/%5Bid%5D/route.ts) endpoints supply records. |
| Players and openings | [Player list](../src/app/players/page.tsx), [player detail](../src/app/players/%5Bid%5D/page.tsx), and [opening list](../src/app/openings/page.tsx) use [players](../src/app/api/players/route.ts), [player details](../src/app/api/players/%5Bid%5D/route.ts), and [openings](../src/app/api/openings/route.ts). |
| Database and analysis | The [database page](../src/app/database/page.tsx) explores openings, positions, and matching games. [Position statistics](../src/app/api/database/position-stats/route.ts) returns database matches. The [analysis page](../src/app/analysis/page.tsx) displays the analysis board. [`stockfish.ts`](../src/lib/chess/stockfish.ts) implements engine communication utilities. |
| Search and reports | [Search page](../src/app/search/page.tsx) calls the [semantic search API](../src/app/api/search/semantic/route.ts), which uses [`vector-search.ts`](../src/lib/chess/vector-search.ts) alongside relational filters. [Reports](../src/app/reports/page.tsx) calls the [report-by-type endpoint](../src/app/api/reports/%5Btype%5D/route.ts). |
| Accounts | [Login](../src/app/login/page.tsx) and [registration](../src/app/register/page.tsx) use the [login](../src/app/api/auth/login/route.ts), [register](../src/app/api/auth/register/route.ts), [logout](../src/app/api/auth/logout/route.ts), and [current-user](../src/app/api/auth/me/route.ts) endpoints. [`auth.ts`](../src/lib/auth.ts) handles bcrypt, session tokens, and user/admin checks. |
| Favourites | The [favourites page](../src/app/favourites/page.tsx) uses the [favourites API](../src/app/api/favourites/route.ts) for per-user saved selections. |
| Admin and health | The [admin page](../src/app/admin/page.tsx) uses [import](../src/app/api/admin/import/route.ts), [jobs](../src/app/api/admin/jobs/route.ts), and [clear games](../src/app/api/admin/clear-games/route.ts). The [health endpoint](../src/app/api/health/route.ts) calls the database health check. |

## SQL, scripts, and tests

| File | What to look for |
| --- | --- |
| [`functions.sql`](../sql/functions.sql) | Reusable database queries such as player statistics. |
| [`indexes.sql`](../sql/indexes.sql) | Index definitions used by relational and similarity queries. |
| [`triggers.sql`](../sql/triggers.sql) | Game-driven updates for player statistics and rating history. |
| [`views.sql`](../sql/views.sql) | Queryable game summaries and player statistics. |
| [`01_enhanced_motifs.sql`](../sql/migrations/01_enhanced_motifs.sql) | The schema change for enhanced tactical motifs. |
| [`db-init.js`](../scripts/db-init.js) and [`db-seed.js`](../scripts/db-seed.js) | Install SQL objects and populate starter data. |
| [`repair-pgn.js`](../scripts/repair-pgn.js), [`import-pgn.js`](../scripts/import-pgn.js), and [`eco-classifier.js`](../scripts/eco-classifier.js) | Repair PGN input, import games, and classify openings in the standalone script path. |
| [`reanalyze-games.js`](../scripts/reanalyze-games.js) and [`clear-games.js`](../scripts/clear-games.js) | Reprocess existing games or clear game data as separate maintenance operations. |
| [`run-benchmarks.js`](../scripts/run-benchmarks.js) | Runs database performance experiments. The checked-in [benchmark results](BENCHMARK_RESULTS.json) capture prior output. |
| [`auth-validation.test.ts`](../tests/auth-validation.test.ts), [`pgn-parser.test.ts`](../tests/pgn-parser.test.ts) | Account input checks and game notation parsing. |
| [`tactical-fingerprint.test.ts`](../tests/tactical-fingerprint.test.ts), [`tactical-motif-rigorous.test.ts`](../tests/tactical-motif-rigorous.test.ts), [`vector-search.test.ts`](../tests/vector-search.test.ts) | Fingerprint and motif behavior, and vector search behavior. |

[`package.json`](../package.json) declares commands and dependencies, and the lockfile pins resolved versions. [`docker-compose.yml`](../docker-compose.yml) defines the database service. [`.env.example`](../.env.example) lists settings needed by the app. TypeScript, Tailwind, PostCSS, and Vitest each have a root configuration file. [`sample-games.pgn`](../data/sample-games.pgn) provides seed inputs and [`repaired_games.pgn`](../data/repaired_games.pgn) contains repaired PGN records.

For prerequisites and setup commands, use the [setup guide](SETUP_GUIDE.md). Run `npm test` to invoke the Vitest suite. For a change in search behavior, start with the search route, trace criteria into the vector and SQL helpers, and compare the results to the existing [SQL reports](SQL_REPORTS.md) and [fingerprint guide](TACTICAL_FINGERPRINT_ENGINE.md).
